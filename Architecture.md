# 1 Web layer

The different components in the web layer is described below. 

## 1.1 UI

The picture below describes the different views and the components that can exist within these. The information flow through the different layers is also shown in the figure below. This flow corresponds to the dotted lines and the white boxes are examples of possible web pages.

![](https://raw.githubusercontent.com/student-capture/student-capture/Development/img/flöde.png)

## 1.2 Mobile devices
Mobile devices will only (if at all) be supported through the web interface and not through dedicated apps.

# 2 Service Layer

The service layer is composed of a webserver along with a number of application servers. The webservers provide a unified front to the user and hides the underlying design of the system.

![](https://raw.githubusercontent.com/student-capture/student-capture/Development/img/logisk vy.png)

## 2.1 Webserver
The webserver will handle requests for the static content of the web page. Requests that require a application based service will be distributed to the application servers. The webserver will also provide load balancing among the application servers.

## 2.2 Application-server
The application server will handle the logic behind the service requested by the user. One or more application servers are connected to the webserver and provide the back bone of the system.

The application server executable will provide a number of services, however the webserver will handle load balancing between the server and enable the possibility of dedicated servers handling a certain type of request. Meaning that dedicated servers handling only video requests can be set up if required to improve performance.

An HTTPS based communication will be used between the user and the service layer.

## 2.3 Services
Preliminary services with brief descriptions:

* Video in
    - Receive a video and buffer it
    - Upload the video to the FS
    - Write information to the DB where to find the video
* Video out
   - Get an assignment from the DB
   - Fetch video (question, answer or feedback) from the FS
* LTI-communication (login, authorization)
* DB-communication
    - Create an assignment (teacher)
    - Fetch information
* FS-communication
     - Keeps track of all file servers and files on them.
* Log In
    - Login with an external login tool (that can adapt to different environments).
* Web-content
    - Static web-content.
* User Info & Course Info
    - Gather information about user and course.
    - Write it to the database and file server.

# 3 Data layer

The data layer consists of a database and a file server. 

## 3.1 Database
Contains information regarding which user has submitted an answer to a certain exam, along with a file path to where the video file can be found. The videos are stored on a file server separate to the database. This also contains information about all the questions published by teachers.

## 3.2 File server
The file server stores larger pieces of information such as video files. This could be answers to an examination or the teachers video feedback to the student. The file server will run a distributed file system. This service keeps track of where files are stored and distributes the workload accordingly. 

The file server can be basic in functionality but has high requirements regarding integrity and data security.

# 4 Decisions regarding programming languages and frameworks
During the design process of the architecture multiple spikes has been made by the different squads to motivate which frameworks and tools are to be used.

![](https://raw.githubusercontent.com/student-capture/student-capture/Development/img/fysisk vy.png)

## 4.1 User interface
The framework for construction the browser’s graphical user interface is preliminarily React and Materialize (for HTML, CSS and JavaScript).

## 4.2 Service layer
For simplicities sake Java has been chosen as the primary programming language for the service layer. The application will be contained in a single Web ARchive (WAR), consisting of several Servlets. The goal is to produce a single executable file that can be deployed to an application server such as tomcat.
The java application will be deployed on a application server, preliminarily Tomcat. The webserver used for distributing requests among the application servers will be Apache.

## 4.3 Data layer
The file server system is preliminarily MooseFS, and the preliminarily database management system (DBMS) is PostgreSQL.

