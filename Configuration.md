Configuration
=============

The configuration of Togglz is done using Java code. So you won't have to edit any XML files or something like that. 

Feature declaration
-------------------

Configuring Togglz requires you to implement two classes. The first class is the feature enum which declares the features you want to manage with Togglz. This enum is standard Java enum which implements the `Feature` interface.

The following example shows a typical feature enum:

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

This example shows a feature enum declaring the features `FEATURE_ONE` and `FEATURE_TWO`. Both enum values have been enriched with some metadata using Java annotations. Togglz offers the following annotations for your feature declarations:

* `@Label`: This annotation can be used to specify a human readable label for the feature. This label will for example be used in the Togglz Admin Console.
* `@EnabledByDefault`: Typically a feature will be disabled per default if no other feature state has been persisted before. If you annotate a feature with this annotation, the feature will be enabled instead.  

Beside the feature declaration a feature enum typically also declares a single public method called `isActive()`. This allows to check whether a feature is active or not simply by calling this method on the enum. You should typically add this method as it is to you feature enum without any modification. 

FeatureManager configuration
----------------------------

The next step is to configure the FeatureManager which is the central Togglz component that manages the state of your features. To do so, you have to create a class implementing the `FeatureManagerConfiguration`.

The following example shows a typical FeatureManager configuration:

```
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

Implementing the `FeatureManagerConfiguration` interface requires you to implement three methods. The following list contains a short description of the implementation requirements of each method.

* `getFeatureClass()`: This method is used to tell Togglz about your feature enum. Just return the class of the enum here.
* `getFeatureStateRepository()`: This method must return the feature state repository which is responsible to persist the state of features (is a feature enabled or disabled, for which users is it enabled, etc.)
* `getFeatureUserProvider()`: This method returns a provider class that is responsible to tell the FeatureManager which is the *current user*.
