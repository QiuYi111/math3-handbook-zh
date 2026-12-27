---
title: 多组比较与秩相关
---

秩和检验用于比较两组数据。同样的思想也可用于比较$k$组数据，并且可以衡量两个变量之间的联动关系。本节介绍Kruskal-Wallis检验、Spearman和Kendall的秩相关检验，以及独立性的排列检验。

## Kruskal-Wallis检验

设第$i$组有$n_i$个值，其中$i = 1, \dots, k$，总共有$N = n_1 + \dots + n_k$个值。检验所有组来自同一连续分布的假设。对合并后的$N$个值排秩，令$\bar R_i$为第$i$组的平均秩。在$H_0$下，每个$\bar R_i$都在总平均秩$\frac{N+1}{2}$附近。

::: definition def:perm-kruskal-wallis (Kruskal-Wallis统计量)
Kruskal-Wallis统计量为
$$ H = \frac{12}{N(N+1)} \sum_{i=1}^k n_i \Bigl(\bar R_i - \frac{N+1}{2}\Bigr)^2 . $$
当$H$较大时，**Kruskal-Wallis检验**拒绝$H_0$。
:::

::: lean def:perm-kruskal-wallis
:::

对于$k = 2$，$H$是标准化秩和的平方，$\frac{(W - E W)^2}{\operatorname{Var} W}$。一般而言，$H$是一个秩统计量，因此其零假设分布对任意连续分布都相同，程序可通过排列秩来计算它。它的均值及其极限都很简单。

::: proposition prop:perm-kruskal-wallis-limit ($H$的平均值与极限) {lean="none: needs the central limit theorem for samples without replacement; Mathlib does not have it"}
在$H_0$条件下，且无并列情况时，$E H = k - 1$成立。由于每一个$n_i \to \infty$，$H$依分布收敛于卡方分布$\chi^2(k - 1)$。
:::

::: proof
我们证明均值，并直接陈述极限[@kruskal1952]。第$i$组中的秩，是从$\{1, \dots, N\}$中无放回抽取的$n_i$个值。利用两个秩的协方差$-\frac{N+1}{12}$（见@prop:perm-rank-sum-moments的证明），
$$ \operatorname{Var} \bar R_i = \frac{1}{n_i^2} \Bigl( n_i \frac{N^2-1}{12} - n_i (n_i - 1) \frac{N+1}{12} \Bigr) = \frac{(N+1)(N - n_i)}{12 \, n_i} . $$
由于$E \bar R_i = \frac{N+1}{2}$，这是$E(\bar R_i - \frac{N+1}{2})^2$。因此$E H = \frac{12}{N(N+1)} \sum_i \frac{(N+1)(N - n_i)}{12} = \frac1N \sum_i (N - n_i) = k - 1$。
:::

::: example ex:perm-three-groups (三块试验田的肥料)
汤姆、安娜和健二各自在他们的番茄地施用一种肥料，并记录每块地的产量，单位为千克（模拟数据，随机种子为81）：

- 汤姆：21.1，21.6，18.6，21.0，22.5，20.1；
- 安娜：24.7，24.3，21.5，23.3，23.2；
- 健二：26.2，24.1，19.9，24.3，24.9，23.9。

数值 24.3 的中秩为 13.5，两处相同。三组秩和分别为 28、53.5 和 71.5，因此各组平均秩为 4.67、10.70 和 11.92，总体平均秩为 9（@fig:perm-kruskal）。于是$H = 6.99$，按$\chi^2(2)$分布得到 p 值$e^{-H/2} = 0.030$。对秩做蒙特卡洛置换检验，置换$B = 9999$次（随机种子为82），得到 0.021。
:::

::: figure fig:perm-kruskal {fig=p2-perm-kruskal width=0.82}
三组@ex:perm-three-groups的产量（左）及其在17个合并样本中的秩（右）。短横线表示平均秩，分别为 4.67、10.70 和 11.92；虚线表示总体平均秩 9。
:::

第11章用方差分析的$F$检验比较各组的均值。Kruskal-Wallis 检验是其秩版本，用途相同，且不需要正态模型。

## 秩相关

对于配对$(X_1, Y_1), \dots, (X_n, Y_n)$，相关性衡量点是否接近一条直线。秩衡量的是更广泛的内容：关系是否接近单调关系。设$R_i$为$X_i$在$X$个值中的秩，$S_i$为$Y_i$在$Y$个值中的秩。

::: definition def:perm-spearman (斯皮尔曼和肯德尔的秩相关)
**Spearman 秩相关**$\rho_s$是数对$(R_i, S_i)$的相关系数。当$(X_i - X_j)(Y_i - Y_j) > 0$时，称数对$i < j$为和谐对；当乘积为负时，称为不和谐对。若有$C$个和谐对和$D$个不和谐对，则**Kendall tau** 为$\tau = \frac{C - D}{n(n-1)/2}$。
:::

::: lean def:perm-spearman
:::

两者的取值都在$[-1, 1]$内。当$Y$是$X$的增函数时，即使函数是弯曲的，两者也都等于 1。无结时，$\sum_i R_i = \sum_i S_i = \frac{n(n+1)}{2}$，$\sum_i R_i^2 = \sum_i S_i^2 = \frac{n(n+1)(2n+1)}{6}$。令$d_i = R_i - S_i$，由此得到公式
$$ \rho_s = 1 - \frac{6 \sum_i d_i^2}{n(n^2 - 1)} . $$ {#eq:perm-spearman-d}

::: example ex:perm-curved (弯曲的关系)
模拟了十对数，其中$Y = e^X$并加上噪声（随机种子为83）。相关系数为$r = 0.846$，斯皮尔曼秩相关系数为$\rho_s = 0.809$，肯德尔 tau 为$\tau = 0.674$（@fig:perm-spearman）。$y = 33.9$的那个点把$r$拉高了。在秩中，它只在最高处多出一级。
:::

::: figure fig:perm-spearman {fig=p2-perm-spearman width=0.82}
左：十对@ex:perm-curved，点云弯曲且递增，其中一点远高于其余各点。右：同样的十对，改用秩$(R_i, S_i)$表示，在$10 \times 10$网格中沿靠近对角线的方向上升。最高的点在右上角，比下一个点高一级。
:::

## 独立性的置换检验

如果各对独立同分布，且$X$与$Y$相互独立，那么在给定$X$的取值后，$Y$的取值是独立同分布的样本，因此可交换。所以，把$Y$的取值分配给$X$的取值时，每种分配的可能性相同，而@thm:perm-exact-level对$Y$取值的置换同样适用。任何一种依赖程度的度量都可以作为统计量。在$H_0$下，$\rho_s$的均值为 0，方差为$\frac{1}{n-1}$（@exr:perm-spearman-null）。对@ex:perm-curved的数据，做$9999$次置换（随机种子为84），有 67 次得到$|\rho_s| \ge 0.809$，因此$\hat p = \frac{68}{10\,000} = 0.0068$。

::: check chk:perm-kruskal
1. 三组，每组有两个值，其秩和分别为 3、7 和 11。求 $H$。
2. 五对的秩为$(1, 2), (2, 1), (3, 3), (4, 5), (5, 4)$。用@eq:perm-spearman-d求$\rho_s$。
3. 对第2题中的各对，求$C$、$D$和$\tau$。
:::
