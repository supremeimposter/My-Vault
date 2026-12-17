---
pdf:
module:
lecture:
date: 2024-05-10T16:41:00
version:
  - LA-24
last-revision:
notes-taken: false
tags:
  - LinearAlgebra
---
# Eigen Values and Eigen Vectors

When a matrix $A$ is multiplied by a vector $x$, then are certain possibilities,


1. The vector gets transformed into a new vector.
$$
Ax = b
$$

![[Eigen Values and Eigen Vectors-20240510164558947.webp]]


2. The vector remains in the same direction i.e. the vector is scaled (shrunk or stretched or reversed or remains the same).
$$
Ax = \lambda x
$$

![[Eigen Values and Eigen Vectors-20240510164620740.webp]]


The vector $x$ which remains in the same direction after multiplying with $A$ is called the eigen vector of the matrix $A$. The value $\lambda$ associated with the eigen vector is called the eigen value.

$\lambda$ can be $0$ i.e. $Ax = 0 x$ meaning that the eigen vector is in null space.
Eigen vectors are non-zero vectors by definition.

> [!observation] 
> Eigen vectors makes sense only for square matrices.
> 
> $$
> \underset{m \times n}{A} \cdot \underset{n \times 1}{x} = \lambda \cdot \underset{m \times 1}{x}
> $$
> The vector $x$ on LHS $\in \mathbb{R}^n$, but the resultant vector $x$ on RHS $\in \mathbb{R}^m$. Hence $m = n$ i.e. $A$ is a square matrix.

Identity matrix of any vector space $n$ can have infinitely many eigen vectors, but there are only $n$ LI eigen vectors that can span the entire vector space $\mathbb{R}^n$.
$$
\begin{bmatrix}
1&0&0&\dots&0 \\
0&1&0&\dots&0 \\
0&0&1&\dots&0 \\
\vdots&\vdots&\vdots&\ddots&\vdots \\
0&0&0&\dots&1
\end{bmatrix}
\begin{bmatrix}
a \\
b \\
c \\
\vdots \\
d
\end{bmatrix} = 
\begin{bmatrix}
a \\
b \\
c \\
\vdots \\
d
\end{bmatrix}
$$

> [!interesting] 
> There are infinitely many eigen vectors for any matrix.

If $x$ is an eigen vector for a matrix $A$, then any non-zero multiple of eigen vector $x$ is also an eigen vector for the same matrix $A$, with $\lambda$ being the eigen value.

If $x$ is an eigen vector or $A$, then 
$$
Ax = \lambda x
$$
If $kx$, where $k \in \mathbb{R} - \{0\}$ is a eigen vector of $A$, then 
$$
\begin{equation}
\begin{split}
A (kx) &= k \; Ax\\
&= k \; \lambda x\\
&= \lambda \; (kx)
\end{split}
\end{equation}
$$

## Characteristic Equation

Since both the eigen values and eigen vectors are unknown in the equation $Ax=\lambda x$, characteristic equation is solved to find $\lambda$ and $x$.
$$
\begin{equation} 
\begin{split}
Ax &= \lambda x\\
Ax - \lambda x &= 0\\
(A - \lambda \mathcal{I})\; x &= 0\\
\end{split}
\end{equation}
$$
Since $\lambda$ is a scalar, it is multiplied with identity matrix $\mathcal{I}$ to represent it as a matrix.
In the above homogenous system, only non-trivial solution is possible, since eigen vector $x$ is a non-zero vector i.e. $\exists c_{i} \not= 0$ in $x$. Hence the columns of $(A - \lambda \mathcal{I})$ are LD.

Since the columns of $(A - \lambda \mathcal{I})$ are LD,
$$
\begin{equation}
\mid A - \lambda \mathcal{I} \mid\; = 0
\end{equation}
$$
The above characteristic equation can be solved to obtain the eigen vector $\lambda$ and then $\lambda$ can be substituted back in $(A - \lambda \mathcal{I})\; x = 0$ to obtain the eigen value $x$. 

Since $\mid A - \lambda \mathcal{I} \mid\; = 0$, rank $(A - \lambda \mathcal{I}) \lt n$ and at least one free variable always exists. There are always infinitely many solutions to $(A - \lambda \mathcal{I})\; x = 0$

> [!caution] 
> Matrix $A$ and $(A - \lambda \mathcal{I})$ are not the same.
> To solve for $\lambda$, $(A - \lambda \mathcal{I})$ does not have to be in echelon form.

For a matrix of order $n$ there are only $n$ eigen values (whether distinct or repeating).
The degree of the characteristic equation is the order of the given matrix.

![[Eigen Values and Eigen Vectors-20240511093730179.webp|Solve eigen value problem for $n \times n$ problem]]

> [!theorem]
> If $\lambda_{1}$ and $\lambda_{2}$ are distinct eigen values, then the corresponding eigen vectors $e_{1}$ and $e_{2}$ are linearly independent.
> If $\lambda_{1} \not= \lambda_{2}$, then $e_{1} \not= k \; e_{2}$, where $k \in \mathbb{R}$

