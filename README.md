# Python for AI Engineering

My beginner Python learning portfolio. I am building my Python foundation as a first step towards AI engineering and machine learning.

## Lesson 1: Variables and print()

Variables store information. The `print()` function displays information.

```python
name = "Charity"
age = 24
goal = "AI Engineer"

print("Hello, my name is", name)
print("I am", age, "years old")
print("My goal is to become an", goal)
```

## Lesson 2: Personal information

This exercise practises storing and displaying different pieces of information.

```python
name = "Charity"
state = "Rivers State"
age = 24
goal = "AI Engineer"

print("My name is", name)
print("I am from", state)
print("I am", age, "years old")
print("My career goal is", goal)
```

## Lesson 3: Python data types

Python has several basic data types:

- `str`: text (string)
- `int`: whole number (integer)
- `float`: decimal number
- `bool`: Boolean value (`True` or `False`)

```python
name = "Charity"
age = 24
height = 1.65
is_learning_ai = True

print(type(name))
print(type(age))
print(type(height))
print(type(is_learning_ai))
```

Expected output:

```text
<class 'str'>
<class 'int'>
<class 'float'>
<class 'bool'>
```

## Lesson 4: Basic arithmetic

Python can perform addition, subtraction, multiplication, and division.

```python
a = 20
b = 5

print(a + b)  # Addition: 25
print(a - b)  # Subtraction: 15
print(a * b)  # Multiplication: 100
print(a / b)  # Division: 4.0
```

## Lesson 5: Conditions (if, elif, else)

Conditions allow a Python program to make decisions. The `if` and `elif` keywords check conditions, while `else` runs when none of the earlier conditions are true.

The examples in this lesson check whether someone is an adult and evaluate an examination score.

[View the Lesson 5 Python code](Lesson5_conditions.py).

```python
age = 18

if age >= 18:
    print("You are an adult")
else:
    print("You are not an adult")

score = 45

if score >= 70:
    print("Excellent")
elif score >= 50:
    print("Pass")
else:
    print("Fail")
```

## Next practice: Getting input from a user

This is the next exercise to practise with Python's `input()` function.

```python
name = input("What is your name? ")
age = input("How old are you? ")

print("Hello", name)
print("You are", age, "years old")
```

## Learning progress

- [x] Variables and `print()`
- [x] Displaying personal information
- [x] Basic data types and `type()`
- [x] Basic arithmetic operators
- [x] Conditions using `if`, `elif`, and `else`
- [ ] Practise `input()` (next lesson)

More lessons and projects will be added as I learn.
