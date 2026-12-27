---
title: 链接：哈代空间上的移位
---

本节两次用到N5。刘维尔定理给出了谱非空的简明证明，而N5的布拉施克乘积描述了移位算子的不变子空间。后面的章节不依赖本节内容。

## 刘维尔定理与预解式 {#sec:sptr-liouville link=N5}

第8.4节表明，预解式在预解集的每一点$w$处具有复导数$- R(w)^2$。因此，对于$x \in X$和$f \in X^*$，函数$g(z) = f(R(z) x)$在预解集上是全纯的，其导数为$- f(R(z)^2 x)$。

这是@thm:sptr-nonempty的第二个证明。假设$\sigma(T)$为空集。则$g$是整函数。对于$|z| \ge 2 \lVert T \rVert$，由@eq:sptr-neumann可得$|g(z)| \le 2 \lVert f \rVert \lVert x \rVert / |z|$，它趋于$0$。在紧致圆盘$|z| \le 2 \lVert T \rVert$上，连续函数$g$是有界的。由刘维尔定理（@thm:cif-liouville），$g$为常数，它在无穷远处的极限表明$g = 0$。因此，$f(T^{-1} x) = - g(0) = 0$对所有$f$和$x$成立，而第一个证明的结尾便得出矛盾。

N5 用围道积分证明刘维尔定理，第8.4节则改用格林公式。Mathlib 采用本节的方法，给出了取值于巴拿赫空间的函数的刘维尔定理。

## 哈代空间 {#sec:sptr-hardy link=N5}

对于$x \in \ell^2$，设
$$ F_x(z) = \sum_{k=1}^{\infty} x_k z^{k-1} , \qquad z \in \mathbb{D} . $$
由柯西-施瓦茨不等式可知，$|F_x(z)| \le \lVert x \rVert (1 - |z|^2)^{-1/2}$，因此幂级数在$\mathbb{D}$上收敛。幂级数决定其系数。所以函数$F_x$构成一个希尔伯特空间$H^2$，即单位圆盘上的哈代空间，其内积为$\langle F_x, F_y \rangle = \langle x, y \rangle$。映射$x \mapsto F_x$是从$\ell^2$到$H^2$的酉映射。

在$H^2$上，这两个移位是函数上的运算。由于$S x = (0, x_1, x_2, \ldots)$，$S$是乘以$z$：
$$ (S F)(z) = z F(z) , \qquad (S^* F)(z) = \frac{F(z) - F(0)}{z} . $$
左移消去常数项并除以$z$。对于$w \in \mathbb{D}$，@prop:sptr-left-shift中的向量$(1, w, w^2, \ldots)$变为函数$1/(1 - w z)$，确实
$$ S^* \frac{1}{1 - w z} = \frac{1}{z} \Big( \frac{1}{1 - w z} - 1 \Big) = \frac{w}{1 - w z} . $$
@fig:sptr-hardy给出了该特征向量在$w = \frac12$时的模长。它在$1/w$处有一个极点，位于闭圆盘之外。

::: figure fig:sptr-hardy {fig=n7-sptr-hardy width=0.6}
左移算子在$w = \frac12$时的特征向量$1/(1 - w z)$在闭单位圆盘上的模，及其对应取值$0.8$、$1$、$1.25$、$1.5$和$1.75$的等值线。叉号标出极点$1/w = 2$。
:::

同一个向量给出函数的值。设$k_w = (1, \overline{w}, \overline{w}^2, \ldots)$。则$\langle k_w, x \rangle = \sum_k w^{k-1} x_k = F_x(w)$。因此映射$F \mapsto F(w)$是$H^2$上的有界泛函，其核$E_w = \{ F \in H^2 : F(w) = 0 \}$是闭子空间。由于$(z F)(w) = w F(w)$，移位$S$将$E_w$映射到自身。

若闭子空间$E$满足$S(E) \subseteq E$，则称它在$S$下不变。Beurling描述了所有不变子空间[@beurling1949]。我们陈述他的定理而不证明。在$\mathbb{D}$上定义的有界全纯函数$u$称为内函数，如果$|u| \le 1$，并且$u$的径向极限在圆周上几乎每一点的模均为$1$。

