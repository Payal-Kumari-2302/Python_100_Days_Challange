# 🐍 Python Module – Interview Questions & Answers

This README covers important Python Module concepts, interview questions, practical examples and coding practice.

## 1. Introduction to Python Modules

### Q1. ⭐ What is a Module in Python?

A module is a Python file that contains functions, classes and variables. It helps us reuse code in different programs.

**Example:**
```python
import math
print(math.sqrt(25))
```
**Output:**
```text
5.0
```
**Real-World Example:** A calculator application can use different modules for mathematical operations.

### Q2. ⭐ Why do we use Modules in Python?

Modules help us organize code, reuse functions and make programs easier to maintain.

**Real-World Example:** A banking application can have separate modules for payments, accounts and transactions.

### Q3. ⭐ What are the types of Modules in Python?

Python modules are mainly divided into three types:

1. Built-in Modules
2. User-defined Modules
3. Third-party Modules

### Q4. ⭐ What is a Built-in Module?

Built-in modules are provided by Python and can be used without installing them separately.

**Example:**
```python
import math
print(math.pi)
```

### Q5. ⭐ What is a User-defined Module?

A user-defined module is a Python file created by a programmer to store reusable code.

**Example:**

File: `my_module.py`
```python
def greet():
    print("Hello Payal")
```

File: `main.py`
```python
import my_module
my_module.greet()
```

**Output:**
```text
Hello Payal
```

**Real-World Example:** Creating a separate module for login functions in an application.

### Q6. ⭐ What is a Third-party Module?

Third-party modules are developed by external developers and can be installed using pip.

**Example:**
```bash
pip install requests
```

**Real-World Example:** Using the Requests library to communicate with APIs.

---

## 2. Advantages and Disadvantages of Modules

### Q7. ⭐ What are the Advantages of Python Modules?

1. **Code Reusability:** We can reuse the same code in different programs.
2. **Easy Maintenance:** Modules make code easier to manage and update.
3. **Better Organization:** They divide large programs into smaller files.
4. **Less Code Duplication:** We can use existing functions instead of writing them again.
5. **Easy Debugging:** Errors can be identified and fixed more easily.

### Q8. ⭐ What are the Disadvantages of Python Modules?

1. **Import Overhead:** Importing many modules can increase program startup time.
2. **Dependency Issues:** Some modules require additional packages to work.
3. **Name Conflicts:** Different modules may contain functions with the same name.
4. **Memory Usage:** Imported modules can use additional memory.
5. **Version Compatibility:** Some modules may not work with certain Python versions.

---

## 3. Importing Modules

### Q9. ⭐ What is the import statement in Python?

The import statement is used to include a module in a Python program.

**Example:**
```python
import math
print(math.sqrt(16))
```

**Output:**
```text
4.0
```

### Q10. ⭐ What is the difference between import and from import?

- `import` imports the complete module.
- `from import` imports a specific function or variable from a module.

**Example:**
```python
import math
print(math.sqrt(25))
```

```python
from math import sqrt
print(sqrt(25))
```

**Output:**
```text
5.0
5.0
```

### Q11. ⭐ What is Aliasing in Python?

Aliasing means giving another name to a module using the `as` keyword.

**Example:**
```python
import math as m
print(m.sqrt(36))
```

**Output:**
```text
6.0
```

### Q12. Can we import multiple modules in Python?

Yes, we can import multiple modules in a single Python program.

**Example:**
```python
import math
import random

print(math.sqrt(16))
print(random.randint(1, 10))
```

### Q13. What is the difference between import and import *?

- `import math` imports the module and requires its name to access members.
- `from math import *` imports public names directly into the current namespace.

**Example:**
```python
from math import *

print(sqrt(25))
```

**Output:**
```text
5.0
```

**Note:** Using `import *` is generally not recommended because it can cause naming conflicts.

### Q14. Can we import a module inside a function?

Yes, we can import a module inside a function whenever it is needed.

**Example:**
```python
def calculate():
    import math
    print(math.sqrt(49))

calculate()
```

**Output:**
```text
7.0
```

### Q15. What happens if we import the same module multiple times?

