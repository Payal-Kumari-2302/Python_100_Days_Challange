# 🐍 Python Module – Coding Practice

## 📌 Instructions
Try to solve each question yourself first. Check the solution only after attempting it.

---

### 1. ⭐ Find the Square Root Using Math Module

**Solution:**
```python
import math

num = 25
print("Square Root:", math.sqrt(num))
```

**Output:**
```text
Square Root: 5.0
```

### 2. ⭐ Calculate Factorial Using Math Module

**Solution:**
```python
import math

num = 5
print("Factorial:", math.factorial(num))
```

**Output:**
```text
Factorial: 120
```

### 3. ⭐ Generate a Random Number

**Solution:**
```python
import random

num = random.randint(1, 100)
print("Random Number:", num)
```

**Output:**
```text
Random Number: 45
```
*Note: Output may change every time.*

### 4. ⭐ Display Current Date and Time

**Solution:**
```python
import datetime

now = datetime.datetime.now()
print("Current Date and Time:", now)
```

**Output:**
```text
Current Date and Time: 2027-01-02 10:30:15.123456
```
*Note: Output depends on the current date and time.*

### 5. ⭐ Create Your Own Module

**File 1: mymodule.py**
```python
def greet():
    print("Hello, Welcome to Python!")
```

**File 2: main.py**
```python
import mymodule

mymodule.greet()
```

**Output:**
```text
Hello, Welcome to Python!
```

### 6. ⭐ Import a Specific Function Using From-Import

**Solution:**
```python
from math import sqrt

print("Square Root:", sqrt(64))
```

**Output:**
```text
Square Root: 8.0
```

### 7. ⭐ Import a Module Using an Alias

**Solution:**
```python
import math as m

print("Value of Pi:", m.pi)
```

**Output:**
```text
Value of Pi: 3.141592653589793
```

### 8. ⭐ Create a Calculator Module

**File 1: calculator.py**
```python
def add(a, b):
    return a + b

def subtract(a, b):
    return a - b

def multiply(a, b):
    return a * b

def divide(a, b):
    return a / b
```

**File 2: main.py**
```python
import calculator

print("Addition:", calculator.add(10, 5))
print("Subtraction:", calculator.subtract(10, 5))
print("Multiplication:", calculator.multiply(10, 5))
print("Division:", calculator.divide(10, 5))
```

**Output:**
```text
Addition: 15
Subtraction: 5
Multiplication: 50
Division: 2.0
```

### 9. ⭐ Display Current Working Directory

**Solution:**
```python
import os

print("Current Directory:", os.getcwd())
```

**Output:**
```text
Current Directory: C:\Users\Payal\Python
```
*Note: Output depends on your computer.*

### 10. ⭐ Display Python Version Using Sys Module

**Solution:**
```python
import sys

print("Python Version:", sys.version)
```

**Output:**
```text
Python Version: 3.14.0 (main, ...)
```
*Note: Output depends on your installed Python version.*

### 11. ⭐ Calculate Average Using Statistics Module

**Solution:**
```python
import statistics

numbers = [10, 20, 30, 40, 50]

average = statistics.mean(numbers)

print("Average:", average)
```

**Output:**
```text
Average: 30
```

### 12. ⭐ Create a Python Package

A package contains multiple related Python modules.

**Folder Structure:**
```text
MyPackage/
│
├── __init__.py
├── module1.py
└── module2.py

main.py
```

**File 1: module1.py**
```python
def greet():
    print("Hello from Module 1")
```

**File 2: module2.py**
```python
def welcome():
    print("Welcome from Module 2")
```

**File 3: main.py**
```python
from MyPackage import module1, module2

module1.greet()
module2.welcome()
```

**Output:**
```text
Hello from Module 1
Welcome from Module 2
```

### 13. ⭐ Use __name__ == "__main__"

**Solution:**
```python
def greet():
    print("Hello Python!")

if __name__ == "__main__":
    greet()
```

**Output:**
```text
Hello Python!
```

### 14. Display a Monthly Calendar

**Solution:**
```python
import calendar

print(calendar.month(2027, 1))
```

**Output:**
```text
    January 2027
Mo Tu We Th Fr Sa Su
             1  2  3
 4  5  6  7  8  9 10
11 12 13 14 15 16 17
18 19 20 21 22 23 24
25 26 27 28 29 30 31
```

### 15. Display Module Attributes Using dir()

**Solution:**
```python
import math

print(dir(math))
```

**Output:**
```text
['acos', 'asin', 'atan', 'ceil', 'cos',
 'e', 'floor', 'pi', 'sqrt', ...]
```

---
