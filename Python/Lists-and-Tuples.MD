# Python Notes: Lists & Tuples

**Topics:** Indexing, Slicing, Sorting, Methods, Operations, Practical Programs, Interview Questions  
**Level:** Beginner to Intermediate

---

# 1. LISTS IN PYTHON

## 1.1 What is a List?

A List is an ordered, mutable collection of elements in Python.

### Characteristics
- Ordered: Maintains insertion order.
- Mutable: Elements can be modified.
- Allows duplicate elements.
- Supports different data types.
- Supports indexing and slicing.
- Created using square brackets `[]`.

### Syntax

```python
list_name = [element1, element2, element3]
```

### Example

```python
numbers = [10, 20, 30, 40, 50]

names = ["Harsha", "Rahul", "Sai"]

mixed = [10, "Python", 3.14, True]

print(numbers)
print(names)
print(mixed)
```

**Output:**

```text
[10, 20, 30, 40, 50]
['Harsha', 'Rahul', 'Sai']
[10, 'Python', 3.14, True]
```

## 1.2 Creating Lists

### 1. Empty List

```python
a = []
print(a)
```

### 2. List with Elements

```python
a = [10, 20, 30]
print(a)
```

### 3. Using list() Constructor

```python
a = list((10, 20, 30))
print(a)
```

### 4. Using range()

```python
a = list(range(1, 6))
print(a)
```

Output:

```text
[1, 2, 3, 4, 5]
```

### 5. Nested List

A list inside another list is called a nested list.

```python
a = [[10, 20], [30, 40], [50, 60]]

print(a)
```

Output:

```text
[[10, 20], [30, 40], [50, 60]]
```

---

# 2. LIST INDEXING

Indexing is used to access individual elements from a list.

Python supports two types of indexing:

1. Positive Indexing
2. Negative Indexing

## 2.1 Positive Indexing

Positive indexing starts from `0` (left to right).

Example:

```python
a = [10, 20, 30, 40, 50]

print(a[0])
print(a[1])
print(a[2])
print(a[3])
print(a[4])
```

Output:

```text
10
20
30
40
50
```

Index representation:

```text
Elements:  10   20   30   40   50
Index:      0    1    2    3    4
```

## 2.2 Negative Indexing

Negative indexing starts from `-1` (right to left).

Example:

```python
a = [10, 20, 30, 40, 50]

print(a[-1])
print(a[-2])
print(a[-3])
print(a[-4])
print(a[-5])
```

Output:

```text
50
40
30
20
10
```

Index representation:

```text
Elements:  10   20   30   40   50
Index:    -5   -4   -3   -2   -1
```

## 2.3 Accessing Nested List Elements

```python
a = [[10, 20], [30, 40], [50, 60]]

print(a[0])
print(a[1][0])
print(a[2][1])
```

Output:

```text
[10, 20]
30
60
```

Explanation:

- `a[0]` -> First inner list.
- `a[1][0]` -> First element of second inner list.
- `a[2][1]` -> Second element of third inner list.

## 2.4 Index Out of Range

Accessing an index that doesn't exist produces an `IndexError`.

```python
a = [10, 20, 30]

print(a[5])
```

Output:

```text
IndexError: list index out of range
```

---

# 3. LIST SLICING

Slicing is used to extract a portion of a list.

### Syntax

```python
list_name[start : stop : step]
```

| Parameter | Description |
|---|---|
| start | Starting index (included) |
| stop | Ending index (excluded) |
| step | Increment or decrement |

Example:

```python
a = [10, 20, 30, 40, 50, 60]

print(a[1:4])
```

Output:

```text
[20, 30, 40]
```

Explanation:

- Starting index = 1
- Ending index = 4 (excluded)
- Elements from index 1 to 3 are returned.

## 3.1 Different Slicing Operations

Consider:

```python
a = [10, 20, 30, 40, 50, 60]
```

