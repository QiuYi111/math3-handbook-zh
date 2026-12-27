---
title: 正则函数
---

## 拟射影簇

仿射直线、射影直线和去掉原点的平面，都应属于同一个理论。这三者都是射影簇的开子集。

::: definition def:mrat-quasi-projective (拟射影簇)
**拟射影簇**是射影簇 $Z \subseteq \mathbb{P}^n$ 的开子集 $X$，赋予它作为 $\mathbb{P}^n$ 的子集所具有的 Zariski 拓扑。
:::

::: lean def:mrat-quasi-projective
:::

射影簇都是拟射影簇。我们把$\mathbb{A}^n$看作$\mathbb{P}^n$的标准仿射片$U_0$。于是簇$X \subseteq \mathbb{A}^n$就是其射影闭包的开子集$\overline{X} \cap U_0$，所以它是拟射影的。拟射影簇的开子集是拟射影的，闭子集也是。和第1章一样，簇可以是可约的。如果某个命题需要不可约簇，我们会说明。

两个同次形式之商$G/H$在满足$H(a) \ne 0$的每个点$p = [a]$处都有取值，因为坐标中的因子$\lambda$可以约去。这些就是我们在每点附近允许使用的函数。

::: definition def:mrat-regular (正则函数)
设$X \subseteq \mathbb{P}^n$为拟射影簇。函数$f : X \to k$称为**正则函数**，如果对每个$p \in X$都满足：存在$p$的开邻域$U \subseteq X$，以及两个同次形式$G$和$H$，使得$H$在$U$上无零点，且$f = G/H$在$U$上成立。开集$U \subseteq X$上的正则函数构成集合$\mathcal{O}_X(U)$。
:::

::: lean def:mrat-regular
:::

正则函数的和与积仍是正则函数，因此$\mathcal{O}_X(U)$是一个$k$-代数。若正则函数$f$没有零点，则$1/f = H/G$是正则的。该定义是局部的：一个函数在$U$上正则，当且仅当它在$U$的一个开覆盖中的每一集合上都是正则的。

在$\mathbb{A}^n = U_0$的子集上，我们可以改用多项式，而不必用形式。在那里，$G/H$取商$G(1, x_1, \dots, x_n)/H(1, x_1, \dots, x_n)$的值。反之，多项式的商$g/h$在齐次化并乘以$x_0$的幂之后，就成为同次形式之商。在其他仿射片$U_i$上也是如此。

::: lemma lem:mrat-continuous (正则函数的零点与相等性) {lean="none: Mathlib has no regular functions on quasi-projective varieties, so their zero sets and their equality on dense sets have no statement there"}
设$X$为一个拟射影簇，$f, g \in \mathcal{O}_X(X)$。$f$的零点集在$X$中是闭集。若$f = g$在$X$的一个稠密集上成立，则$f = g$。
:::

::: proof
$X$的一个子集若与每个开覆盖中的集合在该集合上的交集都是闭集，则称为闭集。在集合$U$上，当$f = G/H$成立时，零集是$V(G) \cap U$，且在$U$中是闭集。第二部分将第一部分应用于$f - g$。其零集是闭且稠密的。
:::

## 仿射簇上的函数

对于一个仿射簇$X$，我们现在有两种函数：第一章中的多项式函数，构成$k[X]$，以及正则函数。正则函数的定义允许许多不同的商。下一个定理说明这些商并没有带来新的内容。

::: theorem thm:mrat-affine-regular (仿射簇上的正则函数) {lean="none: Mathlib has no regular functions on a principal open set of an affine variety as sets of points, so their description by b/a^m is not there"}
设$X \subseteq \mathbb{A}^n$为一个仿射簇，$a \in k[X]$。在主开集$D(a)$上的函数是正则的，当且仅当它具有形式$b/a^m$，其中$b \in k[X]$和$m \ge 0$。因此$\mathcal{O}_X(D(a)) = k[X]_a$，特别地$\mathcal{O}_X(X) = k[X]$。
:::

::: proof
一个函数$b/a^m$是两个多项式的商，其分母在$D(a)$内没有零点，因此它是正则的。反之，设$f$在$D(a)$上是正则的。

