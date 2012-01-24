Usage
=====

If you followed the preceding chapters, you are now ready to actually use Togglz:

Java Code
---------

Checking if a feature is active or not from Java code is straight forward. Just call the `isActive()` method on the corresponding enum.

```java
if (MyFeatures.HOT_NEW_FEATURE.isActive()) {
  // do cool new stuff here
}
```

You see that checking the feature state is very easy. You don't have to lookup any objects or something like this. Just call a regular method on the enum and you are done! :)

JSF integration
---------------

To be able to use the JSF integration of Togglz, add the following module to your pom:

```
<!-- JSF integration -->
<dependency>
  <groupId>de.chkal.togglz</groupId>
  <artifactId>togglz-jsf</artifactId>
  <version>${togglz.version}</version>
</dependency> 
```

The JSF integration provides a very simple way to render page content depending on whether a feature is active or not:

```
<h:panelGroup rendered="#{features['FEATURE_ONE']}">
  <!-- Some part of the page required for FEATURE_ONE -->
</h:panelGroup>
```
