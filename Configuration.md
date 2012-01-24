Configuration
=============

The configuration of Togglz is done using Java code. So you won't have to edit any XML files or something like that. 

Feature declaration
-------------------

Configuring Togglz requires you to implement two classes. The first class is the feature enum which declares the features you want to manage with Togglz. This enum is standard Java enum which implements the `Feature` interface.

The following example shows a typical feature enum:

```java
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

This example shows a feature enum declaring the features `FEATURE_ONE` and `FEATURE_TWO`. Both enum values have been enriched with some metadata using Java annotations. Togglz offers the following annotations for your feature declarations:

* `@Label`: This annotation can be used to specify a human readable label for the feature. This label will for example be used in the Togglz Admin Console.
* `@EnabledByDefault`: Typically a feature will be disabled per default if no other feature state has been persisted before. If you annotate a feature with this annotation, the feature will be enabled instead.  

Beside the feature declaration a feature enum typically also declares a single public method called `isActive()`. This allows to check whether a feature is active or not simply by calling this method on the enum. You should typically add this method as it is to you feature enum without any modification. 

Implementing FeatureManagerConfiguration
----------------------------------------

The next step is to configure the FeatureManager which is the central Togglz component that manages the state of your features. To do so, you have to create a class implementing the `FeatureManagerConfiguration`.

The following example shows a typical FeatureManager configuration:

```java
public class MyTogglzConfiguration implements FeatureManagerConfiguration {

    public Class<? extends Feature> getFeatureClass() {
        return MyFeatures.class;
    }

    public FeatureStateRepository getFeatureStateRepository() {
        return new FileBasedRepository(new File("/somewhere/features.properties"));
    }

    public FeatureUserProvider getFeatureUserProvider() {
        return new ServletFeatureUserProvider();
    }

}
```



Implementing the `FeatureManagerConfiguration` interface requires you to implement three methods. The following sections will describe each of the methods in detail.

### getFeatureClass() 

This method is the easiest to implement. It is used to tell Togglz about the feature enum class you want to use. Use return the Class object of your feature enum here.

### getFeatureStateRepository()

This method allows you to select the feature state repository you would like to use. The feature state repository is responsible to persist the current state of you feature. It knows which features are enabled/disabled and knows about the optional user list that can be attached to a feature.

Togglz ships with a number of default implementations:

* `InMemoryRepository`
* `FileBasedRepository`
* `JDBCFeatureStateRepository`

This example shows how to configure a feature state repository that reads the current feature state from an external file.

### getFeatureUserProvider()

This method returns an implementation of the `FeatureUserProvider` interface which is responsible to tell the FeatureManager which is the *current user*. Knowing about the current user is essential for Togglz because it is possible to enable feature only for specific users.

This example uses the `ServletFeatureUserProvider` as the feature user provider. This implementation uses the `HttpServletRequest.getUserPrincipal()` to obtain the current user. Other strategies for user authorization will be described in a later chapter.

Tell Togglz about your configuration class
------------------------------------------

After implementing the `FeatureManagerConfiguration` interface you need to tell Togglz about your implementation class. How to do this highly depends on your environment and the integration modules you selected.

### CDI

If your are using CDI and included the Togglz CDI integration module in your application, you won't have to do anything. Togglz will automatically search for implementations of `FeatureManagerConfiguration` managed by the CDI container. As your implementation will typically have an empty default constructor, CDI will pick it up as an managed bean and Togglz will find it automatically. 

### Spring

Togglz offers a special integration module for Spring. This module will automatically search for implementations of the `FeatureManagerConfiguration` in Spring's `ApplicationContext`. Therefor you just have to declare your implementation as a class managed by Spring. If you are using the Spring annotation support you can just add a `@Component` annotation to your class:

```java
@Component
public class MyTogglzConfiguration implements FeatureManagerConfiguration {
  // code
}
```

### Servlet Environments

If you don't use Spring or CDI, you will have to add a context parameter to your `web.xml` to tell Togglz about your `FeatureManagerConfiguration` implementation. For the example in this chapter you would have to add this entry:

```
<context-param>
  <param-name>de.chkal.togglz.core.config.FeatureManagerConfiguration</param-name>
  <param-value>com.example.myapp.MyTogglzConfiguration</param-value>
</context-param>
``` 