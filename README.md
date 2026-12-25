# 📊 NumPy Complete Revision Guide

A comprehensive reference guide covering core **NumPy** concepts, array creation, attributes, indexing/slicing, matrix operations, broadcasting, and practical data analysis patterns.

---

## 🛠️ 1. Environment & Basics

* **Jupyter Notebooks (`.ipynb`):** Preferred over standard `.py` files for data science workflows because they allow executing code in interconnected cells (`Shift + Enter`) alongside Markdown notes, equations, and visualizations. Accessible via **Anaconda Distribution** or **VS Code** (with the Jupyter extension).
* **Standard Import Convention:**
  ```python
  import numpy as np
  ```
* **Array Dimensions:**
  * **1D Array (Vector):** A single flat sequence of elements `[1, 2, 3]`.
  * **2D Array (Matrix):** A grid with rows and columns, represented with nested brackets `[[1, 2], [3, 4]]`.
  * **3D+ Arrays (Tensors):** Multi-dimensional arrays beyond 2D, heavily used in deep learning.
* **Homogeneity & Performance:** Unlike standard Python lists (which are heterogeneous and interpreted), NumPy arrays store elements of a **single data type** and are implemented in compiled C, making mathematical computations significantly faster.

---

## 🏗️ 2. Array Creation & Generation Functions

| Function | Syntax Example | When & Where to Use |
| :--- | :--- | :--- |
| **`np.array()`** | `np.array([1, 2, 3])` | Converting an existing Python list or tuple (or nested lists for 2D) into a NumPy array. |
| **`np.arange()`** | `np.arange(1, 11, 2)` | Generating a sequence of numbers with a defined step size (`stop` is exclusive, like Python's `range()`). |
| **`np.zeros()`** | `np.zeros((4, 8))` | Initializing a 1D vector or 2D matrix filled entirely with `0`s (useful as placeholders). |
| **`np.ones()`** | `np.ones((3, 3))` | Initializing a 1D vector or 2D matrix filled entirely with `1`s. |
| **`np.linspace()`** | `np.linspace(0, 10, 5)` | Generating a specific count of **evenly spaced** numbers between `start` and `stop` (inclusive). |
| **`np.random.rand()`** | `np.random.rand(10)` | Generating random floats from a uniform distribution between `0` and `1` (used in **normalization**). |
| **`np.random.randn()`** | `np.random.randn(10)` | Generating random numbers from a standard normal distribution, generally between `-3` and `3` (used in **standardization**). |
| **`np.random.randint()`** | `np.random.randint(1, 100, 10)` | Generating random integers within a specified range (useful for simulations or dummy datasets). |

> **💡 Pro Tip:** Press `Shift + Tab` inside a function's parentheses in Jupyter Notebook to view its docstring and parameters.

---

## 🔍 3. Array Attributes & Methods

### Attributes (Properties — No Parentheses `()`)
* **`arr.shape`:** Returns a tuple representing the dimensions `(rows, columns)`.
* **`arr.size`:** Returns the total count of elements in the array.
* **`arr.dtype`:** Returns the data type of the elements inside the array (e.g., `int64`, `float64`).

### Methods & Functions (Actions — Require Parentheses `()`)
* **`arr.min()` / `arr.max()`:** Finds the minimum or maximum value in the array.
* **`arr.argmin()` / `arr.argmax()`:** Returns the **index position** of the minimum or maximum value.
* **`arr.mean()` / `arr.std()`:** Computes the statistical mean (average) and standard deviation.
* **`arr.sum()` / `np.sum(arr, axis=...)`:** Calculates the sum of elements:
  * **No axis:** Sums every element in the entire array.
  * **`axis=0`:** Sums **column-wise** (vertically down each column).
  * **`axis=1`:** Sums **row-wise** (horizontally across each row).
* **`arr.reshape(rows, cols)`:** Changes the dimensions of an array without altering its data. The product `rows * cols` must equal `arr.size` (e.g., a 30-element 1D array reshapes to `(6, 5)`). Reassigning `arr = arr.reshape(...)` permanently resizes it.

---

## ✂️ 4. Indexing, Slicing & Boolean Filtering

### 1D Vector Indexing & Slicing
Works like standard Python lists (`start` is inclusive, `stop` is exclusive):
```python
arr = np.arange(11, 21)
arr[0]        # First element -> 11
arr[1:5]      # Elements from index 1 to 4 -> [12, 13, 14, 15]
arr[:5]       # From start to index 4
arr[3:]       # From index 3 to end
arr[3::2]     # From index 3 to end with a step of 2
```

### 2D Matrix Indexing & Slicing
Syntax: `arr[row_slice, col_slice]`
```python
mat = np.arange(1, 31).reshape(6, 5)

mat[0]            # Entire first row
mat[2, 3]         # Single element at row 2, column 3
mat[0:2, 1:3]     # Sub-matrix: rows 0-1, columns 1-2
mat[:, 2]         # Entire column at index 2 (returns as a 1D vector)
```

### Boolean Indexing (Conditional Filtering)
Extract elements or rows that satisfy specific conditions:
```python
# Single condition: extract all even numbers
evens = arr[arr % 2 == 0]

# Multiple conditions: wrap each condition in () and use '&' (AND) or '|' (OR)
high_scorers = data[(data[:, 1] >= 80) & (data[:, 2] >= 80)]
```

---

## ⚙️ 5. Array Operations & Manipulation

### Element-Wise Arithmetic & Broadcasting
* **Element-Wise Operations:** Arrays of identical shapes support direct arithmetic (`+`, `-`, `*`, `/`, `//`, `**`) element-by-element.
* **Broadcasting:** Operating between an array and a scalar automatically applies the operation across every element:
  ```python
  arr = np.array([1, 2, 3, 4])
  arr + 10  # Output: array([11, 12, 13, 14])
  ```

### Copies & Memory Behavior
* Assigning `b = a` references the **same memory location** in RAM; modifying `b` will also modify `a`.
* Use `.copy()` to create an independent copy in memory so changes do not affect the original array:
  ```python
  b = a.copy()
  ```

### Matrix Operations
* **Matrix Multiplication:** Use `np.dot(A, B)` or `A @ B` (unlike `A * B`, which performs element-wise multiplication).
* **Transpose:** `arr.T` swaps rows and columns.

### Stacking & Splitting
* **`np.vstack((a, b))`:** Stacks arrays vertically (row-wise, top-to-bottom).
* **`np.hstack((a, b))`:** Stacks arrays horizontally (column-wise, side-by-side).
* **`np.column_stack((a, b))`:** Stacks 1D arrays as columns into a 2D matrix.
* **`np.hsplit(arr, n)` / `np.vsplit(arr, n)`:** Splits an array into `n` equal sub-arrays horizontally or vertically.

---

## 🧩 6. Practical Revision Patterns

### 1. Sudoku Board Validation
* **Row & Column Verification:** Use `np.sum(grid, axis=1)` and `np.sum(grid, axis=0)` to verify every row and column equals `45`.
* **3×3 Sub-grid Verification:** Iterate with steps of `3` using nested loops and 2D slicing (`grid[i:i+3, j:j+3].sum() == 45`).

### 2. Tabular Data Analysis
* **Isolate Metrics:** Use column slicing (`data[:, col_idx]`) to extract specific columns (e.g., ages or test scores).
* **Column Statistics:** Compute column averages with `np.mean(data[:, 1:], axis=0)`.
* **Targeted Updates:** Combine boolean indexing with column selection to update values conditionally (e.g., replacing scores `< 75` with `0`):
  ```python
  science_scores = data[:, 2]
  science_scores[science_scores < 75] = 0
  ```