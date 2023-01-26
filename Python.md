# Brief Introduction

Welcome to my Journal detailing my gained knowledge of the programming language **Python** as well as my own personal opinions on it's functionality.

Python is one of the most popular languages in the world and it's easy to see why. Its relative ease of use matched with plenty built in features to maximize efficiently make it hard to beat for both beginners and seasoned coders alike.

![Python meme](https://qph.cf2.quoracdn.net/main-qimg-8ffbf44046fad93fedfe07fbcd0addb0-lq)

# Syntax and Semantic
### The Basics
Python syntax is perhaps the most easy to understand of many major programming languages primarily due it's heavy use of the english language. This combined with the lack of various punctuation to dictate things like when there's a new command and scope make it very readable, we instead simply use new lines and indentation.

```
This code will run first
Then this code
     This code is part of the line above
This code runs last
```
More on [Pythons Syntax](https://www.w3schools.com/python/python_syntax.asp)
### Input/Output
The essence of the most basic Python programs has us inputting text/data from the user and then outputting something back.
#### Print()
The `Print()` function is the bread and butter technique to output to a users screen. It's usage is simple as placing your desired output into the brackets.
```
print("Hello World!")
>> Hello World!
```
When entering text we make sure to use either `''` or `""` to let python know what we want outputted isn't a variable.

When we wish to print a variable we simply place its name inside the brackets with no quotes.
```
word = "apple"
print(word)
>> apple
```
Finally, we can print multiple variables or a variable + some text using a `,` within the brackets.
```
word = "apple"
print("I want to eat an ", word)
>> I want to eat an apple
```
#### Input()
To receive input from the user we use `input()`. This takes the input of the user, entered after some text prompt, and stores it in some variable we assign.
```
print("Enter your name:")
name = input() 
print(name)
```
This will take the entered input by the user and store it to the name variable which we can then print.

We can make this easier by inserting out text prompt within the brackets of our input function.
```
name = input("Enter your name:") 
print(name)
```
More on [print()](https://www.w3schools.com/python/ref_func_print.asp) and [input()](https://www.w3schools.com/python/ref_func_input.asp)
### If Statements
Another key component to any code is an `if` statement which we format very simply by using a `:` after our condition and an indentation to signify everything within the if.
```
if num > 10:
    print(num)
```
Of course this can be linked with an else-if statement written as `elif` to add another check if the original fails and an `else` to catch the cases missed by the first two.
```
if num > 10:
    print("Big")
elif num > 5:
    print("Medium")
else:
    print("Small")

```
More on [if statements](https://www.w3schools.com/python/python_conditions.asp)
### Looping
Looping is where Python really starts to separate itself from other languages. 

We of course have the `while` loop which runs over and over as long as its condition is met.
```
a = 0
while a < 5:
    print("looped")
    a += 1
```

But where python stands out is with its freedom and easy use of the `for` loop. Pythons for loop removes most of the tedious cases and conditions found in other languages, instead allowing an easy syntax with english like phrasing which can be especially nice for searching data structures like lists and dictionaries. 
```
list = [1,3,6,4,8]
for i in list:
    print(i)
```
This simple syntax saves time and allows us to create far more organized nested `for` loops.

More on [while loops](https://www.w3schools.com/python/python_while_loops.asp) and [for loops](https://www.w3schools.com/python/python_for_loops.asp)
# Data Structures and Libraries
### Data Types
Python contains a wide array of data types:

1. **numeric data** (`int`,`float`)
2.  **text** (`str`)
3. **sequence types** (`list`,`tuple`)
4. **boolean** (`bool`)

All of these are important in their own and carry a wide variety of usages like in outputting, setting conditionals, using arithmetic (`+`,`-`,`*`,`/`,etc.), or storing groups of each like in a list (say a list of ints).

### Data Structures 
While lists are technically a sequence type very similar to a data structure, in python there are plenty of useful structures to help us store and access data, notably the Dictionary.

#### Dictionaries
Dictionaries (`dict()`) in python are data structures that use a unique list of keys in which each key point to exactly one value. This value can be an int, a string, a list, or even another dictionary.

We can create them with set with data by using `d = {key: value}` or we can create an empty dictionary `d = dict()` and add **key-value pairs** one at a time simply by using `d[key] = value`.

As mentioned previously, pairing one of these with a for loop is an extremely efficient and easy way to search through our data.
```
for key in d:
    print(d[key])
```
More on [dictionaries](https://www.w3schools.com/python/python_dictionaries.asp)
### Libraries 
Python has a plethora of Libraries developers can use to make their coding lives easier.

The function of these libraries range from
1. Math and Machine Learning frameworks like **Numpy**, **TensorFlow**, or **Keras**.
2. Data Management like **Scikit-learn**
3. Gaming frameworks like **Python Arcade** and **Panda3D**
4. Testing frameworks like **PyTest**

See links for [machine learning and data](https://www.edureka.co/blog/python-libraries/#z5), [gaming](https://geekflare.com/python-game-development-libraries-frameworks/) and [testing](https://realpython.com/pytest-python-testing/)
# Supported Paradigms
Python is, at the heart, an object oriented program. This isn't to say it doesn't work as a functional language though. But seeing as it's design had object-based design as it's priority it's easy to see why it contains common features of such languages like **Inheritance** and **Polymorphism**.

Where python truly sticks out is how it's both a Strongly typed and Dynamically typed language. Strongly meaning that all variables in a program do have types which matter when preforming operations on said variable. Dynamically typed however, means that a variables type is not determined until runtime, meaning there is no declaring a variables type from the programmers standpoint unlike Java.

I find this feature both a blessing and a curse for the coding experience, while the lack of declaration makes programming in Python much more efficient and much more free. It can easily lead to instances of mistaking one variables intended type. Like thinking the string version of 2 ("2") is the integer version.

More info about Pythons [Object-based programming](https://www.upgrad.com/blog/is-python-an-object-oriented-language/#:~:text=Python%20is%20an%20object%2Doriented%20programming%20language%2C%20but%20it%20also,to%20prioritize%20object%2Dbased%20programming.) and it's [typing](https://www.futurelearn.com/info/courses/python-in-hpc/0/steps/65121#:~:text=Python%20is%20both%20a%20strongly,is%20determined%20only%20during%20runtime.)
# Under-the-Hood

Was unable to get this part done. Thanks for any input and feedback!