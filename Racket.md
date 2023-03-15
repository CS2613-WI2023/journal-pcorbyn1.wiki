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

- You can invert boolean values in racket using the **not** exoression:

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
### Data Structures


   
## 🖥️ Supported Paradigms



## 🚗 Under-the-hood




















### ✔️ References

- [Intro](https://cs.uwaterloo.ca/~plragde/flaneries/TYR/)
- [Beautiful Racket](https://beautifulracket.com/)
- [Overall Info](https://docs.racket-lang.org/)