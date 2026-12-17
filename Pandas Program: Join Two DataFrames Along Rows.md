# 🧪 Pandas Program: Join Two DataFrames Along Rows

## 🎯 AIM

To write a Python program using Pandas to **join two DataFrames along rows** (row-wise concatenation) and assign all data to a new DataFrame.

---

## 🧠 ALGORITHM

1. **Import Libraries**: Import the `pandas` library.
2. **Create First DataFrame**: Use a dictionary to create `student_data1`.
3. **Create Second DataFrame**: Use another dictionary to create `student_data2`.
4. **Concatenate DataFrames**: Use `pd.concat()` with `axis=0` to concatenate both DataFrames row-wise.
5. **Display Result**: Print the new combined DataFrame.

---

## 💻 Program
```
import pandas as pd

student_data1 = pd.DataFrame({
    "student_id": ["S1", "S2", "S3", "S4", "S5"],
    "name": [
        "Danniella Fenton",
        "Ryder Storey",
        "Bryce Jensen",
        "Ed Spark",
        "Gabriel Montez",
    ],
    "marks": [200, 210, 190, 222, 199],
})

student_data2 = pd.DataFrame({
    "student_id": ["S4", "S5", "S6", "S7", "S8"],
    "name": [
        "Scarlette Fisher",
        "Carla Williamson",
        "Dante Morse",
        "Kaiser William",
        "Madeeha Preston",
    ],
    "marks": [201, 200, 198, 219, 201],
})

result_data = pd.concat([student_data1, student_data2], axis=0)
print(result_data)
```

## Output
<img width="642" height="353" alt="image" src="https://github.com/user-attachments/assets/43c70a3c-91b2-41b4-9680-3324aa72a62b" />

## Result
The Python program successfully joined student_data1 and student_data2 along rows using pd.concat(..., axis=0) and displayed the combined DataFrame.
