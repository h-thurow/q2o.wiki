### q2o 3.20
Access type handling now follows JPA more closely. **This may break entities that mix the placement of mapping annotations.**

* The default access type is determined once for the whole entity hierarchy, i.e. the entity and its mapped superclasses without an explicit `@Access` annotation, no longer per class:
    * Mapping annotations only on fields: field access. Only on getters: property access. So the placement of `@Id` decides, also for subclasses without any annotations.
    * Mapping annotations on both fields and getters: an exception is thrown. Use `@Access` to mix access types.
    * No mapping annotations at all: field access.
* With `@Access(AccessType.PROPERTY)`, fields without getter and setter are no longer persisted, unless annotated with `@Access(AccessType.FIELD)`.
* Lifecycle callbacks like `@PrePersist` do not influence the access type anymore.
* With property access, fields without getter and setter are silently ignored. No more stack traces "java.beans.IntrospectionException: Method not found" on the console.

### q2o 3.19
* Switched from `javax.persistence` and `javax.transaction` to Jakarta EE: `jakarta.persistence-api` 3.1.0 and `jakarta.transaction-api` 2.0.1. **Entities must import the annotations from `jakarta.persistence` instead of `javax.persistence`.**
* Tests use a MySQL Testcontainer instead of a local MySQL installation.
* Deployment via Maven Central Portal instead of OSSRH.

### q2o 3.18
* Improved data type conversion.
* Generated ids are set on inserted objects where possible, also with batched inserts:
```
    * Q2ObjList.insertBatched(Iterable<T> iterable, boolean setGeneratedKeys)
    * Q2ObjList.insertBatched(Connection connection, Iterable<T> iterable, boolean setGeneratedKeys)
```
* Tests optionally run against SAP ASE (Sybase ASE).

### q2o 3.17
* Many more automatic type conversions
* New convenience methods:
```
    * Q2Sql.numbersOrStringsFromSql(Class<T> requiredType, String sql, Object... args)
    * Q2Sql.numbersOrStringsFromSql(Connection connection, Class<T> requiredType, String sql, Object... args)
    * Q2Sql.numberOrStringFromSql(Class<T> requiredType, String sql, Object... args)
```
* Bugfixes

### q2o 3.16
Transaction management refined.

* Suspend and resume transactions. 
* Now `q2o.initializeTxNone(DataSource)`complies with JDBC and uses server managed transactions.

See [Transaction Management](https://github.com/h-thurow/q2o/wiki/Transaction-Management).

### q2o 3.14
* Automatic type conversion between java.util.Date or java.util.Calendar and DATE, TIME and TIMESTAMP fields via JPA's @Temporal annotation.

### q2o 3.13
* MySQL support.
* Bugfix: refresh() did not update values having been set to NULL in the database.
* Many new type conversions.

### q2o 3.12
* Spring transaction support.
* New type conversions BigDecimal to Double and Double to Integer when driver delivered type and expected type differ.

### q2o 3.11

* Optionally retrieve OneToOne or ManyToOne relations with per query specifiable depth.

* New convenience methods:
```
    * delete(List<T> objects)
    * deleteByWhereClause(Class<?> clazz, String whereClause, Object... args)
    * updateIncludeColumns(T target, String... includedColumns)
    * fromSelect(Class<T> clazz, String select, Object... args) // full select ... from ... where ... statement.
    * byId(T target) // Setting fields on already existing entities
```
* Type conversion Long to Integer when setting entity values (e. g. identity fields) on read operations.
* Support for joins as flattened type was broken.
* Support for @Entity name element.
* SansOrm 3.7 compatibility layer.

### q2o 3.8

* Annotate getters, not only fields.
* Set access type explicitely with @Access annotation.
