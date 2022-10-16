# React Experience Book

This page will contain everything related to react. like best practices, advanced topics, interview Q&A, optimization topics, and more

## Table of content
- [React Building Blocks](#main-building-blocks-of-react)
- [Quick Interview Topics](#quick-interview-topics)
  - [React component definition](#react-component-definition)
- [Javascript to react](#javascript-to-react)
- [Performance Optimization](#performance-optimization)
  - [Re rendering optimization](#react-re-rendering-optimization)
- [Security](#security)

# Main building blocks of react
- Components
- Props
- State

# Quick interview topics
- ## React component Definition
React component is a function placed in the script tag in the HTML document
```
<script type="text/jsx">
  const app = document.getElementById("app")

  function header() {
     return (<h1>Develop. Preview. Ship. 🚀</h1>)
   }

  ReactDOM.render(, app)
</script>
```
so the react function returns function at the end

# Javascript to React
## Javascript DOM Manipulation
If you want to Render a Basic HTML File to the browser web page you can use basic HTML tags and instruct the webpage how to display them
```
<html>
  <head>
    <title>Basic web page</title>
  </head>
  <body>
    <div>
      <h1>First Header</h1>
    </div>
  </body>
</html>
```
No using javascript you can interact directly and tell the browser get the initial page structure from the body section, then let javascript to manipulate the DOM with new content, this is useful if you have dynamic content that need some transformation before it get displayed, or if you want to fetch the data from a remote server then display it in the webpage, you need a way to manipulate the HTML document with new content, you can do something like this
```
<!-- index.html -->
<html>
  <body>
    <div id="app"></div>

    <script type="text/javascript">
      // Select the div element with 'app' id
      const app = document.getElementById('app');

      // Create a new H1 element
      const header = document.createElement('h1');

      // Create a new text node for the H1 element
      const headerContent = document.createTextNode(
        'Develop. Preview. Ship. 🚀',
      );

      // Append the text to the H1 element
      header.appendChild(headerContent);

      // Place the H1 element inside the div
      app.appendChild(header);
    </script>
  </body>
</html>
```
Now on time and with large-scale apps, building webpages this way will become a bit tricky especially since you need to deal with a lot of instruction if you want to display a single HTML element and append it to a parent element, for this react comes to live with a very simple command after you import react from unkpg.com to your head script, you can use react-dom, the package responsible to manipulate directly the DOM, you can do something like this 

```
<!-- index.html -->
<html>
  <body>
    <div id="app"></div>

    <script src="https://unpkg.com/react@17/umd/react.development.js"></script>
    <script src="https://unpkg.com/react-dom@17/umd/react-dom.development.js"></script>

    <script type="text/javascript">
      const app = document.getElementById('app');
      ReactDOM.render(<h1>Develop. Preview. Ship. 🚀</h1>, app);
    </script>
  </body>
</html>
```

Now this will throw an error tells you that `<h1>` is not a javascript code, for this babel as the transformation tool comes to live which translates the JSX `<h1>` tag inside the `script` tag to become a valid javascript code, then you can do something like this

```
<html>
  <body>
    <div id="app"></div>
    <script src="https://unpkg.com/react@17/umd/react.development.js"></script>
    <script src="https://unpkg.com/react-dom@17/umd/react-dom.development.js"></script>
    <!-- Babel Script -->
    <script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>
    <script type="text/jsx">
      const app = document.getElementById('app');
      ReactDOM.render(<h1>Develop. Preview. Ship. 🚀</h1>, app);
    </script>
  </body>
</html>
```

This is the difference between the imperative and declarative ways of coding
- **imperative is told the browser how to display the content step by step**
- **Declarative is the use of a service (react framework) that does everything behind the scene to give you the final result without dealing with DOM directly using a lot of manipulation commands (declare what you want and I will do it for you)**


# Performance Optimization
## React Re Rendering optimization

5 Topics that can be considered for re-rendering performance optimization

**react component will be re-rendered on every state or props change that happened:**
- that's why we use useState to store the data inside the component and manage the values of the state so on every change on the state the component will be re-rendered to respect the changed data and display it properly
- the cases that are mentioned below need to be aligned with your need, so based on the scenario that you're developing the component for the proper enhancement should be applied, and below are 5 main topics we can consider in preventing unnecessary re-rendering for the component

### useMemo and useCallBack
remember that not every time you can use these two methods as sometimes it might add more cost in your entire process if you don't need really to use it, you need always to compare the cost of memoization with the cost of the real function or value

### API call optimization with react query
React-Query](https://www.npmjs.com/package/react-query) - this package has a hook called useQuery , which can be used to cache every network request, every time you request a data the hook will get a copy of the cashed data and compare it with the data fetched then only if the data got changed it will provide the new version of the data to the component that causes at the end a re-render , but if the data is the same nothing gonna be changed

what react query will solve:
- Caching... (possibly the hardest thing to do in programming)
- Deduping multiple requests for the same data into a single request
- Updating "out of date" data in the background
- Knowing when data is "out of date"
- Reflecting updates to data as quickly as possible
- Performance optimizations like pagination and lazy loading data
- Managing memory and garbage collection of server state
- Memoizing query results with structural sharing

### Creating Memoized Selectors with Reselect
[Reselect](https://www.npmjs.com/package/reselect) is a third-party React library for creating memorized selectors. It is commonly used with Redux stores and has amazing features to reduce unnecessary re-renderings.

Reselect selectors are capable of computing derived data.
Reselect selectors do not recompute unless their arguments are changed.
They can be used as inputs to other selectors.

Here, the createSelector takes 2 selectors as the input and returns the memoized version. Selectors will not be computed again with this memoized version until the values are changed.

[reselect](https://www.npmjs.com/package/reselect)

### Replace useState() with useRef()
we use the useRef() Hook,so we can track the state changes without causing component re-renderings.

### Using React Fragments
React force you to wrap the entire component elements in a single parent wrapper, if that is not necessary you need to consider using fragment as it will have less performance cost in the implementation specially when you have a large scale app

# Security

## 1- XSS

### what is XSS:
XSS (cross-site scripting) i a technique that the attacker will use in order to inject a malicious script in order to steal sensitive information from the user,

### how XSS works
XSS works by using DOM manipulation to append a script into HTML document that will be executed by the nature of any browser

consider you have the following code

```html
<html>
   <body>
       <div id="validation">
       </div>
       <input placeholder="Enter your referral code below" />
       <button>Submit</button>
   </body>
</html>
```

```js
const validationElement=document.getElementById('validation');
const validationMessage=`Oops! This seems like an invalid referral code.`
validationElement.append(validationMessage);
```

because we are using **append()** method we open a vulnerability opportunity to an attacker for XSS attack

if an attacker could somehow update the validation message to become 

```js
Oops! This seems like an invalid referral code.
<script>
  ...
  alert('Congrats! You've won a prize');
  ...
</script>
```
 React does solve this by using ReactDOM which is auto scaping any HTML or scripting while rendering something to a JSX it convert every thing to a string before it appends it to the DOM

now if you want to inject an HTML to JSX (getting data from blog) then you need to use the danguereslySetInnerHTML attribute that takes an object with __html attribute then you can pass an HTML , remember React tells you that you are setting HTML **Dangueresly** then you need to specify a way to prevent XSS 

### how to prevent XSS with danguereslySetInnerHTML
simply by sanitizing your html data using tools like `dompurify`

```js
import DOMPurify from 'dompurify';

const sanitizedBlog=DOMPurify.sanitize(blog)

return (
   <div className="App">
     <div dangerouslySetInnerHTML={{__html: sanitizedBlog}}> </div>
   </div>
)
```

### how about useRef
if we use useRef as a escape hatches to get direct access to an HTML DOM then don't use ref.current.innerHTML this will open also a vulnerability to an attacker use instead ref.current.innerText 