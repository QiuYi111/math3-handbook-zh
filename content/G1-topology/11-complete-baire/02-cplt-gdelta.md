---
title: $G_\delta$集合
---

度量空间的子空间在何种条件下是完备的？当且仅当该子空间是闭集时，它是完备的。通过引入新的度量，更多的子空间会变得完备。答案是$G_\delta$类集合，即可数个开集的交集（@def:baire-g-delta）。每个度量空间中的闭集$F$都是$G_\delta$集，即若干开集的交集$\{ x : d(x, F) < 1/n \}$。

::: theorem thm:cplt-open-subset (开集)
设$(X, d)$为完备度量空间，设$U \ne X$为开集，其补集为$F$。则
$$ \rho(x, y) = d(x, y) + \left| \frac{1}{d(x, F)} - \frac{1}{d(y, F)} \right| $$
是一个在$U$上的完备度量，它赋予$U$作为$X$子空间的拓扑结构。
:::

::: proof
对于$x \in U$我们有$d(x, F) > 0$，因为$F$是闭合的。所以$g(x) = 1/d(x, F)$是在$U$上的连续函数，且$\rho(x, y) = d(x, y) + |g(x) - g(y)|$是一个度量。由于$d \le \rho$，每个$d$-球包含同一个半径的$\rho$-球。由于$g$是连续的，对于$x \in U$和$\varepsilon > 0$，存在一个$\delta \le \varepsilon/2$，当$d(x, y) < \delta$时满足$|g(x) - g(y)| < \varepsilon/2$，然后得到$\rho(x, y) < \varepsilon$。因此两个度量具有相同的开集。

设$(x_n)$是$\rho$的柯西列。它也是$d$的柯西列，所以存在$x \in X$，使$x_n \to x$成立。数列$g(x_n)$是$\mathbb{R}$中的柯西列，因此被某个$M$所界。于是对每个$n$，有$d(x_n, F) \ge 1/M$，并且由于$d(\cdot, F)$连续，有$d(x, F) \ge 1/M$。所以$x \in U$，且$x_n \to x$在$U$中。这两个度量有相同的收敛列，所以$\rho(x_n, x) \to 0$。
:::

::: lean thm:cplt-open-subset
:::

$|g(x) - g(y)|$这个项在距离$F$两个靠近的点上值很大。一个趋向于$U$边界的序列不再是一个柯西序列（@fig:cplt-open-subset）。

::: figure fig:cplt-open-subset {fig=g1-cplt-open-subset width=0.9}
@thm:cplt-open-subset在平面上开圆盘$U$的度量。 (a) 点$x_n$趋近于边界圆$F$；当$d$较小时，它们彼此接近。 (b) 沿半径方向的函数$g(x) = 1/d(x, F)$图像：值$g(x_n)$无限增大，因此点$x_n$在$\rho$较大时彼此远离。
:::

::: theorem thm:cplt-alexandrov (兰兰与豪斯多夫)
一个$G_\delta$子集是完全度量空间。
:::

::: proof
设$d$为$X$上的完备相容度量，且$G = \bigcap_n U_n$对每个$U_n$均为开集。可假设$U_n \ne X$；在$G$上定义$F_n = X \setminus U_n$和$g_n(x) = 1/d(x, F_n)$。定义
$$ \rho(x, y) = d(x, y) + \sum_{n \ge 1} 2^{-n} \min \bigl( |g_n(x) - g_n(y)|, 1 \bigr) . $$
如同@thm:metz-countable-product和@thm:cplt-open-subset，$\rho$是$G$上的度量，其拓扑为$G$，因为每个$g_n$在$G$上连续。设$(x_k)$是$\rho$的一个柯西序列。它在$d$中也是柯西序列，因此$x_k \to x$属于$X$。对于每个$n$，数列$g_n(x_k)$构成一个柯西序列，故有界，且如前所述$x \in U_n$。所以$x \in G$，且$\rho(x_k, x) \to 0$。
:::

::: lean thm:cplt-alexandrov
:::

该结论在每个度量空间中成立。

::: theorem thm:cplt-gdelta-converse (完全可度量的子空间是$G_\delta$集)
设$Y$是度量空间$(X, d)$的一个子空间。若$Y$是完全度量的，则$Y$是$G_\delta$类的$X$。
:::

::: proof
设$\rho$是$Y$上一个完备的相容度量，设$\overline{Y}$是$Y$在$X$中的闭包。对$n \ge 1$，设$W_n$为$X$中开集$V$的并，其中各开集的$d$-直径小于$1/n$，并且与$Y$的交的$\rho$-直径小于$1/n$。每个$W_n$都是开集。每个$y \in Y$都属于$W_n$。以$y$为中心、半径为$1/(3n)$的$\rho$-球在$Y$中是开集，因此它等于$V$中的某个开集$V \cap Y$与$X$的交，并且我们可以把$V$缩小到$d$-直径小于$1/n$。

所以$Y \subseteq \overline{Y} \cap \bigcap_n W_n$。设$x$位于右侧。按$W_n$的定义选取开集$V_n \ni x$，并取$y_n \in V_1 \cap \dots \cap V_n \cap Y$，这是可能的，因为$x \in \overline{Y}$。对$m \ge n$，$y_m$和$y_n$都在$V_n \cap Y$中，所以$\rho(y_m, y_n) < 1/n$。所以$(y_n)$关于$\rho$是柯西序列，并收敛于某个$y \in Y$，对$d$也是如此。但$d(y_n, x) < 1/n$，所以$x = y \in Y$。所以$Y = \overline{Y} \cap \bigcap_n W_n$。闭集$\overline{Y}$是$G_\delta$集，所以$Y$也是。
:::

::: theorem thm:cplt-irrationals (无理数)
无理数集$\mathbb{P} = \mathbb{R} \setminus \mathbb{Q}$是完全可度量的。
:::

::: proof
集合$\mathbb{P}$是可数多个开集$\mathbb{R} \setminus \{ q \}$与$q \in \mathbb{Q}$的交集。应用@thm:cplt-alexandrov。
:::

::: lean thm:cplt-irrationals
:::

::: proposition prop:cplt-rationals (有理数)
空间 $\mathbb{Q}$ 不是完全可度量的。
:::

::: proof
如果真是这样，那它将是一个$G_\delta$的$\mathbb{R}$由@thm:cplt-gdelta-converse构成。由@prop:baire-rationals可知，这并不成立。一个直接证明使用了@cor:cplt-baire：集合$\mathbb{Q} \setminus \{ q \}$是可数的、稠密的开集，属于$\mathbb{Q}$，且其交集为空。
:::

::: check chk:cplt-gdelta
1. 将$[0, 1)$表示为$\mathbb{R}$中可数个开集的交集。
2. 对于$U = (0, \infty)$中的$\mathbb{R}$，@thm:cplt-open-subset的度量$\rho$是什么？
3. 兰兰所讨论的$[0, 1]$中无理数集合是否是完全可度量的？本所讨论的$[0, 1]$中有理数集合是否是完全可度量的？
:::
