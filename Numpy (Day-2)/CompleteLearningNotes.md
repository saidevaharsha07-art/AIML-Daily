# NumPy – Complete Learning Notes

## From Python Fundamentals to Practical Data Science

**Course:** Sheryians AI School – NumPy: The Complete Course  
**Library:** NumPy  
**Language:** Python  
**Level:** Beginner to Intermediate  
**Goal:** Build strong theoretical and practical knowledge of NumPy for Data Science, Machine Learning, and AI.

---

# TABLE OF CONTENTS

1. Why Python Became the Language of Data Science
2. Python Modules and Packages
3. Why Data Science Uses Notebooks
4. Introduction to NumPy
5. Installing and Importing NumPy
6. Creating NumPy Arrays
7. Understanding Array Anatomy
8. Indexing and Slicing
9. Reshaping Arrays
10. Vectorization
11. Broadcasting
12. Aggregation Functions
13. Universal Functions (ufuncs)
14. NumPy Random Module
15. Understanding Tensors
16. Performance Comparison
17. Real-World Applications
18. Capstone Project – Student Performance Analysis System

---

# CHAPTER 01 – WHY PYTHON BECAME THE LANGUAGE OF DATA SCIENCE

## 1.1 What is Python?

Python is a high-level, general-purpose programming language.

It is widely used for:

- Web development
- Data Science
- Machine Learning
- Artificial Intelligence
- Automation
- Scientific Computing
- Data Analysis

Python is popular because of its simple syntax, readability, flexibility, and extensive ecosystem of libraries.

## 1.2 What is a Python Ecosystem?

An ecosystem is a collection of libraries, frameworks, packages, and tools that extend the capabilities of Python.

Python itself provides basic programming functionality. Additional libraries provide specialized features.

For example:

| Library      | Purpose                        |
| ------------ | ------------------------------ |
| NumPy        | Numerical computing and arrays |
| Pandas       | Data manipulation and analysis |
| Matplotlib   | Data visualization             |
| Scikit-learn | Traditional Machine Learning   |
| TensorFlow   | Deep Learning                  |
| PyTorch      | Deep Learning                  |

## 1.3 Understanding the Data Science Stack

The relationship between these technologies can be understood as:

```text
              ARTIFICIAL INTELLIGENCE
                         |
                 MACHINE LEARNING
                         |
          --------------------------------
          |              |               |
       NumPy           Pandas        Scikit-learn
          |              |               |
       Numerical     Data Analysis   ML Algorithms
          |
       Python
          |
       Computer
```

This is a conceptual relationship, not a strict dependency hierarchy. These libraries can also work independently or together.

## 1.4 Why Are Libraries Important?

Imagine building a machine learning algorithm without using any external library.

You would need to manually implement:

- Mathematical operations
- Matrix calculations
- Data processing
- Visualization
- Statistical functions

Libraries provide these functionalities so developers can focus on solving actual problems.

## 1.5 Common Mistake

Thinking that NumPy, Pandas, and Matplotlib are automatically included in core Python.

They are separate packages that generally need to be installed.

## 1.6 Practical Knowledge

As a Data Scientist, you should understand the purpose of each library rather than trying to memorize every function.

For example:

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
```

Each library has a different responsibility.

## 1.7 Quick Revision

- Python is a general-purpose programming language.
- NumPy is used for numerical computing.
- Pandas is used for data analysis.
- Matplotlib is used for visualization.
- Scikit-learn is used for Machine Learning.
- TensorFlow and PyTorch are used for Deep Learning.

**Key Takeaway:** Python became popular in Data Science because of its powerful open-source ecosystem.

---

# CHAPTER 02 – MODULES AND PACKAGES

## 2.1 What is a Module?

A module is a single Python file containing reusable code.

A Python file with a `.py` extension is generally considered a module.

Example:

Create a file named:

`math_utils.py`

```python
def add(a, b):
    return a + b


def subtract(a, b):
    return a - b
```

We can import this module into another Python file.

```python
import math_utils

print(math_utils.add(10, 20))
print(math_utils.subtract(20, 10))
```

### Output

```text
30
10
```

### Explanation

- `import math_utils` imports the module.
- `math_utils.add()` accesses the add function.
- `math_utils.subtract()` accesses the subtract function.

The module allows us to reuse code without copying it into every file.

## 2.2 What is a Package?

A package is a way of organizing related Python modules into a directory.

Example structure:

```text
mypackage/
│
├── __init__.py
├── math_utils.py
└── string_utils.py
```

Here:

- `mypackage` is the package.
- `math_utils.py` is a module.
- `string_utils.py` is another module.
- `__init__.py` traditionally marks the directory as a regular Python package. Modern Python also supports namespace packages without it.

## 2.3 Different Importing Methods

### Method 1: Import an Entire Module

```python
import math

print(math.sqrt(25))
```

Output:

```text
5.0
```

### Method 2: Import a Specific Function

```python
from math import sqrt

print(sqrt(36))
```

Output:

```text
6.0
```

### Method 3: Import a Module from a Package

```python
from mypackage import math_utils
```

### Method 4: Import a Specific Function from a Package

```python
from mypackage.math_utils import add

print(add(10, 20))
```

Output:

```text
30
```

## 2.4 What is an Alias?

An alias is an alternative name given to an imported module.

Example:

```python
import numpy as np
```

Here:

- `numpy` is the original package name.
- `np` is its alias.

Instead of writing:

```python
numpy.array([1, 2, 3])
```

We write:

```python
np.array([1, 2, 3])
```

The alias `np` is a widely accepted NumPy convention.

## 2.5 Practical Example

```python
import numpy as np

numbers = np.array([10, 20, 30, 40])

print(numbers)
print(np.mean(numbers))
```

Output:

```text
[10 20 30 40]
25.0
```

## 2.6 Module vs Package

| Module                       | Package                              |
| ---------------------------- | ------------------------------------ |
| Usually a single Python file | A directory organizing modules       |
| Contains reusable code       | Groups related modules               |
| Example: math_utils.py       | Example: numpy                       |
| Imported using import        | Imported using package import syntax |

## 2.7 Common Mistake

Confusing an alias with a different library.

```python
import numpy as np
```

`np` is not another library. It is simply the short name used for NumPy.

## 2.8 Quick Revision

- Module = Python file.
- Package = Organized collection of modules.
- `import` imports a module or package.
- `from` imports a specific object.
- `as` creates an alias.

**Key Takeaway:** Modules and packages make Python code reusable, maintainable, and organized.

---

# CHAPTER 03 – WHY DATA SCIENCE USES NOTEBOOKS

## 3.1 What is a Jupyter Notebook?

Jupyter Notebook is an interactive environment where we can write and execute Python code in separate cells.

Unlike a regular Python script, a notebook allows us to execute individual sections of code.

## 3.2 What is a Cell?

A cell is an individual block in a notebook.

Example:

**Cell 1**

```python
x = 10
y = 20
```

**Cell 2**

```python
print(x + y)
```

Output:

```text
30
```

We do not need to execute the entire program every time.

## 3.3 Why Do Data Scientists Use Notebooks?

Data analysis involves experimentation.

For example:

1. Load a dataset.
2. Inspect the dataset.
3. Check missing values.
4. Calculate averages.
5. Create visualizations.
6. Test different approaches.

Notebooks make this process easier because results remain visible alongside the code.

## 3.4 Popular Notebook Environments

| Environment      | Description                                 |
| ---------------- | ------------------------------------------- |
| Jupyter Notebook | Interactive notebook environment            |
| JupyterLab       | Advanced Jupyter interface                  |
| Google Colab     | Cloud-based notebook environment            |
| VS Code          | Supports Jupyter notebooks                  |
| Anaconda         | Python distribution with Data Science tools |

## 3.5 What is a Kernel?

A kernel is the running Python process that executes notebook cells and maintains variables in memory.

Example:

```python
name = "Harsha"
```

After executing this cell, the variable remains available to other cells in the same kernel.

```python
print(name)
```

Output:

```text
Harsha
```

## 3.6 Understanding the Cell Execution Problem

Suppose:

**Cell 1**

```python
x = 100
```

**Cell 2**

```python
print(x)
```

If Cell 2 runs first, Python produces:

```text
NameError: name 'x' is not defined
```

This happens because the variable has not been created in the current kernel.

## 3.7 Restart Kernel and Run All

Before submitting a notebook:

1. Restart the kernel.
2. Run all cells in order.
3. Check whether every cell executes successfully.

This confirms that the notebook does not depend on previously executed variables.

## 3.8 Common Mistake

Running cells in an unusual order and assuming the notebook is correct because the outputs are visible.

A notebook should work from a fresh kernel.

**Key Takeaway:** Jupyter notebooks make experimentation and data analysis easier through cell-based execution.

---

# CHAPTER 04 – INTRODUCTION TO NUMPY

## 4.1 What is NumPy?

NumPy stands for Numerical Python.

It is an open-source Python library used for numerical computing.

Its primary data structure is the multidimensional array called `ndarray`.

NumPy provides:

- Fast mathematical operations
- Multidimensional arrays
- Statistical calculations
- Matrix operations
- Broadcasting
- Random number generation
- Numerical functions

## 4.2 What is a Python List?

A Python list is a built-in data structure used to store multiple values.

Example:

```python
numbers = [10, 20, 30, 40]

print(numbers)
```

Output:

```text
[10, 20, 30, 40]
```

A list can contain different data types.

```python
data = [10, "Python", 3.5, True]

print(data)
```

Output:

```text
[10, 'Python', 3.5, True]
```

## 4.3 What is a NumPy Array?

A NumPy array stores elements in a structured, efficient format.

Example:

```python
import numpy as np

numbers = np.array([10, 20, 30, 40])

