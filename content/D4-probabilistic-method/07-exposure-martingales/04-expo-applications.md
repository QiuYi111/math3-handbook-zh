---
title: 球、箱子与立方体
---

有界差分不等式需要独立的坐标以及一个在单个坐标变化时变化很小的函数。本节将其应用于三个这样的函数。

## 空桶

把$m$个球随机抛入$n$个箱子，每个球均匀且相互独立，令$Z$为空箱数。P3表明，移动一个球至多使$Z$改变1。因此，@thm:expo-bounded-differences以各球所在箱$m$为坐标，且$c_k = 1$给出$\mathbb{P}(Z - \mathbb{E}Z \ge s) \le e^{-2s^2/m}$。对$m = n = 100$，有$\mathbb{E}Z = 36.6032$；对$s = 10$，界为$e^{-2} \approx 0.135$，而P3中的界为$e^{-1/2} \approx 0.607$。P3的样本给出约$0.0008$。这个界的尺度仍然不对，因为$Z$的标准差约为3.1，而非10。

## 独立数

独立数$\alpha(G)$是$G$的独立集大小的最大值（D1，@def:col-clique-independent）。

::: proposition prop:expo-independence (独立数接近其期望值) {lean="none: rests on cor:expo-graph-lipschitz"}
设 $G = G(n, p)$，并设 $n \ge 2$ 和 $0 \le p \le 1$。对每个 $\lambda > 0$，
$$ \mathbb{P}\big( |\alpha(G) - \mathbb{E}\alpha(G)| \ge \lambda \sqrt{n - 1} \big) \le 2 e^{-2\lambda^2} . $$
:::

::: proof
函数$\alpha$是顶点利普希茨的。设$H$和$H'$在不含$v$的每一对顶点上取值一致，且设$I$是$H$的大小为$\alpha(H)$的独立集。则$I \setminus \{v\}$在$H'$中是独立的，所以$\alpha(H') \ge \alpha(H) - 1$，由对称性得$|\alpha(H) - \alpha(H')| \le 1$。@cor:expo-graph-lipschitz的第2部分把每一尾界在$e^{-2\lambda^2}$以内，两尾相加即可。
:::

@fig:expo-independence表明该命题对$p = 1/2$有多弱。$G(n, 1/2)$的补图仍是$G(n, 1/2)$，所以$\alpha(G)$的分布与团数相同。由第3章的@thm:smm-clique-two-point，对大的$n$，它以高概率只取两个值之一。该命题为一个大小约为$2\log_2 n$的量给出的窗口大小为$\sqrt{n}$。它的价值在于对每个$p$都成立。

::: figure fig:expo-independence {fig=d4-expo-independence width=1}
从 400 个样本（随机种子 9）得到的$G(100, 1/2)$的独立数$\alpha$的分布：分别有 2、306、89 和 3 个图的$\alpha = 8, 9, 10, 11$依次为 8、9、10、11，样本均值为$\bar{\alpha} = 9.2325$。这个区间以样本均值为中心，对$\lambda = 1.2239$的半宽为$\lambda \sqrt{99} = 12.18$。在$\mathbb{E}\alpha$周围的同一区间之外，该命题允许的概率至多为 0.1。
:::

## 立方体中的大集合

该方法适用于有限个概率空间的乘积。设$\Omega = \Omega_1 \times \cdots \times \Omega_N$，其中$\Omega_k$是有限集，且设$\xi = (\xi_1, \dots, \xi_N)$的各坐标相互独立。它的分布是各$\xi_k$分布的乘积测度（N6，@def:fub-product-measure）。汉明距离$d_H(x, y)$是$x$与$y$取值不同的坐标个数（N3，@def:ms-hamming-distance）。对非空集合$A \subseteq \Omega$，令$d_H(x, A) = \min_{y \in A} d_H(x, y)$。

::: theorem thm:expo-cube (大多数点靠近一个大型集合) {lean="none: rests on thm:expo-bounded-differences"}
设$\Omega$和$\xi$如上，设$0 < \varepsilon < 1$，且设$A \subseteq \Omega$满足$\mathbb{P}(\xi \in A) \ge \varepsilon$。则
$$ \mathbb{P}\Big( d_H(\xi, A) \ge \sqrt{2 N \ln(1/\varepsilon)} \Big) \le \varepsilon . $$
特别地，如果$A \subseteq \{0, 1\}^n$至少有$\varepsilon 2^n$个点，那么立方体中至少有$(1 - \varepsilon) 2^n$个点$x$满足$d_H(x, A) < \sqrt{2 n \ln(1/\varepsilon)}$。
:::

::: proof
设$Z = d_H(\xi, A)$。改变$x$的一个坐标，会使每个$y$对应的$d_H(x, y)$至多变化1，因此会使$d_H(x, A)$至多变化1。设$\lambda = \sqrt{\ln(1/\varepsilon)/2}$，使得$e^{-2\lambda^2} = \varepsilon$，并设$w = \lambda \sqrt{N}$；由于$\varepsilon < 1$，它为正数。假设$\mathbb{E}Z > w$。则对@thm:expo-bounded-differences使用$c_k = 1$时的下尾界给出
$$ \mathbb{P}(\xi \in A) = \mathbb{P}(Z = 0) \le \mathbb{P}(Z - \mathbb{E}Z \le -\mathbb{E}Z) \le e^{-2 (\mathbb{E}Z)^2/N} < e^{-2w^2/N} = \varepsilon , $$
这与$A$的选择矛盾。所以$\mathbb{E}Z \le w$。然后
$$ \mathbb{P}(Z \ge 2w) \le \mathbb{P}(Z - \mathbb{E}Z \ge w) \le \varepsilon , $$
并且$2w = \sqrt{2 N \ln(1/\varepsilon)}$。对于立方体，取$\Omega_k = \{0, 1\}$上的均匀分布，于是$\mathbb{P}(\xi \in A) = |A|/2^n$。
:::

对于测度至少为$\varepsilon$的集合，该定理表明立方体的大部分都位于离它$O(\sqrt{n})$的范围内，尽管立方体的直径为$n$。@fig:expo-cube展示了一个汉明球，即一个具有小邻域的集合；该定理中的半径60.70可与此集合所需的半径46作比较。这是立方体上的一个等周不等式。@exr:expo-cube-half将该定理与半立方体上的霍夫丁不等式作了比较。

::: figure fig:expo-cube {fig=d4-expo-cube width=1}
立方体上一点的权重的分布为$\{0, 1\}^{400}$。权重不超过177的点的集合$A$具有测度$0.01216 \ge 0.01$。权重为$w > 177$的点到$A$的距离为$w - 177$，因此半径为$t$的邻域是权重不超过$177 + t$的点的集合。对于$\varepsilon = 0.01$，@thm:expo-cube给出半径$20 \sqrt{2 \ln 100} = 60.70$。半径为60的邻域具有测度$1 - 8.5 \cdot 10^{-5}$，而测度首次达到0.99时的半径为46。
:::

::: check chk:expo-applications
1. 对于$n = 100$和水平0.05，@prop:expo-independence给出什么窗口？
2. 为什么@thm:expo-cube的证明需要$\varepsilon < 1$？
3. 在立方体$\{0, 1\}^{400}$中，设$A$为权重不超过177的点的集合。@thm:expo-cube对权重至少为238的点说明了什么？
:::
