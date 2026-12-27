---
title: 归一化
---

## 正常簇

尖点 $y^2 = x^3$ 的函数 $t = y/x$ 在原点处不正则。但 $t^2 = x$，因此 $t$ 满足一个首项系数为 $1$ 的曲线环上的方程。所有此类有理函数都正则的情形称为正常。

::: definition def:vspc-normal (正常变种) {lean="none: Mathlib has no local rings of a variety as a space with functions, so normal varieties have no statement there"}
一个不可约变种$X$是**正常变种**，如果对每个$p \in X$，局部环$\mathcal{O}_{X,p}$在其分式域$k(X)$中是整闭的。
:::

由@prop:intx-normal-local可知，不可约仿射簇$X$是正常的，当且仅当$k[X]$在$k(X)$中是整闭的。因此$\mathbb{A}^n$和$\mathbb{P}^n$都是正常的，因为多项式环是唯一分解整环（@prop:intx-ufd-normal）。

::: example ex:vspc-cone-normal (圆锥是正常的)
映射$k[x, y, z] \to k[s, t]$带$x \mapsto s^2$、$y \mapsto st$、$z \mapsto t^2$的像为$A = k[s^2, st, t^2]$，维数为$2$，因为$k[s, t]$是$A$上的有限扩张。所以其核是一个高度为$1$的素理想。它包含不可约多项式$xz - y^2$，因此由该多项式生成。故锥$X = V(xz - y^2)$的环为$A$，其元素是$s$与$t$中偶次形式的和。设$f = a/b$带$a, b \in A$在$A$上整闭。则$f$在$k[s, t]$上整闭，故$f \in k[s, t]$。将$f = f_0 + f_1$写成偶次部分$f_0$与奇次部分$f_1$。由$a = bf_0 + bf_1$得$bf_1 = 0$，故$f_1 = 0$且$f \in A$。因此该锥在任意特征下皆正常，尽管在顶点处奇异。
:::

## 积分闭包是有限的

设$A$为一个仿射域，其分式域为$K$。要成为函数环，$A$在$K$中的整闭包必须是有限生成的。A7证明了在可分离扩张（@thm:intx-finite-closure）情形下成立，下一个引理提供可分离性的条件。

::: lemma lem:vspc-separable (一个可分离的诺特正规化) {lean="none: Mathlib has Noether normalization, but not one with a separable extension of fields of fractions"}
设$A = k[a_1, \dots, a_n]$为一个仿射域，其分式域为$K$。存在代数无关的$y_1, \dots, y_d \in A$，使得$A$是$k[y_1, \dots, y_d]$上的有限代数扩张，且$K$是$k(y_1, \dots, y_d)$上的有限可分离扩张。
:::

::: proof
归纳法对$n$。若$a_1, \dots, a_n$代数无关，则取它们。这包括情形$n = 0$。否则设$G \in k[T_1, \dots, T_n]$为具有最小总次数的非零多项式，且满足$G(a_1, \dots, a_n) = 0$。@lem:vdim-separating的证明表明，$G$的某个偏导数不为零。经重新编号后，它是$\partial_nG = \partial G/\partial T_n$。它的次数小于$G$，所以$(\partial_nG)(a_1, \dots, a_n) \ne 0$。

对于$c = (c_1, \dots, c_{n - 1}) \in k^{n - 1}$，将$a_i' = a_i - c_ia_n$代入$i < n$，并令$A' = k[a_1', \dots, a_{n - 1}']$。则$A = A'[a_n]$，且$a_n$是该多项式的零点。
$$ g(T) = G(a_1' + c_1T, \dots, a_{n - 1}' + c_{n - 1}T, T) \in A'[T] . $$ {#eq:vspc-noether}
设$e$为$G$的次数，$G_e$是其次数为$e$的部分。$T^e$在$g$中的系数是$G_e(c_1, \dots, c_{n - 1}, 1) \in k$。$g$在$a_n$处的导数是$\sum_{i < n} c_i \, (\partial_iG)(a_1, \dots, a_n) + (\partial_nG)(a_1, \dots, a_n)$。作为关于$c$的多项式，它有非$0$的常数项。因此，两个表达式都是关于$c$的非零多项式，系数属于$K$。由于$k$是无限的，存在一个点$c \in k^{n - 1}$，使得两者均非零。