print(numbers)
```

Output:

```text
[10 20 30 40]
```

Unlike ordinary Python lists, NumPy arrays generally use a single data type for their elements.

## 4.4 Python List vs NumPy Array

| Feature                 | Python List                 | NumPy Array                              |
| ----------------------- | --------------------------- | ---------------------------------------- |
| Data types              | Can contain mixed types     | Usually homogeneous                      |
| Memory                  | Higher overhead             | More memory-efficient for numerical data |
| Computation             | Often requires loops        | Supports vectorized operations           |
| Dimensions              | Nested lists                | Native multidimensional arrays           |
| Mathematical operations | Limited elementwise support | Extensive numerical operations           |

## 4.5 Why Are NumPy Arrays Faster?

Python lists store references to Python objects.

NumPy arrays generally store homogeneous numerical values in a compact memory buffer.

This makes it possible to perform numerical operations efficiently using optimized low-level implementations.

Example:

### Python List

```python
numbers = [1, 2, 3, 4, 5]

result = []

for num in numbers:
    result.append(num * 2)

print(result)
```

Output:

```text
[2, 4, 6, 8, 10]
```

### NumPy Array

```python
import numpy as np

numbers = np.array([1, 2, 3, 4, 5])

result = numbers * 2

print(result)
```

Output:

```text
[ 2  4  6  8 10]
```

The NumPy version applies multiplication element by element without writing an explicit Python loop.

## 4.6 Understanding Homogeneous Data

Example:

```python
arr = np.array([1, 2, 3, 4])

print(arr.dtype)
```

Output:

```text
int64
```

The exact integer dtype can depend on the platform and input.

Now consider:

```python
arr = np.array([1, 2, 3.5, 4])

print(arr)
print(arr.dtype)
```

Output:

```text
[1.  2.  3.5 4. ]
float64
```

NumPy promotes the integers to floating-point values so that the array has a common data type.

Another example:

```python
arr = np.array([1, 2, "Python"])

print(arr)
```

Output:

```text
['1' '2' 'Python']
```

The values are converted into strings.

## 4.7 What is Vectorization?

Vectorization means performing operations on entire arrays rather than explicitly processing each element using Python loops.

Example:

```python
arr = np.array([1, 2, 3, 4])

print(arr + 10)
```

Output:

```text
[11 12 13 14]
```

**Key Takeaway:** NumPy is designed for efficient numerical computation, especially when working with large datasets.

---

# CHAPTER 05 – INSTALLING AND IMPORTING NUMPY

## 5.1 Installing NumPy

Open your terminal or command prompt.

Run:

```bash
pip install numpy
```

To upgrade NumPy:

```bash
python -m pip install --upgrade numpy
```

## 5.2 Importing NumPy

```python
import numpy as np
```

The `np` alias is the standard convention.

## 5.3 Checking the NumPy Version

```python
import numpy as np

print(np.__version__)
```

Example output from the course:

```text
2.1.0
```

Your installed version may be different.

## 5.4 Complete Installation Test

```python
import numpy as np

arr = np.array([10, 20, 30])

print("NumPy Version:", np.__version__)
print("Array:", arr)
print("Sum:", np.sum(arr))
```

Example output:

```text
NumPy Version: 2.3.5
Array: [10 20 30]
Sum: 60
```

## 5.5 Common Installation Error

Error:

```text
ModuleNotFoundError: No module named 'numpy'
```

Possible reasons:

- NumPy is not installed.
- NumPy was installed in another Python environment.
- Your Jupyter kernel uses a different Python interpreter.

You can install NumPy in the active notebook kernel using:

```python
%pip install numpy
```

## 5.6 Verify Installation

```python
import numpy as np

print(np.__version__)
```

If the version is displayed without an error, NumPy is available in the current environment.

**Key Takeaway:** Always verify that NumPy is installed in the same Python environment that executes your code.

---

# CHAPTER 06 – CREATING NUMPY ARRAYS

Array creation is one of the most important NumPy concepts.

There are different ways to create arrays depending on whether we already have data or want NumPy to generate values.

## 6.1 Creating Arrays Using np.array()

### One-Dimensional Array

```python
import numpy as np

arr = np.array([1, 2, 3])

print(arr)
```

Output:

```text
[1 2 3]
```

Explanation:

- `np.array()` converts the supplied sequence into a NumPy array.
- The array contains three elements.
- Its shape is `(3,)`.

### Two-Dimensional Array

```python
arr = np.array([
    [1, 2],
    [3, 4]
])

print(arr)
```

Output:

```text
[[1 2]
 [3 4]]
```

Explanation:

This creates a matrix containing:

- 2 rows
- 2 columns
- 4 total elements

Shape:

```python
print(arr.shape)
```

Output:

```text
(2, 2)
```

## 6.2 Placeholder Arrays

Placeholder arrays are useful when we know the required dimensions but do not yet have the actual values.

### A. np.zeros()

Creates an array filled with zeros.

Syntax:

```python
np.zeros(shape)
```

Example:

```python
arr = np.zeros((2, 3))

print(arr)
```

Output:

```text
[[0. 0. 0.]
 [0. 0. 0.]]
```

Explanation:

- 2 represents rows.
- 3 represents columns.
- Every element is initialized to zero.
- The default data type is floating point.

### B. np.ones()

Creates an array filled with ones.

```python
arr = np.ones((2, 3))

print(arr)
```

Output:

```text
[[1. 1. 1.]
 [1. 1. 1.]]
```

### C. np.full()

Creates an array filled with a specified value.

```python
arr = np.full((2, 3), 7)

print(arr)
```

Output:

```text
[[7 7 7]
 [7 7 7]]
```

Explanation:

- `(2, 3)` specifies the shape.
- `7` specifies the value to fill.

### D. np.empty()

Creates an array without initializing its elements to meaningful values.

```python
arr = np.empty((2, 3))

print(arr)
```

Output:

The values are unpredictable and may appear as zeros or other numerical values depending on the memory contents.

Important:

`np.empty()` does not guarantee zero initialization.

Use it only when you intend to overwrite every element before reading it.

## 6.3 Structured and Identity Arrays

### A. np.eye()

Creates an identity-like matrix with ones on the main diagonal.

```python
arr = np.eye(4)

print(arr)
```

Output:

```text
[[1. 0. 0. 0.]
 [0. 1. 0. 0.]
 [0. 0. 1. 0.]
 [0. 0. 0. 1.]]
```

### B. np.identity()

Creates a square identity matrix.

```python
arr = np.identity(4)

print(arr)
```

Output:

```text
[[1. 0. 0. 0.]
 [0. 1. 0. 0.]
 [0. 0. 1. 0.]
 [0. 0. 0. 1.]]
```

### C. np.diag()

Creates a diagonal matrix from a sequence.

```python
arr = np.diag([1, 2, 3])

print(arr)
```

Output:

```text
[[1 0 0]
 [0 2 0]
 [0 0 3]]
```

## 6.4 Sequence Creation Functions

### A. np.arange()

Creates values using a specified start, stop, and step.

Syntax:

```python
np.arange(start, stop, step)
```

Example:

```python
arr = np.arange(0, 10, 2)

print(arr)
```

Output:

```text
[0 2 4 6 8]
```

Explanation:

- Start = 0
- Stop = 10 (excluded)
- Step = 2

The values increase by 2 until they reach the stopping boundary.

### B. np.linspace()

Creates a specified number of equally spaced values between two endpoints.

Syntax:

```python
np.linspace(start, stop, number_of_values)
```

Example:

```python
arr = np.linspace(0, 1, 5)

print(arr)
```

Output:

```text
[0.   0.25 0.5  0.75 1.  ]
```

Explanation:

NumPy creates five equally spaced values, including both endpoints.

### C. np.logspace()

Creates values that are equally spaced on a logarithmic scale.

```python
arr = np.logspace(0, 2, 3)

print(arr)
```

Output:

```text
[  1.  10. 100.]
```

Explanation:

By default, the base is 10.

The generated values correspond to:

```text
10^0 = 1
10^1 = 10
10^2 = 100
```

## 6.5 Random Array Creation

### A. np.random.seed()

Sets the random generator's seed so that repeated executions produce reproducible results when the same generator and operations are used.

```python
np.random.seed(42)
```

### B. np.random.rand()

Generates random floating-point values from a uniform distribution between 0 and 1.

```python
np.random.seed(42)

arr = np.random.rand(3)

print(arr)
```

Output:

```text
[0.37454012 0.95071431 0.73199394]
```

### C. np.random.randn()

Generates values from a standard normal distribution.

Mean = 0

Standard deviation = 1

```python
np.random.seed(42)

arr = np.random.randn(3)

print(arr)
```

Output:

```text
[ 0.49671415 -0.1382643   0.64768854]
```

### D. np.random.randint()

Generates random integers.

```python
np.random.seed(42)

arr = np.random.randint(0, 10, size=3)

print(arr)
```

Output:

```text
[6 3 7]
```

The lower boundary is included, while the upper boundary is excluded.

### E. np.random.uniform()

Generates random floating-point values from a uniform distribution between the specified boundaries.

```python
np.random.seed(42)

arr = np.random.uniform(1, 5, size=3)

print(arr)
```

Output:

```text
[2.49816048 4.80285723 3.92797577]
```

### F. np.random.choice()

Randomly selects values from an existing sequence.

```python
np.random.seed(42)

value = np.random.choice([10, 20, 30])

