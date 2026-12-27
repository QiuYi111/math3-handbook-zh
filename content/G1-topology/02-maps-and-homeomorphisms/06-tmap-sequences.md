---
title: 数列与连续性
---

在度量空间中，映射连续当且仅当它保持序列的极限（@prop:mcont-sequential）。在拓扑空间中，这一结论有一半仍然成立。

::: proposition prop:tmap-sequential (连续映射保持极限。)
设$f \colon X \to Y$在$x$处连续，且$x_n \to x$在$X$中（@def:tsp-convergence）。那么$f(x_n) \to f(x)$。
:::

::: proof
设$V$是$f(x)$的一个邻域。$x$有某个邻域$U$满足$f(U) \subseteq V$。存在$N$，使得当$n \ge N$时$x_n \in U$，于是当$n \ge N$时$f(x_n) \in V$。
:::

::: lean prop:tmap-sequential
:::

逆命题不成立。它在N3中的证明用到了以某点为中心、半径为$1/n$的球，即一族可数的邻域，它们向该点收缩。有些空间没有这样的邻域族。

::: example ex:tmap-cocountable (一种保持极限但不连续的映射)
设$\mathbb{R}_c$是$\mathbb{R}$配备余可数拓扑，$\mathbb{R}_d$是$\mathbb{R}$配备离散拓扑。由@prop:tsp-cocountable-sequences可知，数列在$\mathbb{R}_c$中收敛于$x$，当且仅当从某一项起对所有的$n$都有$x_n = x$。在$\mathbb{R}_d$中同样如此，因为$\{ x \}$是$x$的邻域。所以恒等映射$\mathbb{R}_c \to \mathbb{R}_d$保持所有极限。但它不连续：$\{ 0 \}$在$\mathbb{R}_d$中是开集，在$\mathbb{R}_c$中却不是开集，因为它的补集不是可数的。
:::

@fig:tmap-sequential说明了序列$x_n = 1/n$在$\mathbb{R}_c$中不收敛于$0$的原因：除$x_n$外所有点的集合是开集，满足$0$，却不满足$x_n$。

::: figure fig:tmap-sequential {fig=g1-tmap-sequential width=0.95}
上图：余可数直线。粗集$U = \mathbb{R} \setminus \{ x_1, x_2, \dots \}$是开集且包含$0$，所以$x_n = 1/n$不收敛于$0$。下图：离散直线，其中$\{ 0 \}$是开集。恒等映射保持极限，而$\{ 0 \}$的原像不是开集。
:::

从这里出发，有两条路可走。第六章表明，如果每个点都有可数的一族邻域可以用来检验收敛性，就像在度量空间中那样，那么逆命题成立。第八章把序列换成网；网的指标集可以是任意有向集，而且用网时，逆命题在每个空间中都成立。

::: check chk:tmap-sequences
1. 设$X$具有离散拓扑。$X$中哪些序列收敛？证明从$X$到任一空间的每个映射都保持序列的极限。
2. 证明从$\mathbb{R}_c$到任意空间的映射保持序列的极限。
:::
