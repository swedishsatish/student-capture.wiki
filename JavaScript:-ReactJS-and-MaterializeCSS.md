# Introduction
We have chosen to work with two frameworks, ReactJS and MaterializeCSS. ReactJS is a JavaScript framework that makes it possible to update a webpage without reloading the whole thing. This makes it possible to create highly dynamic content. MaterializeCSS is a JavaScript/CSS framework that is used to create the look and feel of a website. It's also responsive, which it means that it adapts to the screen size, which in turn means that it will look good on desktops, laptops and mobile. 
To show how to use these two frameworks we have created four examples. 

1. The first example is a simple webpage that toggles between two different strings when you press it. 
2. The second example is a simple static MaterializeCSS page.
3. The third example is a combination of ReactJS and MaterializeCSS.
4. The fourth example is a simple ReactJS page that talks to a Tomcat web server. In this example the server code is also included.

If you want to try any of the three first examples, just copy the code to a .html file and then open that file with a browser.  

# Example 1: Simple ReactJS
```html
<!DOCTYPE html>
<html>
  <head>
    <meta charset="UTF-8" />
    <title>Hello React!</title>
    <!-- Loads script dependencies -->
    <script src="https://fb.me/react-15.0.1.js"></script>
    <script src="https://fb.me/react-dom-15.0.1.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/babel-core/5.8.23/browser.min.js">
    </script>
  </head>
  <body>
    <div id="example"></div>
    <!-- This script creates the "text button" -->
    <script type="text/babel">
      <!-- This is the actual react class -->
      var LikeButton = React.createClass({
        <!-- Initial state of the button gets set with this function -->
        getInitialState: function() {
          return {liked: false};
        },
        <!-- This function gets called when the button is pressed -->
        handleClick: function(event) {
          this.setState({liked: !this.state.liked});
        },
        <!-- The function that renders the button -->
        render: function() {
          var text = this.state.liked ? 'like' : 'haven\'t liked';
          return (
            <p onClick={this.handleClick}>
              You {text} this. Click to toggle.
            </p>
          );
        }
      });
      <!-- Call this function to render the button and bind it to the html document -->
      ReactDOM.render(
        <LikeButton />,
        document.getElementById('example')
      );
    </script>
  </body>
</html>
```
ReactJS is based on components that are created with the React.createClass function, see above. Components have functions such as handleClick and render in the above example. The handleClick functions gets called when a component is clicked and the render function gets called when the component is rendered which means that is should contain the html code that decides how the component looks. Components can have child component and it's thus possible to create a tree of components. The component gets rendered with the ReactDOM.render function, with the component as the first parameter and the html element that the component should be bound to as the second parameter.

# Example 2: Simple MaterializeCSS
```html
<!DOCTYPE html>
  <html>
    <head>
      <title>Materialize</title>
      <!--Import materialize.css-->
      <link type="text/css" rel="stylesheet" href="css/materialize.min.css"  media="screen,projection"/>

      <!--Let browser know website is optimized for mobile-->
      <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
     
      <!--Import jQuery before materialize.js-->
      <script type="text/javascript" src="https://code.jquery.com/jquery-2.1.1.min.js"></script>
      <script type="text/javascript" src="https://cdnjs.cloudflare.com/ajax/libs/materialize/0.97.6/js/materialize.min.js"></script>
    </head>
    <body>
      <h1 class="header center orange-text">Starter Template</h1>
    </body>
  </html>
```
Not much to say about this example, it's very basic. The MaterializeCSS code is the class field value in the h1 tag. This points to a CSS class that decides the look of the header. 
# Example 3: ReactJS and MaterializeCSS
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta http-equiv="Content-Type" content="text/html; charset=UTF-8"/>
  <meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1.0"/>
  <title>Starter Template - Materialize</title>

  <script src="https://fb.me/react-15.0.1.js"></script>
  <script src="https://fb.me/react-dom-15.0.1.js"></script>

  <!-- CSS  -->
  <link href="https://fonts.googleapis.com/icon?family=Material+Icons" rel="stylesheet">
  <link href="https://cdnjs.cloudflare.com/ajax/libs/materialize/0.97.6/css/materialize.min.css" type="text/css"    rel="stylesheet" media="screen,projection"/>
</head>
<body>
  <div class="section no-pad-bot" id="index-banner">
    <div class="container">
      <h1 class="header center orange-text">Starter Template</h1>
    </div>
    <div class="row center card-panel blue yellow-text" id="container">
       
    </div>
  </div>
  
  <script src="https://cdnjs.cloudflare.com/ajax/libs/babel-core/5.8.24/browser.min.js"></script>
    <!-- REACT CODE HERE -->
    <script type="text/babel">
      var ExampleApplication = React.createClass({
        render: function() {
          var elapsed = Math.round(this.props.elapsed  / 100);
          var seconds = elapsed / 10 + (elapsed % 10 ? '' : '.0' );
          var message =
            'React has been successfully running for ' + seconds + ' seconds.';

          return <h1>{message}</h1>;
        }
      });
      var start = new Date().getTime();
      setInterval(function() {
        ReactDOM.render(
          <ExampleApplication elapsed={new Date().getTime() - start} />,
          document.getElementById('container')
        );
      }, 50);
    </script>

  <!--  Scripts-->
  <script src="https://code.jquery.com/jquery-2.1.1.min.js"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/materialize/0.97.6/js/materialize.min.js"></script>
  </body>
