The assignment resource is used for storing and retrieving assignments. When a teacher creates an assignment, or when a user fetches information about an assignment, this resource is used.

# Creating an assignment
## User guide
As a teacher, simply enter the title, description, recap, time requirements etc. and press _NEXT_ to move on to recording the assignment video. To record the assignment video, simply press _RECORD_ followed by _STOP_. Finally press _SUBMIT_ to submit the assignment. The assignment will then be saved and will be available in the left hand side navigation menu.

## Developer guide
### Front-end
The assignment is created in two steps:
The teacher first specifies the title, description, recap, and general settings for the assignment. The data is validated to make sure that start- and end-dates, answer length etc. are valid.

When this is done, the teacher can then record a video question. The video can be reviewed and remade before it is saved to the system. 

The assignment will not be visible to students before the publish date.

Communication between frond-end and back-end is achieved with a RESTful HTTP protocol that carries JSON data in a special format, as can be seen below with an example:
```
{ "title":"TheTitle",
  "Info":"Assignment Info",
  "videoIntervall":
  { "minTimeSeconds":0,
    "maxTimeSeconds":320},
  "assignmentIntervall":
  { "startDate":"2016-10-01 10:00:00",
    "endDate":"2016-10-02 10:00:00",
    "published":"2016-10-01 10:00:00"},
  "scale":"U_O_K_G",
  "recap":"recap"
};
```
Note that this JSON format only contains the configurations and video, and thus not the video as it is sent separate as a _MultipartFile_. The JSON format corresponds to the AssignmentModel class, so that SpringMVC can automatically transform the JSON object into a Java object to work with. The server then stores the information about the assignment in the database which also generates an assignment id that is then returned all the way back to the client.

### Back-end
The assignment resource is divided into three main components, namely _AssignmentRescource_, _AssignmentModel_ and _AssignmentDAO_. Descriptions of these types of components can be found at the [[Resource Layer]] chapter. 

### Database and file system
The assignment video, the description of the assignment and the recap of the assignment is stored in the file system. The remaining configurations are stored in the database, where a unique assignment id is generated to the corresponding assignment.

### Tests
Unit tests for the _REST api_, database handling and various small components have been developed in the _TDD_ approach. Further more, integration tests have been performed to confirm that all functionalities work as intended. These integration tests are:

* After entering valid data and recording an assignment video, the assignment should be created and an message displaying that the creation succeeded should be displayed.
* After entering invalid data and trying to move on to record an assignment video, an error message should be displayed and you should be forced to correct these invalid input to move on.
* * Invalid data can be one or more of these situations:
* * * _End date_ before _start date_,
* * * _Start date_ before _publish date_,
* * * _Publish date_ before _current date_ (this can't even be chosen in the GUI),
* * * _Min time_ greater than _max time_,
* * * _Min time_ is equal to _max time_,
* * * _Min time_ is negative,
* * * _Max time_ is zero.

# Editing an assignment
Editing an assignment works pretty much the same as creating an assignment, but with minor differences of course. The small differences are shown below.

## User guide
Accessing the edit page for editing an assignment can be reached with _EDIT ASSIGNMENT_ in the menu for a specific assignment. All already existing data about the assignment is here filled in each respective field, and can be modified if the user so desires.

## Developer guide
### Front-end
No obvious big differences exists between creating and editing an assignment in the frond-end except for what is mentioned
in the user guide.

### Back-end
The main difference here is that _PUT_ methods is used instead of _POST_ methods in _AssignmentRescource_, and the modifications to the handling of the database and the file system which can be seen below.

### Database and file system
The assignment video, the description of the assignment and the recap of the assignment is simply overwritten in the file system. The remaining configurations are also simply updated in the database.

### Tests
The main difference here is that another integration test is added, namely:
* In the start of editing an assignment, the previous configurations is properly loaded in to each corresponding fields.