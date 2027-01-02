# AGENTS.md — `model/src/main/java/hu/blackbelt/judo/meta/rdbms/validation`

Java (Zeta) validation entry point and constant names for the RDBMS model. The rule classes in `rules/` use the names defined here.

| File | Purpose |
| --- | --- |
| `RdbmsValidationConstants.java` | Public constants: `CONSTRAINT_*` names for ERROR rules, `CRITIQUE_*` names for WARNING rules, and guard names `GUARD_HAS_CONTAINER`, `GUARD_HAS_NAME`, `GUARD_IS_NOT_ABSTRACT` (no `isNotAbstract` guard method exists in this module). Private constructor, so the class cannot be instantiated. |
| `RdbmsValidator.java` | Runs the Zeta validation over an `RdbmsModel`: `validateRdbms(log, model)` throws `RdbmsModel.RdbmsValidationException` on any ERROR. The overloads with `expectedErrors` and `expectedWarnings` throw on unexpected or missing names; a null warning set skips the warning check. `parallel` selects parallel execution. |
