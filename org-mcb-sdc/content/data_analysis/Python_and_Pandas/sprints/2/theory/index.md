+++
title = "Theory"
menu_level = ["sprint"]
weight = 1
time = 90
+++

# Python Structures and Error Handling

This week covers a few useful Python patterns for working with collections and handling errors.

## 1. List and Dictionary Comprehensions

Comprehensions are a shorter way to create lists and dictionaries.

```python
numbers = [1, 2, 3, 4]

squares = [n ** 2 for n in numbers]

even_numbers = [n for n in numbers if n % 2 == 0]

square_dict = {n: n ** 2 for n in numbers}
```

**Study:**

- [List Comprehensions — Programiz](https://www.programiz.com/python-programming/list-comprehension)
- [Dictionary Comprehensions — Programiz](https://www.programiz.com/python-programming/dictionary-comprehension)

Focus on basic comprehensions and filtering with `if`.

---

## 2. `enumerate()` and `zip()`

Use `enumerate()` when you need both the index and the value:

```python
for index, name in enumerate(names):
    print(index, name)
```

Use `zip()` to loop through multiple collections together:

```python
for name, score in zip(names, scores):
    print(name, score)
```

**Study:**

- [`enumerate()` — Programiz](https://www.programiz.com/python-programming/methods/built-in/enumerate)
- [`zip()` — Programiz](https://www.programiz.com/python-programming/methods/built-in/zip)

Focus on when each function is useful.

---

## 3. Lambda Functions

A `lambda` is a small function written in one line.

```python
names = ["Bob", "Alexandra", "Sam"]

sorted_names = sorted(names, key=lambda name: len(name))
```

**Study:**

- [Lambda Functions — Programiz](https://www.programiz.com/python-programming/anonymous-function)

Focus on the syntax `lambda argument: expression` and using lambda with `sorted()`.

---

## 4. Error Handling with `try` / `except`

`try` and `except` let your program handle expected errors instead of stopping.

```python
try:
    age = int(input("Enter your age: "))

except ValueError:
    print("Please enter a valid number.")
```

**Study:**

- [Exception Handling — Programiz](https://www.programiz.com/python-programming/exception-handling)

Focus on `try`, `except`, and catching specific exceptions such as `ValueError`.