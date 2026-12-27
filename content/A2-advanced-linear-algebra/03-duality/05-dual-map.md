---
title: 对偶映射
---

线性映射$T \colon V \to W$把向量从$V$移到$W$。它也会移动泛函，但方向相反：先作用$T$后，把$W$上的泛函变成$V$上的泛函。本节定义这个对偶映射，并证明它的矩阵是转置。

## 定义

::: definition def:dual-map (对偶映射)
设$T \colon V \to W$为线性映射。$T$的**对偶映射**是
$$ T' \colon W^{*} \to V^{*}, \qquad T'(\psi) = \psi \circ T . $$
:::

::: lean def:dual-map
:::

复合映射$\psi \circ T$是从$V$到$F$的线性映射，所以它属于$V^{*}$。映射$T'$是线性的：$(\psi_1 + \psi_2) \circ T = \psi_1 \circ T + \psi_2 \circ T$，且$(c\psi) \circ T = c(\psi \circ T)$。@fig:dual-map-diagram用图展示了这一定义。给定$W$上的泛函$\psi$，有一种显而易见的方法可以得到$V$上的泛函，而$T'$就是这种方法。

::: figure fig:dual-map-diagram {fig=a2-dual-map-diagram width=0.85}
对偶映射。一个在$W$上的泛函$\psi$与映射$T$结合，形成在$V$上的泛函$\psi \circ T$，曲线箭头表示这一过程。对偶映射$T'$是规则$\psi \mapsto \psi \circ T$，它从$W^{*}$返回到$V^{*}$。
:::

对偶映射也称为$T$的转置。许多书籍用$T^{*}$或$T^{t}$来表示它。本卷保持使用$T^{*}$表示第八章的伴随映射，这是一种需要内积的映射。

::: example ex:dual-map-matrix-example (从 R² 到 R³ 的映射的对偶)
设$T \colon \mathbb{R}^2 \to \mathbb{R}^3$为$T(x, y) = (x + y, 2y, x)$，且设$\psi(u, v, w) = u - w$在$\mathbb{R}^3$上。则
$$ T'(\psi)(x, y) = \psi(x + y, 2y, x) = (x + y) - x = y . $$
用行表示：$\psi$是行$(1, 0, -1)$，$T'(\psi)$是行$(0, 1)$。也就是说，$\psi$的行乘以$T$的矩阵：
$$ \begin{pmatrix} 1 & 0 & -1 \end{pmatrix} \begin{pmatrix} 1 & 1 \\ 0 & 2 \\ 1 & 0 \end{pmatrix} = \begin{pmatrix} 0 & 1 \end{pmatrix} . $$
:::

一般地，如果$T$在列上是矩阵$A$，而$\psi$是行$a$，那么$T'(\psi)$是行$aA$。写成列向量，就是$A^{\mathsf T} a^{\mathsf T}$，所以$T'$的矩阵是$A^{\mathsf T}$。下一个定理说明这对任意基都成立。

## 对偶映射的矩阵

::: theorem thm:dual-map-matrix (对偶映射的矩阵是转置矩阵)
设$T \colon V \to W$为线性映射，设$b_1, \dots, b_n$为$V$的一组基，$c_1, \dots, c_m$为$W$的一组基，设$A$为$T$在这些基下的矩阵。则$T'$在对偶基$\psi_1, \dots, \psi_m$（属于$W^{*}$）和$\varphi_1, \dots, \varphi_n$（属于$V^{*}$）下的矩阵为$A^{\mathsf T}$。
:::

::: proof
矩阵$A = (a_{ij})$由$T b_j = \sum_i a_{ij} c_i$定义。将$T'(\psi_i)$应用于$b_j$：
$$ T'(\psi_i)(b_j) = \psi_i(T b_j) = \psi_i \Big( \sum_k a_{kj} c_k \Big) = a_{ij} . $$
由@eq:dual-expansions，一个泛函等于它在基上的取值与对偶基的线性组合，所以$T'(\psi_i) = \sum_j a_{ij} \varphi_j$。矩阵$T'$中对应于$\psi_i$的那一列，其坐标是$a_{i1}, \dots, a_{in}$，它们构成$A$的第$i$行。所以$T'$的矩阵是$A^{\mathsf T}$。
:::

::: lean thm:dual-map-matrix
:::

所以，A1的转置并不是一种形式上的技巧。它是从对偶空间之间反向运行的映射的矩阵。A1的规则$(AB)^{\mathsf T} = B^{\mathsf T} A^{\mathsf T}$因此有其理由，下个命题将给出这一理由。

::: proposition prop:dual-map-rules (对偶映射的规则)
设$T \colon U \to V$和$S \colon V \to W$为线性映射。则$(S T)' = T' S'$和$I_V' = I_{V^{*}}$成立。若$T$是同构，则$T'$也是同构，且$(T^{-1})' = (T')^{-1}$成立。
:::

::: proof
对$W^{*}$中的$\psi$，有$(ST)'(\psi) = \psi \circ S \circ T = T'(\psi \circ S) = T'(S'(\psi))$。这个恒等式是显然的。若$T$有逆映射$T^{-1}$，则$T' (T^{-1})' = (T^{-1} T)' = I'$，同理可得$(T^{-1})' T' = I'$。
:::

::: lean prop:dual-map-rules
:::

顺序之所以反转，是因为$T'$的方向相反。要把$W$上的泛函拉回到$U$，先通过$S$把它拉回到$V$，再通过$T$把它拉回到$U$。

## 对偶映射的核

$T'$把哪些泛函映为0？是那些满足$\psi \circ T = 0$的泛函，也就是在$Tv$的每个向量上都取值为0的泛函。

::: proposition prop:dual-map-kernel (对偶映射的核)
对任意线性映射$T \colon V \to W$，无论维数是多少，
$$ \ker T' = (\operatorname{im} T)^0 . $$ {#eq:dual-kernel}
:::

::: proof
$T'(\psi) = 0$意味着对所有$V$中的$v$，都有$\psi(Tv) = 0$，也就是说，$\psi$在$\operatorname{im} T$上恒为零。
:::

::: lean prop:dual-map-kernel
:::

所以$T'$是单射，当且仅当$\operatorname{im} T$的零化子为0，也就是当$T$是满射时。这里用到：不等于$W$的子空间都有非零的零化子，这在@prop:dual-annihilator-match的证明第一步中对任意维数都已说明。一道二级练习题要求证明其对称命题：$T'$是满射，当且仅当$T$是单射。

::: example ex:dual-map-derivative (导数的对偶)
设$D$是次数不超过2的多项式空间$\mathcal{P}_2$上的导数。则$D'(\operatorname{ev}_0)$是泛函$p \mapsto p'(0)$，且对$I(p) = \int_0^1 p$，$D'(I)$是$p \mapsto \int_0^1 p' = p(1) - p(0)$。所以$D'(I) = \operatorname{ev}_1 - \operatorname{ev}_0$：微积分基本定理是一个关于对偶映射的命题。$D$的像是$\mathcal{P}_1$，所以$\ker D'$是$\mathcal{P}_1^0$，即由读取$x^2$系数的泛函张成的直线。
:::

::: check chk:dual-map
1. 设 $T(x, y) = (2x - y, x + 3y)$ 和 $\psi(u, v) = u + v$。求 $T'(\psi)$。
2. 一个矩阵 $A$ 是 $3 \times 5$。矩阵 $x \mapsto Ax$ 的对偶映射在哪些空间之间作用？其在对偶标准基下的矩阵是什么？
3. 如果$T$是零映射，那么$T'$是什么？
:::
