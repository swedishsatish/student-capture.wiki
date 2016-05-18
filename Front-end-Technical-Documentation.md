Om du inte hittar din user story så lägg in den på formatet:

    # Namn
    ## User Guide
    ## Developer Guide

# Login
## User Guide
First go to https://int-nat.cs.umu.se:20001/ and accept unsecure cerificate. Then you can try out the real site here:

Site:https://www8.cs.umu.se/~c13lbm/

The first thing you see is the login page with username and password input.
Right now there is only one hard coded account to use:

    username: user
    password: password

When the username and password is typed in, then press login to login.
Press Register button to show registration from.

The registration page is only checking if the input is correctly typed in, if it is not then it will show errors with whats wrong. When nothing is marked red anymore then you can press the register button and see if everything is correct.

Note: the registration does not work yet, you can not make a new account.  

## Developer Guide
login.html:    
In the html file there is defined which css, JavaScript files that are used and basic html as header with title and body with a container form where the login form and register form will be rendered. The rest is in the JavaScript file.

loginScrpit.js:    
There is two react classes, one for the login form and the other for the registration form.
Each of these classes have functions defined that is only used by that class, example:

validateAllFields: function():    
    this function is only used by the register form to check that all the fields are 
    valid before submitting the form. such as checking that both the passwords is 
    the same and on the correct format.

In both classes there are a render function, here it is defined what is to be shown in the form in the html page. The syntax for this is the same as in html. The thing to notice is the pattern on the password field, it defines what must be in that field to make it valid, in this case one big, one small, a numeric character and at least six characters in the field. 

Last of all there is the function that decides what is shown in the form.

# Menu
Used to navigate the site by changing the content of the `courseContent`-div. The menu has a tree structure.
## User Guide
First you'll see a list of courses. If you click a course it will drop down a list of assignments and change the `courseContent`-div to display information about the course. If you click the same course again it will retract the dropdown-menu. If you instead click one of the assignments the `courseContent`-div will display info about the assignment.
## Developer Guide
The menu is defined in the file `Frontend_src/src/desktopNavigation.js` and works by parsing JSON-data. What actually happens in the `courseContent`-div is decided in the `Frontend_src/src/courseContent.js`-file and the menu will just send as much info as possible about the clicked element as props and  `courseContent` will decide what to display.

# Hardware Test
## User Guide
To check the equipment the user moves the mouse to its name and an option to test equipment shows up. When a user clicks that option a popup modal appears with three buttons, Start, stop and close. When a user clicks start the video and mic are requested to record. When approved the recording will start. When the user clicks stop the video is posted to the server which then returns the video for the user to watch. The speed of the upload is measured and shown in a textfield. If the upload to the servers fails due to an “server not found error” it is printed. When the user is done click close.
## Developer Guide
The video recording is done by using recordRTC which is a version of webRTC applied for recording. With this the settings are specified to max 320*240px and max frame rate to 10 fps. With these settings a 5min video is about 12MB. The video recording component is very portable for use in any other specific view. To se the usage specifications see Frontend_src/src/g2/videoRecord.js. For the specific hardware test the code is in Frontend_src/src/g2/HardwareTest.js

# Create Assignment
Allows a teacher to create a new assignment for a course. 
## User Guide
As a teacher, simply enter the title, discription, time requirements etc. and press SUBMIT. The assignment will be saved in the database and be available in the left hand side navigation menu.
## Developer Guide
A simple react-class containing a form and methods for retrieving and sending JSON-data to web server. The class renders to CourseContent.
 

# View Assignment
## User Guide
When a student navigates to an assignment (Video Playback) and clicks the
'Start Assignment' button, the assignment video starts playing without
ability to pause or rewind (can be circumvented right now for development
purposes by right-click -> Show Controls). When the video finishes, a countdown
starts, after which the student can [submit an answer](#submit-an-answer).

If the teacher clicks “TEACHER VIEW ASSIGNMENT” in the menu the user sees a list of student submitions for an assignment. When clicking a student in the table a feedback component is rendered.

## Developer Guide
**viewAssignment.js** contains a AssignmentView-component that handles all the rendering of different smaller belonging components. A video element is used to display a teachers video, and the source is (supposed) to be the  assignment video corresponding to the assignment. This is fetched by sending http-get request to Spring backend and returned as a json-object. When the video has finished playing a countdown component is created and appears and replaces the video. when countdown ends, a recording component is supposed to appear, and the user can start recording.

For the racher view the table is loaded with a request to get users that submited an assignment. At the moment the users are coded in a static object of the same format as the dynamic content would be.

# Leave Feedback
## User Guide
When a teacher is leaving feedback for a student they can select grade, if student have passed and comments about the submission. After pressing submit button a confirmation button will appear where the teacher need to confirm feedback.

## Developer Guide
To see the file that handles the feedback given to a student from a teacher see `submissionGUI.js`
`submissionGUI.js` creates the different components that are used when a teacher wants to leave certain feedback to a student. All components are rendered in prioritizing order.

 See RenderHandle on the bottom of `submissionGUI.js`. 
First it renders Recorder, then commentBox, and so it continues. 

The components that are used are: a text field, used by the teacher to leave a comment regarding the students assignment. A check box used by the teacher to determine if a student has passed the specific assignment or not. A drop down menu that contains the different grades that can be given to student, such as U(failure), O(missing criteria), K(comment), G(Pass).

The teacher also has the possibility to record a feedback video to the student. All of the information that is mentioned above are later sent to the spring component FeedbackController that handles the data that has been sent to it. 
This is done when a teacher clicks the submit button.(This feature is not yet implemented).
After a teacher clicks the submit button a confirmation window appears that lets the teacher confirm the feedback that is about to be sent away.

`teacherFeedback.html`

This is the html file, it defins the css files and the javascript files that are used. Inside its body is a container which is rendered by React. 

`submissionGUI.css`

The css files that is used. 

Things left to implement: 
Sent data to the spring component FeedbackController. 
Change the pop up window that appears when a teacher clicks the submit button.

# View Feedback
As a student I want to be able to view feedback and grading from the teacher.
## User Guide
In the box StudentID put 2, AssID put 1000, CourseID put 2. Then submit and you will see the feedback.
## Developer Guide

# Leave Blank
## User Guide
When leaving a blank answer a simple button was implemented and when clicked a pop up confirmation appears.  

## Developer Guide
This is made entirely with react components.
It is simply a button that when clicked sends an http post-request with ajax to an url. The data sent contains data that the user withdrew their answer. At the moment there is no data to get but the code to send the ajax http-requests is there and ready to use.

# View All Student Submissions
## User Guide
## Developer Guide

# Submit an Answer
## User Guide
To submit an answer the user should press the submit button. To be able to submit an answer the video need to follow certain restrictions. The video should be longer than the minimum time specified and the video should also not be longer than the maximum time specified for the submission. 

## Developer Guide
The submission will consist of user information, assignment information and the video itself. The video will be a blob that is created in videoRecord.js and it will be sent to the formDataBuilder inside StudentRecordVideo.js when the user has finnished the assignment. The formDataBuilder will supply the submission POST/PUT request with information. The request itself is sent inside videoRecord.js.


# Check How Long Until an Assignment Starts
## User Guide

The time and date will appear on screen. Displaying when the examination will start, with a possible countdown. The countdown will go until the assignment start and continue until the assignment ends.
## Developer Guide
The front-end part of the implementation is made simple with different React components (React being the framework used for the front-end in this project). 
This part, which is the start and end time for the exam, sends an http get-request with ajax to query for the relevant information such as what time the assignment start. It then displays the current time and how much time there is left (with the help of class Date()) on the screen.
