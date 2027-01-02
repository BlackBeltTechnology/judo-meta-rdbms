# AGENTS.md — `model/src/workflow`

MWE2 workflow sources for the RDBMS metamodel. Holds the single workflow file that regenerates the model code.

| File | Purpose |
| --- | --- |
| `generateModel.mwe2` | Workflow `RdbmsModelBuilder`. `DirectoryCleaner` empties `src-gen`, then `EcoreGenerator` runs for four `.genmodel` files under `model/`, then helper, builder and runtime-model generators run. Its second runtime-model block sets `genModelName` three times (`RdbmsDataTypes`, `RdbmsNameMapping`, `RdbmsTableMappingRules`). |
