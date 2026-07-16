#### XML Configuration File in a Spring Environment

* When parsing an XML configuration file in a Spring environment, the `ConnectionFactory` configured in the `dataSource` tag under `environments` is NOT USED.
* Instead, the `ConnectionFactory` uses a Spring bean that matches the Spring configuration properties.
* Other configurations work exactly like the standard MyBatis-R2DBC XML configuration file.
