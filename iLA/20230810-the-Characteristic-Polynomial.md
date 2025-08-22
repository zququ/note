#  The Characteristic-Polynomial


<!-- vim-markdown-toc GFM -->

* [Objectives](#objectives)
* [Characteristic polynomial](#characteristic-polynomial)
    * [Definition](#definition)
    * [Theorem](#theorem)
    * [Proof](#proof)
* [Form of the characteristic polynomial](#form-of-the-characteristic-polynomial)
    * [Definition](#definition-1)
    * [Theorem](#theorem-1)
    * [Proof](#proof-1)
* [Eigenvalues of a triangular matrix](#eigenvalues-of-a-triangular-matrix)
    * [Corollary](#corollary)
    * [Proof](#proof-2)
* [Rational Root Theorem](#rational-root-theorem)
* [Fingding Eigenvalues of a Matrix Larger than $2\times 2$.](#fingding-eigenvalues-of-a-matrix-larger-than-2times-2)

<!-- vim-markdown-toc -->

## Objectives

1. The eigenvalues of a triangular matrix are the diagonal entries.
2. Using characteristic polynomial to find all eigenvalues.
3. How to find the zeros of a polynomial.
4. Vocabulary words: characteristic polynomial, trace.

## Characteristic polynomial

### Definition

Let $A$ be an $n\times n$ matrix. The *characteristic polynomial* of A is the function $f(\lambda)$,

$$
\begin{aligned}
f(\lambda) & = \text{det}(A-\lambda I_{n})\\
           & = (-1)^n \lambda ^n + (-1)^{n-1}\text{Tr}(A)\lambda ^{n-1} + \cdots + \text{det}(A)
\end{aligned}
$$

There are two coefficients that need to be noticed, firstly is the constant term $\text{det}(A)$ which can be proved by

$$
f(0) = \text{det}(A-0I_n)=\text{det}(A)
$$

For a $2\times 2$ matrix, given $A = \left(\begin{array}{ll}a & b\\c & d\end{array}\right)$; then

$$
\begin{aligned}
f(\lambda) &= \text{det}(A-\lambda I_2) = \text{det}\left(\begin{array}{cl}a-\lambda &b \\ c &d-\lambda\end{array}\right) =(a-\lambda)(d-\lambda)-bc \\
           &= \lambda ^2 - (a+d)\lambda + (ad-bc) = \lambda ^2 - \text{Tr}(A)\lambda + \text{det}(A)
\end{aligned}
$$

### Theorem 

Let $A$ be an $n\times n$ matrix, and let $f(\lambda)=\text{det}(A-\lambda I_n)$ be its characteristic polynomial. Then a number $\lambda _0$ is an eigenvalue of $A$ if and only if $f(\lambda_0)=0$.

First, let's look back at how to make sure one matrix is invertible, the following statements are equivalent.

Let $A$ be an $n\times n$ matrix, and let $T:\mathrm{R}^n \rightarrow \mathrm{R}^n$ be the matrix transformation $T(x) = Ax$.

1. $A$ is invertible.
2. $A$ has n pivots.
3. $\text{Nul}(A) = \lbrace 0 \rbrace$ .
4. The columns of $A$ are linearly independent.
5. The columns of $A$ span $\mathrm{R}^n$ .
6. $Ax=b$ has a unique solution for each $b$ in $\mathrm{R}^n$ .
7. $T$ is invertible.
8. $T$ is one-to-one.
9. $T$ is onto.
10. $\text{det}(A) \neq 0$ .
11. $0$ is not an eigenvalue of $A$ .

### Proof

By the invertible matrix theorem, the matrix equation $(A-\lambda_0 I_n)x = 0$ has a nontrivial solution if and only if $\text{det}(A-\lambda_0 I_n) = 0$ has a nontrivial solution if and only if $\text{det}(A- \lambda_0 I_n )=0$ . Therefore,

$$
\begin{aligned}
\lambda_0 \ \text{is an eigenvalue of A} &\Longleftrightarrow Ax =\lambda_0 x\ \text{has a nontrivial solution} \\
                                         &\Longleftrightarrow (A-\lambda_0 I_n)x = 0 \ \text{has a nontrivial solution} \\
                                         &\Longleftrightarrow A-\lambda_0 I_n \ \text{is not invertible} \\ 
                                         &\Longleftrightarrow \text{det}(A-\lambda_0 I_n) = 0 \\
                                         &\Longleftrightarrow f(\lambda_0)=0.
\end{aligned}
$$

## Form of the characteristic polynomial

### Definition

The *trace* of a square matrix $A$ is the number $\text{Tr}(A)$ obtained by summing the diagonal entries of $A$ :

$$
\operatorname{Tr}\left(\begin{array}{ccccc}
a_{11} & a_{12} & \cdots & a_{1, n-1} & a_{1 n} \\
a_{21} & a_{22} & \cdots & a_{2, n-1} & a_{2 n} \\
\vdots & \vdots & \ddots & \vdots & \vdots \\
a_{n-1,1} & a_{n-1,2} & \cdots & a_{n-1, n-1} & a_{n-1, n} \\
a_{n 1} & a_{n 2} & \cdots & a_{n, n-1} & a_{n n}
\end{array}\right)=a_{11}+a_{22}+\cdots+a_{n n} .
$$

### Theorem

Let $A$ be an $n\times n$ matrix, and let $f(\lambda)=\operatorname{det}(A-\lambda I_n)$ be its characteristic polynomial. Then $f(\lambda)$ is a polynomial of degree $n$ . Moreover, $f(\lambda)$ has the form

$$
f(\lambda) = (-1)^n \lambda ^n + (-1)^{n-1}\operatorname{Tr}(A)\lambda^{n-1}+\cdots +\operatorname{det}(A)
$$

### Proof

First we notice that 

$$
f(0) = \operatorname{det}(A-0I_n) = \operatorname{det}(A),
$$


For a $2\times 2$ matrices, for example, $A=\left(\begin{array}{cc}a & b \\ c & d\end{array}\right)$ ; then

$$
\begin{aligned}
f(\lambda) = &\operatorname{det}(A-\lambda I_2) = \operatorname{det}\left(\begin{array}{cc}a-\lambda & b \\ c & d - \lambda \end{array}\right) = (a-\lambda)(d-\lambda) - bc \\ 
& \lambda^2 - (a+d)\lambda + (ad-bc) = \lambda^2 - \operatorname{Tr}(A)\lambda + \operatorname{det}(A).
\end{aligned}
$$

> Since a polynomial of degree $n$ has at most $n$ roots, this gives anoter proof of the fact that an $n\times n$ matrix has at most n eigenvalues.

## Eigenvalues of a triangular matrix

It is **easy** to compute the determinant of an upper- or lower-triangular matrix; this makes it easy to find its eigenvalues as well.

### Corollary

If $A$ is an upper- or lower-triangular matrix, then the eigenvalues of $A$ are its diagonal entries.

### Proof

Suppose for simplicity that $A$ is a $3 \times 3$ upper-triangular matrix:

$$
A=\left(
\begin{array}{cc}
a_{11} & a_{12} & a_{13} \\ 
0 & a_{22} & a_{23} \\ 
0 & 0 & a_{33}
\end{array}
\right)
$$

Its characteristic polynomial is 

$$
f(\lambda) = \operatorname{det}(A-\lambda I_3)=\operatorname{det}\left(
\begin{array}{cc}
a_{11} - \lambda & a_{12} & a_{13} \\
0 & a_{22}-\lambda & a_{23} \\
0 & 0 & a_{33}-\lambda
\end{array}
\right).
$$

Which is also an upper-triangular matrix, so the determinant is the product of the diagonal entries:

$$
f(\lambda) = (a_{11} - \lambda)(a_{22} -\lambda)(a_{33} - \lambda).
$$

The zeros of this polynomial are exactly $a_{11}, a_{22}, a_{33}$ .

## Rational Root Theorem

Suppose that $A$ is an $n\times n$ matrix whose characteristic polynomial $f(\lambda)$ has integer (whole-number) entries. Then all rational roots of its characteristic polynomial are integer divisors of $\operatorname{det}(A)$ .

For a polynomial,

$$
f(x) = a_n x^n + a_{n-1}x^{n-1} + \dots + a_1 x + a_0
$$

In which, all $a_i$ are integers. Now suppose a rational number $p/q$ and $p$ and $q$ are reciprocal integers.

Replace x to $p/q$ and make $f(p/q)=0$ we will get,

$$
a_n\left(\frac{p}{q}\right)^n + a_{n-1}\left(\frac{p}{q}\right) + \cdots + a_1 \frac{p}{q} + a_0 = 0 \\ 
\Updownarrow \\ 
a_n p^n + a_{n-1}p^{n-1}q + \cdots + a_1pq^{n-1} + a_0q^n = 0
$$

From this equation, we will conclude that :

1. $a_n$ must be a multiple of $q$ .
2. $a_0$ must be a multiple of $p$ .

Think about we have multiply the equation above by $p^n$ , and $a_0q^n$ must be a multiple of $p$. However, $p$, $q$ are reciprocal integers, and that's why $a_0$ must be a multiple of $p$ .

Based on this character, we can find $p/q$ quickly. For example, to solve

$$
f(\lambda) = \lambda^3 + 9\lambda^2 - 26\lambda + 24
$$

All possible p will be: $\pm 1, \pm2, \pm3,\pm4,\pm6,\pm8,\pm12,\pm24$ . 

All possible q will be: $\pm 1$ .

And then we can get all the possible $p/q$ .

## Fingding Eigenvalues of a Matrix Larger than $2\times 2$. 

Let $A$ be an $n\times n$ matrix. Here are some strategies for factoring its characteristic polynomial $f(\lambda)$ .

To solve this problem, firstly, you need to find one eigenvalue. After that,

1. Do not multiply out the characteristic polynomial if it is already partially factored! 
2. If there is no constant term, you can factor out $\lambda$ .
3. If the matrix is triangular, the roots are the diagonal entries.
4. Guess one eigenvalue using the rational root theorem: if $\operatorname{A}$ is an integer.
5. Find an eigenvalue using the geometry of the matrix. For instance, a reflection has eigenvalues $\pm1$ .


After obtaining an eigenvalue $\lambda_1$, use polynomial long division to compute $f(\lambda)/(\lambda-\lambda_1).$  This polynomial has lower degree.

