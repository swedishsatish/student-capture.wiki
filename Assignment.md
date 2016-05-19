The assignment resource is used for storing and retrieving assignments. When a teacher creates an assignment, or when a user fetches information about an assignment, this resource is used.

# Creating an assignment
## User guide
As a teacher, simply enter the title, description, recap, time requirements etc. and press _RECORD_ followed by _STOP_ to record the assignment video. Finally press _SUBMIT_ to submit the assignment. The assignment will then be saved and will be available in the left hand side navigation menu.

## Developer guide
### Front-end
...TODO: two steps: configurations and recording of a video...
...TODO: JSON-data, CourseContent...

### Back-end
The assignment resource is divided into three main components, namely:
* _AssignmentRescource_ which is a REST controller, which can be seen along with a brief description of each mapping in the [[REST]] chapter,
* _AssignmentModel_ which is the model that corresponds to an assignment,
* and lastly _AssignmentDAO_ which is responsible for communication with the database and the file system.

...TODO: överflödigt? nämn väl i [[Resource Layer]]...

### Database and file system
The assignment video, the description of the assignment and the recap of the assignment is stored in the file system. The remaining configurations are stored in the database, where a unique assignment id is generated to the corresponding assignment.
