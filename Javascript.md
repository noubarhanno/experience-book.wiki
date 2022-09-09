# Know everything about javascript

## What is prototype/constructor pattern in javascript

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

in this way we are creating a function that has a prototype property that is referenced an anonymous object and the anonymous object has a constructor property that references a Person function
Now to add a function as a prorotype we can access directly the prototype property inside Person that is already inherited from the anonymous object

all this mechanism and pattern was used in ES5 to recreate the same Class in ES6 , it introduce the class keyword where it's a syntactic sugar of prototype/constructor pattern and it encapsulate all into one keyword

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