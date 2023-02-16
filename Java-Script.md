# Brief Introduction
Welcome to my Journal detailing the functionality and my personal experience with the language **Java Script**, in particular Node JS.

JavaScript is one of the most popular coding languages in the world, its primary function is web development, you could go has far to say if a website has any form of interactive functionality, there's a good chance JavaScript is involved. Where has other web development tools like HTML and CSS focus more on the look and feel of a website, JS controls the websites functionality and its complex uses.


![Java Script](https://getflywheel.com/layout/wp-content/uploads/2019/02/The_Best_Java_Script_Libraries_1800x500-1.jpg)

In my own personal experience with the language, JavaScript provides some interesting tools and features that allow you to look at problems in a different way, particularly working with **Asynchronous Functions** and **Web APIs**. However I found when working with more basic object oriented class programs, it can often be a bit more tedious to get things working in JS.

# Syntax and Semantic
### The Basics
***
As the name would suggest, Java Scripts syntax takes much from the object oriented language **Java**. This isn't to say both are identical in writing, in fact there are a plethora or differences in how these languages are written and how they are run, but the knowledge of one will aide in the learning of the other. Some base similarities found in JS include ending lines with the semicolon (;), a heavy use of curly brackets ({}) to dictate the scope of functions and loops.


We will look at how the syntax rules function within common JS features.


### Variables and Declarations
***

Variables play a key part in creating a JS code, their functionality in JavaScript compared to other languages like **Java** or **Python** is similar, same goes their data types (which we'll get to later). But where JS variables are more unique is in their declaration.


Fundamentally, there are **three** ways in which we can declare a variable in JS.

1. Using ```var```
2. Using ```let```
3. Using ```const```

```var``` was introduced along with JS itself in 1995 as the all encompassing declaration tool, however in 2015, both ```let``` and ```const``` were introduced essentially rendering ```var``` obsolete.


We use ```const``` to define a variable we don't want to change over the course of our program. ```let``` allows us to be more flexible and change it's values, but with this mean we must be more carful. This is why in general, we should use ```const``` as much as possible.

Both these declarations are done in the same way...

```
const x = 10;

let y = 5;
```

You'll notice we didn't declare the **type** of the variable, this a useful feature in JS and a key difference from Java.

For more on variables and declarations see [here](https://www.w3schools.com/js/js_variables.asp)

### JS Operations

***

As with many popular languages, in JS we have access to basic arithmetic operations we can preform on our values. The most common of these are as follows...

1. Addition: +
2. Subtraction: -
3. Multiplication: * 
4. Division: /

These four operations all function the same, used in conjunction with two or more values which can be numbers, strings, or variables.

```
x + 8;

10 - 4;

"hi" * 2;

num / times;
```
For more on JS operations see [here](https://www.w3schools.com/js/js_arithmetic.asp)

### I/O
***

#### Output
Because JS is, like we mentioned, primarily a web development based language, it's main focus is less on input/output with the user via the console. However this doesn't mean there are no ways to interact with the user via I/O like we're focused on here, and with the help of the **Window Object** it's relatively simple.

```console``` is an object built into the Window object that gives us a variety of tools to use in relation to the console window. The key one of which, for our uses, is the ```console.log()``` method which allows us to directly output to the user.

```
console.log("This message will be outputed to the user!"):
```

This allows very simple output of Strings and other values to the user similar to ```System.out.print``` in **Java** or ```print()``` in **Python**.

#### Input
To gather input from the user we require one extra step compared to the ```.log``` method. We again can use an extension of the **Window Object**, the ```prompt``` method. 

```prompt``` is a simple tool that involves one simple require statement to create an object...
```
const prompt = require('prompt-sync')();
```
and from there we can easily output a prompt to the user while simultaneously storing their input back into an variable...
```
const userInput = prompt('Input something!: ');
```
To see more on JS I/O and the Window Object see [here](https://www.w3schools.com/jsref/obj_window.asp)

### Conditionals and Loops
***
Conveniently JS contains the same basic Conditionals and Loops and basic programmer should be familiar with. **If, If Else, While, For** all of these are done very similarly to any other basic programming language.
```
if(i > 5){
   i = i + 10;
} else {
   i = i + 5;
}
```
```
while (a <= 10){
   console.log("hi");
   a++;
}
```
```
for(let i = 0: i < arr.length; i++){
    console.log(arr[i]);
}
```
All of these should be used frequently in any program but it is imperative the programmer uses proper indentation to keep their Conditionals and Loops **readable**.  

Click for more on [conditionals](https://www.w3schools.com/js/js_if_else.asp) and [loops](https://www.w3schools.com/js/js_loop_for.asp)

# Data Structures and Libraries
### Data Types
***
For reasons we'll discuss later in the **Supported Paradigms** section, variable in JS are not directly associated with any specific type, so you'd almost be forgiven to go through an entire program and never have to worry about any kind of Data Type at all, but it is still important to be aware of the **Primitive Values** of any language. In JS, the primitive types are as followed...

1. Null
2. Undefined
3. Boolean
4. Number
5. BigInt
6. String
7. Symbol

All of these types function about exactly as you would expect. All of which (except Null and Undefined) have their own wrapper class of the same same which allows special methods when working with them.

### Data Structures
***
JavaScript is host to a multitude of different data structures, all of which serve to organize your data and overall make your life easier and you code more efficient. Below we'll discuss some of the key JS data structures.

#### Arrays
By far in a way the most straightforward and easiest Data Structure due to fact it is practically its own variable type, Arrays are linear structures that allow us to store data of all types in a list, then allowing us to access values at any point using an **index**. We can also use the very easy ```push``` and ```pop``` methods to add and remove elements to/from the end respectively. 
```
const sports = ["Basketball", "Hockey", "Football", "Soccer"];
fruits.pop();
fruits.push(Cricket);
```
We typically always want to declare arrays using the ```const``` keyword.

To see more on JS arrays click [here](https://www.w3schools.com/js/js_arrays.asp)

#### Stacks
A data structure that functions essentially the same as our array, employing ```.push``` and ```.pop``` in a **Last in, First Out** system, however unlike arrays, Stacks are not a type of variable so arrays are almost always more practical.
 
#### Queues 
Similar to Stacks, these are linear structures that instead employ a **First in, First out** system (like a line at a store). Queues use  ```.enqueue``` and ```.dequeue``` commands to add and remove elements from the list. 

#### Linked Lists
Linked lists are a more **dynamic** Data Structure which uses a number of **nodes** which systematically points to the next node in the list while also storing whatever data is needed. A **head node** and **tail** node dictats where the list starts and ends. 

Similarly, a **doubly linked list** also uses nodes storing data which point to the next node as well as pointing to the **previous** node which allows a more efficient way to traverse these lists.

To see how these structures and others can be implemented see [here](https://www.simplilearn.com/common-data-structures-in-javascript-article)

### Libraries and Frameworks
***
Like any popular coding language, JS features many Libraries and Frameworks which make ones life easier as well as allowing a programmer to create far beyond the scope of the base language.

Some Popular Libraries and Frameworks include...

#### Node.js
Node is a cross-platform JavaScript runtime environment and library that is extremely popular for the server side of applications as well as for the programs developed in this class. Due to its implementation of asynchronous programming, it allows users to handle big data and multiple features in a far more efficient and practical way. 

#### jQuery
Perhaps **the** most popular JS library, it makes life on the html side of programming far more easy, aiding in document manipulation and traversal, animation, event handling, and Ajax.

#### React.js
Another very popular library that makes the front end of web development far more simple. Aiding in the development of countless UI. 

#### Underscore.js
A library that allows access to over 100 new and useful functions primarily designed for use on Objects and Arrays which can make these key components even easier to work with.

To read more about all of these Frameworks and Libraries as well as many many others see [here](https://kinsta.com/blog/javascript-libraries/)

# Supported Paradigms
JavaScript is functionally an Object Oriented Language, but maybe not in the exact way you've seen. Unlike languages like Python or Java which are *Class-based** languages, JS is actually a **prototype-based** language. This isn't to say we can't still work in class based structures, but a key component of JS is it's use of the ```__proto__``` property. This also allows for things like **inheritance**.


Another key feature is that JS is weakly typed (typed referring to data type not the keyboard kind). This functionality is what allows us to not declare our variable types upon creation. Instead JS recognizes these types and applies the proper rules as fit. This can make life a lot easier but also should come with some extra caution as your code always throw errors when you would expect. 


Speaking of variables and data types, it's important to know how values are passed in JavaScript. It's actually rather easy with primitive types being passed by value, while non-primitive types (such as arrays and objects) are passed by reference.

As for if JS is a Functional or Procedure based language, well, it's actually a bit of both. This quirk allows us to create programs with somewhat unique approaches compared to other Object Oriented languages.

To read more about how JavaScript is used see below.

[JS OOP](https://www.freecodecamp.org/news/how-javascript-implements-oop/#:~:text=JavaScript%20is%20not%20a%20class,you%20how%20to%20use%20it.&text=The%20most%20popular%20model%20of%20OOP%20is%20class%2Dbased.)

[Typing](https://www.oreilly.com/library/view/javascript-design/0735711674/0735711674_ch02lev1sec3.html#:~:text=JavaScript%20is%20considered%20a%20%E2%80%9Cweakly,with%20typing%20from%20your%20keyboard.)

[Functional and Procedural Programming in JS](https://scalablepath.medium.com/functional-vs-procedural-javascript-a43fcf1727b6#:~:text=JavaScript%20gives%20you%20tools%20from,has%20tools%20from%20both%20approaches.)

# Under the Hood

![Java Script](https://miro.medium.com/max/565/1*0wg6qwEzsYl0uPtz1PA1rg.png)

Continuing with the theme of JavaScript being hard to pin in one specific category, it operates as both a scripting and a programming language. As we discussed early JS is primarily a scripting language for building **Web based** applications, but it can be used elsewhere like we saw with **node.js**.

With that web development priority in mind, it should come as no surprise then that JS does particularly well with interfacing to other web based languages like **HTML** and **CSS** which again focus more on the look and feel of the language while JS handles the behind the scenes.

For memory, JS uses a system known as **garbage collection**, a process where memory is allocated when an object is created and likewise freed when they are no longer used. JavaScript also does not usually allow direct access to memory, at least not in the base version. However, with the use of certain engines like **v8** we can find ways to access memory when needed.

For more on memory see [here](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Memory_Management)

