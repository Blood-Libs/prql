# `prql` — Pipelined Relational Query Language Compiler for Blood

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/prql/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/prql/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-apache2.svg" alt="Apache-2.0"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/prql@v0.1.0`
> **Docs & Benchmarks:** [blood-libs.github.io/prql/](https://blood-libs.github.io/prql/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Parsers, Queries & Languages

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.818 ms | 43.253 ms | **Blood 52.84× faster** |
| WASM32 `Oz` gz | 147.2 KiB | N/A (bindgen) | Blood only |
| Native ELF / RSS | 673.2 KiB / 2384 KiB | 7472.0 KiB / 9296 KiB | -91% ELF |
| LLVM Tests | 36/36 passed (1.59s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Pure-Blood compiler for **PRQL 0.13+** (Pipelined Relational Query Language) targeting 11 SQL dialects.

- **100% Pure Blood (`v0.0.26`):** `caps: []`, zero `unsafe`, zero external dependencies (only `std`).
- **Portable:** runs identically on native LLVM, Blood's BIR VM, and freestanding `wasm32-unknown-unknown`.
- **Performance-First Architecture:** zero-copy `[u8]` lexer → recursive-descent/Pratt PL parser with depth guards → semantic resolver & Relational Query IR (`RqQuery`) backed by HashDoS-resistant `std.SecureMap` → direct `std.text.Builder` multi-dialect SQL codegen.

## Installation

```sh
blood pkg add github:Blood-Libs/prql@v0.1.0
```

## Quick Start

```blood
let query: str = """
from i=invoices
join ii=invoice_items (==invoice_id)
group {i.billing_city} (
  aggregate {
    orders = count_distinct i.invoice_id,
    revenue = sum (ii.unit_price * ii.quantity),
  }
)
filter revenue > 50
sort {-revenue}
take 10
"""

// Compile using default options (respects `prql target:sql.<dialect>` header or defaults to Generic SQL)
let sql: str = prql.compile(query)?

// Compile for a specific SQL dialect, compact single-line output, or with compiler signature
let pg_sql: str = prql.compile_with(
    query,
    prql.Options.default()
        .with_dialect(.Postgres)
        .with_format(true)
        .with_signature(true),
)?

// Parse into PL AST and format back to canonical PRQL
let ast: prql.Module = prql.parse(query)?
let canonical: str = prql.format_pl(ast)
```

## Public API

| Function / Type | Description |
|---|---|
| `prql.compile(src: str) -> str fails { PrqlError }` | Lex, parse, resolve, and compile PRQL to formatted SQL. |
| `prql.compile_with(src: str, opts: Options) -> str fails { PrqlError }` | Compile with explicit `Options { target, format, signature_comment }`. |
| `prql.parse(src: str) -> Module fails { PrqlError }` | Parse PRQL 0.13+ source into the Pipeline Language (PL) AST. |
| `prql.lex(src: str) -> Vec<Token> fails { PrqlError }` | Tokenize PRQL source bytes (`[u8]`) with spans. |
| `prql.resolve(module: Module, dialect: Option<Dialect>) -> RqQuery fails { PrqlError }` | Resolve PL AST into Relational Query IR (`RqQuery`). |
| `prql.generate_sql(query: RqQuery, opts: Options) -> str fails { PrqlError }` | Emit multi-dialect SQL directly into a pre-allocated `std.text.Builder`. |
| `prql.format_pl(module: Module) -> str` | Format a parsed PL AST back into canonical PRQL source. |
| `prql.PrqlError` | Rich structured error with `phase`, `code`, `message`, `span`, 1-based `line`/`col`, optional `hint`, and `.display()`. |

## Supported SQL Dialects

`Generic`, `Ansi`, `Postgres`, `Sqlite`, `MySql`, `BigQuery`, `ClickHouse`, `DuckDb`, `MsSql`, `Snowflake`, `Redshift`.

| Feature | Dialect Handling |
|---|---|
| Identifier quoting | `"col"` (Generic/Ansi/Postgres/SQLite/DuckDB/Redshift), always-quoted `"col"` (Snowflake), `` `col` `` (MySQL/BigQuery/ClickHouse), `[col]` (MsSql) |
| Row limiting | `LIMIT n OFFSET k`; MsSql `SELECT TOP n` (no offset) and `ORDER BY ... OFFSET k ROWS FETCH NEXT n ROWS ONLY`; unbounded `LIMIT 9223372036854775807 OFFSET k` on SQLite/MySQL/BigQuery/Snowflake |
| String concatenation (`f"..."`, `text.starts_with/contains/ends_with`) | `CONCAT(...)` vs `\|\|` (SQLite, Redshift) |
| `NULLS FIRST` / `NULLS LAST` | Native syntax vs `CASE WHEN col IS NULL` emulation (MySQL, MsSql) |
| Column exclusion (`select {!col}`) | Known-column expansion on all dialects; wildcard `* EXCLUDE (...)` (DuckDB/Snowflake) and `* EXCEPT (...)` (BigQuery) |
| Deduplication (`group k (take 1)`) | `SELECT DISTINCT`, native `DISTINCT ON` (Postgres/DuckDB/ClickHouse), or `ROW_NUMBER()` CTE fallback |
| Division & modulo (`/`, `//`, `%`) | Dialect float promotion (`* 1.0 /`), `TRUNC`/`DIV`/`FLOOR(ABS(...))`, `MOD` (MySQL) |
| Regex (`~=`) | `REGEXP(...)`, `~` (Postgres), `REGEXP_CONTAINS` (BigQuery), `REGEXP_MATCHES` (DuckDB), `REGEXP_LIKE(..., 'c')` (MySQL), `match(...)` (ClickHouse), `REGEXP` (SQLite) |
| Dates, timestamps & intervals | `DATE`/`TIME`/`TIMESTAMP`/`TIMESTAMPTZ`, `DATE()`/`DATETIME()` (SQLite), `CAST(... AS DATE/DATETIME2/DATETIMEOFFSET)` (MsSql), `INTERVAL` quoting rules, `DATEADD` (MsSql), `date.to_text` strftime translator, `date.trunc`, `date.diff`, `date.now` |
| File readers (`read_csv`, `read_parquet`, `read_json`) | Generic, DuckDB (`read_csv_auto`/`read_json_auto`), ClickHouse (`file(..., 'CSV'|'Parquet'|'Json')`) |

## Feature Parity vs Upstream `PRQL/prql`

| Area | Status | Notes |
|---|---|---|
| Lexer (comments, `#!` docs, multi-quote/raw/f/s strings, `_` numbers, hex/bin/oct, dates/times/timestamps, intervals, backticks, `$param`, line wraps `\`, ranges `..`, all ops) | Implemented | Zero-copy `[u8]` scanner |
| Parser & PL AST (`prql` header, `let` CTEs/scalars/functions, `func` defaults, `into`, `module`, `import`, pipelines, tuples, arrays, `case`, Pratt precedence) | Implemented | Bounded by `MAX_PARSE_DEPTH = 128` |
| Transforms (`from`, `from_text`, `filter`, `derive`, `select` incl. `!excl`, `group`, `aggregate`, `sort`, `take`, `join`, `append`, `remove`, `intersect`, `window`, `loop`) | Implemented | Automatic `HAVING` vs CTE inference, `WITH RECURSIVE` |
| Standard library (`std.math.*`, `std.text.*`, `std.date.*`, aggregates, window funcs, `as`, `in`, `??`, `s"..."`, `f"..."`) | Implemented | Multi-dialect overrides from `std.sql.prql` |
| Multi-dialect SQL codegen (11 dialects) | Implemented | Formatted multi-line & compact modes + signature comment |
| Full static type inference / tuple higher-order metaprogramming (`tuple_map`/`tuple_zip`) | Phase 2 | Type annotations are parsed; tuple metaprogramming and Oracle dialect remain for Phase 2 |
| `append by:name` schema alignment on unknown schemas | Phase 2 | Standard positional `append` (`UNION ALL`) is fully supported |

## Verification

```sh
blood check
blood test --engine vm
blood lint
```

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against upstream Rust crate using identical fixtures, identical FNV-1a 64-bit output checksums (`2427731229174701454`), ABBA interleaving, and `5×` liveness gates. Full harness and all 340 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 41-prql Benchmark Workload (PRQL 0.13+ to Multi-Dialect SQL Compilation)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.818 ms/call | 43.253 ms/call | **Blood 52.84× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 2384 KiB | 9296 KiB | -74% |
| **Native ELF binary** (stripped release) | 673.2 KiB | 7472.0 KiB | -91% |
| **Release build time** (cold) | 4.5s | 74.1s | 16.5× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 1.678 ms/call | N/A (not freestanding) | Only Blood runs freestanding |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 581.3 KiB / **195.4 KiB** | N/A | Freestanding Blood only |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 349.7 KiB / **147.2 KiB** | N/A | Freestanding Blood only |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=36 executed=36 passed=36 failed=0 skipped=0 refused=0` (1.59s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 52.84× faster natively** (`0.818 ms` vs `43.253 ms`) and Blood runs **100% freestanding in WASM32** (`1.678 ms`, `147.2 KiB` `Oz` gz, `0` host imports), whereas upstream Rust crate fails freestanding `wasm32-unknown-unknown`, with `0 unsafe`, `caps: []`, -91% native ELF, and -74% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## License & Attribution

Licensed under the Apache License, Version 2.0 ([`LICENSE`](LICENSE)).
See [`NOTICE.md`](NOTICE.md) for upstream `PRQL/prql` attribution.
