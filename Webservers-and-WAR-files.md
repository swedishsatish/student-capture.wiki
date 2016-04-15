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

# Creating a WAR-file
To run a snippet of code someone has written, it needs to be converted into a WAR-file, below is shown how this is done both from the Spring framework and how to create it "manually".

## Create it from Spring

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