| Expression | Output | Explanation |
|---|---|---|
| `a[1:4]` | `[20,30,40]` | Index 1 to 3 |
| `a[:3]` | `[10,20,30]` | Beginning to index 2 |
| `a[2:]` | `[30,40,50,60]` | Index 2 to end |
| `a[:]` | Entire list | Shallow copy |
| `a[::2]` | `[10,30,50]` | Every second element |
| `a[::3]` | `[10,40]` | Every third element |
| `a[1::2]` | `[20,40,60]` | Alternate elements |
| `a[-3:]` | `[40,50,60]` | Last three elements |
| `a[:-2]` | `[10,20,30,40]` | Excludes last two |

## 3.2 Reverse a List Using Slicing

We can reverse a list using a negative step.

```python
a = [10, 20, 30, 40, 50]

print(a[::-1])
```

Output:

```text
[50, 40, 30, 20, 10]
```

Explanation:

- Start is omitted.
- Stop is omitted.
- Step is `-1`.
- Elements are accessed from right to left.

## 3.3 Slicing with Negative Index

```python
a = [10, 20, 30, 40, 50, 60]

print(a[-5:-1])
```

Output:

```text
[20, 30, 40, 50]
```

## 3.4 Modifying List Using Slicing

Lists are mutable, so slicing can also modify multiple elements.

```python
a = [10, 20, 30, 40, 50]

a[1:3] = [100, 200]

print(a)
```

Output:

```text
[10, 100, 200, 40, 50]
```

---

# 4. MODIFYING LISTS

Lists are mutable, meaning we can change their elements after creation.

## 4.1 Changing an Element

```python
a = [10, 20, 30, 40]

a[1] = 200

print(a)
```

Output:

```text
[10, 200, 30, 40]
```

## 4.2 Changing Multiple Elements

```python
a = [10, 20, 30, 40]

a[1:3] = [100, 200]

print(a)
```

Output:

```text
[10, 100, 200, 40]
```

## 4.3 Deleting an Element Using del

```python
a = [10, 20, 30, 40]

del a[1]

print(a)
```

Output:

```text
[10, 30, 40]
```

## 4.4 Deleting Multiple Elements

```python
a = [10, 20, 30, 40, 50]

del a[1:4]

print(a)
```

Output:

```text
[10, 50]
```

---

# 5. LIST METHODS

Python provides built-in methods to perform different operations on lists.

There are 11 commonly used list methods.

## 5.1 append()

Adds a single element at the end of the list.

### Syntax

```python
list.append(element)
```

Example:

```python
a = [10, 20, 30]

a.append(40)

print(a)
```

Output:

```text
[10, 20, 30, 40]
```

Important: `append()` adds the entire supplied object as one element.

```python
a = [10, 20]

a.append([30, 40])

print(a)
```

Output:

```text
[10, 20, [30, 40]]
```

## 5.2 extend()

Adds multiple elements from an iterable to the end of a list.

### Syntax

```python
list.extend(iterable)
```

Example:

```python
a = [10, 20]

a.extend([30, 40])

print(a)
```

Output:

```text
[10, 20, 30, 40]
```

## 5.3 insert()

Inserts an element at a specified position.

### Syntax

```python
list.insert(index, element)
```

Example:

```python
a = [10, 20, 40]

a.insert(2, 30)

print(a)
```

Output:

```text
[10, 20, 30, 40]
```

## 5.4 remove()

Removes the first occurrence of a specified element.

### Syntax

```python
list.remove(element)
```

Example:

```python
a = [10, 20, 30, 20]

a.remove(20)

print(a)
```

Output:

```text
[10, 30, 20]
```

Important: If the element doesn't exist, Python raises `ValueError`.

## 5.5 pop()

Removes and returns an element from a list.

### Syntax

```python
list.pop(index)
```

Example 1: Remove last element.

```python
a = [10, 20, 30, 40]

x = a.pop()

print(x)
print(a)
```

Output:

```text
40
[10, 20, 30]
```

Example 2: Remove element at a particular index.

```python
a = [10, 20, 30, 40]

x = a.pop(1)

print(x)
print(a)
```

Output:

```text
20
[10, 30, 40]
```

## 5.6 clear()

Removes all elements from the list.

```python
a = [10, 20, 30]

a.clear()

print(a)
```

Output:

```text
[]
```

## 5.7 index()

Returns the index of the first occurrence of an element.

```python
a = [10, 20, 30, 20]

print(a.index(20))
```

Output:

```text
1
```

