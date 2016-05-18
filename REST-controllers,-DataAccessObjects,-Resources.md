#REST-controllers, DataAccessObjects, Models and You!

The project and its resources utilizes a REST API to present resources for the end-user. The resources can be everything from a assignment to certain users. These API's are called by the Front end with HTTP requests to either present the resource or add/update the resource. 
A overview of the projects API can be found here [[Architecture]]  

##REST-controllers
The rest-controllers maps a certain page to a method and returns a JSON.
For more information about REST visit [Representational state transfer](https://en.wikipedia.org/wiki/Representational_state_transfer)  
For more information about the projects REST implenetation see [[REST]]

##DataAccessObjects
DataAccessObjects or DAO's are classes responsible for talking to the database.
They send queries, creates a new object and fills the object with the information returned from the database.
For more information about DAO visit [Data Access Object](https://en.wikipedia.org/wiki/Data_access_object)
For documentation about the projects DAO implementation see [[Data layer]]

##Models
The models are simple information objects which is what the DAO creates and REST-controllers presents.

##API's
To learn more about a specific API follow:  
[[Submission]]  
[[Assignment]]  
[[Course]]  
[[User]]  
[[Participant]]  
