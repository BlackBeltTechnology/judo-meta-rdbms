# AGENTS.md — `osgi/src/main/java/hu/blackbelt/judo/meta/rdbms/osgi`

OSGi declarative-service bundle that loads RDBMS models from bundles. Bundles list models in their `Rdbms-Models` header.

| File | Purpose |
| --- | --- |
| `RdbmsModelBundleTracker.java` | `@Component` `RdbmsModelBundleTracker`: registers callbacks with `BundleTrackerManager` for bundles with the `RDBMS_MODELS` header. Each entry is loaded into an `RdbmsModel` and registered as a service; unregister removes it. Load errors are logged, not thrown. `rdbmsModels` is a plain `HashMap` while `rdbmsModelRegistrations` is a `ConcurrentHashMap`. |
