---
title: 精确重构
---

现在我们来证明这个重要的定理。条件是关于稀疏向量的长度，结论是关于 1-范数。零空间性质把两者联系起来。

::: theorem thm:cpsr-exact-recovery (基追踪的精确重构) {lean="none: the exact recovery from delta_2k needs the null space property from the isometry constant with a split of the null vector into blocks of k entries, which has no short proof from Mathlib"}
设$A$是定义在$\mathbb{K}$上的$m \times N$矩阵，且$2k \le N$。若$\delta_{2k} < \frac13$，则对$y = Ax$，每一个$k$-稀疏向量$x \in \mathbb{K}^N$都是基追踪的唯一解。
:::

证明思路如下。零空间中的向量$h$不是稀疏的，所以常数$\delta_{2k}$对$h$本身说明不了什么。我们按元素大小顺序把$h$切成每段含$k$个元素的小块（@fig:cpsr-blocks）。每块都是稀疏的，两块合起来是$2k$-稀疏的。这些块的像相加得$0$。如果第一块太大，它的像就无法被其他块的像抵消，因为这些像与它几乎是正交的。

::: figure fig:cpsr-blocks {fig=c6-cpsr-blocks width=0.85}
向量$h$的元素按大小递减排列，并切成每段含$k = 4$个元素的小块。第一块之后的每一块，其中每个元素都不大于前一块的平均值，这个平均值用虚线画出。
:::

::: proof
设$Ah = 0$且$h \ne 0$，记$\delta = \delta_{2k}$。设$S_0$是$h$中最大的$k$个元素的下标集合，$S_1$是接下来最大的$k$个元素的下标集合，依此类推。最后一个集合可能更小。由@thm:cpsr-null-space，只需证明
$$ \lVert h_{S_0} \rVert_1 < \tfrac12 \lVert h \rVert_1 , $$
因为不存在别的至多包含$k$个指标的集合，其和更大。

*后面的块。* 对$j \ge 1$，$S_j$中的每个元素都不大于$S_{j-1}$中的任一元素，因此也不大于它们的平均值$\frac1k \lVert h_{S_{j-1}} \rVert_1$。$S_j$中至多有$k$个元素，所以
$$ \lVert h_{S_j} \rVert \le \frac{1}{\sqrt k} \lVert h_{S_{j-1}} \rVert_1 , \qquad \text{and} \qquad \sum_{j \ge 1} \lVert h_{S_j} \rVert \le \frac{1}{\sqrt k} \lVert h \rVert_1 . $$ {#eq:cpsr-blocks}

*第一块。* 由$Ah = 0$得$A h_{S_0} = - \sum_{j \ge 1} A h_{S_j}$。向量$h_{S_0}$是$k$-稀疏的，且$\delta_k \le \delta$，所以由@lem:cpsr-disjoint得
$$ (1 - \delta) \lVert h_{S_0} \rVert^2 \le \lVert A h_{S_0} \rVert^2 = - \sum_{j \ge 1} \langle A h_{S_0}, A h_{S_j} \rangle \le \delta \, \lVert h_{S_0} \rVert \sum_{j \ge 1} \lVert h_{S_j} \rVert . $$
我们除以$\lVert h_{S_0} \rVert$，它不是$0$，并使用@eq:cpsr-blocks：
$$ \lVert h_{S_0} \rVert \le \frac{\delta}{1 - \delta} \cdot \frac{\lVert h \rVert_1}{\sqrt k} . $$ {#eq:cpsr-first-block}

一范数。柯西-施瓦茨不等式给出 $\lVert h_{S_0} \rVert_1 \le \sqrt k \, \lVert h_{S_0} \rVert \le \frac{\delta}{1 - \delta} \lVert h \rVert_1$。对于 $\delta < \frac13$，因子 $\frac{\delta}{1 - \delta}$ 小于 $\frac12$。
:::

一个矩阵适用于所有信号。在我们验证了$A$一次，或者证明了一个随机$A$以高概率是良好的情况下，该定理对每一个$k$-稀疏的$x$都成立。我们在求解线性规划时，无需知道$k$或其支持集。

## 与相干性的比较

@prop:cpsr-coherence说$\delta_{2k} \le (2k - 1) \mu$。因此$\delta_{2k} < \frac13$对$k < \frac12 \big(1 + \frac{1}{3\mu}\big)$成立。@thm:sprs-basis-pursuit的直接证明得到了更好的极限$\frac12 \big( 1 + \frac1\mu \big)$。对于仅知道相干性的矩阵，新定理比旧定理更弱。

::: example ex:cpsr-simplex (正则单纯形)
设$a_1, \dots, a_{11}$为正则单纯形的顶点，其中心为$0$，位于$\mathbb{R}^{10}$中，并缩放为单位向量。任意两个顶点的乘积为$-\frac{1}{10}$，它们的和为$0$。如同@ex:cpsr-tetrahedron所示，对$s \ge 2$有$\delta_s = \frac{s - 1}{10}$。因此得$\delta_4 = 0.3 < \frac13$和$\delta_6 = 0.5$，里程碑证明了所有$2$-稀疏向量的恢复。

零空间由$(1, \dots, 1)$张成。一组$k$个元素具有1-范数的份额$\frac{k}{11}$，因此零空间性质对$k \le 5$恰好成立。相干性$\mu = \frac{1}{10}$给出$k < 5.5$，这正是此处的全部真相。
:::

增益出现在随机矩阵中。对于前面用过的$64 \times 256$矩阵，按列归一化后算出的相干性是$0.568$。于是$\frac12 \big( 1 + \frac1\mu \big) = 1.38$，而旧定理只覆盖只有一个非零分量的向量。即使取韦尔奇界允许的最小相干性$\mu = 0.108$，也只能得到$k \le 5$。一个几乎与$m$成比例的$k$可以有小等距常数。我们在@sec:cpsr-random中证明这一点。

::: check chk:cpsr-exact
1. 证明中在何处用到了$S_0$包含$h$中最大的项？
2. 如果$\delta_2 = 0.3$成立，该定理说明什么？
3. 假设 $\delta_{2k} = \frac12$。证明给出了 $\lVert h_{S_0} \rVert_1$ 的什么界限？为什么这个界限是无用的？
:::
