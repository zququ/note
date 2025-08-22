---
layout: post
title: Determinants and Volumes
date: 2023-08-07 16:57:30:24.000000000 +09:00
tags: math
---

## Determiants and Volumes


$$T(S)=\lbrace T(x)|\text{x in S}\rbrace$$

$$
\mathrm{vol}(T(S)) = \lvert \mathrm{det(A)} \rvert \cdot \mathrm{vol}(S)
$$

Proof:

Let C be the unit cube, and matrix A with columns, $v_1, v_2, \cdots, v_n$ , P be the paralellepiped determined by these vectors.

$$
\begin{aligned} T(C)&=P \\ \mathrm{vol}(P) &= \lvert \mathrm{det}(A)\rvert\end{aligned}
$$

We have $\epsilon \gt 0$ and let $\epsilon C$ be the side length, and we will have,
 
$$\begin{aligned} \text{vol}(\epsilon C) &=\epsilon^n \\ \text{vol}(\epsilon P)&=\epsilon ^n |\text{det}(A)| \end{aligned}$$

Refer to the dfinition ,

$$\begin{aligned}T(u+v) &= T(u) + T(v)\\T(cu)&=cT(u)\end{aligned}$$

we can have,

$$T(x+\epsilon C) =T(x)+\epsilon T(C)=T(x) + \epsilon P$$

Since the translation along the $x$ ( $x$ to $x + \epsilon C$ ) will not change the volume, so operation $T$ scale the $\epsilon C$ by $|\text{det}(A)|$ .

Now let's think of a region $S$ with lots of small cubes ( $x+\epsilon C$ ) and make the limit as $\epsilon \rightarrow 0$, we will have

$$\text{vol}(T(S)) = |\text{det}(A)| \text{vol}(S)$$

And for the multiplicativity, 

$$\begin{aligned}\operatorname{vol}(T \circ U(C))=\operatorname{vol}(T(U(C))) & =|\operatorname{det}(A)| \operatorname{vol}(U(C)) \\ & =|\operatorname{det}(A)| \cdot|\operatorname{det}(B)| \operatorname{vol}(C)\\& =|\operatorname{det}(A)| \cdot|\operatorname{det}(B)|\end{aligned}$$

and

$$\text{vol}\left(T\circ U(C)\right) = |\text{det}(AB)|\text{vol}(C)=\text{det}(AB)$$

Thus

$$|\text{det}(AB)| = |\text{det}(A)| \cdot |\text{det}(AB)|$$






