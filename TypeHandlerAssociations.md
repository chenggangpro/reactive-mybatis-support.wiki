#### JdbcType to R2dbcType

* By default, MyBatis-R2DBC maps `JdbcType` to `R2dbcType` by name: [DefaultR2DbcTypeMappingFactory](https://github.com/chenggangpro/reactive-mybatis-support/blob/3.x/mybatis-r2dbc/src/main/java/pro/chenggang/project/reactive/mybatis/support/r2dbc/executor/type/mapping/DefaultR2DbcTypeMappingFactory.java).
* You can configure additional mappings or replace original mappings using a method in `R2dbcMybatisConfiguration`:
    
  ```java
  r2dbcMybatisConfiguration.registerR2dbcTypeMapping(JdbcType.xxx, R2dbcType.xxx);
  ```

#### R2dbcTypeHandlerAdapter

* `R2dbcTypeHandlerAdapter` is used to customize the type handler for R2DBC.
* The default implementations are in the [R2dbcTypeHandlerAdapter Package](https://github.com/chenggangpro/reactive-mybatis-support/blob/3.x/mybatis-r2dbc/src/main/java/pro/chenggang/project/reactive/mybatis/support/r2dbc/executor/type/defaults).
* Registering an `R2dbcTypeHandlerAdapter`:
  ```java
  r2dbcMybatisConfiguration.getR2dbcTypeHandlerAdapterRegistry().register( ... );
  ```
* If both the `TypeHandler` from MyBatis 3 and `R2dbcTypeHandlerAdapter` from MyBatis-R2DBC exist, and you want to force the use of `R2dbcTypeHandlerAdapter`, configure the `typeHandler` as shown below:
  * For a parameter map:
    
    ```xml
    <parameterMap>
        <!-- ...... -->
        <parameter property="clobContent" jdbcType="CLOB" typeHandler="pro.chenggang.project.reactive.mybatis.support.r2dbc.executor.type.support.ForceToUseR2dbcTypeHandlerAdapter"/>
        <!-- or with a type alias -->
        <parameter property="clobContent" jdbcType="CLOB" typeHandler="ForceToUseR2dbcTypeHandlerAdapter"/>
    </parameterMap>
    ```
  * For a result map:
    
    ```xml
    <resultMap>
        <!-- ...... -->
        <result column="blob_content" property="blobContent" typeHandler="pro.chenggang.project.reactive.mybatis.support.r2dbc.executor.type.support.ForceToUseR2dbcTypeHandlerAdapter"/>
        <!-- or with a type alias -->
        <result column="blob_content" property="blobContent" typeHandler="ForceToUseR2dbcTypeHandlerAdapter"/>
    </resultMap>
    ```
  * Configure with `R2dbcMybatisConfiguration`:
    
    ```java
    r2dbcMybatisConfiguration.getTypeHandlerRegistry().register(Clob.class, JdbcType.CLOB, ForceToUseR2dbcTypeHandlerAdapter.class);
    ```
  * It can also be configured using annotations.

#### MybatisTypeHandlerConverter

* If you already have a `TypeHandler` from MyBatis 3 with dynamic types like enums, you can use [`MybatisTypeHandlerConverter`](https://github.com/chenggangpro/reactive-mybatis-support/blob/3.x/mybatis-r2dbc/src/main/java/pro/chenggang/project/reactive/mybatis/support/r2dbc/executor/type/converter/MybatisTypeHandlerConverter.java) to convert the `TypeHandler` to an `R2dbcTypeHandlerAdapter`.
* `EnumTypeHandler` and `EnumOrdinalTypeHandler` are already configured by [`EnumMybatisTypeHandlerConverter`](https://github.com/chenggangpro/reactive-mybatis-support/blob/3.x/mybatis-r2dbc/src/main/java/pro/chenggang/project/reactive/mybatis/support/r2dbc/executor/type/converter/EnumMybatisTypeHandlerConverter.java) and [`EnumOrdinalMybatisTypeHandlerConverter`](https://github.com/chenggangpro/reactive-mybatis-support/blob/3.x/mybatis-r2dbc/src/main/java/pro/chenggang/project/reactive/mybatis/support/r2dbc/executor/type/converter/EnumOrdinalMybatisTypeHandlerConverter.java) by default.
* Based on the internal default configuration in MyBatis-R2DBC, all enums work correctly.
* [Enum-Related Tests](https://github.com/chenggangpro/reactive-mybatis-support/blob/3.x/mybatis-r2dbc/src/test/java/pro/chenggang/project/reactive/mybatis/support/r2dbc/execution/type/enums/EnumRelatedMapperTests.java)