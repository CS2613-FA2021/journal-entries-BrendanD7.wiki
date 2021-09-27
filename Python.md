# _**Syntax and Semantics**_
![](https://www.python.org/static/community_logos/python-logo.png)

Image Source: https://www.python.org/community/logos/

## **Starting thoughts and beginning knowledge**
When it comes to programming languages there tends to be a lot of similarities between different languages. There are many differences in the Syntax of different languages, but often there is an equivalent of most functions in a variety of other languages. Having prior knowledge in Java made transitioning to Python quite simple, as I found there was quite a lot of similarities and overlap. I began my research into Python by learning the similarities to Java, if I can understand how a function works within Java it made the only obstacle learning the new Syntax. 

## **Basic connections to Java**
The first thing I checked once I started learning Python was the vocabulary for the language, to compare it to what I know from Java. Here I found the Python alternatives to common functions I know from Java, such as print(), Conditional Statements, input(), imports, and others.

![](https://1000logos.net/wp-content/uploads/2020/09/Java-Logo-500x313.png)

Image Source: https://1000logos.net/java-logo/

## **Python Data Types**
In Python there are a number of commonly used data types, these include but are not limited to: int (Integers), float (Floating Point Numbers), str (Strings).

## **Declaring variables**
Early on I discovered that you do not need to declare a type for variables within Python like you do in java, as python mostly does this on its own. You can edit the type of a variable through code but you do not initially need to declare the variable as an int for example.
Typically following this structure a variable is declared quite simply: num = 2 or name = Brendan.
It is also possible to change the type of a variable quite simply: num = str(2)

## **Colons**
In java most lines end with a semi colon to indicate the end of the line, this is not necessary within java as the interpreter handles reading the program differently. In Python colons are used to represent an indented block, typically used at the start of operations and conditional statements. There is no need for the use of a semi colon at the end of a line of code, and colons are only necessary at the start of a Class, Statement, Conditional Statement and others.
For example this a method definition within Python: 
`def print_name(name):
print(name)`

## **Defining an operation**
Operations help to simplify programs so that every line of code does not need to be executed within the same setting. Operations perform functions coded by the programmer such as finding the sum of two numbers, making it so the programmer can use the function multiple times if needed without having to type out the whole function again whenever they need it.
As seen above defining an operation within Python works similarly to Java with a few changes.
Methods/Operations in Python function very similarly to Java methods, with the biggest change being in their declaration and their formatting.
When defining a method in Python the line begins with "def" which is short for define, this indicate that you will be defining a new method. Then you print out the name of the function and its parameters, then end the line with a semi colon to indicate the beginning of the indentation.
This is different from Java as curly braces are not used, and no return type is declared. To end the method just add a new line after the last line of code within the indentation and return back to no indentation, there is no need for curly braces, and returns are not necessary unless desired.
I will expand on the function from above to define a whole method:

`def print_name(name):
    print('Hi ' + name + '!')`

## **Conditional Statements and loops**
Conditionals operate just as they read. Some examples of conditionals are if, else, while, and for.
The syntax is usually just the word, with the only exceptions being operations like else if, which is abbreviated as "elif" in Python.
Loops operate differently in Python than they do in Java. In Python loops can be performed quite simply. Some examples are listed below

`for i in range(10):`

`for x in array:`

`while x >= 0:`

## **Recursion**
Recursion is the act of repeatedly calling on an operation within itself to simplify calculations. The operation is called on until a base case is reached, and with each call a change must be made, like an index being increased by one for example. Functionally Recursion is the same within Java as it is in Python. Recusion is useful for solving complex formulas that can be simplified down to easier forms.



## **Other useful functions**
This section will include other useful functions that I did not find important enough to write entire sections on. Each will have a brief description on their uses and syntax.

len() This function returns the length of a given parameter. You can get the length of a string, a list and dictionary.

del() This function deletes an object. It is useful for removing objects from lists and dictionaries

super() This function imports methods from parent classes. It was useful for the first question to extend the init methods

## _**Source of Syntax and Semantics Section**_
**https://greenteapress.com/thinkpython2/thinkpython2.pdf**

# _**Data Structures and Libraries**_
![](https://d1jnx9ba8s6j9r.cloudfront.net/blog/wp-content/uploads/2019/10/TreeStructure-Data-Structures-in-Python-Edureka1.png)
### Sourse of Image: https://www.edureka.co/blog/data-structures-in-python/

## **Importable Functions**
Similarly to Java there are data types and structures that can be imported. Math can be imported for use, similarly to Java, it includes similar functions such as square roots, pi and others. 

## **Lists**
Lists are a way of keeping multiple instances of data in one variable. Lists function as a way to assign a set of data into one variable, to keep confusion to a minimum. Each position in a list has a value assigned to it, this is called the index. The index starts at 0 and increases by one in each position afterwards. An especially useful feature for lists, as compared to Arrays from Java, is that lists can have any combination of data types within them. A List can contain an int, Float and a String with no problem, unlike single dimensional arrays in Java, as they are limited to one type.
The syntax for a list is as follows:

`numberlist = [12, 14, 36, 24]`
`messylist = [12, 2.0, 'hello']`


## **Dictionaries**
Dictionaries are like lists, with their main distinction being that the indexes can be of any type. This is quite unique as you can name each index how you please, or however may benefit your program. The indexes in a dictionary are known as "keys". An important thing to take note of in dictionaries is that the elements of a dictionary do not have an order, this may cause the elements of a dictionary to be rearranged from your input compared to the output. This should not be an issue though as you usually will not be traversing a dictionary in a fashion where its physical order will matter, as you have created the key names anyways.
Below is an example of the creation of a dictionary:
`complementarycolors = dict()`
`complementarycolors = {'red': 'green', 'blue': 'orange', 'yellow': 'violet'}`

## **File I/O**
File I/O (Input/Output) is a useful aspect to many languages. File I/O involves reading and writing files within Python code. With File I/O You can write data to text files and read data from files. Files can be in many formats including CSV(Comma Separated Values) TXT, Excel sheets and more. File I/O Is very important in companies as you can write programs to read data from files, and return results on command, this would save lots of time from manually calculating each result physically. File I/O is actually very simple in Python compared to languages like Java. I Found learning how to read and write files very clear and simple. The syntax is usually obvious as to what the function does. For example opening files can be done by this line of code: 

`File = open('example.txt')`

Below is an example of how to write CSV files with the formatting required for the file:

`with open('gardens.csv', encoding='utf-8-sig') as csv_file:
    csv_reader = csv.reader(csv_file, delimiter = ',')`

![](https://filestore.community.support.microsoft.com/api/images/097670f5-ede5-4260-86c9-1189c9e8aa2b?upload=true)

# _**Supported Paradigms**_
![](https://media.geeksforgeeks.org/wp-content/uploads/1-344.png)
Source for Image: https://www.geeksforgeeks.org/introduction-of-programming-paradigms/

Python is a diverse language with support for many paradigms. Python supports Imperative, Functional, Procedural and Object-Oriented programming.

## Object-Oriented
Object-Oriented Programming is an idea I am very familiar with coming from a Java background. Object-Oriented programming is a paradigm where objects are the key element. Objects are defined as instances of a class that contains data and functions related to the data. Using inheritance you can define subclasses, or use the data in other programs if needed.  When used correctly Object-Oriented programming makes the code very reusable as you can reuse the class in another program if needed. It also helps to simplify ideas by splitting code into separate classes all with their own purpose in the program. The downsides to this paradigm include a slow speed, as you may have the program reading classes from plenty of other files, as well as the program very likely to face problems due to the code being a bit more complicated due to the use of instances, this was an issue I faced trying to solve question 1 of the assignment. I had tried to import method from the Dog class many times which just led me to errors, this was due to my improper imports and not defining some of my methods correctly. After solving the problem finishing the program followed quite quickly as dividing the classes made coming up with the solution quite simple.

## _**Resource for Object-Oriented programming**_
**https://realpython.com/python3-object-oriented-programming/**

## _**Website that helped me understand inheritance clearly**_
**https://www.digitalocean.com/community/tutorials/understanding-class-inheritance-in-python-3** 

## **Imperative Programming**
In the Imperative programming paradigm, computation is performed as a direct change to the programs state. In an imperative program, the program tells the computer exactly what the program should accomplish. Imperative programming is fully supported within Python.

## **Functional Programming**
Functional Programming is a way of developing a program that uses only "pure functions". A pure function is thought of as a function where you will always get the same result from a certain input. Functional Languages are built on the emphasis of expressions and declarations. Functional Programming is closely linked with the mathematic background of Computer Programming and as such, Functional programming is often used in more mathematical programs.

## **Procedural Programming**
Procedural Programming is pretty much the opposite of Functional Programming, it emphasizes a change in the programs state. It is derived from imperative programming and follows many of the same ideas. In procedural programming the program follows many function calls, data is kept separate from the functions as they are used to determine a result, rather than having the function be the result themselves. Procedural programming is supported within Python but it is not as useful as it would be in other languages like C.

# _**Under the Hood**_
![](https://clipart.world/wp-content/uploads/2020/08/cool-guy-thinking-png.png)

Image Source: https://clipart.world/thinking-clipart/cool-guy-thinking-png/

## **Script Based Language**
Python is an scripting language, meaning that the program is not compiled, rather it is interpreted at runtime rather than before hand as seen in a language like Java. Similarly Javascript and Matlab which are also covered in this wiki are Scripting languages. There are benefits to this of course as this makes it beginner friendly, and makes editing the program less of a hassle as you do not have to deal with re-compiling the program, you just simply run it once you have made your changes. 

## **Versatility of Python**
Python is a very versatile language due to its wide range of software it can develop. The several supported paradigms and the ease of use make it a very simple option to pick for developing a program. While there may be programs that face specific problems better than python, not many come close to its range of uses and versatility. Python programs can be run from the terminal, or converted into executable files using PyInstaller. 

## **Uses for Python**
Python is typically used to develop Data analysis and visualization, Mathematical software, websites and often simple artificial intelligence. Python has a wide range of features making it a very versatile language, but due to its often too slow to be used for bigger programs that require plenty of memory consumption. Python is popular due to it being one of the most beginner friendly languages. Often High schools will teach Python to their students as a start to their computer programming knowledge. For developing simple programs python is very useful as it does not take a lot of knowledge to create a working program as there is not as much required syntax as other languages, like Java for example where you need a main method, curly braces around each required block of code and knowledge of how to compile and then run the program. In Python most of this is not necessary making it a lot easier to pick up and understand from the start.

## **My opinion on Python and final thoughts**
Python for me was pretty easy to learn through the textbook provided for the assignment. At first I liked how open and simple it was to create methods and programs. But as I moved into answering the questions for the assignment it became clear to me how much more I enjoy coding within Java. Methods that I would have no problem developing in Java became chores in Python as I find the simple syntax often seeming weird. For user input and user interfacing Python definitely has benefits over Java due to how simple that remains, but I found data management much easier within Java as compared to Python.

# **Other Resources**
## Resource for pyTest
**https://realpython.com/pytest-python-testing/**

## Python Error Database I used for Debugging
**https://docs.python.org/3/tutorial/errors.html**

## Python Blogs 
**https://www.tutorialspoint.com/python/index.htm**
**https://www.geeksforgeeks.org/python-programming-language/**