对于这个$c$，元素$a_n$是$A'$上的整数，且它是$g$的一个单零点。因此$A$是$A'$上的有限扩张，而$K$是$A'$的分式域上的有限且分离的扩张。由归纳法可知该引理对$A'$成立，且$y_j$对$A'$的结论也适用于$A$。有限代数可以复合（@prop:intx-tower），可分离扩张也可以复合（A5，@cor:sepn-separable-tower）。
:::

::: proposition prop:vspc-finite (仿射域的积分闭包) {lean="none: Mathlib has the finiteness of integral closures for separable extensions of Dedekind domains, but not for affine domains over a field in general"}
设$A$是$k$上的仿射域，其分式域为$K$。$A$在$K$中的整闭包$\overline{A}$是$A$上的有限生成模。因此$\overline{A}$是仿射域。
:::

::: proof
选择$P = k[y_1, \dots, y_d]$如@lem:vspc-separable所示。环$P$是诺特环且整闭的，且$K$在其分式域上是有限且分离的。由@thm:intx-finite-closure可知，$P$在$K$中的整闭包是一个有限生成的$P$-模。它包含$A$，且在$A$上是整的，它还包含$K$中所有在$A$上整的元素。因此它是$\overline{A}$。$P$上的一个有限生成集也生成$\overline{A}$在$A$上的代数，再加上$A$的生成元，共同生成了$k$-代数$\overline{A}$。
:::

## 归一化

簇的态射$\nu : X' \to X$按第4章的方式称为*有限*：对$X$的每一点，都有一个仿射开邻域$V$，使得$\nu^{-1}(V)$是仿射的，并且它的环是$k[V]$上的有限代数。若一个态射的像是稠密的，就称它是*支配*的。

::: theorem thm:vspc-normalization (归一化) {lean="none: Mathlib has no normal varieties as spaces with functions and no finite morphisms of them, so the normalization has no statement there"}
设$X$为一个不可约概形。存在一个正常概形$\tilde{X}$和一个有限映射$\nu : \tilde{X} \to X$，在$X$的一个非空开子集上同构，且具有如下性质：对于从正常概形$Z$出发的每一个主导映射$\varphi : Z \to X$，都存在唯一的映射$\psi : Z \to \tilde{X}$使得$\varphi = \nu \circ \psi$成立。这对$(\tilde{X}, \nu)$在$X$上至多有一个同构。
:::

簇$\tilde{X}$连同映射$\nu$是**簇$X$的正规化**。

::: proof
唯一性源于该性质。如果$\nu'$也具有这一性质，则$\nu' = \nu \circ \psi$和$\nu = \nu' \circ \psi'$，以及$\psi \circ \psi'$和$\psi' \circ \psi$都是恒等映射，由“一个”可知。

*仿射 $X$.* 设 $A = k[X]$，设 $\tilde{X}$为具有环 $\overline{A}$的仿射簇 @prop:vspc-finite。包含映射 $A \subseteq \overline{A}$给出一个有限态射 $\nu$，且 $\tilde{X}$是正规的。模 $\overline{A}$有有限多个生成元，这些生成元是 $A$中元素的分数。取一个公分母 $h$，得到 $\overline{A}_h = A_h$，因此 $\nu$在 $D(h)$上是同构的。

