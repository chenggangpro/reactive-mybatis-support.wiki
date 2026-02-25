#### Configuration properties

* The namespace in properties of original `mybatis3`'s configuration is move to `r2dbc.mybaitis.xxxx`
* The configuration of `ConnectionFactory` is located in namespace `spring.r2dbc.mybatis.xxxx`
* The `mybatis-r2dbc` configuration properties --> [R2dbcMybatisProperties](https://github.com/chenggangpro/reactive-mybatis-support/blob/3.x/mybatis-r2dbc-spring/src/main/java/pro/chenggang/project/reactive/mybatis/support/r2dbc/spring/properties/R2dbcMybatisProperties.java)
* The `ConnectionFactory` configuration properties --> [R2dbcMybatisConnectionFactoryProperties](https://github.com/chenggangpro/reactive-mybatis-support/blob/3.x/mybatis-r2dbc-spring/src/main/java/pro/chenggang/project/reactive/mybatis/support/r2dbc/spring/properties/R2dbcMybatisConnectionFactoryProperties.java)
* Sample configuration yaml:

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


#### Auto Configuration

* The r2dbc auto-configuration is located in [R2dbcMybatisAutoConfiguration](https://github.com/chenggangpro/reactive-mybatis-support/blob/3.x/mybatis-r2dbc-spring/src/main/java/pro/chenggang/project/reactive/mybatis/support/r2dbc/spring/configuration/R2dbcMybatisAutoConfiguration.java)
* If you want to customize `ConnectionFactory`, you should define a bean in spring environment which type is [ConnectionFactoryOptionsCustomizer](https://github.com/chenggangpro/reactive-mybatis-support/blob/3.x/mybatis-r2dbc-spring/src/main/java/pro/chenggang/project/reactive/mybatis/support/r2dbc/spring/support/ConnectionFactoryOptionsCustomizer.java)
* If you want to customize `ConnectionPoolConfiguration`, you should define a bean in spring environment which type is [ConnectionPoolConfigurationCustomizer](https://github.com/chenggangpro/reactive-mybatis-support/blob/3.x/mybatis-r2dbc-spring/src/main/java/pro/chenggang/project/reactive/mybatis/support/r2dbc/spring/support/ConnectionPoolConfigurationCustomizer.java)
* Both `ConnectionFactoryOptionsCustomizer` and `ConnectionPoolConfigurationCustomizer` have a default method named as `Optional<String> routingName()`, the default value returned by this method is an `Optional.empty()`, it means the customizer will be used for each connection factory or connection pool configuration. If the return value of this method is equal to the name of the routing connection factory, this customizer will customize specific routing connection factory or routing connection pool configuration only. 
* If you want to customize `R2dbcMybatisConfiguration`, you should define a bean in spring environment which type is [R2dbcMybatisConfigurationCustomizer](https://github.com/chenggangpro/reactive-mybatis-support/blob/3.x/mybatis-r2dbc-spring/src/main/java/pro/chenggang/project/reactive/mybatis/support/r2dbc/spring/support/R2dbcMybatisConfigurationCustomizer.java)

#### Mapper Scan

* The original `@MapperScan` is replaced with `@R2dbcMapperScan`
* The original `@MapperScans` is replaced with `@R2dbcMapperScans`
* Mapped method can be annotated with `@Repository` as well. [Related Test](https://github.com/chenggangpro/reactive-mybatis-support/blob/3.x/mybatis-r2dbc-spring/src/test/java/pro/chenggang/project/reactive/mybatis/support/r2dbc/spring/test/mapper/repository/SimpleQueryRepositoryTests.java)



