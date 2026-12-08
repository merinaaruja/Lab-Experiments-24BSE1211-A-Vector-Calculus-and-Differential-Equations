## Experiment 4: Evaluating and Visualizing Divergence and Curl of a Vector Field (CO1)

### Aim
To calculate the divergence and curl of a vector field using Python and visualize the vector field and its curl.

### Theory & Computational Context

A vector field assigns a vector to every point in a region of space. For example, the velocity of a moving fluid can be represented by a vector field.

Consider a three-dimensional vector field:

$$
\mathbf{F}(x,y,z)=P\mathbf{i}+Q\mathbf{j}+R\mathbf{k}
$$

**1. Divergence ($\nabla \cdot \mathbf{F}$)**

Divergence measures how much a vector field spreads out from or converges towards a point.

$$
\nabla \cdot \mathbf{F}
=
\frac{\partial P}{\partial x}
+
\frac{\partial Q}{\partial y}
+
\frac{\partial R}{\partial z}
$$

- Positive divergence: The point behaves like a source.
- Negative divergence: The point behaves like a sink.
- Zero divergence: There is no net outward flow locally.

**2. Curl ($\nabla \times \mathbf{F}$)**

Curl measures the tendency of a vector field to rotate around a point.

$$
\nabla \times \mathbf{F}
=
\left(\frac{\partial R}{\partial y}-\frac{\partial Q}{\partial z}\right)\mathbf{i}
+
\left(\frac{\partial P}{\partial z}-\frac{\partial R}{\partial x}\right)\mathbf{j}
+
\left(\frac{\partial Q}{\partial x}-\frac{\partial P}{\partial y}\right)\mathbf{k}
$$

- Zero curl: The field is irrotational.
- Non-zero curl: The field has a rotational tendency.

**Python Libraries Used**

- `SymPy`: To calculate partial derivatives, divergence and curl.
- `NumPy`: To generate points in a three-dimensional grid.
- `Matplotlib`: To visualize vector fields using 3D arrows.

### Algorithm

1. Import the required Python libraries.
2. Define the symbolic variables $x$, $y$ and $z$.
3. Define the components $P$, $Q$ and $R$ of the vector field.
4. Calculate divergence using partial derivatives.
5. Calculate the three components of curl.
6. Generate a three-dimensional grid of points using NumPy.
7. Evaluate the vector field and curl at the grid points.
8. Plot the original vector field and its curl using 3D arrows.

### Case Study

Consider the vector field:

$$
\mathbf{F}=xy\mathbf{i}+yz\mathbf{j}+zx\mathbf{k}
$$

Find its divergence and curl and visualize both vector fields in the region $[-1,1]^3$.

### Python Program

```{pyodide-python}
import sympy as sp
import numpy as np
import matplotlib.pyplot as plt

# Step 1: Define symbolic variables
x, y, z = sp.symbols('x y z')

# Step 2: Define the vector field components
P = x*y
Q = y*z
R = z*x

# Step 3: Calculate divergence
div_F = sp.diff(P, x) + sp.diff(Q, y) + sp.diff(R, z)

# Step 4: Calculate curl
curl_F = (
    sp.diff(R, y) - sp.diff(Q, z),
    sp.diff(P, z) - sp.diff(R, x),
    sp.diff(Q, x) - sp.diff(P, y)
)

print("Divergence of F =", div_F)
print("Curl of F =", curl_F)

# Step 5: Convert symbolic expressions into numerical functions
F_function = sp.lambdify(
    (x, y, z), (P, Q, R), 'numpy'
)

curl_function = sp.lambdify(
    (x, y, z), curl_F, 'numpy'
)

# Step 6: Generate a 3D grid
points = np.linspace(-1, 1, 4)
X, Y, Z = np.meshgrid(points, points, points)

# Step 7: Evaluate the vector field and curl
U, V, W = F_function(X, Y, Z)
CU, CV, CW = curl_function(X, Y, Z)

# Step 8: Visualize the vector field and its curl
fig = plt.figure(figsize=(12, 5))

ax1 = fig.add_subplot(121, projection='3d')
ax1.quiver(X, Y, Z, U, V, W, color='blue')
ax1.set_title("Original Vector Field")
ax1.set_xlabel("X")
ax1.set_ylabel("Y")
ax1.set_zlabel("Z")

ax2 = fig.add_subplot(122, projection='3d')
ax2.quiver(X, Y, Z, CU, CV, CW, color='red')
ax2.set_title("Curl of Vector Field")
ax2.set_xlabel("X")
ax2.set_ylabel("Y")
ax2.set_zlabel("Z")

plt.tight_layout()
plt.show()
```