设$\varphi : Z \to X$为主导，$Z$为正常。则$\varphi^* : A \to \mathcal{O}_Z(Z)$是单射，并可延拓至$\varphi^* : k(X) \to k(Z)$。令$b \in \overline{A}$。对每个$z \in Z$，元素$\varphi^*(b)$关于$\mathcal{O}_{Z,z}$是整数，因此属于该环。故$\varphi^*(b)$在每一点都是正则的，且$\varphi^*(b) \in \mathcal{O}_Z(Z)$成立。所以$\varphi^*$给出一个同态$\overline{A} \to \mathcal{O}_Z(Z)$，由@prop:vspc-to-affine知其属于一个态射$\psi : Z \to \tilde{X}$。我们有$\nu \circ \psi = \varphi$，因为两边在$A$上的同态相同。若$\psi'$是另一解，且$b = a/h$满足$a, h \in A$，则$\psi'^*(b) \, \varphi^*(h) = \varphi^*(a)$在$k(Z)$中满足$\varphi^*(h) \ne 0$。因此$\psi'^*(b) = \varphi^*(b)$，且$\psi' = \psi$。

*限制条件。* 假设$\nu : \tilde{X} \to X$具有这一性质，且$V \subseteq X$是开集且非空。那么$\nu^{-1}(V) \to V$也具有这一性质。确实，主导态射$Z \to V$也是到$X$的主导态射，且$\psi$的像包含于$\nu^{-1}(V)$。

*粘合.* 设$X$为非空仿射开集$X_1, \dots, X_r$的并集，其上带有正规化$\nu_i : \tilde{X}_i \to X_i$。设$U_{ij} = \nu_i^{-1}(X_i \cap X_j)$。$U_{ij}$与$U_{ji}$均具有关于$X_i \cap X_j$的性质。因此，存在唯一的同构$\varphi_{ij} : U_{ij} \to U_{ji}$在$X_i \cap X_j$上成立。条件@eq:vspc-inverse和@eq:vspc-triple成立，因为在两边都存在同一开集上的同构，且这样的同构唯一。由@thm:vspc-gluing得到一个预簇$\tilde{X}$以及一个态射$\nu : \tilde{X} \to X$，满足$\nu^{-1}(X_i) = \tilde{X}_i$。它是有限的，并且在非空开集上是同构。$\tilde{X}$是不可约的，因为$\tilde{X}_i$是不可约的且彼此相交，且其局部环是整闭的。

*分离。* 集合$E = \{ (z, z') : \nu(z) = \nu(z') \}$在$\tilde{X} \times \tilde{X}$中是闭集，因为$X$是分离的。它被开集$\tilde{X}_i \times \tilde{X}_i$覆盖，在每一个开集中对角线都是闭集，因为$\tilde{X}_i$是仿射的。因此，$\tilde{X}$的对角线在$E$中是闭集，$\tilde{X}$是一个代数簇。

*性质。* 设$\varphi : Z \to X$以$Z$为正规。对每个$X_i$，存在唯一的提升$\varphi^{-1}(X_i) \to \tilde{X}_i$。在重叠区域，提升由唯一性一致，因此构成一个态射$\psi$的片断。
:::

::: example ex:vspc-normalize (尖点、结点和伞形)
1. 尖点$y^2 = x^3$具有环$A = k[t^2, t^3]$（@ex:avar-cusp）。其域为$k(t)$，且$t$是$A$上的整数。由于$k[t]$是整闭的，故$\overline{A} = k[t]$，且$\nu(t) = (t^2, t^3)$。此映射是双射，但不是同构。
2. 设 $\operatorname{char} k \ne 2$。节点 $y^2 = x^2(x + 1)$ 的多项式环为 $g \in k[t]$，其中 $g(1) = g(-1)$（@prop:avar-node-ring）。同样，$t = y/x$ 是整的，因为 $t^2 = x + 1$。整闭包是 $\nu(t) = (t^2 - 1, t^3 - t)$，二重点上方有两个点（@fig:vspc-normalize）。
3. *本的小伞* 是这个曲面 $X = V(x^2 - y^2z)$。映射 $\nu(u, v) = (uv, u, v^2)$ 将 $\mathbb{A}^2$ 映到 $X$。多项式 $x^2 - y^2z$ 关于 $z$ 的次数为 $1$，且各项系数没有公因式，因此不可约。$\nu^* : k[x, y, z] \to k[u, v]$ 的核是一个素理想，并且包含它。像 $k[uv, u, v^2]$ 的维数为 $2$，因为 $k[u, v]$ 在它上是有限的。所以核的高为 $1$，并由 $x^2 - y^2z$ 生成。分式 $x/y$ 映到 $v$，且 $v^2 = z$。因此 $k[u, v]$ 是 $k[X]$ 的整闭包，而 $\nu$ 在所有特征下都是正规化。点 $(0, 0, c)$ 的原像为 $(0, v)$，满足 $v^2 = c$。当 $c \ne 0$ 时，若 $\operatorname{char} k \ne 2$ 则有两个点，若 $\operatorname{char} k = 2$ 则有一个点（@fig:vspc-umbrella）。
:::

