# Why chose Tomcat over Jetty?
We in group 4 has come to the conclusion that the difference between Tomcat and Jetty is not that large, at least in the sense how you start it up and use it. So we would say that any of these two server will suffice, but since some other groups have started to look into Tomcat and this is what was presented at the architecture presentation, we have decided that Tomcat will be the web server we will use and keep spiking on.

# How to start a Tomcat server
1. Download the latest _Apache Tomcat_ distribution.
<http://tomcat.apache.org/download-90.cgi>
2. Extract into any preferred folder.
3. Enter the folder the Apache Tomcat extracted into. From there, open the bin folder:
    - _> APACHEHOME/bin_
    - Run _catalina.sh_ to set parameters or use the simpler _startup:sh_:
    - Alt 1) _>./catalina.sh run_
    - Alt 2) _>./startup.sh_
    - If you get permission denied, change permissions with _chmod_
4. If successful, the output says: _Tomcat started_
5. If start was successful, open your browser and enter _localhost:8080_. The Tomcat server welcome page should now be visible.
6. To shut down the server, make sure you are still in _APACHEHOME/bin_ and run the script _shutdown.sh:_
    - _>./shutdown.sh_
    - If you get permission denied, change permissions with _chmod_

# How to start your Spring-project in Eclipse
## Spring
First of all a introduction to spring can be found here: https://docs.spring.io/spring/docs/current/spring-framework-reference/html/overview.html
## Start a simple Hello World local host

1. Start Eclipse Luna (4.4).

2. You may have to update your "Maven Integration for Eclipse (Luna) 1.5.0" plugin before you do any further stages. You do this in _Help -> Eclipse Marketplace_ and search for Maven and in that list the plugin will show and you can update it.

3. Download Spring IDE plugin to eclipse from _Help -> Eclipse Marketplace_. Search for spring and install Spring IDE.

4. Create New Spring project from _File -> New -> Other_. Search for Spring and chose Spring Starter Project. 

5. Set the name: capture, Group: capture.config, Package: capture.config. Select War in the Packaging selector.

6. Press Next, Next, Finish.

7. Create a new class in The capture.config package under the Java Resources folder in _src/main/java_ named HelloWorldController containing:
```java
package capture.config;

import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class HelloWorldController {
    @RequestMapping("/helloworld")
    public String hello(@RequestParam(value="name", defaultValue="World") String name) {
        return "Hello" + name;
    }
}
```
8. Open a terminal and go to the root of the project. In this folder there should be a file called _pom.xml_. From this folder run _mvn spring-boot:run_ from the terminal.

9. This may install some files and then starts a webserver.

10. Go to _http://localhost:8080/helloworld_ and there should be a text Hello World.

# Creating a WAR-file
To run a snippet of code someone has written, it needs to be converted into a WAR-file, below is shown how this is done both from the Spring framework and how to create it "manually".

## Create it from Spring project

1. Run the command "mvn package" from the root of the project, the folder with the pom.xml file.

2. This creates a .War file in the src folder.

## Create it manually
You need a file structure which can be created with `mkdir -p nameOfApp/WEB-INS/{classes,lib}`. In the first directory any static content should be placed such as standard .html files. In the `classes` directory is any .class files and the .jar files are located in the `lib` directory.
```
nameOfApp
├── StaticContet.html
└── WEB-INF
    ├── classes
    │   ├── SomeCompiledClass.class
    │   ├── SomeCompiledServlet.class
    │   └── ...
    ├── lib
    │   ├── YourJarStuff.jar
    │   └── ...
    └── web.xml
```
As shown above there should also be a `web.xml` inside the `WEB-INF` directory. It will contain information about the webapp and direct certain urls to specific servlets. In the short example below the file directs the url `some.domain/nameOfApp/firstStuff` will direct any requests to the `SomeCompiledClass` servlet. More information on the elements of the file can be found [here](https://docs.oracle.com/cd/E13222_01/wls/docs81/webapp/web_xml.html)
```
<web-app>

<servlet>
    <servlet-name>example</servlet-name>
    <servlet-class>SomeCompiledClass</servlet-class>
</servlet>

<servlet-mapping>
    <servlet-name>example</servlet-name>
    <url-pattern>/firstStuff</url-pattern>
</servlet-mapping>

</web-app>
```

To package this as a .war file open a terminal in the `nameOfApp` directory and type `jar -cvf my_web_app.war *`.

# Run your WAR-file in Tomcat
If there is a server up and running you only need to add the .war-file to the `webapps` directory and it should work without any restart of the server.

# Usage of mod_proxy_balancer
We have not looked into this that much, but with a quick Google search we found a page that described how to set this up. This is something we have not had the time to test, but it seems that it is not the most difficult task, although we don't know. Here is the link to the blog post: <https://blogs.oracle.com/oswald/entry/easy_http_load_balancing_with>

# Hot swap code in spring project
When changes are made the server must be restared. By replacing the plugin tag in the build and plugins tag in the pom.xml file with the following this can be avoided. This only works for small changes.
```xml
<plugin>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-maven-plugin</artifactId>
    <dependencies>
        <dependency>
            <groupId>org.springframework</groupId>
            <artifactId>springloaded</artifactId>
            <version>1.2.0.RELEASE</version>
        </dependency>
    </dependencies>
</plugin>  
```

#Better structure

To be able to create package for controller/model create a class in the config package called Appconfig with the following content:
```java
package capture.config;

import org.springframework.context.annotation.ComponentScan;
import org.springframework.context.annotation.Configuration;
import org.springframework.web.servlet.config.annotation.EnableWebMvc;

@Configuration
@EnableWebMvc
@ComponentScan(basePackages = {"capture.controller"})
public class AppConfig {
}
```

More packages can be added here with comma separated named example @ComponentScan(basePackages = {"capture.controller", "capture.controller"}). All packages doesn't have to be added here, only those that have some classes that are receiving http.
