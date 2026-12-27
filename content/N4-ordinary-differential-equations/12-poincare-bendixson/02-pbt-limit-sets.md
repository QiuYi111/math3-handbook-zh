---
title: 极限集
---

@sec:pbt-cycles的例子引出了本章的问题：当$t \to \infty$时，解会趋向何处？在平面中，若解保持有界，答案很简短。它趋向一个平衡点，趋向一个闭轨道，或趋向由轨道连接起来的一串平衡点。要使这个问题精确化，所用的工具是：解在任意晚的时刻都会无限接近的那些点的集合。

## $\omega$-极限集

::: definition def:pbt-omega-limit (极限集)
设点$\boldsymbol{\xi} \in W$的解对所有$t \ge 0$都存在。**$\omega$-极限集**$\omega(\boldsymbol{\xi})$是满足如下条件的点$\mathbf{q}$的集合：存在时间$t_k \to \infty$，使得$\varphi_{t_k}(\boldsymbol{\xi}) \to \mathbf{q}$。当解对所有$t \le 0$都存在时，**$\alpha$-极限集**$\alpha(\boldsymbol{\xi})$是满足如下条件的点$\mathbf{q}$的集合：存在时间$t_k \to -\infty$，使得$\varphi_{t_k}(\boldsymbol{\xi}) \to \mathbf{q}$。
:::

::: lean def:pbt-omega-limit
:::

第10章使用了$\omega$极限集来证明LaSalle原理。这些名称来源于希腊字母的首尾字母：$\alpha$代表远过去，$\omega$代表远未来。$\alpha$极限集中的$\boldsymbol{\xi}$对于$\mathbf{f}$而言，等同于$\omega$极限集在反向场$-\mathbf{f}$中的情况，其流动为$\varphi_{-t}$，因此关于$\omega$的每一个事实都会对应到$\alpha$的一个事实。

