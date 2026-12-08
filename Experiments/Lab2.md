
## Experiment 2: Introduction to Python Libraries and Visualization of Vector Fields

### Aim
Introduce the scientific Python libraries NumPy, SymPy and Matplotlib for numerical computation, symbolic mathematics and graphical visualization. Develop a preliminary understanding of two-dimensional and three-dimensional vector fields, parametric curves and the geometrical representation of a helix using Python.

### Theory & Computational Context

* **Introduction to NumPy:** NumPy (Numerical Python) is a library used for numerical computations and array manipulation. It provides efficient operations on one-dimensional and multidimensional arrays. In computational mathematics, NumPy is useful for representing coordinate points, calculating vector components and performing mathematical operations on arrays.

* **Introduction to SymPy:** SymPy is a symbolic mathematics library used to perform algebraic and calculus operations. It allows mathematical expressions to be represented symbolically and supports simplification, differentiation and integration. It is particularly useful for verifying analytical mathematical results computationally.

* **Introduction to Matplotlib:** Matplotlib is a Python library used for graphical representation of mathematical functions, curves and vector fields. It provides two-dimensional and three-dimensional plotting capabilities. The `quiver()` function is used to represent vector fields using arrows, while `plot()` and `plot3D()` are used to visualize curves in two-dimensional and three-dimensional spaces.

* **Vector Fields:** A vector field assigns a vector to every point in a region of space. A two-dimensional vector field can be represented as:

\[
\vec{F}(x,y)=P(x,y)\hat{i}+Q(x,y)\hat{j}
\]

where \(P(x,y)\) and \(Q(x,y)\) represent the horizontal and vertical components of the vector field.

For example, consider the radial vector field:

\[
\vec{F}(x,y)=x\hat{i}+y\hat{j}
\]

At every point, the vector points away from the origin.

Another example is the rotational vector field:

\[
\vec{F}(x,y)=-y\hat{i}+x\hat{j}
\]

In this field, the vectors indicate rotational motion around the origin.

* **Three-Dimensional Vector Fields:** A three-dimensional vector field is represented as:

\[
\vec{F}(x,y,z)=P(x,y,z)\hat{i}+Q(x,y,z)\hat{j}+R(x,y,z)\hat{k}
\]

Such fields are useful in representing physical quantities such as fluid velocity, gravitational fields, electric fields and magnetic fields.

* **Parametric Curves and Helix:** A curve in three-dimensional space can be represented using a vector-valued function of a parameter \(t\):

\[
\vec{r}(t)=x(t)\hat{i}+y(t)\hat{j}+z(t)\hat{k}
\]

A helix is an example of a three-dimensional parametric curve. It is represented by:

\[
\vec{r}(t)=\cos t\hat{i}+\sin t\hat{j}+t\hat{k}
\]

where \(t\) is the parameter.

The curve rotates around the z-axis while simultaneously moving upward. The derivative of the position vector gives the tangent vector:

\[
\vec{r}'(t)=-\sin t\hat{i}+\cos t\hat{j}+\hat{k}
\]

This represents the direction of motion along the helix and provides a foundation for understanding velocity and acceleration in subsequent experiments.

### Algorithm

* **Step 1:** Import the NumPy, SymPy and Matplotlib libraries.
* **Step 2:** Create one-dimensional and two-dimensional NumPy arrays and perform basic mathematical operations.
* **Step 3:** Define symbolic variables using `SymPy` and perform basic algebraic simplification, differentiation and integration.
* **Step 4:** Generate coordinate points using NumPy functions such as `meshgrid()` and `linspace()`.
* **Step 5:** Define and visualize a two-dimensional radial vector field using the `quiver()` function.
* **Step 6:** Define and visualize a two-dimensional rotational vector field using the `quiver()` function.
* **Step 7:** Define a three-dimensional vector field and visualize it using three-dimensional vector plotting.
* **Step 8:** Define a parametric helix using its coordinate functions and visualize it in three-dimensional space.
* **Step 9:** Calculate the tangent vector to the helix and represent it graphically at a selected point.

