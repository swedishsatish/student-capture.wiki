## How do the sessions work?
Sessions are created as soon as a user enters the website. If logged in, the session will include User name and UserID. You can add or get attributes from the sessions in Spring in two ways.

## Getting the session
### Method 1: Controllers
In controllers you can add HttpSession to the parameters of a method to access the session.

    @RequestMapping(value = "/example", method = RequestMethod.POST)
    public void sessionExample(HttpSession session)

### Method 2: Anywhere in Spring
If you need to access sessions outside controllers you can use the following.

    ServletRequestAttributes attr = (ServletRequestAttributes) RequestContextHolder.currentRequestAttributes();
    HttpSession session = attr.getRequest().getSession();

## Getting attributes from session
To get anything stored in the session you use the getAttribute method. The following examples retrieve User name and UserID from the session.

    String userName = session.getAttribute("username");
    String userID   = session.getAttribute("userid");

## Arguments for getting attributes
User name - "username"

User ID - "userid"