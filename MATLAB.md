# Introduction

MATLAB is a powerful programming language and computing environment widely used in science, engineering, and mathematics.

# Syntax & Semantics

## Variables

All variables in MatLab are stored as matrices. If a variable is only one value, it is stored in a 1x1 matrix
Variable declaration is done the same way as in many other languages, using the assignment operator =
Data types are not included in the declaration, because the variable is automatically a matrix, and then the compiler decides at runtime what type of values the matrix holds

examples:

x = 5;
y = 'P';
z = "Hello!";
w = 3.14159;

## Operators ([source](https://www.mathworks.com/help/matlab/matlab_prog/matlab-operators-and-special-characters.html))

#### Arithmetic Operators

+ addition
- subtraction
.* element-wise multiplication
* matrix multiplication
./ element-wise right division
\ matrix left division
.^ element-wise power
^ matrix power
.' transpose
' complex conjugate transpose
Relational Operators
== equal to
~= not equal to
> greater than
<= less then or equal to
Logical Operators
& logical AND
| logical OR
~ logical NOT

### Printing

The function for printing in MatLab is disp().

examples:

x = 8;
y = 'MATLAB!';
disp(x);
disp(y);
% output:
6
'MATLAB!'

### Semicolons

In MatLab, you have the option to end statements with a semicolon (very cool)

The compiler will not give you an error for not ending a statement with a semicolon like in Java, but if there is no semicolon then that statement will be executed in the command window, so it is usually beneficial to include semicolons to avoid a lot of statements in the command window when you are running your program!

The exception is if you wanted something to show up in the command window. For example, if you want to print the value of a variable, you can  just type the variable without a semicolon instead of using the disp() function.

example

x = 10;
y = 10

% output
y =
     10

### Functions ([source](https://www.mathworks.com/help/matlab/ref/function.html))

MatLab has various useful built-in functions such as a sum function,
There is also the option to create your own functions, with the syntax function [y1,...,y2] = myFunction(x1,...,x2)
This declares a function named myFunction that accepts inputs x1,...,x2, and returns outputs y1,...y2.
note - function declarations also end with the end keyword.
After a function is declared, it can be called using the function name and passing in the parameters, the same as in most other languages.

example:
function ans = square(x)
    ans = x*x;
end

% separate script %

x = 5;
y = square(5);
disp(y);

% output: 25

MatLab is different than other languages in that functions have to be declared in a separate script, so you cannot declare a function and then use it within the same program.
The function must be declared inside a script that has the same name as the function. So, in the above example, the square function would be declared in a script titled 'square.m', and then the function could be called from a different script.

### Conditionals ([source](https://www.mathworks.com/help/matlab/matlab_prog/conditional-statements.html))

Conditional statements in MatLab are very similar to other languages, the main exception being that MatLab requires the end keyword to end each statement.

One minor but important detail is that in MatLab, and else if statement is written as one word, elseif not else if.

example:

a = 45;

if a < 30;
   disp('small');
elseif a < 80
   disp('medium');
else
   disp('large');
end

% output: 'medium'

### Comments
Single line comments in MatLab are done using the percent (%) character.
Block comments can be done with %{ and %}
% this is a single line comment

%{
this is
a 
block comment
%}

## Loops

### For Loops ([source](https://www.mathworks.com/help/matlab/ref/for.html))

The syntax for for loops in matlab is: for index = values statements end

note that MatLab relies on the end keyword to end all loops and conditional statements. This is different than other languages like Java that use things like curly braces ({}), or Python, which relies solely on indentation.

example:

for i = 1:5
   disp(i);
end

%output:
1
2
3
4
5

### While Loops ([source](https://www.mathworks.com/help/matlab/ref/while.html))
The syntax for while loops in MatLab is similar to that of for loops: while expression statements end

example:

i = 0;
sum = 0;
while i <= 10;
    sum = sum + i;
    i = i + 1;
end
disp(sum);

% output: 55

