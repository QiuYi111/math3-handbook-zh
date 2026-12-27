---
title: 回复
---

平均值回答的是轨道访问某一区域的频率。一个更粗略的问题是：轨道究竟会不会返回？@fig:erg-recurrence从$(0, 0)$出发，追踪环面$\mathbb{R}^2/\mathbb{Z}^2$上的旋转$(x, y) \mapsto (x + \sqrt2 - 1, \ y + \sqrt3 - 1)$。到起点的距离在$n = 1, 3, 7, 19, 22, 34, 41, 1183, 1463, 2646, 4109$（$n \le 5000$）处创下新纪录。该纪录在$n = 41$处由$0.0223$下降到$n = 4109$处的$0.0048$。

::: figure fig:erg-recurrence {fig=n10-erg-recurrence panels=2 width=1.0}
环面上$(x, y) \mapsto (x + \sqrt2 - 1, \ y + \sqrt3 - 1)$的轨道从$(0, 0)$出发，画在以其为中心的方形$(-\frac12, \frac12]^2$内。(a)~前$50$个点，并标出到目前为止最近的回归点。(b)~以起点为中心、边长为$0.06$的方形，其中画出了$n \le 5000$时轨道上落入该方形的$16$个点；各记录点$41, 1183, 1463, 2646, 4109$均已标出。
:::

::: definition def:erg-recurrent (递归点)
若$x \in \omega(x)$，即存在$n_i \to \infty$使$f^{n_i}(x) \to x$，则称点$x$是$f$的**回归点**。
:::

周期点是回归点，无理旋转的每个点也是回归点。对于图@fig:erg-two-integrals中的映射$S$，只有三个不动点是回归点：其他每条轨道都会离开起点，趋向$0$或$1$。对于倍增映射，具有稠密轨道的点是回归点（参见@prop:symb-dense-orbit）。回归点是无法再缩小的那些集合中的点。

::: definition def:erg-minimal-set (最小集合)
一个集合$M \subseteq X$是$f$的**最小集合**，当它非空、闭合且不变，$f(M) \subseteq M$，并且$M$的任意真子集都不具备这三个性质。
:::

::: proposition prop:erg-minimal-exists (极小集的存在性)
$X$的每个非空闭不变子集$Y$都包含一个极小集。若$M$是极小集，则对每个$x \in M$都有$\omega(x) = M$，所以$M$中每个点的轨道在$M$中稠密。
:::

::: proof
设$\mathcal{F}$是$Y$的所有非空闭不变子集组成的族，按反包含关系排序。$\mathcal{F}$中的任意链$\mathcal{C}$具有有限交性质，因为其中任意有限多个集合都是相互嵌套的。由于$X$是紧的，$\mathcal{C}$的交非空。这个交是闭且不变的，所以它是$\mathcal{C}$在$\mathcal{F}$中的一个上界。由 Zorn 引理（@thm:fld-zorn），$\mathcal{F}$在这个序下有极大元，这个极大元就是极小集。

设$x \in M$。$x$的轨道保持在闭集$M$内，所以$\omega(x) \subseteq M$。根据@eq:orb-omega-intersection处的注记，$\omega(x)$非空、闭且不变。因此$\omega(x) = M$。
:::

::: theorem thm:erg-birkhoff-recurrence (Birkhoff 回归定理)
一个紧度量空间上的连续映射有回复点。极小集中的每一点都是回复点。
:::

::: proof
由@prop:erg-minimal-exists与$Y = X$可知存在一个最小集合$M$，且每个$x \in M$满足$x \in M = \omega(x)$。
:::

该定理并未说明返回需要多长时间：在@fig:erg-recurrence中，$41$之后的记录直到$1183$才出现。

::: proposition prop:erg-minimal-rotation (旋转的极小集与移位的极小集)
1. 对于无理数$\alpha$，整个圆是$R_\alpha$的唯一最小集合。
2. 当$\alpha = p/q$时，$R_\alpha$的极小集是它的周期轨道。
3. 移位$\sigma$在$\{0, 1\}^{\mathbb{N}}$上的每条周期轨道都是极小集，而整个空间不是极小集。
:::

::: proof
1. 非空闭不变集包含它某个点的轨道。由@thm:orb-irrational-rotation，这条轨道稠密，所以这个不变集就是整个圆周。
2. 一个周期轨道是有限的、闭合的且不变的。任何包含其一个点的不变子集都包含所有这些点，因此它是极小的。对于$R_{p/q}$，每个点都是周期点，而极小集合包含一个轨道，因此它就是该轨道。全移位包含不动点$000\ldots$，这是一个更小的闭合不变集。
:::

移位也有无穷极小集，比如，对无理数$\alpha \in (0, 1)$，序列$c_n = \lfloor (n + 1)\alpha \rfloor - \lfloor n\alpha \rfloor$的轨道闭包就是一个例子。有稠密轨道的点是回复点，但它的轨道闭包，也就是整个空间，不是极小集。

@fig:erg-minimal展示了一个旋转数为$\frac13$的圆周同胚。它的提升$F(x) = x + \frac13 + 0.03 \sin 6\pi x$满足$F' \ge 1 - 0.18\pi = 0.4345$。轨道$\{0, \frac13, \frac23\}$的乘数是$(1 + 0.18\pi)^3 = 3.837$，并且排斥此轨道；$\{\frac16, \frac12, \frac56\}$的乘数是$(1 - 0.18\pi)^3 = 0.0820$，并且吸引此轨道。$F^3 - 1$的图像只在上述六点与对角线相交。其他每条轨道都趋于吸引周期（@prop:rotn-rational-limit）。$0.02$的轨道经过$30$步后与吸引周期的距离小于$10^{-6}$。因此，极小集就是这两个周期，回复点就是它们的六个点。

::: figure fig:erg-minimal {fig=n10-erg-minimal panels=2 width=1.0}
圆周同胚$f(x) = x + \frac13 + 0.03 \sin 6\pi x \bmod 1$。(a)~$F^3(x) - 1$与$x$的对角线相交；它们在这两个周期的六个点处相遇。(b)~圆周，标出排斥周期$\{0, \frac13, \frac23\}$、吸引周期$\{\frac16, \frac12, \frac56\}$以及$0.02$的轨道。
:::

随机游走也会返回，且其返回时间的期望有公式。设$P$为一个正则链（@def:regular-chain），其平稳分布为$\mathbf{q}$（@def:steady-state）。Kac引理指出：若链从状态$i$出发，则它将在一个随机时间后返回到状态$i$，该时间的期望值为$1/q_i$。对于两个状态的链@ex:mk-two-state，其中$\mathbf{q} = (b, a)/(a + b)$，第一个状态的平均返回时间为$1 + a/b$（@exr:erg-kac-two-state）。概率极低的状态返回所需时间更长，且恰好成比例。

::: check chk:erg-recurrence
1. 求$[0, 1]$上映射$x \mapsto x^2$的极小集与回复点。
2. 集合$\{0\} \cup \{1/n : n \ge 1\}$能否是它自身某个连续映射的极小集？
3. 连通空间上同胚的极小集不必连通。从本节中举一个例子。
:::