*每个点附近只要一个分母。* 设$p \in D(a)$。存在$p$的邻域$U \subseteq D(a)$以及$g, h \in k[X]$，使得$h$在$U$上无零点，且$f = g/h$在$U$上成立。主开集构成拓扑的一组基，因此存在$e \in k[X]$使$p \in D(e) \subseteq U$。令$g_p = eg$，$h_p = eh$。于是$h_p(p) \ne 0$，并且我们断言
$$ f\,h_p = g_p \quad \text{at every point of } D(a) . $$ {#eq:mrat-one-denominator}
在$D(e)$处，这成立是因为$f = g/h$处有该结果。在$D(e)$之外，我们有$e = 0$，因此两边都是$0$。

有限个点就足够了。函数$h_p$对所有$p \in D(a)$在$D(a)$中没有公共零点。因此$a$在$X$中所有$h_p$的公共零点处都为零。由零点定理（@thm:avar-dictionary）可知，$a$的某次幂属于由$h_p$生成的理想：
$$ a^m = c_1h_{p_1} + \dots + c_rh_{p_r} , \qquad c_i \in k[X] . $$
这个和是有限的，且这些集合$D(h_{p_1}), \dots, D(h_{p_r})$已经覆盖了$D(a)$。

*粘合。* 我们乘以$f$，并利用@eq:mrat-one-denominator。在$D(a)$上得到
$$ a^mf = c_1h_{p_1}f + \dots + c_rh_{p_r}f = c_1g_{p_1} + \dots + c_rg_{p_r} . $$
右侧是$k[X]$的元素$b$，所以$f = b/a^m$。当$a = 1$时，这是最后一条命题。$k[X]_a$中不同的元素对应$D(a)$上不同的函数（@prop:avar-principal）。
:::

该证明并未用到$X$是不可约的。关键在于乘以$e$这一步：它使@eq:mrat-one-denominator的两边在$X$上我们并不了解$g/h$的那些部分上为零。

## 没有全局公式的函数

在不是主开集的开集上，一个商可能不够。

::: example ex:mrat-two-formulas (两个商，一个函数)
设$X = V(xw - yz) \subseteq \mathbb{A}^4$。$X$中的点是行向量分别为$(x, y)$和$(z, w)$、行列式为$0$的矩阵。在开集$U = D(y) \cup D(w)$上，定义
$$ f = \frac{x}{y} \ \text{ if } y \ne 0 , \qquad f = \frac{z}{w} \ \text{ if } w \ne 0 . $$
如果两者都不为$0$，则两个值相等，因为$xw = yz$（@fig:mrat-local）。所以$f$在$U$上是正则的。它的值是使矩阵的第一列等于第二列的$\lambda$倍的数$\lambda$。

不存在一个商$g/h$（其中$g, h \in k[X]$）能在整个$U$上给出$f$。假设存在，并且$h$在$U$上不为零。对每个$\lambda \in k$，令$E_\lambda \subseteq X$为第一列是第二列的$\lambda$倍的矩阵所成的平面。它有坐标$y$和$w$，与$U$的补集只在零矩阵$0$处相交。在$E_\lambda$上，多项式$h$至多有一个零点。二元非常数多项式有无穷多个零点，所以$h$在$E_\lambda$上是常数$h(0)$，并且$h(0) \ne 0$。这对每个$\lambda$都成立，而$U$的每一点都在某个$E_\lambda$中。因此$f = g/h(0)$在$U$上是多项式函数。在去掉点$0$的$E_\lambda$上，它的值为$\lambda$，所以它在$0$处的值也是$\lambda$。但$0$位于所有这些平面$E_\lambda$中，矛盾。
:::

::: figure fig:mrat-local {fig=g7-mrat-local width=0.8}
@ex:mrat-two-formulas的函数$f$。在$D(y)$上它等于$x/y$，在$D(w)$上它等于$z/w$，而在两个集合重叠的部分，两个商相等。在两个集合之外，即$y = w = 0$时，该函数无定义。
:::

## 一个点的局部环

有时只需关心一点附近的行为。两个分别在$p$的某个开邻域上定义的正则函数，如果它们在$p$的某个邻域上相等，就称它们在$p$附近相等。在$p$附近的函数类构成一个环$\mathcal{O}_{X,p}$。在$p$处取值为$0$的函数类构成一个理想$\mathfrak{m}_p$。凡不在$\mathfrak{m}_p$中的类都是可逆元，因为$1/f$在$f \ne 0$处是正则的。所以$\mathcal{O}_{X,p}$是一个局部环，其极大理想为$\mathfrak{m}_p$，且在$p$处取值给出$\mathcal{O}_{X,p}/\mathfrak{m}_p \cong k$。我们称它为$X$在$p$处的*局部环*。把$X$换成$p$的一个开邻域，它不变。

::: proposition prop:mrat-local-ring (仿射代数簇的局部环) {lean="none: Mathlib has no local ring of a variety at a point as germs of regular functions, so its identification with the localization is not there"}
设$X$是仿射代数簇，$p \in X$，$M \subseteq k[X]$是在$p$处为零的函数所成的极大理想。则$\mathcal{O}_{X,p}$是 A7 的局部化$k[X]_M$，@def:lclz-at-prime。
:::

::: proof
一个分数$g/h$，其中$h(p) \ne 0$，给出$\mathcal{O}_{X,p}$中的一个类；由@def:mrat-regular，每个类都以这种方式得到。假设$g/h$给出类$0$。那么$g$在某个$D(e)$上为零，其中$e(p) \ne 0$。所以$eg = 0$在$k[X]$中，并且$g/h = 0$在$k[X]_M$中。
:::

::: check chk:mrat-regular
1. 在$\mathbb{A}^2$中的圆$C$上，设$\operatorname{char} k \ne 2$，求在$(1, 0)$处有定义的$f = (1 - x)/y$的一个商。$f(1, 0)$是多少？
2. 哪些函数在$\mathbb{A}^1 \setminus \{ 0, 1 \}$上是正则的？
3. 设 $X = V(xy) \subseteq \mathbb{A}^2$ 和 $p = (1, 0)$。证明 $y$ 在 $\mathcal{O}_{X,p}$ 中为 $0$。
:::
