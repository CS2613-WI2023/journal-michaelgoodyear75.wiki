# Brief Introduction
Welcome to page 3 of my journal which documents some functionality and my own opinions on the programming language Racket.

![Rkt image](https://racket-lang.org/logo-and-text-1-2.png)

Racket is, at its most basic, a modern functional language. A type of language which prior to this class I had exactly zero experience coding with. We will discuss whether or not Racket was a good first experience for myself as we go through the tools and mechanisms that make Racket work.  

# Syntax and Semantics
### Back to Basics
Even if at a large scale view, the functionality of Racket can be very similar to languages such as **Java** or **Python** the methods and syntax we take to great are anything but.

If, like me, your only prior coding experience involved languages like Python and Java then getting started here in Racker is going to be an uphill battle. Nearly all basic syntax that are common among other languages are flipped on their head in Racket. Everything from values, arithmetic, data types, and even the basics of constructing the program like methods/functions are all very foreign and take some getting use to. See some examples below.

### Definitions
Definitions are the backbone Racket programs, they are the languages version of methods that can be called with various input variables.
```rkt
(define (hello-world)
  (print "hello world!"))
```
Above we have a very basic definition, we use the ```define``` keyword and name the definition immediately after. Below is what we want the definition to do. (Notice we can use ```print``` and ```println``` in Racket, a rare common syntax to languages like Java)

We can also include values to be passed with the method call...

```rkt
(define (addtwo n)
  (+ 2 n))
```

We can call these definitions in practically the same way
```rkt
(hello-world)
(addtwo 5)
```
By now you've probably noticed that racket contains a almost distracting amount a **brackets**. These are a notable feature of how indexing and tracing work in Racket and it can make programming very tedious so you should always ensure you're keeping track of them.

More on Definitions [here](https://docs.racket-lang.org/reference/define.html#%28form._%28%28lib._racket%2Fprivate%2Fbase..rkt%29._define%29%29)
### Arithmetic
As we saw above, arithmetic is very unique looking in Racket, instead of making expressions similar to what we may see in our math classes, Racket often places the expression symbol first followed by our values. This is another change that is a little frustrating to adjust to but once we do it is simple to use.

1. Addition: ```(+ x y)```
2. Subtraction: ```(- x y)```
3. Division: ```(/ x y)```
4. Multiplication ```(* x y)```

These are the basics but we can of course complicate things, more complex expression can be done by replacing a single value with another expression formatted the same way.
```(/ (+ x y) (* y x))```

There are also expressions like ```quotient``` and ```remainder``` which can do more complex operations.

More on Racket Arithmetic [here](https://docs.racket-lang.org/reference/generic-numbers.html#%28def._%28%28quote._~23~25kernel%29._%2B%29%29)
### Conditionals
In racket the two main conditions we use are ```if``` and ```cons```. Both of these are very useful for controlling the flow of our program.
#### If Statement
The ```if``` command functions essentially the same as we would expect from other languages just with different implementation. When we write our if in Racket we follow it with two statements, the first to be called if condition is met and the second for when it is not.
```rkt
(if (equal? string "hi")
 (print "hello")
 (print "...")) 
```
This code compares a string and the string "hi" to determine what will be printed, if the string entered is "hi" the we print "hello" and if not we print "...". Notice how both our statements are contained in the bracket besides the ```if```.

#### Cond
```cond``` works more like a **switch*** in Java. We follow the cond by multiple conditions and statements to be executed if that condition is met. We can end our cond with an ```else``` which will execute if none of our conditions above are met.
```rkt
(cond 
 [(equal? string "hi") print "hello"]
 [(equal? string "yo") print "huh?"]
 (else print "...")) 
```
Notice again that everything is contained within our cond bracket, also we use square brackets around our conditions, this isn't necessary but is useful for clarification and readability and it personally helps to not lose tracks of what goes where.

More on Racket cond [here](https://docs.racket-lang.org/reference/if.html#%28form._%28%28lib._racket%2Fprivate%2Fletstx-scheme..rkt%29._cond%29%29)
### Looping
Looping is, in my opinion, where Racket can get really tricky. The structures for looping in Racket are often a far cry for what a mainly Java programmer like me is use to and the way you implement the loops you may be used to is usually unrecognizable. 

#### Macros
Macros are a complicated method to create new forms in Racket that you can learn more about [here](https://docs.racket-lang.org/guide/macros.html), but for looping purposes they enable use to implement some useful forms of iteration.

At the beginning of our program we can include a macro for a **while loop**...
```rkt
(define-syntax-rule (while condition body ...)
  (let loop ()
    (when condition
      body ...
      (loop))))
```
This complex looking code is essentially laying down the ground rules for what our while can do.
We can then use this loop in our code like so...
```rkt
(let ([i 0])
  (while (< i  10)
    (displayln i)
    (set! i (add1 i))))
```
With a condition we set we can loop through our while loop executing commands until our condition is no more.

Macros are useful but admittedly very complex and often not worth the effort unless you know you'll need it throughout your program.

#### Recursion
Often times we can face our issues with a may similar approach using [recursion](https://www.geeksforgeeks.org/introduction-to-recursion-data-structure-and-algorithm-tutorials/). 

Recursion in Racket works as we would expect for any other language and we don't need any special syntax to execute it which is a major plus. In my experience during this class, the use of recursion is a safe haven from interacting with far more complex Racket tools so it is must use.
# Data Structures and Libraries
## Data Types
Thankfully Racket does contain a fairly familiar base set of data types that we can work with while programming.
We never fully express if we want a specific value to say be a ```string``` but Racket does treat data types differently and provides ways for us to differentiate them. 

### Numbers
Racket provides a plethora of number types both familiar and more unique. Some types include...
1. ```number``` -> any type of number (exact or inexact)
2. ```integer``` -> any type of integer
3. ```floats``` -> decimal numbers

### Boolean
Racket includes the typical Boolean options of ##true## or ##false## represented respectively by  ```#t``` and ```#f```

### Strings
Racker also includes the typical data type of strings to represent any collection of **characters** wrapped in quotes. 
ex: ```"hi"```,
```"hello world"```

## Data Structures
Likewise, Racket does include a series a familiar data structures with some very different implementations
### Lists
List are perhaps the most popular Racket data structure, at least for our purposes in this class. Lists in Racket are admittedly allot more tedious than they are in other languages like say Python but this isn't to say their not extremely useful. 
```rkt
(list 1 2 3 4)
'(1 2 3 4)
```
We can tell we have a list with the ```'()``` notation

There is a multitude of operations we can use on lists that make them so popular and helpful, like these below...
1. ```length``` -> Tells you how many items are in the list
2. ```list-ref n``` -> Tells you the value that is at the n position of the list
3. ```append``` -> Takes two or more list and combines them into one
4. ```reverse``` -> Reverses all elements of the list
5. ```car``` -> Returns first element of a list
6. ```cdr``` -> Returns all values of the list except the first

Here is how we call these operations
```rkt
(length lst)
(list-ref lst 3)
(append lst1 lst2)
(reverse lst)
(car lst)
(cdr lst)
```
### Hash Tables
Hash tables are another data structure used in Racket. Hash tables a key-value pair based structure where unique keys are associate with a value. Racket provides various specific types of hash tabes as well as ways to create them so to see more check [here](https://docs.racket-lang.org/reference/hashtables.html)  

We can create basic hash tables using a definition like so
 ```rkt
(define my-hash (hash 'a 1 'b 2 'c 3)) ; create a hash table
(hash-ref my-hash 'a) ; retrieve a value by key
(hash-set! my-hash 'd 4) ; add a new key-value pair
```
In this code we use the ```hash-ref``` and ```hash-set!``` functions to access and add values.

## Libraries 
One of Rackets key benefits as a programming language is its extensive library system, which provides a large number of modules and packages that can be used to extend the languages' capabilities. These libraries can often be incorporated as easily as altering the ```lang``` line at the beginning of your program. Below I've listed some of these with links so you can check out each further.

#### Racket GUI Library (racket/gui)
This library provides tools for building graphical user interfaces (GUIs) in Racket. It includes support for creating windows, dialog boxes, menus, and other user interface elements. See [here](https://docs.racket-lang.org/gui/) for more.

#### Racket Slideshow (slideshow)
Slideshow is a library for creating presentation slides. We used this library in Q1 to create shapes of various sizes and colours. See [here](https://docs.racket-lang.org/slideshow/index.html) for more.

#### Racket Database Connectivity (racket/db)
Racket Database Connectivity (racket/db): This library provides tools for connecting to and interacting with databases from Racket. It includes support for popular database systems such as PostgreSQL, MySQL, and SQLite. See [here](https://docs.racket-lang.org/db/index.html) for more.

#### Racket Math Library (math)
This library provides various tools for more complex methods of arithmetic such as various functions and number types. See [here](https://docs.racket-lang.org/math/index.html) for more.

# Supported Paradigms
One key and very important feature about Racket as a language is how **flexible** it truly is. This is to say that Racket is rarely chained down by one paradigm or another and usually can function in many different ways making it very attractive.

For one, Racket is a **multi-paradigm** language, meaning it supports the programming styles of functional, imperative, object oriented and more. Likewise Racket is also more ambiguous when it comes to passing variables and usually depends on the variable type. Primitive variables types such as numbers and booleans use a **pass-by-value** approach, where compound data types such as lists and vectors use a **pass-by-reference** approach.

For typing Racket is yet again very open. Racket supports both static and dynamic typing, and the programmer can choose to use either approach. The language includes a type system, but it also allows for untyped expressions.

Lastly, due to the previously mentioned support of OOP, Racket supports polymorphism and inheritance. It allows for single inheritance, where a class can inherit from a single parent class, but does not support multiple inheritance. Instead, Racket provides mixins, which are a way to combine behavior from multiple classes without using inheritance.

All this flexibility does make Racket very attractive from a programming viewpoint but admittedly these benifits are not really seen in small scale uses with the language and don't immediately seem to provide any advantages over other languages.
# Under the Hood
As for the nitty gritty mechanics of Racket, it seems to for the most part fit the standards of most notable high-level languages we've used. Sticking to the theme of being flexible yet again, Racket can be used for both **Scripting** and **Programming** and even supports other structures like machine code. 

For memory management, racket uses automatic memory management, meaning that it handles the allocation and deallocation of memory for the programmer. It uses a garbage collector to free memory that is no longer needed (similar to what we saw in JS). Racket does allow for some functions for access to memory but they are rarely used by most programmers.

Racket also is a great language for interacting with other high-level languages. A key part of this is the **FFI** or foreign function interface which allows Racket to work with code written in languages like C or Python. It can even be used to connect to whole libraries of other languages. Racket is also easy to use for connecting to web services such as API's which is very useful for web dev.

# Final Thoughts
To wrap things up I'd like to give my brief final take on Racket as a whole.

It is very clear to tell from the info above that Racket, when used properly and to its full potential, can be one of the most useful and powerful languages out there. Its extreme flexibility and extensive libraries make the possibilities nearly endless for whatever project you may want to take on and for that it in my mind it is a great langauge.

However, there still is the issue I mentioned in the beginning about the uphill battle that is learning Racket from a more Java/Python based start. Much of the syntax and general rules used in Racket seem almost intentionally complex and unnecessary. I constantly found myself thinking of easier solutions in other languages yet having to push them asides to work within Rackets frame.

So overall. while I so think Racket is a very valuable language, I don't think it's the one for me, at least not right now. 