+++
title = "Python Structures and Error Handling"
menu_level = ["sprint"]
weight = 1
time = 90
emoji = ":snake:"
objectives = [
  "Create lists and dictionaries using comprehensions, including filtering with if.",
  "Use enumerate() and zip() to loop over collections.",
  "Write simple lambda functions and use them with sorted().",
  "Handle expected errors using try / except and catch specific exceptions.",
]
+++

This week covers a few useful Python patterns for working with collections and handling errors.

Each section below has a short example, some reading, and a quick exercise. Work through them in order, and run the examples yourself as you go.

> **Tip:** Don’t just read the examples — type them out and run them. Change them and see what happens.
> If you’re unsure what a piece of code does, try it in the Python REPL or add a `print()` and look at the result.

## List and Dictionary Comprehensions

Comprehensions are a shorter way to create lists and dictionaries.

```python
numbers = [1, 2, 3, 4]
squares = [n ** 2 for n in numbers]
even_numbers = [n for n in numbers if n % 2 == 0]
square_dict = {n: n ** 2 for n in numbers}
```

**Read:**

- [List Comprehensions — Programiz](https://www.programiz.com/python-programming/list-comprehension)
- [Dictionary Comprehensions — Programiz](https://www.programiz.com/python-programming/dictionary-comprehension)

Focus on basic comprehensions and filtering with `if`.

> **Exercise:**
> Rewrite this loop as a list comprehension:
>
> ```python
> result = []
> for n in range(10):
>     if n % 3 == 0:
>         result.append(n * 2)
> ```
>
> Then think: when might a regular `for` loop be easier to read than a comprehension?

## `enumerate()` and `zip()`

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

**Read:**

- [enumerate() — Programiz](https://www.programiz.com/python-programming/methods/built-in/enumerate)
- [zip() — Programiz](https://www.programiz.com/python-programming/methods/built-in/zip)

Focus on when each function is useful.

> **Exercise:**
> Given these two lists:
>
> ```python
> names = ["Bob", "Alexandra", "Sam"]
> scores = [72, 95, 88]
> ```
>
> Print each line as `1: Bob scored 72` (numbering from 1).
>
> Which of `enumerate()` and `zip()` did you need? Did you need both?

## Lambda Functions

A lambda is a small function written in one line.

```python
names = ["Bob", "Alexandra", "Sam"]

sorted_names = sorted(names, key=lambda name: len(name))
```

**Read:**

- [Lambda Functions — Programiz](https://www.programiz.com/python-programming/anonymous-function)

Focus on the syntax `lambda argument: expression` and using `lambda` with `sorted()`.

> **Exercise:**
> Write a regular function which does the same thing as `lambda name: len(name)`, and use it as the key for `sorted()`.
>
> Why might you choose a lambda here? Why might you choose a named function instead?

## Error Handling with `try` / `except`

`try` and `except` let your program handle expected errors instead of stopping.

```python
try:
    age = int(input("Enter your age: "))
except ValueError:
    print("Please enter a valid number.")
```

**Read:**

- [Exception Handling — Programiz](https://www.programiz.com/python-programming/exception-handling)

Focus on `try`, `except`, and catching specific exceptions such as `ValueError`.

> **Tip:** Catch specific exceptions (like `ValueError`) rather than every possible error. Catching everything can hide real bugs in your code.

> **Exercise:**
> Write a small program which keeps asking the user for their age until they enter a valid number.
>
> What happens if the user presses `Ctrl+C`? Is that a `ValueError`? Why does it matter that we only catch `ValueError`?