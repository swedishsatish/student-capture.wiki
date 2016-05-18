### What is it and why is it awesome?

REST (Representational State Transfer) is an architectural pattern for web services. The key aspects are loose coupling between the systems and simplicity.

Some links (just google for more):<br />
[What is REST](http://www.restapitutorial.com/lessons/whatisrest.html)<br />
[REST on Wikipedia](https://sv.wikipedia.org/wiki/Representational_State_Transfer)

A RESTful architecture focuses on using the standard HTTP-requests as they are intended:
* GET -> Gets something
* PUT -> Creates a new object or overwrite an old object
* POST -> Appends a new object
* DELETE -> Removes an object

Mappings for URIs is kept to a minimum by using the different HTTP-requests to separate functionality. For example: instead of using two different URI's for ~/getGrade and ~/setGrade functionality, the URI would just be ~/grades. A GET-request to /grades would return all grades and a POST-request to /grades would append a new grade.

### Example scenario using REST
Given a scenario where a teacher wants to grade a submission, the URL would be:

1. GET-request to: `/assignments/{ID}/submissions/{ID}`

The submission object is returned from the datalayer as JSON to the browser, now the teacher using the system can enter the feedback into the submission object. 

When the video and/or text feedback has been entered, it can be saved in the datalayer by using:

2. PUT-request to: `/assignments/{ID}/submissions/{ID}`

The old object in the datalayer is overwritten by the new graded submission object.

### What are the pros of using a RESTful architecture?
* More focus on the actual resource, in this case the submission object.
* Easier to understand the structure of the system: A GET-request does what you would expect: “Gets the submission of the assignment in the course”
* Creates a layered architecture according to SRP: A REST-layer and persistence-layer (DAO/repository)

## Our Idea for URI's:
The numbers for each mapping can be seen in the image below, marked as reference numbers.

```
/courses  
    post = create course  
    get = get menu hierarchy  
    /{course_id}  
        get = get course info  
        put = edit course  
        /participants  
            get = get list of participants  
            post = add participant  
            put = change participant role  
/assignments
    post = create assignment for a specific course given its course id
    /{assignment_id}
        get = get assignment info
        put = edit assignment info
        /video
            post = create assignment video
            get = get assignment video
        /submissions
            get = all submissions (not video, student list)
            post = create submission (student answer)
            /{user_id} (small smell but necessary)
                get = get student object including grade, feedback, answer...
                post = insert into student object (grade, feedback)
                put = change grade and feedback
/users
    get = does user exist? username param. or list of all users?
    post = create new user
    /{user_id}
        get = get user object. excluding password. Checks password?
        put = edit user information.
        /settings
            get = get active user settings.
            put = edit user settings.
            post = initialize default settings (when creating a user).
            delete = restore default settings (as the user object still exists).
/equipment_test
```
## Example of how SubmissionResource may look:

    @RestController
    @RequestMapping(“/assignments/{assignment_id}/submissions”)
    public class SubmissionResource extends blabla{
        @RequestMapping(“/”,Method=”GET”)
        public blabla getSubmissionList(ALL params){
            ...
        }
        @RequestMapping(“/”,Method=”POST”)
        public blabla addSubmission(ALL params){
            ...
        }
        @RequestMapping(“/{student_id}”,Method=”GET”)
        public blabla getStudentObject(ALL params){
            ...
        }
        @RequestMapping(“/{student_id}”,Method=”POST”)
        public blabla addSubmissionResponse(ALL params){
            ...
        }
        @RequestMapping(“/{student_id}”,Method=”PUT”)
        public blabla editSubmissionResponse(ALL params){
            ...
        }
    }
