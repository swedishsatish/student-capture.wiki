Om du inte hittar din user story så lägg in den på formatet:

    # Namn
    ## User Guide
    ## Developer Guide

# Login
## User Guide
Site:http://www8.cs.umu.se/~dv13ean/student-capture/Frontend_src/login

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
## Developer Guide

# Create Assignment
## User Guide
## Developer Guide

# View Assignment
## User Guide
## Developer Guide

# Leave Feedback
## User Guide
When a teacher is leaving feedback for a student they can select grade, if student have passed and comments about the submission. After pressing submit button a confirmation button will appear where the teacher need to confirm feedback.
## Developer Guide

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
It is simply a button that when clicked sends an http post-request with ajax to an url. The data sent contains data that the user withdrew their answer. 

# View All Student Submissions
## User Guide
## Developer Guide

# Submit An Answer
## User Guide
## Developer Guide

# Check How Long Until An Assignment Starts
## User Guide

The time and date will appear on screen. Displaying when the examination will start, with a possible countdown. The countdown will go until the assignment start and continue until the assignment ends.
## Developer Guide
The front-end part of the implementation is made simple with different React components (React being the framework used for the front-end in this project). 
This part, which is the start and end time for the exam, sends an http get-request with ajax to query for the relevant information. It then displays this on the screen.