一个等价形式是
$$ \omega(\boldsymbol{\xi}) = \bigcap_{s \ge 0} \overline{ \{ \varphi_t(\boldsymbol{\xi}) : t \ge s \} } , $$ {#eq:pbt-omega-intersection}
这是因为：一个点属于每个尾部集合的闭包，当且仅当解在任意晚的时刻都会无限接近该点。这是 Mathlib 中使用的定义：其中`omegaLimit atTop ϕ s`是像集的闭包对滤子`atTop`的尾部集合的交集。

极限集只取决于轨道：$\omega(\varphi_s(\boldsymbol{\xi})) = \omega(\boldsymbol{\xi})$对每个$s$都成立，因为时间$t_k$平移$s$后仍趋于无穷。有三种类型的例子容易计算。

- 如果$\boldsymbol{\xi}$是平衡点，则$\omega(\boldsymbol{\xi}) = \{ \boldsymbol{\xi} \}$。如果$\varphi_t(\boldsymbol{\xi}) \to \mathbf{p}$，那么$\omega(\boldsymbol{\xi}) = \{ \mathbf{p} \}$。
- 如果$\boldsymbol{\xi}$位于一个周期轨道$\Gamma$上，则$\omega(\boldsymbol{\xi}) = \alpha(\boldsymbol{\xi}) = \Gamma$：每一个点$\varphi_s(\boldsymbol{\xi})$都是$\varphi_{s + kT}(\boldsymbol{\xi})$的极限。
- 在@ex:pbt-polar中，每个$\boldsymbol{\xi} \ne \mathbf{0}$都有$\omega(\boldsymbol{\xi}) = \Gamma$，即单位圆。当半径趋于$1$时，角度会无穷多次取遍所有值。对$0 < |\boldsymbol{\xi}| < 1$也有$\alpha(\boldsymbol{\xi}) = \{ \mathbf{0} \}$；而对$|\boldsymbol{\xi}| > 1$，解会在有限的负时间内离开每个有界集，因此$\alpha(\boldsymbol{\xi})$未定义。

当解无界时，$\omega(\boldsymbol{\xi})$可能是空集：对$x' = 1$，每个解都趋于无穷。由@lem:lyap-limit-set，若解在$t \ge 0$期间一直留在紧集$K \subseteq W$中，则它的极限集非空、紧致、包含于$K$，并且不变，而且解趋近于这个极限集。这些事实都不需要平面。还有一个性质在任意维数都成立。

::: theorem thm:pbt-limit-set (极限集是连通的) {lean="none: this library has only that the limit set is nonempty and lies in `K`, not that it is connected"}
设$\boldsymbol{\xi}$的解对所有$t \ge 0$都在紧集$K \subseteq W$中。则$\omega(\boldsymbol{\xi})$是$K$的非空、紧致、连通且不变的子集，并且当$t \to \infty$时，有$\operatorname{dist}(\varphi_t(\boldsymbol{\xi}), \omega(\boldsymbol{\xi})) \to 0$。
:::

::: proof
除连通性外，其余结论均由@lem:lyap-limit-set给出。记$\mathbf{x}(t) = \varphi_t(\boldsymbol{\xi})$，$\Omega = \omega(\boldsymbol{\xi})$。假设$\Omega = A \cup B$，其中$A$，$B$非空、闭且不相交。二者都是紧集，所以$d = \operatorname{dist}(A, B) > 0$。令$g(\mathbf{y}) = \operatorname{dist}(\mathbf{y}, A)$，它是连续函数，满足在$A$上$g = 0$，在$B$上$g \ge d$。

解在任意晚的时刻都会接近$A$和$B$。因此存在时刻$s_1 < t_1 < s_2 < t_2 < \cdots \to \infty$，使$g(\mathbf{x}(s_k)) < d/2$且$g(\mathbf{x}(t_k)) > d/2$。由介值定理，存在$\tau_k \in (s_k, t_k)$，使$g(\mathbf{x}(\tau_k)) = d/2$。点$\mathbf{x}(\tau_k)$位于$K$中，所以其一个子列收敛于某个$\mathbf{q}$。于是$\mathbf{q} \in \Omega$且$g(\mathbf{q}) = d/2$。但在$A$上$g = 0$，在$B$上$g \ge d$，所以$\mathbf{q} \notin A \cup B = \Omega$。这是矛盾。
:::

紧致性很重要。在@exr:pbt-connected中，条带$|x| < 1$内的解绕出的圈越来越大，延伸到条带中更高和更低的位置。它的$\omega$-极限集是两条直线$x = \pm 1$，它不连通。这个解是无界的。

## 三幅图

@fig:pbt-omega展示了平面中出现的三种极限集。左侧的解螺旋趋近一个稳定焦点，$\omega(\boldsymbol{\xi})$是一个点。中间的解螺旋趋近一个极限环。右侧的解向外螺旋，趋向正方形$Q = [0, \pi]^2$的边界，极限集是整个边界：四个角上的鞍点以及连接它们的四条边。

::: figure fig:pbt-omega {fig=n4-pbt-omega panels=3 width=1.0}
三个$\omega$-极限集（以重音符号标示）。(a) 稳定焦点：一个点。(b) @ex:pbt-polar的极限环。(c) 对满足$\varepsilon = 0.1$的@eq:pbt-saddle-cycle，从$(\pi/2, 1.2)$出发的解向外绕向正方形的边界。这是由四个鞍点和四条轨道组成的环。
:::

(c) 题所示的系统是
$$ \mathbf{x}' = J \nabla H - \varepsilon H \nabla H , \qquad H(x, y) = \sin x \sin y , \qquad J = \begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix} , $$ {#eq:pbt-saddle-cycle}
其中$\varepsilon > 0$。它的第一部分是哈密顿系统，保持$H$不变；第二部分把$H$向下推，那里满足$H > 0$：
$$ \frac{d}{dt} H(\mathbf{x}) = \nabla H \cdot J \nabla H - \varepsilon H \lVert \nabla H \rVert^2 = -\varepsilon H \lVert \nabla H \rVert^2 , $$
因为$\mathbf{v} \cdot J \mathbf{v} = 0$。$Q$的边长不变。在边$x = 0$上，例如$H = 0$和$\nabla H = (\sin y, 0)$，所以$\mathbf{x}' = (0, -\sin y)$，它与该边相切。在$Q$内部，函数$H$为正，其唯一临界点位于中心$\mathbf{c} = (\pi/2, \pi/2)$，此时$H = 1$。

取$Q$内部满足$\boldsymbol{\xi} \ne \mathbf{c}$的$\boldsymbol{\xi}$。解一直留在紧集$Q$中，因为它不能穿过不变的边；沿解有$H$递减，趋于极限$L \ge 0$。如同@thm:lyap-lasalle的证明，在$\omega(\boldsymbol{\xi})$上有$H = L$，并且沿$\omega(\boldsymbol{\xi})$中的解有$\frac{d}{dt} H = 0$，因为该集合不变。因此$\omega(\boldsymbol{\xi})$的每个点都满足$H \lVert \nabla H \rVert^2 = 0$。若$L > 0$，则极限集会落在$\{ \nabla H = 0 \} \cap Q^\circ = \{ \mathbf{c} \}$中，而它满足$H = 1 > H(\boldsymbol{\xi})$；这不可能。所以$L = 0$且$\omega(\boldsymbol{\xi}) \subseteq \partial Q$。@fig:pbt-omega中的计算表明，极限集就是整个$\partial Q$。解贴近分界线沿着每条边走，经过每个角，每一圈都会再次接近边界上的每个点。极限集包含四个鞍点$(0,0)$、$(\pi, 0)$、$(\pi, \pi)$、$(0, \pi)$，但不是周期轨道。这正是@sec:pbt-theorem中的庞加莱-本迪克松定理必须排除平衡点的原因。

::: check chk:pbt-limit-sets
1. 对于线性系统$x' = -y$、$y' = x$，当$\boldsymbol{\xi} = (1, 0)$时，$\omega(\boldsymbol{\xi})$是什么？
2. 对于$x' = -x$、$y' = y$，哪些点具有$\omega$-极限集？它是怎样的？
3. 有界解的$\omega$-极限集能否恰好是两个不同平衡点的并集，不含其他点？
:::
