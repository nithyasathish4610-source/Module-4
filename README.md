# Classes and Objects in Python: Calculate the Area of a Circle

## 🎯 Aim
To write a Python program that calculates the **area of a circle** based on the radius provided by the user. This program uses a class named `cse` and a method `mech` to perform the calculation.

## 🧠 Algorithm
1. **Get user input**: Take the radius of the circle as input from the user.
2. **Define the class**: Create a class named `cse`.
3. **Define the method**: Inside the class, define the method `mech` to calculate the area of the circle using the formula:  
   Area = pi *r^2 
4. **Execute the program**: Create an object of the class and call the method with the radius value.

## 🧾 Program
import math

class cse:
    def mech(self, r):
        area = math.pi * r * r
        print("Area of circle:", area)

r = float(input("Enter radius: "))
obj = cse()
obj.mech(r)
## Dictionary Operations in Python: Merging Two Dictionaries

## 🎯 Aim
To write a Python program that merges **two dictionaries** and combines their key-value pairs.

## 🧠 Algorithm
1. Define two dictionaries `dict1` and `dict2` with some key-value pairs.
2. Define a function `merge()` that merges the two dictionaries using the `**` unpacking operator.
   - The merged result will combine keys from both dictionaries. If a key exists in both, the value from `dict2` will overwrite that from `dict1`.
3. Call the `merge()` function and print the merged dictionary.

## 🧾 Program
def merge(dict1, dict2): return {**dict1, **dict2}

dict1 = {'a': 1, 'b': 2} dict2 = {'c': 3, 'd': 4}

result = merge(dict1, dict2) print(result)
## Output
<img width="1295" height="355" alt="image" src="https://github.com/user-attachments/assets/fe4034ee-4f91-46f4-9af2-5a7620279405" />

## Result
Thus, the Python program was successfully executed to merge two dictionaries using the ** unpacking operator and display the combined dictionary.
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


## Output
<img width="1287" height="293" alt="image" src="https://github.com/user-attachments/assets/419d7db3-4cd2-4440-99d7-7b3551bce0d6" />

## Result
Thus, the Python program was successfully executed using a class and object to calculate the area of a circle based on the radius entered by the user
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
# File Handling in Python: Count Lines Not Starting with 'T'

## 🎯 Aim
To write a Python program that counts the number of lines in a text file `story.txt` that do **not** start with the alphabet `'T'`.

## 🧠 Algorithm
1. Open the file `story.txt` in **read mode**.
2. Initialize a counter `count` to zero.
3. Iterate through each line of the file:
   - Check if the first character of the line is **not** `'T'`.
   - If the line does not start with `'T'`, increment the `count` by 1.
4. After processing all lines, print the `count` value, which represents the number of lines that do not start with `'T'`.

## 🧾 Program
count = 0

with open("story.txt", "r") as f:
    for line in f:
        if not line.startswith('T'):
            count += 1

print("Number of lines:", count)
## Output
<img width="1462" height="355" alt="image" src="https://github.com/user-attachments/assets/9de0bd6f-20e1-4ac0-8302-7df1dfd0e300" />

## Result
Thus, the Python program was successfully executed to count and display the number of lines in the story.txt file that do not start with the alphabet 'T'.
#