1. Determinant of any matrix is the product of all the eigen values.
$$
|A| = \lambda_{1} . \lambda_{2} \dots \lambda n
$$
2. Trace (sum of elements in main diagonal) of a matrix is the sum of eigen values.
$$
\text{Trace}(A) = \lambda_{1} + \lambda_{2} + \dots + \lambda_{n}
$$

> [!observation] 
> A characteristic polynomial equation can be used to obtain many information about the matrix,
> $$
> p(\lambda) = \lambda (\lambda - 2) (\lambda - 3)^2
> $$
> 1. Eigen values = $\{0, 2, 3, 3\}$
> 2. Dimension of the matrix = sum of powers = $1+1+2 = 4$
> 3. Determinant of the matrix = Product of eigen values = $0$
> 4. Trace of the matrix = Sum of eigen values = $8$

If the columns of a matrix $A$ are linearly dependent i.e. $A$ is singluar, then one of the eigen values must be $0$, which is different from the matrix $(A - \lambda \mathcal{L})$


## Linearly independent Eigen vectors

Consider the characteristic equation in which eigen values are repeating,
$$
(\lambda - \lambda_{1})^{m_{1}} (\lambda - \lambda_{2})^{m_{2}} \dots (\lambda - \lambda_{k})^{m_{k}} = 0
$$
- At least $k$ LI eigen vectors, since there are $k$ distinct eigen values
- Atmost $(m_{1} + m_{2} + \dots + m_{n})$ number of LI eigen vectors 

For $\lambda = \lambda_{1}$, there are at most $m_{1}$ LI eigen vectors
For $\lambda = \lambda_{2}$, there are at most $m_{2}$ LI eigen vectors
$\vdots$
For $\lambda = \lambda_{k}$, there are at most $m_{k}$ LI eigen vectors

For every eigen value $\lambda$,
1. Geometric Multiplicity: No of LI eigen vectors corresponding to $\lambda$
2. Arithmetic Multiplicity: No of times $\lambda$ is repeating

Consider the eigen value $(\lambda - \lambda_{k})^{p}$, which repeats $p$ times, there can be only atmost $p$ LI eigen vectors corresponding to $\lambda = \lambda_{k}$, hence
$$
\text{GM} \le \text{AM}
$$
No of LI eigen vectors corresponding to $\lambda_{m}$ is same as nullity of the matrix $(A - \lambda_{m} \mathcal{I})\;x = 0$ (similar to solution to guassian elimination).

> [!summary] 

**Case 1**: All $\lambda$'s are distinct. 
There is a corresponding eigen vector for every $\lambda$. 
There are exactly $n$ LI eigen vectors.
There are no repeating eigen values i.e. $\text{AM} = 1$
Every eigen value has only one LI eigen vector corresponding to it i.e. $\text{GM} = 1$
$$
\text{AM} = \text{GM}
$$

**Case 2**: Some or all of the $\lambda$'s are repeating. 
Some eigen values may repeat i.e. $\text{GM} \gt 1$
For every repeating eigen value, there are at most $\text{AM}$ number of LI eigen vectors i.e. $\text{AM}$ is the maximum number of corresponding LI eigen vectors.
There are $\leq n$ LI eigen vectors.
$$
1 \leq \text{GM} \le \text{AM} \leq n
$$

> [!foreshadow] 
> Symmetric matrices provide an interesting case scenario regarding the number of LI eigen vectors.

## Real Symmetric Matrices

Even when there are one or more repeating eigen values, symmetric matrices $(A^T = A)$ of order $n$ have **<mark style="background-color: #fff88f; color: black">exactly</mark>** $n$ LI eigen vectors i.e. $\text{AM} = \text{GM}$.

Properties of Real Symmetric matrices,
1. They have $n$ real eigen values.
2. They have exactly $n$ orthogonal LI eigen vectors.

> [!tip] Mutliplying two orthogonal vector gives $\vec{0}$

Even if there are repeating eigen values, all of the $n$ eigen vectors are LI.

> [!theorem] 
> For real symmetric matrices, all eigen values are real and all eigen vectors are linearly independent (even when eigen values are repeating).

---
## Rank and Eigen Values

> [!tip]
> For a matrix, to know aobut the relationship between $\lambda$ and $rank$, we need to know some information about $\lambda = 0$.

For a matrix $A$ of order $n$, if all of the eigen values are non-zero, then $\det(A) \not= 0$ i.e. $A$ is invertible, then $rank(A) = n$.

For a matrix $A$ or order $n$, if any of the eigen values is $0$, then $\det(A) = 0$ i.e. $A$ is singluar, then $\text{rank}(A) \lt n$

```mermaid
flowchart TD
	A["If any of the λ = 0"] -- Yes --> B["Rank (A) < n"]
	A -- No --> C["Rank (A) = n"]
```

