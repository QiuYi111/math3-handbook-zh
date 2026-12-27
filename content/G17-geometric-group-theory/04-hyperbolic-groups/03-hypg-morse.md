---
title: 拟测地线保持接近
---

在平面上，一条拟测地线可能远离其端点之间的线段（@prop:qiso-spiral）。在双曲空间中则不可能，因为绕过一个大球体的路径会呈指数增长。半圆的半径为$D$，在$\mathbb{H}^2$中的长度为$\pi \sinh D$（@fig:hypg-morse）。

::: figure fig:hypg-morse {fig=g17-hypg-morse width=1.0}
(a) 圆盘中的一条拟测地线及其两端之间的测地线。该区域是测地线半径为$1$的邻域。(b) 绕过圆心在一条测地线上、半径分别为$1$、$2$和$3$的圆盘的路径。它们的长度分别为$3.69$、$11.39$和$31.47$，圆盘的直径长度分别为$2$、$4$和$6$。
:::

## 莫尔斯引理

这里一条路径是连续的，且其长度是有限的。

::: lemma lem:hypg-exponential (短路径彼此接近)
设$X$是$\delta$-双曲的，设$c$是从$p$到$q$的一条路径，长度不超过$2^N$，其中$N \geq 0$。则对于每个$x \in [p, q]$，它到$c$的像的距离不超过$N\delta + \frac12$。
:::

::: proof
如果长度不超过$1$，则$d(p, q) \leq 1$，且$x$距离$p$或$q$不超过$\frac12$。下面用归纳法继续。设$m$是将$c$分成两半的点。三角形$p, m, q$是细长的，因此$x$距离$[p, m]$或$[m, q]$上的某点$x'$不超过$\delta$。每一半的长度都不超过$2^{N-1}$，所以$x'$距离$c$的像不超过$(N-1)\delta + \frac12$。
:::

一条拟测地线可以有跳跃，因此我们用一条路径来代替它。

::: lemma lem:hypg-taming (拟测地线与路径)
设$\gamma \colon [a, b] \to X$是测地空间中的一条拟测地线，常数为$(L, C)$。存在一条从$\gamma(a)$到$\gamma(b)$的路径$c$，具有以下性质。

1. $c$中的每一个点都距$\gamma$中的某一点不超过$L + C$，$\gamma$中的每一个点都距$c$中的某一点不超过$L + C$。
2. $c$上任意两点$x, y$之间那一段的长度不超过$k_1 d(x, y) + k_2$，其中$k_1 = L(L + C)$，且$k_2 = (L + C)(3L(L + C) + 2)$。
:::

::: proof
节点是$a$、$b$以及它们之间的整数。设$c$由相邻节点的像之间的测地线组成。每条这样的测地线长度不超过$L + C$。这就得到了性质1。

设$m$和$n$分别为$x$和$y$中各段的外侧节点，使得$c$从$\gamma(m)$到$\gamma(n)$的部分包含二者。这一段至多有$|m - n| + 2$段。又有$d(\gamma(m), \gamma(n)) \leq d(x, y) + 2(L + C)$，所以
$$ |m - n| \leq L\bigl( d(x, y) + 2(L + C) + C \bigr) \leq L \, d(x, y) + 3L(L + C) . $$
将$|m - n| + 2$乘以$L + C$。
:::

::: theorem thm:hypg-morse (莫尔斯引理)
对所有的 $\delta \geq 0$、$L \geq 1$ 和 $C \geq 0$，存在一个数 $R$，使得以下结论成立。设 $X$ 是 $\delta$-双曲的，设 $\gamma \colon [a, b] \to X$ 是常数为 $(L, C)$ 的拟测地线，设 $[p, q]$ 是从 $p = \gamma(a)$ 到 $q = \gamma(b)$ 的测地线。则 $[p, q]$ 中的每个点都距离 $\gamma$ 中某点不超过 $R$，且 $\gamma$ 中的每个点都距离 $[p, q]$ 中某点不超过 $R$。这便是 **拟测地线的莫尔斯引理**。
:::

::: proof
取@lem:hypg-taming中的路径$c$。设$D$是$[p, q]$中的点到$c$的像的最大距离，设$x$是取得这个距离的点。

