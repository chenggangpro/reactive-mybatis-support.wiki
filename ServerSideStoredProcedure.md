#### Output Parameters (`OutParameters`)

* MyBatis-R2DBC supports `IN`, `OUT`, and `INOUT` parameters.
* When using `OUT` or `INOUT` parameters:
  * If no row data is returned, the mapper method's return type should be `Mono<Void>`.
  * If row data is returned, the mapper method's return type should map to the target result.
  * Note: It DOES NOT support receiving row data and mapping it directly to the mapper method's parameters, unlike original MyBatis.

#### Stored Procedures

* The procedure mapper has only been tested with the `r2dbc-mariadb` driver; other drivers have not been verified yet. The SQL statements used to define the procedures are located in [init_mariadb.sql](https://github.com/chenggangpro/reactive-mybatis-support/blob/3.x/mybatis-r2dbc/src/test/resources/sql-script/init_mariadb.sql#L113).
* [Procedure Mapper](https://github.com/chenggangpro/reactive-mybatis-support/blob/3.x/mybatis-r2dbc/src/test/java/pro/chenggang/project/reactive/mybatis/support/r2dbc/execution/procedure/ProcedureMapper.java)
* [Procedure Mapper Tests](https://github.com/chenggangpro/reactive-mybatis-support/blob/3.x/mybatis-r2dbc/src/test/java/pro/chenggang/project/reactive/mybatis/support/r2dbc/execution/procedure/ProcedureMapperTests.java)