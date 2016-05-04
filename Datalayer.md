## Database

The decision was made to go with POSTgreSQL for two reasons: 
Due to the fact that most students in Umeå University have learned to program using this language. 
MySQL is owned by Oracle and has some requirements in order to be used. On the other hand, POSTgreSQL is open-source, which means that it is most likely to stay similar in the future. 
The computer “PVTYXA” in the room MC343 was used to install POSTgreSQL, create the database and made it available to any computer that is inside the university network.

The following tutorials were used to install POSTgreSQL, create a database in Ubuntu and to make the database remotely accessible:
* https://www.digitalocean.com/community/tutorials/how-to-install-and-use-postgresql-9-4-on-debian-8
* http://www.cyberciti.biz/tips/postgres-allow-remote-access-tcp-connection.html

### Connect
To connect to the database, write the following on the command line:
psql -h int-nat.cs.umu.se -p 25432 -d postgres_db -U postgres_user -W

### Tables

**USERS**

Contains all relevant information on person.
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
[SQL tables location](https://github.com/student-capture/student-capture/blob/database_filesystem/api/database/dataTables.txt)

![Database tables](http://i.imgur.com/LpKSjau.png)

## API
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

## Filesystem
   --5DV151 (Course code)
   |
   |--VT16 (Course ID char)
   | |
   | |--assignment01 (assignment id integer)
   | |  |
   | |  |--assignment.avi
   | |  |
   | |
   | |--assignment02 (assignment id)
   | |  |
   | |  |--assignment.avi
   | |  |
   | |
   | |--student22 (students id number)
   | |  |
   | |  |--submitted01 (answers for student to assignment 01)
   | |  |  |
   | |  |  |--ans.avi
   | |  |  |--feedback.avi
   | |  |  |--feedback.txt
   | |  |  |
   | |  |
   | |  |--submitted02
   | |  |  |
   | |  |  |--ans.avi
   | |  |  |
   | |  |
   | |  
   | |--student23 (students id number)
   | |  |
   | |  |--submitted02 
   | |  |  |
   | |  |  |--ans.avi
   | |  |  |--feedback.avi
   | |  |  |--feedback.txt
   | |  |  |
   | |  |
   | |
   |


The database should know very little or nothing about the filesystem,
thus we have created a tree structure that is based on information that the database
holds. 

From the table "course", there should exist a column that holds the course code,
this will act as our root folder name for the course on the filesystem. 

Within the course code folder there should exist subdirectories that represent 
which term the course is at, we call this courseID that exist in table "course". This folder will contain the material for that course 
at that term. 

Inside course ID we have two different types of folders, namely a student folder and an assignment folder.
the name for the student folder should include the students id from table submission, respectively as for the assignment folder. 

Every assignment folder should contain one assignment. And every student folder should have one folder for every
assignment, called "submitted" combined with assignment id for every submission they do for an assignment. This folder contains 
answer from student and if any feedback from the teacher. 


Please note that we need to add some modification, in order to follow this structure names literally. But the basics are implemented. 