### Case

Write and execute Python programs demonstrating:

1. Creation and manipulation of NumPy arrays.
2. Basic symbolic mathematical operations using SymPy.
3. Differentiation and integration of simple mathematical expressions.
4. Visualization of a two-dimensional radial vector field:

\[
\vec{F}(x,y)=x\hat{i}+y\hat{j}
\]

5. Visualization of a two-dimensional rotational vector field:

\[
\vec{F}(x,y)=-y\hat{i}+x\hat{j}
\]

6. Visualization of a three-dimensional vector field:

\[
\vec{F}(x,y,z)=x\hat{i}+y\hat{j}+z\hat{k}
\]

7. Representation of a three-dimensional helix:

\[
\vec{r}(t)=\cos t\hat{i}+\sin t\hat{j}+t\hat{k}
\]

8. Calculation and graphical representation of the tangent vector to the helix at a selected parameter value.

```{pyodide-python}
import numpy as np
import sympy as sp
import matplotlib.pyplot as plt

# ==========================================
# 1. INTRODUCTION TO NUMPY
# ==========================================

print("1. NUMPY ARRAYS")

# Create one-dimensional array
a = np.array([1, 2, 3, 4, 5])

# Create two-dimensional array
b = np.array([[1, 2, 3], [4, 5, 6]])

print("One-dimensional Array:", a)
print("Two-dimensional Array:\n", b)

print("Addition:", a + 2)
print("Square:", a**2)
print("Mean:", np.mean(a))
print("Sum:", np.sum(a))

# ==========================================
# 2. INTRODUCTION TO SYMPY
# ==========================================

print("\n2. SYMBOLIC MATHEMATICS USING SYMPY")

x = sp.symbols('x')

f = x**3 + 2*x**2 + 3*x + 1

print("Function:", f)

# Differentiation
df = sp.diff(f, x)
print("Derivative:", df)

# Integration
integral = sp.integrate(f, x)
print("Integration:", integral)

# Simplification
expr = (x + 1)**2 - (x**2 + 2*x + 1)
print("Simplified Expression:", sp.simplify(expr))

# ==========================================
# 3. TWO-DIMENSIONAL RADIAL VECTOR FIELD
# ==========================================

print("\n3. RADIAL VECTOR FIELD")

# Generate coordinate points
x = np.linspace(-2, 2, 10)
y = np.linspace(-2, 2, 10)

X, Y = np.meshgrid(x, y)

# Define vector field F = xi + yj
U = X
V = Y

# Plot the vector field
plt.figure(figsize=(7, 6))

plt.quiver(X, Y, U, V, color='blue')

plt.xlabel("X-axis")
plt.ylabel("Y-axis")
plt.title("Radial Vector Field: F(x,y) = xi + yj")

plt.axhline(0, color='black')
plt.axvline(0, color='black')

plt.grid(True)
plt.axis('equal')
plt.show()

# ==========================================
# 4. TWO-DIMENSIONAL ROTATIONAL VECTOR FIELD
# ==========================================

print("\n4. ROTATIONAL VECTOR FIELD")

# Define vector field F = -yi + xj
U = -Y
V = X

plt.figure(figsize=(7, 6))

plt.quiver(X, Y, U, V, color='green')

plt.xlabel("X-axis")
plt.ylabel("Y-axis")
plt.title("Rotational Vector Field: F(x,y) = -yi + xj")

plt.axhline(0, color='black')
plt.axvline(0, color='black')

plt.grid(True)
plt.axis('equal')
plt.show()

# ==========================================
# 5. THREE-DIMENSIONAL VECTOR FIELD
# ==========================================

print("\n5. THREE-DIMENSIONAL VECTOR FIELD")

from mpl_toolkits.mplot3d import Axes3D

# Generate three-dimensional coordinates
x = np.linspace(-1, 1, 5)
y = np.linspace(-1, 1, 5)
z = np.linspace(-1, 1, 5)

X, Y, Z = np.meshgrid(x, y, z)

# Define vector field F = xi + yj + zk
U = X
V = Y
W = Z

fig = plt.figure(figsize=(8, 6))
ax = fig.add_subplot(111, projection='3d')

ax.quiver(X, Y, Z, U, V, W,
          length=0.2, normalize=True,
          color='blue')

ax.set_xlabel("X-axis")
ax.set_ylabel("Y-axis")
ax.set_zlabel("Z-axis")

ax.set_title("Three-Dimensional Vector Field")

plt.show()

# ==========================================
# 6. THREE-DIMENSIONAL HELIX
# ==========================================

print("\n6. VISUALIZATION OF A HELIX")

# Define parameter
t = np.linspace(0, 4*np.pi, 200)

# Parametric equations of a helix
x = np.cos(t)
y = np.sin(t)
z = t

# Plot the helix
fig = plt.figure(figsize=(8, 6))
ax = fig.add_subplot(111, projection='3d')

ax.plot(x, y, z, color='blue',
        linewidth=2, label='Helix')

ax.set_xlabel("X-axis")
ax.set_ylabel("Y-axis")
ax.set_zlabel("Z-axis")

ax.set_title("Three-Dimensional Helix")
ax.legend()

plt.show()

# ==========================================
# 7. TANGENT VECTOR TO THE HELIX
# ==========================================

print("\n7. TANGENT VECTOR TO THE HELIX")

# Select a parameter value
t0 = np.pi / 2

# Position vector
r = np.array([
    np.cos(t0),
    np.sin(t0),
    t0
])

# Tangent vector r'(t)
T = np.array([
    -np.sin(t0),
    np.cos(t0),
    1
])

print("Parameter t =", t0)
print("Position Vector =", r)
print("Tangent Vector =", T)

# Plot helix and tangent vector
t = np.linspace(0, 4*np.pi, 200)

x = np.cos(t)
y = np.sin(t)
z = t

fig = plt.figure(figsize=(8, 6))
ax = fig.add_subplot(111, projection='3d')

ax.plot(x, y, z, color='blue',
        label='Helix')

ax.quiver(r[0], r[1], r[2],
          T[0], T[1], T[2],
          color='red', length=1,
          normalize=False,
          label='Tangent Vector')

ax.scatter(r[0], r[1], r[2],
           color='green', s=40)

ax.set_xlabel("X-axis")
ax.set_ylabel("Y-axis")
ax.set_zlabel("Z-axis")

ax.set_title("Helix and its Tangent Vector")
ax.legend()

plt.show()
```

