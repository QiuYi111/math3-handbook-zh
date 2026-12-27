---
title: M-向量与共质量
---

一个$1$-形式衡量向量，单位向量给出的值至多是该形式的长度。一个$m$-形式衡量$m$维的平面微元。本节说明这样的值最大能有多大，以及为什么答案不是欧几里得范数。

## 简单m-向量

由$m$-*向量*构成的空间$\Lambda_m \mathbb{R}^n$是$\mathbb{R}^n$的外幂（@def:wedge-exterior-power）。乘积$e_I = e_{i_1} \wedge \dots \wedge e_{i_m}$（$i_1 < \dots < i_m$）构成一组基，我们使用使这组基为标准正交基的内积（@prop:wedge-inner）。$m$-*余向量*的空间$\Lambda^m \mathbb{R}^n$是对偶空间，其对偶基为$dx^I$。交错$m$-形式$\varphi$通过$\langle \varphi, v_1 \wedge \dots \wedge v_m \rangle = \varphi(v_1, \dots, v_m)$作用于$m$-向量。对于$m = 0$，这两个空间都是$\mathbb{R}$。

一个$m$-向量如果是一个乘积$v_1 \wedge \dots \wedge v_m$，就称为*简单*的；A2称之为可分解（@def:wedge-decomposable）。由@thm:wedge-gram-volume，其长度是$v_i$所张成的平行多面体的体积，所以$|v_1 \wedge \dots \wedge v_m| \le |v_1| \cdots |v_m|$。一个非零简单$m$-向量$\xi \ne 0$具有形式$|\xi| \, u_1 \wedge \dots \wedge u_m$，其中用$v_i$张成空间的一组标准正交基（@prop:wedge-subspace）。因此，简单单位$m$-向量就是带有定向的$m$维子空间。

对于$m = 0, 1, n - 1, n$，每个$m$-向量都是简单的，其中每个数都视为简单。只有$m = n - 1$需要证明。对于$\xi \in \Lambda_{n-1} \mathbb{R}^n$，映射$v \mapsto v \wedge \xi$映到直线$\Lambda_n \mathbb{R}^n$。取一组标准正交基$u_1, \dots, u_n$，使其前$n - 1$个向量位于该映射的核中。对于$j < n$，在所有$u_i$与$i \ne j$的乘积中，$\xi$的系数为$\pm u_j \wedge \xi = 0$。因此$\xi$是$u_1 \wedge \dots \wedge u_{n-1}$的倍数。在$\mathbb{R}^4$中，$2$-向量$e_1 \wedge e_2 + e_3 \wedge e_4$不是简单的，因为它与自身的乘积不是$0$（@thm:wedge-decomposable）。

## 两种范数

