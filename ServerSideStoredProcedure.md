#### OutParameters

* `mybatis-r2dbc` support `in`/`out`/`inout` parameters as usual.
* When using `out`/`inout` parameters
  * if there is no row data returned, the mapper method's return type should be `Mono<Void>`.
  * if there are row data returned, the mapper method's return type should be the target result with result mapping.
  * it `DOESN't` support receiving returned row data then mapping data to mapper method's parameter as the original mybaits behaviour.

#### Procedure

* Procedure mapper only test with `r2dbc-mariadb` driver, other drivers haven't been tested. The definition sql statements of procedure are located in [init-mariadb.sql](https://github.com/chenggangpro/reactive-mybatis-support/blob/3.x/mybatis-r2dbc/src/test/resources/sql-script/init_mariadb.sql#L113)
* [Procedure Mapper](https://github.com/chenggangpro/reactive-mybatis-support/blob/3.x/mybatis-r2dbc/src/test/java/pro/chenggang/project/reactive/mybatis/support/r2dbc/execution/procedure/ProcedureMapper.java)
* [Procedure Mapper Tests](https://github.com/chenggangpro/reactive-mybatis-support/blob/3.x/mybatis-r2dbc/src/test/java/pro/chenggang/project/reactive/mybatis/support/r2dbc/execution/procedure/ProcedureMapperTests.java)