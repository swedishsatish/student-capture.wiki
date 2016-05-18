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
