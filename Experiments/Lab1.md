## Experiment 1: Introducing Python as a Tool for Computational Mathematics and Vector Visualization

### Aim
Introduce Python as an effective programming tool for computational mathematics, covering basic arithmetic operations, variables and data types, lists, loops, conditional statements, functions, file operations, and exception handling. Understand the geometrical representation of two-dimensional vectors, calculate their magnitude and direction, and visualize vectors using Python.

### Theory & Computational Context
* **Introduction to Python:** Python is a high-level, interpreted programming language widely used in scientific computing, engineering, mathematical modelling and data analysis. It provides an effective computational environment for implementing mathematical algorithms and visualizing mathematical concepts.

* **Engineering Applications:** Python finds applications in different engineering disciplines. In Electronics and Communication Engineering, it is used for signal processing, electric and magnetic field visualization and circuit analysis. In Computer Science Engineering, it supports computer graphics, robotics, simulations and algorithm development. In Mechanical Engineering, it is used for force analysis, motion, velocity, acceleration and fluid flow.

* **Analytical Formulation:** Mathematical algorithms rely on fundamental computational structures such as scalar arithmetic over integers and real numbers, ordered sequences, iterative operations and conditional branching. In Python, mathematical variables map to objects (`int`, `float`), sequences map to `list` structures, and iterative computations are implemented using `for` and `while` loops. User-defined functions (`def`) provide reusable computational procedures.

* **Introduction to Vectors:** A vector is a mathematical quantity having both magnitude and direction. Examples include force, displacement, velocity, acceleration, electric field and magnetic field. A two-dimensional vector is represented as:

\[
\vec{A}=a\hat{i}+b\hat{j}
\]

where \(a\) and \(b\) represent the horizontal and vertical components, respectively, and \(\hat{i}\) and \(\hat{j}\) are unit vectors along the coordinate axes.

* **Magnitude and Direction of a Vector:** The magnitude of a two-dimensional vector is given by:

\[
|\vec{A}|=\sqrt{a^2+b^2}
\]

The direction angle measured from the positive x-axis is:

\[
\theta=\tan^{-1}\left(\frac{b}{a}\right)
\]

The Python function `numpy.arctan2(b,a)` can be used to determine the direction accurately in all four quadrants.

* **Geometrical Representation:** A vector can be represented graphically as an arrow starting from an initial point and terminating at a specified point. For example, the vector \(\vec{A}=3\hat{i}+4\hat{j}\) is represented by an arrow from the origin (0,0) to the point (3,4). Its magnitude is 5 units and its direction is approximately 53.13 degrees.

* **Computational Visualization:** Python provides the Matplotlib library for graphical representation of mathematical quantities. The `quiver()` function is used to represent vectors as arrows in a coordinate system. NumPy provides mathematical functions for calculating vector magnitudes, components and resultant vectors. These visualization techniques provide the foundation for understanding vector fields, gradient, divergence and curl in subsequent experiments.

### Algorithm
* **Step 1:** Execute a basic `print()` statement (`Hello, World!`) to verify the Python environment.
* **Step 2:** Define numerical variables and perform addition, subtraction, multiplication, division and exponentiation.
* **Step 3:** Declare variables of different data types (`int`, `float`, `str`, `bool`) and inspect their values and types.
* **Step 4:** Create a Python list, access elements by index, append a new element and remove an existing element.
* **Step 5:** Implement iterative control structures using `for` and `while` loops.
* **Step 6:** Implement conditional branching (`if`, `elif`, `else`) to classify numerical values.
* **Step 7:** Define and invoke reusable Python functions with input arguments and return values.
* **Step 8:** Perform file read/write operations and handle runtime exceptions using `try-except-finally` blocks.
* **Step 9:** Import NumPy and Matplotlib libraries and define the components of a two-dimensional vector.
* **Step 10:** Calculate the magnitude and direction of the vector using appropriate mathematical functions.
* **Step 11:** Visualize the vector using the `quiver()` function and identify its initial point, terminal point, horizontal component and vertical component.
* **Step 12:** Define two vectors, calculate their resultant using vector addition and visualize the individual vectors and their resultant graphically.

### Case
Write and execute foundational Python programs demonstrating: (1) Hello World, (2) Basic Arithmetic Operations (\(a=5,\ b=3\)), (3) Variables and Data Types (\(x=10,\ y=3.14,\ z=\text{"Python"}\)), (4) List creation and manipulation, (5) `for` and `while` loops, (6) `if-elif-else` conditional statements, (7) Function definition and calling, (8) File reading and writing, (9) Exception handling for division by zero, (10) Representation and visualization of the vector \(\vec{A}=3\hat{i}+4\hat{j}\), and (11) Addition and graphical representation of two vectors.

