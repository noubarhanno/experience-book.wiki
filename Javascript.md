# Know everything about javascript

## Table of content
- [Scripts](#scripts)
  - [How scripts works](#how-scripts-works)
- [Classes and execution mechanisms](#classes-and-execution-mechanisms)
  - [JavaScript execution context](#javaScript-execution-context)
  - [Prototype/Constructor Pattern](#prototype/constructor-pattern)
  - [JavaScript Call Stack](#javascript-call-stack)
     - [Javascript execution mechanism](#javascript-execution-mechanism)
  - [Javascript Event Loop](#Javascript-event-loop)
# How scripts work
Scripts are added to the HTML document where we want to do a DOM manipulation
// add more explanation here for later

# Classes and execution mechanisms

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

=======================================================================================================================================
=======================================================================================================================================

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

### as Summary
Javascript uses a call stack to manage the execution of the codes from top to bottom, and because it's a single-threaded language it has only one stack, and this stack has a size, if during the execution this task exceeded the size limit, it throws `stack overflow` error, where it cannot continue, this could be produced when you have recursion function with no stop condition

Javascript executes the code line by line as it is a single-threaded scripting language so it's synchronizes

but on the other hand, javascript can run Asynchronizes functions, which means that it can continue executing functions while the previous function didn't return data yet, for this there is a mechanism called `event loop` to handle the execution of the Asynchronizes functions

=======================================================================================================================================
=======================================================================================================================================

## Javascript event loop

Since Javascript is single-threaded, it starts executing the code line by line, each function will be added to the top of the stack and start executing it until it reaches the second function then it will also be added to the top of the stack and start executing it

now when we have a function that takes time in execution, javascript will stop any execution until the current function is finished this function is called `blocking function` like the example below
```js
function(){
console.log('first sentense')
let i = 1000000;
while (i>0){
i--;
}
console.log('done');
}()
```
in this function, the while loop will take a long time to be executed, then it blocks any other execution until it is finished then I will print done

> imagine on the web, in this mechanism the user cannot interact with the browser until the while loop finishes its job and the page will be hunged

however, in javascript, we have Asynchronize functions where the event loop comes in place to manage the execution of the functions that take time in finishing execution, javascript engine will add the Async function to a callback stack and let the event loop monitor the callstack when the call stack is finished it will take the first item added to the callback and re-put it in the call stack to be executed, but when the call stack is not empty it will start until executing all functions inside the stack then the event loop will pop our the function from the callback and putting it in the call stack for execution

this mechanism will explain why when we have a setTimeout function with 0 times will not be executed immediately but anything below the setTimeout will be executed first before the setTimeout callback is executed, that is because the nature of the event loop will look for all the functions that is Async and when it reaches them will put them in a callback stack before start getting them again in the call stack for the execution after all the sync functions got executed

![Screen Shot 2022-09-09 at 6 51 48 PM](https://user-images.githubusercontent.com/42891844/189378991-0f700266-933f-430f-bed2-d5f3e9da5890.png)
![Screen Shot 2022-09-09 at 6 52 02 PM](https://user-images.githubusercontent.com/42891844/189379044-12abcc2e-743d-4b32-a0d7-220e5b2da8e5.png)
![Screen Shot 2022-09-09 at 6 52 16 PM](https://user-images.githubusercontent.com/42891844/189379083-3511f995-80de-4088-aa89-ebb1e2f7350e.png)

this picture illustrate the WebAPI, call stack and event loop with callback stacks

![Screen Shot 2022-09-09 at 6 52 52 PM](https://user-images.githubusercontent.com/42891844/189379212-968127ad-b8d8-4cf5-8083-5793ed7e077f.png)


=======================================================================================================================================
=======================================================================================================================================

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