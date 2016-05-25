# The login process
To use the student-capture website, the user needs to log in. When if the user logs in with a valid user, the user will get redirected to the index page. If the user enters a invalid log in then the user will get redirected back to the login page with a error message.
# How does it work?
## Spring Security and HTML
The login works with a combination of the standard website files (HTML, CSS and Javascript) and the Spring Security framework. The login form is defined inside the website files, since we are using the React framework we define the form in HTML but customize it within Javascript.
Spring Security is a extension for Spring with focus on verification of users. With Thymeleaf we can tell Spring Security where the login form in a HTML file is located.
In the Java code we define
```
.formLogin()
    .loginPage("/login")
    .permitAll()
```
Spring Security will now listen to /login for HTTP POST requests. Now with Thymeleaf we tell the form to send HTTP POST requests to /login with the following code in the HTML
```
<form id="loginPage" class="eight columns offset-by-two" th:action="@{/login}" method="POST"></form>
```
Now Spring Security will control all logins done with the specified form. This way we can control the login process from within Spring with Spring Security.

# Important things to know
## Permissions
It is possible to add antMatchers(), to restrict pages to users with certain roles. 
These will prevent HTTP requests to these URLs unless you have the required permissions.
```
.antMatchers("/index").access("hasRole('USER') or hasRole('ADMIN')") 
.antMatchers("/admin").access("hasRole('ADMIN')")
.antMatchers("/login").permitAll()
```
In the above example, the antMatcher takes a certain url snippet, in the first case “/index”, and give the roles ‘USER’ and ‘ADMIN’ permission to access the snippet. The access method takes a string of a certain format, “hasRole(‘ROLE’) “,  to be able to work.

(Not implemented in the current build):
Users can be assigned different roles. For example, a student or teacher can have the role “USER” with normal privileges, while a system admin can have the role “ADMIN” and access admin-specific features. 

```
.withUser("user").password("user").roles("USER") 
.and()
.withUser("admin").password("admin").roles("ADMIN");
```
This is an example of static user defining, inMemoryAuthentication defines an user with the method withUser followed by the method call password and then defines the role the user should have with the method call roles. The role strings should be a static one, to not confuse even more.

## Cross-Site Request Forgery (CSRF)
### What is it?
CSRF is a type of attack where other websites or programs can use the currently authenticated user. For example a user can log in to the Student-capture website and later go to a malicious web site in the browser. If there is no CSRF protection on student-capture, the malicious web site could extract private information from Student-capture with javascript without the user knowing it.

Spring Security has a CSRF mode that will prevent this by forcing every HTTP request to include a CSRF token. 

