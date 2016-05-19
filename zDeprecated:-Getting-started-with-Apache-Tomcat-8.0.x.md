Getting started with Apache Tomcat 8.0.x 
========================================

The [tomcat-example repository](https://github.com/student-capture/tomcat-example/) contains a guide that gives a 
step-by-step introduction to using Tomcat
and changing its behaviour to suit your needs through the use of
custom servlets. This information is IDE-agnostic. Note that
the hotkeys are IntelliJ hotkeys.

The guide begins by providing a step-by-step introduction for how to set-up your
own local instance of a Tomcat server using IntelliJ Ultimate Edition
2016.1 as your IDE.

At the end of the guide you will be able to receive query
parameters through the URL address bar (in other words an `HTTP GET`
request) in your browser, i.e.  given the URL

```
http://localhost:8080/banana?answer=42
```

you will be able to retrieve the `answer` parameter and its
value and getting access to the entire URI (including the banana text).

Lastly we will accept user-input through standard HTML input
fields which is sent to us through the `HTTP POST` request method
and echo it back to the end-user.

For reference you will find the source code created at the end of the
project in the
[TomcatExample](https://github.com/student-capture/tomcat-example/tree/master/TomcatExample)
directory.

**Note:** The guide makes heavy use of images, and you may have a
different theme set for your IntelliJ installation. If you like this
color scheme it is called Dracula and is available by default.

**Note:** In production you should sanitize HTML and user-input using
a third-party library such as the
[OWASP Java HTML sanitizer](https://www.owasp.org/index.php/OWASP_Java_HTML_Sanitizer_Project).
We will skip this pre-requisite and roll our own sanitizer in the guide
to save you the up-front time investment.