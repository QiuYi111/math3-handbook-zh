---
title: 维度的对数
---

由@thm:mci-khinchin可知，$S = \sum_i \varepsilon_i A_i$的范数的均值至多为$\sigma \sqrt{2 \log(2n)}$。它也至少为$\sigma/\sqrt3$（@exr:mci-lower）。因此只有对数是开放的，且依赖于矩阵$A_i$。

::: example ex:mci-gaussian-diagonal (对角矩阵)
设$D = \sum_{i \le n} g_i e_i e_i^{\mathsf T}$，其中$g_i$是相互独立的$N(0, 1)$变量。则$\sigma = 1$和$\lVert D \rVert = \max_i \lvert g_i \rvert$。由@prop:sgv-gaussian-maximum，$\mathbb{E} \lVert D \rVert$除以$\sqrt{2 \log n}$的下极限至少为$1$；再由@thm:mci-khinchin，其极限为$1$。这里需要对数，常数为$\sqrt2$。
:::

::: example ex:mci-gaussian-full (满矩阵)
设$G$为对角线上及上方元素独立服从$N(0, 1)$的对称$n \times n$矩阵。则$G = \sum_{i \le j} g_{ij} A_{ij}$，其中$A_{ij}$在位置$(i, j)$和$(j, i)$处取$1$。对$i \ne j$，方阵$A_{ij}^2$等于$e_i e_i^{\mathsf T} + e_j e_j^{\mathsf T}$，所以$\sum A_{ij}^2 = nI$，$\sigma = \sqrt n$。该界为$\sqrt{2n \log(2n)}$。但$G$在对角线上及上方的部分与下方的部分，都是元素均值为$0$的独立矩阵，其中有些为$0$。因此用@exr:rmn-mean-norm的@thm:rmn-upper可得$\mathbb{E} \lVert G \rVert \le C \sqrt n = C \sigma$，不含对数。
:::

@fig:mci-diagonal展示了两个矩阵。在对角家族中，每个特征值都是出现大数值的独立机会。在完整家族中，矩阵$A_{ij}$没有共同的特征向量基，一个矩阵中有利于某个方向的特性，对大多数其他矩阵并无用处。

::: figure fig:mci-diagonal {fig=p8-mci-diagonal width=0.85}
对数轴上$\lVert S \rVert / \sigma$相对于$n$的均值，从$200$处绘制每个点。点状：对角矩阵$D$。方形：完整矩阵$G$。虚线为界限$\sqrt{2 \log(2n)}$。
:::

