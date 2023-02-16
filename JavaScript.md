## ℹ️ Intro
⭐   JavaScript is a high-level programming language widely used for building web applications, user interfaces, and more!

## ✍️ Syntax & Semantics
### Variables
⭐ JavaScript is a loosely typed language so variables can hold any data type without declarations 🆒 

⭐ There are a few ways to declare variables in JavaScript:

~~~
const x = 1; // const - creates a variable that is constant and cannot be changed
var x = 1; // var - creates a variable that can be changed, if it is declared in a function it cannot be changed outside of the function
let x = 1; // let - creates a variable that can be changed
x = 1;
~~~
### Comments

⭐ One-Line comments -> //

⭐ Multi-Line comments -> /*(multiple lines of code)*/

### Classes 
⭐ You can create a class in JavaScript by using the keyword _**class**_

⭐ Classes must always have a `constructor()` method

⭐ JavaScript has `get` and `set` keywords that make mutators and accessors really easy to implement!
* Example class:

~~~
class Saddle {
    constructor(material, width, price) {
        this.material = material;
        this.width = width;
        this.price = price;
    }

    get getMaterial() {
        return this.material;
    }

    get getWidth() {
        return this.width;
    }

    get getPrice() {
        return this.price;
    }

}
~~~
      
### Functions
⭐ Functions in JavaScript must have the _**function**_ identifier

 ❗ JavaScript functions do **not** require return types which makes JavaScript very developer friendly as it is more intuitive!

* Example function:

~~~
function toString(){
    return "Hello this is " + name + JavaScript Journal!";
}
~~~

### Methods

⭐ Methods can be called on objects in JavaScript

* Example Method:
 
~~~
person.name = function () {
  return this.firstName + " " + this.lastName;
};
~~~

## 📚 Data Structures & Libraries
### Data Structures
⭐ JavaScript has **primitive (built in)** and **non-primitive (not built in)** data structures

⭐ Some of the _primitive_ data types in JavaScript are:
* Arrays
~~~
const array1 = []; // an empty array
const array2 = [1,2,3,4]; // a filled one-dimensional array
const array3 = [          // a filled two-dimensional array
               [1,2,3],
               [4,5,6],
               [7,8,9],
               ]
~~~

* Objects (Hash Tables)
~~~
const myObj = {
        prop1: "This",
        prop2: "is",
        prop3: "an",
        prop4: "object"
}
~~~

❗ **JSON (JavaScript Object Notation)** is a text-based format for representing structured data that can be used independently from JavaScript! Many programming environments must parse and generate JSON for data  

* JSON Structure:

~~~
{
"employees":[
  {"firstName":"John", "lastName":"Doe"},
  {"firstName":"Anna", "lastName":"Smith"},
  {"firstName":"Peter", "lastName":"Jones"}
]
}
~~~

⭐ Some other Data Structures that can be implemented in JavaScript are:
* Stack
* Queue & Priority Queue
* Linked List
* Tree

❗ As you can see, JavaScript supports all the common data structures needed to implement many algorithms!

### Libraries
⭐ JavaScript has some popular libraries such as:
* React - a popular front-end library for web development that allows developers to create reusable components
* jQuery - a library that simplifies the use of HTML documents
* D3.js - a library for manipulating documents based on data 

### Frameworks
⭐ Alongside some fabulous libraries, JavaScript also has several supported frameworks such as:
* AngularJs - used to create front-end of web apps
* Bootstrap - also used for front-end web development
* Vue.js - another front-end framework
   
## 🖥️ Supported Paradigms

❗ JavaScript is a _multi-paradigm_ language - some of the paradigms it supports are:
* Object Oriented Programming
* Functional Programming
* Procedural Programming
* Asynchronous Programming

❗ There are seven built-in types in JavaScript (although you do not need to declare them), they are:
* null
* undefined
* boolean
* number
* string
* object
* symbol

Variables in JavaScript do not have types however the values stored inside them do!
 
These types can be found by using the `typeof()` operator

⭐ Object-Oriented Programming

* OOP is a paradigm that focuses on objects and their reusability & relation

* In JavaScript, Classes can be created and used as objects within other classes 

* JavaScript also allows _inheritance_ which is the ability to create a hierarchy of classes that share a set of attributes and methods

* Inheritance Example:
~~~ 
// parent class
class Person { 
    constructor(name) {
        this.name = name;
    }

    greet() {
        console.log(`Hello ${this.name}`);
    }
}

// inheriting parent class
class Student extends Person {

}

let student1 = new Student('Paige');
student1.greet();
~~~

⭐ Asynchronous Programming 

* paradigm supported by JavaScript that allows your program to start a long-running task and still respond to other events while the task runs

* implemented by using asynchronous callbacks or promises  

* commonly used in web development

❗ Asynchronous Programming makes programs faster and more responsive - improving overall performance!

* Example of an Asynchronous Function:

~~~
async function f() {

  let promise = new Promise((resolve, reject) => {
    setTimeout(() => resolve("done!"), 1000)
  });

  let result = await promise; // wait until the promise resolves (*)

  alert(result); // "done!"
}

f();
~~~

⭐ Functional Programming 

* Paradigm focused on using functions to solve problems 

* Commonly used for data processing & analysis

⭐ Procedural Programming

* paradigm based on the concept of the procedure call.

* procedures contain a series of computational steps

* any given procedure might be called at any point during a program's execution, this can be done by other procedures or itself


## 🚗 Under-the-hood
⭐ JavaScript is a single-threaded and synchronous language: It can only execute one thing at a time & it executes them line by line from top to bottom.

⭐ JavaScript can be used for both _scripting_ & _programming_

⭐ The JavaScript Engine:

 * JavaScript Engine is a program that executes the javascript code 

 * Similar to the JVM (Java Virtual Machine) these machines (or engines) are what make the computer understand the code written by us (humans!). It 
   translates the JavaScript code into a language the computer understands. 

 * This makes JavaScript easier for humans to read and understand but essentially more difficult for a computer to understand.

❗ JavaScript is a _high-level interpreted_ programming language meaning there is a strong abstraction from the details of the computer. 


###  References 
1. [Syntax & Semantics](https://www.w3schools.com/js/js_syntax.asp)
2. [Paradigms](https://javascript.plainenglish.io/what-are-javascript-programming-paradigms-3ef0f576dfdb)
3. [Data Structures](https://www.freecodecamp.org/news/data-structures-in-javascript-with-examples/)

