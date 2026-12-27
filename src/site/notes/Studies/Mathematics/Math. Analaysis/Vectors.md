---
{"dg-publish":true,"permalink":"/studies/mathematics/math-analaysis/vectors/","tags":["Studies/Mathematics/Math_Analysis"],"dg-note-properties":{"tags":["Studies/Mathematics/Math_Analysis"]}}
---

# Scalar
A scalar is a function/quantity with magnitude and no measurable direction. Scalars are always values which can’t be plotted or represented on a graph.
# Vector
A vector is a function/quantity with both magnitude and measurable direction. The standard notation of a vector is:
$$
\vec{A}= x_{A}i + y_{A}j + z_{A}k
$$
To find the magnitude of a vector, this formula is used:
$$
\|v\|=\sqrt{ x^2+y^2+z^2 }
$$
## Unit Vector
A unit vector is a vector with a total magnitude fixed at 1, it only shows the direction of a certain vector. To find a unit vector, the vector is divided by its magnitude, to produce a vector of the same direction, but total magnitude of 1.
$$
\hat v=\frac{v}{\|v\|}
$$
## Time Position Vectors
A vector can sometimes be a function which changes with respect to time, tracing the different points the vector reaches can produce a curve in real space.
These are represented as:
$$
r(t)=x(t)i+y(t)j+z(t)k
$$
Where:
- $r(t)$ is the position vector
- $x(t)$ is the value of the vector on the x axis with respect to time.
- $y(t)$ is the value of the vector on the y axis with respect to time.
- $z(t)$ is the value of the vector on the z axis with respect to time.

The differentials of a position vector can show a few things:
- The speed at which this position vector changes can be represented by its velocity $r’(t)$.
- The rate at which the speed of the position vector changes can be represented by its acceleration $r’’(t)$. 
# Vector Functions
## Vector Addition
The addition of two or more vectors to create a new larger vector which is the sum of both.
$$
\vec A=x_{a}i+y_{a}j+z_{a}k
$$
$$
\vec B = x_{b}i+y_{b}j+z_{b}k
$$
$$
\vec A+ \vec B = (x_{a}+x_{b})i + (y_{a}+y_{b})j + (z_{a}+z_{b})k
$$
## Vector Subtraction
The subtraction of two or more vectors to create a smaller vector which is the difference of the two.

$$
\vec A=x_{a}i+y_{a}j+z_{a}k
$$
$$
\vec B = x_{b}i+y_{b}j+z_{b}k
$$
$$
\vec A - \vec B = (x_{a}-x_{b})i + (y_{a}-y_{b})j + (z_{a}-z_{b})k
$$
## Vector Multiplication
### Scalar Multiplication
Multiplying a vector by a scalar quantity (A single unit or value) multiplied all the directional values of that vector ($i,j,k$ etc.) to produce a new vector in the same direction but with a greater magnitude.
$$
\vec{A}=x_{A}i + y_{A}j + z_{A}k
$$
$$
\vec{A}*2 = 2*(x_{A}i + y_{A}j + z_{A}k)
$$
$$
\vec{A}*2 = 2x_{A}i + 2y_{A}j + 2z_{A}k
$$
### Vector Multiplication
#### Dot-Product - Scalar Product
The dot product of a vector represents how closely two vectors point in direction. This combines their lengths and turns them into a single scalar.
The sign of the resulting scalar tells the nature of similarity between their directions.
- Positive $>0$ is acute, less than 90 degrees.
- 0 is perpendicular, angle is exactly 90 degrees.
- Negative $<0$ is obtuse, angle is greater than 90 degrees.
**Formula:**
$$
\vec A \cdot \vec B = \|A\| \|B\|  \cos \theta
$$
An alternative is:
$$
\vec{A} \cdot \vec{B} = x_{a}x_{b} + y_{a}y_{b}
$$
Therefore:
$$
x_{a}x_{b} + y_{a}y_{b}=\|A\| \|B\|  \cos \theta
$$
#### Cross-Product
The cross product of two vectors produces a new vector in a direction perpendicular to both of them. The cross product of two parallel vectors is 0 and the cross product of two vectors in opposite directions is 0.
**Magnitude Formula:**
$$
\|\vec{A} \times \vec{B}\| = \|A\|\|B\|\sin \theta
$$
# Vector Calculus
## Fields
- A **Scalar Field** assigns a number to every point in three dimensional space, like a temperature field.
$$
f(x,y,z)
$$
- A **Vector Field** assigns a vector to every point in space.
$$
F(x,y,z)=P(x,y,z)i+Q(x,y,z)j+R(x,y,z)k
$$
Vector calculus is calculus for these objects. It describes how fields change in space, and how to add them up over curves, surfaces and regions.
### Del $\nabla$
The del operator is a differential operator, a rule that takes the derivative of whatever it is placed next to. 


