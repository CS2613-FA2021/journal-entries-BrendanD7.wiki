![](https://1000logos.net/wp-content/uploads/2021/04/MATLAB-logo-768x432.png)

[Image Source](https://1000logos.net/matlab-logo/)

## Beginning Thoughts
Matlab is actually a language I am quite familiar with, given that it was the first language I learned and the first I had a formal education for. I started my degree at UNB doing electrical engineering, before my transition to Software engineering this year, so I had actually completed CS1003 and as such have completed a Matlab-focused course. I found CS1003 to be very simple, possibly my easiest course last year, but it did spark my interest in programming that has led me into switching to software engineering. Matlab Syntax wise is quite a simple language, and I have retained most of my former knowledge of it. This will allow me to quite easily finish this block, but getting another chance to go back to Matlab after completing several programming courses since then will give me an interesting look into my first language.

![](https://www.shad.ca/wp-content/uploads/2019/06/campuslogo-unb@2x.jpg)

## Matlab Introduction
Matlab is a proprietary programming language developed by MathWorks. MathWorks is a company with a big background in mathematical programming software, being the developers of not only Matlab but also Simulink. Matlab has probably been the most prevalent programming language in engineering thus far, only slightly losing favor to languages like Python in recent years. Matlab is a multi-paradigm language that allows for extensive mathematical programming, allowing for many forms of numeric computing and plotting. 

# Syntax and Semantics

![](https://www.freelancinggig.com/blog/wp-content/uploads/2019/01/Matlab-its-uses.jpg)

[Image Source](https://www.freelancinggig.com/blog/2019/01/12/what-is-matlab-and-why-is-it-used/)

## Basic Syntax
Matlab is one of the languages I find has the easiest to understand syntax, being very readable to an outsider as most commands have names very accurate to their function. The program structure is also quite simple, to understand how to write a complete Matlab program you do not need much knowledge. Matlab's extensive libraries allow for programmers to create a wide variety of programs in Matlab. Some examples of commonly used simple functions are listed below, alongside their functionalities:

| Command            | Function                                         |
| :---:              | :---:                                            |
| disp               | Display the parameters to the terminal           |
| fprintf            | Display a formatted message to the terminal      |
| rand(n)            | Generate an n by n matrix of random values       |
| zeroz(n,m)         | Generate an n by m matrix with empty values      |
| rand(n)            | Generate an n by n matrix of random values       |


## Arithmetic
Arithmetic in Matlab is quite expansive, and also simple. Below is a list of commonly used arithmetic and mathematical operators:

| Symbol       | Function                                      |
| :---:         | :---:                                          |
| +            | Perform Addition on numbers, combine strings  |
| -            | Perform Subtraction on numbers                |
| *            | Matrix Multiplication                         |
| .*           | Element-Wise Multiplication                   |
| ./ Or .\     | Right-array/Left-array division               |
| ^            | Matrix Powers                                 |
| .^           | Element-Wise Power                            |
| '            | Matrix Transpose                              |
| mod          | Calculate Remainder of Divison                |

[Source for Arithmetic](https://www.mathworks.com/help/matlab/arithmetic.html)

## Data Types
Matlab has a good variety of data types for programmers to use, they have an especially extensive amount of arrays and similar structures available for use, many of these are data structures, but can be identified by their type within Matlab as well. Below is a list of commonly used Data Types:

| Data Type    | Purpose                                       | Representation|
| :---         | :---                                          | :---          |
| Integer      | Represent Integer Numbers                     | 1             |
| Float        | Represent Decimal Numbers                     | 1.9298321     |
| String       | Represent Strings                             | "Hello"       |
| Array        | Represent lists of data                       | [1 2 3 4]     |
| Table        | Represent list of valies in tabular form      | Table with column name and data             |
| Structs      | Represent Decimal Numbers                     | a: 1 b: {'A', 'B', 'C'}     |

[Source for Data Types](https://www.mathworks.com/help/matlab/data-types.html)

## Semi-Colons ;
Semi-Colons serve a unique purpose in Matlab, one I have not seen in any other language I have worked with. They serve the purpose of suppressing the output of a specific line of code to the terminal. Since Matlab is a dynamic language, as well as being quite high-level, most commands are displayed in the terminal when executed. This can be stopped by adding a semi-colon to the end of a line to indicate that you do not wish for that line to be displayed in the terminal. This is useful when doing things such as defining variables, as you likely do not want to immediately display that variable. Adding a semi-colon after the function definition allows Matlab to create the variable without filling space in the output terminal. Below is an example of running a command with, and without a semicolon.

![](https://i.imgur.com/tjqsom8.png)

## Clearing Program State
In CS1003, one of the first things we were taught was how to have a program start with a clean state each time you run it. This is performed by using the following commands:

`clc;` Which Clears the Output terminal of any previous outputs

`clear;` Which Wipes any previous data saved by the program such as variables and tables, to allow for the program to begin anew

These commands are quite useful when it comes to testing as it allows for the programmer to have a clear terminal, and not run into issues where data does not clear when re-running the program with changes made to algorithms. Filling an old table with new data can cause issues, therefore running the clear command is quite important. 

## Conditional Statements and Loops
Conditional statements are simple in Matlab and very similar to other languages. The main difference from other languages is the use of the "end" keyword to signify the end of a conditional, rather than a form of indentation of curly braces, end is also used to indicate the end of a loop. In Matlab, if statements are similar to most languages, is based on fulfilling a condition to execute specific code, the syntax for else-if in Matlab is elseif.

Loops also work similarly to other languages with one main difference, the way the loop increments is shown in a quite shorthanded version of code. Compared to the infamous "for(int i=0; i<array.length; i++)" loop from Java, Matlab takes a much simpler form of the same concept. In Matlab for loops are executed with the following syntax to loop through an element: `for index = values`

[Conditional Statements and Loops Source](https://www.mathworks.com/help/matlab/matlab_prog/conditional-statements.html)

## Defining Variables
Matlab is a dynamic language, as such variables can be declared without having to declare their type in the initialization. For example, to create a string in Java, the following syntax is used: `String test = "Hello";` 

But in Matlab, it can simply be done as `test = "Hello";`

Matlab includes a typecast function that allows the programmer to modify the type of a variable if necessary. Its syntax is as follows:
`Y = typecast(X,type)`

## Defining Functions
Functions in Matlab function similarly to other languages, but with a few changes to their calls and their definition. The most important aspect of a function is that it must be defined at the bottom of a script, below any code that handles the program's state. When defining a function, a specific format must be followed. First, declare that you are defining a function with the "Function" keyword, then define the name of the variable that will be returned from the function. This is kind of similar to Java where you declare the type of the variable being returned, but here you are defining which variable will be returned by the function. Then after declaring the return variable, add an equals sign and the functions name, with any necessary parameters included as well. Then below the function, any code related to the function is contained between the function definition and the "end" keyword, which signifies the end of the function. Below is an example of a function definition in Matlab:

```Matlab
function result = factorial(input)
    result = prod(1:input);
end
```

[Source for Functions](https://www.mathworks.com/help/matlab/matlab_prog/create-functions-in-files.html)

## Plotting
Matlab includes many useful functions that allow for plotting data in a variety of ways. In my experience, I have especially taken advantage of the scatter plot function. Plot functions allow you to plot data in a variety of forms onto a graph, with another variety of commands that allow you to modify the plot, such as changing point colors, adding trend-lines, adding equations and labels to the graph, and even adding titles to the graph if necessary. Several sets of data can also be added to the same graph, this is done by using the "hold on" command to let Matlab know that you wish to combine the data into one graph. Some commonly used plots include Plot, Histogram, scatter, bar pie, and many more. Below is an example of creating a scatter plot, with colored data points, and a modified title:

```Matlab
figure(1)
scatter(cities1.Var2(:, 1), cities1.Var3(:, 1), 25, 'filled', 'black');
hold on
scatter(locations1.Var1(:, 1), locations1.Var2(:, 1), 25, 'filled', 'red');
```

[Source for Plotting](https://www.mathworks.com/help/matlab/ref/plot.html)

### Output Figure
![](https://i.imgur.com/9XMEQkM.png)


# Data Structures and Libraries
![](https://www.mathworks.com/help/matlab/matlab_prog/fundamental_classes.png)

[Image Source](https://www.mathworks.com/help/matlab/matlab_prog/fundamental-matlab-classes.html)

## Importance of Matrices/Arrays in Matlab
Matlab is actually short to Matrix Laboratory, I find this exemplifies just how important Matrices and arrays are in Matlab. Matlab is a language designed to operate primarily on matrices, and as a fun fact, every single data type in Matlab is a multi-dimensional array, even Strings, and numbers. Matlab includes extensive functionality for working with a wide variety of matrices, of any dimension, as such it is one of the best languages for operating on large data sets, as that is the point of the language in the first place!

## Matrices
Matrices come in many types in Matlab, here I will cover a description of a basic matrix. Matrices are defined as a set of data, held in rows and columns. To indicate the end of a row, a semi-colon is added in the matrix to indicate the beginning of a new row. Matrices can be modified, iterated, and viewed in a variety of ways. An especially useful feature is the inclusion of matrix operations, such as matrix multiplication and transposing.
Matrices are useful to represent vectors and simple matrices for use within a program. Below is an example of the creation of a 3x3 matrix or numbers.

```Matlab
array = [1 2 3; 4 5 6; 7 8 9];
disp(array)
```

[Source For Matrices](https://www.mathworks.com/help/matlabmobile/ug/creating-matrices-and-arrays.html#:~:text=Matrices%20and%20arrays%20are%20the,is%20called%20a%20row%20vector.&text=This%20type%20of%20array%20is%20called%20a%20column%20vector.)

### Output of Array Display
![](https://i.imgur.com/dWBT793.png)

## Tables
Tables are a tabular form of data that allows for the storage of column-oriented data, in the form of a table similar to a spreadsheet. It is commonly used when reading data from an excel sheet, or a CSV file. Tables consist of rows and columns. There are no restrictions on data types in rows, but each row must be of the same length. There are many pre-included functions that allow for converting sets of data into a table format, such as array2table, cell2table, struct2table, and more. There are also a number of functions to operate on the table, such as sorting data and joining tables. Below is an example of reading a table from excel and displaying the elements of the table:

```Matlab
cities1 = readtable('Cities1.csv');
```

[Source for Tables](https://www.mathworks.com/help/matlab/tables.html)

### Table Output
![](https://i.imgur.com/ZGmxXRQ.png)

## Structs
Structs are a data structure that allows for related data to be grouped by data containers called "fields". Each field can contain any type of data. Fields are accessed using "dot notation" where the syntax is as follows: `x = struct.fieldName`

To create a struct, the field names of the struct must be indicated, data must also be added to the fields separately, you can not add data to field 1 and field 2 at the exact same time, or on the same line. Structs are useful when a set of data shares common relations that can be attributed to fields in a struct, such as in question 1 where we had locations with an x position, y position, and the closest city field.
Below is an example of a struct created, with fields for an x position, y position, and a name.

```Matlab
example = struct('x',{},'y',{}, 'name',{});
```

[Source for Structs](https://www.mathworks.com/help/matlab/ref/struct.html)

## Cell Arrays
Cell arrays are a special type of array that stores data into cells, each cell can contain a variety of data. Cell arrays are indexed using curly brace notation "cellArray{1}" to return the elements of cell 1 of the array. Cell arrays are useful for non-tabular data that will be accessed through an index. Below is an example of the creation of a cell array:

```Matlab
cellArray = {1, [1 2 3 4 5], "Hello"}
```

[Source for Cell arrays](https://www.mathworks.com/help/matlab/cell-arrays.html)

### cellArray Display
![](https://i.imgur.com/ETGUGgR.png)

## Addons 
Matlab includes native support for downloading and implementing user-defined functions and features known as add-ons. Addons can take many forms, such as changing the display theme of Matlab or adding extra toolboxes and simulations to comply with a specific design, such as support for specific FPGA implementations. This is a very helpful tool for those that use Matlab for a variety of purposes, as it allows for programmers to take advantage of extra functionality that is not natively supported without any extra effort being spared. I found myself downloading a few early on to improve the visual design and functionality of Matlab, such as using Matlab schemer to change my theme to a darker theme. Below is a visual of the front page of the addon explorer.

![](https://i.imgur.com/8T01uNZ.png)

[Source for addons](https://www.mathworks.com/help/matlab/add-ons.html)

# Supported Paradigms
![](https://www.tutorialandexample.com/wp-content/uploads/2021/06/MATLAB-Features-2.png)

[Image Source](https://www.tutorialandexample.com/matlab-features/)

## Basic Overview
Matlab is a multi-paradigm language, it does not really follow any paradigm by default, rather it is a combination of many different paradigms. Many different paradigms can be used effectively in Matlab, making it a great option for a high-level language.

## Functional
Functional Programming is often used in Matlab due to its extensive background in Mathematics and science. A functional program consists of functions. Programs will consist of pure functions. A pure function will return the same output for a given input, no matter how many times it's run. As such, it is commonly used in mathematical cases due to its consistent results. Since Matlab is a very scientific language, there are actually quite a lot of uses for functional programming, and it's very common to see used in engineering because of this. Below is an example of a simple functional method adapted from [Source for Functional Method](https://www.mathworks.com/matlabcentral/mlc-downloads/downloads/submissions/39735/versions/4/previews/html/functional_programming_examples.html)


```Matlab
% First, calculate a state transition matrix that represents a harmonic
% oscillator with damping.
Phi = expm(0.5*[0 1; -1 -0.2]);

% Now create the loop.
x   = loop({[1; 0], 1}, ...                  % Initial state
           @(x,k) k <= 100, ...              % While k <= 100
           @(x,k) {[x, Phi * x(:, end)], ... %   Update x
                   k + 1}, ...               %   Update k
           @(x,k) x);                        % End, return x

% Create a plot function.
plot_it = @(n, x, y, t) {subplot(2, 1, n), ...            % Select subplot.
                         plot(x), ...                     % Plot the data.
                         iif(nargin==4, @() title(t), ... % If there's a
                             true,        []), ...        % title, add it.
                         ylabel(y), ...                   % Label y
                         xlabel('Time (s)')};             % and x axes.

% Plot the result.
plot_it(1, x(1, :), 'Position (m)', 'Harmonic Oscillator');
plot_it(2, x(2, :), 'Velocity (m/s)');
```

## Procedural
Procedural programming is a paradigm built around a program having sequences of instructions to be executed. Programs are divided into sets of instructions called procedures, which are meant to be executed in a specific order. It is a step-wise procedure that will commonly see use in programs that follow a linear pattern, such as a bank deposit application. Due to it following a linear pattern, code is not reusable and is prone to errors, as such it is not common to use strictly procedural programming for anything more than simple applications.

![](http://www.c-jump.com/CIT73/Week01/images/using_global_data.jpg)

[Image Source](http://www.c-jump.com/CIT73/Week01/W01_0070_difference.htm)

## Object-Oriented
Object-oriented programming in Matlab is an approach where a program is defined as a class, containing properties and methods. Properties are like variables, representing specific data. Methods allow for the program to operate with given functions, that are specific to that class. Object-oriented programming is not as inherently useful in Matlab as it is in other languages, but there may be opportunities that object-oriented programming may be useful. Objects in Matlab actually operate quite similarly to structs and can be used in scripts other than the one they are written in. Below is an example of creating a class in Matlab, as well as creating an object out of it.

```Matlab
classdef point
   properties
       x;
       y;
   end 
methods
  function distance = distanceFunc(x,y)
       distance = sqrt(x^2 + y^2);
  end
end

point1 = point(2,3);
point1.distanceFunc(2,3);
```

### [Source for Paradigms](https://www.geeksforgeeks.org/introduction-of-programming-paradigms/)

# Under the Hood

![](https://freecoursesite.uk/wp-content/uploads/2020/11/Intro-to-MATLAB-under-3-hours-Course.jpg)

[Image Source](https://freecoursesite.uk/matlab-programming-in-under-3-hours/)

## Memory Management
Matlab has automatic memory management that is usually efficient enough to not cause problems. When a variable is assigned in Matlab, a contiguous block of memory is allocated to store the data. Matlab also stores other elements such as array data and dimensions in another block of memory called the "header". Adding new elements to an array expands the array in memory to allow storage to remain contiguous. Matlab does this by searching for a new block of memory large enough to hold the expanded memory and copy it over. The opposite takes place when data is removed from an array.

### The workspace
A unique feature in Matlab that I find very useful is the workspace. The workspace contains variables that are saved in the program's memory. It is very useful to view what data is stored, and how it was stored, without having to print out the data again to view it. Workspace variables do not persist when Matlab is closed, but you can save data into compressed files to be re-used. Below is a visual display of the Matlab workspace browser with a set of variables included inside.

![](https://i.imgur.com/8Q0uDWo.png)

[Source for Memory Management](https://www.mathworks.com/help/matlab/matlab_prog/memory-allocation.html)

## Matlab Runtime
Matlab is an interpreted language, as such, there is no need to compile manually as the program is compiled at runtime. This is done by the Matlab compiler, which interprets the code at runtime to display results. Matlab's compiler commonly sees changes so finding a proper description of the workflow is quite difficult to find. A common issue with Matlab is its speed and efficiency. One of the main drawbacks to Matlab is its incredibly slow runtime. When experimenting with large data sets, or creating many complex plots, it can take multiple seconds for the program to compile and run, which in relation to languages like C++ is not good. It was something I have always been annoyed by while using Matlab, especially due to its incredibly large memory usage compared to other languages, which causes it to run very slowly on my weaker school laptop.

[Source for Runtime](https://www.mathworks.com/products/compiler/matlab-runtime.html#:~:text=The%20MATLAB%20Runtime%20is%20a,software%20components%20quickly%20and%20securely.)

## Matlab IDE
Matlab is a language that is strictly used within its own development tool. You can write code outside of Matlab, but due to the sheer amount of features included in the Matlab runtime environment, it would be a bad idea to do so. It is a very useful tool for developing programs in Matlab due to features such as the workspace, the output terminal, addons, text highlighting, and syntax checking. It is also a very customizable environment, it can be customized to the liking of any user if needed. Below is a visual of the Matlab environment.

![](https://i.imgur.com/0TJeNTr.png)

## Final Thoughts
Matlab is a language that I like decently well. Using Matlab again after learning so many other languages has made me see the benefits of Matlab, though I did not maintain as much knowledge from CS1003 as I expected. Though most of my knowledge on plotting remained, I had to spend a decent amount of time searching for function names online, and their purposes. In the end, I enjoyed being able to work with Matlab again, and can definitely see its uses in engineering, but can also see why it is losing favour to python now.

# Additional Resources
## [kNN Tutorial](https://www.youtube.com/watch?v=9m8hy5-HauY)
## [Basic Syntax](https://www.tutorialspoint.com/matlab/matlab_syntax.htm)
## [Matlab Documentation](https://www.mathworks.com/help/matlab/)
