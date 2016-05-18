This page describes the structure of the data storage, which exists of a MooseFS filesystem for storage of video files and POSTgreSQL database for storage of other relevant information.

The database is built from the following tables: Users, Participant, Course, Submission and Assignment.

The filesystem is structured as follows: Course -> Term -> Assignment -> StudentSubmission

## Database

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
    5DV151 (Course code)
    |--VT16 (Course ID char)
    |  |--assignment01 (assignment id integer)
    |  |  |--assignment.avi
    |  |--assignment02 (assignment id)
    |  |  |--assignment.avi
    |  |--student22 (students id number)
    |  |  |--submitted01 (answers for student to assignment 01)
    |  |  |  |--ans.avi
    |  |  |  |--feedback.avi
    |  |  |  |--feedback.txt
    |  |  |--submitted02
    |  |  |  |--ans.avi
    |  |--student23 (students id number)
    |  |  |--submitted02 
    |  |  |  |--ans.avi
    |  |  |  |--feedback.avi
    |  |  |  |--feedback.txt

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

### FileSystemInterface
FileSystemInterface is the java class used for fetching and storing information in the filesystem.

**Path:** /student-capture/src/main/java/studentcapture/datalayer/filesystem/FilesystemInterface.java.



    public FileInputStream getAssignmentVideo(String courseCode,String courseId,String assignmentId)
Method gets the video for an assignment (video created by teacher)


    public FileInputStream getStudentVideo(String courseCode, String courseID,String assignmentID, String userID)
Method gets the student video


    public FileInputStream getAssignmentDescription(String courseCode, String courseId, String assignmentId)
Method returns assignment description

    public boolean storeFeedbackText(String courseCode, String courseId,String assignmentId, String userId)
Method stores feedback teachers (in text) for a students submission   

    public boolean storeFeedbackVideo(String courseCode, String courseId,String assignmentId, String userId)
Method stores teachers feedback (a video) for a students submission           

    public int getVideoFileSize(String courseCode, String courseId,String assignmentId, String userId))
Method returns video file size

## Database and Spring

### DataAccessObject @Repository

Obviously the Spring project has a couple of diffrent classes accessing the database. These are repository classes and is annotated @Repository. This makes the classes able to throw correct errors. 
The Repository classes are later @Autowired into the _DatalayerCommunicator_ which is a seperate controller for specifically handeling in/out for both the filesystem and the database.
If new DataAccessObject(DAO) classes are created, make sure you annotate them correcly and autowire them in the controller.

### DataSource

#### Connection info to the database is specified in the _resources/application.properties_

The JdbcTemplate used is always annoted with @Autowired. What this does is that it automatically creates the instance when running the application and fixes things like DataSource. DataSource contains the necessary information to connect and login to the database. 

## JdbcTemplate
There are several ways to access the database from Spring. Depending on what you want to do with the database, update the tables or retrieving information from these tables, you have to call different Spring methods. All these methods use the annotation _@Autowired_ for the _jdbcTemplate_, so no template has to be created, se above.

### Updating tables
To do this, Spring has only one method to do this, and that is the _Update_ method. With this, you can send in your _INSERT, UPDATE and DELETE_ queries to the database. Calling this method may look like this
```java
String sqlQuery = “INSERT INTO Table (Parameter1, Parameter2, ...) VALUES (?, ?, ...)”;
int rowsAffected = jdbcTemplate.update(sqlQuery, new Object[] {Variable1, Variable2, ...});
```
Now the database is updated with the new values that has been sent in with _Variable1, Variable2, ..._. The _rowsAffected_ variable will count how many rows that has been affected and can be used to check if the correct number of rows has been affected. The _new Object[] {}_ might not seem necessary, but it is explained why under the _Security_ title.

### Retrieving information
In contrast to uptdating the tables, there are several more ways to get the information from a table, or more. Let us start with retrieving only one object.

