# NOTICE

`prql` (`Blood-Libs/prql`, v0.1.0) is an independent implementation of a
Pipelined Relational Query Language (PRQL 0.13+) lexer, PL parser/AST,
semantic resolver, Relational Query IR, and multi-dialect SQL compiler
written in pure Blood (`caps: []`, zero `unsafe`, zero external dependencies).

## Upstream Reference & Attribution

The language grammar, standard library definitions (`std.prql` / `std.sql.prql`),
dialect rules, SQL keyword tables, and integration query test cases were studied
from and ported with reference to:

- **Repository:** https://github.com/PRQL/prql
- **Commit SHA:** `e1a598e5d6979f2aedb61c122dac1a97b6a76bd6`
- **Original License:** Apache License, Version 2.0 (`Apache-2.0`)
- **Original Copyright:** Copyright 2021-2026 The PRQL Developers

## License

This Blood implementation is licensed under the Apache License, Version 2.0.
See [`LICENSE`](LICENSE) for the full license text.