print(value)
```

Output:

```text
30
```

## 6.6 Understanding the Difference

| Function            | Purpose                                         |
| ------------------- | ----------------------------------------------- |
| np.array()          | Create an array from existing data              |
| np.zeros()          | Fill with zeros                                 |
| np.ones()           | Fill with ones                                  |
| np.full()           | Fill with a specified value                     |
| np.empty()          | Allocate uninitialized elements                 |
| np.eye()            | Create a diagonal identity-like matrix          |
| np.identity()       | Create a square identity matrix                 |
| np.diag()           | Create or extract diagonal values               |
| np.arange()         | Generate values using a step                    |
| np.linspace()       | Generate a fixed number of evenly spaced values |
| np.logspace()       | Generate logarithmically spaced values          |
| np.random.rand()    | Uniform random floats                           |
| np.random.randn()   | Standard normal random values                   |
| np.random.randint() | Random integers                                 |
| np.random.uniform() | Uniform random floats in a range                |
| np.random.choice()  | Random sampling                                 |

## 6.7 Common Mistake – Shape Syntax

Incorrect:

```python
np.zeros(2, 3)
```

Correct:

```python
np.zeros((2, 3))
```

Why?

The shape must be passed as a single tuple.

## 6.8 Practical Exercise

Create:

1. An array containing five zeros.
2. A 3 × 3 array of ones.
3. A 4 × 4 identity matrix.
4. Numbers from 10 to 50 with a step of 10.
5. Six equally spaced values between 0 and 100.

**Key Takeaway:** NumPy provides specialized functions for creating arrays from existing data, fixed values, sequences, and random generators.

---

# CHAPTER 07 – UNDERSTANDING ARRAY ANATOMY

Every NumPy array contains important information about its structure.

These properties are called array attributes.

Consider:

```python
import numpy as np

arr = np.array([
    [1, 2, 3],
    [4, 5, 6]
])
```

## 7.1 shape

The `shape` attribute tells us the dimensions of an array.

```python
print(arr.shape)
```

Output:

```text
(2, 3)
```

Explanation:

- 2 rows
- 3 columns

## 7.2 ndim

The `ndim` attribute tells us the number of dimensions.

```python
print(arr.ndim)
```

Output:

```text
2
```

Explanation:

The array is two-dimensional.

Examples:

```python
a = np.array(10)
b = np.array([10, 20, 30])
c = np.array([[1, 2], [3, 4]])

print(a.ndim)
print(b.ndim)
print(c.ndim)
```

Output:

```text
0
1
2
```

## 7.3 size

The `size` attribute gives the total number of elements.

```python
print(arr.size)
```

Output:

```text
6
```

Explanation:

2 × 3 = 6 elements.

## 7.4 dtype

The `dtype` attribute identifies the array's data type.

```python
print(arr.dtype)
```

Output:

```text
int64
```

The exact integer width can vary by platform and construction.

Examples of NumPy data types:

| Data Type  | Meaning               |
| ---------- | --------------------- |
| int32      | 32-bit integer        |
| int64      | 64-bit integer        |
| float32    | 32-bit floating point |
| float64    | 64-bit floating point |
| bool       | Boolean               |
| complex128 | Complex number        |

## 7.5 itemsize

Returns the number of bytes occupied by one element.

```python
print(arr.itemsize)
```

Example output for an int64 array:

```text
8
```

An int64 value uses 8 bytes.

## 7.6 nbytes

Returns the total number of bytes used by the array's element buffer.

```python
print(arr.nbytes)
```

Output for the above array:

```text
48
```

Calculation:

```text
6 elements × 8 bytes = 48 bytes
```

## 7.7 Transpose – T

Transpose swaps the rows and columns of a 2D array.

```python
print(arr.T)
```

Output:

```text
[[1 4]
 [2 5]
 [3 6]]
```

Original shape:

```text
(2, 3)
```

Transposed shape:

```text
(3, 2)
```

## 7.8 Understanding Strides

Strides describe how many bytes NumPy moves through memory to reach the next element along each dimension.

```python
print(arr.strides)
```

For a typical C-contiguous int64 array:

```text
(24, 8)
```

Explanation:

- Moving to the next row requires 24 bytes.
- Moving to the next column requires 8 bytes.

Strides are especially useful when understanding views, slicing, and memory layout.

## 7.9 Complete Array Inspector

```python
import numpy as np

arr = np.array([
    [1, 2, 3],
    [4, 5, 6]
])

print("Array:")
print(arr)

print("Shape:", arr.shape)
print("Dimensions:", arr.ndim)
print("Size:", arr.size)
print("Data Type:", arr.dtype)
print("Item Size:", arr.itemsize)
print("Total Bytes:", arr.nbytes)
print("Transpose:")
print(arr.T)
print("Strides:", arr.strides)
```

Expected output on a typical 64-bit system:

```text
Array:
[[1 2 3]
 [4 5 6]]
Shape: (2, 3)
Dimensions: 2
Size: 6
Data Type: int64
Item Size: 8
Total Bytes: 48
Transpose:
[[1 4]
 [2 5]
 [3 6]]
Strides: (24, 8)
```

## 7.10 Difference Between Shape, Size, and Dimensions

| Attribute | Meaning              | Example |
| --------- | -------------------- | ------- |
| shape     | Dimensions           | (2, 3)  |
| size      | Total elements       | 6       |
| ndim      | Number of dimensions | 2       |

**Key Takeaway:** Understanding array anatomy helps you inspect, transform, and debug numerical datasets.

---

# CHAPTER 08 – INDEXING AND SLICING

Indexing and slicing allow us to access particular elements or groups of elements from an array.

## 8.1 What is Indexing?

Indexing means accessing a specific element using its position.

NumPy uses zero-based indexing.

Example:

```python
arr = np.array([10, 20, 30, 40, 50])

print(arr[0])
print(arr[2])
print(arr[4])
```

Output:

```text
10
30
50
```

Positions:

| Index | Value |
| ----- | ----- |
| 0     | 10    |
| 1     | 20    |
| 2     | 30    |
| 3     | 40    |
| 4     | 50    |

## 8.2 Negative Indexing

Negative indexing accesses elements from the end.

```python
arr = np.array([10, 20, 30, 40, 50])

print(arr[-1])
print(arr[-2])
```

Output:

```text
50
40
```

## 8.3 Two-Dimensional Indexing

Consider:

```python
grid = np.array([
    [1, 2, 3],
    [4, 5, 6]
])
```

Access an element:

```python
print(grid[1, 2])
```

Output:

```text
6
```

Explanation:

- Row index = 1
- Column index = 2

Both indexes start from zero.

## 8.4 Accessing a Complete Row

```python
print(grid[0])
```

Output:

```text
[1 2 3]
```

## 8.5 Accessing a Complete Column

```python
print(grid[:, 1])
```

Output:

```text
[2 5]
```

Explanation:

The colon means select all rows.

The second index selects column 1.

## 8.6 What is Slicing?

Slicing extracts a portion of an array.

Syntax:

```python
array[start:stop:step]
```

Important:

The stopping index is excluded.

Example:

```python
arr = np.array([10, 20, 30, 40, 50])

print(arr[1:4])
```

Output:

```text
[20 30 40]
```

## 8.7 Reversing an Array

```python
arr = np.array([10, 20, 30, 40, 50])

print(arr[::-1])
```

Output:

```text
[50 40 30 20 10]
```

## 8.8 Reversing a Particular Row

```python
grid = np.array([
    [1, 2, 3],
    [4, 5, 6]
])

print(grid[0, ::-1])
```

Output:

```text
[3 2 1]
```

## 8.9 Boolean Indexing

Boolean indexing selects values based on a condition.

Example:

```python
marks = np.array([45, 78, 92, 65, 88, 91, 85])

result = marks[marks > 75]

print(result)
```

Output:

```text
[78 92 88 91 85]
```

Explanation:

NumPy checks each value:

| Marks | Condition > 75 | Selected? |
| ----- | -------------- | --------- |
| 45    | False          | No        |
| 78    | True           | Yes       |
| 92    | True           | Yes       |
| 65    | False          | No        |
| 88    | True           | Yes       |
| 91    | True           | Yes       |
| 85    | True           | Yes       |

Only values satisfying the condition are returned.

## 8.10 Boolean Masks

A Boolean mask is an array of True and False values.

```python
marks = np.array([45, 78, 92, 65])

mask = marks > 75

print(mask)
print(marks[mask])
```

Output:

```text
[False  True  True False]
[78 92]
```

## 8.11 Fancy Indexing

Fancy indexing selects specific positions using an array or list of indexes.

```python
nums = np.array([10, 20, 30, 40, 50])

print(nums[[0, 2, 4]])
```

Output:

```text
[10 30 50]
```

You can also change the order.

```python
print(nums[[4, 0, 2]])
```

Output:

```text
[50 10 30]
```

## 8.12 View vs Copy

This is a very important concept.

### Basic Slicing – View

A basic slice generally returns a view that shares memory with the original array.

```python
arr = np.array([10, 20, 30, 40, 50])

view = arr[1:4]

view[0] = 999

print(arr)
print(view)
```

Output:

```text
[ 10 999  30  40  50]
[999  30  40]
```

The original array changes because the slice shares its underlying memory.

### Using copy()

```python
arr = np.array([10, 20, 30, 40, 50])

copied = arr[1:4].copy()

copied[0] = 999

print(arr)
print(copied)
```

Output:

```text
[10 20 30 40 50]
[999  30  40]
```

The original array remains unchanged.

### Boolean and Fancy Indexing

These operations return copies.

```python
arr = np.array([10, 20, 30, 40])

result = arr[arr > 20]

result[0] = 999

print(arr)
print(result)
```

Output:

```text
[10 20 30 40]
[999 40]
```

## 8.13 Practical Applications

Boolean indexing is useful for:

- Selecting students who scored above 80.
- Finding products below a price limit.
- Filtering customers by age.
- Detecting unusually high transaction values.
- Selecting pixels based on brightness.

**Key Takeaway:** Indexing accesses individual elements, slicing extracts ranges, Boolean indexing filters by conditions, and fancy indexing selects specific positions.

---

# CHAPTER 09 – RESHAPING ARRAYS

## 9.1 What is Reshaping?

Reshaping changes the dimensions of an array without changing the number of elements.

Example:

```python
import numpy as np

arr = np.arange(12)

