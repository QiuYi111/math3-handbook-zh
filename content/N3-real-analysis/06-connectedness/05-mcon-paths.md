---
title: 连通路径集合
---

当一个集合中任意一点都能走到另一点而不离开它时，这个集合看起来就是连通的。本节把这种“走”定义为连续映射，并把所得结果与连通性作比较。

## 路径

::: definition def:mcon-path (路径)
度量空间$X$中的**路径**是一个连续映射$\gamma \colon [0, 1] \to X$。它把起点$\gamma(0)$连接到终点$\gamma(1)$。
:::

::: lean def:mcon-path
:::

::: definition def:mcon-path-connected (路径连通空间)
一个度量空间$X$是**路径连通**的，当其任意两点之间都可通过$X$中的路径相连。一个子集在子空间度量下是路径连通的，当它在该度量下满足路径连通性。
:::

::: lean def:mcon-path-connected
:::

我们可以反转路径并将它们依次连接。如果$\gamma$将$x$连接到$y$，那么$t \mapsto \gamma(1 - t)$将$y$连接到$x$。如果$\delta$将$y$连接到$z$，则地图
$$ (\gamma \ast \delta)(t) = \begin{cases} \gamma(2t) , & 0 \le t \le \tfrac12 , \\ \delta(2t - 1) , & \tfrac12 \le t \le 1 , \end{cases} $$
它把$x$连接到$z$。它在两个闭半区间上都连续，且两个公式在$t = \tfrac12$处一致，因此由@exr:mcont-pasting可知它连续。所以“一条路径把$x$连接到$y$”是一个等价关系，其等价类是$X$的[路径分量]{.idx}。

$\mathbb{R}^n$中的每一段都是一条路径，所以$\mathbb{R}^n$中的每个球都是路径连通的，$\mathbb{R}^n$也是路径连通的。圆是路径连通的：两点$(\cos s, \sin s)$和$(\cos t, \sin t)$由$u \mapsto (\cos((1-u)s + ut), \sin((1-u)s + ut))$连接。路径连通空间的连续像是路径连通的，因为当$\gamma$是路径时，$f \circ \gamma$也是路径。

::: theorem thm:mcon-path-connected (路径连通空间是连通的)
每个路径连通的度量空间都是连通的。
:::

::: proof
设$X$是路径连通且非空的，固定$p \in X$。对每个$x \in X$，选取一条从$p$到$x$的路径$\gamma_x$。其像集$\gamma_x([0, 1])$由@thm:mcon-intervals和@thm:mcon-image连接，并包含$p$和$x$。因此$X$是这些像集的并集，这些像集有公共点$p$，并且由@prop:mcon-unions连接。
:::

::: lean thm:mcon-path-connected
:::

## 拓扑学家的正弦曲线

@thm:mcon-path-connected的逆命题不成立。标准例子使用了$\sin(1/x)$的图像，该图像在$-1$与$1$之间振荡，且随着$x \to 0$（@fig:mcon-sine-curve）而振荡频率越来越快。

::: proposition prop:mcon-sine-curve (拓扑学家的正弦曲线)
设$G = \{ (x, \sin(1/x)) : 0 < x \le 1 \}$和$J = \{ 0 \} \times [-1, 1]$是$\mathbb{R}^2$中的集合。**拓扑学家的正弦曲线**$S = G \cup J$是连通的，但不是路径连通的。$S$中没有路径能把$J$中的点连接到$G$中的点。
:::

::: proof
*连通。* 由@ex:mcon-images可知，图像$G$是连通的。$J$的每个点$(0, y)$都是$G$中点的极限。取$\theta \in [-\pi/2, \pi/2]$使$\sin \theta = y$，并取$x_k = 1/(\theta + 2\pi k)$（$k \ge 1$）。于是$(x_k, \sin(1/x_k)) = (x_k, y) \to (0, y)$。所以$G \subseteq S \subseteq \overline{G}$，由@prop:mcon-closure可知$S$是连通的。

*不是路径连通的。* 假设$\gamma = (x, y) \colon [0, 1] \to S$是一条路径，且$\gamma(0) \in J$、$\gamma(1) \in G$。集合$\gamma^{-1}(J)$是闭的，因为$J$是闭的，且$\gamma$是连续的。所以它包含其上确界$t_0$，且$t_0 < 1$。对$t > t_0$，点$\gamma(t)$在$G$中，所以$x(t) > 0$，而$x(t_0) = 0$。

