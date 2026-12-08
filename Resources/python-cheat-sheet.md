# Python Cheat Sheet

*100 Days of Code – The Complete Python Pro Bootcamp*
Converted from `Python+Syntax+Cheat+Sheet+Booklet+v2.pdf` (App Brewery). A few mistakes in the original are fixed and marked **⚠ Note**.

## Contents
- [Basics](#basics)
- [Data Types](#data-types)
- [Maths](#maths)
- [Errors](#errors)
- [Functions](#functions)
- [Conditionals](#conditionals)
- [Loops](#loops)
- [List Methods](#list-methods)
- [Built-in Functions](#built-in-functions)
- [Modules](#modules)
- [Classes & Objects](#classes--objects)
- [My Notes](#my-notes)

---

## Basics

### Print
Prints a string into the console.
```python
print("Hello World")
```

### Input
Prints a string into the console and asks the user for input. The result is always a **string**.
```python
input("What's your name?")
```

### Comments
A `#` in front of text makes it a comment. The computer ignores it.
```python
# This is a comment
print("This is code")
```

### Variables
A variable gives a name to a piece of data, like a labelled box.
```python
my_name = "Angela"
my_age = 12
```

---

## Data Types

### Integers
Whole numbers.
```python
my_number = 354
```

### Floating Point Numbers
Numbers with decimal places. Division with `/` always gives a float (e.g. `4 / 3`).
```python
my_float = 3.14159
```

### Strings
A string of characters, surrounded by quotes.
```python
my_string = "Hello"
```

### String Concatenation
Adding strings together creates a new string.
```python
"Hello" + "Angela"
# becomes "HelloAngela"
```

### Escaping a String
To use a double quote inside a double-quoted string, escape it with `\`.
```python
speech = "She said: \"Hi\""
print(speech)
# prints: She said: "Hi"
```

### F-Strings
Insert a variable into a string by putting it inside `{}`.
```python
days = 365
print(f"There are {days} days in a year")
```

### Converting Data Types
| Convert to | Function |
|---|---|
| float | `float()` |
| int | `int()` |
| string | `str()` |

```python
n = 354
new_n = float(n)
print(new_n)  # 354.0
```

### Checking Data Types
```python
n = 3.14159
type(n)  # <class 'float'>
```

---

## Maths

### Arithmetic Operators
```python
3 + 2   # Add
4 - 1   # Subtract
2 * 3   # Multiply
5 / 2   # Divide (always a float: 2.5)
5 // 2  # Floor division (whole number: 2)
5 ** 2  # Exponent
```

### The `+=` Operator
Takes the existing value and adds to it. Also works as `-=`, `*=`, `/=`.
```python
my_number = 4
my_number += 2
# result is 6
```

### The Modulo Operator
Gives only the **remainder** of a division. Useful for checking odd/even.
```python
5 % 2
# result is 1  (5 ÷ 2 = 2 with remainder 1)
```

---

## Errors

### Syntax Error
The code doesn't make sense to the computer: a typo, too many brackets, a missing comma…
```python
print(12 + 4))
#   File "<stdin>", line 1
#     print(12 + 4))
#                  ^
# SyntaxError: unmatched ')'
```

### Name Error
Python doesn't recognise the name, usually because it's misspelt. **Names are case sensitive!**
```python
my_number = 4
my_Number + 2
# NameError: name 'my_Number' is not defined
```

### Zero Division Error
Dividing by zero is impossible, so Python complains.
```python
5 % 0
# ZeroDivisionError: integer modulo by zero
```

---

## Functions

### Creating Functions
Gives a set of instructions a name so you can reuse them. The body must be indented.
```python
def my_function():
    print("Hello")
    name = input("Your name:")
    print("Hello")
```

### Calling Functions
Write the function name followed by `()`.
```python
my_function()
my_function()
# my_function runs twice
```

### Functions with Inputs
```python
def add(n1, n2):
    print(n1 + n2)

add(2, 3)
```

### Functions with Outputs
`return` sends a value back so you can store it.
```python
def add(n1, n2):
    return n1 + n2

result = add(2, 3)
```

### Variable Scope
Variables created inside a function only exist inside that function.
```python
n = 2

def my_function():
    n = 3
    print(n)

print(n)          # Prints 2
my_function()     # Prints 3
```

### Keyword Arguments
Name the arguments when calling, and the order no longer matters.
```python
def divide(n1, n2):
    result = n1 / n2

# Option 1: positional
divide(10, 5)
# Option 2: keyword
divide(n2=5, n1=10)
```

---

## Conditionals

### If
```python
n = 5
if n > 2:
    print("Larger than 2")
```

### Else
```python
age = 18
if age > 16:
    print("Can drive")
else:
    print("Don't drive")
```

### Elif
Extra conditions checked if the earlier ones are false. Once one is true, the rest are skipped.
```python
weather = "sunny"
if weather == "rain":
    print("bring umbrella")
elif weather == "sunny":
    print("bring sunglasses")
elif weather == "snow":
    print("bring gloves")
```

### and
Both sides must be true.
```python
s = 58
if s < 60 and s > 50:
    print("Your grade is C")
```

### or
At least one side must be true.
```python
age = 12
if age < 16 or age > 200:
    print("Can't drive")
```

### not
Flips the result: true becomes false.
```python
if not 3 > 1:
    print("something")  # Will not be printed
```

### Comparison Operators
| Operator | Meaning |
|---|---|
| `>` | Greater than |
| `<` | Less than |
| `>=` | Greater than or equal to |
| `<=` | Less than or equal to |
| `==` | Is equal to |
| `!=` | Is not equal to |

---

## Loops

### While Loop
Repeats until the condition becomes false.
```python
n = 1
while n < 100:
    n += 1
```

### For Loop
Loops through anything iterable: a range, list, dictionary or tuple.
```python
all_fruits = ["apple", "banana", "orange"]
for fruit in all_fruits:
    print(fruit)
```

### `_` in a For Loop
Use `_` when you don't need the loop value.
```python
for _ in range(100):
    pass  # Do something 100 times
```

### break
Exits the loop immediately.
```python
scores = [34, 67, 99, 105]
for s in scores:
    if s > 100:
        print("Invalid")
        break
    print(s)
```

### continue
Skips the rest of this iteration and jumps to the next one.
```python
n = 0
while n < 100:
    n += 1
    if n % 2 == 0:
        continue
    print(n)
# Prints all the odd numbers
```

### Infinite Loops
If the condition never becomes false, the loop never ends (stop it with `Ctrl+C`).
```python
while 5 > 1:
    print("I'm a survivor")
```

---

## List Methods

### Adding Lists Together
```python
list1 = [1, 2, 3]
list2 = [9, 8, 7]
new_list = list1 + list2
list1 += list2          # same as list1.extend(list2)
```

### Adding an Item to a List
```python
all_fruits = ["apple", "banana", "orange"]
all_fruits.append("pear")
```

### List Index
Starts at 0. Negative numbers count from the end.
```python
letters = ["a", "b", "c"]
letters[0]   # "a"
letters[-1]  # "c"
```

### List Slicing
`list[start:end]`: start is included, end is **not**.
```python
letters = ["a", "b", "c", "d"]
letters[1:3]
# ["b", "c"]
```

---

## Built-in Functions

### Range
`range(start, end, step)`: start is included, end is excluded (`start <= i < end`).
```python
for i in range(6, 0, -2):
    print(i)
# 6, 4, 2  (0 is not included)
```

### Randomisation
Needs the `random` module. With `randint`, both start and end are **included**.
```python
import random
n = random.randint(2, 5)
# n can be 2, 3, 4 or 5
```

### Round
```python
round(4.6)   # 5
round(3.1)   # 3
round(4.567, 2)  # 4.57
```
> **⚠ Note:** The PDF says 4.5 becomes 5, but Python rounds exact halves to the nearest **even** number: `round(4.5)` → `4`, `round(5.5)` → `6`.

### abs
Returns the absolute value (removes the minus sign).
```python
abs(-4.6)
# 4.6
```

---

## Modules

### Importing
Some modules come with Python (e.g. `random`, `datetime`). Others are installed from [pypi.org](https://pypi.org) with `pip install <name>`.
```python
import random
n = random.randint(3, 10)
```

### Aliasing
```python
import random as r
n = r.randint(1, 5)
```

### Importing from Modules
Import a specific function/class/constant.
```python
from random import randint
n = randint(1, 5)
```

### Importing Everything
The wildcard `*` works but usually makes code harder to read.
```python
from random import *
my_list = [1, 2, 3]
choice(my_list)
# More readable: random.choice(my_list)
```

---

## Classes & Objects

### Creating a Python Class
Class names use **PascalCase**.
```python
class MyClass:
    pass  # define class here
```

### Creating an Object from a Class
```python
class Car:
    pass

my_toyota = Car()
```

### Class Methods
A function that belongs to a class is called a method.
```python
class Car:
    def drive(self):
        print("move")

my_honda = Car()
my_honda.drive()
```

### Class Variables
Shared by all objects created from the class.
```python
class Car:
    colour = "black"

car1 = Car()
print(car1.colour)  # black
```

### The `__init__` Method
Runs every time a new object is created.
```python
class Car:
    def __init__(self):
        print("Building car")

my_toyota = Car()
# prints "Building car"
```

### Class Properties (Attributes)
Set in `__init__` so each object gets its own value.
```python
class Car:
    def __init__(self, name):
        self.name = name

my_car = Car("Jimmy")
print(my_car.name)  # Jimmy
```
> **⚠ Note:** The PDF example sets `self.name = "Jimmy"`, which ignores the `name` parameter. Usually you want `self.name = name`.

### Class Inheritance
A class can inherit methods and attributes from another class. `super()` calls the parent's version.
```python
class Animal:
    def breathe(self):
        print("breathing")

class Fish(Animal):
    def breathe(self):
        super().breathe()
        print("underwater")

nemo = Fish()
nemo.breathe()
# breathing
# underwater
```

---

## My Notes

*Add your own tips, gotchas and things learned as you go through the course.*
