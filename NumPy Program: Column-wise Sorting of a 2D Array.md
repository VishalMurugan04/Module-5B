# NumPy Program: Column-wise Sorting of a 2D Array

## 🎯 Aim
To write a **NumPy** program that sorts the elements in each column of a given 2D array in ascending order.

## 🧠 Algorithm

1. **Import NumPy**: Start by importing the NumPy library.
2. **Get Input**: Accept a 2D NumPy array from the user.
3. **Sort Column-wise**: Use the `np.sort()` function with `axis=0` to sort each column in ascending order.
4. **Store Result**: Store the sorted result in a new array.
5. **Display Output**: Print the original array and the column-wise sorted array.

## 🧾 Program
```
import numpy as np

rows = int(input("Enter number of rows: "))
cols = int(input("Enter number of columns: "))

elements = []
print("Enter the elements row by row (space-separated):")
for _ in range(rows):
  row = list(map(int, input().split()))
  elements.append(row)

arr = np.array(elements)
sorted_arr = np.sort(arr, axis=0)

print("\nOriginal 2D Array:")
print(arr)

print("\nColumn-wise Sorted 2D Array:")
print(sorted_arr)
```

## Output
<img width="1678" height="488" alt="image" src="https://github.com/user-attachments/assets/c1a2b31a-4511-46ae-8c7e-dc5e91387d21" />

## Result
The NumPy program successfully accepted a 2D array from the user and sorted the elements in each column in ascending order using np.sort(arr, axis=0).
