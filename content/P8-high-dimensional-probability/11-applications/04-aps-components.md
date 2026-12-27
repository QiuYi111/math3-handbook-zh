---
title: 第一个主成分
---

主成分分析寻找数据分布最分散的方向。设$X$的均值为$0$。那么这个方向就是$\Sigma$对应于最大特征值的单位特征向量$v$。从样本中我们计算出$\Sigma_N$的一个特征向量$v_N$。如果$\Sigma_N$的误差与$\Sigma$的第一个特征值之后的间隔相比很小，这两个向量就接近。

::: proposition prop:aps-components (第一分量的误差) {lean="none: not in Mathlib"}
设 $n \ge 2$，设 $\lambda_1 \ge \lambda_2 \ge \cdots$为 $\Sigma$的特征值，具有 $\gamma = \lambda_1 - \lambda_2 > 0$。设 $v$为 $\Sigma$的单位特征向量，对应特征值 $\lambda_1$。对每个 $\Sigma_N$的单位特征向量 $v_N$，对应其最大特征值
$$ \min_{\sigma \in \{-1, 1\}} \lvert v - \sigma v_N \rvert \le \frac{2 \sqrt2}{\gamma} \, \lVert \Sigma_N - \Sigma \rVert . $$ {#eq:aps-components}
如果$X$满足@eq:aps-relative，则对所有$v_N$的选择，左边最大值的平均至多为$C K^2 \frac{\lVert \Sigma \rVert}{\gamma} \big( \sqrt{n/N} + n/N \big)$。
:::

证明见@exr:aps-components。矩阵$\Sigma_N$的最大特征值可能有多个特征向量，该界对所有这些特征向量都成立。因子$\lVert \Sigma \rVert/\gamma$说明，间隔小时需要更多样本。

::: example ex:aps-groups (点云中的两组)
设$u \in \mathbb{R}^n$是一个向量，$X = \varepsilon_0 u + g$，其中$\varepsilon_0$是随机符号，$g$是独立的标准高斯向量。这些点来自两个组，中心分别为$u$和$-u$。我们能看到点，但看不到符号。这里
$$ \Sigma = I + u u^{\mathsf T} , \qquad \lambda_1 = 1 + \lvert u \rvert^2 , \quad \lambda_2 = \cdots = \lambda_n = 1 , \quad v = u/\lvert u \rvert . $$
第一个分量是中心的方向，间隔为$\lvert u \rvert^2$。$\langle X, x \rangle$的$\psi_2$范数至多为$\frac{\lvert \langle u, x \rangle \rvert}{\sqrt{\log 2}} + \sqrt{\frac83} \lvert x \rvert$，因此由柯西-施瓦茨不等式，$K = 2.1$满足@eq:aps-relative。如果$\lvert u \rvert$较大，投影$\langle X, v \rangle = \varepsilon_0 \lvert u \rvert + \langle g, v \rangle$能分开两组。所以我们按$\langle X_i, v_N \rangle$的符号对点排序。@fig:aps-components展示了平面中的一个例子。

在$\mathbb{R}^{50}$中，取$\lvert u \rvert = 2$，一个$N = 400$点的样本给出$\lvert \langle v, v_N \rangle \rvert = 0.978$，有$9$个点的符号错了。用精确的$v$时，每个点符号错误的概率为$\mathbb{P}(g_1 > 2) = 0.023$，平均有$9.1$个点符号错误。
:::

::: figure fig:aps-components {fig=p8-aps-components width=0.6}
平面中$200$个点的样本，其中$u = (2, 1)$。实心点的符号为$\varepsilon_0 = 1$，空心点的符号为$\varepsilon_0 = -1$。实线：样本的第一个分量$v_N$。虚线：$u$的方向。点线：满足$\langle x, v_N \rangle = 0$的点$x$，它把排好序的两组分开。
:::

如果$X$的大部分分布集中在少数几个方向上，那么@eq:aps-covariance中的完整维数就太大了。有效秩在那里才是合适的数。

::: theorem thm:aps-effective-rank (用有效秩得到的界) {lean="none: not in Mathlib"}
设$X$满足@eq:aps-relative和$\Sigma \ne 0$，且设$r = r(\Sigma)$为有效秩。则
$$ \mathbb{E} \lVert \Sigma_N - \Sigma \rVert \le C K^4 \Big( \sqrt{\frac rN} + \frac rN \Big) \lVert \Sigma \rVert . $$ {#eq:aps-effective-rank}
:::

没有任何维度能被忽略，连对数中的维度也不例外。证明需要比对整个球面用一个网格更精细的方法，因为椭球 $\Sigma^{1/2} S^{n-1}$ 在大多数方向上都很薄。我们在此陈述结果而不给出证明，第12章第12.7节用一般链化方法（generic chaining）给出了证明。

::: example ex:aps-decay (特征值下降)
设 $\Sigma = \operatorname{diag}(1, \frac14, \frac19, \ldots, \frac1{n^2})$。则对每一个 $n$，都有 $r(\Sigma) < \frac{\pi^2}{6} < 1.65$。固定数量的样本在所有维度上具有相同的相对精度。对于 $\Sigma = I + uu^{\mathsf T}$，有效秩为 $(n + \lvert u \rvert^2)/(1 + \lvert u \rvert^2)$。仅当 $\lvert u \rvert^2$的量级为 $n$或更大时，该值才较小。
:::

::: check chk:aps-components
1. 为什么@eq:aps-components要在两个符号中取最小值？
2. 在@ex:aps-groups中，对于$u = 0$会发生什么？
3. 比较秩为$k$的矩阵$\Sigma$的@eq:aps-covariance与@eq:aps-effective-rank。
:::
