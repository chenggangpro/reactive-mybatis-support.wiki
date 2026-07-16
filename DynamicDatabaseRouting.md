#### Dynamic Database Routing Configuration Properties
* The `mybatis-r2dbc` configuration is located in [R2dbcMybatisProperties](https://github.com/chenggangpro/reactive-mybatis-support/blob/3.x/mybatis-r2dbc-spring/src/main/java/pro/chenggang/project/reactive/mybatis/support/r2dbc/spring/properties/R2dbcMybatisProperties.java).
* The routing configuration is located in [R2dbcMybatisRoutingConnectionFactoryProperties](https://github.com/chenggangpro/reactive-mybatis-support/blob/3.x/mybatis-r2dbc-spring/src/main/java/pro/chenggang/project/reactive/mybatis/support/r2dbc/spring/properties/R2dbcMybatisRoutingConnectionFactoryProperties.java).
* If you want to customize the `R2dbcMybatisDynamicRoutingConnectionFactory`, you must define a bean of type [R2dbcMybatisRoutingConnectionFactoryCustomizer](https://github.com/chenggangpro/reactive-mybatis-support/blob/3.x/mybatis-r2dbc-spring/src/main/java/pro/chenggang/project/reactive/mybatis/support/r2dbc/spring/routing/R2dbcMybatisRoutingConnectionFactoryCustomizer.java) in the Spring environment.
* By default, it will use the routing key corresponding to the name configured in the definition to determine which database to route to.
* Sample configuration (`yaml`):

    ```yaml
    r2dbc:
      mybatis:
        mapper-locations: classpath:mapper/**/*.xml
        configuration-properties:
          "MySQL": "mysql"
          "MariaDB": "mariadb"
          "PostgreSQL": "postgresql"
          "[Microsoft SQL Server]": "mssql"
          "[Oracle Database]": "oracle"
        configuration:
          map-underscore-to-camel-case: true
    spring:
      r2dbc:
        mybatis:
          routing:
            enabled: true
            definitions:
              - name: definition-name-for-routing-1
                as-default: true # there must be at least one definition configured with `as-default: true`
                r2dbc-url: xxxxx
                username: xxxxx
                password: xxxxx
                pool:
                  max-idle-time: PT5M
                  validation-query: SELECT 1
                  initial-size: 16
                  max-size: 16
                  acquire-retry: 3
                  validation-depth: REMOTE
                  max-create-connection-time: PT10S
              - name: definition-name-for-routing-2
                r2dbc-url: xxxxx
                username: xxxxx
                password: xxxxx
                pool:
                  max-idle-time: PT5M
                  validation-query: SELECT 1
                  initial-size: 16
                  max-size: 16
                  acquire-retry: 3
                  validation-depth: REMOTE
                  max-create-connection-time: PT10S
    ```
  
* To perform database routing operations, you must use the [R2dbcMybatisDatabaseRoutingOperator](https://github.com/chenggangpro/reactive-mybatis-support/blob/3.x/mybatis-r2dbc-spring/src/main/java/pro/chenggang/project/reactive/mybatis/support/r2dbc/spring/routing/context/R2dbcMybatisDatabaseRoutingOperator.java).

```java
public Mono<Void> runWithDynamicRouting() {
    Mono<Void> mysqlExecution = R2dbcMybatisDatabaseRoutingOperator.executeMono(
            MySQLContainer.class.getSimpleName(), // this should be equal to the `name` property in the definition 
            applicationService.runWithoutTransaction()
    );
    Mono<Void> mariadbExecution = R2dbcMybatisDatabaseRoutingOperator.executeMono(
            MariaDBContainer.class.getSimpleName(), // this should be equal to the `name` property in the definition
            applicationService.runWithoutTransaction()
    );
    Mono<Void> postgresExecution = R2dbcMybatisDatabaseRoutingOperator.executeMono(
            PostgreSQLContainer.class.getSimpleName(), // this should be equal to the `name` property in the definition
            applicationService.runWithoutTransaction()
    );
    Mono<Void> mssqlExecution = R2dbcMybatisDatabaseRoutingOperator.executeMono(
            MSSQLServerContainer.class.getSimpleName(), // this should be equal to the `name` property in the definition
            applicationService.runWithoutTransaction()
    );
    Mono<Void> oracleExecution = R2dbcMybatisDatabaseRoutingOperator.executeMono(
            OracleContainer.class.getSimpleName(), // this should be equal to the `name` property in the definition
            applicationService.runWithoutTransaction()
    );
    return Flux.concat(mysqlExecution, mariadbExecution, postgresExecution, mssqlExecution, oracleExecution)
            .then();
}
```

* Each routing operation must manage its own transaction using `@Transactional` or `TransactionDefinition`.
* [Dynamic Routing Tests](https://github.com/chenggangpro/reactive-mybatis-support/blob/3.x/mybatis-r2dbc-spring/src/test/java/pro/chenggang/project/reactive/mybatis/support/r2dbc/spring/test/service/DynamicRoutingServiceTests.java)