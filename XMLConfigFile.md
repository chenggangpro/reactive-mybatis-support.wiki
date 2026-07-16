#### XML Configuration File Explanation

* [Example XML Config File](https://github.com/chenggangpro/reactive-mybatis-support/blob/3.x/mybatis-r2dbc/src/test/resources/MybatisR2dbcConfig.xml)
* Explanation:

    ```xml
    <configuration>
    
      <properties resource="mybatis-config.properties"> <!-- Keeps the original behavior of MyBatis 3 -->
        <!-- other properties-->
        <!-- <property name="" value=""/> -->
      </properties>
    
      <settings> <!-- Keeps the original behavior of MyBatis 3 -->
        <setting name="mapUnderscoreToCamelCase" value="true"/>
      </settings>
    
      <typeAliases> <!-- Keeps the original behavior of MyBatis 3 -->
        <typeAlias alias="Dept" type="pro.chenggang.project.reactive.mybatis.support.common.entity.Dept"/>
        <typeAlias alias="Emp" type="pro.chenggang.project.reactive.mybatis.support.common.entity.Emp"/>
        <typeAlias alias="Subject" type="pro.chenggang.project.reactive.mybatis.support.common.entity.Subject"/>
        <typeAlias alias="SubjectContent" type="pro.chenggang.project.reactive.mybatis.support.common.entity.SubjectContent"/>
        <typeAlias alias="SubjectData" type="pro.chenggang.project.reactive.mybatis.support.common.entity.SubjectData"/>
      </typeAliases>
    
      <environments default="r2dbc-test">
        <environment id="mysql"> <!-- Keeps the original behavior of MyBatis 3 for loading the matched specific environment -->
          <!-- This node is not used, but you must configure it with any content to disable the original XML verification -->
          <transactionManager type="NOT_USED" />
          <!-- If the type is configured as "POOLED", MyBatis-R2DBC will wrap the ConnectionFactory with a ConnectionPool using the properties prefixed with "pool.xxx" below -->
          <dataSource type="POOLED">
            <!-- connection pool configuration -->
            <property name="pool.name" value="mysql-connection-pool" />
            <property name="pool.maxSize" value="16" />
            <property name="pool.initialSize" value="4" />
            <property name="pool.maxIdleTime" value="PT1M" />
            <property name="pool.acquireRetry" value="1" />
            <property name="pool.backgroundEvictionInterval" value="-PT1S" />
            <property name="pool.maxAcquireTime" value="PT-1S" />
            <property name="pool.maxCreateConnectionTime" value="PT-1S" />
            <property name="pool.maxLifeTime" value="PT-1S" />
            <property name="pool.validationDepth" value="REMOTE" />
            <property name="pool.validationQuery" value="SELECT 1" />
            <!-- This property is used to customize ConnectionFactoryOptions with a ConnectionFactoryOptionsConfigurer -->
            <!-- pro.chenggang.project.reactive.mybatis.support.r2dbc.binding.ConnectionFactoryOptionsConfigurer -->
            <property name="pool.configurer" value="${mysql.pool.configurer}" />
            <!-- connection factory configuration -->
            <property name="driver" value="${mysql.driver}"/>
            <property name="host" value="${mysql.host}"/>
            <property name="port" value="${mysql.port}"/>
            <property name="user" value="${mysql.user}"/>
            <property name="password" value="${mysql.password}"/>
            <property name="database" value="${mysql.database}"/>
            <!-- This property is used to customize the ConnectionPool with a ConnectionPoolConfigurationConfigurer -->
            <!-- pro.chenggang.project.reactive.mybatis.support.r2dbc.binding.ConnectionPoolConfigurationConfigurer -->
            <property name="@configurer" value="${mysql.configurer}"/>
            <!-- This property is used to automatically manage transaction behavior (default is true) -->
            <!-- If this property is set to false, you must manage transactions and resource release manually (NOT RECOMMENDED) -->
            <property name="@defaultTransactionProxy" value="false"/>
          </dataSource>
        </environment>
        <environment id="postgresql">
          <transactionManager type="UNPOOLED" />
          <dataSource type="NOT_USED">
            <property name="driver" value="${postgresql.driver}"/>
            <property name="host" value="${postgresql.host}"/>
            <property name="port" value="${postgresql.port}"/>
            <property name="user" value="${postgresql.user}"/>
            <property name="password" value="${postgresql.password}"/>
            <property name="database" value="${postgresql.database}"/>
            <property name="@configurer" value="${postgresql.configurer}"/>
            <property name="@defaultTransactionProxy" value="true"/>
          </dataSource>
        </environment>
      </environments>
    
    
      <databaseIdProvider type="DB_VENDOR"> <!-- Keeps the original behavior of MyBatis 3 -->
        <!-- This uses R2dbcVendorDatabaseIdProvider by default -->
        <property name="MySQL" value="mysql"/>
        <property name="MariaDB" value="mariadb"/>
        <property name="PostgreSQL" value="postgresql"/>
        <property name="Microsoft SQL Server" value="mssql"/>
        <property name="Oracle Database" value="oracle"/>
      </databaseIdProvider>
    
      <mappers> <!-- Keeps the original behavior of MyBatis 3 -->
        <mapper resource="pro/chenggang/project/reactive/mybatis/support/common/DeptMapper.xml"/>
        <mapper resource="pro/chenggang/project/reactive/mybatis/support/common/EmpMapper.xml"/>
        <mapper resource="pro/chenggang/project/reactive/mybatis/support/common/SubjectMapper.xml"/>
        <mapper resource="pro/chenggang/project/reactive/mybatis/support/common/SubjectDataMapper.xml"/>
      </mappers>
    
    </configuration>
    ```

* Parse XML Config File
    * Code sample:
  
    ```java
    R2dbcXMLConfigBuilder r2dbcXMLConfigBuilder = new R2dbcXMLConfigBuilder(inputStream, "mysql", setupProperties);
    R2dbcMybatisConfiguration r2dbcMybatisConfiguration = r2dbcXMLConfigBuilder.parse();
    ```
    * [Related Test](https://github.com/chenggangpro/reactive-mybatis-support/blob/3.x/mybatis-r2dbc/src/test/java/pro/chenggang/project/reactive/mybatis/support/r2dbc/binding/MybatisR2dbcXmlConfigTests.java)