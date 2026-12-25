
# Dictionaries & Sets in Python

## 1. Dictionaries

A dictionary is a built-in Python data structure that stores elements in **key-value pairs**.

### Features
- Stores data in key-value pairs.
- Keys must be unique.
- Values can be of any data type.
- Dictionaries are mutable.
- Average lookup, insertion and deletion time complexity is O(1).

### Creating a Dictionary

```python
student = {
    "name": "Harsha",
    "age": 21,
    "branch": "CSE",
    "cgpa": 8.5
}

print(student)
print(student["name"])
print(student.get("age"))
```

### Adding, Updating and Deleting Elements

```python
student["city"] = "Hyderabad"  # Adding
student["age"] = 22            # Updating

del student["cgpa"]            # Deleting

print(student)
```

### Important Dictionary Methods

| Method | Description |
|---|---|
| keys() | Returns all keys |
| values() | Returns all values |
| items() | Returns key-value pairs |
| get() | Returns a value safely |
| pop() | Removes an element |
| update() | Updates dictionary |
| clear() | Removes all elements |

---

## 2. Key-Value Lookups

Dictionaries provide efficient access to values using their corresponding keys.

```python
marks = {
    "Python": 90,
    "Java": 85,
    "DBMS": 88
}

subject = "Python"

if subject in marks:
    print(marks[subject])
else:
    print("Subject not found")
```

**Output:**
```text
90
```

---

## 3. Frequency Counting Using Dictionaries

Frequency counting is one of the most common applications of dictionaries.

### Example 1: Count Number Frequency

```python
numbers = [1, 2, 2, 3, 1, 2, 4, 3, 1]

frequency = {}

for num in numbers:
    frequency[num] = frequency.get(num, 0) + 1

print(frequency)
```

**Output:**
```text
{1: 3, 2: 3, 3: 2, 4: 1}
```

### How It Works

1. `get(num, 0)` checks whether the number exists.
2. If it exists, its current count is returned.
3. Otherwise, the default value `0` is returned.
4. The count is incremented by 1.

### Example 2: Character Frequency

```python
text = "banana"

frequency = {}

for char in text:
    frequency[char] = frequency.get(char, 0) + 1

print(frequency)
```

**Output:**
```text
{'b': 1, 'a': 3, 'n': 2}
```

---

## 4. Sets

A set is a built-in Python data structure that stores **unique elements**.

### Features
- Does not allow duplicate elements.
- Unordered collection.
- Mutable data structure.
- Does not support indexing.
- Average membership lookup time complexity is O(1).

### Creating a Set

```python
numbers = {1, 2, 3, 2, 1}

print(numbers)
```

**Output:**
```text
{1, 2, 3}
```

### Adding and Removing Elements

```python
numbers = {10, 20, 30}

numbers.add(40)
numbers.remove(20)

print(numbers)
```

### Important Set Methods

| Method | Description |
|---|---|
| add() | Adds an element |
| remove() | Removes an element; raises KeyError if missing |
| discard() | Removes an element without error if missing |
| pop() | Removes and returns an arbitrary element |
| clear() | Removes all elements |

---

## 5. Set Operations

Consider two sets:

```python
A = {1, 2, 3, 4}
B = {3, 4, 5, 6}
```

### Union

Combines all unique elements from both sets.

```python
print(A | B)
```

Output:
```text
{1, 2, 3, 4, 5, 6}
```

### Intersection

Returns common elements from both sets.

```python
print(A & B)
```

Output:
```text
{3, 4}
```

### Difference

Returns elements present in A but not in B.

```python
print(A - B)
```

Output:
```text
{1, 2}
```

### Symmetric Difference

Returns elements present in either set, but not in both.

```python
print(A ^ B)
```

Output:
```text
{1, 2, 5, 6}
```

---

## 6. Dictionary vs Set

| Feature | Dictionary | Set |
|---|---|---|
| Stores | Key-value pairs | Unique elements |
| Duplicates | Keys cannot repeat | Elements cannot repeat |
| Access | Using keys | Membership checking |
| Indexing | No positional indexing | Not supported |
| Lookup | O(1) average | O(1) average |
| Syntax | `{key: value}` | `{value1, value2}` |

**Important:**
- `{}` creates an empty dictionary.
- `set()` creates an empty set.

---

## 7. Time Complexity

| Operation | Dictionary | Set |
|---|---|---|
| Insertion | O(1) Average | O(1) Average |
| Search | O(1) Average | O(1) Average |
| Deletion | O(1) Average | O(1) Average |
| Worst-case lookup | O(n) | O(n) |

---

## 8. Practice Problems

1. Count the frequency of each element in a list.
2. Find the first non-repeating character in a string.
3. Remove duplicates from a list using a set.
4. Find common elements between two lists.
5. Check whether two strings are anagrams.
6. Find the most frequent element in a list.
7. Find duplicate elements in an array.
8. Count the frequency of each word in a sentence.

---

## 9. Applications in AI/ML

- Dictionaries are used for feature mappings and label encoding.
- Dictionaries help store configuration parameters and structured data.
- Sets are useful for removing duplicate records.
- Sets help identify unique categories and values.
- Frequency counting is useful in text preprocessing and Natural Language Processing (NLP).

---

## Key Takeaways

- Dictionary = Key-value storage.
- Set = Unique elements.
- `get()` = Safe dictionary lookup.
- `set()` = Creates a set.
- `dict.get(key, 0) + 1` = Common frequency-counting pattern.
- Set operations = Union, Intersection, Difference and Symmetric Difference.

**Next Topic:** Functions, Lambda and Comprehensions.