::: definition def:curr-comass (共质量与质量范数)
$m$-余向量$\varphi$的**共质量**是
$$ \lVert \varphi \rVert = \sup \{ \langle \varphi, \xi \rangle : \xi \text{ is a simple } m\text{-vector with } |\xi| \le 1 \} . $$ {#eq:curr-comass}
$m$向量$\xi$的质量范数是$\lVert \xi \rVert = \sup \{ \langle \varphi, \xi \rangle : \lVert \varphi \rVert \le 1 \}$。
:::

两者都是范数，因为乘积$e_I$是简单的。

::: proposition prop:curr-comass-rules (两个范数的规则) {lean="none: Mathlib has the exterior powers of a module but no comass and no mass norm"}
1. 质量范数$\lVert \xi \rVert$是所有有限和$\xi = \sum_i \xi_i$的简单$m$-向量中$\sum_i |\xi_i|$的最小值。
2. $\lVert \varphi \rVert \le |\varphi|$和$|\xi| \le \lVert \xi \rVert$。等式$|\xi| = \lVert \xi \rVert$成立当且仅当$\xi$是简单的。
3. 如果$m$是$0$、$1$、$n - 1$或$n$，则两个范数都是欧几里得范数。
4. 对于一个$1$-余向量$\alpha$和一个向量$v$，有$\lVert \alpha \wedge \varphi \rVert \le |\alpha| \, \lVert \varphi \rVert$和$\lVert v \wedge \xi \rVert \le |v| \, \lVert \xi \rVert$。
5. 对于线性映射$L \colon \mathbb{R}^n \to \mathbb{R}^p$，其算子范数为$\lVert L \rVert$，则对$\psi \in \Lambda^m \mathbb{R}^p$有$\lVert \Lambda_m L \, \xi \rVert \le \lVert L \rVert^m \lVert \xi \rVert$和$\lVert L^* \psi \rVert \le \lVert L \rVert^m \lVert \psi \rVert$。
:::

::: proof
1. 简单$m$-向量长度为$1$的集合$S$是紧集，且$S = -S$。它的凸包$K$也是紧集，并且是$0$的一个邻域，因为它包含所有$\pm e_I$。由@eq:curr-comass可知，$\varphi$的共质（comass）等于$\varphi$在$K$上的最大值。因此$\lVert \xi \rVert \le 1$对所有$\xi \in K$成立。若$\xi \notin K$，则@thm:hahn-separation-strict给出一个$\varphi$，其满足$\langle \varphi, \xi \rangle > \max_K \varphi = \lVert \varphi \rVert$，且$\lVert \xi \rVert > 1$。所以$K$是质量范数的单位球。$K$中的点是有限和$\sum_i t_i \xi_i$，满足$\xi_i \in S$，$t_i \ge 0$和$\sum_i t_i = 1$。通过缩放，存在一个和满足$\sum_i |\xi_i| = \lVert \xi \rVert$，且没有和的值更小，因为$\lVert \xi_i \rVert \le |\xi_i|$。
2. 第一个断言是柯西-施瓦茨不等式。对于第1部分中的一个和，$|\xi| \le \sum_i |\xi_i|$，所以$|\xi| \le \lVert \xi \rVert$，且当为简单$\xi$时两者相等。若$|\xi| = \lVert \xi \rVert$，取一个取最小值的和。则$|\sum_i \xi_i| = \sum_i |\xi_i|$，因此所有$\xi_i$都是其中一个的非负倍数，且$\xi$为简单情形。
3. 所有 $\xi$ 在这些次数下都很简单，因此是 $\lVert \xi \rVert = |\xi|$。@eq:curr-comass 的上确界在整个单位球上取，因此是 $\lVert \varphi \rVert = |\varphi|$。
4. 设$\varphi$的次数为$m - 1$，设$\xi$为简单单位$m$-向量。我们可以将$\xi = u_1 \wedge \dots \wedge u_m$用正交归一的$u_i$表示，使得$\alpha(u_i) = 0$对$i \ge 2$成立。则$|\alpha(u_1)| \le |\alpha|$且
$$ \langle \alpha \wedge \varphi, \xi \rangle = \sum_{j=1}^m (-1)^{j-1} \alpha(u_j) \, \varphi(u_1, \dots, \widehat{u_j}, \dots, u_m) = \alpha(u_1) \, \varphi(u_2, \dots, u_m) \le |\alpha| \, \lVert \varphi \rVert . $$ {#eq:curr-wedge-one}
对于简单$\xi$，乘积$v \wedge \xi$也是简单的，长度最多为$|v| |\xi|$。对于一般$\xi$，在求和时加上第一部分中的最小值。
5. 对于正交归一化的$u_i$，$m$-向量$L u_1 \wedge \dots \wedge L u_m$是简单的，其长度最多为$\lVert L \rVert^m$。第一部分给出了关于$\xi$的结论，而$\langle L^* \psi, \xi \rangle = \langle \psi, \Lambda_m L \, \xi \rangle$则给出了关于$\psi$的结论。
:::

::: example ex:curr-two-planes (四维空间中的两个平面)
设$\varphi = dx^1 \wedge dx^2 + dx^3 \wedge dx^4$在$\mathbb{R}^4$上。设$J$是具有$J e_1 = e_2$、$J e_2 = -e_1$、$J e_3 = e_4$、$J e_4 = -e_3$的旋转。则$\varphi(v, w) = \langle J v, w \rangle$，且$J$保持长度。所以$\varphi(v, w) \le |v| |w|$，且$\varphi$具有外积$1$。其欧几里得范数为$\sqrt{2}$。值$1$在由$v$和$Jv$张成的每一个平面中取得。这些是$\mathbb{C}^2$的复直线。

对于$2$维向量$\xi = \lambda \, e_1 \wedge e_2 + \mu \, e_3 \wedge e_4$，其质量范数为$|\lambda| + |\mu|$。根据第1部分，该数值最多为这个数。若$\lambda, \mu \ge 0$，则$\langle \varphi, \xi \rangle = \lambda + \mu$表明取等号，其他符号需在$\varphi$中改变符号。这三个范数位于@fig:curr-comass中。
:::

::: figure fig:curr-comass {fig=n20-curr-comass width=0.95}
(a) $\lambda \, e_1 \wedge e_2 + \mu \, e_3 \wedge e_4$所在平面中三种范数的单位球面：余质量的方形、欧氏圆、质量范数的内方形。(b) $\varphi$在两族平面上的值，这些平面分别由$\cos\theta \, e_1 + \sin\theta \, e_3$和$\cos\theta \, e_2 \pm \sin\theta \, e_4$张成。取正号时，对每个$\theta$，该平面都是复直线。
:::

::: pitfall pit:curr-two-norms (两种形式的范数)
有些书籍以形式的欧几里得范数来定义电流的质量。这两种定义可能不同，但对于几乎每一点处具有简单$m$-向量的电流而言，二者是一致的。这些都是表面电流，以及维度为$0$、$1$、$n - 1$和$n$的所有电流。
:::

::: check chk:curr-comass
1. 计算$3 \, dx^1 \wedge dx^2 + 4 \, dx^2 \wedge dx^3$在$\mathbb{R}^3$上的共质量及欧几里得范数。
2. 为什么$dx^1 \wedge dx^2 + dx^3 \wedge dx^4$的余量等于$1$，尽管两个单位平面各自给出值$1$？
3. 第五部分在哪里使用了$L$将简单$m$-向量映射到简单$m$-向量这一性质？
:::
