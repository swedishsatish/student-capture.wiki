# Introduction

This page explains the architecture of the system. Its structure and all of its layers. As a developer, it is recommended to read this thoroughly to get a sense of how the system works. 

# Architecture Description
The system is composed of three main parts; 
* The **Graphical User Interface** *via a web browser*
* The **Resource Layer** 
* The **Data layer** 

### 1 GUI
The different components in the web layer is described below. 

#### 1.1 Wep page
The web page is built by two main HTML files. The first is the login page and the second is the application when the user is logged in. The page is structured with a left navigation menu and a top bar. The parts that will re-render when selecting to view different content is the center container on the page. This will render using ReactJS. Dynamic data will be read through calls to the resource layer over https. 

#### 1.2 Mobile devices
Mobile devices will only (if at all) be supported through the web interface and not through dedicated apps.

### 2 Resource Layer

The resource layer is composed of a webserver along with a number of application servers. The webserver provide a unified front to the user and hides the underlying design of the system.

![](https://raw.githubusercontent.com/student-capture/student-capture/Development/img/NyArk.png)

#### 2.1 Webserver
The webserver will handle requests for the static content of the web page. Requests that require an application based resource will be distributed to the application servers. The webserver will provide load balancing among the application servers.

#### 2.2 Application-server
The application server will handle the logic behind the resource requested by the user. One or more application servers are connected to the webserver and provide the back bone of the system.

The application server executable will provide a number of resources, however the webserver will handle load balancing between the servers and enable the possibility of dedicated servers handling a certain type of request. Meaning that dedicated servers handling only video requests can be set up to improve video retrieving or storing performance.

The resource-layer provides a [[REST]] API used for the communication between the user and the resource layer.

#### 2.3 Resources
Information regarding each individual resource can be found on [[Resource Layer]]. 

### 3 Data layer

The data layer consists of a database and a file server. 

#### 3.1 Database
Contains information about all the users, courses, exams and submission that exists within the system. Bigger files such as a video or text files are stored in the file server separate to the database.

#### 3.2 File server
The file server stores larger pieces of information such as video files. This could be answers to an examination or the teachers video feedback to the student. The file server will run a distributed file system. This service keeps track of where files are stored and distributes the workload accordingly. 

The file server can be basic in functionality but has high requirements regarding integrity and data security.

## Decisions regarding programming languages and frameworks
During the design process of the architecture multiple spikes has been made by the different squads to motivate which frameworks and tools are to be used.

![](https://raw.githubusercontent.com/student-capture/student-capture/Development/img/fysisk vy.png)

### User interface
The framework for construction the browser’s graphical user interface is preliminarily React and Materialize (for HTML, CSS and JavaScript).

### Resource layer
For simplicities sake Java has been chosen as the primary programming language for the service layer. The application will be contained in a single Web ARchive (WAR), consisting of several Servlets. The goal is to produce a single executable file that can be deployed to an application server such as tomcat.
The webserver used for distributing requests among the application servers will be Apache.

### Data layer
The file server system is preliminarily MooseFS, and the preliminarily database management system (DBMS) is PostgreSQL.

