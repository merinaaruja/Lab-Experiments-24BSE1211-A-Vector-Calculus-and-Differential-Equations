
## Experiment 3: Evaluating and Visualizing the Gradient of a Scalar Field (CO1)

### Aim
Evaluate the gradient of scalar fields using symbolic and numerical computational techniques and visualize the corresponding gradient vector fields using Python. Understand the geometrical interpretation of the gradient and explore its applications in various engineering branches.

### Theory & Computational Context

* **Scalar Fields:** A scalar field is a function that assigns a scalar value to every point in a region of space. Examples include temperature distribution in a metal plate, electric potential in an electrical region, pressure distribution in a fluid and elevation of a geographical surface. A two-dimensional scalar field is represented as:

\[
f(x,y)
\]

A three-dimensional scalar field is represented as:

\[
f(x,y,z)
\]

* **Gradient of a Scalar Field:** The gradient of a differentiable scalar field is a vector field that indicates the direction and rate of the maximum increase of the scalar function. For a three-dimensional scalar field \(f(x,y,z)\), the gradient is defined as:

\[
\nabla f =
\frac{\partial f}{\partial x}\hat{i}
+\frac{\partial f}{\partial y}\hat{j}
+\frac{\partial f}{\partial z}\hat{k}
\]

For a two-dimensional scalar field \(f(x,y)\):

\[
\nabla f =
\frac{\partial f}{\partial x}\hat{i}
+\frac{\partial f}{\partial y}\hat{j}
\]

The magnitude of the gradient represents the maximum rate of change of the scalar field, while its direction indicates the direction of the steepest increase.

* **Geometrical Interpretation:** The gradient vector is perpendicular to the level curves or level surfaces of a scalar field. It points in the direction of maximum increase of the function. For example, consider:

\[
f(x,y)=x^2+y^2
\]

Its gradient is:

\[
\nabla f=2x\hat{i}+2y\hat{j}
\]

The gradient vectors point radially outward from the origin. This can be visualized using contour plots and vector arrows.

* **Computational Bridge:** `SymPy` is used to calculate exact partial derivatives of scalar functions using `sp.diff()`. `NumPy` is used to generate coordinate grids and evaluate the gradient components numerically. The `np.gradient()` function approximates partial derivatives using finite differences. `Matplotlib` provides contour plots and vector plots for visualizing scalar fields and their gradients.

* **Engineering Applications:** The gradient has several important engineering applications:

  1. **Electronics and Communication Engineering:** The electric field is related to the negative gradient of electric potential:

\[
\vec{E}=-\nabla V
\]

  2. **Mechanical Engineering:** Heat flows in the direction opposite to the temperature gradient. According to Fourier's law of heat conduction:

\[
\vec{q}=-k\nabla T
\]

where \(k\) is the thermal conductivity.

  3. **Computer Science Engineering:** Gradient-based optimization techniques use the gradient of a cost function to identify the direction in which the function increases most rapidly. The negative gradient is used in methods such as gradient descent to minimize the cost function.

### Algorithm

* **Step 1:** Import the NumPy, SymPy and Matplotlib libraries.
* **Step 2:** Define symbolic coordinate variables `x`, `y` and `z` using SymPy.
* **Step 3:** Define a scalar field \(f(x,y,z)\).
* **Step 4:** Calculate the partial derivatives with respect to each coordinate using `sp.diff()`.
* **Step 5:** Form the gradient vector using the calculated partial derivatives.
* **Step 6:** Generate a two-dimensional coordinate grid using `np.meshgrid()` and select the plane \(z=0\).
* **Step 7:** Convert the symbolic gradient expressions into numerical functions using `sp.lambdify()`.
* **Step 8:** Evaluate the gradient components at the grid points.
* **Step 9:** Visualize the scalar field using `contourf()` and its gradient using `quiver()`.
* **Step 10:** Compare the analytical gradient with the numerical approximation obtained using `np.gradient()`.

### Case

Find and visualize the gradient of the scalar field:

