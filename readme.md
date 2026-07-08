<div align="center">

# -- ! PR-4 Functional Treatment Project ! --
### *Menu-Driven Console Data Analyzer using Core Python Functions*

[![Python](https://img.shields.io/badge/Python-3.8%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Functions](https://img.shields.io/badge/Functions-Args%20%2F%20Kwargs%20%2F%20Recursion-FF6F00?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Console](https://img.shields.io/badge/Console-Interactive%20CLI-4CAF50?style=for-the-badge&logo=windowsterminal&logoColor=white)](https://www.python.org/)
[![Logic](https://img.shields.io/badge/Logic-Lists%20%26%20Statistics-9C27B0?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)

<br/>

> *"Functions are the building blocks of clean code — master them, and complexity becomes simplicity."*

</div>

---

## 📋 Table of Contents

- [📌 Overview](#-overview)
- [🎯 Problem Statement](#-problem-statement)
- [✨ Key Features](#-key-features)
- [🏗️ Project Structure](#️-project-structure)
- [🔄 Project Workflow](#-project-workflow)
- [🔺 Part A — Function Concepts](#-part-a--function-concepts)
- [🔢 Part B — Data Analysis Operations](#-part-b--data-analysis-operations)
- [🛠️ Tech Stack](#️-tech-stack)
- [📈 Results & Insights](#-results--insights)
- [🏆 Advantages](#-advantages)
- [📄 License](#-license)
- [👤 Author](#-author)
- [🙏 Acknowledgements](#-acknowledgements)
- [🔗 Project Links](#-project-links)

---

## 📌 Overview

The **PR-4 Functional Treatment Project** is a menu-driven, console-based Python application built to demonstrate the practical use of **functions** in Python — including default logic, `*args`, `**kwargs`, recursion, lambda expressions, global variables, multiple return values, and docstrings. The program lets a user load a dataset (sample or manual) and run a variety of analytical operations on it through a simple numbered menu.

This project is designed to:
- Strengthen understanding of **function definitions, parameters, and return values**
- Practice **`*args`** and **`**kwargs`** for flexible function signatures
- Apply **recursion** to solve a classic problem (factorial)
- Use **lambda functions** with `filter()` and `map()`
- Demonstrate **global variable** usage across functions
- Work with **nested loops** for duplicate/unique detection and 2D lists

---

## 🎯 Problem Statement

> **Objective:** Build a console-based interactive tool that loads numeric data and applies a range of function-driven operations to analyze it.

You are building a simple data-analysis utility for students learning Python functions. The program must accept user choices from a menu and execute the corresponding operation — from basic summary statistics to recursion, lambda filtering, and docstring inspection — all driven by well-structured functions.

| 📂 Feature | 📄 Type | 🔍 Description |
|------------|---------|----------------|
| Data Input | Function | Loads sample or manually entered data into a global list |
| Summary Statistics | Built-in Functions | Length, sum, minimum, and maximum of the dataset |
| Duplicate/Unique Finder | Nested Loops | Detects repeated and one-off values |
| Recursion | Function | Computes factorial of a number |
| Lambda Filtering | Function | Filters and transforms data using `filter()`/`map()` |

The goal is to demonstrate **core Python function concepts** through a clean, menu-driven interactive program.

---

## ✨ Key Features

| Feature | Description |
|--------|-------------|
| 🔁 **Infinite Menu Loop** | Program runs continuously until user selects Exit |
| 📥 **Flexible Data Input** | Choose between sample data or manual entry |
| 📊 **Built-in Summary Stats** | Length, sum, minimum, and maximum via Python built-ins |
| 🧮 **Average Calculation** | Dedicated function returns the mean of the dataset |
| 🔍 **Duplicate Detection** | Nested-loop logic identifies repeated values |
| 🌟 **Unique Value Detection** | Identifies values that appear exactly once |
| 📦 **`*args` Example** | Demonstrates variable-length positional arguments |
| 🗂️ **`**kwargs` Example** | Demonstrates variable-length keyword arguments |
| 🔁 **Recursion** | Factorial calculation using a recursive function |
| λ **Lambda Functions** | `filter()` and `map()` used for threshold filtering and doubling |
| 🌐 **Global Variables** | `summary` dictionary updated and shared across functions |
| 🔢 **Multiple Return Values** | `statistics()` returns min, max, and average together |
| 🧱 **2D List Handling** | Builds and sorts a user-defined 2D list |
| ⬆️⬇️ **Sorting** | Ascending/descending sort of the dataset |
| 📖 **Docstring Viewer** | Displays the docstring of every function in one place |
| ⚠️ **Invalid Input Handling** | Detects and reports invalid menu choices |

---

## 🏗️ Project Structure

```
📦 pr4-functional-treatment-project/
│
├── 📄 pr4_data_analyzer.py     ← Main Python script (entry point)
│
└── 📄 README.md                ← Project documentation
```

---

## 🔄 Project Workflow

```
Program Start
      │
      ▼
┌─────────────────────────────┐
│   Display Main Menu         │  ← 15 Options: Input / Analyze / Exit
└────────────┬────────────────┘
             │
     ┌───────┴────────────────────┬─────────────────────┐
     ▼                            ▼                      ▼
┌─────────────┐        ┌──────────────────┐    ┌───────────────────┐
│ Input Data  │        │  Analyze Data    │    │  Function Demos   │
│ (1)         │        │ (2,3,4,5,10,11)  │    │ (6,7,8,9,12,13,14)│
└──────┬──────┘        └────────┬─────────┘    └─────────┬─────────┘
       │                        │                        │
       ▼                        ▼                        ▼
┌─────────────────────────────────────────────────────────────────┐
│                   Print Result to Console                       │
└────────────────────────────┬──────────────────────────────────--┘
                              │
                              ▼
                      Loop Back to Menu
                              │
                     (Choice: 15) Exit ✅
```

---

## 🔺 Part A — Function Concepts

### 📝 1. Why Functions?

Breaking a program into functions keeps code organized, reusable, and testable. This project uses functions to isolate every operation — input, analysis, and utility demos — so each menu choice maps to a single, well-documented function.

---

### 🗺️ 2. Function Concepts — Overview

| Concept | Function Used | Logic Used |
|---------|---------------|------------|
| 1️⃣ | `show_values(*args)` | Accepts any number of positional arguments and prints each |
| 2️⃣ | `show_summary(**kwargs)` | Accepts named keyword arguments and prints key-value pairs |
| 3️⃣ | `factorial(n)` | Recursive function calling itself until the base case |
| 4️⃣ | `lambda_filter()` | Uses `lambda` with `filter()` and `map()` |
| 5️⃣ | `update_summary()` | Modifies a `global` dictionary from inside a function |
| 6️⃣ | `statistics()` | Returns multiple values (`min`, `max`, `average`) as a tuple |

---

### 📦 3. `*args` Example

> Accepts a variable number of positional arguments and prints each one.

**Logic:**
```python
def show_values(*args):
    print("Values:")
    for i in args:
        print(i)
```

**Sample Call:** `show_values(10, 20, 30, 40)`

---

### 🗂️ 4. `**kwargs` Example

> Accepts a variable number of named keyword arguments and prints each key-value pair.

**Logic:**
```python
def show_summary(**kwargs):
    print("Summary")
    for k in kwargs:
        print(k, ":", kwargs[k])
```

**Sample Call:** `show_summary(Total=len(data), Average=average())`

---

### 🔁 5. Recursion — Factorial

> Classic recursive function that calls itself until it hits the base case.

**Logic:**
```python
def factorial(n):
    if n == 0 or n == 1:
        return 1
    return n * factorial(n - 1)
```

**Sample Output (n = 5):**
```
Factorial = 120
```

---

### λ 6. Lambda Filtering

> Uses anonymous `lambda` functions with `filter()` and `map()` to process the dataset.

**Logic:**
```python
ans = list(filter(lambda x: x > value, data))
doubled = list(map(lambda x: x * 2, data))
```

**Key Concepts Used:**

| Concept | Detail |
|---------|--------|
| λ `lambda` | Anonymous inline function |
| 🔍 `filter()` | Keeps values greater than a user-defined threshold |
| ✖️ `map()` | Doubles every value in the dataset |

---

## 🔢 Part B — Data Analysis Operations

### 🔍 7. Duplicate & Unique Value Detection

> Iterates over the dataset with nested loops to find repeated and one-off values.

**Logic:**
```python
for i in range(len(data)):
    count = 0
    for j in range(len(data)):
        if data[i] == data[j]:
            count = count + 1
    if count > 1:
        # value is a duplicate
        ...
```

**Key Concepts Used:**

| Concept | Detail |
|---------|--------|
| 🔁 Nested `for` loops | Compares every element against every other element |
| 🧮 Counter variable | Tracks how many times a value repeats |
| 🌐 Global list `data` | Shared dataset used across all analysis functions |

---

### 🌐 8. Global Variable — Summary Dictionary

> Updates a `global summary` dictionary from inside a function, then displays it.

**Logic:**
```python
def update_summary():
    global summary
    summary["Total"] = len(data)
    summary["Average"] = average() if data else 0
```

---

### 🔢 9. Multiple Return Values

> A single function returns three values at once as a tuple, unpacked directly by the caller.

**Logic:**
```python
def statistics():
    return min(data), max(data), average()

a, b, c = statistics()
```

**Sample Output:**
```
Minimum = 10
Maximum = 91
Average = 55.85
```

---

### 🧱 10. 2D List Input & Sorting

> Builds a 2D list from user input, then displays each row sorted individually.

**Logic:**
```python
for i in range(r):
    row = []
    for j in range(c):
        x = int(input("Enter Value: "))
        row.append(x)
    arr.append(row)

for i in arr:
    print(sorted(i))
```

---

## 🛠️ Tech Stack

| Tool | Version | Purpose |
|------|---------|---------|
| 🐍 **Python** | 3.8+ | Core programming language |
| 🔁 **While Loop** | Built-in | Infinite menu loop control |
| 🔂 **For Loop** | Built-in | Row/column iteration and comparisons |
| 🧮 **Built-in Functions** | `len()`, `sum()`, `min()`, `max()`, `sorted()` | Core statistics |
| λ **Lambda** | Built-in | Anonymous functions for `filter()`/`map()` |
| 🔁 **Recursion** | Built-in | Factorial computation |
| 🌐 **Global Variables** | Built-in | Shared state across functions |
| 📖 **Docstrings** | `__doc__` | Self-documenting functions |

---

## 📈 Results & Insights

After running the program, the following outputs are produced:

- ✅ **Full Dataset Summary** — Length, sum, minimum, and maximum displayed instantly
- 🔍 **Duplicate & Unique Detection** — Every repeated or one-off value is identified
- 🔁 **Factorial via Recursion** — Correctly computes factorials for any non-negative integer
- λ **Lambda-Filtered Results** — Threshold filtering and doubling applied in one pass
- 🔢 **Multi-Value Returns** — Min, max, and average retrieved in a single function call
- 🧱 **2D List Support** — Rows entered and sorted independently
- 🔁 **Persistent Menu** — Program loops back after every task until manually exited
- ⚠️ **Error Feedback** — Invalid choices trigger a clear "Invalid Choice" message

---

## 🏆 Advantages

| Advantage | Detail |
|-----------|--------|
| 🎓 **Beginner Friendly** | Covers args, kwargs, recursion, lambdas, and globals in one project |
| 🔄 **Reusability** | Each operation is isolated in its own function |
| 📚 **Educational** | Every menu option reinforces a distinct function concept |
| 🖥️ **No Dependencies** | Runs with pure Python — no external libraries needed |
| ⚡ **Lightweight** | Single-file script, instantly runnable from any terminal |
| 🧪 **Extensible** | Easy to add new analysis operations to the menu |
| 📖 **Self-Documenting** | Built-in docstring viewer for every function |
| 🛡️ **Input Safety** | Empty-data and invalid-menu cases are checked and reported |

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for full details.

```
MIT License — Free to use, modify, and distribute with attribution.
```

---

## 👤 Author

<div align="center">

### vaidehi vyas

> *"Every function starts with a single purpose — just like every program starts with a single line."*

**🎓 Role:** Junior Python Developer | Programming Enthusiast \
**📍 Location:** India\
**🛠️ Skills:** Python · Functions · Recursion · Lambda · CLI Applications

</div>

---

## 🙏 Acknowledgements

Special thanks to the following resources and communities that made this project possible:

- 📚 [Python Official Docs](https://docs.python.org/3/) — Official Python language reference
- 🔁 [Real Python — Functions](https://realpython.com/defining-your-own-python-function/) — In-depth guide to Python functions
- λ [Real Python — Lambda](https://realpython.com/python-lambda/) — Lambda expressions explained
- 🔁 [GeeksForGeeks — Recursion](https://www.geeksforgeeks.org/recursion/) — Recursion concepts and examples
- 🖥️ [W3Schools Python](https://www.w3schools.com/python/) — Beginner Python reference
- 💬 [Stack Overflow Community](https://stackoverflow.com/) — Problem-solving support
- 📖 [Kaggle Learn](https://www.kaggle.com/learn) — Python and programming courses

---

## 🔗 Project Links

- 📁 [Project File / Resource 1](https://drive.google.com/file/d/1i_I-3gatDjlUshCqZi-WdC5EjmOMaTFt/view?usp=drive_link)
- 📁 [Project File / Resource 2](https://drive.google.com/file/d/1ixbV076Va1gNITOQfk5OdPMYe4BJ0M_d/view?usp=drive_link)

<div align="center">

---

*Made with ❤️ and ☕*

</div>
