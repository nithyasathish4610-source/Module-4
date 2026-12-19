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


## Output
<img width="1287" height="293" alt="image" src="https://github.com/user-attachments/assets/419d7db3-4cd2-4440-99d7-7b3551bce0d6" />

## Result
Thus, the Python program was successfully executed using a class and object to calculate the area of a circle based on the radius entered by the user