The matrices $A$ and $(A - \lambda \mathcal{I})$ are different, but when $\lambda = 0$ they are same.
$$
\begin{equation}
\begin{split}
(A - \lambda \mathcal{I})\; x &= 0\\
(A - 0)\; x &= 0\\
Ax &= 0
\end{split}
\end{equation}
$$
The solution for $Ax = 0$ is the LI eigen vector corresponding to $\lambda = 0$, hence the number of LI eigen vectors corresponding to $\lambda = 0$ is same as nullity of the matrix $A$. 
$$\text{GM}_{\lambda = 0} = \text{nullity}(A)$$
For any value of $\lambda$, the system $(A - \lambda \mathcal{I})\; x = 0$ always has at least one free variable. There always exists infinitely many eigen vectors for any eigen value.

---
## Eigen Vectors of $AB$ and $BA$

> [!attention] 
> Non-square matrices are also discussed in this section.

Let $\lambda$ be the non-zero eigen value of $AB$,
$$
(AB) \; x = \lambda \; x
$$
Since eigen vector is non-zero by definition and given that $\lambda \neq 0$, the RHS $\lambda x$ is non-zero.
Since $\lambda x \neq 0$, $ABx \neq 0$ i.e. $Bx \neq 0$.
$$
\begin{split}
AB \; x &= \lambda \; x \\
B \; AB x &= B \; \lambda x \\
BA\; (Bx) &= \lambda\;  (Bx) 
\end{split}
$$
Since $Bx$ is non-zero, then it is definitely the eigen vector of $AB$.

> [!important] 
> $\lambda$ is the non-zero eigen value of $AB$ and $BA$. They share ***only*** the non-zero eigen values.

> [!example] 
> ![[Eigen Values and Eigen Vectors-20240513000307270.webp]]
> ![[Eigen Values and Eigen Vectors-20240513000328237.webp]]
> ![[Eigen Values and Eigen Vectors-20240513000344744.webp]]

> [!caution] 
> ![[Eigen Values and Eigen Vectors-20240513000535057.webp]]
> $AB$ cannot have all 4 as non-zero eigen values, since $AB$ and $BA$ share the non-zero eigen values, $AB$ must have 1 zero eigen value.

Since $AB$ and $BA$ share the non-zero eigen values, $\text{trace}(AB) = \text{trace}(BA)$, even if $A$ and $B$ are not square matrices.

---
## Eigen Values of Powers of $A$

If $\lambda$ is the eigen value of $A$ then, what is the eigen value of $A^k$?
$$
\begin{split}
Ax &= \lambda x \\ 
\text{Multiplying by } A &\text{ on both sides,} \\
A \cdot Ax &= A \cdot \lambda x \\
A \cdot Ax &= \lambda \cdot (A x) \\
A^2x &= \lambda \cdot (\lambda x) \\
A^2x &= \lambda^2 x \\
\end{split}
$$
Similarly for the power $k$ of $A$,
$$
A^{k}x = \lambda^{k} x
$$
**For the matrix $A^k$, the eigen value is $\lambda^k$ and $x$ is the eigen vector.**

> [!example] 
> $\lambda^5$ is the eigen value of the matrix $A^5$
> $\frac{1}{\lambda}$ is the eigen value of the matrix $A^{-1}$
> $\lambda^{120}$ is the eigen value of the matrix $A^{120}$
> $\frac{1}{\lambda^3}$ is the eigen value of the matrix $A^{-3}$

If one of the eigen values of the matrix $A$ is 0, then the matrix $A$ is singular i.e. $\det(A) = 0$, then $A^{-1}$ does not exist.

![[Eigen Values and Eigen Vectors-20240513121821741.webp]]

In general, if $\lambda$ is the eigen value of $A$, just substitute the matrix with the eigen value.
$$
A^k + A^{k - 1} + A^{-1} \implies \lambda^k + \lambda^{k - 1} + \lambda^{-1}
$$
> [!NOTE] 
> This seems similar to [[Cayley Hamilton Theorem|Cayley Hamilton Theorem]]

The eigen values of a matrix $A$ are $\{ \lambda_{1}, \lambda_{2}, \dots,  \lambda_{n} \}$
The eigen values of $A^k$ are $\{ \lambda_{1}^{k}, \lambda_{2}^{k}, \dots,  \lambda_{n}^{k} \}$
If $A$ is invertible, then eigen values of $A^{-1}$ are $\{\frac{1}{\lambda_{1}}, \frac{1}{\lambda_{2}}, \dots, \frac{1}{\lambda_{n}}\}$
The eigen values of $(A + \mathcal{I})$ are $\{ \lambda_{1} + 1, \lambda_{2} + 1, \dots,  \lambda_{n} + 1 \}$

---
> [!header] Do we always have eigen values and eigen vectors?

It is not necessary to always have eigen values and eigen vectors for a matrix, it depends upon the matrix. 
Eigen values and eigen vectors can be imaginary.

> [!example] 
> ````col
> ```col-md
> flexGrow=1
> ===
> ![[Eigen Values and Eigen Vectors-20240513130640947.webp]]
> ```
> ```col-md
> flexGrow=1
> ===
> ![[Eigen Values and Eigen Vectors-20240513130649781.webp]]
> ```
> ````
> 

![[Eigen Values and Eigen Vectors-20240513131300841.webp]]

If $(2 + i)$ is an eigen vector, then its conjugate $(2 - i)$ is also an eigen vector.

---