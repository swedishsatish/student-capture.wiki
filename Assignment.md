The assignment resource is used for storing and retrieving assignments. When a teacher creates an assignment, or when a user fetches information about an assignment, this resource is used.

# Creating an assignment
## User guide
As a teacher, simply enter the title, description, recap, time requirements etc. and press _RECORD_ followed by _STOP_ to record the assignment video. Finally press _SUBMIT_ to submit the assignment. The assignment will then be saved and will be available in the left hand side navigation menu.

## Developer guide
### Front-end
...TODO: two steps: configurations and recording of a video...
...TODO: JSON-data, CourseContent...

### Back-end
The assignment resource is divided into three main components, namely: _AssignmentResource_, _AssignmentModel_ and _AssignmentDAO_.

:+1: 
...TODO: AssignmentResource: four requestmappings: POST and GET of configurations, POST and GET of video...

### Database and file system
The assignment video, the description of the assignment and the recap of the assignment is stored in the file system. The remaining configurations are stored in the database, where a unique assignment id is generated to the corresponding assignment.
