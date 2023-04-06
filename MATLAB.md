# Brief Introduction
Welcome to page 4 of my journal which documents some functionality and my own opinions on the programming language MATLAB.

![ml image](https://www.analyticsinsight.net/wp-content/uploads/2022/07/MATLAB-A-Programming-Language-Every-Tech-aspirant-Wants-to-Learn.jpg)

Matlab is programming and development platform used in the realm of STEM to work with problems involving some sort of mathematical or scientific elements. Matlab is helpfully run on the Matlab programming language which I will primarily be focusing on in this journal. We'll discuss some of the languages core functions and rules as well as my own opinions on the languages' form and usefulness.
# Syntax and Semantics
### Basic Overview
If you had only spent a little time working with Matlab you probably wouldn't be surprised it's a language more geared to towards engineers and scientists rather then full-time programmers.

The core fundamentals we'll get to below could best be described as "keep it simple stupid". That is to say that most basic syntax and rules we follow in matlab are easy to understand and are extremely readable so even people with minimum coding experience can grasp the basic gist of how to program is running. Something that definitely gets points in my book.
### UI
Like mentioned above, Matlab is a language but it's also the entire programing system. This system comes with it's own UI that offers some nice benifits for our use.

![ml UI](https://i.ytimg.com/vi/VxzkARwcVVE/maxresdefault.jpg)

Not exactly the most up to date UI we've ever seen but one very nice feature is the workspace window, with this we can see a list of all our variables and other values in our programm with makes debugging and following our code much easier and something I personally loved working with.

### Arithmetic
Being a math focused language it seems fitting to examine some basic operations we may use in Matlab.

1. Addition: ```(x + y)```
2. Subtraction: ```(x - y)```
3. Division: ```(x / y)```
4. Multiplication: ```(x * y)```
5. Square Root: ```(sqrt (x))```
6. Exponential: ```x ^ y```
7. Modulo: ```(x mod y)```
8. Absolutes: ```(abs(x))```

Has we can see all these operations are pretty clear cut and formatted how we would expect, this provides effortless coding of larger mathematical expressions like this one...

```matlab
sqrt((B(1,1) - C(1,1))^2 +(B(1,2) - C(1,2))^2)
```

More on Matlab Arithmetic [here](https://www.mathworks.com/help/matlab/arithmetic.html)

### Variable Declarations
We won't get too deep into variable types and other data structures but learning variable declaration and how it work in Matlab is certainly important.

Here is a simple example of variable declaration...
```matlab
a = i * 5;
```
See? Very simple. The only thing to really not about declarations of variables is the semicolon ```;```. Semicolons are often used at the end of lines in Matlab unlike languages like **Python** but not every line in all programs must follow that same format like in **Java**.

Overall, whenever you're declaring a variable or new value you'll need a semicolon. 

More on variable creation [here](https://www.mathworks.com/help/matlab/matlab_env/create-and-edit-variables.html)

### Input
While not exactly the most practical program with direct I/O with the user as it's meant for more of "the user is the programmer" type arrangement we definitely can use some Matlab features for **file input**

One method we can use is the ```readmatrix``` function

```matlab
data = readmatrix("CurveData2.csv");
```
This directly loads all the data in the .csv file into a 2D array where we can easily access any of it's values.
More on readmatrix [here](https://www.mathworks.com/help/matlab/ref/readmatrix.html)

Separately if you have more pesky file types like .data we can read it in using ```fopen```...

```matlab
reader = fopen("iris.data", "r");
formatSpec = '%f%f%f%f%s%[^\n\r]';
delimiter = ",";
data = textscan(reader, formatSpec, 'Delimiter',delimiter);
fclose(reader);
```

Certainly more complex, this method opens the file, specifies the format of the data in each row, specifies a delimiter and then copies the data in a cell.

### Output
Output in Matlab comes in many shapes and forms which can be very different.

We of course have our more basic print out statements like ```fprintf``` and ```disp``` which are shown below...

```matlab
fprintf('I can print a string!')
disp("I can also print a combination of text and values like this" + X)
```
However it may often be more suiting to display info from our Matlab program in the form of **Graphs** which we can form in many different ways. Using the ```figure``` method we can display graphs and charts in their own windows separate of the base program.

Here is an example of a **Pie Chart** with a simple set of features like labels, the values and their percentages, a title and a legend.
```matlab
labels = {'Over', 'Under', 'Inbetween'};
figure;
pie(values, percentages);
title("Basic Pie Chart");
legend('Over', 'Under', 'Inbetween');
```
More on Pie Chart creation [here](https://www.mathworks.com/help/matlab/ref/pie.html)

We can also create a line graph say between arrays of X and Y values...
```matlab
figure;
plot(x,y,"o");
hold on;
plot(x,y,"-b");
```
You'll notice here we utilise the ```hold on``` keyword which allows multiple plots on the same figure.

More on graph creation [here](https://www.mathworks.com/help/matlab/creating_plots/using-high-level-plotting-functions.html)
### Conditionals and Loops
Sticking with the premise of Matlab being a rather simple and straightforward language we see that popular and basic conditionals like the **if statement** and loops like the **for loop** are extremely accessible for any programer. 

#### if statement
The only key difference we see with Matlab's conditionals and loops is their use of an ```end``` keyword to cap of the function. Without it the loop will have trouble running so keep it in mind.

```matlab
if X == Y || X == Z
    fprintf("X is equal to either Y or Z")
elseif Y == Z
    fprintf("Y and Z are the same")
else
   fprintf("None are the same")
end
```

That easy. You'll notice we used operations like ```==``` and ```||``` in if as well as ```elseif``` and ```else``` all these work in the exact way we'd expect them to and together they make conditionals in Matlab a breeze.

More on the if statement [here](https://www.mathworks.com/help/matlab/ref/if.html)
#### for loop
Likewise for loops operate about how we would expect but with the key addition of the ```end``` keyword.
```matlab
for i = 1:5
   disp(i)
end
```

Here we set the bounds of our i value from 1-5 and finish off with an end, we can add extra params in our equals section like a number to change the increment from 1.

More on the for loop [here](https://www.mathworks.com/help/matlab/ref/for.html)
# Data Structures and Libraries
## Data Types
When it comes to data types Matlab yet again blesses us with a familiar and simple core set of types, pairing this with the fact we don't need to declare a variables data type upon creation means for us we more so don't have to worry that much about them.

### Numbers
Matlab provides a plethora of number types both familiar and more unique. Some types include...
1. Integers -> non-decimal numbers
2. Doubles and Floating Points -> used interchangeably in matlab for all decimal values, also the default number type   

### Boolean
Matlab includes the typical Boolean options of ##true## or ##false## represented respectively by  ```true``` and ```false```

### Strings
Racker also includes the typical data type of strings to represent any collection of **characters** wrapped in quotes. 
ex: ```"hi"```,
```'hello world'```
Notice how we can use wither the single or double quotation marks, there's no real difference so it comes down to preference for which is used.  

## Data Structures
Matlab's key data structures are a lot less complicated then languages such as **JS** or **Python** which is both a blessing and a curse.

### Arrays
Arrays are essentially the key data structure of Matlab, the can be declared without a set size, all elements inside are easily accessible and the can fit directly into various built in functions like the graphing above without the use of a manual loop though.

Arrays can come in two separate forms
1. Vectors (1-dimensional arrays)
2. Matrices (2-dimensional arrays), and higher-dimensional arrays

Below we see how we can work with these arrays both declaring then and adding elements.

```matlab
arr1 = [0,1,3,4];
arr2 = [];

for i = 1:5
   arr2 = [arr2 i];
end

disp(arr2(3))
```
We declare the array much like we would any other type of variable and we can add with a simple one line statement. For accessing elements it's important to note that in Matlab, array indexing begins at 1 not 0 like most languages so be carefull.

More on Matlab's arrays [here](https://www.mathworks.com/help/matlab/learn_matlab/matrices-and-arrays.html)
### Cell Arrays
A kind of "mutation" off a normal array, cell arrays can hold different types of data, such as numeric and character data, in different cells of the same array. Cell arrays are useful for storing and manipulating heterogeneous data.

```matlab
cellArray = {1, 'hello', [2 3 4]; true, pi, 'world'};
``` 
Notice here the use of curly brackets to differentiate the two.

## Libraries
Being a math, science and engineering focused programming language, it's unsurprising how many of Matlab's popular and useful libraries, often denoted as **toolboxes** are STEM related. Here are a few tool boxes with plenty of useful methods.

1. Curve Fitter Toolbox: A useful tool we used in Q2, the curve fitter toolbox allows you to create a poly line of "best fit" when given a set of points which can make predicting patterns in data far easier, we can use ```figure``` like with our normal line graphs to likewise show our best fitted curves in their own window

2.  Statistics and Machine Learning Toolbox: This toolbox provides functions for statistical analysis and machine learning, such as regression, classification, clustering, and dimensionality reduction.

3. Optimization Toolbox: This toolbox provides functions for optimization, such as linear and nonlinear programming, constrained and unconstrained optimization, and least-squares fitting.

4. Image Processing Toolbox: This toolbox provides functions for processing and analyzing digital images, such as image enhancement, segmentation, and feature extraction.

Overall, all these toolboxes and plenty more are undeniably useful for a wide array of projects, providing useful methods and shortcuts that would otherwise be a pain to code out/
  
# Supported Paradigms
When it comes to supporting object-oriented, functional, logical and/or procedural programming Matlab actually supports all three to some extent. While it is primarily a procedural programming language, it also supports object-oriented programming through its **class** system in which we also see some of the concepts of inheritance and polymorphism. Matlab also includes support for functional programming through its use of **anonymous** functions and the ability to pass functions as arguments to other functions. Additionally, Matlab has built-in support for logical programming through its use of logical operators and functions.

It is primarily an imperative language however it does support some delacritive concepts. And like we've shown above Matlab is a dynamically typed language, meaning that the type of a variable is determined at runtime rather than at compile-time.

And finally, in Matlab variables are passed by value, meaning that when a function is called, a copy of the variable is passed to the function rather than a reference to the original variable. However, Matlab also provides the ability to pass handles to objects by reference.

This flexibility and makes Matlab very nice to program in, the idea of a weaker OOD does seem like a bit of a flaw initially but considering the primary use of the language the class system is more than satisfactory.
# Under the Hood
Likewise to it's paradigms, Matlab is often a pretty flexible language. It can be used for both scripting and programming like many high level languages we've looked at, likewise it a uses garbage collector to manage memory, a systeme many languages use where memory is automatically allocated and deallocated as needed. Matlab is an interpreted language, which means that the code is executed by an interpreter rather than being compiled into an executable.

It also has various tools and systems in place that allow it to interact with other languages like **C, C++, Python, and Java.**This means matlab could be used as a more secondary tool in programs that are primarily written in a more fully functioning language. 

# Final Thoughts
As explained and shown above, Matlab is really a language any programmer could get behind. Its simplicity and readability make it very easy to write programs and its connection to math concepts had me creating programs that seemed to be complex with ease due to the helpful built in functions and toolboxes.

As for my future use with Matlab, I'm not so sure. I do like the language for what it's worth, I just don't know if I'll ever really need it's mathematical focus so much that I'd favour it over something like Java or Python where I could use similar math libraries. Pair this with a pretty slow and outdated UI and it's not too enticing. So while the language itself gets my approval I doubt I'll be coming back to it any time soon.