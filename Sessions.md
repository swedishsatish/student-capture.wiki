Sessions is used to handle users on the website. These can be used to handle specific user content on the server side.
Spring Security automatically creates sessions for anyone that enters the website. The sessions includes a unique ID that differentiates users from each other.

This page covers creation as well as usage of sessions in Spring.

# Creation of sessions
## Spring Security
Spring Security handles mostly the creation and management of sessions, but we can specify a few parameters in the Spring Security Configuration.

    http.sessionManagement().maximumSessions(1).and().invalidSessionUrl("/login");

This configuration allows a maximum of one session per login. That means that if two persons log in with the same user, the newest log in will be the one stored in Spring Security and the other one will be invalidated.
When a invalid session tries to access a URL that requires logged in permissions, the user will be redirected to /login.

## Non-Spring Security configurations
Other than the usual configurations in SpringSecurityConfig, the program assigns a UserID and Username to every session when a successful login occurs. We also set how long until the session gets invalidated if not active. This is done in the Spring Security Custom Authentication class.
More information on how this is done can be seen in the Adding new attributes chapter.

# Using sessions
## Getting UserID and Username attributes
There are static public methods for retrieving UserID and Username from sessions in the User class.
There are two types of methods, one that extracts from a specified session and one that extracts for the current context.
If you are writing code for a Spring Controller you can add a HttpSession object to the parameters of a method and Spring will include the current session.

    @RequestMapping(value = "/example", method = RequestMethod.GET) 
	public void exampleControllerMethod(HttpSession session) {
    	String username = User.getSessionUserName(session);
    	System.out.println("The current logged in user is: " + username);
    }

However this method will not work if you're coding in a class that is not a controller. This is why there also is a method for extracting from the current context.

    public void exampleContextMethod() {
    	String username = User.getContextUserName();
        System.out.println("The current logged in user is: " + username);
    }

Both ways of getting the session is provided because we are unsure if using context or HttpSession in parameters works the same way.

## Adding new attributes
As mentioned in Non-Spring Security configurations chapter, we add UserID and Username to the session on successful login.  This is done by getting the current HttpSession object and using the setAttribute method.

    ServletRequestAttributes attr = (ServletRequestAttributes) RequestContextHolder.currentRequestAttributes();
    attr.getRequest().getSession().setAttribute(SESSION_USERNAME_TAG, user.getUserName());
    attr.getRequest().getSession().setAttribute(SESSION_USERID_TAG, user.getUserID());

In the above example we retrieve the ServletRequestAttributes from current context and grab the session from there.
When storing data in a HttpSession you associate it with a string identifier which is used when you retrieve the object.
In the example we use a constant SESSION_USERNAME_TAG to identify what we store, so to retrieve the data from a HttpSession object you would write:

    String username = session.getAttribute(SESSION_USERNAME_TAG);

However to make it easier for fellow developers I would recommend making methods that retrieves the values. This is because keeping track of what the identification tag for every attribute in the session can be hard, and having methods for this makes the code shorter. Check the User.java file for an example.