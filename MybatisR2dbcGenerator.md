* The `mybatis-r2dbc-generator` generates classes for use with [`mybatis-dynamic-sql`](https://github.com/mybatis/mybatis-dynamic-sql) to make them compatible with MyBatis-R2DBC.
* Generator Usage:
  * Import dependencies:
```xml
<dependencies>
      <dependency>
          <groupId>org.mybatis.dynamic-sql</groupId>
          <artifactId>mybatis-dynamic-sql</artifactId>
          <version>${specific-version}</version>
      </dependency>
      <!-- test scope -->
      <!-- JDBC database driver for generator -->
      <dependency>
          <groupId>mysql</groupId>
          <artifactId>mysql-connector-java</artifactId>
          <scope>test</scope>
      </dependency>
      <dependency>
          <groupId>pro.chenggang</groupId>
          <artifactId>mybatis-r2dbc-generator</artifactId>
          <version>${compatible-version}</version>
          <scope>test</scope>
      </dependency>
</dependencies>
```
  * Copy [`mybatis-generator.yml`](https://github.com/chenggangpro/reactive-mybatis-support/blob/3.x/mybatis-r2dbc-generator/src/main/resources/META-INF/mybatis-generator.yml) to your `src/java/test/resources` directory.
  * Modify the target database settings in `mybatis-generator.yml`. For more details, refer to the inline comments in `mybatis-generator.yml`.
  * Customize the generator runtime settings in the test source root:
    ```java
    // generate through a test method
    @Test
    public void generateWithYamlWithJunitTestMethod() {
        MybatisDynamicCodeGenerator.withYamlConfiguration()
                .customConfigure()
                // When using a test method to execute the generator, the base package location is automatically determined by the current test class.
                .applyGenerateBasePackageFromClass(MyBatisGeneratorAction.class)
                .configureGeneratedJavaTypeModifier(TestJavaTypeModifier.class)
                .toGenerator()
                .generate();
    }
    ```
    ```java
    /**
     * generate through a main method
     *
     * @param args args
     */
    public static void main(String[] args) {
        String codeAbsoluteLocation = new File("").getAbsolutePath() + "/mybatis-r2dbc-generator";
        MybatisDynamicCodeGenerator.withYamlConfiguration()
                .customConfigure()
                // When using a main method to execute the generator, the base package location must be configured manually.
                .configureGenerateBasePackage(codeAbsoluteLocation, "pro.chenggang.project.reactive.mybatis.support.generator")
                .configureGeneratedJavaTypeModifier(TestJavaTypeModifier.class)
                .toGenerator()
                .generate();
    }
    ```
  * [Demo Generator Test](https://github.com/chenggangpro/reactive-mybatis-support/blob/3.x/mybatis-r2dbc-generator/src/test/java/pro/chenggang/project/reactive/mybatis/support/generator/MyBatisGeneratorAction.java)