print(arr)
```

Output:

```text
[ 0  1  2  3  4  5  6  7  8  9 10 11]
```

This is a one-dimensional array containing 12 elements.

Now reshape it:

```python
result = arr.reshape(3, 4)

print(result)
```

Output:

```text
[[ 0  1  2  3]
 [ 4  5  6  7]
 [ 8  9 10 11]]
```

Explanation:

12 elements are arranged into:

- 3 rows
- 4 columns

## 9.2 Reshape Size Rule

The total number of elements must remain the same.

For example:

```text
Original size = 12

Valid:
3 × 4 = 12
2 × 6 = 12
4 × 3 = 12

Invalid:
5 × 3 = 15
```

Incorrect:

```python
arr.reshape(5, 3)
```

Output:

```text
ValueError
```

## 9.3 Using -1 in Reshape

NumPy can automatically calculate one dimension.

```python
arr = np.arange(12)

result = arr.reshape(-1, 3)

print(result)
```

Output:

```text
[[ 0  1  2]
 [ 3  4  5]
 [ 6  7  8]
 [ 9 10 11]]
```

Explanation:

- 3 columns are specified.
- NumPy calculates the required number of rows.
- The result contains 4 rows.

Only one dimension can be inferred using `-1` in a reshape operation.

## 9.4 flatten()

Converts a multidimensional array into a one-dimensional array.

It always returns a copy.

```python
grid = np.array([
    [1, 2],
    [3, 4]
])

result = grid.flatten()

print(result)
```

Output:

```text
[1 2 3 4]
```

## 9.5 ravel()

Also converts an array into one dimension.

It returns a view when possible; otherwise, it returns a copy.

```python
grid = np.array([
    [1, 2],
    [3, 4]
])

result = grid.ravel()

print(result)
```

Output:

```text
[1 2 3 4]
```

## 9.6 flatten() vs ravel()

| flatten()               | ravel()                      |
| ----------------------- | ---------------------------- |
| Always returns a copy   | Returns a view when possible |
| Independent data        | May share memory             |
| Can require more memory | Often more memory-efficient  |

## 9.7 transpose()

Transpose swaps the axes of an array.

```python
grid = np.array([
    [1, 2, 3],
    [4, 5, 6]
])

print(grid.transpose())
```

Output:

```text
[[1 4]
 [2 5]
 [3 6]]
```

Equivalent shorthand:

```python
print(grid.T)
```

## 9.8 swapaxes()

Swaps any two specified axes.

```python
arr = np.array([
    [1, 2, 3],
    [4, 5, 6]
])

result = arr.swapaxes(0, 1)

print(result)
```

Output:

```text
[[1 4]
 [2 5]
 [3 6]]
```

For a 2D array, swapping axes 0 and 1 is equivalent to transposing it.

## 9.9 Practical Applications

Reshaping is essential when:

- Converting image data into matrices.
- Preparing data for machine learning models.
- Changing a one-dimensional dataset into a matrix.
- Converting batches of data into the required dimensions.

**Key Takeaway:** Reshaping changes the structure of data, not the number of elements.

---

# CHAPTER 10 – VECTORIZATION

## 10.1 What is Vectorization?

Vectorization is the process of performing operations on entire arrays instead of explicitly looping through individual elements in Python.

It is one of the main reasons NumPy is efficient for numerical computing.

## 10.2 The Problem with Traditional Loops

Consider:

```python
numbers = [1, 2, 3, 4, 5]

result = []

for x in numbers:
    result.append(x * 2)

print(result)
```

Output:

```text
[2, 4, 6, 8, 10]
```

The loop processes each element individually.

## 10.3 Vectorized Approach

```python
import numpy as np

arr = np.array([1, 2, 3, 4, 5])

result = arr * 2

print(result)
```

Output:

```text
[ 2  4  6  8 10]
```

Explanation:

NumPy performs the multiplication elementwise through an optimized array operation.

## 10.4 More Vectorization Examples

### Addition

```python
arr = np.array([1, 2, 3])

print(arr + 10)
```

Output:

```text
[11 12 13]
```

### Multiplication

```python
arr = np.array([1, 2, 3])

print(arr * 5)
```

Output:

```text
[ 5 10 15]
```

### Squaring

```python
arr = np.array([2, 3, 4])

print(arr ** 2)
```

Output:

```text
[ 4  9 16]
```

### Combining Two Arrays

```python
a = np.array([1, 2, 3])
b = np.array([4, 5, 6])

print(a + b)
```

Output:

```text
[5 7 9]
```

## 10.5 Why is Vectorization Faster?

Traditional Python loops repeatedly involve interpreter-level operations.

NumPy delegates many numerical operations to optimized compiled implementations.

This reduces Python-level overhead and improves performance, particularly for large arrays.

## 10.6 Common Mistake

Using NumPy but still writing unnecessary element-by-element loops.

Instead of:

```python
result = []

for x in arr:
    result.append(x * 2)
```

Prefer:

```python
result = arr * 2
```

## 10.7 Practical Applications

Vectorization is used in:

- Image processing.
- Matrix calculations.
- Machine learning.
- Statistical calculations.
- Financial analysis.
- Scientific simulations.

**Key Takeaway:** Whenever possible, use NumPy's vectorized operations instead of manually looping over numerical arrays.

---

# CHAPTER 11 – BROADCASTING

## 11.1 What is Broadcasting?

Broadcasting is a NumPy mechanism that allows arrays with compatible shapes to perform elementwise operations.

The smaller array is conceptually expanded to match the larger array.

NumPy does not necessarily create an actual repeated copy of the smaller data.

## 11.2 Simple Example

```python
import numpy as np

grid = np.ones((3, 4))

row = np.array([1, 2, 3, 4])

result = grid + row

print(result)
```

Output:

```text
[[2. 3. 4. 5.]
 [2. 3. 4. 5.]
 [2. 3. 4. 5.]]
```

Explanation:

The first array has shape:

```text
(3, 4)
```

The second array has shape:

```text
(4,)
```

NumPy conceptually applies the row to each row of the matrix.

## 11.3 Broadcasting Rules

Compare dimensions from right to left.

Two dimensions are compatible when:

1. They are equal.
2. One of them is 1.

If every aligned dimension satisfies one of these conditions, broadcasting is possible.

Missing leading dimensions are treated as 1.

## 11.4 Example 1 – Compatible Shapes

```python
a = np.ones((3, 4))
b = np.array([1, 2, 3, 4])

print((a + b).shape)
```

Output:

```text
(3, 4)
```

Shape comparison:

```text
A = (3, 4)
B = (1, 4)
```

Both dimensions are compatible.

## 11.5 Example 2 – Two-Dimensional Broadcasting

```python
a = np.ones((3, 1))
b = np.ones((1, 4))

result = a + b

print(result)
```

Output:

```text
[[2. 2. 2. 2.]
 [2. 2. 2. 2.]
 [2. 2. 2. 2.]]
```

Result shape:

```text
(3, 4)
```

## 11.6 Example 3 – Three-Dimensional Broadcasting

```python
a = np.ones((5, 1, 3))
b = np.array([1, 2, 3])

result = a + b

print(result.shape)
```

Output:

```text
(5, 1, 3)
```

Shape comparison:

```text
A = (5, 1, 3)
B = (1, 1, 3)
```

The dimensions are compatible.

## 11.7 Example 4 – Broadcasting Error

```python
a = np.ones((3, 4))
b = np.ones((3,))

result = a + b
```

Output:

```text
ValueError: operands could not be broadcast together
```

Why?

Compare from right to left:

```text
A = (3, 4)
B = (1, 3)
```

The last dimensions are 4 and 3.

They are neither equal nor is either one 1.

Therefore, broadcasting fails.

## 11.8 Broadcasting Shape Practice

| Shape A   | Shape B | Result       |
| --------- | ------- | ------------ |
| (3, 4)    | (4,)    | (3, 4)       |
| (3, 1)    | (1, 4)  | (3, 4)       |
| (5, 1, 3) | (3,)    | (5, 1, 3)    |
| (3, 4)    | (3,)    | Incompatible |
| (2, 3)    | (2, 3)  | (2, 3)       |

## 11.9 Practical Applications

Broadcasting is useful for:

- Adding a bias vector to a matrix.
- Normalizing numerical data.
- Applying scaling factors.
- Performing image transformations.
- Mathematical operations in neural networks.

**Key Takeaway:** Broadcasting allows compatible arrays of different shapes to work together without manually repeating data.

---

# CHAPTER 12 – AGGREGATION FUNCTIONS

## 12.1 What is Aggregation?

Aggregation means summarizing multiple values into one or more meaningful results.

Examples:

- Sum
- Average
- Minimum
- Maximum
- Median
- Standard deviation
- Variance

Consider:

```python
import numpy as np

