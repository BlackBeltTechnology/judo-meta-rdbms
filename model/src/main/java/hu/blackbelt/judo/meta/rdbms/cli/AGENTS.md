# AGENTS.md — `model/src/main/java/hu/blackbelt/judo/meta/rdbms/cli`

CLI adapters for the RDBMS model: FQN resolution and model validation.

| File | Purpose |
| --- | --- |
| `RdbmsFqnResolverImpl.java` | `FqnResolver` for `rdbms`. `bind` rebuilds the `cache` from all contents. FQNs: model is the dialect, table is `fullName`, field is `table#field` using `TABLE_FIELD_SEPARATOR`. `findByPattern` uses `String.matches`, a full-match regex. `unbind` clears the cache. |
| `RdbmsValidatorImpl.java` | `ModelValidator` for type `rdbms`. Rejects non-`RdbmsModel` input with `IllegalArgumentException`. Runs `RdbmsEpsilonValidator.validateRdbms` and wraps failures in `CliValidationException`. |
