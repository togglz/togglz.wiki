Admin Console
=============

Togglz comes with an embedded admin console that allows you to enable or disable features and edit the user list associated with every feature. The following screenshot shows the main page of the console.

![admin-console](http://i.imgur.com/nUflJ.png)  

To enable the Togglz admin console, add the following dependency to your `pom.xml`:

```
<!-- Togglz Admin Console -->
<dependency>
  <groupId>de.chkal.togglz</groupId>
  <artifactId>togglz-console</artifactId>
  <version>${togglz.version}</version>
</dependency> 
```

If you deploy your application to a Servlet 3.0 container, you won't have to do any further configuration. If your container doesn't support Servlet 3.0, you will have to add the `TogglzConsoleServlet` to your `/WEB-INF/web.xml` like this:

```
<servlet>
  <servlet-name>TogglzConsoleServlet</servlet-name>
  <servlet-class>de.chkal.togglz.console.TogglzConsoleServlet</servlet-class>
</servlet>
<servlet-mapping>
  <servlet-name>TogglzConsoleServlet</servlet-name>
  <url-pattern>/togglz/*</url-pattern>
</servlet-mapping>
```

The admin console will be available in a virtual path named `togglz` within you application. So if you application is deployed to a context path named `myapp` within the container, you will have to use the following URL: [http://localhost:8080/myapp/togglz/](http://localhost:8080/myapp/togglz/)

