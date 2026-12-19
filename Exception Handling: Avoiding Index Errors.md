# Exception Handling in Python: Avoiding Index Errors

## 🎯 Aim
To write a Python program that handles an **IndexError** when trying to access an element beyond the available range of a list.

## 🧠 Algorithm
1. Define a list `list1` with some integer elements.
2. Use a **try-except** block:
   - In the `try` block, attempt to access an index that is out of range (e.g., `list1[5]`).
   - In the `except` block, catch the error and print a custom message `"You're out of list range"`.
3. Print the result based on whether the index access succeeds or fails.

## 🧾 Program
list1 = [10, 20, 30, 40, 50]

try:
    print(list1[5])
except IndexError:
    print("You're out of list range")

## Output
<img width="1281" height="282" alt="image" src="https://github.com/user-attachments/assets/593187da-af39-4145-8d80-4fa6b1ec45f2" />

## Result
Thus, the Python program was successfully executed using a try-except block to handle the IndexError and display a custom error message when accessing an element outside the list range.
