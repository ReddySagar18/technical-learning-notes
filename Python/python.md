# Python — Technical Documentation

## 1. Introduction to Python

Python is a high-level, general-purpose, dynamically typed programming language. It supports procedural, object-oriented and functional programming paradigms.

Python is widely used in backend development, automation, data science, artificial intelligence and software development.

### 1.1 Python Execution Process

Python is commonly described as an interpreted language. In CPython, the execution process involves compilation into bytecode followed by execution by the Python Virtual Machine (PVM).

**Execution flow:**

`Source Code (.py) → Bytecode → Python Virtual Machine → Output`

### 1.2 Important Language Characteristics

- **Dynamic typing:** Variable types are determined at runtime.
- **Strong typing:** Incompatible types are not automatically combined in arbitrary operations.
- **Automatic memory management:** Python manages object memory allocation and garbage collection.
- **Indentation-based syntax:** Indentation defines code blocks.
- **Multi-paradigm:** Supports procedural, object-oriented and functional programming.

### 1.3 Basic Python Program

```python
message = "Hello, Python!"
print(message)
```

**Output:**
```text
Hello, Python!
```
## 2. Variables and Data Types

### 2.1 Variables

A variable is a name that refers to an object stored in memory. In Python, variables do not require explicit type declarations because Python uses dynamic typing.

**Example:**

```python
name = "Sagar"
age = 20
height = 6.0
```

Python determines the type of the referenced object at runtime.

### 2.2 Dynamic Typing

In Python, the same variable can refer to objects of different data types during program execution.

```python
value = 100
print(type(value))

value = "Python"
print(type(value))
```

**Output:**
```text
<class 'int'>
<class 'str'>
```

### 2.3 Built-in Data Types

Python provides several built-in data types.

| Category | Data Types |
|---|---|
| Numeric | int, float, complex |
| Boolean | bool |
| Text | str |
| Sequence | list, tuple, range |
| Mapping | dict |
| Set | set, frozenset |
| Binary | bytes, bytearray, memoryview |
| None | NoneType |

### 2.4 Mutable and Immutable Objects

Python objects can be classified based on whether their values can be modified after creation.

**Mutable objects:** Their contents can be changed without creating a new object.

Examples: list, dict, set, bytearray.

**Immutable objects:** Their values cannot be modified after creation. Any apparent modification creates a new object.

Examples: int, float, bool, str, tuple, frozenset, bytes.

**Example:**

```python
# Mutable object
numbers = [10, 20, 30]
numbers.append(40)

# Immutable object
name = "Python"
name = name + " Programming"
```

### 2.5 Type Checking and Type Conversion

Python provides built-in functions to inspect and convert data types.

**Type checking:**
- `type()` – Returns the object's type.
- `isinstance()` – Checks whether an object belongs to a particular type or its subclass.

```python
age = 20

print(type(age))
print(isinstance(age, int))
```

**Type conversion:**

```python
number = "100"

integer_value = int(number)
float_value = float(number)
string_value = str(integer_value)
```

Common conversion functions include `int()`, `float()`, `str()`, `list()`, `tuple()`, `set()` and `dict()`.

### 2.6 Variable References and Object Identity

Python variables refer to objects rather than directly containing the objects themselves.

- `id()` returns an object's identity.
- `is` checks whether two references point to the same object.
- `==` checks whether two objects have equal values.

```python
a = [10, 20]
b = a
c = [10, 20]

print(a == c)  # True
print(a is c)  # False
print(a is b)  # True
```

**Important distinction:** Equality (`==`) compares values, whereas identity (`is`) compares object identity.

### 2.7 Important Interview Points

1. Difference between dynamic typing and strong typing.
2. Difference between mutable and immutable objects.
3. Difference between `is` and `==`.
4. Difference between `type()` and `isinstance()`.
5. How variables and object references work in Python.
6. Why strings and tuples are immutable.
