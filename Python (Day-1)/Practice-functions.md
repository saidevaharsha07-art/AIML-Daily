
# Python Functions, *args, **kwargs & Lambda Functions

## Exercise 1: Basic Functions – Calculator

**Problem:** Create a function named `calculator()` that accepts two numbers and an operator (`+`, `-`, `*`, `/`) and returns the calculated result.

**Input:**
```python
calculator(10, 5, "+")
calculator(10, 5, "*")
```

**Expected Output:**
```text
15
50
```

**Requirements:**
- Use function parameters.
- Handle all four arithmetic operations.
- Handle division by zero.

---

## Exercise 2: Variable-Length Arguments – *args

**Problem:** Create a function named `find_sum()` that accepts any number of positional arguments using `*args` and returns their sum.

**Input:**
```python
print(find_sum(10, 20, 30))
print(find_sum(5, 10, 15, 20, 25))
```

**Expected Output:**
```text
60
75
```

**Requirements:**
- Use `*args`.
- Do not limit the number of arguments.
- Return the sum.

---

## Exercise 3: Keyword Arguments – **kwargs

**Problem:** Create a function named `student_details()` that accepts student information using `**kwargs` and displays every key-value pair.

**Input:**
```python
student_details(
    name="Harsha",
    branch="CSE",
    age=21,
    college="SNIST"
)
```

**Expected Output:**
```text
name: Harsha
branch: CSE
age: 21
college: SNIST
```

**Requirements:**
- Use `**kwargs`.
- Accept any number of keyword arguments.
- Iterate through the dictionary of arguments.

---

## Exercise 4: Lambda Functions – Sorting

**Problem:** Given a list of tuples containing student names and marks, sort the students based on marks using a lambda function.

**Input:**
```python
students = [
    ("Harsha", 85),
    ("Deekshith", 92),
    ("Sai", 78),
    ("Kiran", 88)
]
```

**Expected Output:**
```text
[
    ('Sai', 78),
    ('Harsha', 85),
    ('Kiran', 88),
    ('Deekshith', 92)
]
```

**Requirements:**
- Use `lambda`.
- Use the `sorted()` function.
- Sort in ascending order of marks.

---

## Exercise 5: Combined Challenge – Functions + *args + **kwargs + Lambda

**Problem:** Create a function named `analyze_numbers()` that accepts multiple numbers using `*args` and additional settings using `**kwargs`.

The function should:
1. Calculate the sum.
2. Calculate the average.
3. Find the maximum and minimum.
4. Sort the numbers using a lambda function.
5. Display the results based on the requested settings.

**Input:**
```python
analyze_numbers(
    10, 20, 30, 40, 50,
    show_sum=True,
    show_average=True,
    show_sorted=True
)
```

**Expected Output:**
```text
Sum: 150
Average: 30.0
Sorted: [10, 20, 30, 40, 50]
```

**Requirements:**
- Use `*args` for numbers.
- Use `**kwargs` for settings.
- Use a lambda function for sorting.
- Handle empty input safely.

---

## Concepts Practiced

| Exercise | Concept |
|---|---|
| 1 | Functions and return values |
| 2 | Variable positional arguments |
| 3 | Variable keyword arguments |
| 4 | Lambda and sorted() |
| 5 | Combining all concepts |

## Challenge Rules

- Solve all five exercises independently.
- Avoid unnecessary global variables.
- Use meaningful function names.
- Test with different inputs.
- Handle edge cases wherever necessary.

**Next Topic:** Python Modules, Packages and Exception Handling.
