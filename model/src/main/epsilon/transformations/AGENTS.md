# AGENTS.md — `model/src/main/epsilon/transformations`

Epsilon ETL script that diffs two RDBMS models into an incremental operation model.

| File | Purpose |
| --- | --- |
| `createIncrementalOperationModel.etl` | Diffs `PREVIOUS` and `NEW` `RdbmsModel` into `INCREMENTAL` operations. Imports `rdbms/utils/id.eol`, `field.eol`, `model.eol`, `table.eol`. Rules include `CreateNewTable`, `DeletePreviousTable` and `ModifyTableOperationForExistingTable`. `post` removes modify operations with no field change and no rename. |
