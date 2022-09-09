# Know everything about javascript

## Table of content
- [Topics explaination](#topics-explaination)
  - [JavaScript execution context](#javaScript-execution-context)
  - [Prototype/Constructor Pattern](#prototype/constructor-pattern)
  - [JavaScript Call Stack](#javascript-call-stack)
     - [Javascript execution mechanism](#javascript-execution-mechanism)

# Topics Explanation
## JavaScript execution context

let's take the code below as an example:

```js
let x = 10;

function timesTen(a){
    return a * 10;
}

let y = timesTen(x);

console.log(y); // 100
```

When the JavaScript engine executes the JavaScript code, it creates execution contexts and Each execution context has two phases:
1. The creation phase
When the javascript engine executes the code, it creates the global execution context during this phase the engine does:
  1. creates the global object like `window` in the browser and `global` in nodejs
  2. creates `this` object and binds it to the global object
  3. setup the memory heap to be able to store variables and functions
  4. Store the variables declarations in the memory heap and assign undefine to them

so in the example above it does:

    * First, store the variables x and y and function declaration timesTen() in the global execution context.
    * Second, initialize the variables x and y to undefined.

then it moves to the execution phase

2. the execution phase:
During the execution phase, the javascript engine starts to execute the code line by line, 
assign values to the variables and execute function calls
when it reaches for the execution of the function calls javascript object creates for each function execution a `function execution context`, which is similar to the global execution context, with a difference that in `function execution context` javascript context creates an argument object that is referenced to all the parameters in that function 


> so to represent the lifecycle of the function execution also

  * In our example, the function execution context creates the arguments object that references all parameters passed into the function, sets this value to the global object, and initializes the parameter to `undefined`.

  * During the execution phase of the function execution context, the JavaScript engine assigns 10 to the parameter a and returns the result (100) to the global execution context

Javascript engine is using a call stack to keep tracking and manage the execution context for the global and functions execution contexts

## JavaScript Call Stack

Javascript Uses a call stack to keep track of execution it has information about what function is currently running and what function was invoked within that function

call stack used the LIFO principle in execution `last in first out`

### javascript execution mechanism

when the javascript engine executes the script, it creates a global execution context and pushes it to the top of the stack, when the execution starts running the code line by line, by reaching a function JS engine creates a function execution context and starts executing that function, during the execution of the engine reaches another function it creates again a function execution context and pushes it to the top of the stack and start running it when the function is finished, it pulls that function from the call stack and continues from where it left, the execution will stop once the stack is empty

taking this example:
```js
function add(a, b) {
    return a + b;
}

function average(a, b) {
    return add(a, b) / 2;
}

let x = average(10, 20);
```
This is how the call stack takes over the control of the execution step by step for the above example

![Screen Shot 2022-09-09 at 6 15 51 PM](https://user-images.githubusercontent.com/42891844/189370903-3a2abd5a-ad61-4c37-ad52-bf5891556566.png)


  

## prototype/constructor pattern

> in javascript, there is an object inheritance mechanism where the object can inherit prototypes and properties from another object

prototype/constructor pattern is the way where to create an object constructor and add methods to its prototype

```js
function Person(firstName, lastName) {
  this.firstName = firstName;
  this.lastName = lastName;
}

Person.prototype.getFullName = function () {
  return this.firstName + ' ' + this.lastName;
};

let p1 = new Person('John', 'Doe');
let p2 = new Person('Jane', 'Doe');

console.log(p1.getFullName());
console.log(p2.getFullName());
```

in this way we are creating a function that has a `prototype` property which is references an anonymous object and the anonymous object has a constructor property that references a Person function
the Person is a constructor function that holds properties and prototype methods, when you get an instance of the `Person type` you are accessing its prototypes methods
Now to add a function as a prototype we can access directly the prototype property inside Person that is already inherited from the anonymous object

all these mechanisms and pattern was used in ES5 to recreate the same Class in ES6, it introduces the class keyword where it's syntactic sugar of prototype/constructor pattern and it encapsulates all into one keyword

```js
class Person {
	constructor(firstName, lastName) {
		this.firstName = firstName;
		this.lastName = lastName;
	}
	getFullName() {
		return this.firstName + " " + this.lastName;
	}
}

let p1 = new Person('John', 'Doe');
let p2 = new Person('Jane', 'Doe');

console.log(p1.getFullName());
console.log(p2.getFullName());
```

In the Person class, the constructor() is where you can initialize the properties of an instance. JavaScript automatically calls the constructor() method when you instantiate an object of the class.

To verify the fact that classes are special functions, you can use the type of operator to check the type of the Person class.
```js
console.log(typeof Person); // function
```