\[
f(x,y,z)=x^2+y^2+z^2
\]

over the region \(-5\leq x\leq5\), \(-5\leq y\leq5\), considering the plane \(z=0\).

The analytical gradient is:

\[
\nabla f=2x\hat{i}+2y\hat{j}+2z\hat{k}
\]

In the plane \(z=0\):

\[
\nabla f=2x\hat{i}+2y\hat{j}
\]

```{pyodide-python}
import numpy as np
import sympy as sp
import matplotlib.pyplot as plt

# ==========================================
# 1. DEFINE THE SCALAR FIELD
# ==========================================

x, y, z = sp.symbols('x y z')

f = x**2 + y**2 + z**2

print("SCALAR FIELD")
print("f(x,y,z) =", f)

# ==========================================
# 2. CALCULATE THE GRADIENT SYMBOLICALLY
# ==========================================

df_dx = sp.diff(f, x)
df_dy = sp.diff(f, y)
df_dz = sp.diff(f, z)

gradient = [df_dx, df_dy, df_dz]

print("\nGRADIENT OF THE SCALAR FIELD")
print("df/dx =", df_dx)
print("df/dy =", df_dy)
print("df/dz =", df_dz)

# ==========================================
# 3. GENERATE THE COORDINATE GRID
# ==========================================

x_values = np.linspace(-5, 5, 15)
y_values = np.linspace(-5, 5, 15)

X, Y = np.meshgrid(x_values, y_values)

# Consider the plane z = 0
Z = 0

# ==========================================
# 4. EVALUATE THE GRADIENT NUMERICALLY
# ==========================================

grad_function = sp.lambdify(
    (x, y, z), gradient, 'numpy'
)

U, V, W = grad_function(X, Y, Z)

# Evaluate the scalar field
f_function = sp.lambdify(
    (x, y, z), f, 'numpy'
)

F = f_function(X, Y, Z)

print("\nGradient evaluated at the origin:")
print("df/dx =", U[7, 7])
print("df/dy =", V[7, 7])

# ==========================================
# 5. NUMERICAL VERIFICATION
# ==========================================

dy = y_values[1] - y_values[0]
dx = x_values[1] - x_values[0]

dF_dy, dF_dx = np.gradient(F, dy, dx)

error = np.max(
    np.abs(U[1:-1, 1:-1] - dF_dx[1:-1, 1:-1])
)

print("\nNUMERICAL VERIFICATION")
print("Maximum interior error in df/dx =", error)

# ==========================================
# 6. VISUALIZATION OF THE GRADIENT
# ==========================================

plt.figure(figsize=(8, 6))

contour = plt.contourf(
    X, Y, F,
    levels=20,
    cmap='viridis'
)

plt.colorbar(contour, label='Scalar Field f(x,y,0)')

plt.quiver(
    X, Y, U, V,
    color='red'
)

plt.xlabel("X-axis")
plt.ylabel("Y-axis")

plt.title("Gradient of f(x,y,z) = x² + y² + z²")

plt.axis('equal')
plt.grid(True)

plt.show()
```

### Application Problems

#### Application Problem 1: Temperature Distribution in a Metal Plate (Mechanical Engineering)

**Problem Statement:**

Consider a thin metal plate whose temperature distribution is described by the scalar field:

\[
T(x,y)=100e^{-\frac{x^2+y^2}{2}}
\]

where \(T\) is the temperature in degrees Celsius and \(x,y\) represent the coordinates in metres.

* **(i)** Determine the temperature gradient \(\nabla T(x,y)\).
* **(ii)** Visualize the temperature distribution using a contour plot.
* **(iii)** Visualize the temperature gradient using a vector plot.
* **(iv)** Identify the direction of maximum temperature increase and explain the direction of heat flow.

