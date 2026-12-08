## Experiment 5: Evaluating and Visualizing Line Integrals (CO2)

### Aim

To evaluate the line integral of a vector field along a parametrized curve using Python and visualize the path and vector field.

### Theory & Computational Context

A line integral is used to calculate the work done by a force field when an object moves along a given path.

Consider a vector field

$$
\mathbf{F}(x,y,z)=P\mathbf{i}+Q\mathbf{j}+R\mathbf{k}
$$

and a parametrized curve

$$
\mathbf{r}(t)=x(t)\mathbf{i}+y(t)\mathbf{j}+z(t)\mathbf{k},
\quad a\leq t\leq b.
$$

The line integral is given by

$$
W=\int_C\mathbf{F}\cdot d\mathbf{r}
$$

or

$$
W=\int_a^b\mathbf{F}(\mathbf{r}(t))\cdot\mathbf{r}'(t)\,dt.
$$

Here,

- $\mathbf{F}(\mathbf{r}(t))$ is the vector field evaluated along the path.
- $\mathbf{r}'(t)$ is the tangent vector to the path.
- The dot product gives the component of the field in the direction of motion.
- The integral gives the total work done along the path.

**Python Libraries Used**

- `SymPy`: Substitutes the curve, differentiates and evaluates the integral.
- `NumPy`: Approximates the integral numerically.
- `Matplotlib`: Plots the parametrized curve and vector field.

### Algorithm

1. Import SymPy, NumPy and Matplotlib.
2. Define the vector field and parametrized curve.
3. Substitute the curve into the vector field.
4. Differentiate the curve to obtain the tangent vector.
5. Calculate the dot product of the field and tangent vector.
6. Integrate the resulting expression over the given interval.
7. Approximate the integral using the trapezoidal rule.
8. Plot the parametrized curve and vector field.

### Case Study

Evaluate the line integral of the vector field

$$
\mathbf{F}(x,y,z)=xy\mathbf{i}+yz\mathbf{j}+zx\mathbf{k}
$$

along the curve

$$
\mathbf{r}(t)=\sin t\mathbf{i}+\cos t\mathbf{j}+t\mathbf{k},
\quad 0\leq t\leq\pi.
$$

### Python Program

```{pyodide-python}
import sympy as sp
import numpy as np
import matplotlib.pyplot as plt

# Step 1: Define symbolic variables
x, y, z, t = sp.symbols('x y z t')

# Step 2: Define the vector field
F = sp.Matrix([x*y, y*z, z*x])

# Step 3: Define the parametrized curve
r = sp.Matrix([sp.sin(t), sp.cos(t), t])

# Step 4: Substitute the curve into the vector field
F_r = F.subs({x: r[0], y: r[1], z: r[2]})

# Step 5: Find the tangent vector
dr = sp.diff(r, t)

# Step 6: Calculate the dot product
integrand = sp.simplify(F_r.dot(dr))

# Step 7: Evaluate the line integral
exact_value = sp.integrate(integrand, (t, 0, sp.pi))

print("Vector field along the curve =", F_r)
print("Tangent vector =", dr)
print("Integrand =", integrand)
print("Exact line integral =", exact_value)
print("Approximate value =", float(exact_value))

# Step 8: Verify using numerical integration
t_values = np.linspace(0, np.pi, 300)
function = sp.lambdify(t, integrand, 'numpy')
numerical_value = np.trapz(function(t_values), t_values)

print("Numerical line integral =", numerical_value)

# Step 9: Evaluate the vector field along the curve
X = np.sin(t_values)
Y = np.cos(t_values)
Z = t_values

U = X * Y
V = Y * Z
W = Z * X

# Step 10: Plot the curve and vector field
fig = plt.figure(figsize=(8, 5))
ax = fig.add_subplot(111, projection='3d')

# Plot the parametrized curve
ax.plot(X, Y, Z, color='red',
        linewidth=2, label='Particle Path')

# Plot vector field arrows along the curve
ax.quiver(X[::25], Y[::25], Z[::25],
          U[::25], V[::25], W[::25],
          color='blue', length=0.2,
          normalize=True)

ax.set_title("Vector Field Along a Parametrized Curve")
ax.set_xlabel("X")
ax.set_ylabel("Y")
ax.set_zlabel("Z")
ax.legend()

plt.show()
```

### Observation and Interpretation

The line integral is evaluated using

$$
W=\int_0^\pi
\mathbf{F}(\mathbf{r}(t))\cdot\mathbf{r}'(t)\,dt.
$$

- The red curve represents the path followed by the particle.
- The blue arrows represent the vector field along the path.
- The tangent vector gives the direction of motion.
- The dot product measures the component of the vector field in the direction of motion.
- The line integral gives the total work done along the path.

The exact and numerical values should be approximately equal. A small difference may occur due to numerical approximation.

### Engineering Applications

#### Application 1: Work Done by a Force Field on a Moving Particle (Mechanical Engineering)

**Problem Statement**

A particle moves along the curve

$$
\mathbf{r}(t)=t\mathbf{i}+t^2\mathbf{j}+t^3\mathbf{k},
\quad 0\leq t\leq 1.
$$

The force acting on the particle is

$$
\mathbf{F}(x,y,z)
=2xy\mathbf{i}+(x^2-y^2)\mathbf{j}+z\mathbf{k}.
$$

Determine the work done by the force along the given path.

**Python Program**

```{pyodide-python}
import sympy as sp

# Define symbolic variables
t, x, y, z = sp.symbols('t x y z')

# Define the force field
F = sp.Matrix([2*x*y, x**2 - y**2, z])

# Define the path
r = sp.Matrix([t, t**2, t**3])

# Substitute the path into the force field
F_r = F.subs({x: r[0], y: r[1], z: r[2]})

# Find the tangent vector
dr = sp.diff(r, t)

# Calculate the integrand
integrand = sp.expand(F_r.dot(dr))

# Calculate the work done
work = sp.integrate(integrand, (t, 0, 1))

print("Force along the path =", F_r)
print("Tangent vector =", dr)
print("Integrand =", integrand)
print("Work done =", work)
```

