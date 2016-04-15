# Introduction
We have chosen to work with two JavaScipt frameworks, ReactJS and MaterializeCSS. ReactJS is a JavaScript framework that makes it possible to update a webpage without reloading the whole thing. This makes it possible to create highly dynamic content. MaterializeCSS is a JavaScript/CSS framework that is used to create the look and feel of a website. 
To show how to use these two frameworks we have created four examples. 

1. The first example is a simple webpage that toggles between two different strings when you press it. 
2. The second example is a simple static MaterializeCSS page.
3. The third example is a combination of ReactJS and MaterializeCSS.
4. The fourth example is a simple ReactJS page that talks to a Tomcat web server. In this example the server code is also included. 

# Example 1: Simple ReactJS
```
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
      <!-- 
      var LikeButton = React.createClass({
        getInitialState: function() {
          return {liked: false};
        },
        handleClick: function(event) {
          this.setState({liked: !this.state.liked});
        },
        render: function() {
          var text = this.state.liked ? 'like' : 'haven\'t liked';
          return (
            <p onClick={this.handleClick}>
              You {text} this. Click to toggle.
            </p>
          );
        }
      });
      ReactDOM.render(
        <LikeButton />,
        document.getElementById('example')
      );
    </script>
  </body>
</html>
```