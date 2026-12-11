# NumPy Array Operations

## Overview
This project covers some useful NumPy functions for performing array operations in Python. It demonstrates how to access, modify, compare, and perform logical operations on NumPy arrays.

## Topics Covered

### 1. `np.take()`
Extracts elements from an array using the specified index positions.

**Example:**
```python
x = np.array([10, 67, 89, 100, 200])
y = np.take(x, [0, 2, 4])
print(y)
```
**Output:**
```text
[ 10  89 200]
```

### 2. `np.put()`
Replaces elements at specific index positions in an existing array.

**Example:**
```python
np.put(x, [0, 3], [333, 777])
```
**Output:**
```text
[333  67  89 777 200]
```

### 3. `np.unique()`
Returns the unique elements from an array. Using `return_index=True` also returns the index of the first occurrence of each unique element.

**Example:**
```python
a = np.array([11, 23, 45, 23, 67, 56, 67, 45, 90, 11])
b = np.unique(a, return_index=True)
print(b)
```

### 4. NumPy Set Operations

NumPy provides functions to perform mathematical set operations on arrays.

- **`np.union1d()`** – Returns all unique elements from both arrays.
- **`np.intersect1d()`** – Returns common elements from both arrays.
- **`np.setdiff1d()`** – Returns elements present in the first array but not in the second.

**Example:**
```python
a = np.array([11, 13, 14, 15, 16])
b = np.array([45, 55, 89, 11, 13, 14])

print(np.union1d(a, b))
print(np.intersect1d(a, b))
print(np.setdiff1d(b, a))
```

### 5. Logical Operations

NumPy provides logical functions to evaluate conditions on array elements.

| Function | Description |
|---|---|
| `np.logical_and()` | Returns True when both conditions are True. |
| `np.logical_or()` | Returns True when at least one condition is True. |
| `np.logical_not()` | Reverses Boolean values (True becomes False and vice versa). |
| `np.logical_xor()` | Returns True when the two Boolean values are different. |

**Example:**
```python
x = np.array([12, 90, 100, 35, 88, 5])

y = np.logical_and(x >= 5, x <= 40)
print(y)

y1 = np.logical_or(x >= 5, x <= 40)
print(y1)
```

### 6. Boolean Array Operations

The following examples demonstrate how to perform logical operations directly on Boolean arrays.

```python
a = np.array([True, False, True, False, True])

# Logical NOT
b = np.logical_not(a)
print(b)

# Logical XOR
a = np.array([True, False, True, False, True])
b = np.array([False, True, True, False, True])

c = np.logical_xor(a, b)
print(c)
```

## Requirements

- Python 3.x
- NumPy

Install NumPy using pip:

```bash
pip install numpy
```

## Learning Objectives

- Understand NumPy array indexing and modification.
- Learn how to extract and replace array elements.
- Work with unique elements.
- Perform set operations on arrays.
- Apply logical conditions to NumPy arrays.
- Understand Boolean array manipulation.

## Conclusion

This practice code covers important NumPy functions used for array manipulation, data filtering, comparison, and logical operations. These concepts are useful when working with data analysis libraries such as Pandas.