::: theorem thm:sptr-beurling (Beurling 定理) {lean="none: Mathlib has no Hardy space and no inner functions, and the book states the theorem without a proof"}
设$E \ne \{0\}$是$H^2$中的一个闭子空间，且满足$S(E) \subseteq E$。则对内函数$u$有$E = u H^2 = \{ u F : F \in H^2 \}$，该内函数在模$1$因子下唯一。
:::

对于$E = E_w$，函数$u$是@def:ent-blaschke的因子$\frac{z - w}{1 - \overline{w} z}$。一般地，$u = u \cdot 1$属于$E$，且每个$u F$在$u$的零点处也取零。因此，$u$的零点是$E$中函数的公共零点。下一个结果将$u$分解为一个具有这些零点的Blaschke积和一个无零点的因子。

## 有界函数与Blaschke乘积

N5 证明了在$\mathbb{D}$上定义的有界全纯函数$h$的零点$a_n$满足$\sum_n (1 - |a_n|) < \infty$，且以这些零点构成的 Blaschke 积收敛（@thm:ent-blaschke-condition）。除以该 Blaschke 积后，$h$仍保持有界。

::: proposition prop:sptr-blaschke-factorization (Blaschke 分解) {lean="none: Mathlib has no infinite Blaschke products and no Hardy space"}
设$h$在$\mathbb{D}$上全纯且有界，但并非在$0$处处处为零，并设$c = \sup_{\mathbb{D}} |h|$。设$B$为 Blaschke 积@eq:ent-blaschke-infinite，其零点为$h$的零点，并按重数重复。则$h = B u$，其中$u$在$\mathbb{D}$上全纯，没有零点，且$\sup_{\mathbb{D}} |u| = c$。
:::

::: proof
设$m$为$h$在$0$处的零点阶数，设$a_1, a_2, \dots$为其余零点。由@thm:ent-blaschke-condition知，$B$在$\mathbb{D}$上局部一致收敛，其零点即为$h$的零点，且阶数相同。设$B_N$为$z^m$与前$N$个因子的乘积。

由@prop:cif-factor可知，商$h/B_N$在$B_N$的零点处有可去奇点。有限乘积$B_N$在$\overline{\mathbb{D}}$上连续，且在圆周上模为$1$。因此，当$r \to 1$时$\delta_r = \min_{|z| = r} |B_N(z)| \to 1$成立。对于接近$1$的$r$，在圆周$|z| = r$上有$|h/B_N| \le c/\delta_r$，由最大模原理（@cor:cif-maximum-boundary）可知，同样的界在圆盘$|z| \le r$内也成立。令$r \to 1$，则$|h/B_N| \le c$在$\mathbb{D}$上成立。

设$N \to \infty$。在$B$的零点之外，$h/B_N \to h/B$，因此那里有$|h/B| \le c$。在阶为$k$的零点$a$附近，由@prop:cif-factor可写成$h = (z - a)^k h_1$和$B = (z - a)^k B_1$，其中$h_1(a) \ne 0$且$B_1(a) \ne 0$。所以$u = h/B$延拓为$\mathbb{D}$上的全纯函数，没有零点，并且由连续性有$|u| \le c$。最后，由于$|B| \le 1$在$\mathbb{D}$上成立，$|h| = |B| |u| \le |u|$；当$h$没有零点时，$B = 1$。所以$\sup |u| \ge c$。
:::

这兑现了N5第11.8节的承诺：Blaschke积承载$h$的零点，而因子$u$没有零点且具有相同的界。对于满足@thm:sptr-beurling的内函数$u$，因子$u/B$有界且没有零点。

::: check chk:sptr-link-n5
1. 求函数$F_x$关于$x = (0, 1, \frac12, \frac14, \ldots)$的表达式，并用两种方法计算$S^* F_x$。
2. 设$E$为满足$F(0) = F'(0) = 0$的$F \in H^2$的集合。证明$S(E) \subseteq E$，并求一个内函数$u$，使得$E = u H^2$。
3. 将@prop:sptr-blaschke-factorization应用于$h(z) = z (z - \frac12)$，求出$B$、$u$和$c$。
:::
