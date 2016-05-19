# Introduction
We have chosen to work with two frameworks, ReactJS and Skeleton. ReactJS is a JavaScript framework that makes it possible to update a web page without reloading the whole thing. This makes it possible to create highly dynamic content. Skeleton is a CSS framework that is used to create the look and feel of a website. It's also responsive, which it means that it adapts to the screen size, which in turn means that it will look good on desktops, laptops and mobile. 
To show how to use these two frameworks we have two examples. 

1. The first example is a simple webpage that toggles between two different strings when you press it. 
2. Second example is a simple code to show the differences between how you can set up the web page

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

# Example 2: Skeleton
```html
<!DOCTYPE html>
<html>
  <head>
    <meta charset="UTF-8" />
    <title>Hello Skeleton!</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/normalize/4.1.1/normalize.css">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/skeleton/2.0.4/skeleton.css">
  </head>
  <body>
  <div class="container">

  <!-- columns should be the immediate child of a .row -->
  <div class="row">
    <div class="one column">One</div>
    <div class="eleven columns">Eleven</div>
  </div>

  <!-- just use a number and class 'column' or 'columns' -->
  <div class="row">
    <div class="two columns">Two</div>
    <div class="ten columns">Ten</div>
  </div>

  <!-- there are a few shorthand columns widths as well -->
  <div class="row">
    <div class="one-third column">1/3</div>
    <div class="two-thirds column">2/3</div>
  </div>
  <div class="row">
    <div class="one-half column">1/2</div>
    <div class="one-half column">1/2</div>
  </div>

  </div>
  </body>
</html>
```
Not much to say about this example, it's a very basic website that shows how the columns work in skeleton

# Other resources
Here are some other resources if you want to know more about ReactJS, MaterializeCSS or if you want to refresh your JavaScript and HTML knowledge.

* ReactJS: https://facebook.github.io/react/docs/getting-started.html
* Skeleton: http://getskeleton.com/
* JavaScript/HTML: http://www.w3schools.com/