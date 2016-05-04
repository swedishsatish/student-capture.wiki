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

