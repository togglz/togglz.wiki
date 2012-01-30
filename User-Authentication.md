User Authentication
===================

In some situations Togglz requires knowledge about the _current user_ that is acting in the application. The two most important reasons for this are:

* Features can be enabled only for specific users. So Togglz requires the _current user_ to tell if a feature is active or not.
* Togglz needs to know which users should be allowed to use the Togglz Admin Console.

The strategy to obtain the current user is represented by the `FeatureUserProvider` interface. You can choose which strategy is used by implementing `FeatureManagerConfiguration.getFeatureUserProvider()` like described in [[Configuration]].

Togglz ships with a number of default implementations for integrating with different user management scenarios. The following section will describe each of them in detail.

ServletFeatureUserProvider
--------------------------

This class is especially useful if your application is integrated with the authentication facilities of your container. It uses `HttpServletRequest.getUserPrincipal()` for obtaining the name of the current user and `HttpServletRequest.isUserInRole()` to check if the user is allowed to configure feature state using the admin console. You can optionally choose which role a user must have by specifying the group name in the constructor. 

The the following implementation of `FeatureManagerConfiguration` for an example:

```java
public class MyTogglzConfiguration implements FeatureManagerConfiguration {

    /* ..... */ 

    @Override
    public FeatureUserProvider getFeatureUserProvider() {
        return new ServletFeatureUserProvider("ADMIN_ROLE");
    }
}
```

ThreadLocalFeatureUserProvider
------------------------------

Many applications are using servlet filters to implement authentication. In these scenarios authentication is typically done for a single request received by the application. If you are using such a pattern for user authentication you can use `ThreadLocalFeatureUserProvider` to tell Togglz about the current user.

This implementation allows to store the current user in a ThreadLocal object for the current request. The only thing you have to do is to set the current user from your filter like this:

```java
@Override
public void doFilter(ServletRequest request, ServletResponse response, FilterChain chain) 
        throws IOException, ServletException {

    String username = ...;
    boolean isAdmin = ...;

    FeatureUser user = new SimpleFeatureUser(username, isAdmin);
    ThreadLocalFeatureUserProvider.setFeatureUser(user);

    try {
        chain.doFilter(request, response);
    } finally {
        ThreadLocalFeatureUserProvider.setFeatureUser(null);
    }

}
```

The register the `ThreadLocaleFeatureUserProvider` in your `FeatureManagerConfiguration` like this:

```java
public class MyTogglzConfiguration implements FeatureManagerConfiguration {

    /* ..... */ 

    @Override
    public FeatureUserProvider getFeatureUserProvider() {
        return new ThreadLocaleFeatureUserProvider();
    }
}
```

SeamSecurityFeatureUserProvider
-------------------------------

This provider implementation offers a very simple way to integrate Togglz with Seam Security. This provider can be used after adding the following dependency to your project:

```xml
<dependency>
  <groupId>de.chkal.togglz</groupId>
  <artifactId>togglz-seam-security</artifactId>
  <version>${togglz.version}</version>
</dependency>
```

To use this `FeatureUserProvider`, register it in your `FeatureManagerConfiguration` like this:

```java
public class MyTogglzConfiguration implements FeatureManagerConfiguration {

    /* ..... */ 

    @Override
    public FeatureUserProvider getFeatureUserProvider() {
        return new SeamSecurityFeatureUserProvider();
    }
}
```

Now implement an authorizer method for `@FeatureAdmin` like this:

```java
public class SeamSecurityAuthorizer {

    @Secures
    @FeatureAdmin
    public boolean isFeatureAdmin(Identity identity) {
        // return true if the current user is allowed to toggle features
    }
    
}
```

SpringSecurityFeatureUserProvider
---------------------------------

This implementation provides a way to integrate Togglz with Spring Security. To use this provider you have to add the following dependency to your project.

```xml
<dependency>
  <groupId>de.chkal.togglz</groupId>
  <artifactId>togglz-spring-security</artifactId>
  <version>${togglz.version}</version>
</dependency>
```

To configure Togglz to use this provider, add it to your `FeatureManagerConfiguration`. Please note that you have to specify an authority name in the constructor of the class. Users with this authority will automatically be able to perform Togglz administration tasks.

```java
public class MyTogglzConfiguration implements FeatureManagerConfiguration {

    /* ..... */ 

    @Override
    public FeatureUserProvider getFeatureUserProvider() {
        return new SpringSecurityFeatureUserProvider("ADMIN_AUTHORITY");
    }
}
```