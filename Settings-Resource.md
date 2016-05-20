## Overview
The settings resource makes it possible for a user to modify and store their user settings (**implemented**) and allows for personal customization of the system (**not implemented**). The idea was to provide the basic functionality and let further development refine and build upon this tool (most development will be in the front- and back-end).

The resource should first be used when a user is created, initializing the default settings. These settings should be something that "speaks to all", and simple enough to use the system in a good way. For other functionality see the resource API.

For supported settings see the `Settings.java` POJO file.

## Data Access Objects
All communication from the resource to the back-end is done using Data Access Object(s), so be aware of any underlying API changes. <br>
* `UserDAO.java`
* `SettingsDAO.java`

## Settings API
The resource is reached at `/users/{userID}/settings` and is accessed trough the http [request methods] listed below.
* * *
**Method:** `GET` <br>
Get active user settings. For email, see the note below. <br>
`public ResponseEntity<?> getUserSettings(@PathVariable(value = "userID") int userID)` <br>
**Returns:** <br>
`200 OK` and a `Settings` POJO as JSON. <br>
`422 Unprocessable Entity` on invalid `{userID}`. <br>
`500 Internal Server Error` on DAO communication. <br>
* * *
**Method:** `POST` <br>
Initialize default settings. This method is called when a new user is created. <br>
`public ResponseEntity<String> saveSettings(@PathVariable(value = "userID") int userID)` <br>
**Returns:** <br>
`200 OK` and a `info string`. <br>
`422 Unprocessable Entity` on invalid `{userID}`. <br>
`500 Internal Server Error` on DAO communication. <br>
* * *
**Method:** `PUT` <br>
Edit user settings.<br>
`public ResponseEntity<?> setUserSettings(@PathVariable(value = "userID") int userID, @RequestBody Settings settings)` <br>
**Returns:** <br>
`200 OK` and a boolean explaining if it succeeded. <br>
`422 Unprocessable Entity` on invalid `{userID}`. <br>
`500 Internal Server Error` on DAO communication. <br>
* * *
**Method:** `DELETE` <br>
Restore default settings (as the user object still exists).<br>
`public ResponseEntity<String> setDefaultSettings(@PathVariable(value = "userID") int userID)` <br>
**Returns:** <br>
todo
* * *

**Note:** *The email is stored in the user, and not in settings. The settings can get the email from the user when needed.*

## Tests
At this point the tests are only handling errors and unexpected inputs. <br>
There should be added tests that confirm what comes out of the resource when everything goes well.

Another idea is to handle all the request methods that are not implemented with suitable response.
Some of these might already be supported thanks to the architecture like the options method, but should need some more thought. 

An example is found in the test file on how you could handle it (return *method not allowed*), and in order to map multiple methods to one is done with `method = { RequestMethod.A, RequestMethod.B }` in the `RequestMapping()`.


[request methods]: https://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol#Request_metho