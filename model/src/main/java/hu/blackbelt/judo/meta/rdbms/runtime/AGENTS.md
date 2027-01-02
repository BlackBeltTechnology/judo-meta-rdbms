# AGENTS.md — `model/src/main/java/hu/blackbelt/judo/meta/rdbms/runtime`

Runtime support for RDBMS models: validation, cloning, incremental diff and model lookup.

| File | Purpose |
| --- | --- |
| `CheckRdbmsModelCompatibility.java` | `isRdbmsModelIdentical` diffs two models and is identical only when no table operation exists. `printReport` lists table and field operations. Its header text reads `Modifiy table operation`, a typo. The report is logged only when no `reportBuilder` is passed. |
| `RdbmsCloneUtil.java` | `cloneRdbms` deep-copies an `RdbmsModel` and appends the postfix with a leading underscore to XMI ids. Tests `postfix.trim()` with `!=` against a literal (reference check, not `equals`). `xmiId.endsWith` runs before the null check, so a null XMI id throws `NullPointerException`. |
| `RdbmsEpsilonValidator.java` | Runs `rdbms.evl` on an `RdbmsModel` through `validateRdbms` overloads, with `rdbmsUtils` injected. Forwards expected errors and warnings to the EVL run. `calculateRdbmsValidationScriptURI` resolves `validations/` for jar and bundle URIs. |
| `RdbmsIncremental.java` | Deprecated ETL-based implementation, not a facade over the Java port: `transformRdbmsIncrementalModel` overloads run `createIncrementalOperationModel.etl` through Epsilon. The javadoc here and in `RdbmsIncrementalTransformation` names it the equivalence oracle. |
| `RdbmsIncrementalTransformation.java` | Java ETL port: `transform(previousModel, newModel, incrementalModel, dialect, ignoreReview)`. Throws `IllegalStateException` for inexpressible changes: junction table field change (except FK modification), identifier field added to an existing table, plain table `sqlName`-only change, FK or identifier field deleted from a table left fieldless. Skips index and unique constraint changes (JNG-6448). |
| `RdbmsModelStreamProvider.java` | `getStreamsFromRdbmsModel` saves an `RdbmsModel` to a byte stream with validation off. On `RdbmsValidationException` or `IOException` it logs `RDBMS error` and returns `null`. Callers must check for `null`. |
| `RdbmsUtils.java` | Lookup and builder helpers over `RdbmsModelResourceSupport`: `getRdbmsTable`, `getRdbmsField`, `getRdbmsForeignKey`, junction table builders, `validateUniqueXmiids`. `failOnError` is accepted but ignored. `setFailOnError` is empty. `setResourceSet` does not rebuild the support object. |
