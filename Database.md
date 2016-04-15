Group 8 had as a responsibility to create a simple database which will be used to store information about the videos to be stored and other components of the software.

### SQL-dialect
We have researched which language is best to be used to create the database in this situation. The results of our research was that the best-fitting language for this is **POSTgreSQL** for two reasons: 
* Due to the fact that most students in Umeå University have learned to program using this language. 
* MySQL is owned by Oracle and has some requirements in order to be used. On the other hand, POSTgreSQL is open-source, which means that it is most likely to stay similar in the future.

### Concurrency
We have also researched some common problems that we might stumble upon. One of them was the concurrency problem, which means that the database can’t handle many clients making changes at the same time. This issue can be solved using transactions. _Transactions_ is a set of queries that are executed atomically, meaning that if one query fails to execute, then all of the queries in the transaction are stopped and no changes to the database are made.

### Spike testing
We have used the computer “PVTYXA” in the room MC343 to install POSTgreSQL, create the database and attempt to make it available globally, which means that it is accessible remotely from any other computer. 

We have used a tutorial that we found online ( https://www.digitalocean.com/community/tutorials/how-to-install-and-use-postgresql-9-4-on-debian-8 ) to guide us into install POSTgreSQL and create a database in Ubuntu and another tutorial to make the database remotely accessible ( http://www.cyberciti.biz/tips/postgres-allow-remote-access-tcp-connection.html ). We have successfully created a new user in POSTgreSQL (postgres_user) and a database with a simple table (postgres_db). The password for postgres_user is postgres. 

What we haven’t been able to do was to make the database remotely accessible. We have visited ITS support, we got the answer that it is not an issue that they can solve and we contacted our supervisor who, in turn, contacted the support department. We have also followed a number of other guides and instructions that we found online but still haven’t been successful in resolving the issue ourselves.

### Client application
To test if our database works well we have developed a program in Java that:
* Adds students in the database.
* Removes students from the database.
* Lists all the students in the database.
* Adds a video-file path to the database.
* Searches for a specific student or video using their ID number.

The program was tested on a local database and it works perfectly. The program hasn’t been tested on an online database. It was not possible to test on our database as we have not been able to make the database accessible remotely for clients. When we tried to test it, we got the response that the program cannot connect to the database. The code for this program can be found here http://www8.cs.umu.se/~dv13tes/pvt/ .
