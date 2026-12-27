---
title: 链接：优化中的分离
---

优化卷在$\mathbb{R}^n$中证明了分离定理，并在此基础上建立了凸规划的对偶理论。本节将其证明与本章的证明进行比较，说明无限维情形下的变化。后续章节并不依赖于此部分内容。

## $\mathbb{R}^n$中的分离与赋范空间中的分离 {#sec:hahn-link-c4 link=C4}

C4 第1章用最近点$x = P_C(y)$把点$y$与$\mathbb{R}^n$中的非空闭凸集$C$分离（@thm:cvxs-separation）。分离超平面的法向量是$y - x$。这就是$\mathbb{R}^n$中的@cor:hahn-closed-convex，@alg:hahn-separate用的也是同样的想法。在希尔伯特空间中，第2章的最近点给出相同的证明。一般赋范空间不一定有最近点，如@ex:bsp-no-nearest在$c_0$中所示，此时用 Minkowski 泛函代替。

C4 也分离$\mathbb{R}^n$中任意两个非空不相交的凸集，这种分离不严格，也不需要开性或闭性条件（@prop:cvxs-disjoint-separation）。在无限维中这不再成立。稠密子空间$c_{00}$与$\ell^2$中它外面的一点构成两个不相交的凸集，但没有闭超平面能把它们分开（@ex:hahn-dense-subspace）。在$\mathbb{R}^n$中，非空凸集相对于它的仿射包有内点，C4 用的就是这些内点。在无限维中，我们需要集合本身含有内点，如@thm:hahn-separation-open所示。

C4 的支撑超平面定理（@thm:cvxs-supporting）在赋范空间中对含内点的凸集$C$形式相同。若$x_0$是$C$的边界点，就把@thm:hahn-separation-open用于$C$的内部和集合$\{ x_0 \}$。凸集的内部是凸的，闭超平面$f = f(x_0)$在$x_0$处支撑$C$。@thm:hahn-norming中的范数泛函正是球的支撑超平面。

C4 通过将@thm:cvxs-farkas与锥$b$分离来证明 Farkas 引理（$\{ A x : x \ge 0 \}$）。该锥是闭的（@prop:cvxs-cone-closed），证明依赖于这一点。因此，Farkas 引理是@cor:hahn-closed-convex，应用于$\{ A x : x \ge 0 \}$中的闭凸锥$\mathbb{R}^m$以及点$b$。在无穷维情形下，闭锥在有界算子下的像不必是闭的，该引理可能失效。在$\ell^2$上，令$T x = (x_k/k)_k$以及$b = (1/k)_k$。带有$T x = b$的方程$x \ge 0$需要$x = \mathbf{1}$，它不在$\ell^2$中。另一个方程组要求存在$y$满足$T^* y = (y_k/k)_k \ge 0$和$\langle b, y \rangle < 0$。但$T^* y \ge 0$迫使$y \ge 0$，进而$\langle b, y \rangle = \sum_k y_k/k \ge 0$。因此两个方程组都无解。

线性规划的对偶定理（@thm:lpsx-duality）基于Farkas引理。凸规划的强对偶定理（@thm:ldual-strong-duality）假设Slater条件：存在一个可行点，使其对所有$g_i < 0$满足$i$。在证明中，该点使两个凸集中的一个具有内点，因此分离是非平凡的。无限维问题，例如最优控制问题（$L^2$），使用相同的论证，将@thm:hahn-separation-open代替C4的分离。Fenchel对偶（@thm:ldual-fenchel）在其中一个函数在另一函数有限的点处连续时，以相同方式成立。C17 凸分析以此章为基础：它从无限维空间中的分离出发，发展出凸共轭、次微分和Fenchel对偶。

::: check chk:hahn-link-c4
1. 设$A$为一个$m \times n$矩阵且$b \notin \{ A x : x \ge 0 \}$。使用@cor:hahn-closed-convex求得一个$y \in \mathbb{R}^m$，使其满足$A^T y \ge 0$和$\langle b, y \rangle < 0$。
2. 对于算子$T x = (x_k/k)_k$在$\ell^2$上的作用，证明$T$的像在$\ell^2$中是稠密的，但不闭。
3. $\mathbb{R}^n$中两个不相交凸集的分离是否需要其中一个集合包含一个内点？
:::
