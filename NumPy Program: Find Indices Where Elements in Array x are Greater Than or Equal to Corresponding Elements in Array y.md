# # NumPy Program: Find Indices Where Elements in Array x are Greater Than or Equal to Corresponding Elements in Array y

## 🎯 Aim
To write a Python program using **NumPy** that finds the indices where elements in array `x` are greater than or equal to their corresponding elements in array `y`.

## 🧠 Algorithm
1. **Import NumPy**: Import the NumPy library.
2. **Define Arrays**: Define two NumPy arrays, `x` and `y`, with the same shape (i.e., same number of elements).
3. **Use Boolean Indexing**: 
   - `x > y` gives a boolean array where elements of `x` are greater than `y`.
   - `x == y` gives a boolean array where elements of `x` are equal to `y`.
4. **Find Indices**: Use `np.where()` to get the indices where the conditions `x >= y` are satisfied.
5. **Print Indices**: Print the indices where the condition holds true.

## 🧾 Program
```
import numpy as np

x = np.array([10, 25, 15, 40, 30])
y = np.array([10, 20, 35, 40, 50])

greater_mask = x > y
equal_mask = x == y
indices = np.where(greater_mask | equal_mask)[0]

print("Array x:", x)
print("Array y:", y)
print("Indices where x >= y:", indices)
```

## Output
<img width="1756" height="159" alt="image" src="https://github.com/user-attachments/assets/89c30599-39dd-4385-9ae6-bb648eaf7464" />

## Result
The NumPy program successfully found the indices ([0 1 3]) where elements in array x are greater than or equal to their corresponding elements in array y using boolean conditions and np.where().