## 5.8 count()

Returns the number of occurrences of an element.

```python
a = [10, 20, 20, 30, 20]

print(a.count(20))
```

Output:

```text
3
```

## 5.9 sort()

Sorts the original list in ascending order by default.

```python
a = [50, 10, 40, 20, 30]

a.sort()

print(a)
```

Output:

```text
[10, 20, 30, 40, 50]
```

Descending order:

```python
a = [50, 10, 40, 20, 30]

a.sort(reverse=True)

print(a)
```

Output:

```text
[50, 40, 30, 20, 10]
```

## 5.10 reverse()

Reverses the order of elements in the original list.

```python
a = [10, 20, 30, 40]

a.reverse()

print(a)
```

Output:

```text
[40, 30, 20, 10]
```

Important: `reverse()` does not sort the elements. It only reverses their current order.

## 5.11 copy()

Creates a shallow copy of a list.

```python
a = [10, 20, 30]

b = a.copy()

b.append(40)

print(a)
print(b)
```

Output:

```text
[10, 20, 30]
[10, 20, 30, 40]
```

## 5.12 Summary of List Methods

| Method | Purpose |
|---|---|
| `append(x)` | Adds one element at the end |
| `extend(iterable)` | Adds multiple elements |
| `insert(i,x)` | Inserts at an index |
| `remove(x)` | Removes first matching element |
| `pop(i)` | Removes and returns an element |
| `clear()` | Removes all elements |
| `index(x)` | Returns first matching index |
| `count(x)` | Counts occurrences |
| `sort()` | Sorts the original list |
| `reverse()` | Reverses original order |
| `copy()` | Creates a shallow copy |

---

# 6. SORTING LISTS

Sorting means arranging elements in a particular order.

Python provides two main ways:

1. `sort()` method
2. `sorted()` function

## 6.1 sort() Method

Sorts the original list.

```python
a = [5, 2, 8, 1, 9]

a.sort()

print(a)
```

Output:

```text
[1, 2, 5, 8, 9]
```

## 6.2 Descending Order

```python
a = [5, 2, 8, 1, 9]

a.sort(reverse=True)

print(a)
```

Output:

```text
[9, 8, 5, 2, 1]
```

## 6.3 sorted() Function

Returns a new sorted list without changing the original list.

```python
a = [5, 2, 8, 1, 9]

b = sorted(a)

print(a)
print(b)
```

Output:

```text
[5, 2, 8, 1, 9]
[1, 2, 5, 8, 9]
```

## 6.4 Sorting Strings

```python
a = ["banana", "apple", "cherry", "mango"]

a.sort()

print(a)
```

Output:

```text
['apple', 'banana', 'cherry', 'mango']
```

## 6.5 Sorting Based on Length

Using the `key` parameter:

```python
a = ["Python", "Java", "C", "JavaScript"]

a.sort(key=len)

print(a)
```

Output:

```text
['C', 'Java', 'Python', 'JavaScript']
```

## 6.6 Sorting in Descending Order Using sorted()

```python
a = [10, 50, 20, 40, 30]

b = sorted(a, reverse=True)

print(b)
```

Output:

```text
[50, 40, 30, 20, 10]
```

## 6.7 Difference Between sort() and sorted()

| sort() | sorted() |
|---|---|
| List method | Built-in function |
| Modifies original list | Does not modify original list |
| Returns `None` | Returns a new sorted list |
| Works on lists | Works on any iterable |

### Important Interview Question

Why does this print `None`?

```python
a = [3, 1, 2]

print(a.sort())
```

Output:

```text
None
```

Because `sort()` modifies the original list and returns `None`.

Correct approach:

```python
a = [3, 1, 2]

a.sort()

print(a)
```

---

# 7. LIST OPERATORS

Python supports different operators on lists.

## 7.1 Concatenation (+)

Combines two lists.

```python
a = [10, 20]
b = [30, 40]

c = a + b

print(c)
```

Output:

```text
[10, 20, 30, 40]
```

## 7.2 Repetition (*)

Repeats list elements.

```python
a = [10, 20]

print(a * 3)
```

Output:

```text
[10, 20, 10, 20, 10, 20]
```

## 7.3 Membership (in)

