## [Version Compatibility](https://github.com/chenggangpro/reactive-mybatis-support/wiki/VersionCompatibility.md)
  * [Compiled JDK](https://github.com/chenggangpro/reactive-mybatis-support/wiki/VersionCompatibility#Compiled-JDK)
  * [Reactor-Bom](https://github.com/chenggangpro/reactive-mybatis-support/wiki/VersionCompatibility#Reactor-Bom)
  * [Mybatis/Mybatis-Spring](https://github.com/chenggangpro/reactive-mybatis-support/wiki/VersionCompatibility#mybatismybatis-spring)
  * [R2DBC SPI](https://github.com/chenggangpro/reactive-mybatis-support/wiki/VersionCompatibility#R2DBC-SPI)
  * [Spring Boot](https://github.com/chenggangpro/reactive-mybatis-support/wiki/VersionCompatibility#Spring-Boot)
  * [R2DBC Drivers](https://github.com/chenggangpro/reactive-mybatis-support/wiki/VersionCompatibility#r2dbc-drivers-already-tests)

## Usages

  * [Association/Difference List](https://github.com/chenggangpro/reactive-mybatis-support/wiki/Association.md)
  * Basic Operation Instruction
    * [Mybatis XML Config File](https://github.com/chenggangpro/reactive-mybatis-support/wiki/XMLConfigFile.md)
    * [Type Handler Associations](https://github.com/chenggangpro/reactive-mybatis-support/wiki/TypeHandler.md)
    * [Special Compatibility](https://github.com/chenggangpro/reactive-mybatis-support/wiki/SpecialCompatibility.md)
    * [Server Side Stored Procedure](https://github.com/chenggangpro/reactive-mybatis-support/wiki/Procedure.md)
    * [Mybatis R2dbc Generator](https://github.com/chenggangpro/reactive-mybatis-support/wiki/MybatisR2dbcGenerator.md)

  * Integration with Spring Framework
    * [Mybatis XML Config File](https://github.com/chenggangpro/reactive-mybatis-support/wiki/SpringXMLConfigFile.md)
    * [Configurations](https://github.com/chenggangpro/reactive-mybatis-support/wiki/Configurations.md)
    * [Dynamic Database Routing](https://github.com/chenggangpro/reactive-mybatis-support/wiki/DynamicDatabaseRouting.md)

## Development Instruction

  * JDK Usages:
    * Branch 2.x: JDK`8`
    * Branch 3.x: Using toolchain maven plugin to compile with JDK`11` AND JDK`17`
  * Local machine should have docker environment for running unit tests with `testcontainers`.

## Test Instruction

  * Both `2.x`-branch and `3.x`-branch have running test with standard r2dbc drivers
  * Tests view between r2dbc drivers and branches:

    | r2dbc-driver     | `2.x`-branch | `3.x`-branch |
    |------------------|--------------|--------------|
    | mysql-r2dbc      | ✅           | ✅           |
    | mariadb-r2dbc    | ✅           | ✅           |
    | postgresql-r2dbc | ✅           | ✅           |
    | mssql-r2dbc      | ✅           | ✅           |
    | oracle-r2dbc     | ⛔️           | ✅           |

  * Tests view between r2dbc drivers and database operations

    | r2dbc-driver     | query | update | transaction | parallel   | procedure | dynamic-routing |
    |------------------|-------|--------|-------------|------------|-----------|-----------------|
    | mysql-r2dbc      | ✅    | ✅     | ✅          | ✅         | ⛔️        | ✅              |
    | mariadb-r2dbc    | ✅    | ✅     | ✅          | ✅         | ✅        | ✅              |
    | postgresql-r2dbc | ✅    | ✅     | ✅          | ⛔         | ⛔️        | ✅              |
    | mssql-r2dbc      | ✅    | ✅     | ✅          | ⛔         | ⛔️        | ✅              |
    | oracle-r2dbc     | ✅    | ✅     | ✅          | ⛔️         | ⛔️        | ✅              |

  * [Tests Description](https://github.com/chenggangpro/reactive-mybatis-support/wiki/TestsDescription.md)