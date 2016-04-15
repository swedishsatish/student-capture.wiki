#1. Web layer

The different components in the web layer is described below. 

##1.1UI

The picture below describes the different views and the components that can exist within these. The information flow through the different layers is also shown in the figure below. This flow corresponds to the dotted lines and the white boxes are examples of possible web pages.

##1.2Mobile devices
Mobile devices will only (if at all) be supported through the web interface and not through dedicated apps.

#2. Service Layer

The service layer is composed of a webserver along with a number of application servers. The webservers provide a unified front to the user and hides the underlying design of the system.

##2.1 Webserver
The webserver will handle requests for the static content of the web page. Requests that require a application based service will be distributed to the application servers. The webserver will also provide load balancing among the application servers.

##2.2 Applikations-server
The application server will handle the logic behind the service requested by the user. One or more application servers are connected to the webserver and provide the back bone of the system.

The application server executable will provide a number of services, however the webserver will handle load balancing between the server and enable the possibility of dedicated servers handling a certain type of request. Meaning that dedicated servers handling only video requests can be set up if required to improve performance.

An HTTPS based communication will be used between the user and the service layer.

##2.3 Services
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
Web-content
Static web-content.
User Info & Course Info
Gather information about user and course.
Write it to the database and file server.


