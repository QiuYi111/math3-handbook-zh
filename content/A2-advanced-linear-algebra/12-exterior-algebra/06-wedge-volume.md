---
title: 体积与霍奇星
---

本节中$V$是有限维$n$实内积空间，如A1所述。向量的内积给出$k$-向量的内积，于是$v_1 \wedge \dots \wedge v_k$的长度，就是以$v_i$为边的盒子的$k$维体积。

::: proposition prop:wedge-inner ($k$-向量的内积) {lean="none: Mathlib has the bilinear form on exterior powers from a bilinear form, but not the orthonormal basis e_S for an inner product"}
在$\Lambda^k V$上恰好有一个内积满足
$$ \langle u_1 \wedge \dots \wedge u_k , \, v_1 \wedge \dots \wedge v_k \rangle = \det \big[ \langle u_i, v_j \rangle \big]_{i, j = 1}^{k} $$ {#eq:wedge-inner}
对所有 $u_1, \dots, u_k, v_1, \dots, v_k \in V$成立。若 $e_1, \dots, e_n$是 $V$的正交归一基，则 $e_S$构成 $\Lambda^k V$的正交归一基。
:::

::: proof
@eq:wedge-inner的右边在$u_i$（构成各行）和$v_j$（构成各列）上都是多重线性且反对称的。如同@prop:wedge-product-exists中两次使用普遍性质，得到恰好一个取这些值的双线性形式$B$。当$S \ne T$时，矩阵$[\langle e_{s_i}, e_{t_j} \rangle]$有一行全为0；当$S = T$时，它是单位矩阵。所以$e_S$关于$B$是正交归一的，且$B$是一个内积。@exr:wedge-inner-proof要求写出细节。
:::

所以，$k$-向量在正交归一基$e_S$下的范数$|\alpha|$，就是其系数列表的长度。

::: theorem thm:wedge-gram-volume (由楔积求体积) {lean="none: the proof needs the inner product of k-vectors and the Cauchy-Binet formula, which Mathlib does not have"}
设$v_1, \dots, v_k \in V$，设$G = [\langle v_i, v_j \rangle]$为其格拉姆矩阵，设$A$为它们在正交基中坐标向量的$n \times k$矩阵。则
$$ |v_1 \wedge \dots \wedge v_k|^2 = \det G = \sum_{S} \det(A_S)^2 , $$ {#eq:wedge-gram-volume}
其中$S$取遍$\{1, \dots, n\}$的所有$k$元子集。若$v_i$线性无关，则$|v_1 \wedge \dots \wedge v_k|$是以$v_1, \dots, v_k$为棱的平行体的$k$维体积。若它们线性相关，则这三者都为 0。
:::

::: proof
第一个等式是取$u_i = v_i$时的@eq:wedge-inner。对于第二个等式，@eq:wedge-coords给出楔积在@prop:wedge-inner的正交归一基$e_S$中的系数$\det(A_S)$，其范数的平方是系数的平方和。在坐标中$G = A^{\mathsf T} A$，因此对线性无关的$v_i$，体积的结论是@prop:lsq-gram-determinant。对线性相关的$v_i$，由@thm:wedge-independence可知楔积为 0。
:::

第二个等式也是$A^{\mathsf T} A$的柯西–比内公式@eq:wedge-cauchy-binet。用文字说：$k$维体积的平方，等于它在所有$k$维坐标平面上的投影体积的平方之和。当$k = 1$时，这就是勾股定理$|v|^2 = \sum_i v_i^2$；当$k = 2$时，它就是拉格朗日恒等式。
$$ |u|^2 |v|^2 - \langle u, v \rangle^2 = \sum_{i < j} (u_i v_j - u_j v_i)^2 . $$ {#eq:wedge-lagrange}
左边是$|u|^2 |v|^2 (1 - \cos^2 \theta) = (|u|\, |v| \sin \theta)^2$，其中$\theta$是$u$与$v$的夹角，它等于底边的平方乘以高的平方，如@fig:wedge-gram所示。

::: figure fig:wedge-gram {fig=a2-wedge-gram width=0.55}
在两个向量所在的平面内，作平行四边形，其底边为$u = (2.2, 0)$和$v = (0.9, 1.3)$。它相对于$u$的高度是$h = |v| \sin \theta = 1.3$，面积为$|u|\, h = 2.86$。格拉姆行列式为$|u|^2 |v|^2 - \langle u, v \rangle^2 = 4.84 \cdot 2.5 - 1.98^2 = 8.1796 = 2.86^2$。
:::

## 定向与体积元

直线$\Lambda^n V$去掉 0 后分为两半，$V$的一个定向就是选定其中一半。若一个有序基的楔积落在选定的那一半中，就称这个有序基是正向的。对于$\mathbb{R}^n$，我们选取标准基所在的那一半。由@prop:wedge-subspace可知，另一个基是正向的，当且仅当基变换的行列式为正。

两个正向正交归一基相差一个行列式为 1 的正交矩阵，所以由@prop:wedge-subspace的第 1 部分可知，它们的楔积相同。因此，一个定向内积空间只有一个元素，
$$ \mathrm{vol} = e_1 \wedge \dots \wedge e_n , \quad e_1, \dots, e_n \text{ any positive orthonormal basis} , $$
即体积元。它的范数为 1，且$v_1 \wedge \dots \wedge v_n$是有向长方体的体积乘以$\mathrm{vol}$。

## 霍奇星

由@thm:wedge-basis可知，$\Lambda^k V$和$\Lambda^{n - k} V$的维数相同。一个内积和一个定向给出它们之间的同构。对于$k$元集合$S \subseteq \{1, \dots, n\}$，记其补集为$S'$，记符号为$\varepsilon(S) = \pm 1$，其中
$$ e_S \wedge e_{S'} = \varepsilon(S) \, \mathrm{vol} . $$
由@prop:wedge-product-rules的第 4 部分可知，$\varepsilon(S) = (-1)^m$，其中$m$是满足$s > t$的配对$s \in S$、$t \in S'$的个数。

::: proposition prop:wedge-hodge-exists (霍奇星运算存在) {lean="none: Mathlib has a Hodge star on exterior powers, but not the identity alpha wedge star beta equals the inner product of alpha and beta times vol"}
设$V$是$n$维的实定向内积空间，且$0 \le k \le n$。存在唯一的线性映射$\star : \Lambda^k V \to \Lambda^{n - k} V$，满足
$$ \alpha \wedge \star \beta = \langle \alpha, \beta \rangle \, \mathrm{vol} \quad \text{for all } \alpha, \beta \in \Lambda^k V . $$ {#eq:wedge-hodge}
在正向正交归一基中，它是$\star e_S = \varepsilon(S)\, e_{S'}$。
:::

::: proof
在基上按$\star e_T = \varepsilon(T)\, e_{T'}$定义$\star$。@eq:wedge-hodge的两边都是双线性的，所以只需取$\alpha = e_S$和$\beta = e_T$。若$S \ne T$，则$S$与$T'$相交，所以$e_S \wedge e_{T'} = 0 = \langle e_S, e_T \rangle$。若$S = T$，则两边都是$\mathrm{vol}$。对于唯一性，两个值的差$\gamma$对所有$S$都满足$e_S \wedge \gamma = 0$，这就迫使$\gamma$的每个系数为 0（@exr:wedge-hodge-unique）。
:::

::: definition def:wedge-hodge-star (霍奇星) {lean="none: the definition is the map of the statement on the existence of the Hodge star, which needs an identity that Mathlib does not have"}
@prop:wedge-hodge-exists中的映射$\star$是$V$的**霍奇星**。
:::

某个基下的公式表明，$\star$把正交归一基$e_S$映到正交归一基$e_{S'}$（可能差一些符号），因此$\star$保持内积。对于两端，$\star 1 = \mathrm{vol}$，$\star \mathrm{vol} = 1$。应用两次得$\star \star e_S = \varepsilon(S)\, \varepsilon(S')\, e_S$，而由@prop:wedge-product-rules的第 2 部分可知$e_{S'} \wedge e_S = (-1)^{k(n - k)} e_S \wedge e_{S'}$，所以
$$ \star \star \alpha = (-1)^{k (n - k)} \alpha \quad \text{for } \alpha \in \Lambda^k V . $$

::: example ex:wedge-cross (叉积)
设$V = \mathbb{R}^3$。则$\star e_1 = e_2 \wedge e_3$，$\star e_2 = -e_1 \wedge e_3$，$\star e_3 = e_1 \wedge e_2$，并且在$\Lambda^2 \mathbb{R}^3$上
$$ \star (e_1 \wedge e_2) = e_3 , \qquad \star (e_1 \wedge e_3) = -e_2 , \qquad \star (e_2 \wedge e_3) = e_1 . $$
对$u \wedge v = p_{12}\, e_1 \wedge e_2 + p_{13}\, e_1 \wedge e_3 + p_{23}\, e_2 \wedge e_3$，其中$p_{ij} = u_i v_j - u_j v_i$，这给出
$$ \star (u \wedge v) = (p_{23}, -p_{13}, p_{12}) = (u_2 v_3 - u_3 v_2, \; u_3 v_1 - u_1 v_3, \; u_1 v_2 - u_2 v_1) = u \times v , $$
即@def:cross-product的叉积。它的长度是$|u \wedge v|$，也就是平行四边形的面积，因为$\star$保持范数。由于这里$\star \star = 1$，@eq:wedge-hodge给出$w \wedge u \wedge v = \langle w, u \times v \rangle \, \mathrm{vol}$。当$w = u$和$w = v$时，左边为 0，所以$u \times v$与$u$和$v$都垂直。
:::

@fig:wedge-hodge展示了空间中一个平行四边形的霍奇星。

::: figure fig:wedge-hodge {fig=a2-wedge-hodge width=0.55}
$\mathbb{R}^3$中的霍奇星。$u = (1.2, 0.2, 0)$和$v = (0.3, 1, 0.4)$上的平行四边形有$u \wedge v = 1.14\, e_1 \wedge e_2 + 0.48\, e_1 \wedge e_3 + 0.08\, e_2 \wedge e_3$，以及$\star (u \wedge v) = (0.08, -0.48, 1.14) = u \times v$。这个向量与平行四边形垂直，其长度等于面积。
:::

::: pitfall pit:wedge-cross-only-3 (叉积存在于三维空间中)
在$\mathbb{R}^n$中，$u \wedge v$的星位于$\Lambda^{n - 2} \mathbb{R}^n$，这是仅属于$n = 3$的向量空间。在$\mathbb{R}^4$中，$\star (e_1 \wedge e_2) = e_3 \wedge e_4$是一个平面，而非向量。什么能推广到所有$n$的是楔$u \wedge v$本身，它具有长度和平面。
:::

在`examples/A2/exterior`中，函数`Hodge`逐项应用$\star e_S = \varepsilon(S)\, e_{S'}$，符号取自@sec:wedge-algebra中的函数`merge`。

::: check chk:wedge-volume
1. 用两种方法求以$(1, 1, 1)$和$(1, 0, -1)$为边的平行四边形的面积：用格拉姆行列式，以及用楔积的系数。
2. 在$\mathbb{R}^4$中，求$\star e_1$和$\star (e_1 \wedge e_3)$。
3. $\star \star$在$\Lambda^1 \mathbb{R}^4$上和$\Lambda^2 \mathbb{R}^4$上分别是什么？
:::
