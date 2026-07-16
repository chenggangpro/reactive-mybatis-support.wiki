#### Test Environment

* Tests are run using the Testcontainers framework, so a Docker runtime is required on your local machine.
* Branch `3.x` uses the Toolchains Maven plugin to compile with multiple JDKs. The `toolchains` configuration file is [toolchains.xml](https://github.com/chenggangpro/reactive-mybatis-support/blob/3.x/toolchains.xml).
* The Toolchains Maven plugin uses `sdkman` to automatically manage JDK versions.
* Tested exclusively with the Temurin JDK.

#### R2DBC Driver Versions

* Branch `2.x`:

| groupId                     | artifactId         | version         |
|-----------------------------|--------------------|-----------------|
| `org.mariadb`               | `r2dbc-mariadb`    | `1.1.2`         |
| `org.postgresql`            | `r2dbc-postgresql` | `0.9.2.RELEASE` |
| `io.asyncer`                | `r2dbc-mysql`      | `0.9.5`         |
| `io.r2dbc`                  | `r2dbc-mssql`      | `0.9.0.RELEASE` |

* Branch `3.x`:

| groupId                     | artifactId         | version         |
|-----------------------------|--------------------|-----------------|
| `org.mariadb`               | `r2dbc-mariadb`    | `1.1.4`         |
| `org.postgresql`            | `r2dbc-postgresql` | `1.0.3.RELEASE` |
| `io.asyncer`                | `r2dbc-mysql`      | `1.0.5`         |
| `io.r2dbc`                  | `r2dbc-mssql`      | `1.0.2.RELEASE` |
| `com.oracle.database.r2dbc` | `oracle-r2dbc`     | `1.2.0`         |


* Branch `4.x`:

| groupId                     | artifactId         | version         |
|-----------------------------|--------------------|-----------------|
| `org.mariadb`               | `r2dbc-mariadb`    | `1.1.4`         |
| `org.postgresql`            | `r2dbc-postgresql` | `1.0.3.RELEASE` |
| `io.asyncer`                | `r2dbc-mysql`      | `1.0.5`         |
| `io.r2dbc`                  | `r2dbc-mssql`      | `1.0.2.RELEASE` |
| `com.oracle.database.r2dbc` | `oracle-r2dbc`     | `1.2.0`         |


#### Test Explanation

  * `mybatis-r2dbc`
  
    ```bash
    ├── java
    │   └── pro
    │       └── chenggang
    │           └── project
    │               └── reactive
    │                   └── mybatis
    │                       └── support
    │                           ├── MybatisR2dbcBaseTests.java # Base test for environment configurations
    │                           ├── common
    │                           │   ├── entity # Common entities
    │                           │   │   ├── Dept.java
    │                           │   │   ├── Emp.java
    │                           │   │   ├── Subject.java
    │                           │   │   ├── SubjectContent.java
    │                           │   │   ├── SubjectData.java
    │                           │   │   └── extend
    │                           │   │       ├── DeptWithEmpList.java # One-to-many mapping entity
    │                           │   │       ├── EmpWithDept.java  # One-to-one mapping entity
    │                           │   │       └── SubjectWithSubjectData.java # One-to-many mapping entity
    │                           │   ├── mapper # Common mappers
    │                           │   │   ├── DeptMapper.java
    │                           │   │   ├── EmpMapper.java
    │                           │   │   ├── SubjectDataMapper.java
    │                           │   │   ├── SubjectMapper.java
    │                           │   │   └── dynamic
    │                           │   │       ├── DeptDynamicMapper.java
    │                           │   │       ├── DeptDynamicSqlSupport.java
    │                           │   │       ├── EmpDynamicMapper.java
    │                           │   │       ├── EmpDynamicSqlSupport.java
    │                           │   │       ├── SubjectDataDynamicMapper.java
    │                           │   │       ├── SubjectDataDynamicSqlSupport.java
    │                           │   │       ├── SubjectDynamicMapper.java
    │                           │   │       └── SubjectDynamicSqlSupport.java
    │                           │   ├── option # Common enum definitions
    │                           │   │   └── SubjectDataAnEnum.java
    │                           │   └── testcontainers # Testcontainers initialization
    │                           │       ├── DatabaseInitialization.java
    │                           │       ├── MariadbTestContainerInitialization.java
    │                           │       ├── MysqlTestContainerInitialization.java
    │                           │       ├── OracleTestContainerInitialization.java
    │                           │       ├── PostgresqlTestContainerInitialization.java
    │                           │       ├── SqlServerTestContainerInitialization.java
    │                           │       └── support
    │                           │           └── ScriptRunner.java # Customized SQL script runner for changing DELIMITER in init-script SQL file
    │                           └── r2dbc
    │                               ├── binding # R2DBC binding tests
    │                               │   ├── BindingMapperTests.java
    │                               │   ├── BindingSimpleTests.java
    │                               │   ├── MybatisR2dbcXmlConfigTests.java
    │                               │   ├── MysqlConnectionFactoryOptionsConfigurer.java
    │                               │   ├── MysqlConnectionPoolConfigurationConfigurer.java
    │                               │   └── PostgresqlConnectionFactoryOptionsConfigurer.java
    │                               ├── execution  # R2DBC execution tests
    │                               │   ├── procedure # Tests related to procedures
    │                               │   │   ├── ProcedureMapper.java
    │                               │   │   ├── ProcedureMapperTests.java
    │                               │   │   └── SimpleRowProcedureData.java
    │                               │   ├── query
    │                               │   │   ├── dynamic # Tests related to mybatis-dynamic-sql
    │                               │   │   │   ├── DynamicQueryMapper.java
    │                               │   │   │   └── DynamicQueryMapperTests.java
    │                               │   │   ├── many # Tests related to querying with many results
    │                               │   │   │   ├── ManyQueryMapper.java
    │                               │   │   │   └── ManyQueryMapperTests.java
    │                               │   │   └── simple # Tests related to querying with a simple result
    │                               │   │       ├── SimpleQueryMapper.java
    │                               │   │       └── SimpleQueryMapperTests.java
    │                               │   ├── transaction # Tests related to transactions
    │                               │   │   ├── delete # Tests related to delete operations
    │                               │   │   │   ├── DeleteMapper.java
    │                               │   │   │   └── DeleteMapperTest.java
    │                               │   │   ├── insert # Tests related to insert operations
    │                               │   │   │   ├── InsertMapper.java
    │                               │   │   │   └── InsertMapperTest.java
    │                               │   │   ├── parallel # Tests related to parallel execution
    │                               │   │   │   └── ParallelTransactionTest.java
    │                               │   │   └── update # Tests related to update operations
    │                               │   │       ├── UpdateMapper.java
    │                               │   │       └── UpdateMapperTest.java
    │                               │   └── type
    │                               │       ├── adapter # Tests related to R2dbcTypeHandlerAdapter
    │                               │       │   ├── AdapterMapper.java
    │                               │       │   └── AdapterMapperTests.java
    │                               │       ├── basic # Tests related to basic type handling
    │                               │       │   ├── BasicTypeMapper.java
    │                               │       │   └── BasicTypeMapperTests.java
    │                               │       └── enums # Tests related to enums
    │                               │           ├── EnumRelatedMapper.java
    │                               │           ├── EnumRelatedMapperTests.java
    │                               │           ├── SpecificEnumType.java
    │                               │           └── SpecificEnumTypeR2dbcTypeHandlerAdapter.java
    │                               └── support # Tests related to procedures
    │                                   └── ProxyInstanceFactoryTest.java
    └── resources
        ├── MybatisR2dbcConfig.xml # The MyBatis XML config file
        ├── container-license-acceptance.txt
        ├── logback.xml # The log configuration
        ├── mybatis-config.properties # The MyBatis config properties in the XML config 
        ├── pro
        │   └── chenggang
        │       └── project
        │           └── reactive
        │               └── mybatis
        │                   └── support
        │                       ├── common # The mapper XML associated with mapper interfaces
        │                       │   ├── DeptMapper.xml
        │                       │   ├── EmpMapper.xml
        │                       │   ├── SubjectDataMapper.xml
        │                       │   └── SubjectMapper.xml
        │                       └── r2dbc
        │                           └── execution
        │                               ├── procedure
        │                               │   └── ProcedureMapper.xml
        │                               ├── query
        │                               │   ├── many
        │                               │   │   └── ManyQueryMapper.xml
        │                               │   └── simple
        │                               │       └── SimpleQueryMapper.xml
        │                               ├── transaction
        │                               │   ├── delete
        │                               │   │   └── DeleteMapper.xml
        │                               │   ├── insert
        │                               │   │   └── InsertMapper.xml
        │                               │   └── update
        │                               │       └── UpdateMapper.xml
        │                               └── type
        │                                   ├── adapter
        │                                   │   └── AdapterMapper.xml
        │                                   ├── basic
        │                                   │   └── BasicTypeMapper.xml
        │                                   └── enums
        │                                       └── EnumRelatedMapper.xml
        └── sql-script # The database initialization SQL scripts
            ├── init_mariadb.sql
            ├── init_mssql.sql
            ├── init_mysql.sql
            ├── init_oracle.sql
            └── init_postgresql.sql
    ```

  * `mybatis-r2dbc-spring`

    ```bash
    ├── java
    │   └── pro
    │       └── chenggang
    │           └── project
    │               └── reactive
    │                   └── mybatis
    │                       └── support
    │                           └── r2dbc
    │                               └── spring
    │                                   ├── application
    │                                   │   ├── MybatisR2dbcApplication.java # The main Spring application
    │                                   │   ├── configuration
    │                                   │   │   └── ApplicationConfiguration.java # Extra configurations
    │                                   │   ├── mapper # Mapper interfaces
    │                                   │   │   ├── query
    │                                   │   │   │   ├── dynamic
    │                                   │   │   │   │   └── DynamicQueryMapper.java
    │                                   │   │   │   ├── many
    │                                   │   │   │   │   └── ManyQueryMapper.java
    │                                   │   │   │   └── simple
    │                                   │   │   │       └── SimpleQueryMapper.java
    │                                   │   │   ├── repository
    │                                   │   │   │   └── SimpleQueryRepository.java
    │                                   │   │   ├── transaction
    │                                   │   │   │   ├── delete
    │                                   │   │   │   │   └── DeleteMapper.java
    │                                   │   │   │   ├── insert
    │                                   │   │   │   │   └── InsertMapper.java
    │                                   │   │   │   └── update
    │                                   │   │   │       └── UpdateMapper.java
    │                                   │   │   └── type
    │                                   │   │       ├── adapter
    │                                   │   │       │   └── AdapterMapper.java
    │                                   │   │       ├── basic
    │                                   │   │       │   └── BasicTypeMapper.java
    │                                   │   │       └── enums
    │                                   │   │           ├── EnumRelatedMapper.java
    │                                   │   │           ├── SpecificEnumType.java
    │                                   │   │           └── SpecificEnumTypeR2dbcTypeHandlerAdapter.java
    │                                   │   └── service # Services
    │                                   │       ├── ApplicationService.java
    │                                   │       ├── DynamicRoutingService.java
    │                                   │       └── impl
    │                                   │           ├── ApplicationServiceImpl.java
    │                                   │           └── DynamicRoutingServiceImpl.java
    │                                   ├── common
    │                                   │   ├── entity # Common entities
    │                                   │   │   ├── Dept.java
    │                                   │   │   ├── Emp.java
    │                                   │   │   ├── Subject.java
    │                                   │   │   ├── SubjectContent.java
    │                                   │   │   ├── SubjectData.java
    │                                   │   │   └── extend
    │                                   │   │       ├── DeptWithEmpList.java
    │                                   │   │       ├── EmpWithDept.java
    │                                   │   │       └── SubjectWithSubjectData.java
    │                                   │   ├── mapper # Common mapper interfaces
    │                                   │   │   ├── DeptMapper.java
    │                                   │   │   ├── EmpMapper.java
    │                                   │   │   ├── SubjectDataMapper.java
    │                                   │   │   ├── SubjectMapper.java
    │                                   │   │   └── dynamic
    │                                   │   │       ├── DeptDynamicMapper.java
    │                                   │   │       ├── DeptDynamicSqlSupport.java
    │                                   │   │       ├── EmpDynamicMapper.java
    │                                   │   │       ├── EmpDynamicSqlSupport.java
    │                                   │   │       ├── SubjectDataDynamicMapper.java
    │                                   │   │       ├── SubjectDataDynamicSqlSupport.java
    │                                   │   │       ├── SubjectDynamicMapper.java
    │                                   │   │       └── SubjectDynamicSqlSupport.java
    │                                   │   ├── option # Common enums
    │                                   │   │   └── SubjectDataAnEnum.java
    │                                   │   └── testcontainers # Testcontainers initialization
    │                                   │       ├── DatabaseInitialization.java
    │                                   │       ├── MariadbTestContainerInitialization.java
    │                                   │       ├── MysqlTestContainerInitialization.java
    │                                   │       ├── OracleTestContainerInitialization.java
    │                                   │       ├── PostgresqlTestContainerInitialization.java
    │                                   │       ├── SqlServerTestContainerInitialization.java
    │                                   │       └── support # Customized SQL script runner
    │                                   │           └── ScriptRunner.java
    │                                   └── test
    │                                       ├── MybatisR2dbcApplicationTests.java # Standard Spring application tests 
    │                                       ├── MybatisR2dbcBaseTests.java # Standard base tests
    │                                       ├── MybatisR2dbcRoutingApplicationTests.java # Spring application tests with dynamic database routing
    │                                       ├── MybatisR2dbcXmlConfigApplicationTests.java # Spring application tests for parsing MyBatis XML config files
    │                                       ├── config # Extra test configurations
    │                                       │   ├── MysqlConnectionFactoryOptionsConfigurer.java
    │                                       │   └── PostgresqlConnectionFactoryOptionsConfigurer.java
    │                                       ├── mapper # Test mapper interfaces
    │                                       │   ├── query
    │                                       │   │   ├── dynamic
    │                                       │   │   │   └── DynamicQueryMapperTests.java
    │                                       │   │   ├── many
    │                                       │   │   │   └── ManyQueryMapperTests.java
    │                                       │   │   └── simple
    │                                       │   │       └── SimpleQueryMapperTests.java
    │                                       │   ├── repository
    │                                       │   │   └── SimpleQueryRepositoryTests.java
    │                                       │   ├── transaction
    │                                       │   │   ├── delete
    │                                       │   │   │   └── DeleteMapperTest.java
    │                                       │   │   ├── insert
    │                                       │   │   │   └── InsertMapperTest.java
    │                                       │   │   ├── parallel
    │                                       │   │   │   └── ParallelTransactionTest.java
    │                                       │   │   └── update
    │                                       │   │       └── UpdateMapperTest.java
    │                                       │   └── type
    │                                       │       ├── adapter
    │                                       │       │   └── AdapterMapperTests.java
    │                                       │       ├── basic
    │                                       │       │   └── BasicTypeMapperTests.java
    │                                       │       └── enums
    │                                       │           ├── EnumOrdinalRelatedMapperTests.java
    │                                       │           └── EnumRelatedMapperTests.java
    │                                       └── service # Test services
    │                                           ├── ApplicationServiceTests.java
    │                                           └── DynamicRoutingServiceTests.java
    └── resources
        ├── MybatisR2dbcConfig.xml # The MyBatis XML config file
        ├── application-routing.yml # Spring Boot YAML config file with dynamic database routing configuration 
        ├── application-standard.yml # Spring Boot YAML config file with standard configuration 
        ├── application-xml-config.yml # Spring Boot YAML config file with MyBatis XML parsing configuration 
        ├── container-license-acceptance.txt
        ├── logback-spring.xml
        ├── mapper # The mapper XML file associated with mapper interfaces
        │   ├── common
        │   │   ├── DeptMapper.xml
        │   │   ├── EmpMapper.xml
        │   │   ├── SubjectDataMapper.xml
        │   │   └── SubjectMapper.xml
        │   ├── query
        │   │   ├── many
        │   │   │   └── ManyQueryMapper.xml
        │   │   └── simple
        │   │       └── SimpleQueryMapper.xml
        │   ├── repository
        │   │   └── SimpleQueryRepository.xml
        │   ├── transaction
        │   │   ├── delete
        │   │   │   └── DeleteMapper.xml
        │   │   ├── insert
        │   │   │   └── InsertMapper.xml
        │   │   └── update
        │   │       └── UpdateMapper.xml
        │   └── type
        │       ├── adapter
        │       │   └── AdapterMapper.xml
        │       ├── basic
        │       │   └── BasicTypeMapper.xml
        │       └── enums
        │           └── EnumRelatedMapper.xml
        ├── mybatis-config.properties
        ├── sql-script # Database initialization SQL scripts
        │   ├── init_mssql.sql
        │   ├── init_mysql.sql
        │   ├── init_oracle.sql
        │   └── init_postgresql.sql
    ```