### How to do it in Spring Security
CSRF is enabled by adding `.csrf()` in the configure method in the SecurityConfig file to the HttpSecurity object. CSRF is disabled by adding `.csrf().disabled()`.
When CSRF is enabled you have to include the CSRF token in every HTTP request. A detailed guide on how to do this can be found here: [How to use CSRF in your JSON requests](https://github.com/student-capture/student-capture/wiki/How-to-use-CSRF-in-your-JSON-requests)

## Sessions

# Features yet to be implemented
## Full CSRF support
CSRF is currently disabled, this is because other components that use HTTP requests in student-capture breaks because they need the CSRF token. We have not figured out how we should pass the token or give permission to sites on the website.

# Files related to the login system
## HTML
* login.html - The login page

## CSS
* loginStyleBlue.css - Blue style for the login page (CURRENTLY BEING USED)
* loginStyleDark.css - Dark style for the login page

## Javascript
* loginScript.js - Javascript for the login page.

## Java
### studentcapture.login
* ErrorFlags.java - Enum for sending error flags between the database and spring
* LoginAuthentication - Custom login authentication for Spring Security
* LoginSecurityConfig.java - Spring Security configurations
* RegistrationController.java - Handles registration of users
* ResetPasswordController.java - Handles retrieval of passswords

### studentcapture.user
* User.java - Object for a user
* UserDAO.java - DAO for User, handles all database queries related to User.
* UserResource.java - Handles HTTP requests to /users
# The login process
To use the student-capture website, the user needs to log in. When if the user logs in with a valid user, the user will get redirected to the index page. If the user enters a invalid log in then the user will get redirected back to the login page with a error message.
# How does it work?
## Spring Security and HTML
The login works with a combination of the standard website files (HTML, CSS and Javascript) and the Spring Security framework. The login form is defined inside the website files, since we are using the React framework we define the form in HTML but customize it within Javascript.
Spring Security is a extension for Spring with focus on verification of users. With Thymeleaf we can tell Spring Security where the login form in a HTML file is located.
In the Java code we define
```
.formLogin()
    .loginPage("/login")
    .permitAll()
```
Spring Security will now listen to /login for HTTP POST requests. Now with Thymeleaf we tell the form to send HTTP POST requests to /login with the following code in the HTML
```
<form id="loginPage" class="eight columns offset-by-two" th:action="@{/login}" method="POST"></form>
```
Now Spring Security will control all logins done with the specified form. This way we can control the login process from within Spring with Spring Security.

# Important things to know
## Permissions
It is possible to add antMatchers(), to restrict pages to users with certain roles. 
These will prevent HTTP requests to these URLs unless you have the required permissions.
```
.antMatchers("/index").access("hasRole('USER') or hasRole('ADMIN')") 
.antMatchers("/admin").access("hasRole('ADMIN')")
.antMatchers("/login").permitAll()
```
In the above example, the antMatcher takes a certain url snippet, in the first case “/index”, and give the roles ‘USER’ and ‘ADMIN’ permission to access the snippet. The access method takes a string of a certain format, “hasRole(‘ROLE’) “,  to be able to work.

(Not implemented in the current build):
Users can be assigned different roles. For example, a student or teacher can have the role “USER” with normal privileges, while a system admin can have the role “ADMIN” and access admin-specific features. 

```
.withUser("user").password("user").roles("USER") 
.and()
.withUser("admin").password("admin").roles("ADMIN");
```
This is an example of static user defining, inMemoryAuthentication defines an user with the method withUser followed by the method call password and then defines the role the user should have with the method call roles. The role strings should be a static one, to not confuse even more.

## Cross-Site Request Forgery (CSRF)
### What is it?
CSRF is a type of attack where other websites or programs can use the currently authenticated user. For example a user can log in to the Student-capture website and later go to a malicious web site in the browser. If there is no CSRF protection on student-capture, the malicious web site could extract private information from Student-capture with javascript without the user knowing it.

Spring Security has a CSRF mode that will prevent this by forcing every HTTP request to include a CSRF token. 

### How to do it in Spring Security
CSRF is enabled by adding `.csrf()` in the configure method in the SecurityConfig file to the HttpSecurity object. CSRF is disabled by adding `.csrf().disabled()`.
When CSRF is enabled you have to include the CSRF token in every HTTP request. A detailed guide on how to do this can be found here: [How to use CSRF in your JSON requests](https://github.com/student-capture/student-capture/wiki/How-to-use-CSRF-in-your-JSON-requests)

## Sessions

# Features yet to be implemented
## Full CSRF support
CSRF is currently disabled, this is because other components that use HTTP requests in student-capture breaks because they need the CSRF token. We have not figured out how we should pass the token or give permission to sites on the website.

# Files related to the login system
## HTML
* login.html - The login page

## CSS
* loginStyleBlue.css - Blue style for the login page (CURRENTLY BEING USED)
* loginStyleDark.css - Dark style for the login page

## Javascript
* loginScript.js - Javascript for the login page.

## Java
### studentcapture.login
* ErrorFlags.java - Enum for sending error flags between the database and spring
* LoginAuthentication - Custom login authentication for Spring Security
* LoginSecurityConfig.java - Spring Security configurations
* RegistrationController.java - Handles registration of users
* ResetPasswordController.java - Handles retrieval of passswords

### studentcapture.user
* User.java - Object for a user
* UserDAO.java - DAO for User, handles all database queries related to User.
* UserResource.java - Handles HTTP requests to /users