$$\nabla=\mathbf{i}\frac{\partial}{\partial x}+\mathbf{j}\frac{\partial}{\partial y}+\mathbf{k}\frac{\partial}{\partial z}$$

Gradient, divergence and curl are $\nabla$ applied to a scalar field, dotted with a vector field, and crossed with a vector field respectively.
## Vector Differentiation
For a position vector $r(t)=x(t)i+y(t)j+z(t)k$ tracing a curve;
$$
\frac{dr}{dt}=\lim_{ h \to 0 } \frac{r(t+h)-r(t)}{h}=x’(t)i+y’(t)j+z’(t)k
$$
The differentiation is component wise. $r’(t)$ is tangent to the curve; it is the velocity, $|r’|$ is the speed, and $r’’$ is the acceleration.

For differentiating products, the standard product rule of differentiation applies.

For the functions $u(t)$, $v(t)$ and scalar  $\varphi(t)$:
$$
\frac{d}{dt}(\varphi u)=\varphi’u+\varphi u’ \\
\frac{d}{dt}(u\cdot v)=u’\cdot v+u \cdot v’ \\
\frac{d}{dt}(u\times v)=u’\times v+u\times v’
$$
### Gradient
The Gradient of a scalar field determines the direction of its steepest increase. 
It is the simple application of $\nabla$ to a scalar field which returns a vector field, the vectors in the field point in the direction of steepest increase.


$$\nabla f=\frac{\partial f}{\partial x}\mathbf{i}+\frac{\partial f}{\partial y}\mathbf{j}+\frac{\partial f}{\partial z}\mathbf{k}$$

### Divergence
Divergence measures the net outflow of a field from any given point, per unit volume. How much the field spreads out from a point
- If a field flows more away from a point than towards it, the divergence is positive.
- If a filed flows more towards a point than away from it, the divergence is negative.
It is the dot product application of $\nabla$ to a vector field which returns a scalar field:
$$
\nabla \cdot F=\frac{\delta P}{\delta x}+\frac{\delta Q}{\delta y}+\frac{\delta R}{\delta z}
$$
### Curl
Curl measures the local rotation of a field at a point, how much the field circulates around that point, and about which axis.
It is the cross product application of $\nabla$ to a vector field, which returns a vector field:

$$\nabla\times\mathbf{F}=\begin{vmatrix}\mathbf{i}&\mathbf{j}&\mathbf{k}\\ \partial_x&\partial_y&\partial_z\\ P&Q&R\end{vmatrix}=(R_y-Q_z)\mathbf{i}+(P_z-R_x)\mathbf{j}+(Q_x-P_y)\mathbf{k}$$
## Vector Integration
Integrating a vector function of one variable is also done component wise:
$$
\int r(t)dt=\left( \int x dt \right)i+\left( \int y dt \right)j+\left( \int zdt \right)k +C
$$
where $C$ is a constant vector. Definite integrals work the same way usually used to recover velocity and then position from a given acceleration.
### Line Integrals
#### Scalar Line Integral
A scalar integral accumulates a total quantity along a curve within a scalar field. It is the summation of all the quantities along the path of the curve.
$$
\int_C f\,ds=\int_a^b f(\mathbf{r}(t))\,|\mathbf{r}'(t)|\,dt
$$
**Steps**
- Parameterise $C$ as $r(t)=x(t)i+y(t)j+z(t)k$
- Find the derivative of $r(t)$, differentiate component wise.
- Find speed of $r(t)$ as $|r’(t)|$.
- Replace $z,y,z$ in the scalar function with their parametric expressions as found in step 1.
- Evaluate the definite integral.
	$f(r(t))|r’(t)|$ The parametrised position vectors substituted into the scalar function multiplied by the speed.
#### Vector Line Integral
A vector integral accumulates a measure of how much every vector in a vector field points in the same direction of the curve being travelled along. 
It evaluates the size of the component of each vector that points in the same direction as the curve.
- A strong vector pointing along the path of the curve contributes a large amount.
- A weak vector pointing along the path of the curve contributes a small amount.
- A vector perpendicular to the path contributes nothing.
- A vector pointing against the direction of travel contributes a negative amount.
### Surface Integrals
A surface integral divides $S$ in small pieces, multiplies the field’s value on each patch by the patch’s size and adds them up. The size element has gone from a length of a curve to an area of a surface.
#### Scalar Surface Integral
This measures the total of a quantity spread over a surface. With a position vector with two parameters, there can be multiple values along an axis at once independent of one another, allowing for a surface to be created of effectively infinite points.
**Steps:**
- Parametrise the surface
- Determine the tangent vectors $r_{u},r_{v}$ and their cross product $r_{u}\times e_{v}$
- Substitute $x(u,v),y(u,v),z(u,v)$ into the scalar field
- Integrate over $D$ as an ordinary double integral
- 