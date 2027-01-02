# AGENTS.md — `model/src/main/java/hu/blackbelt/judo/meta/rdbms/validation/rules`

Zeta validation rule classes, one per RDBMS metamodel type. Each rule method is a `@Constraint` (ERROR) or `@Critique` (WARNING) and takes its name from `RdbmsValidationConstants`.

| File | Purpose |
| --- | --- |
| `RdbmsConfigurationValidations.java` | Checks `RdbmsConfiguration`: `rdbmsConfigurationHasDialect()` fails ERROR when `getDialect()` is null or blank. |
| `RdbmsElementValidations.java` | Checks every `RdbmsElement`: `rdbmsElementNameNotEmpty()`, `rdbmsElementUuidNotEmpty()`, `rdbmsElementNameIsUnique()`. The uniqueness check uses the name index from `RdbmsValidator`, and falls back to scanning all elements. Defines guards `hasContainer` and `hasName`. |
| `RdbmsFieldValidations.java` | Checks `RdbmsField`: `rdbmsFieldHasValidType()` fails ERROR when `getRdbmsTypeName()` is null or blank. Critique `rdbmsFieldNameConvention()` warns unless the SQL name, or the name as fallback, matches `FIELD_NAME_PATTERN` `^[a-z][a-z0-9_]*$`. |
| `RdbmsForeignKeyValidations.java` | Checks `RdbmsForeignKey`: `rdbmsForeignKeyHasReference()` fails ERROR when `getReferenceKey()` is null. The message includes the foreign key name. |
| `RdbmsIndexValidations.java` | Checks `RdbmsIndex`: `rdbmsIndexHasFields()` fails ERROR when `getFields()` is null or empty. |
| `RdbmsJunctionTableValidations.java` | Checks `RdbmsJunctionTable`: `rdbmsJunctionTableHasBothFields()` fails ERROR and names which of `field1` and `field2` is missing. |
| `RdbmsTableValidations.java` | Checks `RdbmsTable`: `rdbmsTableHasPrimaryKey()` and `rdbmsTablePrimaryKeyNotNull()` both fail ERROR on a null `getPrimaryKey()`, so one missing key gives two errors. Critique `rdbmsTableNameConvention()` warns unless the SQL name, or the name as fallback, matches `TABLE_NAME_PATTERN` `^[A-Z][A-Z0-9_]*$`. Guard `hasPrimaryKey`. |
| `RdbmsUniqueConstraintValidations.java` | Checks `RdbmsUniqueConstraint`: `rdbmsUniqueConstraintHasFields()` fails ERROR when `getFields()` is null or empty. |
