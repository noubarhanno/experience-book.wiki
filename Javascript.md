# Know everything about javascript

## Table of content

## JavaScript execution context


## prototype/constructor pattern
### What is the prototype/constructor pattern in javascript

in javascript, there is an object inheritance mechanism where the object can inherit prototypes and properties from another object

* prototype/constructor pattern is the way where to create an object constructor and add methods to its prototype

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

To verify the fact that classes are special functions, you can use the typeof operator of to check the type of the Person class.
```js
console.log(typeof Person); // function
```