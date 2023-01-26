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

# Data Structures and Libraries
### Data Types
Python contains a wide array of data types:

1. **numeric data** (`int`,`float`)
2.  **text** (`str`)
3. **sequence types** (`list`,`tuple`)
4. **boolean** (`bool`)

All of these are important in their own usage but wh

# Supported Paradigms

# Under-the-Hood