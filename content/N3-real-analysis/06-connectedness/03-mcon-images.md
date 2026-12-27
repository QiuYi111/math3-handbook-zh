---
title: 像、并集与闭包
---

区间是最基本的连通集。本节用区间构造更多连通集，用到三种工具：连续像、有公共点的并集、闭包。每个证明都用@prop:mcon-two-values这个判别法，其中的映射取值于$\{ 0, 1 \}$。

## 连续像

::: theorem thm:mcon-image (连通集的连续像)
设$f \colon X \to Y$连续，且$A \subseteq X$连通，则$f(A)$是连通集。
:::

::: proof
设$g \colon f(A) \to \{ 0, 1 \}$连续。从子空间$A$到$\{ 0, 1 \}$的映射$g \circ f$连续，因此是常值的，因为$A$连通。$f(A)$中的每一点都是某个$a \in A$处的$f(a)$，所以$g$在$f(A)$上是常值的。因此$f(A)$通过了@prop:mcon-two-values的判别。
:::

::: lean thm:mcon-image
:::

同胚和它的逆映射都把连通集映成连通集。所以连通性是@def:mcont-topological-property意义下的拓扑性质。对实值函数，使用@thm:mcon-intervals的定理就得到 N1 的结果：区间的像是区间（@cor:int-image-interval）。

::: example ex:mcon-images (连通集作为像集)
1. 圆$S = \{ (\cos t, \sin t) : t \in [0, 2\pi] \}$是$[0, 2\pi]$在连续映射下的像，所以它是连通集。
2. 设$f$在区间$I$上连续。图像$\{ (x, f(x)) : x \in I \}$是$I$在连续映射$x \mapsto (x, f(x))$下的像，所以它是连通集。
3. $\mathbb{R}^n$中两点之间的线段$[x, y] = \{ x + t (y - x) : t \in [0, 1] \}$是$[0, 1]$的像，所以它是连通集。
:::

::: example ex:mcon-opposite-points (圆上的对径点)
设$f$是圆周$S$上的连续实值函数，例如赤道上的温度。我们证明存在一对相对的点，函数值相同。令$g(p) = f(p) - f(-p)$，其中$p \in S$。那么$g$连续，且$g(-p) = -g(p)$。所以$g$取到$\ge 0$和$\le 0$，而$0$介于二者之间。由@cor:mcon-ivt知，存在$p$，使$g(p) = 0$，即$f(p) = f(-p)$。
:::

## 并集

两个连通集的并集可能断成几块，如$[0, 1] \cup [2, 3]$所示。如果两个集合有公共点，如@fig:mcon-union-common-point所示，它们的并集就仍是一个整体。

::: proposition prop:mcon-unions (连通集合的并集)
1. 设$(A_i)_{i \in I}$为具有公共点$p$的连通集。则$\bigcup_{i} A_i$是连通集。
2. 设$A_0$连通，且每个连通集$A_i$都与$A_0$相交。那么$A_0 \cup \bigcup_{i} A_i$连通。
:::

::: proof
*第一部分。* 设$g$是从$B = \bigcup_i A_i$到$\{ 0, 1 \}$的连续映射。在每个连通集$A_i$上，映射$g$是常值的，其值为$g(p)$。$B$中的每一点都属于某个$A_i$，所以$g$是常值的，于是可用@prop:mcon-two-values。

*第二部分.* 如果$A_0$为空，则没有集合$A_i$，无需证明。否则取$p \in A_0$。对每个$i$，选取一点$q_i \in A_0 \cap A_i$。用公共点$q_i$的第1部分可知$A_0 \cup A_i$是一个连通集。这些集合都包含$p$，第1部分同样适用于它们。
:::

::: lean prop:mcon-unions
:::

::: figure fig:mcon-union-common-point {fig=n3-mcon-union-common-point width=0.6}
线段$A_1$、圆$A_2$和波浪曲线$A_3$，都经过同一个公共点$p$。它们的并集是连通集。
:::

第一部分给出了最常用的连通空间$\mathbb{R}^n$。每条直线$\{ t v : t \in \mathbb{R} \}$是$\mathbb{R}$在映射<$0$→? 下的像，因此是连通集，且都包含$0$。所以$\mathbb{R}^n$是连通空间。同样，以$c$为中心、以$\mathbb{R}^n$中的正数为半径的开球或闭球，是从$c$到球中各点的线段的并集。每条这样的线段都在球内，因为点$c + t (x - c)$到$c$的距离是$t \lVert x - c \rVert \le \lVert x - c \rVert$。所以$\mathbb{R}^n$的每个球都是连通集。

## 闭包

::: proposition prop:mcon-closure (连通集与其闭包之间的集合)
设$A$为一个连通集，且设$A \subseteq B \subseteq \overline{A}$。则$B$是一个连通集。特别地，$\overline{A}$是一个连通集。
:::

::: proof
设$g \colon B \to \{ 0, 1 \}$连续。若$A$为空，则$B$也为空。否则$g$在$A$上为常数，取值为$v$。每个$b \in B$都在$\overline{A}$中，因此由@thm:mtop-closure-limits可知，存在$A$中的序列$(a_n)$，使得$a_n \to b$。由于$g$连续，故$g(b) = \lim g(a_n) = v$。所以$g$在$B$上为常数。
:::

::: lean prop:mcon-closure
:::

给连通集添上极限点，它仍是连通的。区间$(0, 1)$由此得到区间$(0, 1]$、$[0, 1)$和$[0, 1]$。一个不太规则的情形是$\sin(1/x)$在$0 < x \le 1$上的图象$G$。由@ex:mcon-images可知它是连通集，其闭包也是。由@sec:mcon-paths可知，该闭包中有两个点无法由连续曲线相连。

一个连通集的内部可能会分裂。平面上两个相切于一点的闭圆盘，其并集是连通的，但并集的内部是两个没有公共点的开圆盘（@exr:mcon-closure-interior）。

::: check chk:mcon-images
1. 证明集合$\{ (x, y) \in \mathbb{R}^2 : y = x^2 \} \cup \{ (x, 0) : x \in \mathbb{R} \}$没有分离。
2. 比较$(0, 1) \cup (1, 2)$与$(0, 1) \cup [1, 2)$。哪一个连通？若连通，用@prop:mcon-closure或@prop:mcon-unions证明。
3. 证明从连通空间到$\mathbb{Z}$的连续映射是常值映射。
:::
