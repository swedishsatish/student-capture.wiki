The assignment resource is used for storing and retrieving assignments. When a teacher creates an assignment, or when a user fetches information about an assignment, this resource is used.

# User guide
As a teacher, simply enter the title, description, time requirements etc. and press ??? to record the assignment video. Finally press ??? to submit the assignment. The assignment will then be saved and will be available in the left hand side navigation menu.
...TODO: Rätt?...

# Developer guide
...TODO: retrieving and sending JSON-data, CourseContent is used...
## Front-end
...TODO: two steps: configurations and recording of a video...

## Back-end
...TODO: AssignmentResource, AssignmentModel, AssignmentDAO...
...TODO: AssignmentResource: four requestmappings: POST and GET of configurations, POST and GET of video...

## Database and file system
...TODO: stores video and description in file system, stores remaining configurations in database
