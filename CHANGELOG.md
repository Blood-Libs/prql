# Changelog

All notable changes to `prql` (`Blood-Libs/prql`) are documented in this file.

## [0.1.0] - 2026-12-30

### Added
- **Pure-Blood PRQL 0.13+ Compiler (`caps: []`, 0 `unsafe`, 0 external deps, WASM32 ready):**
  - `error.blood`: `Span`, `LineCol`, `ErrorPhase`, and rich `PrqlError` with diagnostic codes, spans, 1-based line/column positions, hints, and formatted display.
  - `lexer.blood`: Zero-copy `[u8]` PRQL 0.13+ lexer supporting comments (`#`, `#!`), single/double/triple-quoted strings, escapes (`\x`, `\u{...}`), raw (`r"..."`), formatted (`f"..."`), and raw-SQL interpolated (`s"..."`) strings, underscored decimal/hex/binary/octal/float numbers, `@` dates/times/timestamps, all 9 interval units, backtick identifiers, `$param`, line continuations (`\`), whitespace-sensitive `..` ranges, and all operators.
  - `ast.blood` & `parser.blood`: Complete PL AST, recursive-descent + Pratt parser with `MAX_PARSE_DEPTH = 128` guard, and canonical `format_pl` formatter.
  - `rq.blood` & `resolve.blood`: Relational Query IR (`RqQuery`) and semantic resolver supporting `prql` target headers, `let` CTEs/scalars, `into`, `module`/`import`, user-defined functions with defaults and `MAX_RESOLVE_DEPTH = 64` guard, automatic `HAVING` vs CTE splitting, `from` (tables, aliases, inline relations `[{...}]`, `from_text` JSON/CSV, `s"..."`, `read_csv`/`read_parquet`/`read_json`), `filter`, `derive`, `select` (including `!col` exclusion), `group`, `aggregate`, `sort` (including `nulls:first|last`), `take`, `join` (`inner`/`left`/`right`/`full`, `==col`, `this`/`that`), `append`/`remove`/`intersect`, `window` (`rows`/`range`/`expanding`/`rolling`), and `loop` (`WITH RECURSIVE`).
  - `sql.blood` & `prql.blood`: Direct `std.text.Builder` SQL codegen for 11 dialects (`Generic`, `Ansi`, `Postgres`, `Sqlite`, `MySql`, `BigQuery`, `ClickHouse`, `DuckDb`, `MsSql`, `Snowflake`, `Redshift`) with dialect quoting, `LIMIT`/`OFFSET` vs MsSql `TOP`/`FETCH NEXT`, `CONCAT` vs `||`, `NULLS FIRST/LAST`, `std.math.*`/`std.text.*`/`std.date.*`, and ergonomic `compile` / `compile_with` / `parse` / `format_pl` APIs.
- **Test Suite:** 36 tests (including upstream `PRQL/prql` integration queries, all 11 dialects, error & depth-limit verification, and `std.Tape` fuzz/property tests).
