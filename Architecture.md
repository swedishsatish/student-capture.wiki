1. #Web layer

The different components in the web layer is described below. 

##UI

The picture below describes the different views and the components that can exist within these. The information flow through the different layers is also shown in the figure below. This flow corresponds to the dotted lines and the white boxes are examples of possible web pages.

##Mobile devices
Mobile devices will only (if at all) be supported through the web interface and not through dedicated apps.

2. #Service Layer

The service layer is composed of a webserver along with a number of application servers. The webservers provide a unified front to the user and hides the underlying design of the system.

##Webserver
The webserver will handle requests for the static content of the web page. Requests that require a application based service will be distributed to the application servers. The webserver will also provide load balancing among the application servers.

##Applikations-server
The application server will handle the logic behind the service requested by the user. One or more application servers are connected to the webserver and provide the back bone of the system.

The application server executable will provide a number of services, however the webserver will handle load balancing between the server and enable the possibility of dedicated servers handling a certain type of request. Meaning that dedicated servers handling only video requests can be set up if required to improve performance.

An HTTPS based communication will be used between the user and the service layer.

##Services
Preliminary services with brief descriptions:
