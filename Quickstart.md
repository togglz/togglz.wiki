Quickstart
==========

This small tutorial will give an overview on how to get started with Togglz.

Installation
------------

First add following dependencies to your project:

```

<!-- Togglz for Servlet environments (mandatory) -->
<dependency>
  <groupId>de.chkal.togglz</groupId>
  <artifactId>togglz-servlet</artifactId>
  <version>1.0.0.Alpha1</version>
</dependency>

<!-- CDI integration (optional) -->
<dependency>
  <groupId>de.chkal.togglz</groupId>
  <artifactId>togglz-cdi</artifactId>
  <version>1.0.0.Alpha1</version>
</dependency>

<!-- Spring integration (optional) -->
<dependency>
  <groupId>de.chkal.togglz</groupId>
  <artifactId>togglz-spring</artifactId>
  <version>1.0.0.Alpha1</version>
</dependency>

<!-- JSF integration (optional) -->
<dependency>
  <groupId>de.chkal.togglz</groupId>
  <artifactId>togglz-jsf</artifactId>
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

If you are deploying your application to a container that doesn't support *Servlet 3.0* you have to add the following section to your `/WEB-INF/web.xml`:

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

Configuration
-------------

First create your feature enum class:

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

Usage
-----

Using Togglz is very simple. To check if a feature is active just call the `isActive()` method of the corresponding feature enum value:

```
if( MyFeatures.FEATURE_ONE.isActive() ) {
  // new stuff here
}
```

Admin Console
-------------

If you want to use the embedded administration console, you have to enable it using the following context parameter in you `/WEB-INF/web.xml`:

```
<context-param>
  <param-name>de.chkal.togglz.ENABLE_ADMIN_UI</param-name>
  <param-value>true</param-value>
</context-param>
```

The admin console will be available in a virtual path named `togglz` within you application. So if you application is deployed to a context path named `myapp` within the container, you will have to use the following URL: [http://localhost:8080/myapp/togglz/](http://localhost:8080/myapp/togglz/)

JSF integration
---------------

The JSF integration module of Togglz provides a very simple way to render page content depending on whether a feature is active or not:

```
<h:panelGroup rendered="#{features['FEATURE_ONE']}">
  <!-- Some part of the page required for FEATURE_ONE -->
</h:panelGroup>
```