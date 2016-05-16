#The feedback module

The feedback module is responsible for how feedback is handeled in the system.
The two main features in the module is for a teacher to leave feedback for a submission to the system, and for the student to retrieve the feedback from the system(From a previously finished assignment).  

##FeedbackController

The FeedbackController is reached by a HTTP request. It then depends on what the user wants to accomplish.
 
###Feedback in
The feeback controller is responsible for putting the feedback given by the teacher in the database and filesystem. To access this feature the user sends a HTTP POST request, if the user is a teacher the user will be permitted to store the feedback linked to a certain student and assignment.

###Feedback out
The feedback controller is responsible to handle a request from the client and to respond with a JSON with the feedback if there is any. To access this feature the user sends a HTTP GET request, if the user is a student which is registered on the appropriate course and the assignment is open the submission will be saved linked to the user and the assignment.

##DatalayerCommunicator
The DatalayerCommunicator is the API which controller classes speaks to when accessing the database or the filesystem.
It is reachable by internal HTTP requests in which it responds with JSON objects.
Too learn more, visit [[Datalayer]]

##Future development
- Check of user permission
- Validation of the user identity
- Check input for harmful content (tags and scripts)
