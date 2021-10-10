# Syntax and Semantics
![](https://venturebeat.com/wp-content/uploads/2018/01/javascript.jpg?w=750&strip=all)

Image Source: https://venturebeat.com/2021/04/23/4-reasons-to-learn-machine-learning-with-javascript/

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

## Functions 
Functions in Javascript serve the purpose of defining a block of code into a "Function", where you can call the block of code by calling on that function. ***** ADD TO THIS****** 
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


## Output in Javascript
In Javascript, the user does not typically interact with a terminal. Javascript usually operates on behind-the-scenes code, that is used in a format such as an HTML website. Though there is a console within HTML websites to display information, and information can also be viewed with extensions like Node.js which displays the output in the terminal just like java would. Below there is an example of the HTML console as well as a test run of Node on the same test case. As seen in the images the output to Node is a lot more natural, and a lot less work to access as you do not have to create an HTML file to run the website where you will access the console. Node is my preferred method for testing outputs.

### Output to Node
![](https://i.imgur.com/bGZFwFY.png)

### Output to HTML Console
![](https://i.imgur.com/J886Nio.png)


# Data Structures and Libraries
![](https://res.cloudinary.com/practicaldev/image/fetch/s--_nqttmjZ--/c_limit%2Cf_auto%2Cfl_progressive%2Cq_auto%2Cw_880/https://cdn.hashnode.com/res/hashnode/image/upload/v1619611250125/8tZFEKg3Y.png)

Image Source: https://dev.to/nehasoni__/7-javascript-data-structures-you-must-know-57ah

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
HTML or (Hypertext Markup Language) is a standardized Markup language that makes up the front end of most websites. HTML is the framework that describes how a website should display text, images, interactivity, and more.  HTML consists of a set of markup symbols and codes that design the formatting of a web page. When it comes to specific commands, HTML is very limited, that's where javascript comes into play. Javascript is often used to design scripts for HTML web pages. Javascript code can be implemented as part of the HTML source code and allows for the web page to be interactive. Lets say we add a button to the page using HTML, and we implement a Javascript code that makes it so the webpage displays the word "Button Pressed" after the button is interacted with. This simple example is a basic representation of what Javascript is capable of in cooperation with HTML. Below Is an Example of basic HTML structure and implementing some Javascript code into the website.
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


# Supported Paradigms
![](https://ultimatecourses.com/assets/post/an-introduction-to-javascript/3-44dc5ec334b16422d5a8403559e8bf6eb11d4963eec71f9df955745ffc16360c.jpg)

Image Source: https://ultimatecourses.com/blog/an-introduction-to-javascript

## Object-Oriented
Object-oriented programming is heavily used within Javascript, but not quite in the same way as it is in other languages like Java.

## Functional

## Procedural

## Prototypal

# Under the Hood

## Web Development
Javascript is one of the most popular languages to use for website development. Javascript helps to make websites more dynamic, adding features that help to increase the uses of the website. Javascript is a popular language due to its quality, range of support, variability, and because it is simple and easy to learn.


## My Opinions On Javascript