arr = np.array([
    [4, 9, 2],
    [11, 6, 15]
])
```

## 12.2 sum()

Calculates the total of all elements.

```python
print(arr.sum())
```

Output:

```text
47
```

Calculation:

```text
4 + 9 + 2 + 11 + 6 + 15 = 47
```

## 12.3 mean()

Calculates the arithmetic average.

Formula:

```text
Mean = Sum of Values / Number of Values
```

Example:

```python
print(arr.mean())
```

Output:

```text
7.833333333333333
```

Calculation:

```text
47 / 6 = 7.8333...
```

## 12.4 median()

Returns the middle value after sorting the data.

```python
print(np.median(arr))
```

Output:

```text
7.5
```

Sorted values:

```text
[2, 4, 6, 9, 11, 15]
```

Since there are six values:

```text
Median = (6 + 9) / 2 = 7.5
```

## 12.5 std()

Calculates standard deviation.

Standard deviation measures how spread out values are around the mean.

```python
print(arr.std())
```

Output:

```text
4.374801582802229
```

NumPy uses population standard deviation by default (`ddof=0`).

## 12.6 var()

Calculates variance.

Variance measures the average squared deviation from the mean.

```python
print(arr.var())
```

Output:

```text
19.13888888888889
```

Relationship:

```text
Variance = Standard Deviation²
```

## 12.7 min() and max()

Find the smallest and largest values.

```python
print(arr.min())
print(arr.max())
```

Output:

```text
2
15
```

## 12.8 argmin() and argmax()

Return the index of the minimum and maximum values in the flattened array by default.

```python
print(arr.argmin())
print(arr.argmax())
```

Output:

```text
2
5
```

Explanation:

Flattened array:

```text
[4, 9, 2, 11, 6, 15]
```

- Minimum value 2 is at index 2.
- Maximum value 15 is at index 5.

## 12.9 percentile()

Calculates a percentile.

```python
print(np.percentile(arr, 90))
```

Output:

```text
13.0
```

The 90th percentile represents a value below which approximately 90% of the observations fall, using NumPy's default percentile interpolation method.

## 12.10 quantile()

Calculates a quantile between 0 and 1.

```python
print(np.quantile(arr, 0.9))
```

Output:

```text
13.0
```

Relationship:

```text
90th Percentile = 0.9 Quantile
```

## 12.11 unique()

Returns distinct values.

```python
arr = np.array([1, 2, 2, 3, 3, 3])

print(np.unique(arr))
```

Output:

```text
[1 2 3]
```

## 12.12 count_nonzero()

Counts the number of non-zero elements.

```python
arr = np.array([0, 1, 2, 0, 3, 4])

print(np.count_nonzero(arr))
```

Output:

```text
4
```

## 12.13 Understanding axis

The axis parameter is extremely important.

Consider:

```python
arr = np.array([
    [4, 9, 2],
    [11, 6, 15]
])
```

### axis=None

Aggregates the entire array.

```python
print(arr.sum())
```

Output:

```text
47
```

### axis=0

Collapses rows and calculates one result per column.

```python
print(arr.sum(axis=0))
```

Output:

```text
[15 15 17]
```

Calculation:

```text
Column 1: 4 + 11 = 15
Column 2: 9 + 6 = 15
Column 3: 2 + 15 = 17
```

### axis=1

Collapses columns and calculates one result per row.

```python
print(arr.sum(axis=1))
```

Output:

```text
[15 32]
```

Calculation:

```text
Row 1: 4 + 9 + 2 = 15
Row 2: 11 + 6 + 15 = 32
```

## 12.14 Axis Comparison

| Operation       | Result       |
| --------------- | ------------ |
| arr.sum()       | 47           |
| arr.sum(axis=0) | [15, 15, 17] |
| arr.sum(axis=1) | [15, 32]     |

Remember:

- `axis=0`: One result per column.
- `axis=1`: One result per row.
- `axis=None`: Aggregate all elements.

## 12.15 unique() with return_counts

```python
arr = np.array([10, 20, 20, 30, 30, 30])

values, counts = np.unique(arr, return_counts=True)

print(values)
print(counts)
```

Output:

```text
[10 20 30]
[1 2 3]
```

Explanation:

- 10 occurs once.
- 20 occurs twice.
- 30 occurs three times.

## 12.16 Mean vs Median

Mean can be strongly affected by extreme values.

Example:

```python
arr = np.array([10, 20, 30, 40, 500])

print(np.mean(arr))
print(np.median(arr))
```

Output:

```text
120.0
30.0
```

The mean is pulled upward by 500.

The median remains 30.

**Key Takeaway:** Aggregation functions help convert raw data into meaningful statistical information.

---

# CHAPTER 13 – UNIVERSAL FUNCTIONS (UFUNCS)

## 13.1 What are Universal Functions?

Universal functions, commonly called ufuncs, are NumPy functions that perform elementwise operations on array values.

They support vectorization and often support broadcasting.

## 13.2 Arithmetic Ufuncs

### np.add()

```python
a = np.array([1, 2, 3])
b = np.array([4, 5, 6])

print(np.add(a, b))
```

Output:

```text
[5 7 9]
```

### np.subtract()

```python
print(np.subtract(a, b))
```

Output:

```text
[-3 -3 -3]
```

### np.multiply()

```python
print(np.multiply(a, b))
```

Output:

```text
[ 4 10 18]
```

### np.divide()

```python
print(np.divide(a, b))
```

Output:

```text
[0.25 0.4  0.5 ]
```

## 13.3 Mathematical Ufuncs

### np.sqrt()

Calculates the square root.

```python
arr = np.array([4, 9, 16, 25])

print(np.sqrt(arr))
```

Output:

```text
[2. 3. 4. 5.]
```

### np.log()

Calculates the natural logarithm.

```python
arr = np.array([1, np.e, np.e ** 2])

print(np.log(arr))
```

Output:

```text
[0. 1. 2.]
```

### np.exp()

Calculates the exponential function.

```python
arr = np.array([0, 1, 2])

print(np.exp(arr))
```

Output:

```text
[1.         2.71828183 7.3890561 ]
```

### np.sin()

Calculates the sine of values in radians.

```python
arr = np.array([0, np.pi / 2, np.pi])

print(np.sin(arr))
```

Output:

```text
[0.0000000e+00 1.0000000e+00 1.2246468e-16]
```

The final value is approximately zero because of floating-point precision.

### np.cos()

```python
arr = np.array([0, np.pi / 2, np.pi])

print(np.cos(arr))
```

Output:

```text
[ 1.000000e+00  6.123234e-17 -1.000000e+00]
```

## 13.4 Other Useful Functions

### np.abs()

Returns absolute values.

```python
arr = np.array([-10, -5, 0, 5])

print(np.abs(arr))
```

Output:

```text
[10  5  0  5]
```

### np.round()

Rounds numerical values.

```python
arr = np.array([1.234, 2.567, 3.891])

print(np.round(arr, 2))
```

Output:

```text
[1.23 2.57 3.89]
```

### np.clip()

Restricts values to a specified range.

```python
arr = np.array([-10, 5, 50, 120])

print(np.clip(arr, 0, 100))
```

Output:

```text
[  0   5  50 100]
```

Explanation:

- Values below 0 become 0.
- Values above 100 become 100.
- Values inside the range remain unchanged.

## 13.5 What Happens with Negative Square Roots?

```python
arr = np.array([-4, 9, 16])

print(np.sqrt(arr))
```

Output:

```text
[nan  3.  4.]
```

NumPy also issues a RuntimeWarning.

`nan` means Not a Number.

For real-valued calculations, the square root of a negative number is not a real number.

The warning does not necessarily stop execution.

## 13.6 Why Not Use Python's math Module?

The Python `math` module generally expects scalar numerical values.

Example:

```python
import math

print(math.sqrt(25))
```

Output:

```text
5.0
```

However:

```python
math.sqrt(np.array([4, 9, 16]))
```

This produces a TypeError because `math.sqrt()` expects a single scalar value.

Instead:

```python
print(np.sqrt(np.array([4, 9, 16])))
```

Output:

```text
[2. 3. 4.]
```

## 13.7 Ufunc Summary

| Function      | Purpose                    |
| ------------- | -------------------------- |
| np.add()      | Addition                   |
| np.subtract() | Subtraction                |
| np.multiply() | Multiplication             |
| np.divide()   | Division                   |
| np.sqrt()     | Square root                |
| np.log()      | Natural logarithm          |
| np.exp()      | Exponential                |
| np.sin()      | Sine                       |
| np.cos()      | Cosine                     |
| np.abs()      | Absolute value             |
| np.round()    | Rounding                   |
| np.clip()     | Restrict values to a range |

**Key Takeaway:** Ufuncs provide efficient elementwise mathematical operations without manually writing loops.

---

# CHAPTER 14 – NUMPY RANDOM MODULE

## 14.1 What is Random Data?

Random data consists of values generated through a random or pseudorandom process.

In Data Science, random values are useful for:

- Generating sample datasets.
- Shuffling training data.
- Sampling records.
- Testing algorithms.
- Simulating experiments.
- Initializing machine learning parameters.

## 14.2 Understanding Random Seeds

A random seed initializes a pseudorandom number generator.

Setting the same seed and using the same sequence of operations makes results reproducible.

Example:

```python
import numpy as np

np.random.seed(42)

print(np.random.randint(0, 100, size=5))
```

Output:

```text
[51 92 14 71 60]
```

Run the same code again:

```python
np.random.seed(42)

print(np.random.randint(0, 100, size=5))
```

Output:

```text
[51 92 14 71 60]
```

The result is repeated because the seed and operations are identical.

## 14.3 Creating an Array for Random Operations

```python
arr = np.arange(1, 11)

print(arr)
```

Output:

```text
[ 1  2  3  4  5  6  7  8  9 10]
```

## 14.4 np.random.shuffle()

Shuffles an array in place.

```python
arr = np.arange(1, 11)

np.random.seed(42)

np.random.shuffle(arr)

print(arr)
```

Output:

```text
[ 9  2  6  1  8  3 10  5  4  7]
```

Important:

`shuffle()` modifies the original array and returns `None`.

Incorrect:

```python
arr = np.random.shuffle(arr)
```

After this assignment, `arr` becomes `None`.

Correct:

```python
np.random.shuffle(arr)
```

## 14.5 np.random.permutation()

Returns a shuffled copy rather than modifying the original array.

```python
arr = np.arange(1, 11)

np.random.seed(42)

result = np.random.permutation(arr)

print(result)
print(arr)
```

Output:

```text
[ 9  2  6  1  8  3 10  5  4  7]
[ 1  2  3  4  5  6  7  8  9 10]
```

## 14.6 np.random.choice()

Selects random values from an array.

```python
arr = np.array([10, 20, 30, 40, 50])

np.random.seed(42)

