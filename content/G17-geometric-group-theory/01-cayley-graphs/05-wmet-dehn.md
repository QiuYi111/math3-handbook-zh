---
title: 关系式的面积
---

在$\mathbb{Z}^2$中，词$x^n y^n x^{-n} y^{-n}$等于$1$。对应的回路是边长为$n$的正方形边界。从$xy = yx$出发证明这个关系时，需要用单位正方形填满这个正方形，每用一次关系式就对应一个单位正方形。你需要多少个？

## 面积

本节中$\langle S \mid R \rangle$是$G$的有限表示，$M$是关系式长度的最大值。

::: definition def:wmet-area (词的面积)
设$w$是$S$中的词，且$w = 1$在$G$中。**词的面积**、$w$，记作$\operatorname{Area}(w)$，是满足下列条件的最小$N$：存在$u_i \in F(S)$、$r_i \in R$和$\varepsilon_i = \pm 1$，使得
$$ w = \prod_{i=1}^{N} u_i r_i^{\varepsilon_i} u_i^{-1} \quad \text{in } F(S) . $$ {#eq:wmet-area}
:::

这样的乘积存在，因为$w \in \langle\langle R \rangle\rangle$。由定义，词$w$、$w^{-1}$和$uwu^{-1}$的面积相同，且$\operatorname{Area}(vw) \le \operatorname{Area}(v) + \operatorname{Area}(w)$。在图中，$u r u^{-1}$是一个带柄的圆盘；当它们相乘时，柄相互折叠起来，圆盘填满$w$的回路（@fig:wmet-area）。

::: figure fig:wmet-area {fig=g17-wmet-area width=0.95}
$x^3 y^3 x^{-3} y^{-3}$在$\mathbb{Z}^2$的凯莱图中的回路，边从$g$到$gx$指向右，到$gy$指向上。(a) 九个正方形把它填满。数字给出@prop:wmet-area-square的证明中乘积的次序，粗线是第$3$个正方形的柄$u_3 = x^2y^2$。(b) 如果去掉第$1$个正方形，八个正方形填满剩下的回路$x^2 y x y^2 x^{-3} y^{-3}$。
:::

::: proposition prop:wmet-area-square (正方形的面积)
在$\mathbb{Z}^2$的表示$\langle x, y \mid [x, y] \rangle$中，对每个$n \ge 1$，词$x^n y^n x^{-n} y^{-n}$的面积都是$n^2$。
:::

::: proof
对于上界，我们使用两个恒等式，它们在每个群中都成立，并可由对$n$的归纳法得到：
$$ [x^n, h] = \prod_{i=1}^{n} x^{n-i} [x, h] x^{-(n-i)} , \qquad [x, y^n] = \prod_{j=1}^{n} y^{j-1} [x, y] y^{-(j-1)} . $$ {#eq:wmet-commutator-powers}
令$h = y^n$，则用它将$[x^n, y^n]$写成$n^2$个$[x, y]$的共轭的乘积。

对于下界，令$E_{ij}$为$3 \times 3$矩阵，在$(i, j)$处为$1$，其他位置为$0$。令$X = I + E_{12}$，$Y = I + E_{23}$，$Z = I + E_{13}$。则$Z^m = I + mE_{13}$，且$Z$与$X$、$Y$都可交换。乘开得$X^nY^n = Z^{n^2} Y^nX^n$，所以$[X^n, Y^n] = Z^{n^2}$，且$[X, Y] = Z$。令$\varphi \colon F(\{x, y\}) \to \mathrm{GL}(3, \mathbb{Z})$把$x$映到$X$，把$y$映到$Y$。它把$[x, y]^{\pm 1}$的每个共轭映到$Z^{\pm 1}$。所以$N$个这样的共轭的乘积映到$Z^m$，其中$|m| \le N$。词$[x^n, y^n]$映到$Z^{n^2}$，所以$N \ge n^2$。
:::

所以$x^3y^3x^{-3}y^{-3}$的面积是$9$。下界来自一个更大的群，其中关系式不是$1$，而是中心的。@sec:wmet-gallery研究了这个群。

## 德恩函数

::: definition def:wmet-dehn-function (德恩函数)
该表示的**德恩函数**是这样的函数$\delta$：$\delta(n)$是$S$中满足$\ell(w) \le n$且$w = 1$在$G$中的词$w$的面积的最大值。

对于函数$f, g \colon \mathbb{N} \to [0, \infty)$，如果存在整数$C \ge 1$，使得$f(n) \le C g(Cn + C) + Cn + C$对所有$n$都成立，我们就记作$f \preceq g$。
:::

最大值是在有限多个词上取的。关系$\preceq$中的线性项是必需的。表示$\langle a \mid \varnothing \rangle$和$\langle a, b \mid b \rangle$都给出$\mathbb{Z}$。前者有$\delta = 0$。在后一个表示中，词$b^n$的面积是$n$，因为统计字母$b$的个数、映到$\mathbb{Z}$的同态把$b^{\pm 1}$的每个共轭都映到$\pm 1$。

::: proposition prop:wmet-dehn-invariant (面积的增长率只取决于群)
设$\delta$和$\delta'$是同一个群的两个有限表示$\langle S \mid R \rangle$和$\langle T \mid Q \rangle$的德恩函数。则$\delta \preceq \delta'$且$\delta' \preceq \delta$。
:::

::: proof
由对称性，只需证明$\delta \preceq \delta'$。取保持$G$中指定元素不变的同态$\alpha \colon F(S) \to F(T)$和$\beta \colon F(T) \to F(S)$，如@prop:wmet-fp-generators的证明中那样。设$L$是词$\alpha(s)$长度的最大值。满足$q \in Q$的词$\beta(q)$和满足$s \in S$的词$s^{-1}\beta(\alpha(s))$在$G$中都等于$1$。设$A$为它们面积中的最大值。

设$w = x_1 \cdots x_n$是$S$中的词，且$w = 1$在$G$中。则$\alpha(w)$的长度至多为$Ln$，所以它是至多$\delta'(Ln)$个形如$q^{\pm 1}$的元素的乘积。应用$\beta$：词$\beta(\alpha(w))$的面积至多为$A \delta'(Ln)$。现在把它与$w$比较。我们有$\beta(\alpha(x_i)) = x_ic_i$，其中由面积规则，$c_i$的面积至多为$A$。在乘积$x_1c_1x_2c_2 \cdots x_nc_n$中把$c_i$移到左边。每个都变成一个共轭，所以$\beta(\alpha(w)) = c_1' \cdots c_n' w$，其中$\operatorname{Area}(c_i') \le A$。所以$\operatorname{Area}(w) \le A \delta'(Ln) + An$。由于$\delta'$单调不减，$C = \max(A, L, 1)$正是我们需要的常数。
:::

$\mathbb{Z}^2$的德恩函数按$n^2$增长。由@prop:wmet-area-square，$\delta(4n) \ge n^2$。另一方面，长度为$n$且等于$1$的词，至多经过$n^2$次相邻字母的交换就能排好序，每次交换花费一个关系式。第 4 章证明了双曲群具有线性德恩函数，并陈述了其逆命题。

## 词问题

要把面积变成算法，我们需要在@eq:wmet-area中对柄$u_i$的长度的上界。

::: lemma lem:wmet-sticks (短柄)
设$w = 1$在$G$中，$\ell(w) = n$且$\operatorname{Area}(w) = N \ge 1$。则$w$可以写成如@eq:wmet-area中的乘积，有$N$个因子，且对每个$i$都有$\ell(u_i) \le 2n + 3MN$。
:::

::: proof
我们可以假定$w$是约化的。取一个含$N$个因子的乘积，并在平面上画出它。对每个$i$，从点$o$画一条柄，读出$u_i$，在柄的末端画一个回路，读出$r_i^{\varepsilon_i}$，并围住一个面。沿整个图形外圈走的路径正好读出这个乘积。如果这个外圈词不是约化的，外圈上相邻的两条边读出$x$和$x^{-1}$。设第一条边从$a$到$b$，第二条从$b$到$c$。若$c \ne a$，就在平面内把它们折合在一起。若$c = a$，它们要么围住图形的一部分，要么是同一条边走了两遍；这时我们就把这部分剪掉。两种情形下，外圈词都去掉一对$xx^{-1}$，而且不增加面。经过有限步后，外圈词成为约化的，所以它就是$w$。

现在每条边或者属于一个面，或者在外圈上，所以边至多有$E = MN + n$条。我们把图形拆开。如果还有面，那么某个面的边$x$落在外圈上。设外圈词为$pxq$，该面的边界从$x$的起点开始读出$xv$。则$pxq = p(xv)p^{-1} \cdot pv^{-1}q$在$F(S)$中成立。删去边$x$和这个面。剩下的图形是连通的，面数减少一个，其外圈词为$pv^{-1}q$。当没有面剩下时，图形是一棵树，其外圈词在$F(S)$中等于$1$。所以$w$是至多$N$个形如$p(xv)p^{-1}$的共轭的乘积。词$p$沿外圈走，每条边至多经过两次，所以$\ell(p) \le 2E$。词$xv$是一个关系式或其逆，只是从另一个起点读出。这使$p$至多改变$M$个字母，且$2E + M \le 2n + 3MN$。因子个数为$N$，因为$N$就是面积。
:::

如果某个算法能从$n$求出$f(n)$，函数$f \colon \mathbb{N} \to \mathbb{N}$就是*可计算的*。

::: theorem thm:wmet-word-problem (词问题与德恩函数)
设$\langle S \mid R \rangle$是有限表示，其德恩函数为$\delta$。$\langle S \mid R \rangle$的词问题可解，当且仅当存在可计算函数$f \colon \mathbb{N} \to \mathbb{N}$，使得对所有$n$都有$\delta(n) \le f(n)$。
:::

::: proof
假设$f$存在，设$w$是长度为$n$的词。列出如@eq:wmet-area所示、至多含$f(n)$个因子且满足$\ell(u_i) \le 2n + 3Mf(n)$的所有乘积。这个列表是有限的。由@lem:wmet-sticks，如果$w = 1$在$G$中成立，列表中就含有$w$的约化形式；否则不含。

现在假设有一个算法能解决字问题。给定$n$，用它找出所有长度不超过$n$、在$G$中等于$1$的字。按@eq:wmet-area把每个字的所有乘积按某个固定顺序列出来，直到这个字出现为止。设$f(n)$是所列乘积中因子个数的最大值。那么$f$是可计算的，并且$\delta(n) \le f(n)$。
:::

根据诺维科夫与博恩定理，某个有限呈现的字问题不可解（@thm:pres-novikov-boone，在A3中陈述，未证明）。设$\delta$为其德恩函数，$f$为一个可计算函数。则$\delta(n) > f(n)$对无穷多个$n$成立。否则，只需在有限多个位置改变$f$，就能得到$\delta$的一个可计算上界。因此，没有可计算函数能以字长为自变量，限制证明一个字为$1$所需的定义关系个数。

::: check chk:wmet-dehn
1. $x^2 y x^{-2} y^{-1}$在$\langle x, y \mid [x, y] \rangle$中的面积是多少？
2. 在$\langle a \mid a^3 \rangle$中，$a^{3k}$的面积是多少？
3. 一个呈现的德恩函数对所有$n$都满足$\delta(n) \le 5n + 3$。它的字问题可解吗？
:::
