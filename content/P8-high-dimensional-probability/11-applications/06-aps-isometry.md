---
title: 同时处理所有稀疏向量
---

相机或扫描仪对所有信号只用一个矩阵$A$。这时我们需要一个能恢复每个稀疏向量的矩阵，包括在$A$之后才选出的稀疏向量。为此，一个条件是$A$几乎保持所有稀疏向量的长度。矩阵的元素不必是高斯分布的。

::: theorem thm:aps-isometry (随机矩阵的受限等距性质) {lean="none: the sub-Gaussian norm is not in Mathlib"}
设$A$是一个$m \times n$矩阵，其元素独立，均值为$0$，方差为$1$，且$\psi_2$范数至多为$K$。设$1 \le s \le n$和$0 < \delta \le 1$。存在绝对常数$c, C > 0$，使得
$$ m \ge C K^4 \delta^{-2} s \log \frac{en}s $$ {#eq:aps-isometry-m}
不等式
$$ (1 - \delta) \lvert x \rvert \le \frac1{\sqrt m} \lvert Ax \rvert \le (1 + \delta) \lvert x \rvert \qquad \text{for all } s\text{-sparse } x \in \mathbb{R}^n $$ {#eq:aps-isometry}
以至少$1 - 2e^{-c \delta^2 m/K^4}$的概率成立。
:::

::: proof
设$J$是由$s$个坐标组成的集合，$A_J$是$A$中指标属于$J$的列所构成的矩阵。$A_J$的各行是$\mathbb{R}^s$中的独立各向同性向量。由@prop:rvd-product的证明可知，它们的$\psi_2$范数至多为$\frac{4}{\sqrt3} K$。所以，@cor:rmn-isometry对$A_J$成立需要
$$ m \ge 144 \Big( \frac{4K}{\sqrt3} \Big)^4 \frac{(\sqrt s + t)^2}{\delta^2} = \frac{4096 K^4 (\sqrt s + t)^2}{\delta^2} . $$
令$t^2 = \delta^2 m/(16384 K^4)$，并取@eq:aps-isometry-m中的$C = 32768$。则$t^2 \ge 2s \log(en/s) \ge 2s$。由$(\sqrt s + t)^2 \le 2s + 2t^2 \le 3t^2$，关于$m$的条件成立。因此，以至多$2e^{-t^2}$的概率，@eq:aps-isometry对某个支撑集包含在$J$中的$x$不成立。

共有$\binom ns \le (en/s)^s$个集合$J$（@exr:gcp-sparse），每个$s$-稀疏向量的支撑集都是其中之一。由并集界，失败的概率至多为$2 \exp( s \log(en/s) - t^2 ) \le 2 e^{-t^2/2}$。这就是取$c = 1/32768$时的结论。
:::

对支撑集取并集界，代价是使指数增加$s \log(en/s)$。若对支撑集不加限制，指数就是$n$的量级，这是在整个球面上构造网格的代价。在@fig:aps-isometry中，随着$s$增大，所有支撑集上的极值离$1$更远。对于$m \le n$的完整矩阵，最小值将是$0$，或接近$0$。

::: figure fig:aps-isometry {fig=p8-aps-isometry width=0.75}
在$m$取不同值时，$\frac1{\sqrt m} A_J$在$s$列的所有$J$列集合上的最大和最小奇异值。所用的是一个有$n = 40$列的高斯矩阵，只取前$m$行。实线：$s = 1$。虚线：$s = 2$。点线：$s = 3$。横轴从$20$开始，水平点线的高度为$1$。
:::

利用等距性，把坐标分块即可证明恢复。这一步不涉及概率。

::: theorem thm:aps-isometry-recovery (等距性推出恢复) {lean="none: not in Mathlib"}
设$A$对一切至多有$3s$个非零坐标的向量满足@eq:aps-isometry且$\delta \le \frac16$。则每个$s$-稀疏向量$x \in \mathbb{R}^n$都是@eq:aps-program在$b = Ax$时的唯一解。
:::

::: proof
设$x$是$s$-稀疏的。由@prop:aps-kernel，只需证明$h \in \ker A \cap D_x$为$0$。若$n \le 3s$，则$0 = \lvert Ah \rvert \ge \sqrt m (1 - \delta) \lvert h \rvert$。下面设$n > 3s$。

*分块。* 设$J$是包含$x$的支撑集的$s$个坐标。对集合$I$，令$h_I$为这样的向量：在$I$中取$h$的坐标，在其余位置取$0$。由@eq:aps-cone-l1
$$ \sum_{j \notin J} \lvert h_j \rvert \le \sum_{j \in J} \lvert h_j \rvert , \qquad \text{that is,} \quad \lVert h_{J^c} \rVert_1 \le \lVert h_J \rVert_1 . $$ {#eq:aps-null-space}
把$J$以外的坐标按$\lvert h_j \rvert$递减排序。令$J_1$为前$2s$个，$J_2$为接下来的$2s$个，依此类推。最后一块可以更小。令$I = J \cup J_1$，这是一个含$3s$个坐标的集合。

其余部分很小。对于$k \ge 2$每个$\lvert h_j \rvert$与$j \in J_k$，其值至多是$2s$个$J_{k-1}$数的平均数。因此$\lvert h_{J_k} \rvert \le \sqrt{2s} \cdot \frac1{2s} \lVert h_{J_{k-1}} \rVert_1$，并由@eq:aps-null-space
$$ \sum_{k \ge 2} \lvert h_{J_k} \rvert \le \frac1{\sqrt{2s}} \lVert h_{J^c} \rVert_1 \le \frac1{\sqrt{2s}} \lVert h_J \rVert_1 \le \frac1{\sqrt2} \lvert h_J \rvert \le \frac1{\sqrt2} \lvert h_I \rvert . $$

*结论。* 所有这些向量都是 $3s$-稀疏的，所以
$$ 0 = \frac1{\sqrt m} \lvert Ah \rvert \ge (1 - \delta) \lvert h_I \rvert - (1 + \delta) \sum_{k \ge 2} \lvert h_{J_k} \rvert \ge \Big( 1 - \delta - \frac{1 + \delta}{\sqrt2} \Big) \lvert h_I \rvert . $$
对于$\delta \le \frac16$，最后一个因子至少为$0.008$，所以$h_I = 0$。不在$J$中的最大的$\lvert h_j \rvert$位于$J_1$中，并且为零，且$h = 0$。
:::

该证明对每个$\delta < 3 - 2\sqrt2 = 0.171\ldots$都成立，其他证明允许更大的数值。综合起来，若$3s \le n$和$m \ge C K^4 s \log(en/s)$成立，则一个矩阵能以至少$1 - 2e^{-cm/K^4}$的概率恢复所有$s$-稀疏向量。$m$的阶数与单个向量情形中@lem:aps-descent-width的阶数相同。C6 定义了矩阵的最佳$\delta$，即受限等距常数，并将其用于给定的矩阵。

::: example ex:aps-uniform-cost (这些常数)
对于高斯矩阵，@exr:aps-supports把$C$换成了一个小数。不过，当$n = 1{,}000$、$s = 10$、$\delta = \frac16$有$30$个坐标时，它的条件需要超过$17{,}000$行，这比$n$还多。上一节的定理需要$176$。等距性是关于$m$的阶的结论，适用于大$n$和小$s/n$的情形。
:::

::: check chk:aps-isometry
1. 为什么要在超过$s$个坐标时，用等距性质恢复$s$-稀疏向量？
2. @thm:aps-isometry的证明在哪里用到了某一行元素相互独立这一条件？
3. 设$m < 2s \le n$。对所有$2s$-稀疏向量，@eq:aps-isometry能否在$\delta < 1$下成立？
:::