#### QueryForObject
To only retrieve a single object from the database, it is fairly similiar to the updating tables method, but with some small changes. Example
```java
String sqlQuery = “SELECT ReturnValue FROM Table WHERE Variable = ?”;
Object returnedValue = jdbcTemplate.queryForObject(sqlQuery, new Object[] {Variable}, String.class)
```
In this example, we will get the value from the table that we have requested, but if we were to send _Integer.class_ we would only get how many rows that has been returned.

#### QueryForList
Sometimes we want to be able to retrieve all the names in a specific table, for this we can use another method and that is _queryForList_. With this we return a list and have all our values in this list. Example
```java
String sqlQuery = “SELECT Name FROM Table”;
List<String> values = jdbcTemplate.queryForList(sqlQuery, new Object[] {Nothing needed here});
```
Now we have the list of all the names and can use this as we want.

#### QueryForMap
If we want to get all the values from only a single row, we can instead use _queryForMap_, which is a little bit different from the other methods. Example
```java
int userID = 42;
String sqlQuery = “SELECT FName, LName, PNo  FROM Table WHERE userID = ?”;
Map<String, Object> response = jdbcTemplate.queryForMap(sqlQuery, new Object[] {userID});
```
Here we have a map that we can get all the values from our created map.

### Security
To get all the queries to a prepared statement, we need to send in the _new Object[] {}_ with our parameters. Also note that these are only simple examples and you can do a lot with all of these queries, if you use them in different ways, but I will not show this here.

## Testing

When it comes to testing the DAO objects (ex Submission) you don't want to do calls to the real database, use a mock!

### JdbcTemplateMock

Since the _jdbcTemplate_ is the object talking to the database we have to mock its input/output. We do this first by setting up a mock configuration in the StudentCaptureApplicationTests. We override the jdbcTemplate set by annotating 
```java
    @Bean
    @Primary
    public JdbcTemplate jdbcTemplateMock() {
        return Mockito.mock(JdbcTemplate.class);
    }
```
With a mock as jdbcTemplate we can specify how the jdbcTemplate should act when called with different methods.

##Testing a new DAO class
Make sure your testclass extends the StudentCaptureApplicationTests class.
Autowire the DAO class to be tested and a JdbcTemplate.

You might want to create a _setUp_  to reset your mock.
#### Mocking the response
When using a the mock we first have to specify on what response it should act for.

Lets say the method you are testing is using the jdbcTemplate.queryForMap what you want to do is specify

```java
when(jdbcTemplate.queryForMap(SQLSTATEMENT)).
thenReturn(MOCKEDRESPONSE);
```
To test correct, the SQLSTATEMENT should be the same statement you use in the method.
When queryForMap uses that exact statement, it returns the _MOCKEDRESPONSE_.

When the mock is setup correct you can simply call a method to be tested in the DAO class and assert the response.

### Testing with a virtual h2 database 

To test the database with a local virtual database

```java
    @Bean
	@Primary
	public JdbcTemplate jdbcTemplateMock() {
		return new JdbcTemplate(H2DataSource.dataSource());
	}
```  
This snippet is placed in the studentapplication context to override the default datasource.

####The H2Datasource 
To be able to utilize a virtual database we use H2 as a custom datasource for the tests.
The Datasource comes from a configuration class declared in the test folder. It initializes the database and runs a created script in the database/test/create-tables.sql to form equal tables as in the postgres database.

The H2 and Postgres databases each have specials commands that only works on that specific database so make sure you write your queries in general SQL.
 
####Inserting test data
With the jdbcTemplate mock with the h2 datasource set you can simply make queries and insert data as you would to any database. Preferably you want to create a _setUp()_ for inserting values and a _tearDown()_ for cleaning up.

Remember that the different table entries have different dependencies for example, you cannot insert a submission without a user. The order to insert test values to the database currently follows:
* User
* Course
* Participant
* Assignment
* Submission

The _tearDown()_ should use a "DELETE FROM \<table name\>" in the reversed order.

