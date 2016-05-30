This page describes the structure of the data storage, which exists of a [[MooseFS|File system (MooseFS)]] filesystem for storage of video files and POSTgreSQL database for storage of other relevant information.

The [[database|Database]] is built from the following tables: Users, Participant, Course, Submission and Assignment.

The filesystem is structured as follows: Course -> Term -> Assignment -> StudentSubmission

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

####The H2DB 
To be able to utilize a virtual database we use H2 as a custom datasource for the tests.
The Datasource comes from a configuration class declared in the test folder. It initializes the database and runs a created script in the database/test/create-tables.sql to form equal tables as in the postgres database.

The H2 and Postgres databases each have specials commands that only works on that specific database so make sure you write your queries in general SQL. 

The source file for H2 is located at /studet-capture/src/test/config/H2DB.java
 
####Inserting test data
With the jdbcTemplate mock with the h2 datasource set you can simply make queries and insert data as you would to any database. Preferably you want to create a _setUp()_ for inserting values and a _tearDown()_ for cleaning up.

Remember that the different table entries have different dependencies for example, you cannot insert a submission without a user. The order to insert test values to the database currently follows:
* User
* Course
* Participant
* Assignment
* Submission

The _tearDown()_ should use a "DELETE FROM \<table name\>" in the reversed order.
