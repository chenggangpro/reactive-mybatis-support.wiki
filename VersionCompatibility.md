### Compiled JDK

  * Branch: `2.x`

  | Module                    | Version | JDK |
  |---------------------------|---------|-----|
  | `mybatis-r2dbc`           | `2.x.x` | 8   |
  | `mybatis-r2dbc-generator` | `2.x.x` | 8   |
  | `mybatis-r2dbc-spring`    | `2.x.x` | 8   |

  * Branch: `3.x`

  | Module                    | Version  | JDK |
  |---------------------------|----------|-----|
  | `mybatis-r2dbc`           | `3.0.x`  | 11  |
  | `mybatis-r2dbc-generator` | `3.0.x`  | 11  |
  | `mybatis-r2dbc`           | `3.1.x~` | 17  |
  | `mybatis-r2dbc-generator` | `3.1.x~` | 17  |
  | `mybatis-r2dbc-spring`    | `3.1.x~` | 17  |

### Reactor-Bom

  * Branch: `2.x`: `≥2022.0.12`
  * Branch: `3.x`: `≥2023.0.1`

### MyBatis / MyBatis-Spring

  * Branch: `2.x`

  | Module                 | Version | JDK | MyBatis-Spring |
  |------------------------|---------|-----|----------------|
  | `mybatis-r2dbc`        | `2.x.x` | 8   | `3.5.13`       |
  | `mybatis-r2dbc-spring` | `2.x.x` | 8   | `2.1.1`        |

  * Branch: `3.x`

  | Module                 | Version  | JDK | MyBatis-Spring |
  |------------------------|----------|-----|----------------|
  | `mybatis-r2dbc`        | `3.0.x`  | 11  | `3.5.13`       |
  | `mybatis-r2dbc`        | `3.1.x~` | 17  | `3.5.13`       |
  | `mybatis-r2dbc-spring` | `3.x.x`  | 17  | `3.0.3`        |

### R2DBC SPI

  * Branch: `2.x`

  | Module                 | Version | R2DBC SPI       |
  |------------------------|---------|-----------------|
  | `mybatis-r2dbc`        | `2.x.x` | `0.9.1.RELEASE` |
  | `mybatis-r2dbc-spring` | `2.x.x` | `0.9.1.RELEASE` |

  * Branch: `3.x`

  | Module                 | Version | R2DBC SPI       |
  |------------------------|---------|-----------------|
  | `mybatis-r2dbc`        | `3.x.x` | `1.0.0.RELEASE` |
  | `mybatis-r2dbc-spring` | `3.x.x` | `1.0.0.RELEASE` |

### Spring Boot

  * Branch: `2.x`

  | Module                 | Version | R2DBC SPI       | Spring Boot         |
  |------------------------|---------|-----------------|---------------------|
  | `mybatis-r2dbc`        | `2.x.x` | `0.9.1.RELEASE` | `≥2.7.x and <3.0.0` |
  | `mybatis-r2dbc-spring` | `2.x.x` | `0.9.1.RELEASE` | `≥2.7.x and <3.0.0` |

  * Branch: `3.x`

  | Module                 | Version | R2DBC SPI       | Spring Boot |
  |------------------------|---------|-----------------|-------------|
  | `mybatis-r2dbc`        | `3.x.x` | `1.0.0.RELEASE` | `≥3.0.0`    |
  | `mybatis-r2dbc-spring` | `3.x.x` | `1.0.0.RELEASE` | `≥3.0.0`    |

* Branch: `4.x`

| Module                 | Version | R2DBC SPI       | Spring Boot |
|------------------------|---------|-----------------|-------------|
| `mybatis-r2dbc`        | `4.x.x` | `1.0.0.RELEASE` | `≥4.0.0`    |
| `mybatis-r2dbc-spring` | `4.x.x` | `1.0.0.RELEASE` | `≥4.0.0`    |

### Tested R2DBC Drivers

  * Branch: `2.x`
    * `r2dbc-bom`: `Borca-SR2`
    * `r2dbc-mysql`: `0.9.5`
    * This branch with `r2dbc-spi(0.9.1.RELEASE)` does not work with the Oracle R2DBC Driver (see the `oracle-r2dbc` documentation for more details).

  * Branch: `3.x`
    * `r2dbc-mysql`: `1.4.1`
    * `r2dbc-mariadb`: `1.3.0`
    * `r2dbc-postgresql`: `1.1.0.RELEASE`
    * `r2dbc-mssql`: `1.0.3.RELEASE`
    * `oracle-r2dbc`: `1.3.0`

* Branch: `4.x`
    * `r2dbc-mysql`: `1.4.1`
    * `r2dbc-mariadb`: `1.3.0`
    * `r2dbc-postgresql`: `1.1.0.RELEASE`
    * `r2dbc-mssql`: `1.0.3.RELEASE`
    * `oracle-r2dbc`: `1.3.0`
