---
title: 正则曲面作为子流形
---

第3节的G3部分通过参数化研究了 $\mathbb{R}^3$ 中的曲面，并证明了函数图像和正则水平集都是曲面。本节说明，它所研究的曲面就是 $\mathbb{R}^3$ 中维数为 $2$ 的嵌入子流形，并且它的两个主要定理是本章定理的特例。

## 正则曲面是嵌入子流形 {#sec:sie-link-g3-surfaces link=G3}

设 $S \subseteq \mathbb{R}^3$ 是正则曲面（ @def:rsf-regular-surface ）。由 @prop:smf-regular-surface，它是光滑的 $2$ 维流形，其坐标卡是参数化的逆映射 $\mathbf{x}^{-1}$。在坐标卡 $\mathbf{x}^{-1}$ 和 $\mathbb{R}^3$ 的恒等坐标卡下，包含映射 $\iota$ 的局部表示为 $\mathbf{x}$。由定义的条件3，它的微分是单射，所以 $\iota$ 是浸入。由条件2， $\mathbf{x}$ 是同胚地映到 $S$ 的开集 $V \cap S$ 上（子空间拓扑），所以流形 $S$ 的拓扑就是子空间拓扑。因此 $\iota$ 是光滑嵌入，而 $S$ 是 $\mathbb{R}^3$ 中维数为 $2$ 的嵌入子流形。

反过来，设$S$是$\mathbb{R}^3$中维数为$2$的嵌入子流形，$(V, \varphi)$是一个切片坐标图。映射$\mathbf{x}(u, v) = \varphi^{-1}(u, v, 0)$在$(u, v)$中由$(u, v, 0) \in \varphi(V)$给出的开集上是光滑的，它是到$V \cap S$的同胚，且由于$\varphi^{-1}$是微分同胚，它的微分是单射。因此$\mathbf{x}$是G3意义下的参数化，且$S$是正则曲面。两种概念一致，由@thm:sie-slice-chart中的唯一性，光滑结构也一致。

G3的定理现在可由本章推出。

- @thm:rsf-level-set是@thm:sie-regular-level-set对于定义在开集$W \subseteq \mathbb{R}^3$上的函数$F \colon W \to \mathbb{R}$，满足$m - n = 3 - 1 = 2$。核公式@eq:sie-kernel说明，在$\mathbf{p}$处的切平面是垂直于$\nabla F(\mathbf{p})$的平面。
- @thm:rsf-graph是@prop:sie-graph，其中$m = 2$，$n = 1$。它的切片坐标图$(x, y, z) \mapsto (x, y, z - f(x, y))$把图形变平。
- @prop:rsf-local-graph表明，每个正则曲面局部上都是某个坐标平面上的图。这正是@prop:sie-graph的切片坐标图换个方式理解。它也可由秩定理推出：$S$到某个坐标平面上的投影，在使得$d\mathbf{x}$的秩为$2$的坐标平面上，是一个局部微分同胚。
- @prop:rsf-cone表明，锥面$x^2 + y^2 = z^2$在其顶点处不是正则的。@sec:sie-level-sets通过切向量给出了第二种证明：锥面上的直线在顶点处的速度向量张成$\mathbb{R}^3$。

新观点增加了什么？首先，环境空间可以是任意流形，因此矩阵群与球面之间映射的水平集都由同一定理覆盖。其次，G3 之前没有空间容纳自相交的曲面。现在，具有单射微分的参数化曲面（例如带有自相交曲线的环面浸入）被称为浸入子流形，或一个非单射的浸入。第三，@thm:sie-slice-chart中的唯一性表明，正则曲面的光滑结构仅依赖于点集，而不依赖于所选的参数化方式。

::: check chk:sie-link-g3
1. 将半径为$2$的球表示为一个正则水平集，并给出其在$(0, 0, 2)$处的切平面。
2. 曲面$z = x^2 - y^2$是一张图。给出一个覆盖整个曲面的切片坐标图。
:::