Checks whether an element exists.

```python
a = [10, 20, 30]

print(20 in a)
print(50 in a)
```

Output:

```text
True
False
```

## 7.4 Not in

```python
a = [10, 20, 30]

print(50 not in a)
```

Output:

```text
True
```

## 7.5 Length

Returns the number of elements.

```python
a = [10, 20, 30, 40]

print(len(a))
```

Output:

```text
4
```

---

# 8. ITERATING THROUGH LISTS

Iteration means accessing elements one by one.

## 8.1 Using for Loop

```python
a = [10, 20, 30, 40]

for i in a:
    print(i)
```

Output:

```text
10
20
30
40
```

## 8.2 Using Index

```python
a = [10, 20, 30, 40]

for i in range(len(a)):
    print(a[i])
```

## 8.3 Using while Loop

```python
a = [10, 20, 30, 40]

i = 0

while i < len(a):
    print(a[i])
    i += 1
```

## 8.4 Using enumerate()

Returns both index and element.

```python
a = ["Python", "Java", "C"]

for index, value in enumerate(a):
    print(index, value)
```

Output:

```text
0 Python
1 Java
2 C
```

---

# 9. LIST COMPREHENSION

List comprehension provides a shorter way to create lists.

### Syntax

```python
new_list = [expression for item in iterable]
```

## 9.1 Basic Example

```python
a = [i for i in range(1, 6)]

print(a)
```

Output:

```text
[1, 2, 3, 4, 5]
```

## 9.2 Squares of Numbers

```python
a = [i*i for i in range(1, 6)]

print(a)
```

Output:

```text
[1, 4, 9, 16, 25]
```

## 9.3 Even Numbers

```python
a = [i for i in range(1, 11) if i % 2 == 0]

print(a)
```

Output:

```text
[2, 4, 6, 8, 10]
```

## 9.4 Odd Numbers

```python
a = [i for i in range(1, 11) if i % 2 != 0]

print(a)
```

Output:

```text
[1, 3, 5, 7, 9]
```

---

# 10. TUPLES IN PYTHON

## 10.1 What is a Tuple?

A Tuple is an ordered, immutable collection of elements in Python.

### Characteristics

- Ordered: Maintains insertion order.
- Immutable: Cannot modify elements after creation.
- Allows duplicate elements.
- Supports different data types.
- Supports indexing and slicing.
- Created using parentheses `()`.

### Syntax

```python
tuple_name = (element1, element2, element3)
```

Example:

```python
a = (10, 20, 30, 40)

print(a)
print(type(a))
```

Output:

```text
(10, 20, 30, 40)
<class 'tuple'>
```

## 10.2 Creating Tuples

### 1. Empty Tuple

```python
a = ()
print(a)
```

### 2. Tuple with Elements

```python
a = (10, 20, 30)
print(a)
```

### 3. Tuple with Different Data Types

```python
a = (10, "Python", 3.14, True)

print(a)
```

### 4. Using tuple() Constructor

```python
a = tuple([10, 20, 30])

print(a)
```

Output:

```text
(10, 20, 30)
```

### 5. Single Element Tuple

This is a very important concept.

```python
a = (10,)

print(type(a))
```

Output:

```text
<class 'tuple'>
```

Without the comma:

```python
a = (10)

print(type(a))
```

Output:

```text
<class 'int'>
```

Remember: A single-element tuple requires a comma.

---

# 11. TUPLE INDEXING

Tuple indexing works exactly like list indexing.

## 11.1 Positive Indexing

```python
a = (10, 20, 30, 40, 50)

print(a[0])
print(a[2])
print(a[4])
```

Output:

```text
10
30
50
```

## 11.2 Negative Indexing

```python
a = (10, 20, 30, 40, 50)

print(a[-1])
print(a[-2])
print(a[-3])
```

Output:

```text
50
40
30
```

## 11.3 Nested Tuple Indexing

```python
a = ((10, 20), (30, 40), (50, 60))

print(a[0])
print(a[1][0])
print(a[2][1])
```

Output:

```text
(10, 20)
30
60
```

---

# 12. TUPLE SLICING

Tuple slicing follows the same syntax as list slicing.

### Syntax