```{pyodide-python}
# Student Identification Seed (Enter last 2 digits of your Roll Number)
ROLL_SEED = 42  # Modify this value (e.g., 01 to 99)

# 1. Hello World
print("1. Hello, World!")
print("Welcome to Computational Mathematics")

# 2. Basic Arithmetic Operations
a = 5
b = 3

print("\n2. Basic Arithmetic Operations")
print("Addition:", a + b)
print("Subtraction:", a - b)
print("Multiplication:", a * b)
print("Division:", a / b)
print("Power:", a ** b)

# 3. Variables and Data Types
x = 10
y = 3.14
z = "Python"
status = True

print("\n3. Variables and Data Types")
print("Integer:", x, type(x))
print("Float:", y, type(y))
print("String:", z, type(z))
print("Boolean:", status, type(status))

# 4. Lists: Creating and Manipulating Elements
numbers = [10, 20, 30, 40, 50]

print("\n4. List Operations")
print("Original List:", numbers)
print("First Element:", numbers[0])

numbers.append(60)
print("After Adding an Element:", numbers)

numbers.remove(30)
print("After Removing an Element:", numbers)

# 5. Loops: For Loop and While Loop
print("\n5. For Loop")

for i in range(1, 6):
    print(i)

print("While Loop")

count = 1

while count <= 5:
    print(count)
    count += 1

# 6. Conditional Statements
number = 7 + (ROLL_SEED % 5)

print("\n6. Conditional Statements")

if number > 0:
    print(number, "is a Positive Number")
elif number < 0:
    print(number, "is a Negative Number")
else:
    print("The Number is Zero")

# 7. Functions: Defining and Calling Functions
def square(number):
    return number ** 2

value = 5

print("\n7. User-Defined Function")
print("Number:", value)
print("Square:", square(value))

# 8. Reading and Writing Files
print("\n8. File Operations")

with open("example.txt", "w") as file:
    file.write("Introduction to Python\n")
    file.write("Computational Mathematics")

with open("example.txt", "r") as file:
    content = file.read()
    print("File Content:")
    print(content)

# 9. Exception Handling
print("\n9. Exception Handling")

try:
    result = 10 / 0
    print(result)

except ZeroDivisionError:
    print("Error: Division by Zero is not Allowed")

finally:
    print("Finally Block Executed")

# 10. Vector Representation and Visualization

import numpy as np
import matplotlib.pyplot as plt

print("\n10. Vector Representation and Visualization")

# Define vector components
a = 3
b = 4

# Calculate magnitude
magnitude = np.sqrt(a**2 + b**2)

# Calculate direction in degrees
angle = np.degrees(np.arctan2(b, a))

print("Vector A =", a, "i +", b, "j")
print("Magnitude of A =", magnitude)
print("Direction of A =", angle, "degrees")

# Plot the vector
plt.figure(figsize=(7, 6))

plt.quiver(0, 0, a, b,
           angles='xy',
           scale_units='xy',
           scale=1,
           color='blue',
           label='Vector A')

# Mark initial and terminal points
plt.scatter(0, 0, color='red', label='Origin')
plt.scatter(a, b, color='green', label='Terminal Point')

plt.text(a + 0.2, b, 'A(3,4)')

plt.xlim(-1, 5)
plt.ylim(-1, 6)

plt.axhline(0, color='black')
plt.axvline(0, color='black')

plt.xlabel("X-axis")
plt.ylabel("Y-axis")
plt.title("Geometrical Representation of a Vector")

plt.grid(True)
plt.legend()
plt.gca().set_aspect('equal', adjustable='box')

plt.show()

# 11. Addition of Two Vectors

print("\n11. Addition of Two Vectors")

# Define two vectors
A = np.array([2, 3])
B = np.array([4, 1])

# Calculate resultant vector
R = A + B

print("Vector A:", A)
print("Vector B:", B)
print("Resultant Vector:", R)

print("Magnitude of Resultant:", np.linalg.norm(R))

# Plot the vectors
plt.figure(figsize=(7, 6))

plt.quiver(0, 0, A[0], A[1],
           angles='xy',
           scale_units='xy',
           scale=1,
           color='blue',
           label='Vector A')

plt.quiver(0, 0, B[0], B[1],
           angles='xy',
           scale_units='xy',
           scale=1,
           color='green',
           label='Vector B')

plt.quiver(0, 0, R[0], R[1],
           angles='xy',
           scale_units='xy',
           scale=1,
           color='red',
           label='Resultant A+B')

plt.xlim(-1, 8)
plt.ylim(-1, 6)

plt.axhline(0, color='black')
plt.axvline(0, color='black')

plt.xlabel("X-axis")
plt.ylabel("Y-axis")
plt.title("Addition of Two Vectors")

plt.grid(True)
plt.legend()
plt.gca().set_aspect('equal', adjustable='box')

plt.show()
```

### Additional Exercises
1. Write a Python program to calculate the area and perimeter of a rectangle when its length and breadth are given.
2. Write a Python program to find the largest among three numbers using conditional statements.
3. Given the vector \(\vec{A}=6\hat{i}+8\hat{j}\), calculate its magnitude and direction using Python.
4. Represent the vectors \(\vec{A}=2\hat{i}+3\hat{j}\) and \(\vec{B}=-3\hat{i}+4\hat{j}\) graphically using Python. Observe the difference in their directions.
5. Given the vectors \(\vec{A}=3\hat{i}+2\hat{j}\) and \(\vec{B}=2\hat{i}+5\hat{j}\), calculate the resultant vector and represent the individual vectors and their resultant graphically.
6. In Mechanical Engineering, represent two forces acting on a body in different directions and calculate the magnitude and direction of the resultant force.
7. In Electronics and Communication Engineering, represent a two-dimensional electric field vector and calculate its magnitude and direction.
8. In Computer Science Engineering, represent the movement of an object in a two-dimensional coordinate system using position vectors and calculate its resultant displacement.

### Result and Discussion
Executed fundamental Python programming constructs including arithmetic operations, variables, data types, list manipulations, loops, conditional branching, user-defined functions, file operations and exception handling. The geometrical representation of two-dimensional vectors was studied. The magnitude and direction of vectors were calculated, and vector addition was implemented and visualized using NumPy and Matplotlib. The applications of vectors in Electronics and Communication Engineering, Computer Science Engineering and Mechanical Engineering were explored.

---
Go to Collab link[Collab Link:](https://colab.research.google.com/drive/1CtXZbaTOUb_p9HibB-1T-wQmgm9O8WY3?usp=sharing)