*$D$的一个上界。* 设$y \in [p, x]$到$x$的距离为$2D$；或者当$d(p, x) < 2D$时，设$y = p$。设$y'$是$c$中的点，满足$d(y, y') \leq D$，且当$y = p$时，$y' = p$。同样地取$z \in [x, q]$和$z'$。我们从$y$出发，沿测地线走到$y'$，再沿$c$走到$z'$，然后沿测地线走到$z$。这条路径始终在以$x$为中心、半径为$D$的开球之外。对于$c$，这正是$D$的取法；对于$y \neq p$，$[y, y']$中的点到$x$的距离至少为$2D - D$。由于$d(y', z') \leq 6D$，它的长度不超过$\Lambda = 2D + 6k_1D + k_2$。设$N$是满足$N \geq 0$和$2^N \geq \Lambda$的最小整数。由于$\Lambda \geq k_2 \geq 1$，有$N \leq \log_2 \Lambda + 1$。由@lem:hypg-exponential
$$ D \leq \delta \bigl( \log_2( (6k_1 + 2)D + k_2 ) + 1 \bigr) + \tfrac12 . $$ {#eq:hypg-morse-bound}
右边的增长速度比$D$慢。所以$D$被一个只依赖于$\delta, L, C$的数$D_0$所界住。

*路径始终靠近$[p, q]$。* 设$u$是$c$中的一点。它把$c$分成两部分。$[p, q]$中的每个点都距离其中一部分不超过$D_0$，属于每一部分的点各自构成一个闭集，并且这两个集合分别包含$p$和$q$。由于$[p, q]$是连通的，存在某个$w \in [p, q]$，它距离第一部分中的某点$v_1$和第二部分中的某点$v_2$都不超过$D_0$。于是$d(v_1, v_2) \leq 2D_0$，而$u$在$c$上位于这二者之间。所以$u$到$v_1$或$v_2$的距离不超过$\frac12(2k_1D_0 + k_2)$，到$w$的距离不超过$D_0(1 + k_1) + \frac12 k_2$。数$R = D_0(1 + k_1) + \frac12 k_2 + L + C$同时具有这两个性质。
:::

::: corollary cor:hypg-invariant (双曲空间与准等距映射)
设$f \colon X \to Y$是测地空间之间的准等距嵌入，常数为$(L, C)$。若$Y$是$\delta$-双曲的，则$X$是双曲的，常数为$L(2R + \delta + C)$，其中$R$是@thm:hypg-morse中的数。因此，若两个测地空间是准等距的，则二者都是双曲的，或者都不是。
:::

::: proof
设$p$位于$X$中三角形$x, y, z$的边$[x, y]$上。映射$f$把每条边映成常数为$(L, C)$的拟测地线。所以$f(p)$距离$[f(x), f(y)]$中某点不超过$R$。这个点距离$[f(y), f(z)]$或$[f(x), f(z)]$中某点不超过$\delta$，而那个点又距离$f(q)$不超过$R$，其中$q$是$[y, z]$或$[x, z]$中的点。所以$d(f(p), f(q)) \leq 2R + \delta$且$d(p, q) \leq L(2R + \delta + C)$。由@prop:qiso-inverse可得最后一句。
:::

所以$\mathbb{R}^2$在$\mathbb{H}^2$或在树中都没有准等距嵌入。

## 射线与直线

射线是测地线$[0, \infty) \to X$，测地线是测地线$\mathbb{R} \to X$。

::: lemma lem:hypg-limit (测地线的极限)
设$X$是一个正常度量空间，设$I$是$[0, \infty)$或$\mathbb{R}$。设$c_n \colon I_n \to X$是区间$I_n \subseteq I$上的测地线，使得$I$的每个紧致部分对所有充分大的$n$都包含在$I_n$中。若点$c_n(0)$位于同一个球内，则存在一个子列收敛到一条测地线$c \colon I \to X$，且在$I$的每个紧致部分上一致收敛。
:::

::: proof
对每个有理数$t \in I$，点$c_n(t)$都位于一个紧致球内。通过对角论证，存在一个子列对所有有理数$t$都收敛。设$J \subseteq I$是紧致的，且$\epsilon > 0$。$I$中有限多个有理数使得每个点$J$距离其中某个不超过$\epsilon$。$c_n$不增大距离，所以对于充分大的$m, n$，对所有的$t \in J$都有$d(c_m(t), c_n(t)) \leq 3\epsilon$。正常空间是完备的，因此该序列在$J$上一致收敛。极限保持距离。
:::

::: corollary cor:hypg-rays (射线与直线上的莫尔斯引理)
设$X$是正常的且$\delta$-双曲的，设$\gamma \colon I \to X$是一条拟测地线，常数为$(L, C)$，其中$I$是$[0, \infty)$或$\mathbb{R}$。则存在一条测地线$c \colon I \to X$，使得$c$中的每个点都距离$\gamma$中某点不超过$R + 1$，且$\gamma$中的每个点都距离$c$中某点不超过$R + 1$。当$I = [0, \infty)$时，可以取$c(0) = \gamma(0)$。
:::

::: proof
设$c_n$是从$\gamma(0)$到$\gamma(n)$的测地线。当$I = \mathbb{R}$时，让它从$\gamma(-n)$走到$\gamma(n)$，参数的选取使得$d(c_n(0), \gamma(0)) \leq R$。距离$d(\gamma(0), \gamma(\pm n))$趋于$\infty$，因此@lem:hypg-limit适用，并给出$c$作为某个子列的极限。每个$c_n(t)$都距离$\gamma$中某点不超过$R$，所以$c(t)$也距离某点不超过$R + 1$。设$t \in I$。当$n \geq |t|$时，点$\gamma(t)$距离某个$c_n(s_n)$不超过$R$。$s_n$是有界的，因此由一致收敛性，当$n$充分大时，$\gamma(t)$距离$c(s_n)$不超过$R + 1$。
:::

## 双曲群

::: definition def:hypg-group (双曲群)
**双曲群** 是一个有限生成群$G$，使得对于某个有限生成集$S$，其凯莱图$\mathrm{Cay}(G, S)$是双曲的。
:::

两个有限生成集对应的凯莱图是准等距的（@prop:qiso-first）。由@cor:hypg-invariant可知，其中一个是双曲的当且仅当另一个是，但$\delta$可能改变。当我们说$G$是$\delta$-双曲的时，已经固定了一个有限集$S$。一个与双曲群准等距的有限生成群是双曲的。

::: example ex:hypg-groups (最初的例子)
1. 有限群是双曲的，因为它们的凯莱图是有界的。有限秩的自由群的凯莱图是一棵树，因此它们是双曲的。
2. 在正常的测地双曲空间上几何作用的群是双曲的，由@thm:qiso-svarc-milnor可知。所以当$g \geq 2$时，$\pi_1(M_g)$是双曲的（@thm:qiso-octagon）。
3. $G$中有限指数的子群是双曲的，当且仅当$G$是（@exr:hypg-finite-index）。
4. $\mathbb{Z}^2$不是双曲的，由@ex:hypg-lattice可知。
5. 设$G = \mathbb{Z}/2 * \mathbb{Z}/3$，其生成元为$c, u$，阶分别为$2$和$3$。如果每个对应于$u$的三角形都收缩成一个点（@exr:wmet-triangle-tree），那么其简单凯莱图变成一棵树$T$。设$x, y$是$T$中像的距离为$n$的顶点。它们之间的最短路径有$n$条边，分别对应于$c$，并且在$n + 1$个三角形中每个至多有一条边。所以$n \leq d(x, y) \leq 2n + 1$，该图与一棵树准等距，且$G$是双曲的。
:::

## 在短段上是测地线的路径

在双曲空间中，路径的一小段能反映整条路径的性质。在平面上这不成立：大圆在每一点附近几乎都是直的。设$k > 0$。一条$k$-局部测地线是映射$c \colon [a, b] \to X$，满足：对所有$s, t$，只要$|s - t| \leq k$就成立$d(c(s), c(t)) = |s - t|$。

::: theorem thm:hypg-local-geodesic (局部测地线)
设$X$为$\delta$-双曲的，$k > 8\delta$，且设$c \colon [a, b] \to X$是一条$k$-局部测地线。设$\sigma$是从$c(a)$到$c(b)$的一条测地线。

1. $c$中的每一个点都距离$\sigma$不超过$2\delta$。
2. $\sigma$中的每一个点都距离$c$不超过$3\delta$。
3. 对所有$s, t \in [a, b]$，都有$\bigl( 1 - \frac{4\delta}{k} \bigr) |s - t| - 2\delta \leq d(c(s), c(t)) \leq |s - t|$。因此$c$是以常数$(2, 2\delta)$为参数的拟测地线。
4. 如果 $a < b$，那么 $c(a) \neq c(b)$。
:::

::: proof
若$b - a \leq k$，则$c$是一条测地线。这时3和4成立。即使把条件放宽到$\delta$，1和2也仍然成立，因为$c$和$\sigma$是一个三角形的两条边，第三边的长度为$0$。所以设$b - a > k$。

1. 设$x = c(t)$是到$\sigma$距离最大的点。我们选取两点$y = c(t_1)$和$z = c(t_2)$，满足$t_1 \leq t \leq t_2$和$t_2 - t_1 \leq k$，使得$t - t_1 > 4\delta$或$t_1 = a$成立，且$t_2 - t > 4\delta$或$t_2 = b$成立。这是可能的，因为$k > 8\delta$。设$y'$和$z'$分别是$\sigma$上离$y$和$z$最近的点。$c$从$y$到$z$的部分是一条测地线。在四边形$y, z, z', y'$中，它是其中一条边，所以$x$与三条边之一上的某点$w$的距离不超过$2\delta$。假设$w \in [y, y']$和$t_1 > a$。则
$$ d(x, y') - d(y, y') \leq d(x, w) - d(w, y) \leq 2d(x, w) - d(x, y) < 4\delta - 4\delta = 0 . $$
所以$x$比$y$更接近$\sigma$，矛盾。情形$w \in [z, z']$（此时$t_2 < b$）同理。如果$t_1 = a$或$t_2 = b$，那么$y = y'$或$z = z'$落在$\sigma$上。所以在所有情形下都有$w \in \sigma$。

2. 设$p \in \sigma$。在$[a, b]$中，其像落在$\sigma$中位于$p$之前的那部分$2\delta$邻域内的点，构成一个闭集，且$a$在其中。位于$p$之后的那部分给出一个闭集，且$b$在其中。由第1部分，它们覆盖$[a, b]$。因此存在某个$x = c(t)$，它到$p$之前的一点$u$以及$p$之后的一点$v$的距离都在$2\delta$以内。在三角形$x, u, v$中，点$p \in [u, v]$到$[x, u]$或$[x, v]$的距离在$\delta$以内，因而到$x$的距离在$3\delta$以内。

3. 上界成立，因为每个区间都是长度至多为$k$的若干区间的并集。$c$的每个限制仍是$k$-局部测地线。因此对于下界，设$s = a$和$t = b$。对于$t \in [a, b]$，设$h(t)$为$c(a)$到$\sigma$中满足：距$c(t)$不超过$2\delta$的点的距离，其中$h(a) = 0$且$h(b) = d(c(a), c(b))$。对于$|s - t| \leq k$，数$|h(s) - h(t)|$和$|s - t|$相差至多为$4\delta$。对$a \leq t \leq b - k$，设$g(t) = h(t + k) - h(t)$。则$|g(t)| \geq k - 4\delta$。如果$|s - t| \leq \epsilon$，那么$|g(s) - g(t)| \leq 2\epsilon + 8\delta$；当$\epsilon$足够小时，它小于$2(k - 4\delta)$。所以$g(s)$和$g(t)$同号。因此所有$g(t)$都与$g(a) = h(a + k) \geq 0$同号，且$g(t) \geq k - 4\delta$。把$b - a = mk + r$写成$m$为整数且$0 \leq r < k$的形式。由于$h(a + r) \geq r - 2\delta$，
$$ d(c(a), c(b)) = h(b) \geq r - 2\delta + m(k - 4\delta) \geq \bigl( 1 - \tfrac{4\delta}{k} \bigr)(b - a) - 2\delta . $$

4. 若$c(a) = c(b)$，则$\sigma$是一个点，且根据第1部分，每个$c(t)$到$c(a)$的距离都不超过$2\delta$。但$d(c(a), c(a + k)) = k > 2\delta$。
:::

::: check chk:hypg-morse
1. 设$\delta = 0$。连续拟测地线的@eq:hypg-morse-bound在树中说的是什么？
2. 在树中，对于很小的$k$，@thm:hypg-local-geodesic说的是什么？
3. 绕长度为$1$的圆周走$n$圈的路径是一条$\frac12$-局部测地线，而且这个圆周是双曲的。为什么@thm:hypg-local-geodesic不适用？
:::
