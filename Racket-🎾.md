## ℹ️ Intro
⭐   Racket is a modern functional programming language, it is a dialect of Lisp and Scheme. Racket is considered a language-oriented programming language 

## ✍️ Syntax & Semantics
⭐ The syntax of Racket is based on S-expressions, these are simple expressions that use parentheses to denote a function call or a list. Here are some features of Racket's syntax:

### Variables

- Racket uses the let expression to define variables. This allows you to bind a value to a variable name so it can be used in your code!

❗ Example: `(let ((x 2)) x)`

### Comments 

- There are two types of comments in Racket:

 1. **Line comments**: Line comments start with a semicolon (;) and extend to the end of the line. Line comments are used to add short, one-line 
 explanations to your code. For example, the following code uses a line comment to explain the purpose of a variable:

`(define x 10) ; Initialize x to 10`

 2. **Block comments:** Block comments start with #| and end with |#. Block comments can span multiple lines and are used to add longer, more detailed 
 explanations to your code. For example:

~~~
#|
This is a block comment.
It can span multiple lines.
Useful for explaining complex code.
|# 
~~~

### Parenthesis

- Every expression in Racket is enclosed in parenthesis. 

- This includes function calls, mathematical expressions and variables: 

~~~
(define (square x)
  (* x x))

; Call the "square" function with the argument 5
(square 5)
~~~

### Prefix Notation

- Racket uses prefix notation for all its functions, meaning the function name comes first then its arguments

❗ Example:

`(+ 2 3); Add two numbers together`


### Conditional statements & booleans

- In Racket, a true boolean is represented as `#true` or `#t` and false is `#false` or `#f`

- You can invert boolean values in racket using the **not** expression:

   ~~~
   (if (not #false) 'true 'false) ; 'true 
   (if (not #true)  'true 'false) ; 'false
   ~~~

- The **cond** expression in Racket supports any number of condition branches, and an optional **else** branch

- cond evaluates the condition on the left side of each branch and stops at the first one that results in true, then it evaluates the right side of the branch. 

❗ Example

~~~
(cond  [(= 42 (* 6 7)
     "foo"     
      42     
      'first-true-result]  
[(= 42 (+ 21 21)) 'second-true-result]  
[else 'else-result])
~~~

### Equality 

- Racket has an equals `?` expression that allows you to check if two values are equal and return a boolean based on the result

❗ Example: `(equal? 1 #t); checks if 1 == #t, will return #f for false`

### Anonymous functions (lambda)

- you can define anonymous functions in racket using a **lambda function**

     - Anonymous function is a function that does not have a name and is defined inline within code

❗ Example: In this example the variable `add-ten` holds a lambda function which takes an argument `x` and returns the result of adding 10. When we call the `add-ten` function with an argument of 5 the lambda function is evaluated with `x` equal to 5 and will return 15

~~~
; Define a variable "add-ten" that holds a lambda function
(define add-ten (lambda (x) (+ x 10)))

; Call the "add-ten" function with the argument 5
(add-ten 5)
~~~

## 📚 Data Structures & Libraries

⭐ Racket has a variety of data structures and libraries which makes it a versatile language that can execute a range of programming tasks. 

### Data Structures

- **Lists**
      - Lists in Racket are singly-linked
      - Lists are created using parentheses and commas to separate elements & can be filled with any type of value, including other lists
     
❗ Example

~~~
(list 1 2 3 4)
(list (list 1 2) (list 3 4))
(build-list 10 values) ; creates a list of size 10 out of the variable values 
~~~


- **Vectors**
       - Vectors are like lists, but with random access. Vectors are created using the `vector` keyword, and are indexed using square brackets.

❗ Example

~~~
(make-vector 3 2)
(define v (make-vector 5 (box 3))
(set-box! (vector-ref v 0) 7)
~~~

- **Hash Tables**
        - Hash tables are associative arrays, which allow you to store and retrieve values based on keys. Hash tables are created using the hash 
          keyword, and can have any type of value as a key or a value.

❗ Example:  `(hash-ref (hash) "hi")`
        
- **Sets**
      - Sets are collections of unique values. 
     
### Libraries 

- **Standard Libraries**
     - Racket's standard library provides a range of built-in functions and data structures that are used in most Racket programs. Some of the key 
       features include support for input/output, regular expressions, and concurrency.

- **GUI Libraries**
     - Racket provides several GUI libraries, including a built-in library called `racket/gui`.

- **Math Libraries**
     - Racket has a range of math libraries, including support for complex numbers, matrices, and statistical functions.


   
## 🖥️ Supported Paradigms
⭐ Racket is a multi-paradigm programming language so it supports multiple different programming paradigms. The main paradigms supported by racket are:

### Functional Programming

- Racket is primarily a functional programming language, which means it supports the creation and manipulation of functions as first-class objects. In Racket, functions are treated as values and can be passed as arguments to other functions, returned as values from functions, and stored in data structures.

### Object-Oriented Programming

- Racket also supports object-oriented programming (OOP). Racket's OOP system is based on the message-passing paradigm, where objects send messages to each other to interact. Racket's object system provides support for classes, objects, inheritance, and encapsulation. Racket's OOP system is based on the class and struct keywords.

### Concurrent Programming

- Racket also provides support for concurrent programming through its thread library. Racket's thread library provides support for creating and managing threads, synchronization primitives like locks and semaphores, and communication between threads.

## 🚗 Under-the-hood

### Performance

⭐ Racket is an interpreted and compiled language 

⭐ The Racket compiler creates bytecode from the Racket code which is executed by the Racket VM

⭐ Racket provides a Just-In-Time (JIT) compiler, which is a type of compiler that generates machine code at runtime, rather than ahead of time. 


### Memory 

⭐ Racket uses both malloc and allocation functions provided by a garbage collector

⭐ Racket CGC uses a conservative garbage collector. This garbage collector normally only recognizes pointers to the beginning of allocated obje

## 🧠 My thoughts

- Overall I was not the biggest fan of Racket as the documentation was not as extensive and helpful as Python & JavaScript so it was difficult to figure out errors and bugs.  

### ✔️ References

- [Intro](https://cs.uwaterloo.ca/~plragde/flaneries/TYR/)
- [Beautiful Racket](https://beautifulracket.com/)
- [Overall Info](https://docs.racket-lang.org/)
- [Performance](https://docs.racket-lang.org/guide/performance.html)
- [Memory](https://docs.racket-lang.org/inside/im_memoryalloc.html)