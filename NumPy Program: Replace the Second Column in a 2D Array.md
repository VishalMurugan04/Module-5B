# NumPy Program: Replace the Second Column in a 2D Array

## 🎯 Aim
To write a **NumPy** program that deletes the second column from a given 2D array and inserts a new column at the same position.

## 🧠 Algorithm
1. **Import NumPy**: Start by importing the NumPy library.
2. **Get Input**: Get a 2D NumPy array and a new column (as another array) from the user.
3. **Delete Column**: Use `np.delete()` to remove the second column (index 1) from the original array.
4. **Insert Column**: Use `np.insert()` to insert the new column at the second column's original position.
5. **Display Result**: Print the updated array with the replaced column.

## 🧾 Program
```
import numpy as np

rows = int(input("Enter number of rows: "))
cols = int(input("Enter number of columns (at least 2): "))

elements = []
print("Enter the elements row by row (space-separated):")
for _ in range(rows):
  row = list(map(int, input().split()))
  elements.append(row)

arr = np.array(elements)

new_col_vals = list(map(int, input(f"Enter {rows} elements for the new column (space-separated): ").split()))
new_col = np.array(new_col_vals)

deleted_arr = np.delete(arr, 1, axis=1)
updated_arr = np.insert(deleted_arr, 1, new_col, axis=1)

print("\nOriginal 2D Array:")
print(arr)

print("\nUpdated 2D Array (Second Column Replaced):")
print(updated_arr)
```
## Output
<img width="1622" height="526" alt="image" src="https://github.com/user-attachments/assets/168b9bdd-98db-4632-8cd2-e840ea1531b8" />

## Result
The NumPy program successfully deleted the second column (index 1) from the 2D array using np.delete() and inserted the new column at index 1 using np.insert(), displaying the updated array.
