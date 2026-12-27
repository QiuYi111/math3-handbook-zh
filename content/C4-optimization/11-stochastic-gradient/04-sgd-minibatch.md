---
title: 小批量与平均
---

常数步长下的平台与随机梯度的方差成正比。有两种方法可以在不减小步长的情况下降低平台：每步平均多个梯度，或对迭代值取平均。

## 小批量

::: definition def:sgd-minibatch (小批量)
一个大小为$b$的**小批量**是来自$\{1, \dots, n\}$的一组索引$i_1, \dots, i_b$。有放回地选取时，这些索引相互独立且均匀分布。无放回地选取时，它们是$b$个互不相同的索引，且所有包含$b$个互不相同索引的列表具有相同的概率。在$x$处的小批量梯度为
$$ g = \frac1b \sum_{l=1}^b \nabla f_{i_l}(x) . $$ {#eq:sgd-minibatch}
小批量随机梯度下降是@eq:sgd-step，用$g$代替$\nabla f_{i_k}(x_k)$，每一步都使用一个新的小批量。
:::

::: lean def:sgd-minibatch
:::

::: algorithm alg:sgd-minibatch (小批量随机梯度下降) {lean="none: the routine draws random indices, so its output is random and has no exact value to prove"}
输入：各项$f_1, \dots, f_n$，起始点$x_0$，步长$\alpha_k$，批量大小$b$，步数$K$，以及有放回或无放回的选择。
1. 设 $x = x_0$
2. 对$k = 0, 1, \dots, K - 1$：
3. | 抽取一个小批量 $i_1, \dots, i_b$
4. | 置$g = \frac1b \sum_{l=1}^b \nabla f_{i_l}(x)$
5. | 置$x = x - \alpha_k g$
6. 返回 $x$
:::

函数`Minibatch`在`examples/C4/stochastic/`中通过随机洗牌的前$b$步，实现不放回地抽取索引。

::: proposition prop:sgd-minibatch-variance (小批量的方差) {lean="none: the variance formulas need sums over all mini batches with and without replacement, which are long to prove in Lean"}
两种情况下，小批量梯度@eq:sgd-minibatch都满足$\mathbb{E}\, g = \nabla f(x)$。有放回时，
$$ \mathbb{E} \lVert g - \nabla f(x) \rVert^2 = \frac{\sigma^2(x)}{b} , $$ {#eq:sgd-minibatch-variance}
且不放回，对于 $b \le n$，
$$ \mathbb{E} \lVert g - \nabla f(x) \rVert^2 = \frac{\sigma^2(x)}{b} \cdot \frac{n - b}{n - 1} . $$ {#eq:sgd-minibatch-without}
:::

::: proof
在两种情况下，每个下标$i_l$都服从均匀分布，因此@eq:sgd-minibatch中的每一项由@prop:sgd-unbiased可知期望值为$\frac1b \nabla f(x)$，由线性性得$\mathbb{E}\, g = \nabla f(x)$。令$z_l = \nabla f_{i_l}(x) - \nabla f(x)$，于是$g - \nabla f(x) = \frac1b \sum_l z_l$，且
$$ \Big\lVert \sum_{l=1}^b z_l \Big\rVert^2 = \sum_{l=1}^b \lVert z_l \rVert^2 + \sum_{l \ne m} \langle z_l, z_m \rangle . $$
每一个$\mathbb{E} \lVert z_l \rVert^2$都是$\sigma^2(x)$。有放回地抽取时，$z_l$和$z_m$相互独立，具有均值$0$，因此每个交叉项的均值为$0$，由@thm:rvr-independent应用于每一项。这得到$b \sigma^2(x)/b^2$。无放回地抽取时，配对$(i_l, i_m)$在$n(n-1)$个不同的索引对上均匀分布。记$w_i = \nabla f_i(x) - \nabla f(x)$，于是$\sum_i w_i = 0$。然后
$$ \mathbb{E} \langle z_l, z_m \rangle = \frac{1}{n(n-1)} \sum_{i \ne j} \langle w_i, w_j \rangle = \frac{1}{n(n-1)} \Big( \Big\lVert \sum_i w_i \Big\rVert^2 - \sum_i \lVert w_i \rVert^2 \Big) = -\frac{\sigma^2(x)}{n - 1} . $$
共有$b(b-1)$个交叉项，所以$\mathbb{E} \lVert g - \nabla f(x) \rVert^2 = \frac{\sigma^2(x)}{b} \big( 1 - \frac{b - 1}{n - 1} \big)$，即@eq:sgd-minibatch-without。
:::

大小为$b$的小批量把方差除以$b$，代价是计算$b$项函数的梯度。这两种效应在噪声阶段相互抵消：$b$个梯度的一个小批量步骤且步长为$\alpha$，效果大致与$b$个各用一个梯度的步骤且步长为$\alpha/b$差不多。无放回抽样时方差略小，当$0$时方差为$b = n$，这里$g = \nabla f(x)$。

小批量带来的好处在别处。一个批次的$b$个梯度可以并行计算，因此在有$b$个处理器的机器上，一步大约只需计算一个梯度的时间。而且梯度噪声更小，就可以取更长的步长；当$b = n$时，步长可达到梯度下降的步长。

在均值示例中，这种权衡是精确的。把计算量固定为一次遍历，即$n$个项的梯度，用大小为$b$的批次走$n/b$步，步长为$\alpha$。噪声的方差为$\sigma^2/b$，因此把$\sigma^2/b$和$k = n/b$代入@eq:sgd-mean-floor得到误差
$$ \mathbb{E}(x - \bar a)^2 = q e_0 + \frac{\alpha \sigma^2}{b (2 - \alpha)} (1 - q) , \qquad q = (1 - \alpha)^{2n/b} . $$ {#eq:sgd-batch-tradeoff}
第一项来自起点，随$b$增大而增大，因为步数变少了。第二项来自噪声，大致按$1/b$下降。@fig:sgd-minibatch画出了误差随批量大小变化的曲线，其中@fig:sgd-mean取自$\alpha = 0.1$。

::: figure fig:sgd-minibatch {fig=c4-sgd-minibatch width=1}
对$1000$个数的均值运行一遍小批量SGD后的误差@eq:sgd-batch-tradeoff，步长$0.1$取自$x_0 = 3$，横轴为批量大小$b$，取值范围是$1000$的因数，两轴均为对数刻度。虚线分别是来自起点的部分和来自噪声的部分，圆圈是$1000$次运行的平均值，批量大小分别为$b = 1, 5, 20, 50, 200$。误差为$0.0173$（当$b = 1$时）和$7.47$（当$b = 1000$时），在$b = 20$时最小，为$0.00111$。
:::

无放回抽取的批次把$b = 20$时的最佳误差变为$0.00109$，因为$(n - b)/(n - 1) = 0.98$。

实际中，常常在每遍（称为一个轮次，epoch）开始时打乱下标，再按顺序使用。这通常比独立抽取效果更好，但一个轮次内的各步就不再相互独立，分析也更难。

## 迭代值的平均

在最小二乘问题上，常数步长的SGD平均而言是正确的。梯度$\nabla f(x) = H(x - x^*)$中$H = A^{\mathsf T} A/n$，它关于$x$是线性的，因此由@eq:sgd-last-index得
$$ \mathbb{E} x_{k+1} - x^* = (I - \alpha H)(\mathbb{E} x_k - x^*) , $$
并且当$0 < \alpha < 2/L$时$\mathbb{E} x_k \to x^*$。迭代值在$x^*$周围随机游走，没有偏差。对迭代值按时间取平均，可以抵消其中大部分运动。

::: definition def:sgd-average (迭代值平均)
**迭代平均**不返回SGD最后的迭代值$x_k$，而返回平均值
$$ \bar x_k = \frac1k \sum_{j=1}^k x_j , \qquad \text{computed as} \quad \bar x_k = \bar x_{k-1} + \frac1k (x_k - \bar x_{k-1}) . $$ {#eq:sgd-average}
:::

::: lean def:sgd-average
:::

::: algorithm alg:sgd-average (带迭代平均的SGD) {lean="none: the routine draws random indices, so its output is random and has no exact value to prove"}
输入：同@alg:sgd-basic。
1. 令$x = x_0$，$\bar x = 0$
2. 对$k = 1, \dots, K$：
3. | 从$\{1, \dots, n\}$中均匀抽取$i$
4. | 令$x = x - \alpha_{k-1} \nabla f_i(x)$，$\bar x = \bar x + \frac1k (x - \bar x)$
5. 返回$\bar x$
:::

求平均每步只需更新一个向量，不会改变运行过程。函数`Average`位于`examples/C4/stochastic/`中，它同时返回$x_K$和$\bar x_K$。

@fig:sgd-averaging比较了常数步长$0.1$下，求解@fig:sgd-opening的最小二乘问题时最后迭代值与平均值的表现。平均值从$k = 10^4$到$k = 10^5$缩小为原来的1/$26$。起初平均值更差，因为它还保有早期远离$x^*$的迭代值，这部分按$1/k^2$衰减。

::: figure fig:sgd-averaging {fig=c4-sgd-averaging width=1}
对@fig:sgd-opening的最小二乘问题，以常数步长$0.1$运行SGD，画出$100$次运行的平均间隙随$k$的变化，两轴均为对数刻度。两条曲线分别是最后迭代值$x_k$和平均值$\bar x_k$（由@eq:sgd-average给出）。最后迭代值稳定在$2 \cdot 10^{-3}$附近，当$k = 10^5$时为$2.13 \cdot 10^{-3}$。平均值在$k = 10^3$、$10^4$、$10^5$时分别为$9.97 \cdot 10^{-3}$、$1.49 \cdot 10^{-4}$、$5.75 \cdot 10^{-6}$。它在$k = 10^3$和$k = 10^4$之间越过最后迭代值。
:::

对于比$1/k$下降得更慢的步长，平均法在确切意义下是最优的。Polyak和Juditsky在光滑性条件下证明了这一点，适用于形如$\alpha_k = c k^{-\gamma}$的步长，其中$\frac12 < \gamma < 1$[@polyak1992]。此时$\sqrt{k} (\bar x_k - x^*)$依分布趋于正态分布，协方差为$H^{-1} S H^{-1}$。这里$H = \nabla^2 f(x^*)$，$S$是$x^*$处随机梯度的协方差。任何使用$k$个样本的估计，渐近协方差都不会更小；而该方法不用知道$H$，也不用知道$\mu$，就能达到这一界。

实际中，常数步长常常一直用到间隙不再下降、停在某个下限为止，然后除以一个因子，例如$2$或$10$。每一阶段都把下限除以该因子。

::: check chk:sgd-minibatch
设$\sigma^2(x) = 2$，$n = 5$。计算$b = 2$时有放回和无放回的小批量梯度方差，以及$b = 5$时无放回的小批量梯度方差。在@eq:sgd-batch-tradeoff中，当$n = 1000$、$\alpha = 0.1$、$b = 1000$时，计算$q$，并解释为什么误差接近$0.81 e_0$。
:::
