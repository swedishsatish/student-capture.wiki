The project utilizes a REST API to provide resources for the end-user. The resources can be everything from an assignment object to a module that can store the users videos in the system. These API's are called by the Front end with HTTP requests to either present the resource or add/update the resource.
##What is a resource
A resource is either data or a service available to the user via the REST interface. A resource is represented by a REST-controller, a DataAccessObject and a model.

##Overview
An overview of the system design can be found here [[Architecture]]  

##REST-controllers
The rest-controllers maps a certain URI to a resource.
For more information about REST and the project usage of rest see [[REST]]

##DataAccessObjects
DataAccessObjects or DAO's are classes responsible for talking to the database.
They send queries, creates a new object and fills the object with the information returned from the database.
For more information about DAO visit [Data Access Object](https://en.wikipedia.org/wiki/Data_access_object)
For documentation about the projects DAO implementation see [[Data layer]]

##Models
The models are simple information objects which is what the DAO creates and REST-controllers presents.

##Resource API's
To learn more about a specific API follow:  
* [[Submission]]  
* [[Assignment]]  
* [[Course]]  
* [[User]]  
* [[Participant]]  
* [[Video]]
* [[Settings Resource]]
* [[Hardware Test]]