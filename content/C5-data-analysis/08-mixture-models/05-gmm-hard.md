---
title: 软簇与硬簇
---

本节证明了第七章中关于洛德算法是EM算法极限的说明，并对企鹅数据进行软聚类与硬聚类的比较。

## 兰兰算法作为极限

固定 $\sigma > 0$，并将权重为 $\pi_j = 1/k$ 的混合物与协方差 $\Sigma_j = \sigma^2 I$ 结合，使得仅均值自由。此时正态密度共享其常数项，@eq:gmm-responsibility 变为
$$ \gamma_{ij} = \frac{\exp\big( -\lVert x_i - \mu_j \rVert^2 / (2\sigma^2) \big)}{\sum_{l=1}^{k} \exp\big( -\lVert x_i - \mu_l \rVert^2 / (2\sigma^2) \big)} . $$ {#eq:gmm-spherical}
兰兰对均值的M步是@eq:gmm-m-step的中间部分。在从均值$M = (\mu_1, \dots, \mu_k)$开始进行一次EM迭代后，均值为$E_\sigma(M)$。在一轮Lloyd算法之后（@def:kmc-lloyd），均值为$L(M)$：将每个点分配到其最近的中心（$M$），并将每个中心移动到其所在聚类的均值。

::: theorem thm:gmm-hard-limit (兰兰算法是EM算法的极限。) {lean="none: this library has only the limit of the responsibilities, not the limit of the run of EM"}
1. 设$x_i$在$M$中有一个唯一的最近中心$\mu_c$。则$\gamma_{ij} \to [j = c]$等于$\sigma \to 0$。
2. 设$M^0$为起点，设$M^{t+1} = L(M^t)$为Lloyd算法的迭代步长。假设对于$t < T$，每个点都有一个唯一的最近中心属于$M^t$，且没有任何聚类为空。设$M_\sigma^0 = M^0$和$M_\sigma^{t+1} = E_\sigma(M_\sigma^t)$。则$M_\sigma^t \to M^t$在$\sigma \to 0$下成立，对每个$t \le T$。
:::

::: proof
$d_{il} = \lVert x_i - \mu_l \rVert^2$. 将 @eq:gmm-spherical 的分子和分母同时除以 $\exp(-d_{ic}/(2\sigma^2))$：
$$ \gamma_{ij} = \frac{\exp\big( -(d_{ij} - d_{ic}) / (2\sigma^2) \big)}{1 + \sum_{l \ne c} \exp\big( -(d_{il} - d_{ic}) / (2\sigma^2) \big)} . $$
对于$l \ne c$，差值$d_{il} - d_{ic}$为正，因此其项趋于0。这得到第一部分。

第二部分我们证明一个更细致的结果：若$M_\sigma \to M$为$\sigma \to 0$，且点在$M$中具有唯一的最近中心，且无空簇，则$E_\sigma(M_\sigma) \to L(M)$。设$\delta > 0$为所有$i$与所有$l \ne c$上的最小间隙$d_{il} - d_{ic}$，该值是针对$M$计算得出的。间隙关于中心是连续的，因此当$\sigma$足够小时，它们在$M_\sigma$上至少为$\delta / 2$，且保持相同的最近中心。每个含$l \ne c$的项都不超过$\exp(-\delta / (4\sigma^2))$，因此$M_\sigma$的责任率趋近于簇$C_j$的指示函数$M$。于是$N_j \to \lvert C_j \rvert > 0$，且$\sum_i \gamma_{ij} x_i \to \sum_{i \in C_j} x_i$。商趋近于$C_j$的平均值，即$j$号中心的$L(M)$。第二部分通过关于$t$的归纳法得证。
:::

假设很重要。当出现平局且$M$固定时，第一部分的极限将点在最近中心之间平均分配。在第二部分中，平局可能导致极限与带有平局处理规则的洛德算法不同。@fig:gmm-hard展示了模拟数据中的极限，所有$\sigma$均从相同初始状态开始。

::: figure fig:gmm-hard {fig=c5-gmm-hard width=0.95}
模拟数据：60个点来自$\mathcal{N}((0, 0), I)$，60个点来自$\mathcal{N}((3, 0), I)$，随机种子为20261222。使用$\pi_j = \frac12$和$\Sigma_j = \sigma^2 I$作为前两个点的均值，进行$\sigma = 2$、$0.5$和$0.1$的EM算法。每次运行在没有硬标签变化时停止，每个点以其责任值着色。对于$\sigma = 2$，所有120个点的责任值介于0.1到0.9之间；对于$\sigma = 0.5$，有7个这样的点；对于$\sigma = 0.1$，则没有这样的点。
:::

对于$\sigma = 0.1$，最终聚类是来自相同初始值的洛德算法在完成6步后停止的结果。

k均值是EM算法在圆形且大小相等、权重相同的组件上的特例，其中责任被四舍五入为0或1。完整的高斯混合模型放弃了前两个假设。

## 企鹅的柔软群体

我们对342只企鹅的四个标准化测量值拟合了$k = 3$个完整的高斯成分，经过20次运行中表现最佳的结果。下表将硬聚类结果与物种进行比较。

| 类群 | 权重 | 阿德利企鹅 | 希尔斯特拉企鹅 | 乔杜企鹅 |
| --- | --- | --- | --- | --- |
| 1 | 0.4457 | 149 | 3 | 0 |
| 2 | 0.1946 | 2 | 65 | 0 |
| 3 | 0.3596 | 0 | 0 | 123 |

混合方法误将5只鸟分错（@fig:gmm-penguins），其与物种的调整兰德指数为0.960（@def:kmc-ari）。对相同数据进行k-means聚类时，误将29只鸟分错，指数为0.793。同一物种内，喙长和鳍长共同增长，因此聚类呈倾斜的椭球体，而k-means则用平面将其切割。

::: figure fig:gmm-penguins {fig=c5-gmm-penguins width=0.95}
按喙长和喙深（毫米）对342只企鹅进行分类，拟合了四个标准化测量值的高斯混合模型$k = 3$。每只企鹅标注了其所属聚类所对应的物种，如同第7章所述。5只企鹅的聚类与物种不符，用环标记；8只企鹅的最大责任值低于0.9，用方块标记。虚线椭圆表示两个喙测量值（毫米）在马哈拉诺比斯距离为2时的拟合分布。
:::

责任也衡量怀疑：@fig:gmm-penguins中的8只不确定的鸟都位于阿德利企鹅和chinstrap企鹅簇之间。

::: check chk:gmm-hard
1. 在 @eq:gmm-spherical 与 $k = 2$ 中，一个点到 $\mu_1$ 的平方距离为 1，到 $\mu_2$ 的平方距离为 3。$\gamma_{i1}$ 对应 $\sigma = 1$ 的值是多少？
2. 当一个点到两个中心的距离相等时，@thm:gmm-hard-limit中的哪一个假设不成立？
3. 为什么k-means无法为一只鸟提供不确定性度量？
:::