```python
tuple_name[start : stop : step]
```

Example:

```python
a = (10, 20, 30, 40, 50, 60)

print(a[1:4])
```

Output:

```text
(20, 30, 40)
```

## 12.1 Different Slicing Operations

| Expression | Output |
|---|---|
| `a[1:4]` | `(20,30,40)` |
| `a[:3]` | `(10,20,30)` |
| `a[2:]` | `(30,40,50,60)` |
| `a[:]` | Entire tuple |
| `a[::2]` | `(10,30,50)` |
| `a[::-1]` | `(60,50,40,30,20,10)` |
| `a[-3:]` | `(40,50,60)` |
| `a[:-2]` | `(10,20,30,40)` |

Example:

```python
a = (10, 20, 30, 40, 50)

print(a[::-1])
```

Output:

```text
(50, 40, 30, 20, 10)
```

---

# 13. TUPLE METHODS

Tuples have only two built-in methods.

## 13.1 count()

Returns the number of occurrences of a specified element.

```python
a = (10, 20, 20, 30, 20, 40)

print(a.count(20))
```

Output:

```text
3
```

## 13.2 index()

Returns the index of the first occurrence of an element.

```python
a = (10, 20, 30, 20, 40)

print(a.index(20))
```

Output:

```text
1
```

## 13.3 Tuple Method Summary

| Method | Description |
|---|---|
| `count(x)` | Counts occurrences of an element |
| `index(x)` | Returns the first matching index |

### Why does a tuple have fewer methods than a list?

Because tuples are immutable. Therefore, they do not support methods that modify elements, such as `append()`, `remove()`, `insert()` or `sort()`.

---

# 14. SORTING TUPLES

Tuples cannot be sorted directly using the `sort()` method because they are immutable.

However, we can use the `sorted()` function.

## 14.1 Ascending Order

```python
a = (50, 10, 40, 20, 30)

b = sorted(a)

print(b)
```

Output:

```text
[10, 20, 30, 40, 50]
```

Notice: `sorted()` returns a list, not a tuple.

## 14.2 Descending Order

```python
a = (50, 10, 40, 20, 30)

b = sorted(a, reverse=True)

print(b)
```

Output:

```text
[50, 40, 30, 20, 10]
```

## 14.3 Convert Sorted Result into Tuple

```python
a = (50, 10, 40, 20, 30)

b = tuple(sorted(a))

print(b)
```

Output:

```text
(10, 20, 30, 40, 50)
```

---

# 15. TUPLE OPERATIONS

## 15.1 Concatenation

Combines two tuples.

```python
a = (10, 20)
b = (30, 40)

c = a + b

print(c)
```

Output:

```text
(10, 20, 30, 40)
```

## 15.2 Repetition

```python
a = (10, 20)

print(a * 3)
```

Output:

```text
(10, 20, 10, 20, 10, 20)
```

## 15.3 Membership

```python
a = (10, 20, 30)

print(20 in a)
print(50 in a)
```

Output:

```text
True
False
```

## 15.4 Length

```python
a = (10, 20, 30, 40)

print(len(a))
```

Output:

```text
4
```

## 15.5 Iterating Through Tuples

```python
a = (10, 20, 30, 40)

for i in a:
    print(i)
```

---

# 16. TUPLE IMMUTABILITY

Immutability means that the elements of a tuple cannot be changed after creation.

Example:

```python
a = (10, 20, 30)

a[1] = 200

print(a)
```

Output:

```text
TypeError: 'tuple' object does not support item assignment
```

## 16.1 How to Modify a Tuple?

Although tuples cannot be modified directly, we can convert them into lists, make changes, and convert them back.

```python
a = (10, 20, 30)

b = list(a)

b[1] = 200

a = tuple(b)

print(a)
```

Output:

```text
(10, 200, 30)
```

## 16.2 Adding Elements to a Tuple

```python
a = (10, 20, 30)

a = a + (40,)

print(a)
```

Output:

```text
(10, 20, 30, 40)
```

This creates a new tuple; it does not modify the original tuple.

---

# 17. PACKING AND UNPACKING TUPLES

## 17.1 Tuple Packing

Assigning multiple values to a single tuple variable is called packing.

