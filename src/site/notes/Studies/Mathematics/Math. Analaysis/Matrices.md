---
{"dg-publish":true,"permalink":"/studies/mathematics/math-analaysis/matrices/","tags":["Studies/Mathematics/Math_Analysis"],"dg-note-properties":{"tags":["Studies/Mathematics/Math_Analysis"]}}
---

A matrix is a rectangular array of numbers with $m$ rows and $n$ columns. Represented as $m\times n$.


$$A=(a_{ij})=\begin{pmatrix}a_{11}&a_{12}&\cdots&a_{1n}\\a_{21}&a_{22}&\cdots&a_{2n}\\\vdots&\vdots&\ddots&\vdots\\a_{m1}&a_{m2}&\cdots&a_{mn}\end{pmatrix}\in\mathbb{R}^{m\times n}$$
The entry $a_{ij}$ sits in row $i$, column $j$.
## Types
- Row and column matrices have order:
	- $1\times n$
	- $m\times 1$
- A square matrix zero matrix $O$ has every entry equal to $0$.
- A diagonal matrix has $a_{ij}=0$ for $i\neq j$, every number not in a place where $i$ and $j$ are equal is $0$.
- The identity $I$ is diagonal with every diagonal entry $1$.
- Upper/lower triangular matrices have zeroes below/above the diagonal.
- Symmetric means

# Matrix Operation
## Transposition
The transpose operation swaps a matrix’s rows and columns:
$$
(A^T)_{ij}=a_{ji}\\
(A^T)^T=A,~~~(A+B)^T=A^T+B^T,~~~(AB)^T=B^T A^T
$$
## Addition & Subtraction
To add and subtract matrices, they must both be the same size.
$$
(A±B)_{ij}=a_{ij}±b_{ij}
$$
Each point of the matrix is added or subtracted to its corresponding point on the other matrix.
## Trace
The trace of a matrix is the sum of all its diagonal entries:
$$
tr(A)=\sum_{i=1}^n a_{ii}
$$
## Multiplication
To multiply matrices, the number of columns in the first matrix must match the number of rows in the second. The multiplication of matrices is the dot product of each row in the first matrix with each column in the second matrix
$$
(AB)_{ij}=\sum_{k=1}^n a_{ik}b_{kj}
$$
Multiply each term in the first row of the first matrix by each corresponding term in the first column of the second matrix, this becomes the first term of the row of product matrix. Multiply each term in the first row of the first matrix by the second column of the second matrix, this becomes the second term in the first row of the product matrix.
Continue until all terms are fulfilled:
$$A=\begin{pmatrix}4&1\\2&3\end{pmatrix}, \qquad B=\begin{pmatrix}1&2\\0&1\end{pmatrix}$$
$$AB=\begin{pmatrix}4(1)+1(0)&4(2)+1(1)\\2(1)+3(0)&2(2)+3(1)\end{pmatrix}=\begin{pmatrix}4&9\\2&7\end{pmatrix}$$
