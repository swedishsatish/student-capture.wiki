# As a teacher I want to be able to create an assignment 

## Target audience
This technical documentation is directed towards both the customer and users with a brief non-technical description of the solution, and towards other developers with a more in-depth technical description of the solution.

## A brief non technical description of the solution 
A website was created where the teacher can specify the details about the assignment. The teacher can fill out the assignments title, description, start time of the assignment, when the assignment can last be turned in, minimum recording time and maximum recording time.

Whenever the teacher want to submit the assignment the submit button can be pressed. When that happens the assignment gets sent to the server which communicates with database. The database will then save the information that the teacher has specified about the assignment. A more detailed description is described under “A detailed description of the solution”.

## Interaction and graphical design 
Interaction by the user is provided by a single web page where a teacher can enter and submit settings about an assignment, as can be seen in the figures below. To confirm that an assignment has been created, a simple web page is displayed after the teacher submits the settings containing a confirmation message with the created assignments id.

![](https://github.com/student-capture/student-capture/blob/Development/img/FormForAssUnfilled.png)
Figure 1: Create Assignment form before filled fields.

![](https://github.com/student-capture/student-capture/blob/Development/img/FormForAssFilled.png)
Figure 2: Create Assignment form after filled fields.

## A description of the implementation
To make this User story work we have used 3 modules, the front-end module, the web server module and the database module. The communication between these modules are done via a RESTful HTTP protocol that carries JSON data. 

```
{ “title” : “TheTitle”, 
“Info” : “Assignment info”, 
“minTimeSeconds” : 0,
“maxTimeSeconds” : 320,
“startDate” : “2016-10-01T10:00”,
“endDate” : “2016-10-02T10:00”,
“published” : true  };
``` 
Figure 3: Format of JSON

The JSON format corresponds to the AssignmentModel class that can be found in src/main/java/studentcapture/assignment/AssignmentModel.java. This way SpringMVC can automatically transform the JSON object to a Java object. After receiving the data from the client the web server controller forwards it to the data layer communicator in the same way. The web server controller and data layer doesn’t necessarily need to communicate via HTTP but it is designed this way so that the system can be distributed. Lastly the data layer prepares a statement and sends it to the database. The database then stores the information about the assignment and generates an id that is then returned all the way back to the client. The different components of what the solution uses, and how these communicate with each other, can be seen in the figure below.

![](https://github.com/student-capture/student-capture/blob/Development/img/Squad2_Sprint2_flow.png)

Figure 4: A simple UML diagram that illustrates how the system behaves.

## Missing functionality
As of 2016-05-04 there is some missing functionality before the user story can be considered fully done. The part of the user story that remains until the next sprint is to be able to upload a description with study material and the actual video containing the assignment question. These requirements has been postponed to the next sprint as other squads has been working on similar functionalities that can later be used, and that time was scarce.

## Code
All code can be found at https://github.com/student-capture/student-capture, where filepaths to the specific components can be seen below.

### Client filepath:
This is mainly located at: studentcapture/resources/static/src/courseContent.js

### Web server filepath:
studentcapture/assignment/AssignmentController.java
studentcapture/assignment/AssignmentModel.java

### Web server tests:
test/java/assignment/AssignmentModelTest.java

### Datalayer filepath:
studentcapture/datalayer/DatalayerCommunicator.java
studentcapture/datalayer/database/Assignment.java

### Datalayer tests:
Several tests that tests the usage of the database has been constructed, but will not be included as they use the production database directly. These tests will be modified in the future to either use mock objects or work against a dummy database to be able to be run anytime by anyone without using the real database.