```python
a = 10, 20, 30

print(a)
print(type(a))
```

Output:

```text
(10, 20, 30)
<class 'tuple'>
```

## 17.2 Tuple Unpacking

Assigning tuple elements to multiple variables is called unpacking.

```python
a = (10, 20, 30)

x, y, z = a

print(x)
print(y)
print(z)
```

Output:

```text
10
20
30
```

## 17.3 Extended Unpacking

Using `*` to collect remaining elements.

```python
a = (10, 20, 30, 40, 50)

x, *y, z = a

print(x)
print(y)
print(z)
```

Output:

```text
10
[20, 30, 40]
50
```

---

# 18. LIST VS TUPLE

This is one of the most important interview topics.

| Feature | List | Tuple |
|---|---|---|
| Definition | Ordered collection | Ordered collection |
| Syntax | `[]` | `()` |
| Mutability | Mutable | Immutable |
| Duplicates | Allowed | Allowed |
| Indexing | Supported | Supported |
| Slicing | Supported | Supported |
| Sorting | `sort()` and `sorted()` | `sorted()` |
| Methods | 11 common methods | 2 methods |
| Memory | Generally more | Generally less |
| Modification | Possible | Not possible |
| Use case | Frequently changing data | Fixed data |

### Example

```python
# List
a = [10, 20, 30]

a[0] = 100

print(a)

# Tuple
b = (10, 20, 30)

# b[0] = 100  # TypeError
```

### When should we use Lists?

- When data needs frequent modifications.
- When adding or removing elements.
- When sorting and rearranging data.

### When should we use Tuples?

- When data should remain fixed.
- When representing coordinates or fixed records.
- When immutable sequences are required.
- When a hashable sequence is needed, provided all tuple elements are hashable.

---

# 19. IMPORTANT BUILT-IN FUNCTIONS FOR LISTS AND TUPLES

These functions work with both lists and tuples.

| Function | Purpose | Example |
|---|---|---|
| `len()` | Returns number of elements | `len(a)` |
| `max()` | Returns maximum element | `max(a)` |
| `min()` | Returns minimum element | `min(a)` |
| `sum()` | Returns sum of elements | `sum(a)` |
| `sorted()` | Returns sorted list | `sorted(a)` |
| `any()` | True if at least one element is truthy | `any(a)` |
| `all()` | True if all elements are truthy | `all(a)` |
| `enumerate()` | Returns index and value | `enumerate(a)` |
| `reversed()` | Returns reverse iterator | `reversed(a)` |
| `list()` | Converts iterable into list | `list(a)` |
| `tuple()` | Converts iterable into tuple | `tuple(a)` |

Example:

```python
a = [10, 20, 30, 40]

print(len(a))
print(max(a))
print(min(a))
print(sum(a))
print(any(a))
print(all(a))
```

Output:

```text
4
40
10
100
True
True
```

---

# 20. IMPORTANT DIFFERENCES AND TRICKY CONCEPTS

These are commonly asked in Python interviews and coding tests.

## 20.1 append() vs extend()

```python
a = [10, 20]

a.append([30, 40])

print(a)
```

Output:

```text
[10, 20, [30, 40]]
```

Using extend:

```python
a = [10, 20]

a.extend([30, 40])

print(a)
```

Output:

```text
[10, 20, 30, 40]
```

**Difference:** `append()` adds one object, whereas `extend()` adds elements from an iterable individually.

## 20.2 remove() vs pop()

| remove() | pop() |
|---|---|
| Removes by value | Removes by index |
| Returns `None` | Returns removed element |
| Removes first matching value | Removes last element by default |

## 20.3 reverse() vs [::-1]

```python
a = [10, 20, 30]

a.reverse()

print(a)
```

Output:

```text
[30, 20, 10]
```

Using slicing:

```python
a = [10, 20, 30]

b = a[::-1]

print(a)
print(b)
```

Output:

```text
[10, 20, 30]
[30, 20, 10]
```

Difference:

- `reverse()` modifies the original list.
- `[::-1]` creates a reversed copy.

## 20.4 Shallow Copy vs Assignment

```python
a = [10, 20, 30]

b = a

b[0] = 100

print(a)
print(b)
```

