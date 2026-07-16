#### Configuration Properties

* The property namespace of the original MyBatis 3 configuration has been moved to `r2dbc.mybatis.xxxx`.
* The `ConnectionFactory` configuration is located under the namespace `spring.r2dbc.mybatis.xxxx`.
* The MyBatis-R2DBC configuration properties -> [R2dbcMybatisProperties](https://github.com/chenggangpro/reactive-mybatis-support/blob/3.x/mybatis-r2dbc-spring/src/main/java/pro/chenggang/project/reactive/mybatis/support/r2dbc/spring/properties/R2dbcMybatisProperties.java)
* The `ConnectionFactory` configuration properties -> [R2dbcMybatisConnectionFactoryProperties](https://github.com/chenggangpro/reactive-mybatis-support/blob/3.x/mybatis-r2dbc-spring/src/main/java/pro/chenggang/project/reactive/mybatis/support/r2dbc/spring/properties/R2dbcMybatisConnectionFactoryProperties.java)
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
          r2dbc-url: xxxxx
          username: username
          password: password
          pool:
            max-idle-time: PT3M
            initial-size: 3
            max-size: 16
            acquire-retry: 3
            validation-depth: REMOTE
            max-create-connection-time: PT30S
    ```

#### Auto-Configuration

* The R2DBC auto-configuration is located in [R2dbcMybatisAutoConfiguration](https://github.com/chenggangpro/reactive-mybatis-support/blob/3.x/mybatis-r2dbc-spring/src/main/java/pro/chenggang/project/reactive/mybatis/support/r2dbc/spring/configuration/R2dbcMybatisAutoConfiguration.java).
* If you want to customize the `ConnectionFactory`, you must define a bean of type [ConnectionFactoryOptionsCustomizer](https://github.com/chenggangpro/reactive-mybatis-support/blob/3.x/mybatis-r2dbc-spring/src/main/java/pro/chenggang/project/reactive/mybatis/support/r2dbc/spring/support/ConnectionFactoryOptionsCustomizer.java) in the Spring environment.
* If you want to customize the `ConnectionPoolConfiguration`, you must define a bean of type [ConnectionPoolConfigurationCustomizer](https://github.com/chenggangpro/reactive-mybatis-support/blob/3.x/mybatis-r2dbc-spring/src/main/java/pro/chenggang/project/reactive/mybatis/support/r2dbc/spring/support/ConnectionPoolConfigurationCustomizer.java) in the Spring environment.
* Both `ConnectionFactoryOptionsCustomizer` and `ConnectionPoolConfigurationCustomizer` have a default method named `Optional<String> routingName()`. The default return value is `Optional.empty()`, which means the customizer will be applied to every connection factory or connection pool configuration. If the return value matches the name of a routing connection factory, the customizer will only apply to that specific routing connection factory or pool configuration. 
* If you want to customize `R2dbcMybatisConfiguration`, you must define a bean of type [R2dbcMybatisConfigurationCustomizer](https://github.com/chenggangpro/reactive-mybatis-support/blob/3.x/mybatis-r2dbc-spring/src/main/java/pro/chenggang/project/reactive/mybatis/support/r2dbc/spring/support/R2dbcMybatisConfigurationCustomizer.java) in the Spring environment.

#### Mapper Scanning

* The original `@MapperScan` has been replaced with `@R2dbcMapperScan`.
* The original `@MapperScans` has been replaced with `@R2dbcMapperScans`.
* Mapped interfaces can also be annotated with `@Repository`. [Related Test](https://github.com/chenggangpro/reactive-mybatis-support/blob/3.x/mybatis-r2dbc-spring/src/test/java/pro/chenggang/project/reactive/mybatis/support/r2dbc/spring/test/mapper/repository/SimpleQueryRepositoryTests.java)
