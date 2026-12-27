---
title: 链接：全纯函数作为弗雷歇空间
---

本节使用 N5。N5 第 10 章为开集上的全纯函数赋予了一个度量，并证明了蒙泰尔定理。这里该空间成为一个不含范数的弗雷歇空间。本书其他内容都不依赖本节。

## 紧收敛的半范数 {#sec:lcvx-holomorphic link=N5}

设$U \subseteq \mathbb{C}$为非空开集，并设$H(U)$为$U$上的全纯函数空间，如 N5 中所述。设$(K_n)$是$U$的一个穷竭序列（@def:rmt-exhaustion）：每个$K_n$都是紧集，且包含在$K_{n+1}$的内部，并且它们的并集为$U$。那么$U$的每个紧子集都包含在某个$K_n$中。令
$$ p_n(f) = \sup_{z \in K_n} |f(z)| \qquad (f \in H(U)) . $$
每个$p_n$都是半范数，而且这族半范数是分离的。由@def:cif-locally-uniform可知，对每个$n$，$p_n(f_k - f) \to 0$成立当且仅当$f_k \to f$在$U$上局部一致。

::: proposition prop:lcvx-holomorphic-frechet (全纯函数构成弗雷歇空间) {lean="none: Mathlib has no theorem of Montel for holomorphic functions and no metric on their space"}
设$U \subseteq \mathbb{C}$为一个非空开集，其中$H(U)$和$p_n$如上所述。

1. 赋有半范数$p_n$的$H(U)$是一个弗雷歇空间。它的度量@eq:lcvx-metric就是 N5 中的度量@eq:rmt-metric。
2. 设$B \subseteq H(U)$是闭集，并且在如下意义下有界：每个$p_n$在$B$上有界。那么$B$是紧的。
3. 没有范数能赋予 $H(U)$ 其拓扑结构。
:::

::: proof
第一部分：两个度量的公式相同。对每个$n$，令$p_n(f_k - f_j) \to 0$。那么$(f_k)$在每个$K_n$上一致收敛到一个函数$f$，因而在$U$上局部一致收敛。由魏尔斯特拉斯定理（@thm:cif-weierstrass），$f$是全纯的，所以$f \in H(U)$，并且$f_k \to f$在$H(U)$中成立。

第二部分：集合$B$是局部有界的。由蒙泰尔定理（@thm:rmt-montel），$B$中的每个序列都有一个子列局部一致收敛，并且其极限属于$B$，因为$B$是闭集。在度量空间$H(U)$中，这意味着$B$是紧的。

第三部分：假设范数$\lVert \cdot \rVert$给出该拓扑。每个$p_n$对它都连续，所以由@prop:lcvx-continuity可得$p_n \le C_n \lVert \cdot \rVert$。于是该范数的闭单位球有界且是闭的，由第二部分可知它是紧的。再由@cor:nsp-compact-ball可知，$H(U)$是有限维的。但函数$1, z, z^2, \ldots$在$H(U)$中线性无关。
:::

所以$H(U)$是一个赋有度量@eq:rmt-metric的弗雷歇空间，正如 N5 第 10 章所预告的那样。

## 蒙泰尔空间 {#sec:lcvx-montel link=N5}

在一个弗雷歇空间中，如果每个闭有界集都是紧的，就称它为蒙泰尔空间。第二部分说明$H(U)$就是这样的空间。由@cor:nsp-compact-ball可知，无限维赋范空间永远不是蒙泰尔空间，这正是第三部分的原因。

::: check chk:lcvx-link-n5
1. 对于$U = \mathbb{C}$和$K_n = \{ |z| \le n \}$，求$p_n(e^z)$和$p_n(z^k)$。
2. 集合$\{ z^k : k \ge 1 \}$在$H(\mathbb{C})$中是否有界？在$H(D)$中，它是否对单位圆盘$D$有界？
3. $f_k(z) = z^k$在$H(D)$中是否收敛？求极限。
:::
