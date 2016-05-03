![](https://files.slack.com/files-pri/T0B045W8P-F13NXRS5N/pvtdb.png)Group 8 had as a responsibility to create a simple database which will be used to store information about the videos to be stored and other components of the software.

### SQL-dialect
We have researched which database type is best to be used to create the database in this situation. The results of our research was that the best-fitting type for this is **POSTgreSQL** for two reasons: 
* Due to the fact that most students in Umeå University have learned to program using this language. 
* MySQL is owned by Oracle and has some requirements in order to be used. On the other hand, POSTgreSQL is open-source, which means that it is most likely to stay similar in the future.

### Concurrency
We have also researched some common problems that we might stumble upon. One of them was the concurrency problem, which means that the database can’t handle many clients making changes at the same time. This issue can be solved using transactions. _Transactions_ is a set of queries that are executed atomically, meaning that if one query fails to execute, then all of the queries in the transaction are stopped and no changes to the database are made.

### Spike testing
We have used the computer “PVTYXA” in the room MC343 to install POSTgreSQL, create the database and made it available to any computer that is inside the university network.

We have used a tutorial that we found online ( https://www.digitalocean.com/community/tutorials/how-to-install-and-use-postgresql-9-4-on-debian-8 ) to guide us into install POSTgreSQL and create a database in Ubuntu and another tutorial to make the database remotely accessible ( http://www.cyberciti.biz/tips/postgres-allow-remote-access-tcp-connection.html ). We have successfully created a new user in POSTgreSQL (postgres_user) and a database with a simple table (postgres_db).

### Client application
To test if our database works well we have developed a program in Java that:
* Adds students in the database.
* Removes students from the database.
* Lists all the students in the database.
* Adds a video-file path to the database.
* Searches for a specific student or video using their ID number.

The program was tested with a remote access to the database on the computer yxa. The code for this program can be found here http://www8.cs.umu.se/~ens15asa/pvt/ .
To use this program you will need to install the correct drivers. They can be found here https://jdbc.postgresql.org/download.html .
The library downloaded from here will need to be added as an external library to whatever project you are working on. Make sure to download the right file, as it depends on the version of the JDK you are using.

The address to the database is: int-nat.cs.umu.se:25432/postgres_db
Where the user is postgres_user
The password for the user can be read on the post-it note which is on the backside of yxa's screen

### Connect
To connect to the database, write the following on the command line:

psql -h int-nat.cs.umu.se -p 25432 -d postgres_db -U postgres_user -W

### Methods
These are the methods we discussed to be worked on this sprint(2).

* video getAssignmentVideo(courseID, assignmentID)
* Boolean setGrade(courseID, assignmentID, studentID, grade, teacherID)
* video getStudentVideo(courseID, assignmentID, studentID)
* login(userID, password)
* Boolean createAssignment(courseID, title, startDate, endDate, minTime, maxTime, published, video)
* Boolean addSubmission(courseID, assignmentID, studentID, video)
* List getAssignmentInfo(courseID, assignmentID)
* video/text getFeedback(courseID, assignmentID, studentID)
* Boolean setFeedback(courseID, assignmentID, studentID, video/text)

### Database tables

![Database tables](https://cloud.githubusercontent.com/assets/7621728/14983556/6e66dc12-113e-11e6-97de-a3e9a2ff15d6.png)