```{pyodide-python}
import numpy as np
import sympy as sp
import matplotlib.pyplot as plt

# Define symbolic variables
x, y = sp.symbols('x y')

# Temperature distribution
T = 100 * sp.exp(-(x**2 + y**2)/2)

# Calculate gradient
grad_T = [
    sp.diff(T, x),
    sp.diff(T, y)
]

print("Temperature Distribution:")
print(T)

print("\nTemperature Gradient:")
print("dT/dx =", grad_T[0])
print("dT/dy =", grad_T[1])

# Convert symbolic expressions into numerical functions
T_func = sp.lambdify((x, y), T, 'numpy')
grad_func = sp.lambdify((x, y), grad_T, 'numpy')

# Generate coordinate grid
values = np.linspace(-3, 3, 20)
X, Y = np.meshgrid(values, values)

# Evaluate temperature and gradient
Temp = T_func(X, Y)
U, V = grad_func(X, Y)

# Visualize temperature distribution and gradient
plt.figure(figsize=(8, 6))

contour = plt.contourf(
    X, Y, Temp,
    levels=20,
    cmap='inferno'
)

plt.colorbar(contour, label='Temperature (°C)')

plt.quiver(
    X, Y, U, V,
    color='white'
)

plt.xlabel("X (m)")
plt.ylabel("Y (m)")
plt.title("Temperature Distribution and Gradient")

plt.axis('equal')
plt.grid(True)

plt.show()
```

#### Application Problem 2: Electric Potential Distribution (Electronics and Communication Engineering)

**Problem Statement:**

Consider a two-dimensional region in which the electric potential is represented by:

\[
V(x,y)=V_0e^{-\frac{x^2+y^2}{2a^2}}
\]

where \(V_0\) is the maximum electric potential at the origin and \(a\) is a characteristic length parameter.

The electric field is related to the electric potential by:

\[
\vec{E}=-\nabla V
\]

* **(i)** Determine the partial derivatives of the electric potential with respect to \(x\) and \(y\).
* **(ii)** Calculate the electric field components.
* **(iii)** Visualize the electric potential distribution using a contour plot.
* **(iv)** Visualize the electric field using a vector plot and identify its direction.

```{pyodide-python}
import numpy as np
import sympy as sp
import matplotlib.pyplot as plt

# Define symbolic variables
x, y, V0, a = sp.symbols('x y V0 a', positive=True)

# Electric potential
V = V0 * sp.exp(-(x**2 + y**2)/(2*a**2))

# Calculate electric field E = -grad(V)
Ex = -sp.diff(V, x)
Ey = -sp.diff(V, y)

print("Electric Potential:")
print(V)

print("\nElectric Field Components:")
print("Ex =", Ex)
print("Ey =", Ey)

# Assign numerical values
V0_value = 100
a_value = 2

# Convert symbolic expressions into numerical functions
V_func = sp.lambdify(
    (x, y, V0, a), V, 'numpy'
)

E_func = sp.lambdify(
    (x, y, V0, a), (Ex, Ey), 'numpy'
)

# Generate coordinate grid
values = np.linspace(-5, 5, 20)
X, Y = np.meshgrid(values, values)

# Evaluate potential and electric field
Potential = V_func(X, Y, V0_value, a_value)

U, W = E_func(X, Y, V0_value, a_value)

# Visualize electric potential and electric field
plt.figure(figsize=(8, 6))

contour = plt.contourf(
    X, Y, Potential,
    levels=20,
    cmap='viridis'
)

plt.colorbar(contour, label='Electric Potential (V)')

plt.quiver(
    X, Y, U, W,
    color='white'
)

plt.xlabel("X-axis")
plt.ylabel("Y-axis")

plt.title("Electric Potential and Electric Field")

plt.axis('equal')
plt.grid(True)

plt.show()
```

#### Application Problem 3: Gradient-Based Optimization (Computer Science Engineering)

**Problem Statement:**

In optimization problems, a cost function is used to measure the error or performance of a system. Gradient descent is an optimization technique that updates variables in the direction opposite to the gradient to minimize the cost function.

Consider the cost function:

\[
J(x,y)=x^2+y^2
\]

The gradient is:

\[
\nabla J=2x\hat{i}+2y\hat{j}
\]

