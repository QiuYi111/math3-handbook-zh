---
title: 练习
---

::: exercise exr:lll-symmetric-numbers {level=1}
一个10-一致的超图中，每条边最多与另外100条边相交。检查@eq:lll-property-b。对于$k = 10$和$k = 11$，@thm:lll-property-b允许的最大$d$是多少？
:::

::: exercise exr:lll-3sat-dependencies {level=1}
对于哪个$d$，@thm:lll-ksat适用于3-SAT的公式？直接证明：在每个子句与至多另一个子句共享变量的3-SAT公式中，该公式是可满足的。
:::

::: exercise exr:lll-union-fails {level=1}
设$k \ge 5$，设$H$为一个$k$-一致超图，包含$m \ge 2^{k - 1}$条边，且每条边至多与$2^{k - 3}$条其他边相交。证明@thm:fmm-property-b-lower的并集界对$H$无作用，但@thm:lll-property-b可推出性质B。证明对于$d = 2^{k - 2}$，条件@eq:lll-property-b对每一个$k$均不成立。
:::

::: exercise exr:lll-ramsey-numbers {level=1}
求满足@eq:lll-ramsey的最大$n$，分别对应$k = 10$和$k = 20$。与@ex:lll-ramsey-twenty的值比较，并解释差异。
:::

::: exercise exr:lll-even-cycle-regular {level=1}
在有向图中，每个顶点的出度为$\delta$，入度为$\delta$。求最小的$\delta$，使得当$\Delta = \delta$时@eq:lll-even-cycle成立。
:::

::: exercise exr:lll-erdos-lovasz-condition {level=2}
设$d \ge 1$。设事件$A_1, \dots, A_n$的依赖图的最大度至多为$d$，且对每个$i$都有$\mathbb{P}(A_i) \le p$，其中$4 p d \le 1$。证明：取$x_i = 2p$时，由@thm:lll-general可得$\mathbb{P}\big( \bigcap_i A_i^c \big) > 0$。
:::

::: exercise exr:lll-property-b-degree {level=2}
设$H$为一个$k$-一致超图，其中每个顶点至多属于$\Delta \ge 1$条边。证明当$e \, (k (\Delta - 1) + 1) \le 2^{k - 1}$时$H$具有性质B。对于$k = 10$，求最大的这样的$\Delta$。
:::

::: exercise exr:lll-ksat-variable-degree {level=2}
设$k \ge 2$。证明：若一个$k$-SAT公式中每个变量至多出现在$2^k/(ek)$个子句中，则该公式是可满足的。
:::

::: exercise exr:lll-vdw-colors {level=2}
设$W(r, k)$为最小的$n$，使得将$[n]$用$r$种颜色任意着色，都存在一个单色的$k$项等差数列（@thm:van-der-waerden）。修改@prop:lll-van-der-waerden的证明，证明对$r \ge 2$和$k \ge 2$有$W(r, k) > \lfloor r^{k - 1} (k - 1)/(e k^2) \rfloor$。
:::

::: exercise exr:lll-sharpness {level=2}
设$d \ge 1$。找出$d + 1$个概率均为$1/(d + 1)$的事件，其事件依赖图的最大度为$d$，使得其中总有一个事件发生。由此得出，在@eq:lll-symmetric中，因子$e$不能被替换为1。
:::

::: exercise exr:lll-resample-compute {level=2 compute=true}
在含有$m = 100, 200, 400, 800, 1600$条边、$2m$个顶点的随机 8-均匀超图上，运行 @alg:lll-hypergraph-coloring 100 次，其中每个顶点至多属于 6 条边。求事件依赖图的最大度 $d$，检查 @eq:lll-property-b，并比较分别使用 $m/d$ 和 $m \cdot 2^{-7}$ 时重新采样的平均次数。
:::

::: exercise exr:lll-lean-exp {level=2 lean=true}
在 Lean 的 Mathlib 中，对实数$x$证明$1 - x \le e^{-x}$，并对每个自然数$d \ge 1$推出$(1 + 1/d)^d \le e$。这是@cor:lll-symmetric的证明背后的不等式。
:::

::: exercise exr:lll-conditional {level=3}
设$A_1, \dots, A_n$和$x_1, \dots, x_n$满足@thm:lll-general的假设。设$B$为一个事件，$T \subseteq [n]$使得$B$与$\{A_j : j \notin T\}$相互独立。证明
$$ \mathbb{P}\Big( B \;\Big|\; \bigcap_{i=1}^{n} A_i^c \Big) \le \mathbb{P}(B) \prod_{j \in T} (1 - x_j)^{-1} . $$
:::

::: exercise exr:lll-list-coloring-resampling {level=3}
在具有$n$个顶点的图上，若满足@thm:lll-list-coloring的假设，则重采样算法经过平均至多$n/2$次重采样，就能得到一个$L$-染色。
:::

::: exercise exr:lll-even-cycle-mod-k {level=3}
设$k \ge 2$，设$D$为一个有限有向图，其最小出度为$\delta \ge 1$，最大入度为$\Delta$。证明若$e \, (\Delta \delta + 1) (1 - 1/k)^{\delta} \le 1$成立，则$D$中存在一个长度是$k$的倍数的有向环。
:::

::: exercise exr:lll-witness-path {level=3}
取一个事件$A$，满足$\mathbb{P}(A) = p < 1$。描述见证树，求重采样次数的分布律，并证明取$x = p$时@thm:lll-moser-tardos中的界是精确的。当两个事件作用于不相交的变量集合上时，会有什么变化？
:::

::: exercise exr:lll-erdos-lovasz-paper {level=4 source=erdoslovasz1975}
阅读 Erdős 和 Lovász 的论文。找出他们文中局部引理的形式，以及该引理对超图所提出的关于性质 B 的条件。将其与@thm:lll-property-b进行比较。
:::

::: exercise exr:lll-moser-tardos-paper {level=4 source=mosertardos2010}
阅读 Moser 和 Tardos 的论文。说明为什么选择事件的规则不改变这个界，以及该论文如何界定该算法并行形式的轮数。
:::