::: figure fig:vspc-normalize {fig=g7-vspc-normalize width=0.9}
节点的正规化会把二重点处的两条分支分开。尖点的正规化是双射。两种情况下，上方的直线坐标都是 $t$。
:::

::: figure fig:vspc-umbrella {fig=g7-vspc-umbrella width=0.95}
小伞 $x^2 = y^2z$ 的实点及其上方的平面。标出的两点 $(0, v)$ 和 $(0, -v)$ 映到双线上的同一点。这条虚线的虚线部分（$z < 0$）也属于 $X$，线上的点来自虚的 $v$。
:::

正规簇可以有奇点，但不会太多。

::: proposition prop:vspc-codimension-two (正规簇的奇点) {lean="none: Mathlib has Serre's criterion only in parts, and no singular locus of a normal variety with its dimension"}
设 $X$ 为维数 $n$ 的正规簇。则 $\dim \operatorname{Sing} X \le n - 2$ 或 $\operatorname{Sing} X = \emptyset$。特别地，正规曲线是光滑的。
:::

::: proof
该命题可在仿射开覆盖上检验，因此设 $X$ 是仿射的，其环为 $A$。假设 $\dim \operatorname{Sing} X \ge n - 1$。由 @thm:tspc-smooth-dense 知，集合 $\operatorname{Sing} X$ 是闭集，且不等于 $X$。所以它有一个维数为 $n - 1$ 的不可约分量 $Z$，且 $n \ge 1$。令 $\mathfrak{p} \subseteq A$ 为 $Z$ 的素理想。由 @prop:nlst-catenary 知，它的高为 $1$。环 $A_{\mathfrak{p}}$ 是维数 $1$ 的整闭诺特局部整环。由 @thm:dede-dvr 知，它的极大理想由一个元素 $t$ 生成，并且可取 $t \in \mathfrak{p}$。设 $g_1, \dots, g_m$ 生成 $\mathfrak{p}$。存在 $h \in A \setminus \mathfrak{p}$，使得对所有 $i$ 都有 $hg_i \in tA$。因此，$t$ 在环 $A_h$ 中生成 $Z$ 的理想。

由 @thm:tspc-smooth-dense 知，非空开子集 $Z \cap D(h)$ 中有 $Z$ 的一个光滑点 $z$。在 $z$ 处，$Z$ 的局部环为 $\mathcal{O}_{X,z}/(t)$。由 @thm:tspc-cotangent 知，它的极大理想模去其平方由 $n - 1$ 个元素生成；由中山引理（A6，@thm:jrad-nakayama），这些元素生成该极大理想。连同 $t$，就得到 $\mathcal{O}_{X,z}$ 的极大理想的 $n$ 个生成元。所以 $\dim T_zX \le n$，从而 $z$ 是 $X$ 的光滑点。这与 $z \in \operatorname{Sing} X$ 矛盾。
:::

小伞沿直线 $x = y = 0$ 是奇异点，因此该命题再次表明它不是正规的。

::: check chk:vspc-normal
1. 曲线$xy = 0$是正规簇吗？曲线$y = x^2$是吗？
2. 求$y^2 = x^5$的正规化。
3. 设 $\nu : \tilde{C} \to C$ 是不可约射影曲线的正规化。为什么 $\tilde{C}$ 是光滑的？它也是完备的。那么 @prop:vspc-curves 又说明了什么？
:::