The gradient descent update equations are:

\[
x_{n+1}=x_n-\alpha\frac{\partial J}{\partial x}
\]

\[
y_{n+1}=y_n-\alpha\frac{\partial J}{\partial y}
\]

where \(\alpha\) is the learning rate.

* **(i)** Calculate the gradient of the cost function using SymPy.
* **(ii)** Implement the gradient descent algorithm using Python.
* **(iii)** Visualize the cost function using a contour plot.
* **(iv)** Plot the sequence of points generated by the gradient descent algorithm and observe how the solution approaches the minimum.

```{pyodide-python}
import numpy as np
import sympy as sp
import matplotlib.pyplot as plt

# Define symbolic variables
x, y = sp.symbols('x y')

# Define cost function
J = x**2 + y**2

# Calculate gradient
dJ_dx = sp.diff(J, x)
dJ_dy = sp.diff(J, y)

print("Cost Function:", J)
print("Gradient:", [dJ_dx, dJ_dy])

# Convert gradient into numerical functions
grad_func = sp.lambdify((x, y), [dJ_dx, dJ_dy], 'numpy')

# Initial point and learning rate
x_current = 4.0
y_current = 3.0
learning_rate = 0.1

# Store iteration points
path = [(x_current, y_current)]

# Gradient descent iterations
for i in range(20):

    gx, gy = grad_func(x_current, y_current)

    x_current = x_current - learning_rate * gx
    y_current = y_current - learning_rate * gy

    path.append((x_current, y_current))

path = np.array(path)

print("\nFinal Point:", path[-1])
print("Minimum Cost:", J.subs({
    x: path[-1, 0],
    y: path[-1, 1]
}))

# Generate contour plot
values = np.linspace(-5, 5, 100)
X, Y = np.meshgrid(values, values)

Z = X**2 + Y**2

plt.figure(figsize=(8, 6))

contour = plt.contourf(
    X, Y, Z,
    levels=25,
    cmap='viridis'
)

plt.colorbar(contour, label='Cost Function J(x,y)')

# Plot gradient descent path
plt.plot(
    path[:, 0],
    path[:, 1],
    'ro-',
    label='Gradient Descent Path'
)

plt.scatter(0, 0, color='white', marker='*',
            s=120, label='Minimum')

plt.xlabel("X")
plt.ylabel("Y")
plt.title("Gradient Descent Optimization")

plt.legend()
plt.grid(True)

plt.show()
```

### Additional Exercises

1. Find the gradient of the scalar field:

\[
f(x,y)=3x^2+2y^2
\]

Visualize the gradient vector field using Python.

2. Calculate and visualize the gradient of:

\[
f(x,y)=x^2-y^2
\]

Observe the direction of the gradient vectors in different regions.

3. Find the gradient of the three-dimensional scalar field:

\[
f(x,y,z)=x^2+y^2+z^2
\]

Evaluate the gradient at the point \((1,2,3)\).

4. Consider the temperature distribution:

\[
T(x,y)=50e^{-(x^2+y^2)}
\]

Determine and visualize the temperature gradient.

5. Given the electric potential:

\[
V(x,y)=x^2+y^2
\]

Determine the electric field \(\vec{E}=-\nabla V\) and visualize it.

6. Consider the cost function:

\[
J(x,y)=x^2+2y^2
\]

Calculate its gradient and implement a simple gradient descent algorithm to locate its minimum.

### Result and Discussion

Evaluated the gradient of scalar fields using symbolic differentiation with SymPy and numerical computations using NumPy. Visualized scalar distributions using contour plots and their corresponding gradient vector fields using Matplotlib. Investigated the applications of gradient in temperature distribution and heat transfer, electric potential and electric fields, and gradient-based optimization. The geometrical interpretation of the gradient as the direction of maximum increase of a scalar field was studied.

Link to collab file [Collab file :](https://colab.research.google.com/drive/1itZ06GzompoeeyuIfake23fZkA4TiHz_?usp=sharing)
