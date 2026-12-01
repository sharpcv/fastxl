# fastxl 1.3.2 改进报告：面向 AI 的快速表格探针

## 目标与结论

面向 `info → preview → 按范围追查` 的读表流程，优先减少**实际解压和解析的数据量**，同时让模型区分“没有发现”和“尚未检查”。保留现有 C++ 流式核心、CLI、C ABI 和 Python 接口；不以增加 SIMD 路径、扩展公式引擎或加载整张表到内存为优先目标。

本报告基于静态源码审阅。下述问题是根据当前实现推导的行为，未运行复现或重新测量性能；验收项是实施时要执行的检查，不是已取得的结果。

## P0｜正确性与跨后端一致性

| 问题 | 现状与改进 | 验收 |
|---|---|---|
| 并行画像可能终止进程或漏行 | 流式 EOF 分支在线程回收前抛出异常；并行分行器与串行 XML 解析器采用不同的行边界规则。用统一的清理路径关闭队列、回收线程；统一识别行边界，不能可靠切分时回退串行。[线程回收](projects/libfastxl/src/core/profile.cpp#L1533) · [流式分行](projects/libfastxl/src/core/profile.cpp#L1234) | 不完整 XML 返回 `MalformedXml`，同一进程仍可读下一份文件。带命名空间前缀、单双引号属性和跨解压块行的合法输入，在串行、缓冲并行和流式并行路径中产出相同的行及坐标。 |
| 完整读取的校验语义不一致 | mmap 的 STORE 路径直接解析映射区间，没有走流式路径的 CRC 校验。为完整读取统一校验，并明确提前停止不等于验证了整个 part。[映射路径](projects/libfastxl/src/core/zip_archive.cpp#L324) · [流式校验](projects/libfastxl/src/core/zip_archive.cpp#L124) | 对损坏但仍能解析为 XML 的输入，完整读取不因压缩方式或 mmap 开关而改变校验结果。 |
| 展示设置使搜索漏命中 | `max_cell_bytes` 在匹配前裁切文本和公式；`context=0` 还会跳过部分数字、日期和时间。先匹配原始候选，再裁切返回文本；匹配字段、上下文和输出长度分别控制。[搜索收集器](projects/libfastxl/src/core/search.cpp#L157) | 长文本或公式后半段的命中仍可返回；只调上下文或展示长度，不改变未截断的命中集合。 |
| 部分扫描和封顶统计被当成完整结论 | `--max-rows` 可跳过 `sheetData` 后的合并、筛选与验证规则，但报告未传递 SAX 停止状态。`distinct_cap=1` 也能把多值列标成 `constant`，进而触发错误折叠；并行分片各自封顶还可影响合并后的频次。分别报告数据与元数据覆盖；仅在证据完整时给出全列的常量或唯一性结论。[扫描停止](projects/libfastxl/src/core/profile.cpp#L606) · [频次归并](projects/libfastxl/src/core/profile.cpp#L1001) · [常量折叠](projects/libfastxl/include/fastxl/detail/json_budget.hpp#L131) | 达到扫描上限时，未检查的元数据不会表现成已确认不存在。封顶列不误标为常量；同一扫描范围内，线程数不改变约定为精确的统计。 |
| 后端和列名不一致 | MCP 固定调用 `preview_sheet`，而 ctypes 已有 C ABI `preview`，仅装 wheel、没有 CLI 时仍可能无法预览。统一公开入口、整数与字符串 `sheet` 选择器、错误结构；保留原生缓存。列名去重应检查最终名称，预览范围外的表头应独立提取。[MCP 路由](projects/tools/fastxl_mcp.py#L180) · [C ABI 预览](projects/libfastxl/src/c_abi/fastxl_c.cpp#L398) · [列名生成](projects/libfastxl/src/reports/cmd_schema.cpp#L135) · [预览表头](projects/libfastxl/src/reports/preview_json.cpp#L255) | CLI、pybind11、ctypes 和 MCP 对同一有效请求及错误请求给出同一公共契约。仅装 wheel 可预览；`id,id,id_2` 不产生重名；`B2:D4` 不丢掉第 1 行的对应表头。 |

## P1｜底层：按请求缩减扫描成本

### 1. 真正的快速预览

现有 XLSX `preview` 会扫到表尾，以获取 `sheetData` 之后的元数据；默认阈值以下的 DEFLATE 工作表会先整块解压，即使 SAX 回调能提前停。[预览收集器](projects/libfastxl/src/reports/preview_json.cpp#L157) · [工作表读取](projects/libfastxl/src/core/workbook.cpp#L339)

- 新增显式的 `metadata=basic|full`。`basic` 走前缀流式读取，在拿到目标行和必要的表头证据后停止；`full` 保留现有完整行为与默认值。快速模式必须标注未扫描的信息。
- `WorkBook::open` 首先建立工作簿清单；按需加载目标工作表的扩展元数据。共享字符串表改为流式计数或构建，避免同时保留整块 XML 与解码后的表。[工作簿打开](projects/libfastxl/src/core/workbook.cpp#L525) · [共享字符串读取](projects/libfastxl/src/core/workbook.cpp#L662)
- 对未建立索引的 DEFLATE 工作表，远端范围仍可能需要解压前缀。范围下推的第一阶段是少解码无关单元格、到上界就停，不承诺随机访问。

### 2. 合并区域与枚举扫描

`--regions` 先发现区域，再逐区域读表做画像，自动表头还可能额外读取；当前每个稀疏行带也持有约 66 KiB 的固定数组。验证枚举按不同区间分别扫描目标表。[区域调度](projects/libfastxl/src/reports/headers.cpp#L170) · [行带结构](projects/libfastxl/src/core/profile.cpp#L1789) · [枚举扫描](projects/libfastxl/src/core/profile.cpp#L1132)

- 用稀疏结构发现区域。确定区域与表头后，用一次数据扫描把单元格分发给各区域的累积器。
- 按目标工作表合并验证区间；一次读取填充多个枚举，并在完成所有目标区间后停止。
- 验收覆盖大量小区域、重叠枚举区间和稀疏长表：比较扫描次数、峰值 RSS 和输出一致性。

### 3. 轻量 schema 与深度 probe 分档

当前画像为各列维护文本频次和样本，Top-K 汇总还会复制并排序整个频次表。[逐值累积](projects/libfastxl/src/core/profile.cpp#L334) · [Top-K 汇总](projects/libfastxl/src/core/profile.cpp#L489)

- 轻量模式只采集类型、空值、值域和少量异常位置；深度模式再启用频次、样本与公式证据。先显式引入轻量模式，不删除现有 JSON 字段或改变默认结果。
- 深度模式只选择和排序返回所需的 Top-K。高基数列若引入有界、可合并的基数或重频估计，应单独标注估计方法和覆盖范围，不替换现有 `distinct` 语义。
- Session 优先复用同一文件和选项下的工作簿与已采集结果，再按需组装报告。用 `schema → probe → 换查询 search` 的调用序列衡量收益，不用重复完全相同的请求代替实际负载。

## P2｜探针功能：给模型可追查的证据

| 能力 | 建议 |
|---|---|
| 范围下推与表头证据 | `schema`、`probe`、`search` 统一接收 `sheet + range + columns`；复用画像层已有的[行列边界](projects/libfastxl/include/fastxl/profile.hpp#L15)。优先用 Excel Table、命名区域、合并、冻结和筛选信息提出表头候选，返回 A1 范围、置信依据与不确定性。 |
| 输出预算和执行预算分离 | [`max_bytes`](projects/libfastxl/include/fastxl/detail/json_budget.hpp#L198)继续管输出；另设 `max_scan_bytes`、`max_cells` 或 `deadline_ms`，用可取消的工作量限制保护常驻进程。响应保留数据覆盖、元数据覆盖与停止原因；裁掉结果时保留可追查的工作表和范围。MCP 按最终发送的 UTF-8 文本计量。 |
| 可验证的关联与类型提示 | 现有 [`join_keys`](projects/libfastxl/src/reports/metadata_json.hpp#L130)保留为候选提示；指定两个范围后，再报告左右键的覆盖率、右侧唯一性、未匹配样例与一对多风险。为 CSV 单号、邮编等增加按列保留原文的策略，避免[默认数值推断](projects/libfastxl/src/core/table_csv.cpp#L220)丢掉前导零。 |
| 转换保真提示 | XLSX→XLSX 是表格转换，不是原工作簿的无损复制；[现有转换路径](projects/libfastxl/src/reports/cmd_convert.cpp#L150)重新创建工作表。让机器可读的转换报告明确说明保留了什么、舍弃了什么；在需要保真时，先报告差异，再决定是否写出。 |

## 交付与度量

1. **先交付 P0。** 用相同夹具做串行与并行、CLI 与 Python/MCP 的契约对照。重点审查错误码、单元格坐标、命中和扫描完整性，不只检查请求是否成功。
2. **下一版优先交付快速预览和范围下推。** 第一条性能验收链为 `info → preview 20 行 → 按范围追查`。固定输出语义，分别记录冷启动与 Session 热调用的端到端 P95、实际解压字节、工作表扫描次数和峰值 RSS；覆盖大共享字符串表、窄长表、宽稀疏表和多区域工作簿。完整模式与快速模式分别报告覆盖范围，不以少报信息换取虚高的加速比。
3. **按实测决定后续投入。** [1.3.0 历史基准](docs/performance-1.3.0.md#L89)表明普通画像的 C ABI 开销不突出，ctypes 的明显差距集中在逐行 JSON 解码。这不是 1.3.2 的新测量。先减少重复解压、重复扫描和多余报告构建；只有批量导入确实被跨语言转换限制时，再引入 typed batch。

## 实施状态

已落地并通过当前 C++/CLI/Python/C ABI/MCP 测试：

- P0：并行画像线程回收与统一行扫描；mapped STORE 与 `read_all` CRC；搜索先匹配后裁切并移除数字单元格跳过；`data_complete`/`metadata_complete`/`stop_reason`；封顶 distinct 不再标 `constant`；MCP/ctypes 预览路由、整数 `sheet`、列名唯一化、范围外表头提取。
- P1：`preview --metadata basic`；`schema`/`probe` 的 `--range`/`--columns` 下推（有界请求走串行以保证范围正确）；工作表元数据按需加载；区域扫描到达上界即停止；有界请求报告 `parallel=false`；新增 `max_cells` 执行预算与 `stop_reason=max_cells`。
- 未完成的后续项：`--regions` 的全单遍累积、轻量 schema/深度 probe 分档、最终发送 JSON 的精确预算计量、可验证 join 统计、CSV 标识符原文策略。这些是进一步性能/产品工作，不是当前正确性缺陷。
