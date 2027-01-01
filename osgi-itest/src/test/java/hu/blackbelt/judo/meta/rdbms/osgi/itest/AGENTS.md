# AGENTS.md — `osgi-itest/src/test/java/hu/blackbelt/judo/meta/rdbms/osgi/itest`

Pax Exam integration tests that run the RDBMS OSGi bundle inside Karaf. Shared Karaf setup lives in `KarafFeatureProvider`.

| File | Purpose |
| --- | --- |
| `KarafFeatureProvider.java` | Pax Exam helpers: `karafConfig(Class)`, `karafUrl()`, `getFreePort()`, `getOsgiService(...)`, `waitWebPage`, `sleepOrTimeout`. `karafUrl()` takes the Karaf version from the project (`versionAsInProject`); `KARAF_VERSION` `4.3.3` or the `karafVersion` property only names the patched spec jars. `getOsgiService` throws `RuntimeException` on timeout. A comment there says the tracker code is buggy. |
| `RdbmsCompatibilityITest.java` | Runs `CheckRdbmsModelCompatibility.isRdbmsModelIdentical` in Karaf with dialect `hsqldb`. Compares two identical models, then one with an added field `added-column`, and expects the report to contain `Create field: added-column - ADDED_COLUMN`. Its javadoc says it proves only that the Java engine runs in OSGi. |
| `RdbmsModelLoadITest.java` | Installs a bundle whose `Rdbms-Models` header loads model `test` (dialect `hsqldb`). Runs the Epsilon script validation and `RdbmsValidator.validateRdbms` on the injected model. Constant `DEMO` is declared and never used. |
