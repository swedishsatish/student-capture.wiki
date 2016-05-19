The decision was made to go with POSTgreSQL for two reasons: 
Firstly because of the fact that most students in Umeå University have learned to program using this language. 
MySQL is owned by Oracle and has some requirements in order to be used. And secondly, POSTgreSQL is open-source, which means that it is most likely to stay similar in the future. 
The computer “PVTYXA” in the room MC343 was used to install POSTgreSQL, create the database and made it available to any computer that is inside the university network.

The following tutorials were used to install POSTgreSQL, create a database in Ubuntu and to make the database remotely accessible:
* https://www.digitalocean.com/community/tutorials/how-to-install-and-use-postgresql-9-4-on-debian-8
* http://www.cyberciti.biz/tips/postgres-allow-remote-access-tcp-connection.html

### Connect
To connect to the database, type the following on the command line:
psql -h int-nat.cs.umu.se -p 25432 -d postgres_db -U postgres_user -W

### Tables

**USERS**

Contains all relevant information on person.
    
**COURSE**

Contains all relevant information about a course instance.

**PARTICIPANT**

Contains connections between a user to a course, signifying their role/function in the course. Includes an enumeration that defines the possible roles/functions available.

**ASSIGNMENT**

Contains information about an assignment instance and links it to the corresponding course. This does not include the actual assignment, which is stored in the file system. It signifies that an assignment is available. 

**SUBMISSION**

Contains information about a student's submission to an assignment. This does not include the actual submission, which is stored in the file system. A teacher can give feedback to a submission, signified by the insertion of a grade in its respective column. The feedback is also found in the file system.


### Concurrency
Some common problems that we might stumble upon were researched. One of them was the concurrency problem, which means that the database can’t handle many clients making changes at the same time. This issue can be solved using transactions. Transactions is a set of queries that are executed atomically, meaning that if one query fails to execute, then all of the queries in the transaction are stopped and no changes to the database are made. This might need implementation in the future.

### Database tables
[SQL tables location](https://github.com/student-capture/student-capture/blob/Development/database/main/create-db.sql)

![Database tables](http://i.imgur.com/LpKSjau.png)

## API
The API uses the REST interface mention in the [[REST]] section. These are currently available methods.

*/course - POST*

Adds a course to the database. If the course contains a userId it adds that user as a teacher. 

*/course - GET*

Returns a hierarchy of courses, assignments and submissions available to the user.

*/course/{courseId} - GET*

Returns a course with given courseId.

*/course/{courseId} - PUT*

Edits a course with given courseId.

*/course/{courseId} - DELETE*

Removes a course with given courseId from the database.
 

These are the currently available API functions using the database and/or filesystem.
These functions can be found in [DatalayerCommunicator](https://github.com/student-capture/student-capture/blob/Development/src/main/java/studentcapture/datalayer/DatalayerCommunicator.java)

    public Map<String, Object> getGrade(FeedbackModel model)
Fetches grading information about a submission, including grade, grader and date of grading.

    public String createAssignment(AssignmentModel assignmentModel)
This function is responsible for storing an assignment in the database.

    public boolean setGrade(String assID, String teacherID, String studentID, String grade)
Saves a new grade for a submission, along with the ID of the grading teacher.

    public boolean setFeedback(String assID, String studentID, MultipartFile feedbackVideo, MultipartFile feedbackText)
Saves feedback for a student’s submission, either as video, text or both.

    public ResponseEntity<InputStreamResource> getAssignmentVideo(String courseCode, String courseId, String assignmentId)
Fetches a question in the form of a video.

    public ArrayList<String> getAssignmentInfo(int assID)
Returns information about an assignment, including course ID, assignment title, opening datetime, closing datetime, minimum video time, maximum video time, and description.

    public boolean login(String username, String pswd)
Checks if a given user, with username and password, exists in the database.

    public boolean registerUser(String userName, String fName, String lName, String pNr, String pwd)
Registers user, with name, username and password, in the database.  

    public List<SubmissionWrapper> getAllSubmissions(String assignmentID)
Returns a list of all submissions made in response to a given assignment.

    public List<SubmissionWrapper> getAllUngradedSubmissions(String assignmentID)
Returns list of all ungraded submissions made in response to a given  assignment.

    public List<SubmissionWrapper> getAllSubmissionsWithStudents(String assignmentID)

Returns list of all students that are part of the course and their eventual submission (also including students that have not yet made a  submission). 

    public String addSubmission(String courseCode, String courseID, String assignmentID, String userID, MultipartFile video)
Adds a new submission video to an assignment.

public Map<String, Object> getGrade(FeedbackModel model)
Fetches grading information about a submission, including grade, grader and date of grading.

    public String createAssignment(AssignmentModel assignmentModel)
This function is responsible for storing an assignment in the database.

    public boolean setGrade(String assID, String teacherID, String studentID, String grade)
Saves a new grade for a submission, along with the ID of the grading teacher.

    public boolean setFeedback(String assID, String studentID, MultipartFile feedbackVideo, MultipartFile feedbackText)
Saves feedback for a student’s submission, either as video, text or both.

    public ResponseEntity<InputStreamResource> getAssignmentVideo(String courseCode, String courseId, String assignmentId)
Fetches a question in the form of a video.

    public ArrayList<String> getAssignmentInfo(int assID)
Returns information about an assignment, including course ID, assignment title, opening datetime, closing datetime, minimum video time, maximum video time, and description.

    public boolean login(String username, String pswd)
Checks if a given user, with username and password, exists in the database.

    public boolean registerUser(String userName, String fName, String lName, String pNr, String pwd)
Registers user, with name, username and password, in the database.  

    public List<SubmissionWrapper> getAllSubmissions(String assignmentID)
Returns a list of all submissions made in response to a given assignment.

    public List<SubmissionWrapper> getAllUngradedSubmissions(String assignmentID)
Returns list of all ungraded submissions made in response to a given  assignment.

    public List<SubmissionWrapper> getAllSubmissionsWithStudents(String assignmentID)

Returns list of all students that are part of the course and their eventual submission (also including students that have not yet made a  submission). 

    public String addSubmission(String courseCode, String courseID, String assignmentID, String userID, MultipartFile video)
Adds a new submission video to an assignment.