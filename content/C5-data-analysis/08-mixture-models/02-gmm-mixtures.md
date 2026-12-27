---
title: 有限混合模型
---

## 混合模型与隐变量

::: definition def:gmm-mixture (有限混合模型)
设$f_1, \dots, f_k$为$\mathbb{R}^p$上的密度，且设$\pi_1, \dots, \pi_k \ge 0$满足$\pi_1 + \dots + \pi_k = 1$。该密度
$$ f(x) = \sum_{j=1}^{k} \pi_j f_j(x) $$ {#eq:gmm-mixture}
是一个**有限混合**，成分为$f_j$，权重为$\pi_j$。**混合模型**是一族这样的密度，其中每个$f_j$在一个参数族中取值。
:::

::: lean def:gmm-mixture
:::

混合模型对应两阶段试验的分布。先抽取标签$z \in \{1, \dots, k\}$，满足$P(z = j) = \pi_j$。再从$f_z$中抽取$x$。有序对$(x, z)$的联合密度为$\pi_z f_z(x)$；对$z$求和得到@eq:gmm-mixture，它是$x$的边际密度。标签是**潜变量**：它是模型的一部分，但观测不到。

::: definition def:gmm-gaussian-mixture (高斯混合模型)
在$\mathbb{R}^p$上由$k$个成分组成的**高斯混合**，其密度为
$$ f(x; \theta) = \sum_{j=1}^{k} \pi_j \, f(x; \mu_j, \Sigma_j) , \qquad f(x; \mu, \Sigma) = \frac{\exp\big( -\tfrac12 (x - \mu)^{\mathsf T} \Sigma^{-1} (x - \mu) \big)}{(2\pi)^{p/2} \det(\Sigma)^{1/2}} , $$ {#eq:gmm-density}
参数为$\theta = (\pi_1, \dots, \pi_k, \mu_1, \dots, \mu_k, \Sigma_1, \dots, \Sigma_k)$，其中每个$\mu_j \in \mathbb{R}^p$和每个$\Sigma_j$都是对称正定矩阵。这一族密度称为**高斯混合模型**。
:::

::: lean def:gmm-gaussian-mixture
:::

@eq:gmm-density中的指数是$-\frac12$乘以$x$到$\mu_j$的平方马哈拉诺比斯距离，其中距离按$\Sigma_j$度量，如@def:dmx-mahalanobis所示。每个成分的等值集是椭球。该模型有
$$ d = (k - 1) + kp + k \, \frac{p(p+1)}{2} $$ {#eq:gmm-params}
自由参数：$k - 1$个权重、$k$个均值和$k$个对称矩阵。当$p = 2$且$k = 2$时，该数目为$d = 11$。

给定一个样本 $x_1, \dots, x_n$，对数似然为
$$ \ell(\theta) = \sum_{i=1}^{n} \log \sum_{j=1}^{k} \pi_j \, f(x_i; \mu_j, \Sigma_j) . $$ {#eq:gmm-loglik}
和的对数不能拆开；临界点方程把所有参数耦合在一起，没有闭式解。

## 标签切换

成分的顺序是任意的。对$\{1, \dots, k\}$的排列$\sigma$，记$\theta^\sigma$为权重为$\pi_{\sigma(j)}$、均值为$\mu_{\sigma(j)}$、协方差为$\Sigma_{\sigma(j)}$的参数。

::: proposition prop:gmm-label-switching (标签切换)
对每个排列$\sigma$，对所有$x$都有$f(x; \theta^\sigma) = f(x; \theta)$，所以$\ell(\theta^\sigma) = \ell(\theta)$。若各对$(\mu_j, \Sigma_j)$互不相同，则这$k!$个参数$\theta^\sigma$也互不相同。因此，每个成分互不相同的$\ell$极大值点都是至少$k!$个极大值点之一。
:::

::: proof
@eq:gmm-density中的和与其各项的顺序无关，所以密度相同。对数似然是样本点处密度的函数，所以也相同。若$\sigma \ne \tau$，存在$j$使$\sigma(j) \ne \tau(j)$，于是$\theta^\sigma$的第$j$个成分与$\theta^\tau$的对应成分不同，因为各对互不相同。
:::

::: lean prop:gmm-label-switching
:::

这就是**标签切换**。它不影响单次拟合。但比较或平均多次拟合时就会有影响：一次运行中的成分 1 可能是另一次运行中的成分 2。

权重为0的成分，或两个相同的成分，也会给出相同的密度。Yakowitz 和 Spragins 的定理指出，没有其他情况@yakowitz1968。两个权重为正、成分互不相同的高斯混合，若密度相同，则成分和权重相同，至多差一个顺序@mclachlan2000。所以，该模型在成分顺序的意义下可识别。

## 似然无界

::: theorem thm:gmm-unbounded (高斯混合模型的似然无界)
设 $k \ge 2$，设 $x_1, \dots, x_n \in \mathbb{R}^p$。

1. 对数似然@eq:gmm-loglik在@def:gmm-gaussian-mixture的参数上没有上界。
2. 设$\varepsilon > 0$。在所有$\Sigma_j$的特征值都不小于$\varepsilon$的参数上，$\ell(\theta) \le -\frac{np}{2} \log(2\pi\varepsilon)$。
:::

::: proof
第1部分：固定任意$\mu_1$和任意正定$\Sigma_1$，令$\pi_1 = \pi_2 = \frac12$，并令$\pi_j = 0$对$j > 2$成立；再取$\mu_2 = x_1$和$\Sigma_2 = s^2 I$，其中$s > 0$。式@eq:gmm-loglik中内层求和的每一项都至少为0。对$i \ge 2$，保留第一项：$f(x_i; \theta) \ge \frac12 f(x_i; \mu_1, \Sigma_1)$。对$i = 1$，保留第二项，其中指数为0：
$$ f(x_1; \theta) \ge \tfrac12 \, (2\pi s^2)^{-p/2} . $$
所以 $\ell(\theta) \ge c - p \log s$，其中 $c$与 $s$无关。当 $s \to 0$时，右边趋近于 $+\infty$。

第2部分：设$\Sigma$的所有特征值都不小于$\varepsilon$。因为行列式是特征值的乘积，所以$\det \Sigma \ge \varepsilon^p$；又因为$\Sigma^{-1}$正定，@eq:gmm-density中的指数至多为0。所以$f(x; \mu, \Sigma) \le (2\pi\varepsilon)^{-p/2}$。混合密度是这类值以权重$\pi_j$的平均，因此也有同样的上界。取对数，再对$n$个点求和。
:::

::: lean thm:gmm-unbounded
:::

@fig:gmm-unbounded展示了第1部分在等待时间数据上的情形。第一次等待是80分钟，并且由于等待时间按整分钟记录，共有13次等待恰好为80分钟。这13项各增加$-\log s$，所以$s$每缩小到十分之一，曲线就上升$13 \log 10 \approx 29.93$。

::: figure fig:gmm-unbounded {fig=c5-gmm-unbounded width=0.85}
混合$\frac12 \mathcal{N}(72.31, 13.87^2) + \frac12 \mathcal{N}(80, s^2)$的对数似然随$s$的变化（横轴为对数尺度）。它在$s = 0.26$附近最小，为$-1362.98$；随后当$s \to 0$时无界增长。虚线是@sec:gmm-opening的拟合的对数似然$-1157.54$，曲线在$s = 3.3 \cdot 10^{-8}$处穿过这条线。
:::

在数据点上形成尖峰，是把数据取整到整分钟后的一种糟糕模型。我们可以像第2部分那样给特征值设下界，加入惩罚小方差的先验，或让 EM 从远离尖峰处开始。本章采用第一种和第三种做法。每次拟合都给特征值设一个方差下限$\varepsilon = 10^{-6}$。正文保留的拟合中，该下限没有起作用。@exr:gmm-waits-bic展示了一个该下限起作用的拟合，@sec:gmm-convergence舍去这类拟合。

## 责任

::: definition def:gmm-responsibility (责任)
对于混合物 @eq:gmm-mixture 和满足 $f(x) > 0$ 的点 $x$，成分 $j$ 对点 $x$ 的**责任**为
$$ \gamma_j(x) = P(z = j \mid x) = \frac{\pi_j f_j(x)}{\sum_{l=1}^{k} \pi_l f_l(x)} . $$ {#eq:gmm-responsibility}
对于一个样本，我们记 $\gamma_{ij} = \gamma_j(x_i)$，并用 $N_j = \sum_{i=1}^n \gamma_{ij}$ 表示成分 $j$ 的软计数。
:::

::: lean def:gmm-responsibility
:::

一个点的责任值都不小于0，且总和为1，因此它们是软标签。责任值最大的标签构成一个硬聚类。在299个等待样本中，有19个样本的两个责任值都在0.1到1之间。

::: check chk:gmm-mixtures
1. 一个具有$k = 3$个成分、在$p = 2$维空间中的高斯混合模型有多少个自由参数？
2. 在证明@thm:gmm-unbounded时，为什么可以舍去内层求和中的所有项，只保留一项？
3. 一个成分的权重为0.5，协方差为 $\varepsilon I$，维数为 $p = 2$。它的部分 $\pi_j f(x; \mu_j, \Sigma_j)$ 最大能取多大？
:::