Output:

```text
[100, 20, 30]
[100, 20, 30]
```

Both variables refer to the same list.

Using copy:

```python
a = [10, 20, 30]

b = a.copy()

b[0] = 100

print(a)
print(b)
```

Output:

```text
[10, 20, 30]
[100, 20, 30]
```

Note: `copy()` is shallow. Nested mutable objects can still be shared.

## 20.5 Can a Tuple Contain a List?

Yes!

```python
a = (10, 20, [30, 40])

a[2].append(50)

print(a)
```

Output:

```text
(10, 20, [30, 40, 50])
```

Why?

The tuple itself is immutable, but it contains a mutable list. The list's contents can change without changing the tuple's references.

---

# 21. TIME COMPLEXITY OF LIST OPERATIONS

Important for Data Structures and Algorithms (DSA).

| Operation | Time Complexity |
|---|---|
| Access by index | O(1) |
| Update by index | O(1) |
| Append | O(1) amortized |
| Pop last element | O(1) |
| Insert at beginning | O(n) |
| Remove from beginning | O(n) |
| Search element | O(n) |
| Membership (`in`) | O(n) |
| Sort | O(n log n) |
| Reverse | O(n) |
| Copy | O(n) |
| Slicing | O(k), where k is result size |

Tuple indexing is also O(1), and searching a tuple is O(n).

---

# 22. PRACTICAL PYTHON PROGRAMS

These programs help you apply Lists and Tuples in coding interviews.

## Program 1: Find the Largest Element

```python
a = [10, 50, 20, 80, 30]

largest = max(a)

print("Largest:", largest)
```

Output:

```text
Largest: 80
```

## Program 2: Find the Second Largest Element

```python
a = [10, 50, 20, 80, 30]

b = sorted(set(a))

print(b[-2])
```

Output:

```text
50
```

This finds the second-largest distinct value.

## Program 3: Reverse a List

```python
a = [10, 20, 30, 40, 50]

print(a[::-1])
```

## Program 4: Remove Duplicates

```python
a = [10, 20, 10, 30, 20, 40]

b = list(dict.fromkeys(a))

print(b)
```

Output:

```text
[10, 20, 30, 40]
```

This preserves the original order.

## Program 5: Count Even and Odd Numbers

```python
a = [10, 15, 20, 25, 30, 35]

even = 0
odd = 0

for i in a:
    if i % 2 == 0:
        even += 1
    else:
        odd += 1

print("Even:", even)
print("Odd:", odd)
```

Output:

```text
Even: 3
Odd: 3
```

## Program 6: Find Common Elements

```python
a = [10, 20, 30, 40]
b = [30, 40, 50, 60]

c = [i for i in a if i in b]

print(c)
```

Output:

```text
[30, 40]
```

## Program 7: Swap Two Elements

```python
a = [10, 20, 30, 40]

a[0], a[3] = a[3], a[0]

print(a)
```

Output:

```text
[40, 20, 30, 10]
```

## Program 8: Convert List into Tuple

```python
a = [10, 20, 30, 40]

b = tuple(a)

print(b)
```

Output:

```text
(10, 20, 30, 40)
```

## Program 9: Find the Frequency of Elements

```python
a = [10, 20, 10, 30, 20, 10]

for i in set(a):
    print(i, ":", a.count(i))
```

Output (order may vary):

```text
10 : 3
20 : 2
30 : 1
```

## Program 10: Rotate a List by One Position to the Right

```python
a = [10, 20, 30, 40, 50]

a = [a[-1]] + a[:-1]

print(a)
```

Output:

```text
[50, 10, 20, 30, 40]
```

---

# 23. INTERVIEW QUESTIONS AND ANSWERS

### 1. What is a List in Python?

A list is an ordered and mutable collection that can store multiple elements, including duplicates and different data types.

### 2. What is a Tuple?

A tuple is an ordered and immutable collection of elements.

### 3. What is the difference between List and Tuple?

A list is mutable and uses square brackets, whereas a tuple is immutable and generally uses parentheses.

### 4. Can a List contain duplicate elements?

Yes, lists allow duplicate elements.

### 5. Can a Tuple contain duplicate elements?