2023年的一项定理衡量了这一效应。设$S = \sum_i g_i A_i$，其中$N(0, 1)$是相互独立的$v^2$变量；设$\sum_i (\operatorname{tr} A_i R)^2$为在所有满足$R$的矩阵$\lVert R \rVert_F = 1$上，该量的最大值。Bandeira、Boedihardjo 和 van Handel 证明了
$$ \mathbb{E} \lVert S \rVert \le 2\sigma + C v^{1/2} \sigma^{1/2} (\log n)^{3/4} $$ {#eq:mci-free}
@bandeira2023。对于$D$，有$v = \sigma = 1$，第二项很大。对于$G$，有$v = \sqrt2$和$\sigma = \sqrt n$，第二项的量级小于$2 \sqrt n$。证明中把$S$与无限维空间上的一个算子作比较，此处不给出。

当方差集中在少数几个方向上时，维度也不是正确的数目。对于正半定矩阵$V \ne 0$，数
$$ r(V) = \frac{\operatorname{tr} V}{\lVert V \rVert} $$ {#eq:mci-effective-rank}
称为$V$的**有效秩**。它介于$1$和$V$的秩之间。对于特征值$1, \frac14, \frac19, \ldots, \frac1{n^2}$，对每个$n$，它都不超过$\pi^2/6 < 1.65$。

::: theorem thm:mci-intrinsic (伯恩斯坦与有效秩) {lean="none: rests on Lieb's concavity theorem"}
设$X_1, \ldots, X_N$和$S$如@thm:mci-bernstein中所述，其中允许$\sum_i \mathbb{E} X_i^2 = 0$。设$V \ne 0$为满足$\sum_i \mathbb{E} X_i^2 \preceq V$的矩阵，现在令$\sigma^2 = \lVert V \rVert$。则对每个$t \ge \sigma + \frac M3$，
$$ \mathbb{P}\big( \lVert S \rVert \ge t \big) \le 8 \, r(V) \exp\Big( - \frac{t^2}{2(\sigma^2 + Mt/3)} \Big) . $$ {#eq:mci-intrinsic}
:::

因子$n$来自$e^{gV}$的迹，其中$V$的每个小特征值都贡献接近$1$的量。证明先去掉这些项，再应用马尔可夫不等式。

::: proof
若$M = 0$，则$S = 0$，无需再证。@eq:mci-bernstein-moment的证明对这个$V$也成立，依据是@prop:mci-trace-monotone。设$\lambda = t/(\sigma^2 + Mt/3)$和$g$如@thm:mci-bernstein的证明中那样，于是$g \sigma^2 = \lambda t/2$。令$\psi(x) = e^{\lambda x} - \lambda x - 1$。这个函数不小于$0$，且当$x \ge 0$时递增。若$\lambda_{\max}(S) \ge t$，则$\psi(t) \le \psi(\lambda_{\max}(S)) \le \operatorname{tr} \psi(S)$。由于$\mathbb{E} S = 0$，由@eq:mci-bernstein-moment得
$$ \mathbb{P}\big( \lambda_{\max}(S) \ge t \big) \le \frac{\mathbb{E} \operatorname{tr} \psi(S)}{\psi(t)} = \frac{\mathbb{E} \operatorname{tr} e^{\lambda S} - n}{\psi(t)} \le \frac{\operatorname{tr}(e^{gV} - I)}{\psi(t)} . $$
函数$e^{gx} - 1$是凸函数，且在$x = 0$处取值为$0$。所以在$[0, \sigma^2]$上，它至多为$\frac{x}{\sigma^2} (e^{g\sigma^2} - 1)$。$V$的特征值之和至多为$r(V) e^{g \sigma^2}$。

填入$a = \lambda t > 0$。级数的前几项给出$e^a - a - 1 \ge \frac{a^2}{2} + \frac{a^3}{6} + \frac{a^4}{24} + \frac{a^5}{120}$。这个减去$\frac13 a^2 (1 + a)$等于$\frac{a^2}{120} (20 - 20a + 5a^2 + a^3) > 0$，因为$20 - 20a + 5a^2 = 5(a - 2)^2 \ge 0$。所以$\frac{e^a}{\psi(t)} = 1 + \frac{1 + a}{e^a - a - 1} \le 1 + \frac{3}{a^2}$。由$t \ge \sigma + \frac M3$得到$t(t - \frac M3) \ge \sigma^2$，即$a = t^2/(\sigma^2 + Mt/3) \ge 1$。因此概率至多为$4 r(V) e^{-a + g\sigma^2} = 4 r(V) e^{-a/2}$。矩阵$-X_i$给出了另一半。
:::

第11章将有效秩用于协方差矩阵，以处理只有少数几个大方向的分布。

::: check chk:mci-logarithm
1. 对$V = I$、秩为$k$的投影以及$V = \operatorname{diag}(1, \frac12, \frac14, \frac18)$，计算$r(V)$。
2. 在满矩阵$G$中，把对角线外的所有元素都换成$0$。$\sigma$和$\mathbb{E} \lVert G \rVert$的大小顺序会怎样变化？
3. 对$V = \sum_i \mathbb{E} X_i^2$和$V = \sigma^2 I$，比较@eq:mci-intrinsic与@eq:mci-bernstein。
:::