</html>
```
Most of the above example is just from a MaterializeCSS template, but with a added ReactJS script. The ReactJS script is under the comment "REACT CODE HERE". It keeps track of how long the site has been opened and displays it on the webpage. We wanted to add it here just to show how ReactJS and MaterializeCSS would work together. 

# Example 4: ReactJS, Tomcat and Java EE
This example show how a ReactJS webpage can communicate with a Tomcat web server with the help of Java EE HttpServlets. First the Java code:
```java
package servlet;

import java.io.IOException;
import javax.servlet.ServletException;
import javax.servlet.annotation.WebServlet;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

/**
 * A HttpServlet is a Java EE class that has methods for handling http request such as GET, POST etc. 
 * To make your own servlet class extend the HttpServlet class and overwrite the doGet, doPost etc methods. 
 * The @Webserlvet annotation decides which url that leads to this servlet. In this case, if the server is local,
 * url: localhost:8080/react_test/ReactServlet would lead to this servlet. The react_test is the webapp/projekt
 * name and 8080 is the webserver port. 
 */
@WebServlet("/ReactServlet")
public class ReactServlet extends HttpServlet {

    private static final long serialVersionUID = 1L;
    private static int counter = 0;

    public ReactServlet() {
        super();
    }

	/**
	 * This is an example of the doGet method. Every method that handles http request takes a 
	 * HttpServletRequest request and a HttpServletResponse response. The request contains data from the 
	 * request. The response is what Java EE is going to send back to the client. In the example below the request
	 * gets forwarded to the index.html file. This means that the contents of that file will be included in the response.
	 */
	protected void doGet(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
		//Writes a JSON string as response to client request. 	
		response.getWriter().println("{\"data\" : " + counter + "}");
		counter++;
	}
}
```
A HttpServlet is a class that has methods for handling HTTP requests and responses. It has methods for each of the HTTP methods such as GET, POST e.t.c. A HttpServlet is also bound to a URL. This is done with the annotation just before the class code starts. In this case the servlet is bound to /ReactServlet. This means that all requests done to www.somepage.se/react_test/ReactServlet is routed to this class. The "react_test" part is the name of the web-application. The HttpServlet in above just handles GET requests, this is done in the doGet method. This method responds with the value of the counter in a JSON string and then increments the counter. Now to the ReactJS code that sends the request:
```javascript
var Counter = React.createClass({
	//Function that gets data from server and saves it in this.state.data
	//with the function this.setState
	loadCounterFromServer : function() {
	    $.ajax({
	    	//Url sent in
	        url: this.props.url,
	        dataType: 'json',
	        cache: false,
	        success: function(data) {
	          this.setState({data: data});
	        }.bind(this),
	        error: function(xhr, status, err) {
	          console.error(this.props.url, status, err.toString());
	        }.bind(this)
	      });
	},
	//Initial state function
	getInitialState: function() {
	    return {data: 0};
	},
	//This function gets called when the component gets rendered the first time.
	//It gets data from the server with the loadCounter function and then it sets an interval
	//for that function to be called. UI automatically updated when data changes. 
	componentDidMount: function() {
	    this.loadCounterFromServer();
	    setInterval(this.loadCounterFromServer, 1000);
	},
	//Render function for rendering the component.
	render : function() {
		//Native html element name starts with lower case.
		return (
			<div className="counter">
			<h1>{this.state.data.data}</h1>
			</div>	
		);
	}
});

ReactDOM.render(
  //React classes starts with upper case. The url will be available in the 
  //React counter class under this.props.url
  <Counter url="/react_test/ReactServlet"/>,
  document.getElementById('content')
);
```
The most important parts of this script are the componentDidMount and loadCounterFromServermethods in the Counter ReactJS class. The componentDidMount method gets called the first time the ReactJS class is rendered.In this case it gets information from the server once with loadCounterFromServer and then sets and interval for the same method to be called once a second. 
The loadCounterFromServer sends a GET request to the server and if it succeeds, uses the response to set the state of the class. States are private variables for a ReactJS class. Props are public that can be accessed from children components. When the state gets updated with new information the class is re-rendered automatically. Last but not least, the html code that gets sent from the server initially:
```html
<!-- index.html -->
<!DOCTYPE html>
<html>
  <head>
    <meta charset="utf-8" />
    <title>React Tutorial</title>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/react/15.0.1/react.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/react/15.0.1/react-dom.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/babel-core/5.8.23/browser.min.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/jquery/2.2.0/jquery.min.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/marked/0.3.5/marked.min.js"></script>
  </head>
  <body>
    <div id="content"></div>
    <!--  When the client receives this html code the client also sends a get request for the react.js file which is found in the content root  -->
    <script type="text/babel" src="react.js"></script>	
  </body>
</html>
```

# Other resources
Here are some other resources if you want to know more about ReactJS, MaterializeCSS or if you want to refresh your JavaScript and HTML knowledge.

* ReactJS: https://facebook.github.io/react/docs/getting-started.html
* MaterializeCSS: http://materializecss.com/getting-started.html
* JavaScript/HTML: http://www.w3schools.com/