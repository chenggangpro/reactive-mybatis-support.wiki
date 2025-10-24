## Version Compatibility
  * [Compiled JDK](https://github.com/chenggangpro/reactive-mybatis-support/wiki/VersionCompatibility#Compiled-JDK)
  * [Reactor-Bom](https://github.com/chenggangpro/reactive-mybatis-support/wiki/VersionCompatibility#Reactor-Bom)
  * [Mybatis/Mybatis-Spring](https://github.com/chenggangpro/reactive-mybatis-support/wiki/VersionCompatibility#mybatismybatis-spring)
  * [R2DBC SPI](https://github.com/chenggangpro/reactive-mybatis-support/wiki/VersionCompatibility#R2DBC-SPI)
  * [Spring Boot](https://github.com/chenggangpro/reactive-mybatis-support/wiki/VersionCompatibility#Spring-Boot)
  * [R2DBC Drivers](https://github.com/chenggangpro/reactive-mybatis-support/wiki/VersionCompatibility#r2dbc-drivers-already-tests)
## Usages
  * [Associated Concept](https://github.com/chenggangpro/reactive-mybatis-support/wiki/Associations)
  * Basic Operation Instruction
    * [Mybatis XML Config File](https://github.com/chenggangpro/reactive-mybatis-support/wiki/XMLConfigFile)
    * [Type Handler Associations](https://github.com/chenggangpro/reactive-mybatis-support/wiki/TypeHandlerAssociations)
    * [Dialect Configuration](https://github.com/chenggangpro/reactive-mybatis-support/wiki/DialectConfiguration)
    * [Special Compatibility](https://github.com/chenggangpro/reactive-mybatis-support/wiki/SpecialCompatibility)
    * [Server Side Stored Procedure](https://github.com/chenggangpro/reactive-mybatis-support/wiki/ServerSideStoredProcedure)
    * [Mybatis R2dbc Generator](https://github.com/chenggangpro/reactive-mybatis-support/wiki/MybatisR2dbcGenerator)
  * Integration with Spring Framework
    * [Mybatis XML Config File](https://github.com/chenggangpro/reactive-mybatis-support/wiki/SpringXMLConfigFile)
    * [Configurations](https://github.com/chenggangpro/reactive-mybatis-support/wiki/SpringConfigurations)
    * [Dynamic Database Routing](https://github.com/chenggangpro/reactive-mybatis-support/wiki/DynamicDatabaseRouting)
## Development Instruction
  * JDK Usages:
    * Branch 2.x: JDK`8`
    * Branch 3.x: Using toolchains maven plugin to compile with JDK`11` and JDK`17` before 3.1.x, after 3.1.x all modules are compiled with JDK `17`
  * Local machine should have docker environment for running unit tests with `testcontainers`.
## Test Instruction
  * Both `2.x`-branch and `3.x`-branch have running test with standard r2dbc drivers
  * Test views between r2dbc drivers and branches:

    | r2dbc-driver     | `2.x`-branch | `3.x`-branch |
    |------------------|--------------|--------------|
    | mysql-r2dbc      | ✅            | ✅            |
    | mariadb-r2dbc    | ✅            | ✅            |
    | postgresql-r2dbc | ✅            | ✅            |
    | mssql-r2dbc      | ✅            | ✅            |
    | oracle-r2dbc     | ⛔️           | ✅            |

  * Test views between r2dbc drivers and database operations

    | r2dbc-driver     | query | update | transaction | parallel | procedure | dynamic-routing |
    |------------------|-------|--------|-------------|----------|-----------|-----------------|
    | mysql-r2dbc      | ✅     | ✅      | ✅           | ✅        | ⛔️        | ✅               |
    | mariadb-r2dbc    | ✅     | ✅      | ✅           | ✅        | ✅         | ✅               |
    | postgresql-r2dbc | ✅     | ✅      | ✅           | ⛔        | ⛔️        | ✅               |
    | mssql-r2dbc      | ✅     | ✅      | ✅           | ⛔        | ⛔️        | ✅               |
    | oracle-r2dbc     | ✅     | ✅      | ✅           | ⛔️       | ⛔️        | ✅               |

  * [Tests Description](https://github.com/chenggangpro/reactive-mybatis-support/wiki/TestsDescription)
  * The online tests run with `mariadb-r2dbc` and `testcontainer` are in `github action`.
    * [Branch 3.x](https://github.com/chenggangpro/reactive-mybatis-support/actions/workflows/workflow-3.x.yml)
    * [Branch 2.x](https://github.com/chenggangpro/reactive-mybatis-support/actions/workflows/workflow-2.x.yml)