# `prql` — Pipelined Relational Query Language Compiler for Blood

[![BloodPkg](https://bloodpkg.org/badge/blood-libs/prql.svg)](https://bloodpkg.org/pkg/blood-libs/prql/)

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

## License & Attribution

Licensed under the Apache License, Version 2.0 ([`LICENSE`](LICENSE)).
See [`NOTICE.md`](NOTICE.md) for upstream `PRQL/prql` attribution.
