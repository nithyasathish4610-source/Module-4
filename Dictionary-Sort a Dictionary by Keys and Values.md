# 🔤 Dictionary-Python Program to Sort a Dictionary by Keys and Values

This Python program demonstrates how to sort a dictionary:
- Alphabetically by keys
- Alphabetically by values

---

## 🎯 Aim

To write a Python program that sorts a dictionary's:
- Keys in alphabetical order
- Values in alphabetical order

---

## 🧠 Algorithm

1. **Start the program.**
2. **Define** a dictionary with key-value pairs.
3. **Sort by Keys**:
   - Use `sorted(dictionary.items())`
   - Convert the result to a dictionary using `dict()`
4. **Sort by Values**:
   - Use `sorted(dictionary.items(), key=lambda item: item[1])`
   - Convert the result to a dictionary using `dict()`
5. **Display** the original and sorted dictionaries.
6. **End the program.**

---

## 🧪Program
d = {'b': 3, 'a': 2, 'c': 1}

print("Original:", d)

x = dict(sorted(d.items()))
print("Sorted by keys:", x)

y = dict(sorted(d.items(), key=lambda item: item[1]))
print("Sorted by values:", y)

## Sample Output
<img width="1273" height="311" alt="image" src="https://github.com/user-attachments/assets/a4e46a8d-dcde-46f2-a753-41b3fc00bca4" />

## Result
Thus, the Python program was successfully executed to sort a dictionary alphabetically by keys and values and display the sorted dictionaries.
