## Quick explanation of CSRF
CSRF is a security measure used to make HTTP requests safe from sniffing. It is highly recommended to use CSRF when developing web applications that will be open to the public. More on this as well as a example can be found in the [spring documentation](https://docs.spring.io/spring-security/site/docs/current/reference/html/csrf.html#csrf-attacks).
Spring Security will force every HTTP request to include a CSRF token, otherwise spring will return a HTTP 403 Forbidden error.

This is a example of how to include a CSRF key in a Ajax JSON request.

## Adding CSRF token to JSON requests

In order to access the CSRF values in your javascript code, you will need to set up the .html file.
The following code should be in the `<Head>` section of the **HTML** code.
```
<meta name="_csrf_header" th:content="${_csrf.headerName}"/>
<meta name="_csrf_token" th:content="${_csrf.token}"/>
```

Now in your **javascript** code you can extract the values with the following:
```
var header = $("meta[name='_csrf_header']").attr("content");
var token = $("meta[name='_csrf_token']").attr("content");
```

Attach the header and token by calling the following function in the beforeSend part of the JSON call.
```
function(xhr) {
    xhr.setRequestHeader(header, token);
},
```

Here's a example of a full JSON request:
```
testFunction: function(){
    	$.ajax({
            type: "POST",
            url: "/user",
            data: JSON.stringify({ name : $("#Uname").val(), password : $("#Fpass").val() }),
            contentType: "application/json; charset=utf-8",
            dataType: "json",
	    beforeSend: function(xhr) {
		xhr.setRequestHeader(header, token);
	    },
            success: function(data){alert(data);},
            failure: function(errMsg) {
                alert(errMsg);
            }
        });
    },
```
## Adding CSRF to forms
When using forms in react you might need to add the CSRF token. This can be done by adding the following code to the form:

`<input type="hidden" name={getCSRFParameter()}	value={getCSRFToken()} />`