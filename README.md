# DuckDB inet extension

Adds the `INET` type for IPv4 and IPv6 addresses with an optional network prefix, and HTML escaping functions.
The extension is written in Rust on [`duckdb-neo`](https://github.com/okruitho/duckdb-rs/tree/neo-to-2.1/crates/duckdb-neo)
(the `neo-to-2.1` branch), using DuckDB's v2 C API.

```sql
SELECT '192.168.1.5/24'::INET AS ip, host(ip), family(ip), netmask(ip), network(ip), broadcast(ip);
SELECT INET '10.1.2.0/24' <<= INET '10.0.0.0/8', INET '::ffff:127.0.0.31' + 32;
SELECT html_escape('<b>"duck"</b>'), html_unescape('I&hearts;DuckDB');
```

| Function | Description |
|----------|-------------|
| `host(inet)` | The address as `VARCHAR`, without its prefix |
| `family(inet)` | The IP version: 4 or 6 |
| `netmask(inet)` | The network mask, e.g. `255.255.255.0/24` |
| `network(inet)` | The first address of the network |
| `broadcast(inet)` | The last address of the network |
| `inet + hugeint`, `inet - hugeint` | Offset the address, keeping the prefix |
| `a <<= b`, `subnet_contained_by_or_equals(a, b)` | Whether network `a` lies within `b` (false across families) |
| `a >>= b`, `subnet_contains_or_equals(a, b)` | Whether network `a` contains `b` (false across families) |
| `html_escape(text, quote := true)` | Escape `&`, `<`, `>`, and quotes unless `quote` is false |
| `html_unescape(text)` | Decode HTML character references |

`INET` values are stored as `STRUCT(ip_type UTINYINT, address HUGEINT, mask USMALLINT)`, and sort by family,
address and prefix length.

## Layout

- `crates/core` (`inet_core`): the `INET` type, casts and functions. `ip` and `html` are plain Rust with unit tests.
- `crates/native` (`inet`): the loadable extension (`cdylib`).
- `crates/wasm` (`inet_wasm`): the Wasm build (`staticlib`).
- `test/integration`: Rust tests that load the built extension into DuckDB through `duckdb-neo`, comparing
  against the `ipnet` crate. A separate Cargo workspace, since it links DuckDB instead of being loaded by it.
- `scripts/run_sql_tests.py`: runs `test/sql` with the test runner of the DuckDB checkout, loading the extension.
- `scripts/generate_html_entities.py`: regenerates `crates/core/src/html/entities.rs` from `scripts/html_entities.json`.

## Building

The `neo-to-2.1` branch of duckdb-neo follows DuckDB's development branch, so the extension targets a DuckDB commit
rather than a release: `TARGET_DUCKDB_VERSION` in the `Makefile`. Its bindings are generated from the headers of a
DuckDB checkout at that commit, and the tests run against that checkout's `make reldebug` build. The build looks for
the checkout in `duckdb/` inside this repository, then next to it in `../duckdb`; set `DUCKDB_SOURCE_DIR` and
`DUCKDB_BUILD_DIR` to use another (`.cargo/config.toml` holds the defaults for plain `cargo` commands, which
`DUCKDB_INCLUDE_DIR` and `DUCKDB_LIB_DIR` override).

Clone with submodules, then configure once and build. Building needs Rust, libclang, Python 3 (with `venv`) and Make.

```shell
git clone https://github.com/duckdb/duckdb ../duckdb
git -C ../duckdb checkout 17c33f61e2 && make -C ../duckdb reldebug
make configure
make release      # or: make debug
```

The extension is written to `build/release/inet.duckdb_extension`. It only loads into the exact DuckDB build of
`TARGET_DUCKDB_VERSION`:

```shell
../duckdb/build/reldebug/duckdb -unsigned -cmd "LOAD '$PWD/build/release/inet.duckdb_extension';"
```

## Benchmarking

To compare two release-built extensions:

```shell
configure/venv/bin/python3 scripts/benchmark_neo.py \
    --baseline target/baseline/release/inet.duckdb_extension \
    --candidate build/release/inet.duckdb_extension \
    --output target/benchmark-neo.json
```

The reference baseline was built from `inet-rust` at `3fa829c` with the same release
profile (LTO enabled), using the published bindings. The script alternates isolated processes over
seven rounds, checks matching query results, and reports medians and min/max on one million rows.
Each query runs once to warm up before timing; data setup is excluded and DuckDB uses one thread.
Do not run builds or tests alongside it. The script loads the extensions into the `duckdb` Python package, which
must be a build of `TARGET_DUCKDB_VERSION`; no wheel exists while that is a development commit.

## Testing

```shell
cargo test --workspace   # unit tests
make test_release        # test/sql with DuckDB's test runner, then test/integration; or make test_debug
```
