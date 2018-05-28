### q2o 3.11

* Optionally retrieve OneToOne or ManyToOne relations with per request specifiable depth.

* New convenience methods:
```
    * delete(List<T> objects)
    * deleteByWhereClause(Class<?> clazz, String whereClause, Object... args)
    * updateIncludeColumns(T target, String... includedColumns)
    * byId(T target) // Setting fields on already existing entities
```
* Type conversion Long to Integer when setting entity values (e. g. identity fields) on read operations.
* Support for joins as flattened type was broken.
* Support for @Entity name element.
* SansOrm 3.7 compatibility layer.

### q2o 3.9

* Annotate getters, not only fields.
* Set access type explicitely with @Access annotation.
