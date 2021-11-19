![](https://racket-lang.org/img/racket-logo.svg)

[Image Source](https://racket-lang.org/)

# **Introduction to Racket**
Racket is a language that originates from the Scheme dialect of Lisp. Lisp is one of the oldest high-level functional languages so there is a lot of history behind it. Racket's first release was in 1995 and has retained support since then. The racket platform released by the developers includes DrRacket, an IDE for use to program using Racket, though Racket can be run from a terminal, DrRacket includes plenty of worthwhile features. Racket is a functional language, as well as being interpreted at runtime.

## **Starting Thoughts**
Out of the languages we've done in this course, Racket will be the most unique Language to learn. Having done CS1003 in my first year of school, I did a course on MATLAB. Given that I have experience using functional, high-level languages, but compared to MATLAB, Racket is quite unique, with the use of Lamba functions and the often awkward program structure.

# _**Syntax and Semantics**_

![](https://miro.medium.com/max/1400/1*kTeOHJWyLhInAWW7Qg_9HQ.jpeg)

[Image Source](https://levelup.gitconnected.com/an-introduction-to-sliding-window-algorithms-5533c4fe1cc7)

## **Basic Syntax**
One of the first things someone learning Racket will take notice of is the use of brackets for code. In Racket, code is surrounded by brackets. You can call on variables, or numbers without the need for brackets but for function definition and function use, the code is surrounded by brackets. Either round brackets or square brackets can be used, with the convention of square brackets being used for conditional statements.

The syntax is very simple in Racket, with most function names simply being the purpose the function serves, such as print.

Comments in Racket are indicated with semi-colons, which is weird coming from other languages which use semi-colons to indicate the end of a line. Block comments are indicated with #| to indicate the beginning, and |# to indicate the end of the comment, similar to "/** */" From java and Javascript. Block comments can span multiple lines and can also be nested. 

## **Data Types**
Among the languages we have learned so far, Racket is the most unique in terms of its data types. Racket supports most of the usual types of data but also includes support for machine languages, like binary and hexadecimal. The data types in Racket include but is not limited to:
* Integers: Representing Integers
* Binary: Binary Numbers like b111, which evaluates to 7
* Octal: Octal Numbers like o111, which evaluates to 73
* Hexadecimal: Hexadecimal numbers like x111
* Reals: Representing real numbers like 2.929
* Rationals: Representing Rationals, like 1/2
* Complex Numbers: Complex numbers like 1+2i

[Source for Data Types](https://docs.racket-lang.org/guide/datatypes.html)

## Arithmetic Operators
Racket includes plenty of built-in arithmetic functions. The operators are used to perform mathematical functions. Below is a list of some commonly used arithmetic operators:
* `+`    Performs Addition on the given numbers
* `-`    Performs Subtraction on the given numbers
* `*`    Performs multiplication on the given numbers
* `/`    Performs division on the given numbers
* `expt` Performs an exponent operation of the given numbers
* `abs`  Returns the absolute value of a number

### Trigonometric Operators
Racket includes a number of trigonometric functions, these can be used to compute a variety of trigonometric functions. Below is a list of commonly used trigonometric operators:
* `sin` `cos` `tan`     Computes the sin,cos, or tan of given numbers in radians
* `asin` `acos` `atan`  Computes the angle of the given numbers in radians

[Source for Arithmetic](https://docs.racket-lang.org/reference/generic-numbers.html#%28part._.Arithmetic%29)

## Defining Variables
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

[Source for Lambda Functions](https://docs.racket-lang.org/guide/lambda.html)

## Conditional Statements
Conditional statements in Racket use the keywords "cond" and "if". Conditionals are used to determine the outcome of a statement based on a set of conditions. The usual format for conditional statements is as follow:
* `(cond [Condition 1] [condition 2] [condition n])`
* `(if (< x y) #t #f))`

## **Recursion**
Recursion is very useful in Racket. Recursion is the act of calling on a function repeatedly until the function reaches a specific case, known as the "Base Case", where after reaching this the function returns a result. Since Racket is a functional language, Recursion is useful due to it not requiring a mutable state. Functional Programming avoids mutable states, thus loops are usually avoided.

[Source for Recursion](https://beautifulracket.com/explainer/recursion.html)

## Pros and Cons of Racket Syntax

|              Pros              |             Cons               |
| -------------------------------| ------------------------------ |
|          Short code            | Can be confusing to understand |
| Expansive Mathematic Features  |         Lack of loops          |
| Simple Syntax                  |   Code is not descriptive      |
| Wide Variety of use cases      | Can be ugly to look at         |
| Wide Variety of data types     |    Lack of variety in code reusability |

# [Source for Racket Syntax Section](https://learnxinyminutes.com/docs/racket/)
 

# _**Data Structures and Libraries**_

![](https://i.imgur.com/1tM6aWT.png)

[Image Source](https://beautifulracket.com/explainer/data-structures.html)

## Pairs
Pairs hold two values of any type. Once a pair is declared, it is immutable, meaning the elements are constant. As such, pairs are declared as constants. Outside of the rare case where there are only 2 values assigned to a structure, pairs do not have much use, often a list is a better alternative even if you expect to only have 2 elements. 
Here is an example of a pair declaration:
`(cons 12 24)`

## Lists
A list can contain any number of values. The values in a list do not have to be a specific type. Lists are useful for storing data that will either be used by a function or was returned by a function. Lists can be created as follows: 
``` Racket
(define x '(1 2 "Hi"))	; Creates a variable x, With Elements 1 2 and "Hi"
```
Lists have many built-in features such as: 
* `length` Returns the length of the list
* `append` Allows for the addition of items to a list
* `filter`  Filters out specific elements of the list based on a given condition
* `remove` Removes a given element from a list

## Hash Tables
Hash tables in Racket operate similarly to other languages. A hash table maps each of its keys to a single value. Keys and values can be of any data type. This can be useful for creating structures where there will be elements of many different types. Hash tables are indexed by their keys. A hashtable is also mutable.

### [Source for Data Structures](https://beautifulracket.com/explainer/data-structures.html)

## **DrRacket**
DrRacket is the pre-included IDE for use with Racket. DrRacket includes a terminal for Racket output, a debugger, a syntax checker, and support for various Racket features. Having a preinstalled IDE with the developer's backing is great because if anyone knows how a Racket IDE should work, it would be the Racket creators. The inclusion of DrRacket is helpful as Racket is not a very popular language, so its support in other IDEs such as VSCode is not expansive.

### **My nitpicks on DrRacket**
DrRacket is very helpful, but I find that the IDE itself is not desirable to code in. Early on I found myself disliking the look of the window, with how bright it is, and the colors not contrasting in a desirable way. I also dislike how text is highlighted when you click on specific areas of text, where it highlights the code block automatically and hides the text pointer that I wanted to see. I stuck with using DrRacket due to how much it assists in program creation, but my dislike for the visuals of it stuck with me the entire time I worked with it.

### **DrRacket Window**
![](https://i.imgur.com/8Yx0GEf.png)

## **Included Libraries**
Racket includes support for a variety of pre-included languages that serve multiple purposes. These languages are capable of carrying out separate functionalities within the Racket language. Languages are chosen in the first line of the program, where the syntax `#lang "LanguageName"` is used to indicate the Language to be used.  Additional languages and dialects can be added using a require statement, which usually follows the form: `(require (require languageName/DialectName))`. Languages can also be created by Racket users, for other Racket programmers to use.
 
A Language declaration must be the first line of code, and extra language imports can be included after the initial language is chosen. Below are some examples of the Languages included in Racket.

### **#lang racket**
Racket is the default language type for Racket. This language is used for Functional programs, usually in the form of scientific or mathematic uses.

### **#lang slideshow**
Slideshow specializes in creating slide presentations. Using a Racket to create a slide show has many benefits, such as the use of figures and diagrams created in Racket. Unlike PowerPoint, creating slides using slideshow has no creation interface, the programmer instead creates the presentation from scratch. Slideshow also includes plenty of useful features for joining diagrams and images created in the program, as seen in question one of the red block assignment where we created a series of colored shapes using a slideshow. Below is an example of the slideshow language in use.

![](https://i.imgur.com/sopJDja.png)

[Source for Slideshow](https://docs.racket-lang.org/slideshow/)

## Pros and Cons of Racket Data Structures and Libraries

|              Pros              |             Cons               |
| -------------------------------| ------------------------------ |
| Wide Variety in data structures|  Many Data structures have bad performance |
| DrRacket is helpful            |  Iterating through data structures not ideal for large collections|
| Language Declaration is useful |  *******|
| Expansive native support       |  *******|

# _**Supported Paradigms**_

## Functional 
Functional programming is the main paradigm of Racket. Similar to its parent languages Scheme and lisp, Racket was also developed as a functional language. Functional programming is a paradigm where programs consist of pure functions. Pure functions take in data, and process only that data to return a result. As such a pure function always returns the same result for a given input and cannot be affected by mutable states. A functional program follows a sequence of imperative statements that determine the path the program will follow. In Racket, you can define higher-order functions, which are functions that take in other functions as an argument. They are closely related to first-class functions as they both allow functions as arguments and results. Below is an example of a High-order function adapted from [Function Source](http://people.cs.uchicago.edu/~adamshaw/cmsc15100-2017/typed-racket-guide/part-09.html)

```Racket
(: add : Number -> Number -> Number)
(define (add x)
  (local
    {(: add-x : Number -> Number)
     (define (add-x y) (+ x y))}
    add-x))
```

## Object-Oriented
Object-Oriented programming is fully supported in Racket. Object-oriented programming is a paradigm where functions are defined as classes, which can contain several functions and variables. Classes in Racket can be overwritten and mutated. Classes also support inheritance where a class can be derived from a superclass. In Racket classes are defined using the class function, as well as the % symbol to indicate the class name. Below is an example of a class created in racket, adapted from [Class Source](https://docs.racket-lang.org/reference/createclass.html)

```Racket
(define point%
  (class object%
    (super-new)
    (init-field [x 0] [y 0])
     (define (get-x) x)
    (define (do-get-y) y)
    (public-final get-x [do-get-y get-y])))
```
[Source for Object-Oriented Programming](https://docs.racket-lang.org/reference/mzlib_class.html)

## Pros and Cons of Programming Paradigms

|              Pros                 |             Cons               |
| --------------------------------- | ------------------------------ |
| Functional Programming works great| Lack of variety in paradigms   |
| Object-oriented inclusion is good | Non-Functional Programming is not ideal|

# _**Under the Hood**_

![](https://biomedicalodyssey.blogs.hopkinsmedicine.org/files/2020/02/programming-code-window-GettyImages-1124838925_640.jpg)

## **#lang Line**
The purpose of the Language Declaration serves is to indicate to Racket which reader the language should use to interpret the code. As such, the language must be the first line of code since everything afterward is passed through the reader that is chosen by the #lang line. There are many examples in racket of languages that can be chosen in lang, such as slideshow, br, racket, and many more. Once the main language has been chosen, the racket runtime will know which language to interpret the program in.

### [Source for #lang Under the Hood](https://beautifulracket.com/explainer/lang-line.html)

## Runtime
Racket is a scripting language, as such, it is interpreted at runtime. The interpreter is determined by the lang line and from that declaration, the program is interpreted using that language. There are many benefits to interpreted languages, which include easy testing and debugging. Since the program runs so quickly after making a change, it is a lot easier to make changes to test fixes for the program. The main disadvantage of interpreted languages is that the runtime can be slower relative to compiled languages like C++ and Java.

## Memory Management
Racket allows for manual garbage collection, as well as automatic garbage collection. The garbage collector relies on pointers. Racket has a malloc function that allows for memory allocations. Racket CGC (Conservative Garbage Collector) has a conservative garbage collector, while Racket 3m has a precise garbage collection. Racket CGC recognizes pointers at the beginning of allocated objects. 

## My opinions
I Personally found Racket to be a weird language. The syntax is awkward and quite ugly. However, I did appreciate how short the code was for each solution. Racket is able to maintain minimal code while providing a pretty complex solution which is great. Having used Matlab previously, I do not see any advantage to using Racket over it or other Functional alternatives, especially due to how little support Racket has within the greater programming community compared to the other more popular options. I do not see myself ever using Racket again, but learning it was an interesting look into Functional Languages.


![](https://racket-lang.org/img/racket-con-2018.png)

[Image Source](https://racket-lang.org/)

# _**Additional Resources**_
[Racket Tutorial](https://www.youtube.com/watch?v=n_7drg-R-YY)

[DrRacket Explanation](https://www.youtube.com/watch?v=eeyjTatp_fI)

[Official Racket Documentation](https://docs.racket-lang.org/)

[Beautiful Racket Tutorials](https://beautifulracket.com/)
