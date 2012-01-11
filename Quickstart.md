Quickstart
==========

This small tutorial will give an overview on how to get started with Togglz.

Installation
------------

First add one of the following dependencies to your project:

```
<!-- CDI environments -->
<dependency>
  <groupId>de.chkal.togglz</groupId>
  <artifactId>togglz-cdi</artifactId>
  <version>1.0.0.Alpha1</version>
</dependency>

<!-- Spring environments -->
<dependency>
  <groupId>de.chkal.togglz</groupId>
  <artifactId>togglz-spring</artifactId>
  <version>1.0.0.Alpha1</version>
</dependency>

<!-- Plain servlet environments -->
<dependency>
  <groupId>de.chkal.togglz</groupId>
  <artifactId>togglz-servlet</artifactId>
  <version>1.0.0.Alpha1</version>
</dependency>
```

The artifacts are available in this Maven repository:

```
<repository>
  <id>togglz</id>
  <name>Togglz Maven Repository</name>
  <url>http://chkal.github.com/togglz/repository/</url>
</repository>
```

Configuration
-------------

If you are deploying your application to a container that doesn't support Servlet 3.0 you have to add the following section to your `/WEB-INF/web.xml`:

```
<filter>
  <filter-name>TogglzFilter</filter-name>
  <filter-class>de.chkal.togglz.servlet.TogglzFilter</filter-class>
</filter>
<filter-mapping>
  <filter-name>TogglzFilter</filter-name>
  <url-pattern>/*</url-pattern>
</filter-mapping>
```

Now you have to create your feature enum class:

```
public enum MyFeatures implements Feature {

    @EnabledByDefault
    @Label("First Feature")
    FEATURE_ONE,
    
    @Label("Second Feature")
    FEATURE_TWO;
    
    public boolean isActive() {
        return FeatureContext.getFeatureManager().isActive(this);
    }
    
}
```

The next step is to create an implementation of `FeatureManagerConfiguration`:

```
@ApplicationScoped
public class DemoConfiguration implements FeatureManagerConfiguration {

    public Class<? extends Feature> getFeatureClass() {
        return MyFeatures.class;
    }

    public FeatureStateRepository getFeatureStateRepository() {
        return new FileBasedRepository(new File("/somewhere/features.properties"));
    }

    public FeatureUserProvider getFeatureUserProvider() {
        return new NoOpFeatureUserProvider();
    }

}
```

See the following short description for a description of each method:

* `getFeatureClass()`: This method is used to tell Togglz about your feature enum. Just return the class of the enum here.
* `getFeatureStateRepository()`: This method must return the feature state repository which is responsible to persist the state of features (is a feature enabled or disabled, for which users is it enabled, etc.)
* `getFeatureUserProvider()`: This method returns a provider class that is responsible to tell the FeatureManager which is the *current user*.

