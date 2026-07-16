## Version Compatibility
  * [Compiled JDK](https://github.com/chenggangpro/reactive-mybatis-support/wiki/VersionCompatibility#Compiled-JDK)
  * [Reactor-Bom](https://github.com/chenggangpro/reactive-mybatis-support/wiki/VersionCompatibility#Reactor-Bom)
  * [MyBatis / MyBatis-Spring](https://github.com/chenggangpro/reactive-mybatis-support/wiki/VersionCompatibility#mybatismybatis-spring)
  * [R2DBC SPI](https://github.com/chenggangpro/reactive-mybatis-support/wiki/VersionCompatibility#R2DBC-SPI)
  * [Spring Boot](https://github.com/chenggangpro/reactive-mybatis-support/wiki/VersionCompatibility#Spring-Boot)
  * [R2DBC Drivers](https://github.com/chenggangpro/reactive-mybatis-support/wiki/VersionCompatibility#r2dbc-drivers-already-tests)
## Usage
  * [Associated Concepts](https://github.com/chenggangpro/reactive-mybatis-support/wiki/Associations)
  * Basic Operation Instructions
    * [MyBatis XML Config File](https://github.com/chenggangpro/reactive-mybatis-support/wiki/XMLConfigFile)
    * [Type Handler Associations](https://github.com/chenggangpro/reactive-mybatis-support/wiki/TypeHandlerAssociations)
    * [Dialect Configuration](https://github.com/chenggangpro/reactive-mybatis-support/wiki/DialectConfiguration)
    * [Special Compatibility](https://github.com/chenggangpro/reactive-mybatis-support/wiki/SpecialCompatibility)
    * [Server Side Stored Procedure](https://github.com/chenggangpro/reactive-mybatis-support/wiki/ServerSideStoredProcedure)
    * [MyBatis R2DBC Generator](https://github.com/chenggangpro/reactive-mybatis-support/wiki/MybatisR2dbcGenerator)
  * Integration with the Spring Framework
    * [MyBatis XML Config File](https://github.com/chenggangpro/reactive-mybatis-support/wiki/SpringXMLConfigFile)
    * [Configurations](https://github.com/chenggangpro/reactive-mybatis-support/wiki/SpringConfigurations)
    * [Dynamic Database Routing](https://github.com/chenggangpro/reactive-mybatis-support/wiki/DynamicDatabaseRouting)
## Development Instructions
  * JDK Requirements:
    * Branch 2.x: JDK `8`
    * Branch 3.x: Uses the Toolchains Maven plugin to compile with JDK `11` and JDK `17` before version 3.1.x. From 3.1.x onwards, all modules are compiled with JDK `17`.
    * Branch 4.x: JDK `17`
  * Your local machine must have a Docker environment installed to run unit tests using `Testcontainers`.
## Test Instructions
  * Both branches have running tests with standard R2DBC drivers.
  * Test coverage across R2DBC drivers and branches:

    | R2DBC Driver     | `2.x` Branch | `3.x` Branch | `4.x` Branch |
    |------------------|--------------|--------------|--------------|
    | mysql-r2dbc      | ✅            | ✅            | ✅            |
    | mariadb-r2dbc    | ✅            | ✅            | ✅            |
    | postgresql-r2dbc | ✅            | ✅            | ✅            |
    | mssql-r2dbc      | ✅            | ✅            | ✅            |
    | oracle-r2dbc     | ⛔️           | ✅            | ✅            |

  * Test coverage across R2DBC drivers and database operations:

    | R2DBC Driver     | Query | Update | Transaction | Parallel | Procedure | Dynamic Routing |
    |------------------|-------|--------|-------------|----------|-----------|-----------------|
    | mysql-r2dbc      | ✅     | ✅      | ✅           | ✅        | ⛔️        | ✅               |
    | mariadb-r2dbc    | ✅     | ✅      | ✅           | ✅        | ✅         | ✅               |
    | postgresql-r2dbc | ✅     | ✅      | ✅           | ⛔        | ✅         | ✅               |
    | mssql-r2dbc      | ✅     | ✅      | ✅           | ⛔        | ⛔️        | ✅               |
    | oracle-r2dbc     | ✅     | ✅      | ✅           | ⛔️       | ⛔️        | ✅               |

  * [Tests Description](https://github.com/chenggangpro/reactive-mybatis-support/wiki/TestsDescription)