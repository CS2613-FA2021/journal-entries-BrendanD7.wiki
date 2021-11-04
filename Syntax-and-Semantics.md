![](https://racket-lang.org/img/big-macros-class.png)

[Image Source](https://racket-lang.org/)

## **Starting Thoughts**
Out of the languages we've done in this course, Racket will be the most unique Language to learn. Having done CS1003 in my first year of school, I did a course on MATLAB. Given that I have experience using functional, high-level languages, but compared to MATLAB, Racket is quite unique, with the use of Lamba functions and the often awkward program structure.

## **Introduction to Racket**
Racket is a language that originates from the Scheme dialect of Lisp. Lisp is one of the oldest high-level functional languages so there is a lot of history behind it. Racket's first release was in 1995 and has retained support since then. The racket platform released by the developers includes DrRacket, an IDE for use to program using Racket, though Racket can be run from a terminal, DrRacket includes plenty of worthwhile features. Racket is a functional language, as well as being interpreted at runtime.

## **Basic Syntax**
One of the first things someone learning Racket will take notice of is the use of brackets for code. In Racket, code is surrounded by brackets. You can call on variables, or numbers without the need for brackets but for function definition and function use, the code is surrounded by brackets. Either round brackets or square brackets can be used, with the convention of square brackets being used for conditional statements.

The syntax is very simple in Racket, with most function names simply being the purpose the function serves, such as print.

Comments in Racket are indicated with semi-colons, which is weird coming from other languages which use semi-colons to indicate the end of a line. Block comments are indicated with #| to indicate the beginning, and |# to indicate the end of the comment, similar to "/** */" From java and Javascript. Block comments can span multiple lines and can also be nested. 

## **Data Types**
Among the languages we have learned so far, Racket is the most unique in terms of its data types. Racket supports most of the usual types of data but also includes support for machine languages, like binary and hexadecimal. The data types in Racket are as follows:
* Integers: Representing Integers
* Binary: Binary Numbers like b111, which evaluates to 7
* Octal: Octal Numbers like o111, which evaluates to 73
* Hexadecimal: Hexadecimal numbers like x111
* Reals: Representing real numbers like 2.929
* Rationals: Representing Rationals, like 1/2
* Complex Numbers: Complex numbers like 1+2i

## **Define Keyword**
The define keyword in Racket is used to define variables. Variable definition is pretty simple and just like Python and Javascript, it automatically declares the variable type when you assign it. To define a variable, the code is surrounded by brackets. Then the code starts with the keyword define, then the variable name, then the variable value.

Here is an example of declaring a variable: 

``` Racket
(define x 3)
```

## **Function Definitions**
In Racket, the keyword "lambda" is used to create functions. Function definitions can take many forms, such as allowing arguments, or even optional arguments

Here is an example of declaring a function in Racket, and calling on it:

``` Racket
(define area
      (lambda (radius)
        (* pi radius radius)))

(area 4)
```

## **Recursion**
Recursion is very useful in Racket. Recursion is the act of calling on a function repeatedly until the function reaches a specific case, known as the "Base Case", where after reaching this the function returns a result. Since Racket is a functional language, Recursion is useful due to it not requiring a mutable state. Functional Programming avoids mutable states, thus loops are not used due to their use of mutable states.

[Source for Lambda Functions](https://docs.racket-lang.org/guide/lambda.html)

# [Source for Racket Syntax Section](https://learnxinyminutes.com/docs/racket/)