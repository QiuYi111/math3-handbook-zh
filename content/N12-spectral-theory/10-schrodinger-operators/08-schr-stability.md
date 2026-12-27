---
title: 一个原子的稳定性
---

一个经典电子在$-Z/|x|$场中可能落入原子核，其能量无下限。量子能量则有下限。由@prop:schr-ground-state及@sec:schr-hydrogen末尾的缩放关系，
$$ -\Delta - \frac{Z}{|x|} \ge -\frac{Z^2}{4} \qquad \text{for } Z > 0 , $$ {#eq:schr-stability}
在基态时取等号 $e^{-Z|x|/2}$。被压缩成半径为 $R$ 的球体后，$f$ 的动能大小为 $1/R^2$，当 $R$ 较小时，动能大于势能 $Z/R$：这就是单个原子的稳定性。

兰兰的方法对每一个$V = V_1 + V_2$给出一个界，其中$V_1 \in L^2(\mathbb{R}^3)$和$V_2 \in L^\infty(\mathbb{R}^3)$为实数，但这个界并不精确。设$N = \lVert V_1 \rVert_2$和$0 < \alpha < 1$。在$a = \alpha/N$中使用@eq:krel-kato-bound，$V$是$(-\Delta)$-有界的，其相对界为$\alpha$，常数为$b = N^4/(64\pi^2 \alpha^3) + \lVert V_2 \rVert_\infty$。@thm:krel-kato-rellich的第三部分，结合$-\Delta \ge 0$，给出
$$ -\Delta + V \ge -\frac{1}{1 - \alpha} \Big( \frac{N^4}{64 \pi^2 \alpha^3} + \lVert V_2 \rVert_\infty \Big) . $$ {#eq:schr-explicit-bound}

::: example ex:schr-growing-charge (基态随着$Z$增大)
在半径$V = -Z/|x|$处发生分裂，位于$R$$N^2 = 4\pi Z^2 R$和$\lVert V_2 \rVert_\infty = Z/R$，因此$N^4/(64\pi^2) = Z^4 R^2/4$。由$R = 1$和$\alpha = \frac12$可知，@eq:schr-explicit-bound得出$-4Z^4 - 2Z$，当$Z = 1$时，其为$-6$的上界@ex:krel-hydrogen。谱的真正下界$-Z^2/4$在$Z = 1, 2, 3, 10$中为$-0.25, -1, -2.25, -25$，而$-4Z^4 - 2Z$是$-6, -68, -330, -40020$。该上界在$Z$中阶数错误，因为固定半径处的分裂忽略了基态的尺度$1/Z$。由$R = 1/Z$和$\alpha = \frac12$可得，上界为$-2(2Z^2 + Z^2) = -6Z^2$，阶数正确。任何分裂都无法超越真实下界的阶数$Z^2$。
:::

界@eq:schr-explicit-bound控制最小特征值。Lieb与Thirring[@liebthirring1975]的不等式同时控制所有特征值。存在常数$L$，使得对任意实数$V$满足$V \in L^2 + L^\infty$且负部为$V_- = \max(-V, 0) \in L^{5/2}(\mathbb{R}^3)$，算子$-\Delta + V$的负特征值$E_1 \le E_2 \le \cdots$（按重数重复）满足
$$ \sum_j |E_j| \le L \int_{\mathbb{R}^3} V_-(x)^{5/2} \, dx . $$ {#eq:schr-lieb-thirring}
对于氢原子，两边都是无穷大：$\sum_n n^2 \cdot \frac{1}{4n^2} = \infty$，而$|x|^{-5/2}$在无穷远处不可积。指数$\frac52$由@prop:ston-dilation的尺度决定。Dyson 和 Lenard 首先证明了物质的稳定性。利用不等式的双重形式，Lieb 和 Thirring 给出了一种简明证明。该结果表明，$N$个电子和$K$个带有限电荷的核的总能量至少为$-C(N + K)$。计划中的卷册 C39 《量子多体系统》对此进行了进一步讨论；[@liebseiringer2010，第4章] 证明了该不等式。

::: check chk:schr-stability
1. 使用@eq:schr-stability求出$-\Delta - 1/|x| - 1/|x - y|$在固定$y \in \mathbb{R}^3$时的一个下界。
2. 对于哪些$\beta > 0$，$\int_{|x| > 1} |x|^{-5\beta/2} \, dx$是有限的，使得势能$-|x|^{-\beta}$在接近$0$处截断时满足无穷远处的@eq:schr-lieb-thirring条件？
:::