### Observation and Interpretation

For the given vector field,

$$
\mathbf{F}=xy\mathbf{i}+yz\mathbf{j}+zx\mathbf{k}
$$

The divergence is:

$$
\nabla\cdot\mathbf{F}=x+y+z
$$

The curl is:

$$
\nabla\times\mathbf{F}
=-y\mathbf{i}-z\mathbf{j}-x\mathbf{k}
$$

**Interpretation:**

- Divergence is a scalar quantity. Its value changes with the position $(x,y,z)$.
- Curl is a vector quantity. It describes the local rotational tendency of the field.
- The first plot represents the original vector field.
- The second plot represents the curl vector field.

### Engineering Applications

#### Application 1: Fluid Flow in a Pipe (Mechanical Engineering)

Consider the velocity field of a fluid:

$$
\mathbf{V}=-y\mathbf{i}+x\mathbf{j}+0\mathbf{k}
$$

Find its divergence and curl.

```{pyodide-python}
import sympy as sp

x, y, z = sp.symbols('x y z')

# Velocity field
P = -y
Q = x
R = 0

# Divergence
div_V = sp.diff(P, x) + sp.diff(Q, y) + sp.diff(R, z)

# Curl
curl_V = (
    sp.diff(R, y) - sp.diff(Q, z),
    sp.diff(P, z) - sp.diff(R, x),
    sp.diff(Q, x) - sp.diff(P, y)
)

print("Divergence =", div_V)
print("Curl =", curl_V)
```

**Interpretation:**

- Divergence is zero, indicating that the flow is incompressible.
- Curl is $(0,0,2)$, indicating rotation about the z-axis.

#### Application 2: Magnetic Field Around a Current-Carrying Wire (ECE)

A long straight wire carrying current produces a circular magnetic field around the wire.

The magnetic field is given by:

$$
\mathbf{B}=
-\frac{k y}{x^2+y^2}\mathbf{i}
+
\frac{k x}{x^2+y^2}\mathbf{j}
$$

where

$$
k=\frac{\mu_0 I}{2\pi}
$$

For points away from the wire $(x^2+y^2\neq 0)$, calculate divergence and curl.

```{pyodide-python}
import sympy as sp

x, y, z, k = sp.symbols('x y z k')

# Magnetic field components
P = -k*y/(x**2 + y**2)
Q = k*x/(x**2 + y**2)
R = 0

# Divergence
div_B = sp.simplify(
    sp.diff(P, x) + sp.diff(Q, y) + sp.diff(R, z)
)

# Curl
curl_B = (
    sp.simplify(sp.diff(R, y) - sp.diff(Q, z)),
    sp.simplify(sp.diff(P, z) - sp.diff(R, x)),
    sp.simplify(sp.diff(Q, x) - sp.diff(P, y))
)

print("Divergence =", div_B)
print("Curl =", curl_B)
```

**Interpretation:**

- Divergence is zero away from the wire, consistent with the absence of magnetic monopoles.
- Curl is zero away from the wire in this idealized model.
- The magnetic field circulates around the current-carrying wire. The current produces a concentrated curl along the wire itself.

### Additional Exercises

1. Find the divergence and curl of

   $$\mathbf{F}=x\mathbf{i}+y\mathbf{j}+z\mathbf{k}.$$

2. Find the divergence and curl of

   $$\mathbf{F}=-y\mathbf{i}+x\mathbf{j}.$$

3. Find the divergence and curl of

   $$\mathbf{F}=x^2\mathbf{i}+y^2\mathbf{j}+z^2\mathbf{k}.$$

4. Modify the Python program to calculate the divergence and curl of a vector field of your choice.

### Result

Calculated the divergence and curl of a three-dimensional vector field using SymPy and visualized the original vector field and its curl using NumPy and Matplotlib. Also explored applications of divergence and curl in fluid flow and magnetic fields.
