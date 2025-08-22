# Eigenvalues and Eigenvectors

## Primary Goal

Primary Goal, is to solve the matrix equation,

$$Ax = \lambda x$$

### Definition

1. An *eigenvector* of $A$ is a nonzero vector $v$ in $R^n$ such that $Av=\lambda v$ for some scalar $\lambda$.
2. An *eigenvalue* of $A$ is a scalar $\lambda$ such that the equation $Av=\lambda v$ has a nontrivial solution.

> If $Av = \lambda v$ for $v \neq 0$ , we say that $\lambda$ is the *eigenvalue* for $v$ , and that $v$ is an *eigenvector* for $\lambda$.

Should note that, Eigenvalues and eigenvectors are only for square matrices.

> Eigenvectors are by definition nonzero. Eigenvalues may be equal to zero.

### Fact

Eigenvectors with distinct eigenvalues are linearly independent. Let $v_1, v_2, v_3, \cdots, v_k$ be eigenvectors of a matrix $A$, and suppose that the corresponding eigenvalues $\lambda_1, \lambda_2, \dots, \lambda_k$ are distinct (all different from each other). Then $\lbrace v_1, v_2, \dots, v_k\rbrace$ is linearly independent.

Proof:

Any nonzero multiple $cv_1$ of $v_1$ is also an eigenvector with eigenvalue $\lambda_1$:

$$
A(cv_1) = cAv_1 = c(\lambda_1 v_1) = \lambda_1 (cv_1)
$$

> An $n \times n$ matrix $A$ has at most $n$ eigenvalues.

## Eigenspaces

Rewrite the equation as follows,

$$
\begin{aligned}
&Av=\lambda v \\
\Longleftrightarrow &Av-\lambda v = 0 \\
\Longleftrightarrow &Av-\lambda I_{n} v = 0 \\
\Longleftrightarrow &(A - \lambda I_{n})v = 0
\end{aligned}
$$

### Definition of Eigenspaces

Let $A$ be an $n\times n$ matrix, and let $\lambda$ be an eigenvalue of $A$ . The *$\lambda$-eigenspace* of $A$ if the solution set of $(A-\lambda I_{n}v = 0$ i.e., the subspace $\text{Nul}(A-\lambda I_{n})$.

This subspace consists of the zero vector and all eigenvectors of $A$ with eigenvalue $\lambda$.

### Note

Every *eigenvalue* has infinitely many *eigenvectors*. On the other hand, there can be at most $n$ linearly independent *eigenvectors* of an $n\times n$ matrix, since $R^n$ has dimension $n$.

Let $A$ be an $n\times n$ matrix and let $lambda$ be a number, we have:

1. $\lambda$ is an eigenvalue of $A$ if and only if $(A-\lambda I_{n})v=0$ has a nontrivial solution, if and only if $\text{Nul}(A-\lambda I_{n})\neq\lbrace0\rbrace$.
2. Finding a basis for the $\lambda$ for the $\lambda-eigenspace$ of $A$ means finding a basis for $\text{Nul}(A-\lambda I_{n})$ , which can be done by finding the parametric vector form of the solutions of the homogeneous system of equations $(A-\lambda I_n)v = 0$.
3. The dimension of the $\lambda-eigenspace$ of $A$ is equal to the number of free variables in the system of equations $(A-\lambda I_n)v = 0$, which is the number of columns of $A-\lambda I_n$ without pivots.
4. The eigenvectors with eigenvalue $\lambda$ are the nonzero vectors in $\text{Nul}(A-\lambda I_n)$ , or equivalently, the nontrivial solutions of $(A-\lambda I_n)v=0$.

### $0-eigenspace$ 

Let $A$ be an $n\times n$ matrix.

1. The number $0$ is an eigenvalue of $A$ if and only if $A$ is not invertible.
2. In this case, the $0-eigenvalue$ of $A$ is $\text{Nul}(A)$.

$0$ is an eigenvalue of $A$ if and only if 

$$
\text{Nul}(A - 0I_n) = \text{Nul}(A) \neq 0
$$

which is equivalent to the noninvertibility of $A$. Concretely, an eigenvector with eigenvalue $0$ is a nonzero vector $v$ such that $Av=0v$ and these are exactly the nonzero vectors in the null space of $A$.
















