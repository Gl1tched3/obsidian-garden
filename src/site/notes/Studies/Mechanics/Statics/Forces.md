---
{"dg-publish":true,"permalink":"/studies/mechanics/statics/forces/","tags":["Studies/Mechanics/Statics"],"dg-note-properties":{"tags":["Studies/Mechanics/Statics"]}}
---

A force

<div class="transclusion internal-embed is-loaded"><a class="markdown-embed-link" href="/studies/mathematics/math-analaysis/vectors/#vector-functions" aria-label="Open link"><svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="svg-icon lucide-link"><path d="M10 13a5 5 0 0 0 7.54.54l3-3a5 5 0 0 0-7.07-7.07l-1.72 1.71"></path><path d="M14 11a5 5 0 0 0-7.54-.54l-3 3a5 5 0 0 0 7.07 7.07l1.71-1.71"></path></svg></a><div class="markdown-embed">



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

</div></div>

# Resolution of Forces
## Geometry Rules
Forces can be resolved using the parallelogram and triangle rules. Forces connected by their tails and acting upon the same object can be resolved using this rule.
The formula for resolving these vectors is:
$$
R^2=A^2+B^2+2AB\cos \theta
$$
**Where:**
- R is the Resultant Force
- A is Force A
- B is Force B
- And $\theta$ is the angle between them put into $180-\theta$ 
	- The reason why is because we take the angle opposite the original after we connect the forces head to tail *(They were previously connected tail to tail.)*
