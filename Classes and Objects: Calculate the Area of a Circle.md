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


## Output
<img width="1287" height="293" alt="image" src="https://github.com/user-attachments/assets/419d7db3-4cd2-4440-99d7-7b3551bce0d6" />

## Result
Thus, the Python program was successfully executed using a class and object to calculate the area of a circle based on the radius entered by the user
