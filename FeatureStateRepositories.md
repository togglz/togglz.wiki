Feature State Repositories
==========================

Feature State Repositories are internal data stores that are able to persist all dynamic state of a feature. This state includes:

* Is the feature enabled or not
* The user list associated with the feature

Users are able to choose the repository they want in their `FeatureManagerConfiguration` implementation. Pleas see the [[Installation]] chapter for details.

This section will describe the repository implementations that are available in Togglz.

InMemoryRepository
------------------

This repository stores the feature state entirely in memory. As the repository isn't able to persist the feature state across JVM restarts it isn't typically used in production. Instead it may be useful during development time and in integration tests.

FileBasedRepository
-------------------

The `FileBasedRepository` stores the state of features in a regular Java properties file. This repository is very easy to set up. The file based approach has some advantages compared to the other repository implementations. The most import advantage is that you are able to manually modify the properties file if you have direct access to the server running the application. This way you can very easily toggle features without the need to enable the embedded Togglz admin console.

The property files used by this repository have a very simple format:

```
# The feature 'FEATURE_ONE' is disabled
FEATURE_ONE=false

# The feature 'FEATURE_ONE' is enabled for the users 'admin' and 'betatester'
FEATURE_ONE=true
FEATURE_ONE.users=admin,betatester
```

The following example shows a `FeatureManagerConfiguration` that uses this repository:

```java
public class FileBasedTogglzConfiguration implements FeatureManagerConfiguration {

    /* ..... */ 

    @Override
    public FeatureStateRepository getFeatureStateRepository() {
        return new FileBasedRepository(new File("/opt/myapp/config/features.properties"));
    }

}
```

JDBCFeatureStateRepository
--------------------------

This repository is able to store the feature state in regular SQL database. The implementation uses the standard Java JDBC API and just requires you to specific a `DataSource`.

It is very simple to setup this repository in a regular JEE environment. The following example shows how you can use the `@Resource` annotation to inject a JDBC Datasource bound to JNDI into your CDI-managed configuration class.

```java
@ApplicationScoped
public class DatabaseTogglzConfiguration implements FeatureManagerConfiguration {

    @Resource(mappedName = "jboss/datasources/ExampleDS")
    private DataSource dataSource;

    /* ..... */ 

    @Override
    public FeatureStateRepository getFeatureStateRepository() {
        return new JDBCFeatureStateRepository(dataSource);
    }

}
```

Please note that you won't have to manually create any database tables for the repository to work correctly. `JDBCFeatureStateRepository` will automatically create the required table on the first connection to the database. 

