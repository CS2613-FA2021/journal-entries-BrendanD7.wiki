# _**Syntax and Semantics**_
![](https://venturebeat.com/wp-content/uploads/2018/01/javascript.jpg?w=750&strip=all)

[Image Source](https://venturebeat.com/2021/04/23/4-reasons-to-learn-machine-learning-with-javascript/) 

## Starting Thoughts
Transitioning to Javascript will be more challenging for me than the transition to Python was. I have no experience in web development languages like Javascript. When transitioning to Python from Java I already understood how a program should operate, and how to structure my program. With Javascript program structure and the purpose the program serves are very different. The new algorithms in Javascript will be my biggest obstacle, but due to the similar syntax to Java, I should be able to jump straight into learning how to make a program.

## Similarities to other Languages
Semi-Colons make a return from Java in Javascript, But with a catch, they are not actually needed for a program. In Javascript Semi-Colons are completely optional and serve no purpose to the program itself, they are included only to make the code more readable. Because of this, it is best practice to include semi-colons as the end of lines just like you would do in Java to be consistent, as well as making the code easier to read. 
The syntax in Javascript contains some similarities to Java. For example, curly braces are used for code blocks, boolean methods and loops are indicated the same: (if, else, while, for). Below is an example comparing some syntax between Javascript and Java, With Javascript on Top and Java on the bottom:

![](https://i.imgur.com/YoZPxvl.png)


## Data Types
In Javascript, there are only 3 primary primitive data types. These data types are string, boolean, and number. String and boolean are common data types to other programs, but my first exposure to the number data type is through Javascript. As the name suggests, a number represents a number. The main difference with number declaration in Javascript is that there are no integers, floating-point numbers, or double numbers, they are all just considered a number in Javascript. This simplifies the declaration for numbers as the different kinds of numbers are combined into one data type. 

## Declaring Variables
Variables in Javascript are declared dynamically. Similar to Python, these variables can have their type changed later on, and the type does not need to be indicated when the variable is initially defined. When declaring a variable in java the keywords "let" or "var" are used to indicate the creating of a variable. Either keyword will create a variable, with the difference being in their scope. It is good practice to use let instead of var due to "let" being block-scoped while "var" is function scoped. This can create issues in the program due to var not reaching as far into the program as it may be needed to, so using "let" instead is good practice to not encounter these errors. As seen below is an example of variables being defined:
```Javascript
let name = 'Brendan';
let number = 2;
var name2 = 'Doucette';
var isFalse = false;
```

## Curly Braces
Curly Braces are used to indicate the start and end of a function.  All code containing the functionality of a function is held within curly braces from the start of the function to the end of the function. This is similar to Java where curly braces are used for a similar purpose, but more frequently. Curly braces are necessary for the interpreter and as such are needed for the program to function. Starting a function without curly braces to indicate the contents of the function will make the program fail during its runtime.


## Functions 
Functions in Javascript serve the purpose of defining a block of code into a "Function", where you can call the block of code by calling on that function. Functions eliminate code complexity but assigning code to specific blocks that can be re-used within the program multiple times. In Javascript, functions make up a majority of the code, as well as there being expanded functionality to functions, such as classes, which are basically just special functions in Javascript. Functions are especially useful due to their re-usability. 
Below is an example of defining a simple function in JavaScript
```Javascript
function square(number)  {
    return number * number;
}
```

## Classes 
Classes operate similarly to how they do in Java. Classes exist as a blueprint for creating objects and methods. Unlike in Java, classes in Javascript are more like a special function. To define a class in Javascript the Syntax is simple, as seen below:
```Javascript
class Point() {
    constructor(x, y) {
        this.x = x;
        this.y = y;
    }
    toString() {
        return "Point[x=" + x + ", y=" + y + "]";
    }
}
```

## HTTP Requests
HTTP Requests are a useful feature in Javascript that allows a program to request data from a website API. HTTP Requests are made by clients to a server, using the clients API key which is unique to them. API keys are important to preventing cyber attacks such as Denial of Service attacks which have been popular in recent years. An HTTP request requires specific syntax to access a database, and the returned value from the request will usually be in the form of a JSON object. JSON or (Javascript Object Notation) is a data structure used mostly for transmitting data in web applications, they tend to be very large and contain several arrays and dictionaries. You can enter specific lines of code to retrieve specific data from a JSON output for use in a program, such as the name of a movie, or the cast members. HTTP Requests are useful to retrieve data from remote servers, for more practical applications, but they tend to have limitations in usage. In my case, the website we used for class limits free users to 500 requests per month, which limits practical capabilities of using HTTP requests for larger systems but allowed us to make the program we needed and test it. Below is an example of an XMLHTTP request to the IMBb API that I used for my assignment, with my API key removed and a variable representing a title name:

```Javascript
function findTitle(titleName) {
    const data = null;
    const xhr = new XMLHttpRequest();
    xhr.withCredentials = true;

    xhr.addEventListener("readystatechange", function () {
        if (this.readyState === this.DONE) {
            const resObj = JSON.parse(this.responseText);
            let storedID = resObj.d[0].id;
            let storedName = resObj.d[0].l;
            console.log("ID: " + storedID + " Name: " + storedName)
        }
        result = [storedID, storedName];
        return result;
    });
    
    xhr.open("GET", "https://imdb8.p.rapidapi.com/auto-complete?q=" + titleName);
    xhr.setRequestHeader("x-rapidapi-host", "imdb8.p.rapidapi.com");
    xhr.setRequestHeader("x-rapidapi-key", apikey);

    xhr.send(data);
};
```

[Source For IMDb API](https://rapidapi.com/apidojo/api/imdb8/)
[Working With JSON Objects](https://www.w3schools.com/js/js_json_objects.asp)

## Output in Javascript
In Javascript, the user does not typically interact with a terminal. Javascript usually operates on behind-the-scenes code, that is used in a format such as an HTML website. Though there is a console within HTML websites to display information, and information can also be viewed with extensions like Node.js which displays the output in the terminal just like java would. Below there is an example of the HTML console as well as a test run of Node on the same test case. As seen in the images the output to Node is a lot more natural, and a lot less work to access as you do not have to create an HTML file to run the website where you will access the console. Node is my preferred method for testing outputs.

### Output to Node
![](https://i.imgur.com/bGZFwFY.png)

### Output to HTML Console
![](https://i.imgur.com/J886Nio.png)

# [Source For Syntax and Semantics Section](https://www.w3schools.com/js/js_syntax.asp)

# _**Data Structures and Libraries**_
![](https://res.cloudinary.com/practicaldev/image/fetch/s--_nqttmjZ--/c_limit%2Cf_auto%2Cfl_progressive%2Cq_auto%2Cw_880/https://cdn.hashnode.com/res/hashnode/image/upload/v1619611250125/8tZFEKg3Y.png)

[Image Source](https://dev.to/nehasoni__/7-javascript-data-structures-you-must-know-57ah) 

## Arrays
Arrays in Javascript operate similar to how lists work in Python. An array is a list of objects, the objects in Javascript can be of any type. In a Javascript array, the contents can be String, Number, and object. You are not limited to a single type in an array, like in Java. This can be useful in many cases because you can have a multipurpose array, with numbers and strings contained in it, while in Java the array can only be strings, or only be integers. To define an array in Javascript Square Brackets are used to indicate the creation of an array. You can fill the array when it is created or add/remove elements later with methods like "splice" and "push". An element in an array is indexed by its position in the array, starting from 0, and increasing by 1 each element you move to the right. Below is an example of creating an array, as well as adding to it, removing an element, looping through the array, and printing it.

```Javascript
// Create Array
let exampleArray = [1,2,3,4,5];
exampleArray.push(9); // Adds 9 To The Array
exampleArray.splice(2, 1); // Removes 3 from the Array
// Loop Array and Print Values
 for(let i=0; i<exampleArray.length; i++) {
     console.log(exampleArray[i]);
 }

```

## Output From Array Test

![](https://i.imgur.com/jpZmG2x.png)

## HTML
HTML or (Hypertext Markup Language) is a standardized Markup language that makes up the front end of most websites. HTML is the framework that describes how a website should display text, images, interactivity, and more.  HTML consists of a set of markup symbols and codes that design the formatting of a web page. When it comes to specific commands, HTML is very limited, that's where javascript comes into play. Javascript is often used to design scripts for HTML web pages. Javascript code can be implemented as part of the HTML source code and allows for the web page to be interactive. Let's say we add a button to the page using HTML, and we implement a Javascript code that makes it so the webpage displays the word "Button Pressed" after the button is interacted with. This simple example is a basic representation of what Javascript is capable of in cooperation with HTML. Below Is an Example of basic HTML structure and implementing some Javascript code into the website.
```HTML
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
</head>
<body>
    <h1>Example Test</h1>
    <script src="Example.js"></script>
</body>
</html>

```


## Node.js
Node.js was one of the most useful tools available to me while developing Javascript programs. Node.js is an open-source Javascript runtime environment. Using node you can display results to the terminal just like you would see using Java or Python.  Node simplified testing by allowing testing to be done without implementing my code into HTML. This is especially useful as Javascript does not have a built-in run time environment with that language like Java and Python do.

# Other Data Structures
There are plenty of useful data structures in Javascript I never found myself using for the assignment, but they would definitely be useful for a wide variety of programs. A lot of these data structures are also in Java, where I did actually use them a fair bit. Examples of these structures include Linked Lists, Binary Trees, Stacks/Queues, and HashTables. It is important to note that these are not built-in features in Javascript, instead, they are created by the programmer.

## Linked Lists
Linked Lists operate similar to arrays, where each "node" represents a different element in the list. Each node contains the information on the assigned element, a forward position, and a backward position if the Linked list is a Doubly Linked List. Linked lists are particularly useful when you do not know how much space you will need for a list, like if the list is likely to keep expanding or decreasing in size over time. For example, A store could use a linked list to contain the data related to their inventory. Linked lists are useful due to their fast speeds, where inserting/deleting elements is O(1), retrieving elements from the head or tail of the list is O(1) and retrieving from the middle of the list is O(N). Data management is made easy with a linked list, and also fast. Some disadvantages to Linked lists include a large amount of memory usage and overall complicated code to implement them.

![](https://i1.wp.com/learnersbucket.com/wp-content/uploads/2019/08/Double-linked-list-in-Javascript-1.png?w=768&ssl=1)

[Image Source](https://learnersbucket.com/tutorials/data-structures/doubly-linked-list-implementation-in-javascript/) 

## Binary Trees
Binary Trees are a non-linear data structure used to represent data similar to a linked list. Each Node in a binary tree has the Information related to the element, as well as a "left" and "right" position marker. Binary trees are sorted from left to right, for example, left is the lowest value in the node, and the node increasing in value as you travel along the tree to the right. Binary Trees are useful when it comes to data management as well, as they are very fast and versatile. Their disadvantages include the complexity in implementing trees, and elements within a binary tree have to be able to share a less-than/greater-than relationship to be used in a tree.

![](https://res.cloudinary.com/practicaldev/image/fetch/s--hLa-0xfp--/c_limit%2Cf_auto%2Cfl_progressive%2Cq_auto%2Cw_880/https://thepracticaldev.s3.amazonaws.com/i/s3h65yq1qwkciff5nwf1.png)

[Image Source](https://dev.to/thevenicelive/binary-tree-in-javascript-2n92) 

## Stacks/Queues
Stacks and Queues operate similar to how they do in Java. Stacks are a linear data structure that follows a last-in, first-out principle. Meaning when you add an element to a stack, it is added to the top, and if you remove an element from the stack, it also removes it from the top. Stacks are an alternative to arrays. Adding elements to stacks is very quick O(1), and so is removing the top element. But removing an element that is not at the top of the stock is slower, O(N). Stacks are useful for implementing backtracking algorithms
Queues follow a first-in, first-out principle. Queues are like linked lists in their structure but operate similarly to stacks. They are useful for storing data quickly, to be retrieved later for use in a more comprehensive algorithm.

## Hashtables 
Hashtables are very similar to dictionaries in Python. Their structure consists of Key:Value pairs in each element of the array. One of the main advantages to hash tables is the use of Keys. Keys are like a more useful index as they can be whatever the programmer wants them to be. Knowing specific keys makes it easy to search a hash table for specific values related to keys. Let's say a programmer makes a student grades application, where the key represents the student's name, and the value is the student's overall GPA. It is easy for a user to retrieve specific values for a name, where the hash table is searched using the name as the key. Hash Tables are very useful due to their quick searching, insertion, and deletion operations. With a range of time complexities of O(1) at best and O(n) at worst. A major issue with hash tables is collisions. This is when a hash table function maps two different keys with different values. We will bring this back to the example from above, let's say two students, both named Brendan Doucette, one has a GPA of 3.9 and the other has a GPA of 3.4. Hash tables can reach errors in these cases where there is overlap, however, this can be solved with some extra effort.

## Disadvantages of Javascript Data Structures
Javascript is a very minimal language, it does not have an extensive library or extensive list of features like Python does. You are given a lot of control over the program and how you want to define it yourself, but this leads to a lack of support for commonly used structures. Similar to Java, most Data structures are not pre-included in the language, and have to be developed by the user. Due to this, it can feel like Javascript is very minimal in features and support. In Python it was always helpful to find classes that can help execute a specific need in a program, due to Python's extensive library there's usually an easy solution to most problems. But in Javascript, it is up to the programmer to work around their solution. 


# _**Supported Paradigms**_
![](https://ultimatecourses.com/assets/post/an-introduction-to-javascript/3-44dc5ec334b16422d5a8403559e8bf6eb11d4963eec71f9df955745ffc16360c.jpg)

[Image Source](https://ultimatecourses.com/blog/an-introduction-to-javascript)

## Object-Oriented
Object-oriented programming is heavily used within Javascript, but not quite in the same way as it is in other languages like Java. In object-oriented programming, the programmer defines "objects". Objects typically contain a set of information related to the object, like a name and an age, and functions that can be used on instances of that object. An instance of the object is called on in the program to create an object of that type. Using the instance, the programmer can create new objects, use the methods from the object, and modify data from the object. Object-Oriented Programming is useful due to the reusability of objects, they can be applied to different programs if needed. Objects are easy to create and easy to modify, making them very useful to beginner programmers and experienced programmers alike. Object-Oriented programming is not a built-in feature in Javascript but it can still be used quite effectively in a program. Below is an example of an object being defined, as well as an instance of the object in action:

```Javascript
function Student(name, studentId) {
    this.name = name;
    this.studentId = studentId;
    this.toString = function() {
        console.log("Student[name=" + name + ", studentId=" + studentId + "]");
    }
}
exampleStudent = new Student("Brendan Doucette", "3694084");
exampleStudent.toString();
```


## Functional
Functional Programming is a declarative paradigm where the code of the program consists mostly of Pure Functions. A Pure Function is guaranteed to return the same result for a given input. A pure function can not be mutated, they are used to simply return a result for use in the program.  Functional programming is straightforward and useful for mathematical programs where you want consistent results. However functional Programming tends to be minimal and not very widespread due to its usually limited uses outside of mathematics.
Below is a simple example of a functional program:

```Javascript
// Will always return the square of the given number
function square(number) {
    return number * number;
}
// Result will always equal 4 in this case.
let result = square(2);
```

## Procedural
Procedural is an imperative paradigm where the program follows a step-wise procedure. It is built around the idea that programs are a set of instructions meant to be executed by the run time environment. Programs are split into sets of code called procedures. Each procedure is executed one after the other to complete the functionality of the program. An Example of a procedural program can be seen below:

```Javascript
class modifyName {
    constructor(currentName) {
        this.currentName = currentName;
    }
    changeName(newName) {
        currentName = newName;
    }
    addInitial(initial) {
        this.currentName = this.currentName +  " " + initial; 
    }
}
```

## [Source For Paradigms Section](https://medium.com/@garrettmac/javascripts-3-major-paradigms-55b5e3b18b8c)


# **_Under the Hood_**

![](https://www.ipointsystems.com/cms-media/images/blog/february-2015/1jsunderthehood.jpg)

[Image Source](https://www.ipointsystems.com/blog/2015/february/javascript-under-the-hood)

## Web Development
Javascript is one of the most popular languages to use for website development. Javascript helps to make websites more dynamic, adding features that help to increase the uses of the website. Javascript is a popular language due to its quality, range of support, variability, and because it is simple and easy to learn. Another factor that leads to its popularity in web development is due to Javascript being a server-side language, that specializes in web development natively. 


## Interpreted Language
Similar to Python, Javascript is an interpreted language, meaning that instead of compiling like Java or C, the program is interpreted during the runtime. There are advantages to being an interpreted language, the biggest advantage is how much it simplifies the testing/debugging phase of programming. Since the program does not have to be recompiled to run again after a change, it is a lot easier to change a line of code and re-run the program again. Another advantage of Interpreted languages is the inclusion of features like dynamic typing, automatic memory management, and other useful features typically included in an interpreted language. However, there are disadvantages to not being compiled. The main issue with interpreting is the speed at which the program will start during runtime. If a program is already compiled, running it in the runtime environment happens very quickly, but if the program still has to be interpreted during the runtime this can slow down the program's start-up quite a bit.

## Memory Management
Javascript has manual memory management. Javascript automatically allocates and frees memory when objects are created or destroyed.  This process is similar to how Python handles memory management, with automatic memory allocation and "Garbage Collection".  Having automatic memory management is definitely a lot simpler than manual memory management, as seen in other languages like C++, but it provides users with a lot fewer options, and efficiency can be impacted if the memory is not optimized by Javascript.  

## Overall Advantages and Disadvantages of Javascript
Over the course of this wiki I mentioned many advantages and disadvantages to Javascript, below is a list of the most important.

Advantages:
* Easy to Learn, Simple Syntax and Program Structure
* Good implementation with HTML 
* Cross-Platform
* Popular Language, Lots of online tools, and support
* Extended website functionalities
* One of the fastest Dynamic Languages

Disadvantages:
* Only Supports single Inheritance
* Open-Source, Code is visible to users on HTML. This can be both a good and a bad thing, as open-source allows 
  other users to build upon your code, but also compromises security
* No Default Terminal Output, Node.js, or HTML needed to test functionality
* Not as much control as languages like C++
* No Direct Access to the operating system it is running on


## My Opinions On Javascript
Javascript was a lot tougher to learn for me than Python was. This is mostly due to the more theoretical aspects of Javascript, and its implementation with HTTP requests and Asynchronous functions, which were tough for me to understand at first. I personally am not very interested in Javascript as I do not have much interest in web development, but having the opportunity to get a start in the language in case I ever need it in the future is important. I personally also implement a lot of user input and interfacing into my programs, this is quite difficult in Javascript, one of the main things I enjoyed with Python previously was how easy it was to implement plenty of user input and interfacing, this being a lot more difficult in Javascript was an aspect that turned me off of the language at the start. 

# _**Additional Resources**_
[Asynchronous Functions](https://javascript.info/async-await)

[Creating Objects](https://www.w3schools.com/js/js_object_definition.asp)

[Javascript Tutorial](https://developer.mozilla.org/en-US/docs/Learn/Getting_started_with_the_web/JavaScript_basics)

[Javascript Under The Hood](https://javascript.plainenglish.io/a-beginners-guide-to-javascript-under-the-hood-bc60fc352163)

[Course Textbook](https://eloquentjavascript.net/)

[Unit Testing ](https://zetcode.com/javascript/jest/)

[General Error Debugging ](https://stackoverflow.com/)