Yes, tuples also allow duplicate elements.

### 6. What is Negative Indexing?

Negative indexing accesses elements from right to left, starting from `-1`.

### 7. What is Slicing?

Slicing extracts a portion of a sequence using start, stop and step values.

### 8. What is the difference between append() and extend()?

`append()` adds one object to a list, while `extend()` adds elements from an iterable.

### 9. What is the difference between remove() and pop()?

`remove()` deletes an element by value, whereas `pop()` deletes and returns an element by index.

### 10. Can we modify a tuple?

No, tuples are immutable. However, we can create a new tuple after converting it into a list or using concatenation.

### 11. How many built-in methods does a tuple have?

Two: `count()` and `index()`.

### 12. What is the difference between sort() and sorted()?

`sort()` modifies the original list, while `sorted()` returns a new sorted list.

### 13. Can we sort a tuple?

Yes, using `sorted()`, but the result will be a list unless converted back into a tuple.

### 14. How do you reverse a list?

Using `reverse()` or slicing `[::-1]`.

### 15. Can a tuple contain a list?

Yes. The tuple cannot be modified, but its contained mutable list can be modified.

### 16. What is tuple packing?

Combining multiple values into a single tuple.

### 17. What is tuple unpacking?

Assigning tuple elements to separate variables.

### 18. What is the difference between `a = (10)` and `a = (10,)`?

`(10)` is an integer, whereas `(10,)` is a single-element tuple.

---

# 24. QUICK REVISION SHEET

## LISTS

```python
a = [10, 20, 30, 40, 50]

a[0]       # 10
a[-1]      # 50
a[1:4]     # [20, 30, 40]
a[::-1]    # [50, 40, 30, 20, 10]

a.append(60)
a.extend([70, 80])
a.insert(1, 15)
a.remove(20)
a.pop()
a.index(30)
a.count(10)
a.sort()
a.reverse()
a.copy()
a.clear()
```

## TUPLES

```python
a = (10, 20, 30, 40, 50)

a[0]       # 10
a[-1]      # 50
a[1:4]     # (20, 30, 40)
a[::-1]    # (50, 40, 30, 20, 10)

a.count(20)
a.index(30)

sorted(a)
tuple(sorted(a))
list(a)
```

## IMPORTANT POINTS

- List = Mutable.
- Tuple = Immutable.
- List = `[]`.
- Tuple = `()`.
- List = 11 commonly used methods.
- Tuple = 2 methods.
- Positive indexing starts at 0.
- Negative indexing starts at -1.
- Slicing excludes the ending index.
- `sort()` modifies the list.
- `sorted()` returns a new list.
- `[::-1]` reverses a sequence.

---

# 25. PRACTICE QUESTIONS

## Beginner Level

1. Create a list containing 10 numbers.
2. Print the first and last elements.
3. Print all elements using a for loop.
4. Find the length of a list.
5. Find the sum of all elements.
6. Find the maximum and minimum elements.
7. Reverse a list.
8. Sort a list in ascending order.
9. Sort a list in descending order.
10. Count the occurrences of a given element.

## Intermediate Level

11. Find the second-largest distinct element.
12. Remove duplicate elements from a list.
13. Separate even and odd numbers.
14. Find common elements between two lists.
15. Rotate a list to the right by one position.
16. Rotate a list to the left by one position.
17. Swap the first and last elements.
18. Find the frequency of every element.
19. Merge two sorted lists.
20. Find missing numbers in a sequence.

## Tuple Practice

21. Create a tuple containing 10 elements.
22. Access elements using positive and negative indexing.
23. Reverse a tuple using slicing.
24. Count the occurrence of an element.
25. Find the index of an element.
26. Convert a tuple into a list and modify it.
27. Convert a list into a tuple.
28. Perform tuple packing and unpacking.
29. Sort a tuple in ascending order.
30. Find the second-largest element in a tuple.

---

# END OF LISTS & TUPLES NOTES

**Next Topic:** Strings and String Methods

**Learning Strategy:**
1. Understand every concept.
2. Type every code example yourself.
3. Predict outputs before executing programs.
4. Solve the practice questions independently.
5. Revise interview questions.
6. Move to the next Python topic only after completing the exercises.