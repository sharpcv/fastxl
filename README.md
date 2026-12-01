# fastxl

**Streaming C++20 spreadsheet I/O for XLSX, CSV and JSONL — with a CLI, a C ABI
and one Python package.**

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![C++20](https://img.shields.io/badge/C%2B%2B-20-blue.svg)](#build-from-source)
[![Python 3.8+](https://img.shields.io/badge/python-3.8%2B-yellow.svg)](#python)
[![CI](https://github.com/sharpcv/fastxl/actions/workflows/ci.yml/badge.svg)](https://github.com/sharpcv/fastxl/actions/workflows/ci.yml)

fastxl streams workbooks instead of materializing them. One reader/writer core
is exposed as the `fastxl` CLI, the `libfastxl` C ABI shared library and the
`fastxl` Python package. Probe commands emit stable JSON with an optional byte
budget, so models and code generators can inspect spreadsheets without pandas
or openpyxl.

- **Fast and bounded** — streaming reads, parallel profiling, shared strings,
  atomic writes; uncompressed parts up to 64 MiB are buffered, larger parts
  stream through a 256 KiB window.
- **One value model** — typed cells with a canonical text form across XLSX, CSV
  and JSONL.
- **AI-ready** — `info` / `preview` / `schema` / `probe` / `search` share one
  JSON contract; `--max-bytes` folds the payload for a context window. Also
  packaged as an agent skill and an MCP server.
- **No formula engine** — reads cached values, preserves `<f>` text on write;
  legacy `.xls`, encrypted workbooks and bzip2/lzma/zstd ZIP entries are rejected.

## Quick start

```sh
xmake f -y -m release              # Windows: add -p windows -a x64
xmake build -y fastxl_cli fastxl_python fastxl
```

Artifacts: `build/bin/fastxl`, `build/lib/libfastxl.so` (C ABI),
`build/lib/libfastxl_core.a` (static core) and `build/python/fastxl`.

```sh
build/bin/fastxl info book.xlsx
build/bin/fastxl schema book.xlsx --header-row auto --format table
build/bin/fastxl probe book.xlsx --sheet Data --jobs 4 --max-rows 200000 --format jsonl
build/bin/fastxl preview book.xlsx --rows 20
build/bin/fastxl preview book.xlsx --rows 20 --metadata basic   # stop early; metadata_complete=false
build/bin/fastxl probe book.xlsx --range A1:F200 --columns 1-6   # bound the scan
build/bin/fastxl search book.xlsx --query invoice --context 2 --format jsonl
build/bin/fastxl convert data.csv --out book.xlsx --header-row 1
```

`--format` selects `text` (default; aligned tables for `schema`/`preview`),
`table` or `jsonl` (`--json`). Use `--format jsonl` for scripts. A bare
`--format` means `text`. Run `fastxl <command> --help` for every option.

### Python

```python
import sys
sys.path.insert(0, "build/python")   # or pip install a release wheel
import fastxl

profile = fastxl.probe("book.xlsx", sheet="Data", max_rows=200_000, jobs=4)
schema = fastxl.schema("book.xlsx", sheet="Data", header_row="auto")
hits = fastxl.search("book.xlsx", "invoice", context=2)

# Stream rows without materializing the sheet.
with fastxl.iter_rows("book.xlsx", sheet="Data") as rows:
    for row in rows:
        ...

# Keep the workbook, profiles and searches warm; safe to share across threads.
with fastxl.Session() as session:
    session.schema("book.xlsx", sheet="Data", max_bytes=4000)
    session.search("book.xlsx", "invoice", max_hits=20)

fastxl.convert("book.xlsx", "book.csv", sheet="Data")
```

`fastxl` prefers the native `_fastxl` extension built for the running
interpreter and otherwise loads the bundled `libfastxl.so` / `fastxl.dll`
through ctypes. The ctypes path needs no per-interpreter build, so the release
wheel `fastxl-<version>-py3-none-<plat>.whl` serves CPython 3.8–3.15
(free-threaded builds included) and PyPy. `fastxl.__backend__` reports
`"native"` or `"ctypes"`; `FASTXL_BACKEND` forces one. Both backends expose
`info`, `preview`, `schema`, `probe`, `search`, `convert`, `iter_rows`,
`write_rows`, `Session`, `RowIterator`, `JsonlWriter` and `Error`; `read_rows`,
`preview_sheet` and `write_xlsx` are native-only.

## Errors and exit codes

Every failure prints a stable code: `error [InvalidUtf8]: ...` on stderr, or
`error.code` / `error.exit_code` in JSON. `fastxl errors` lists the full table
in all three formats.

| Exit | Name | Meaning |
|---|---|---|
| 0 | `success` | operation succeeded, including help/usage output |
| 1 | `usage` | invalid command line, unknown command or option |
| 2 | `input` | input could not be read, parsed or converted |
| 3 | `output` | output could not be written or atomically replaced |
| 4 | `internal` | internal state failure, writer misuse or abort |

## Documentation

- [`docs/ai.md`](docs/ai.md) — probe contract, CLI/JSON schema and examples.
- [`docs/library.md`](docs/library.md) — C++20 library guide.
- [`docs/c-abi.md`](docs/c-abi.md) — C ABI headers and shared library.
- [`docs/limitations.md`](docs/limitations.md) — unsupported inputs and behavior.
- [`docs/performance-1.3.0.md`](docs/performance-1.3.0.md) — core vs C ABI vs
  Python measurements.
- [`bindings/README.md`](bindings/README.md) — Python build details and API.
- [`CHANGELOG.md`](CHANGELOG.md) — release notes.

## Repository layout

```text
projects/libfastxl/   core, shared report builders, C ABI and public headers
projects/fastxl/      CLI (`fastxl`)
bindings/             pybind11 module and the unified Python package
projects/tests/       C++, C ABI, Python and fixture suites
projects/bench/       benchmark and baseline scripts
projects/tools/       release, SDK, wheel and skill packaging
skill/                self-contained agent skill
docs/                 AI contract, library guide, C ABI, limitations
```

## Build from source

Requires xmake and a C++20 compiler on Windows x64 or Linux. Configure fetches
minizip-ng and zlib-ng (STORE/DEFLATE only, no OpenSSL), fast_float, simdutf,
fmt and nlohmann_json.

```sh
xmake f -y -m release
xmake build -y fastxl_cli fastxl_python fastxl
```

The Python extension is skipped in debug mode (it must match the release
CPython CRT) and needs CPython headers plus pybind11; see
[`bindings/README.md`](bindings/README.md) for `FASTXL_PY_*` overrides.

```sh
xmake install -o <prefix> fastxl_core fastxl fastxl_cli
```

installs the static library and headers, the C ABI shared library, and the
`fastxl` binary under `<prefix>`.

## Tests

```sh
xmake build -y fastxl_tests fastxl_cli fastxl_python fastxl
python projects/tests/fixtures/gen_fixtures.py --out projects/tests/fixtures
build/linux/x86_64/release/fastxl_tests          # build/windows/x64/release/fastxl_tests.exe
python projects/tests/python/test_cli.py
python projects/tests/python/test_python.py
python projects/tests/python/test_mcp.py
python projects/tests/python/test_c_abi.py
```

`test_c_abi.py` and the C/C++ smoke tests are described in
[`docs/c-abi.md`](docs/c-abi.md). CI runs the suites on Linux x64, Linux arm64
and Windows x64.

## Performance

Benchmark scripts live in `projects/bench/`; results and methodology are in
[`docs/performance-1.3.0.md`](docs/performance-1.3.0.md).

```sh
python projects/bench/bench.py --runs 5                 # probe: CLI/native/Session
python projects/bench/compare_baselines.py --runs 3     # read vs openpyxl/calamine
python projects/bench/compare_write.py --runs 3         # write vs Rust/Python writers
python projects/bench/perf_suite.py --runs 7 --jobs 4   # pure C++ throughput
python projects/bench/compare_paths.py --runs 7         # core / C ABI / Python
```

## License

MIT — see [LICENSE](LICENSE).
