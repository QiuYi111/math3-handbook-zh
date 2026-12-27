---
title: 路径连通集
---

N1 中的介值定理（@thm:intermediate-value）指出，连续函数在区间上会取到它在两点的函数值之间的每一个值。在$\mathbb{R}^n$中，区间换成了这样的集合：其中任意两点都可用一条曲线连接。

::: definition def:path-connected (路径与路径连通集)
集合$A \subseteq \mathbb{R}^n$中的**路径**是连续映射$\boldsymbol{\gamma} \colon [0, 1] \to A$。它连接起点$\boldsymbol{\gamma}(0)$和终点$\boldsymbol{\gamma}(1)$。如果$A$中的任意两点都可由$A$中的一条路径连接，则称集合$A$是**路径连通的**。
:::

::: lean def:path-connected
:::

从$\mathbf{a}$到$\mathbf{b}$的线段是路径$\boldsymbol{\gamma}(t) = (1 - t)\mathbf{a} + t\mathbf{b}$，由@prop:top-continuity-rules知它连续。如果集合$A$包含其中任意两点之间的线段，就称它是**凸集**。凸集都是路径连通的。每个球都是凸集：若$\mathbf{a}, \mathbf{b} \in B(\mathbf{c}, r)$且$0 \le t \le 1$，则
$$ \lVert (1 - t)\mathbf{a} + t\mathbf{b} - \mathbf{c} \rVert \le (1 - t)\lVert \mathbf{a} - \mathbf{c} \rVert + t \lVert \mathbf{b} - \mathbf{c} \rVert < r . $$
盒子、半空间和$\mathbb{R}^n$也是凸集。$\mathbb{R}^2$中的圆环$\{1 < \lVert \mathbf{x} \rVert < 2\}$不是凸集，但它是路径连通的：先沿射线走到半径为$3/2$的圆，再沿圆走，然后再沿射线走，如图@fig:top-path-connected(a)。当$n \ge 2$时，集合$\mathbb{R}^n \setminus \{\mathbf{0}\}$同样按这种方式是路径连通的。当$n = 1$时，它是$(-\infty, 0) \cup (0, \infty)$，而由下一个命题，它不是路径连通的。

::: figure fig:top-path-connected {fig=n2-path-connected width=0.85}
(a) 平面上的一个路径连通集，即圆环，以及一条绕开空洞连接其中两点的路径。(b) 两个闭半平面组成的集合$\{(x, y) : |x| \ge 1\}$不是路径连通的。从满足$x \le -1$的点到满足$x \ge 1$的点的路径，必经过带形区域$|x| < 1$。
:::

::: proposition prop:path-connected-ivt (路径连通集上的介值性质)
设$A \subseteq \mathbb{R}^n$是路径连通的，且$f \colon A \to \mathbb{R}$是连续的。若$\mathbf{a}, \mathbf{b} \in A$，且$c$是$f(\mathbf{a})$与$f(\mathbf{b})$之间的某个数，则$f(\mathbf{x}) = c$对某个$\mathbf{x} \in A$成立。
:::

::: proof
设$\boldsymbol{\gamma}$是$A$中从$\mathbf{a}$到$\mathbf{b}$的一条路径。函数$g = f \circ \boldsymbol{\gamma} \colon [0, 1] \to \mathbb{R}$由@prop:top-continuity-rules连续，且满足$g(0) = f(\mathbf{a})$和$g(1) = f(\mathbf{b})$。由@thm:intermediate-value可知存在一个$t \in [0, 1]$，使得$g(t) = c$成立。取$\mathbf{x} = \boldsymbol{\gamma}(t)$。
:::

::: lean prop:path-connected-ivt
:::

该命题证明了一个集合不是路径连通的。在集合$A = \{(x, y) : |x| \ge 1\}$上（见@fig:top-path-connected（b）），函数$f(x, y) = x$取值$-1$和$1$，但不取 0。因此，$A$不是路径连通的。同样，集合$\{(x, y) : xy \ne 0\}$（去掉两条坐标轴的平面）也不是路径连通的：$f(x, y) = xy$能取到$\pm 1$，但不取 0。

::: example ex:top-sphere-antipodal (圆上的温度)
设$f$是单位圆$S^1 \subseteq \mathbb{R}^2$上的连续函数，例如赤道上的温度。则存在一点$\mathbf{x}$，使得$f(\mathbf{x}) = f(-\mathbf{x})$成立。设$g(\mathbf{x}) = f(\mathbf{x}) - f(-\mathbf{x})$。则$g(-\mathbf{x}) = -g(\mathbf{x})$，因此对每个点$\mathbf{x}_0$，值$g(\mathbf{x}_0)$与$g(-\mathbf{x}_0)$符号相反或为 0。圆是路径连通的，所以由@prop:path-connected-ivt可知，$g$有零点。
:::

::: remark rem:top-connected (连通集合)
一个集合$A$是[连通]{.idx}的，如果它不能写成两个不相交的非空集合的并，且这两个集合相对于$A$都是开集。每个路径连通的集合都是连通的；对$\mathbb{R}^n$中的开集，这两个概念等价（@exr:top-open-connected）。多数拓扑学书从连通性讲起，因为它只用到开集。本书只用路径就够了。
:::

::: check chk:top-connected
1. 集合$\{(x, y) : y > x^2\}$是否是凸集？是否是路径连通的？
2. 集合$\{(x, y) : x^2 - y^2 \ne 0\}$是否路径连通？利用函数$x^2 - y^2$。
:::