**Visualization of Force Field Along the Particle's Path**

The following program plots the path followed by the particle and the force vectors acting on it.

```{pyodide-python}
import numpy as np
import matplotlib.pyplot as plt

# Generate values of the parameter
t_values = np.linspace(0, 1, 10)

# Coordinates of the particle's path
X = t_values
Y = t_values**2
Z = t_values**3

# Force components along the path
U = 2 * X * Y
V = X**2 - Y**2
W = Z

# Create 3D plot
fig = plt.figure(figsize=(7, 5))
ax = fig.add_subplot(111, projection='3d')

# Plot the particle's path
ax.plot(X, Y, Z, color='red',
        linewidth=2, label='Particle Path')

# Plot force vectors
ax.quiver(X, Y, Z, U, V, W,
          color='blue', length=0.15,
          normalize=True)

ax.set_title("Force Field Along Particle's Path")
ax.set_xlabel("X")
ax.set_ylabel("Y")
ax.set_zlabel("Z")
ax.legend()

plt.show()
```

**Observation and Interpretation**

The work done by the force field is

$$
W=\frac{7}{6}.
$$

- The red curve represents the path followed by the particle.
- The blue arrows represent the force acting on the particle at different points.
- The direction of each arrow indicates the direction of the force.
- The line integral calculates the total work done by the force along the path.

**Engineering Relevance:** Line integrals are used in mechanics to calculate work done by variable forces along a path.

#### Application 2: Work Done by an Electric Field on a Moving Charge (ECE)

**Problem Statement**

Consider an electric field

$$
\mathbf{E}(x,y,z)
=yz\mathbf{i}+xz\mathbf{j}+xy\mathbf{k}.
$$

A charged particle moves along the path

$$
\mathbf{r}(t)=t\mathbf{i}+t^2\mathbf{j}+t^3\mathbf{k},
\quad 0\leq t\leq 1.
$$

Determine the line integral of the electric field along the given path.

**Python Program**

```{pyodide-python}
import sympy as sp

# Define symbolic variables
t, x, y, z = sp.symbols('t x y z')

# Define the electric field
E = sp.Matrix([y*z, x*z, x*y])

# Define the path
r = sp.Matrix([t, t**2, t**3])

# Substitute the path into the electric field
E_r = E.subs({x: r[0], y: r[1], z: r[2]})

# Find the tangent vector
dr = sp.diff(r, t)

# Calculate the integrand
integrand = sp.expand(E_r.dot(dr))

# Calculate the line integral
work = sp.integrate(integrand, (t, 0, 1))

print("Electric field along the path =", E_r)
print("Tangent vector =", dr)
print("Integrand =", integrand)
print("Line integral =", work)
```

**Visualization of Electric Field Along the Particle's Path**

The following program plots the particle's path and the electric field vectors along it.

```{pyodide-python}
import numpy as np
import matplotlib.pyplot as plt

# Generate values of the parameter
t_values = np.linspace(0, 1, 10)

# Coordinates of the particle's path
X = t_values
Y = t_values**2
Z = t_values**3

# Electric field components along the path
U = Y * Z
V = X * Z
W = X * Y

# Create 3D plot
fig = plt.figure(figsize=(7, 5))
ax = fig.add_subplot(111, projection='3d')

# Plot the particle's path
ax.plot(X, Y, Z, color='red',
        linewidth=2, label='Particle Path')

# Plot electric field vectors
ax.quiver(X, Y, Z, U, V, W,
          color='green', length=0.15,
          normalize=True)

ax.set_title("Electric Field Along Particle's Path")
ax.set_xlabel("X")
ax.set_ylabel("Y")
ax.set_zlabel("Z")
ax.legend()

plt.show()
```

**Observation and Interpretation**

The electric field is the gradient of the scalar potential function

$$
\phi(x,y,z)=xyz.
$$

Therefore, the field is conservative.

The line integral is

$$
\int_C\mathbf{E}\cdot d\mathbf{r}
=
\phi(1,1,1)-\phi(0,0,0)=1.
$$

- The red curve represents the path followed by the particle.
- The green arrows represent the electric field at different points along the path.
- The arrows indicate the direction of the electric field.
- The line integral gives the work done by the electric field per unit charge along the path.

**Engineering Relevance:** Line integrals are used in electrical engineering to calculate work per unit charge and potential differences associated with electric fields. For a charge $q$, the work done by the electric field is $q\int_C\mathbf{E}\cdot d\mathbf{r}$.

### Additional Exercises

1. Evaluate the line integral of

   $$\mathbf{F}=x\mathbf{i}+y\mathbf{j}$$

   along the straight line from $(0,0)$ to $(1,1)$.

2. Find the work done by

   $$\mathbf{F}=y\mathbf{i}+x\mathbf{j}$$

   along the curve

   $$\mathbf{r}(t)=t\mathbf{i}+t^2\mathbf{j},\quad 0\leq t\leq 1.$$

3. Modify the main program by changing the parametrized curve and observe how the line integral is evaluated.

### Result

Evaluated the line integral of a vector field along a parametrized curve using SymPy, verified the result numerically using NumPy's trapezoidal rule, and visualized the path and vector field using Matplotlib. Also explored applications of line integrals in calculating work done by force and electric fields.

Link to the collab [Collab link:](https://colab.research.google.com/drive/1bpwAkT1AqIilL1LJhUGLqP37wJcgLQgT?usp=sharing)

