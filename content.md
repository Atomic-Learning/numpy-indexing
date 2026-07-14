# 1D Arrays

Indexing a 1D NumPy is the same as indexing a Python list. You can use a single integer in square brackets to select an item from the array. Just like lists, the first item in the array is at index 0.

```py-cell
import numpy as np

a = ["a", "b", "c", "d"]
print(a)

# Select the second item in the list
print(a[1])  
```

# Multi-Dimensional Arrays

To select an item from a multi-dimensional array, you can place multiple integers inside the square brackets, separated by commas. The first integer selects the index in the first dimension, the second integer selects the index in the second dimension, and so on.

```py-cell
import numpy as np

a = np.array([["a", "b", "c"], ["d", "e", "f"]])
print(a)

# Select the first item in the second row
print(a[1, 0])
```