print(np.random.choice(arr, size=3, replace=False))
```

Example output:

```text
[20 50 30]
```

The exact output is determined by the random generator and seed.

### Sampling Without Replacement

```python
replace=False
```

An element cannot be selected more than once.

### Sampling With Replacement

```python
replace=True
```

The same element can be selected multiple times.

Example:

```python
np.random.seed(42)

print(np.random.choice([10, 20, 30], size=5, replace=True))
```

A value may appear multiple times.

## 14.7 Modern Random Generator – default_rng()

The original course uses `np.random.seed()` and `np.random` functions.

Modern NumPy code can also use a dedicated generator.

```python
rng = np.random.default_rng(42)

print(rng.integers(0, 10, size=5))
```

Output:

```text
[0 7 6 4 4]
```

This is a separate generator interface. Its results are not expected to match the legacy `np.random.seed()` sequence.

## 14.8 Random Module Summary

| Function                | Purpose                                   |
| ----------------------- | ----------------------------------------- |
| np.random.seed()        | Initialize legacy random state            |
| np.random.rand()        | Generate uniform random floats            |
| np.random.randn()       | Generate standard normal values           |
| np.random.randint()     | Generate random integers                  |
| np.random.uniform()     | Generate uniform random floats in a range |
| np.random.choice()      | Random sampling                           |
| np.random.shuffle()     | Shuffle original array                    |
| np.random.permutation() | Return a shuffled copy                    |
| np.random.default_rng() | Create a modern random generator          |

**Key Takeaway:** Random generation is important for creating datasets, sampling, shuffling, and reproducible Machine Learning experiments.

---

# CHAPTER 15 – UNDERSTANDING TENSORS

## 15.1 What is a Tensor?

A tensor is a multidimensional numerical data structure.

In NumPy, an ndarray can represent data with zero, one, two, or more dimensions.

The term tensor is especially common in Deep Learning frameworks such as PyTorch and TensorFlow.

## 15.2 Different Dimensions of Data

### A. Scalar – 0D

A scalar is a single numerical value.

```python
scalar = np.array(7)

print(scalar)
print(scalar.ndim)
```

Output:

```text
7
0
```

Example:

A single pixel's brightness value.

### B. Vector – 1D

A vector is a one-dimensional collection of values.

```python
vector = np.array([5, 3, 8])

print(vector)
print(vector.ndim)
```

Output:

```text
[5 3 8]
1
```

Example:

RGB values of a pixel:

```python
rgb = np.array([255, 0, 0])
```

This represents red in a typical RGB color system.

### C. Matrix – 2D

A matrix is a two-dimensional array containing rows and columns.

```python
matrix = np.array([
    [1, 2, 3],
    [4, 5, 6],
    [7, 8, 9]
])

print(matrix)
print(matrix.ndim)
```

Output:

```text
[[1 2 3]
 [4 5 6]
 [7 8 9]]
2
```

Example:

A grayscale image represented as pixel intensities.

### D. Tensor – 3D

```python
tensor = np.ones((2, 3, 4))

print(tensor.shape)
print(tensor.ndim)
```

Output:

```text
(2, 3, 4)
3
```

Example:

A color image represented using:

```text
Height × Width × Channels
```

### E. Tensor – 4D

A batch of images can be represented using four dimensions.

Example shape:

```text
(32, 224, 224, 3)
```

Meaning:

- 32 images.
- Height = 224.
- Width = 224.
- Channels = 3.

### F. Tensor – 5D

Video data can be represented using five dimensions, depending on the chosen layout.

Example:

```text
(Batch, Frames, Height, Width, Channels)
```

## 15.3 Dimension Summary

| Dimensions | Name   | Example                 |
| ---------- | ------ | ----------------------- |
| 0D         | Scalar | Single brightness value |
| 1D         | Vector | RGB values              |
| 2D         | Matrix | Grayscale image         |
| 3D         | Tensor | Color image             |
| 4D         | Tensor | Batch of images         |
| 5D         | Tensor | Batch of video clips    |

## 15.4 NumPy Arrays vs PyTorch Tensors

| NumPy ndarray                           | PyTorch Tensor                     |
| --------------------------------------- | ---------------------------------- |
| Numerical array                         | Numerical tensor                   |
| Primarily CPU-based                     | CPU and GPU support                |
| No automatic differentiation by default | Supports automatic differentiation |
| Used extensively in Data Science        | Used extensively in Deep Learning  |

TensorFlow also provides its own tensor data structures.

## 15.5 Practical Example

```python
import numpy as np

image = np.random.randint(0, 256, size=(224, 224, 3))

print(image.shape)
print(image.ndim)
```

Output:

```text
(224, 224, 3)
3
```

This creates a randomly generated color-image-like array.

**Key Takeaway:** Scalars, vectors, matrices, and higher-dimensional tensors are all related through the concept of dimensions.

---

# CHAPTER 16 – PERFORMANCE COMPARISON

## 16.1 Why Measure Performance?

NumPy is designed to perform numerical computations efficiently.

However, performance should be measured rather than assumed.

The difference becomes more noticeable when processing large datasets.

## 16.2 Python List vs NumPy Array

```python
import time
import numpy as np

py_list = list(range(1_000_000))

np_array = np.arange(1_000_000)
```

Both contain one million integers.

## 16.3 Measuring Python List Performance

```python
start = time.time()

result = [x * 2 for x in py_list]

end = time.time()

print("List:", end - start)
```

Example output:

```text
List: 0.1
```

The timing above is illustrative only. Your actual result will depend on your machine.

## 16.4 Measuring NumPy Performance

```python
start = time.time()

result = np_array * 2

end = time.time()

print("Array:", end - start)
```

Example output:

```text
Array: 0.01
```

Again, the timing is illustrative and is not a guaranteed benchmark result.

## 16.5 Complete Benchmark

```python
import time
import numpy as np

py_list = list(range(1_000_000))
np_array = np.arange(1_000_000)

start = time.time()

result = [x * 2 for x in py_list]

list_time = time.time() - start

start = time.time()

result = np_array * 2

array_time = time.time() - start

print("List Time:", list_time)
print("NumPy Time:", array_time)
```

Your actual timings will vary.

## 16.6 Using %timeit

In Jupyter Notebook:

```python
%timeit [x * 2 for x in py_list]
```

```python
%timeit np_array * 2
```

`%timeit` repeats the operation and reports timing statistics, making it useful for comparisons.

## 16.7 Why Can Small Arrays Show Little Difference?

For very small arrays:

- Function-call overhead matters.
- Setup costs may dominate.
- The actual calculation is already very quick.

The vectorization advantage is generally more noticeable for sufficiently large numerical operations.

## 16.8 Memory Efficiency

NumPy arrays can store homogeneous numerical values compactly.

Example:

```python
arr = np.array([1, 2, 3, 4, 5], dtype=np.float64)

print(arr.itemsize)
print(arr.nbytes)
```

Output:

```text
8
40
```

Calculation:

```text
5 × 8 = 40 bytes
```

**Key Takeaway:** NumPy improves numerical computation performance through compact data storage and optimized array operations. Always benchmark your actual workload.

---

# CHAPTER 17 – REAL-WORLD APPLICATIONS OF NUMPY

NumPy is used in several industries because numerical data appears in almost every technical field.

## 17.1 Machine Learning

Machine Learning datasets contain numerical features.

Example:

```python
features = np.array([
    [25, 50000],
    [30, 60000],
    [35, 75000]
])

print(features.shape)
```

Output:

```text
(3, 2)
```

Each row represents an observation, and each column represents a feature.

## 17.2 Deep Learning

Neural networks perform extensive matrix and tensor operations.

Example:

```python
weights = np.array([
    [0.2, 0.5],
    [0.3, 0.7]
])

inputs = np.array([1, 2])

result = np.dot(weights, inputs)

print(result)
```

Output:

```text
[1.2 1.7]
```

## 17.3 Computer Vision

Images are numerical arrays.

Example:

```python
image = np.zeros((100, 100, 3), dtype=np.uint8)

print(image.shape)
```

Output:

```text
(100, 100, 3)
```

This represents a black RGB image.

## 17.4 Natural Language Processing

Text is converted into numerical representations before being processed by many Machine Learning and Deep Learning models.

Example:

```python
word_embeddings = np.array([
    [0.2, 0.5, 0.8],
    [0.1, 0.4, 0.7]
])

print(word_embeddings.shape)
```

Output:

```text
(2, 3)
```

These are illustrative embedding values.

## 17.5 Finance

NumPy can analyze numerical financial data.

```python
prices = np.array([100, 105, 110, 108, 115])

print("Average:", np.mean(prices))
print("Maximum:", np.max(prices))
print("Minimum:", np.min(prices))
```

Output:

```text
Average: 107.6
Maximum: 115
Minimum: 100
```

## 17.6 Medical AI

Medical images such as CT and MRI scans can be represented using multidimensional arrays.

Example:

```python
scan = np.zeros((100, 100, 100))

print(scan.shape)
print(scan.ndim)
```

Output:

```text
(100, 100, 100)
3
```

This is a simplified representation of a 3D volume.

## 17.7 Robotics

Robots continuously receive numerical readings from sensors.

```python
sensor_data = np.array([25.5, 40.2, 18.7])

print(np.mean(sensor_data))
```

Output:

```text
28.133333333333333
```

## 17.8 Scientific Computing

NumPy supports numerical simulations.

```python
time_values = np.linspace(0, 10, 5)

position = time_values * 5

print(position)
```

Output:

```text
[ 0.  12.5 25.  37.5 50. ]
```

## 17.9 Weather Prediction

Weather models process numerical grids containing:

- Temperature
- Pressure
- Humidity
- Wind speed

Example:

```python
temperature = np.array([
    [25, 27, 29],
    [24, 26, 28]
])