### Additional Exercises

1. Create a NumPy array containing ten equally spaced values between 0 and 2π and calculate the sine and cosine of each value.

2. Use SymPy to differentiate and integrate the function:

\[
f(x)=x^3+3x^2+2x+1
\]

3. Visualize the following two-dimensional vector field using Python:

\[
\vec{F}(x,y)=2x\hat{i}+3y\hat{j}
\]

4. Visualize the rotational vector field:

\[
\vec{F}(x,y)=-2y\hat{i}+2x\hat{j}
\]

5. Visualize the three-dimensional vector field:

\[
\vec{F}(x,y,z)=y\hat{i}+z\hat{j}+x\hat{k}
\]

6. Plot the helix represented by:

\[
\vec{r}(t)=2\cos t\hat{i}+2\sin t\hat{j}+t\hat{k}
\]

Observe how changing the radius affects the shape of the helix.

7. Find the derivative of the position vector of the helix and visualize its tangent vector at \(t=\pi\).

### Result and Discussion

Introduced the basic scientific Python libraries NumPy, SymPy and Matplotlib for numerical computation, symbolic mathematics and graphical visualization. Created and manipulated numerical arrays, performed symbolic differentiation and integration, and visualized two-dimensional and three-dimensional vector fields. The geometrical representation of a three-dimensional helix and its tangent vector was studied, providing a preliminary understanding of vector fields and vector-valued functions.

Link to collab file [Collab File:](https://colab.research.google.com/drive/1Pn_gV4pN-NM1jMDq3qG9n6wGEVxjMl-W?usp=sharing)
