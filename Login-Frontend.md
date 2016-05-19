This page contains a user guide for the login page and more information about what the file structure is and how it works.



## User Guide

The first thing you see is the login page with username and password input. But before its possible to login you have to create an account, this can be done by pressing the register button in the top right corner. If an account already exist then you can login with your information. 
![](https://github.com/student-capture/student-capture/blob/Development/img/loginNewPage.png)

If you pressed the register button the register form will be shown, fill all the fields with correct information. There are some restrictions on some fields:

* The email field must be in the standard email format and unique, no other account can contain the same email.
* The username must be at least six characters long and unique.
* The password fields must contain the same information and the password must contain at least:
    * One upper case character.
    * One lower case character.
    * One numeric character.
    * Minimum of six characters. 

When all the fields is correctly filled in, then the request will be sent to the server for validation of the fields and if an error occurs then an error message will be shown.

![](https://github.com/student-capture/student-capture/blob/Development/img/registerPage.png)

If you have forgotten the password of your account, then you can press the "Forgot password?" link and fill in your email and username correctly, then an email will  with a link to a restoration page to change the password.    
**NOTE**:the forgot password doesn´t work yet.

![](https://github.com/student-capture/student-capture/blob/Development/img/lostPword.png)

## Developer Guide
**login.html:**    
In the head of the html file there is defined what css and JavaScript files are used.
The body consists of three main divs, one for the forms and two for the modal.
In the first div are all the forms for the login site, those who are not supposed to be shown is hidden with css and then the JavaScript is controlling what form is to be shown.
The things to notice is the classes for css and patterns in the input fields. The patterns is for validating that the information in the fields is on the correct format before the submit can be done. This validation is not secure and can't be trusted; it's only for user friendliness.

**loginScript.js:**     
This file in in four sections:
*   Showing/hiding forms        
    * Get all the elements to control with JavaScript, the buttons and the forms. 
    * Functions for handling button clicks   
    * Use the function "hideShow(toHide, toShow)" to hide the first element and show the second.

*   Animation       
    Two functions, one to fade out the element and hide it and one function for fade in and showing the element.

*   Modal    
    Functions to handle when to show and hide the modal, it is shown when pressing the header and hiding the modal 
    when pressing the "x" or outside the modal.

*   Error handling     
    This section is parsing the error message from the url and showing the error message in the form of an alert if 
    there is something to be shown.