因为$\gamma$在$t_0$处连续，所以存在一个$\delta > 0$，使得当$t \in [t_0, t_1]$成立时，有$\lVert \gamma(t) - \gamma(t_0) \rVert < 1$，其中$t_1 = \min(t_0 + \delta, 1)$。于是$x(t_1) > 0$。当$k$足够大时，这两个数
$$ a = \frac{1}{\pi/2 + 2\pi k} , \qquad b = \frac{1}{3\pi/2 + 2\pi k} $$
落在$(0, x(t_1))$中。由@thm:intermediate-value，对$[t_0, t_1]$上的$x$，存在该区间内的时刻$s, s'$，使得$x(s) = a$、$x(s') = b$。点$\gamma(s)$和$\gamma(s')$在$G$中，所以$y(s) = \sin(1/a) = 1$、$y(s') = \sin(1/b) = -1$。于是
$$ 2 = \lvert y(s) - y(s') \rvert \le \lvert y(s) - y(t_0) \rvert + \lvert y(t_0) - y(s') \rvert < 1 + 1 , $$
这是错误的。因此不存在这样的路径。
:::

::: figure fig:mcon-sine-curve {fig=n3-mcon-sine-curve width=0.8}
拓扑学家的正弦曲线。函数$\sin(1/x)$在$0 < x \le 1$上的图像在$-1$和$1$之间摆动，越靠近$y$轴摆动越快。轴上的线段$J$位于该图像的闭包中。这个集合是连通的，但没有路径能从该线段走到图像上。
:::

证明显示了更多内容。$S$的路径连通分量是$G$和$J$，因为它们各自都是路径连通的。因此，一个连通集可以有两个路径连通分量，且路径连通分量不必是闭集：$G$不是。

## $\mathbb{R}^n$的开集

对于$\mathbb{R}^n$的开集，两个概念一致，路径具有简单形式，如@fig:mcon-open-path所示。一条[折线路径]{.idx}是由有限多个线段依次连接而成的路径。

::: theorem thm:mcon-open-path-connected ($\mathbb{R}^n$的连通开集) {lean="none: this library has only that U is path-connected, not the polygonal path"}
设$U \subseteq \mathbb{R}^n$为开且连通的。则$U$中的任意两点可由一条位于$U$内的折线连接。特别地，$U$是路径连通的。
:::

::: proof
假设$U$非空，并固定$p \in U$。令$W$为$U$中能通过$U$内的折线与$p$相连的点的集合。则$p \in W$。令$q \in U$，并取$r > 0$满足$B(q, r) \subseteq U$。对每个$z \in B(q, r)$，从$q$到$z$的线段位于$B(q, r)$内，正如@sec:mcon-images所表明的那样。

$W$是开放的。如果$q \in W$，那么每个$z \in B(q, r)$都通过一条折线连接到$p$，再经由从$q$到$z$的线段到达$q$。所以$B(q, r) \subseteq W$。

*$U \setminus W$是开的。* 若$q \notin W$，且某个$z \in B(q, r)$在$W$中，则从$p$到$z$的折线路径再接上从$z$到$q$的线段，会使$q$落入$W$。所以$B(q, r) \subseteq U \setminus W$。

所以$W$在$U$中是开且闭的，且非空。由于$U$是连通的，因此$W = U$由@prop:mcon-two-values得出。
:::

::: figure fig:mcon-open-path {fig=n3-mcon-open-path width=0.5}
一个形状像字母 C 的开连通集$U$，以及其中一条从$a$到$b$的折线路径。每个拐角处都有一个位于$U$内的小圆盘，如@thm:mcon-open-path-connected的证明所示。
:::

该定理要求$U$是开的。拓扑学家的正弦曲线是连通闭集，但不是路径连通的。反过来，该定理是一个工具：要证明$\mathbb{R}^n$的开集是连通的，只需用路径连接其中的点即可。

复分析中将一个开连通集称为[域]{.idx}。N5在复平面上的域内沿折线路径积分。

::: check chk:mcon-paths
1. 证明不含闭射线$\{ (x, 0) : x \ge 0 \}$的平面是路径连通的。
2. 集合$\mathbb{Q}^2$是否路径连通？集合$(\mathbb{Q} \times \mathbb{R}) \cup (\mathbb{R} \times \mathbb{Q})$是否路径连通？
3. 在@prop:mcon-sine-curve的证明中，为什么$\gamma(t_0)$是$J$上的一个点？
:::

## R^n 中的路径连通集合 {#sec:mcon-link-n2 link=N2}

N2 第二章采用了相反的顺序。它先定义$\mathbb{R}^n$的路径和路径连通集（@def:path-connected），再通过复合路径并利用 N1 来证明它们上的介值定理（@prop:path-connected-ivt）。连通集只在一条注记中出现（@rem:top-connected）。@exr:top-open-connected是@thm:mcon-open-path-connected的证明，@exr:top-sine-curve则是拓扑学家的正弦曲线。

本章的这个顺序更贴合度量空间。连通性只用到开集，所以它是拓扑性质，也适用于没有线段的空间，例如$\mathbb{Q}_p$。这样，介值定理就不再需要路径（@cor:mcon-ivt）。N2中的凸集包含其任意两点之间的线段，所以它是道路连通的，从而也是连通的。$\mathbb{R}^n$中的每个球都是这样的集合，而这正是@thm:mcon-open-path-connected中用到从球心出发的线段的那一步。
