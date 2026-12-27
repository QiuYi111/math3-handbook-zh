---
title: 分离闭集的函数
---

在度量空间上有许多连续实函数。@ex:mcont-distance中的距离函数是连续的，而且可以组合成在给定集合上取给定值的函数。本节构造一个连续函数，它在一个闭集上取$0$，在另一个闭集上取$1$。

起点是点到集合的距离。根据闭包的定义（@def:mtop-closure），$d(x, A) = 0$当且仅当$x \in \overline{A}$。因此，对于一个闭集$A$，
$$ d(x, A) = 0 \quad \text{exactly when} \quad x \in A . $$ {#eq:mcont-zero-set}

::: proposition prop:mcont-urysohn (一个分离两个闭集的函数)
设$A$和$B$是度量空间$X$中不相交的非空闭集，并定义
$$ g(x) = \frac{d(x, A)}{d(x, A) + d(x, B)} , \qquad x \in X . $$
则$g$是从$X$到$[0, 1]$的连续映射，其中$g(x) = 0$当且仅当$x \in A$，$g(x) = 1$当且仅当$x \in B$。
:::

::: proof
分母处处为正。如果 $d(x, A) + d(x, B) = 0$，那么两个距离都是 $0$。根据 @eq:mcont-zero-set，点 $x$ 就属于 $A \cap B$，可这个交集是空集。由 @ex:mcont-distance 可知，分子和分母都连续，再由 @prop:mcont-composition 可知 $g$ 连续。分子不超过分母，所以函数值都在 $[0, 1]$ 内。最后，$g(x) = 0$ 当且仅当 $d(x, A) = 0$，而 $g(x) = 1$ 当且仅当 $d(x, B) = 0$。由 @eq:mcont-zero-set，满足这两个条件的点分别是 $A$ 和 $B$ 中的点。
:::

::: lean prop:mcont-urysohn
:::

@fig:mcont-urysohn展示了对平面中的正方形$A$和圆盘$B$所作的函数$g$的等值线。对任意两个数$a$和$b$，函数$a + (b - a) g$连续，在$A$上等于$a$，在$B$上等于$b$。

::: figure fig:mcont-urysohn {fig=n3-mcont-urysohn width=0.95}
对平面中的闭正方形$A$和闭圆盘$B$，$g(x) = d(x, A)/(d(x, A) + d(x, B))$在取值$0.1$、$0.2$、$0.5$、$0.8$和$0.9$处的等值线。该函数在$A$上为$0$，在$B$上为$1$。远离这两个集合时，函数值接近$\tfrac12$，因为此时两个距离几乎相等。
:::

这类函数以帕维尔·乌里松命名。他证明了这类函数在更广泛的空间类中也存在，那里没有度量可用。在这种情况下，证明要困难得多。在度量空间中，距离使这类函数可以用公式表示。

## 推论

命题与@eq:mcont-zero-set给出了度量空间中闭集的三个性质。

::: corollary cor:mcont-closed-sets (度量空间的闭集)
设$X$为一个度量空间。

1. 每个闭集$A$属于$X$，都是某个连续函数$f \colon X \to [0, \infty)$的零点集$\{ x : f(x) = 0 \}$。
2. 每一个闭集$A$都是可数多个开集$U_n = \{ x : d(x, A) < 1/n \}$的交集。
3. 两个不相交的闭集$A$和$B$分别位于两个不相交的开集$U \supseteq A$和$V \supseteq B$中。
:::

::: proof
1. 当$A$非空时取$f(x) = d(x, A)$，当$A$为空时取$f = 1$。
2. 由@thm:mcont-open-preimage可知，每个$U_n$都是开集，并且包含$A$。如果点属于所有$U_n$，则该点满足$d(x, A) = 0$，所以由@eq:mcont-zero-set可知它属于$A$。
3. 当$A$或$B$为空集时，取$U = A$和$V = X$，或者反过来取。否则取$U = \{ g < \tfrac12 \}$和$V = \{ g > \tfrac12 \}$，其中$g$来自@prop:mcont-urysohn。由@thm:mcont-open-preimage可知，两者都是开集，并且它们互不相交。
:::

::: lean cor:mcont-closed-sets
:::

第二部分指出，每一个闭集都是可数个开集的交集。取补集后，每一个开集都是可数个闭集的并集。第九章和第十三章会再次涉及这类集合。

如果$A$不是闭集，那么$A \subseteq X$上的连续函数不一定能延拓为$X$上的连续函数。例如，函数$\sin(1/x)$在$(0, 1]$上没有到$[0, 1]$的连续延拓。在闭集上，每个有界连续实值函数都能延拓到整个空间，并保持相同的界。这是蒂策定理，由@exr:mcont-tietze根据@prop:mcont-urysohn证明。

::: check chk:mcont-urysohn
1. 对于$A = \{ 0 \}$和$B = \{ 1 \}$在$\mathbb{R}$中的情况，将$g$的@prop:mcont-urysohn在每个区间$(-\infty, 0]$、$[0, 1]$和$[1, \infty)$上写成一个公式。
2. 设$A$为整数集合。找出一个在$\mathbb{R}$上连续的函数，其零点集为$A$，且不涉及距离。
3. 求一个连续函数$f \colon \mathbb{R}^2 \to [0, 1]$，使得$f = 0$在$x$轴上成立，$f = 1$在双曲线$xy = 1$上成立。这样的$f$能否一致连续？
:::
