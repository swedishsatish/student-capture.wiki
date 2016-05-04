Om du inte hittar din user story så lägg in den på formatet:

    # Namn
    ## User Guide
    ## Developer Guide

# Login
## User Guide

user guide:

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
Devoloper guide:

login.html:
In the html file there is defined which css, JavaScript files that are used and basic html as header with title and body with a container form where the login form and register form will be rendered. The rest is in the JavaScript file.

loginScrpit.js:
There is two react classes, one for the login form and the other for the registration form.
Each of these classes have functions defined that is only used by that class, example:

validateAllFields: function():
    this function is only used by the register form to check that all the fields are 
        valid before submitting the form. such as checking that both the passwords is 
        the same and on the correct format.

In both classes there are a render function, here it is defined what is to be shown in the form in the html page. The thing to notice is the pattern on the password field, it defines what must be in that field to make it valid, in this case one big, one small, a numeric character and at least six characters in the field. 

Last of all there is the function that decides what is shown in the form.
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
In the box UserID put 2, AssID put 1000, CourseID put 2. Then submit and you will see the feedback.
## Developer Guide

# Leave Blank
## User Guide
When leaving a blank answer a simple button was implemented and when clicked a pop up confirmation appears. 

## Developer Guide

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