Python normally loads a module only once and uses the cached module when it is imported again.

---

## 4. Important Built-in Modules

### Q16. ⭐ What is the math module?

The math module provides mathematical functions such as square root, factorial and power.

**Example:**
```python
import math
print(math.factorial(5))
```

**Output:**
```text
120
```

### Q17. ⭐ What is the random module?

The random module is used to generate random numbers and select random items.

**Example:**
```python
import random
print(random.randint(1, 10))
```

**Real-World Example:** Generating random numbers in online games.

### Q18. ⭐ What is the datetime module?

The datetime module is used to work with dates and times.

**Example:**
```python
import datetime
print(datetime.date.today())
```

**Real-World Example:** Storing transaction dates in banking applications.

### Q19. ⭐ What is the os module?

The os module provides functions to interact with the operating system.

**Example:**
```python
import os
print(os.getcwd())
```

**Real-World Example:** Finding the current working directory of an application.

### Q20. ⭐ What is the sys module?

The sys module provides access to Python interpreter-related information and functions.

**Example:**
```python
import sys
print(sys.version)
```

**Real-World Example:** Checking the Python version used by an application.

### Q21. What is the time module?

The time module provides functions for working with time-related operations.

**Example:**
```python
import time
print(time.time())
```

**Real-World Example:** Measuring the execution time of a program.

### Q22. What is the calendar module?

The calendar module provides functions to work with calendars and dates.

**Example:**
```python
import calendar
print(calendar.month(2027, 1))
```

**Real-World Example:** Displaying monthly calendars in an application.

### Q23. What is the statistics module?

The statistics module provides functions to calculate statistical values such as mean, median and mode.

**Example:**
```python
import statistics

numbers = [10, 20, 30, 40]
print(statistics.mean(numbers))
```

**Output:**
```text
25
```

**Real-World Example:** Calculating average student marks.

---

## 5. Module and Package Concepts

### Q24. ⭐ What is the difference between a Module and a Package?

| Module | Package |
|---|---|
| A module is a single Python file. | A package organizes multiple modules. |
| It contains functions and classes. | It contains multiple modules and subpackages. |

### Q25. ⭐ What is a Python Package?

A package is a collection of related Python modules organized in a directory.

**Example:**
```text
my_package/
    __init__.py
    module1.py
    module2.py
```

### Q26. ⭐ What is `__init__.py` in Python?

The `__init__.py` file is used to mark and initialize a regular Python package. It can also contain package initialization code.

### Q27. ⭐ What is the `__name__` variable in Python?

The `__name__` variable tells whether a Python file is running directly or being imported as a module.

**Example:**
```python
if __name__ == "__main__":
    print("Program is running directly")
```

**Output:**
```text
Program is running directly
```

### Q28. What is the `dir()` function?

The `dir()` function returns a list of names and attributes available in a module or object.

**Example:**
```python
import math
print(dir(math))
```

### Q29. What is the `help()` function?

The `help()` function displays documentation about a module, function or object.

**Example:**
```python
import math
help(math)
```

### Q30. What is the `__file__` attribute?

The `__file__` attribute provides the path of the file from which a module was loaded, when available.

**Example:**
```python
import math
print(math.__file__)
```

**Note:** Some built-in modules may not have a `__file__` attribute.

---

## 6. Python Package Management

### Q31. ⭐ What is pip in Python?

Pip is a package installer used to install and manage third-party Python packages.

**Example:**
```bash
pip install requests
```

### Q32. How can we uninstall a Python package?

We can use the `pip uninstall` command to remove an installed package.

**Example:**
```bash
pip uninstall requests
```

### Q33. How can we check installed Python packages?

We can use the `pip list` command to display installed packages.

**Example:**
```bash
pip list
```

### Q34. What is PyPI?

PyPI stands for Python Package Index. It is an online repository where Python developers can publish and share packages.

### Q35. What is the difference between a Built-in Module and a Third-party Module?

| Built-in Module | Third-party Module |
|---|---|
| Provided with Python. | Developed by external developers. |
| Usually does not require separate installation. | Usually requires installation. |
| Example: math, os. | Example: requests, numpy. |

---