print(np.mean(temperature))
```

Output:

```text
26.5
```

## 17.10 Space Research

Satellite images and telescope measurements involve large numerical datasets.

NumPy can help process and analyze these measurements.

## 17.11 Game Development

Numerical arrays can support:

- Physics calculations.
- Position updates.
- Collision-related calculations.
- Transformations.

**Key Takeaway:** NumPy is not limited to academic exercises. Its array operations are foundational to many production data and scientific workflows.

---

# CHAPTER 18 – CAPSTONE PROJECT

# STUDENT PERFORMANCE ANALYSIS SYSTEM

## 18.1 Project Overview

We will build a Student Performance Analysis System using NumPy.

The project contains:

- 200 students.
- Student IDs.
- Marks.
- Attendance.
- Study hours.
- Completed assignments.

We will generate the dataset and perform three levels of analysis.

### Project Objectives

**Level 1 – Basic Analysis**

- Highest marks.
- Lowest marks.
- Average marks.
- Median marks.
- Standard deviation.
- Variance.

**Level 2 – Boolean Indexing**

- Students scoring above 90.
- Students scoring below 40.
- Students with attendance above 90%.
- Students studying more than 5 hours.
- Students completing more than 8 assignments.

**Level 3 – Multiple Conditions**

- High marks and high attendance.
- Low marks and low attendance.
- High attendance but low marks.
- Low study hours but high marks.

---

## 18.2 Step 1 – Import NumPy

```python
import numpy as np
```

Explanation:

We import NumPy and give it the standard alias `np`.

## 18.3 Step 2 – Set the Random Seed

```python
np.random.seed(42)
```

Explanation:

The same seed helps generate reproducible data when the same legacy random operations are executed in the same order.

## 18.4 Step 3 – Generate Student IDs

```python
student_ids = np.arange(1, 201)

print(student_ids[:10])
```

Output:

```text
[ 1  2  3  4  5  6  7  8  9 10]
```

Explanation:

- Starts at 1.
- Stops before 201.
- Generates 200 student IDs.

## 18.5 Step 4 – Generate Attendance

```python
attendance = np.clip(
    np.random.normal(85, 10, 200),
    50,
    100
).round(1)
```

Explanation:

`np.random.normal(85, 10, 200)` generates 200 normally distributed values.

Parameters:

- Mean = 85
- Standard deviation = 10
- Number of values = 200

`np.clip()` restricts the values to the range 50–100.

`round(1)` rounds values to one decimal place.

## 18.6 Step 5 – Generate Study Hours

```python
study_hours = np.clip(
    np.random.normal(4, 2, 200),
    0,
    10
).round(1)
```

Explanation:

- Mean study hours = 4.
- Standard deviation = 2.
- Number of students = 200.
- Minimum = 0.
- Maximum = 10.

## 18.7 Step 6 – Generate Completed Assignments

```python
assignments_completed = np.random.randint(
    0,
    11,
    200
)
```

Explanation:

Generates 200 random integers from 0 to 10, inclusive.

The upper boundary 11 is excluded.

## 18.8 Step 7 – Generate Random Noise

```python
noise = np.random.normal(0, 8, 200)
```

Explanation:

Generates random variation with:

- Mean = 0.
- Standard deviation = 8.
- Number of values = 200.

This makes student marks less perfectly determined by the other attributes.

## 18.9 Step 8 – Calculate Marks

```python
marks = np.clip(
    40
    + attendance * 0.3
    + study_hours * 4
    + assignments_completed * 1.5
    + noise,
    0,
    100
).round(1)
```

Explanation:

Marks are calculated using a combination of:

| Factor       | Contribution                |
| ------------ | --------------------------- |
| Base marks   | 40                          |
| Attendance   | attendance × 0.3            |
| Study hours  | study_hours × 4             |
| Assignments  | assignments_completed × 1.5 |
| Random noise | noise                       |

The result is restricted to 0–100 and rounded to one decimal place.

The formula intentionally creates relationships between attendance, study time, assignments, and marks.

---

## 18.10 Complete Dataset Generation Code

```python
import numpy as np

np.random.seed(42)

student_ids = np.arange(1, 201)

attendance = np.clip(
    np.random.normal(85, 10, 200),
    50,
    100
).round(1)

study_hours = np.clip(
    np.random.normal(4, 2, 200),
    0,
    10
).round(1)

assignments_completed = np.random.randint(
    0,
    11,
    200
)

noise = np.random.normal(0, 8, 200)

marks = np.clip(
    40
    + attendance * 0.3
    + study_hours * 4
    + assignments_completed * 1.5
    + noise,
    0,
    100
).round(1)

print("Total Students:", len(student_ids))
print("Student IDs:", student_ids[:10])
print("Attendance:", attendance[:10])
print("Study Hours:", study_hours[:10])
print("Assignments:", assignments_completed[:10])
print("Marks:", marks[:10])
```

Output with the legacy NumPy random generator:

```text
Total Students: 200

Student IDs:
[ 1  2  3  4  5  6  7  8  9 10]

Attendance:
[ 90.   83.6  91.5 100.   82.7  82.7 100.   92.7  80.3  90.4]

Study Hours:
[ 4.7  5.1  6.2  6.1  1.2  2.1  5.   5.   5.  10. ]

Assignments:
[2 0 4 6 5 0 4 4 5 2]

Marks:
[ 98.3  85.1  99.6 100.   77.   76.8 100.   98.3  93.9 100. ]
```

The displayed values are the first ten entries of each array.

---

# LEVEL 1 – BASIC ANALYSIS

## 18.11 Find the Highest Marks

Code:

```python
highest_marks = np.max(marks)

print("Highest Marks:", highest_marks)
```

Output:

```text
Highest Marks: 100.0
```

Explanation:

`np.max()` returns the largest value in the marks array.

## 18.12 Find the Lowest Marks

```python
lowest_marks = np.min(marks)

print("Lowest Marks:", lowest_marks)
```

Output:

```text
Lowest Marks: 57.7
```

Explanation:

`np.min()` returns the smallest value.

## 18.13 Calculate Average Marks

```python
average_marks = np.mean(marks)

print("Average Marks:", average_marks)
```

Output:

```text
Average Marks: 88.6515
```

Explanation:

The average is calculated by adding all 200 marks and dividing by 200.

## 18.14 Calculate Median Marks

```python
median_marks = np.median(marks)

print("Median Marks:", median_marks)
```

Output:

```text
Median Marks: 92.05
```

Explanation:

The median is the middle value after sorting the marks.

Because there are 200 observations, NumPy averages the two middle values.

## 18.15 Calculate Standard Deviation

```python
std_marks = np.std(marks)

print("Standard Deviation:", std_marks)
```

Output:

```text
Standard Deviation: 10.43572698713415
```

Explanation:

Standard deviation describes how spread out the marks are around their mean.

A smaller standard deviation indicates values are generally closer to the average.

## 18.16 Calculate Variance

```python
variance_marks = np.var(marks)

print("Variance:", variance_marks)
```

Output:

```text
Variance: 108.90439775
```

Explanation:

Variance is the average squared deviation from the mean.

The above uses NumPy's default population variance.

## 18.17 Complete Level 1 Code

```python
print("Highest:", np.max(marks))

print("Lowest:", np.min(marks))

print("Average:", np.mean(marks))

print("Median:", np.median(marks))

print("Standard Deviation:", np.std(marks))

print("Variance:", np.var(marks))
```

Output:

```text
Highest: 100.0
Lowest: 57.7
Average: 88.6515
Median: 92.05
Standard Deviation: 10.43572698713415
Variance: 108.90439775
```

---

# LEVEL 2 – BOOLEAN INDEXING

## 18.18 Students Scoring Above 90

```python
high_scorers = student_ids[marks > 90]

print(high_scorers)
```

This selects student IDs whose marks exceed 90.

Number of students:

```python
print(len(high_scorers))
```

Output:

```text
105
```

## 18.19 Students Scoring Below 40

```python
low_scorers = student_ids[marks < 40]

print(low_scorers)
```

Output:

```text
[]
```

Explanation:

In this particular generated dataset, no students scored below 40.

This is a valid result, not an error.

## 18.20 Students with Attendance Above 90%

```python
high_attendance = student_ids[attendance > 90]

print(high_attendance)
print("Total:", len(high_attendance))
```

Output:

```text
Total: 50
```

Explanation:

Only students whose attendance is strictly greater than 90 are selected.

Attendance equal to 90 is excluded.

## 18.21 Students Studying More Than 5 Hours

```python
regular_students = student_ids[study_hours > 5]

print(regular_students)
print("Total:", len(regular_students))
```

Output:

```text
Total: 65
```

## 18.22 Students Completing More Than 8 Assignments

```python
assignment_students = student_ids[
    assignments_completed > 8
]

print(assignment_students)
print("Total:", len(assignment_students))
```

Output:

```text
Total: 36
```

## 18.23 Complete Level 2 Code

```python
print(
    "Above 90 Marks:",
    np.sum(marks > 90)
)

print(
    "Below 40 Marks:",
    np.sum(marks < 40)
)

print(
    "Attendance Above 90:",
    np.sum(attendance > 90)
)

print(
    "Study Hours Above 5:",
    np.sum(study_hours > 5)
)

print(
    "Assignments Above 8:",
    np.sum(assignments_completed > 8)
)
```

Output:

```text
Above 90 Marks: 105
Below 40 Marks: 0
Attendance Above 90: 50
Study Hours Above 5: 65
Assignments Above 8: 36
```

Explanation:

`np.sum(condition)` counts the number of True values because NumPy treats True as 1 and False as 0 in numerical summation.

---

# LEVEL 3 – MULTIPLE CONDITIONS

Multiple conditions allow us to filter students using more than one requirement.

Important NumPy operators:

| Operator | Meaning |
| -------- | ------- |
| &        | AND     |
| \|       | OR      |
| ~        | NOT     |

Always place each comparison inside parentheses.

## 18.24 Students with Marks Above 80 AND Attendance Above 90

```python
condition = (
    (marks > 80) &
    (attendance > 90)
)