# Data Structures and Libraries

## Matrices and Arrays ([source](https://www.mathworks.com/help/matlab/learn_matlab/matrices-and-arrays.html))

Matrices are the core of MatLab. Every variable in a MatLab program is stored as a matrix.

Array creation in MatLab can be done using square brackets:

x = [1 2 3 4];
x now represents a 1x4 array

You can also use commas to separate the values in an array instead of spaces:

y = [5,6,7,8];

Either method is completely acceptable.

Array indexing can be done using parenthesis. It is important to note that unlike most other languages, indexing for arrays and matrices in MatLab begins at 1, not 0.

x = [12 18 22 40];
y = x(2);
disp(y);
% output: 18
A matrix is simply a two dimensional array.

In other languages such as Java, two dimensional array creation requires the use of nested loops. MatLab, however, is designed to make matrix creation very simple.

A matrix in MatLab is created the same way as an array, but uses semicolons to separate the rows of the matrix.

 x = [1 2 3; 4 5 6; 7 8 9];

x now represents a 3x3 matrix.

### Numbers

Numbers in MatLab are represented the same as in most languages.

MatLab supports various numeric types including: ([source](https://www.mathworks.com/help/matlab/matlab_prog/specify-hexadecimal-and-binary-numbers.html))

Integers ex. 5, 12, 137
Floating-point numbers ex. 20.877, 3.54
Complex Numbers ex. 2 + 3i
Infinity - represented in MatLab by inf
Not a number/does not exist - represented in MatLab by NaN
Hexadecimal - ex. 0x2A = 42
Binary - ex. 0b101010 = 42

In MatLab, all variables are stored as a matrix. So, if a variable is assigned one numeric value, it actually represents a 1x1 matrix of whatever type the numeric value is.
For example, if the following code is executed in MatLab: x = 5 the result is not that x is equal to 5, but that x is equal to a 1x1 matrix which holds the value 5.

### Booleans

True value in MatLab represented as true, and it is stored as a 1x1 logical array holding the logical value 1.
False value in MatLab represented as false, and it is stored as a 1x1 logical array holding the logical value 0.

### Characters and Strings ([source](https://www.mathworks.com/help/matlab/characters-and-strings.html))
MatLab supports the use of both characters and strings.

Characters in MatLab can be declared using single quotation marks:

ch = 'A';

Keeping in mind how MatLab operates, we know that ch now represents a 1x1 matrix of type char, holding the value 'A'.
Strings in MatLab can be declared using double quotation marks:

str = "Apple";

Once again, the value of str is not actually a string, but a 1x1 matrix of type string holding the value "Apple".

In MatLab you can also declare character and string arrays. These are done the same way as integer arrays:

fruit = ["Apple" "Banana" "Pear" "Orange"];

% indexing is also done the same way

disp(fruit(2));

% output: Banana
Character arrays can also be done in this way:

hello = ['h' 'e' 'l' 'l' 'o'];
disp(hello(5));

% output: 'o'

# Supported Paradigms

### Object-Oriented Programming ([source](https://www.mathworks.com/products/matlab/object-oriented-programming.html))

Object-oriented programming allows you to define objects that combine data together with method to operate on the data.
In MatLab, you can create objects that model behaviour of real world objects.
Objects in MatLab can be created using the classdef keyword.

# Under-the-hood

MATLAB is an interpreted language, which means that code is executed line by line by the MATLAB interpreter. When a MATLAB program is run, the interpreter reads the code, translates it into machine code, and then executes it immediately.

This process allows for rapid development and testing of code, as changes can be made and executed quickly without the need for a separate compilation step. However, because code is interpreted at runtime, it can be slower than compiled languages for large-scale computations.

MATLAB also includes a Just-In-Time (JIT) compiler, which can improve performance by dynamically translating frequently used code into machine code at runtime. The JIT compiler identifies hot spots in the code that are executed frequently, and then compiles those sections to improve performance.