selected_students = student_ids[condition]

print(selected_students)
print("Total:", len(selected_students))
```

Output:

```text
[  3   4   7   8  10  21  32  35  41  48  54  56
  68  72  74  76  83  87  90  92 107 114 119 120
 121 123 136 139 142 149 160 162 163 165 167 168
 176 178 180 181 186 192]

Total: 42
```

Explanation:

Both conditions must be True.

## 18.25 Students with Marks Below 40 AND Attendance Below 75

```python
condition = (
    (marks < 40) &
    (attendance < 75)
)

selected_students = student_ids[condition]

print(selected_students)
```

Output:

```text
[]
```

No students satisfy both conditions in this dataset.

## 18.26 High Attendance but Low Marks

The course does not specify an exact cutoff for low marks in this exercise.

For this practical example, we will define low marks as below 60.

```python
condition = (
    (attendance > 90) &
    (marks < 60)
)

selected_students = student_ids[condition]

print(selected_students)
print("Total:", len(selected_students))
```

Output:

```text
[]
Total: 0
```

Explanation:

No students satisfy both conditions.

The threshold of 60 is an explicit practical assumption for this example.

## 18.27 Low Study Hours but High Marks

For this example:

- Low study hours = below 2.
- High marks = above 80.

```python
condition = (
    (study_hours < 2) &
    (marks > 80)
)

selected_students = student_ids[condition]

print(selected_students)
print("Total:", len(selected_students))
```

Output:

```text
[ 68  72  84  86 148 197]

Total: 6
```

Explanation:

Six students scored above 80 despite studying for fewer than two hours.

This does not prove that studying less produces higher marks. It only describes a group in this generated dataset.

---

# 18.28 COMPLETE CAPSTONE PROJECT CODE

```python
import numpy as np

np.random.seed(42)

student_ids = np.arange(1, 201)

attendance = np.clip(
    np.random.normal(85, 10, 200),
    50,
    100
).round(1)

study_hours = np.clip(
    np.random.normal(4, 2, 200),
    0,
    10
).round(1)

assignments_completed = np.random.randint(
    0,
    11,
    200
)

noise = np.random.normal(0, 8, 200)

marks = np.clip(
    40
    + attendance * 0.3
    + study_hours * 4
    + assignments_completed * 1.5
    + noise,
    0,
    100
).round(1)


# LEVEL 1: BASIC ANALYSIS

print("\nLEVEL 1: BASIC ANALYSIS")

print("Highest Marks:", np.max(marks))

print("Lowest Marks:", np.min(marks))

print("Average Marks:", np.mean(marks))

print("Median Marks:", np.median(marks))

print("Standard Deviation:", np.std(marks))

print("Variance:", np.var(marks))


# LEVEL 2: BOOLEAN INDEXING

print("\nLEVEL 2: BOOLEAN INDEXING")

print("Above 90:", np.sum(marks > 90))

print("Below 40:", np.sum(marks < 40))

print("Attendance Above 90:", np.sum(attendance > 90))

print("Study Hours Above 5:", np.sum(study_hours > 5))

print(
    "Assignments Above 8:",
    np.sum(assignments_completed > 8)
)


# LEVEL 3: MULTIPLE CONDITIONS

print("\nLEVEL 3: MULTIPLE CONDITIONS")

condition1 = (
    (marks > 80) &
    (attendance > 90)
)

print(
    "High Marks and High Attendance:",
    np.sum(condition1)
)

condition2 = (
    (marks < 40) &
    (attendance < 75)
)

print(
    "Low Marks and Low Attendance:",
    np.sum(condition2)
)

condition3 = (
    (attendance > 90) &
    (marks < 60)
)

print(
    "High Attendance but Low Marks:",
    np.sum(condition3)
)

condition4 = (
    (study_hours < 2) &
    (marks > 80)
)

print(
    "Low Study Hours but High Marks:",
    np.sum(condition4)
)
```

## Expected Output

```text
LEVEL 1: BASIC ANALYSIS

Highest Marks: 100.0
Lowest Marks: 57.7
Average Marks: 88.6515
Median Marks: 92.05
Standard Deviation: 10.43572698713415
Variance: 108.90439775


LEVEL 2: BOOLEAN INDEXING

Above 90: 105
Below 40: 0
Attendance Above 90: 50
Study Hours Above 5: 65
Assignments Above 8: 36


LEVEL 3: MULTIPLE CONDITIONS

High Marks and High Attendance: 42
Low Marks and Low Attendance: 0
High Attendance but Low Marks: 0
Low Study Hours but High Marks: 6
```

---

# ADDITIONAL PRACTICAL KNOWLEDGE

## 1. Important NumPy Functions – Quick Reference

| Function           | Usage                               |
| ------------------ | ----------------------------------- |
| np.array()         | Create an array                     |
| np.zeros()         | Create zeros                        |
| np.ones()          | Create ones                         |
| np.full()          | Create a filled array               |
| np.empty()         | Create an uninitialized array       |
| np.eye()           | Create an identity-like matrix      |
| np.arange()        | Generate a sequence                 |
| np.linspace()      | Generate evenly spaced values       |
| np.reshape()       | Change dimensions                   |
| np.flatten()       | Flatten into a copy                 |
| np.ravel()         | Flatten, using a view when possible |
| np.transpose()     | Swap axes                           |
| np.sum()           | Calculate sum                       |
| np.mean()          | Calculate average                   |
| np.median()        | Calculate median                    |
| np.std()           | Calculate standard deviation        |
| np.var()           | Calculate variance                  |
| np.min()           | Find minimum                        |
| np.max()           | Find maximum                        |
| np.argmax()        | Find maximum's index                |
| np.argmin()        | Find minimum's index                |
| np.unique()        | Find unique values                  |
| np.sqrt()          | Square root                         |
| np.exp()           | Exponential                         |
| np.log()           | Natural logarithm                   |
| np.clip()          | Restrict numerical values           |
| np.random.choice() | Random sampling                     |

## 2. Important Differences to Remember

### array vs list

- List is a built-in Python structure.
- Array is NumPy's numerical data structure.

### arange vs linspace

- `arange()` uses a step size.
- `linspace()` uses the number of desired values.

### reshape vs flatten

- `reshape()` changes dimensions.
- `flatten()` converts an array into one dimension and returns a copy.

### flatten vs ravel

- `flatten()` always copies.
- `ravel()` returns a view when possible.

### indexing vs slicing

- Indexing accesses a particular position.
- Slicing accesses a range of positions.

### view vs copy

- View shares underlying data.
- Copy creates independent data.

### mean vs median

- Mean is the arithmetic average.
- Median is the middle value after sorting.

### std vs variance

- Standard deviation is measured in the original unit.
- Variance is measured in squared units.

### axis=0 vs axis=1

- `axis=0` produces one result per column.
- `axis=1` produces one result per row.

### shuffle vs permutation

- `shuffle()` modifies the original array.
- `permutation()` returns a shuffled copy.

### vectorization vs broadcasting

- Vectorization applies operations to arrays without explicit Python element loops.
- Broadcasting allows compatible arrays of different shapes to work together.

---

# PRACTICE QUESTIONS

Try these questions yourself before looking at the solutions.

## Beginner Level

1. What is NumPy?
2. Why are NumPy arrays useful for numerical calculations?
3. What is the difference between a Python list and a NumPy array?
4. What does `np.array()` do?
5. How do you create an array containing five zeros?
6. What is the difference between `arange()` and `linspace()`?
7. What does `shape` return?
8. What does `ndim` return?
9. What does `size` return?
10. What is the purpose of `dtype`?

## Intermediate Level

11. What is Boolean indexing?
12. What is fancy indexing?
13. Explain the difference between a view and a copy.
14. What does `reshape()` do?
15. What is the difference between `flatten()` and `ravel()`?
16. Explain vectorization.
17. What is broadcasting?
18. Explain the broadcasting compatibility rules.
19. What does `axis=0` mean?
20. What does `axis=1` mean?

## Advanced Practical Level

21. Calculate the mean, median, and standard deviation of an array.
22. Extract all values greater than 50.
23. Extract the second column of a matrix.
24. Reverse a NumPy array.
25. Reshape an array of 24 elements into a 4 × 6 matrix.
26. Find unique elements and their frequencies.
27. Generate 100 random integers between 1 and 100.
28. Create a 3D array and inspect its dimensions.
29. Compare Python loops with vectorized operations.
30. Build a small student performance analysis program.

---

# FINAL REVISION – WHAT YOU SHOULD KNOW

By completing these 18 chapters, you should understand:

- Python modules and packages.
- Notebook environments and kernels.
- NumPy installation and importing.
- Array creation methods.
- Array properties and dimensions.
- Indexing and slicing.
- Boolean and fancy indexing.
- Views and copies.
- Reshaping and transposing.
- Vectorized operations.
- Broadcasting rules.
- Statistical aggregation.
- Universal functions.
- Random number generation.
- Scalars, vectors, matrices, and tensors.
- Performance comparisons.
- Real-world Data Science applications.
- Practical dataset generation and analysis.

## The Learning Path After NumPy

```text
Python Fundamentals
        |
        v
       NumPy
        |
        v
      Pandas
        |
        v
 Exploratory Data Analysis
        |
        v
 Data Visualization
        |
        v
 Statistics and Probability
        |
        v
 Machine Learning
        |
        v
 Deep Learning
        |
        v
 Artificial Intelligence
```

**FINAL TAKEAWAY**

Do not learn NumPy by memorizing function names alone.

For every concept:

1. Understand why it exists.
2. Learn its syntax.
3. Execute the example.
4. Understand the output.
5. Modify the input.
6. Predict the new output.
7. Apply the concept to a practical dataset.

The objective is not just to write NumPy code. It is to understand how numerical data is created, stored, manipulated, analyzed, and prepared for Machine Learning and Artificial Intelligence.
