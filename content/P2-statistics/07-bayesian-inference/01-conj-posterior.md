---
title: 参数的贝叶斯法则
---

在前几章中，参数$\theta$是一个固定的未知数，只有数据是随机的。贝叶斯推断也给出了$\theta$的分布。这个分布描述了我们对$\theta$的认识，而数据会改变它。

::: definition def:conj-prior (之前)
设$\{f(x \mid \theta) : \theta \in \Theta\}$为含有质量函数或密度函数的模型。**先验分布**是$\Theta$上的概率分布，其质量函数或密度函数为$\pi(\theta)$。先验分布与模型一起给出$(\theta, X)$的联合分布，其密度为$\pi(\theta) f(x \mid \theta)$。
:::

::: lean def:conj-prior
:::

我们用 $f(x \mid \theta)$ 代替 $f(x; \theta)$，因为现在的模型是 $X$ 关于 $\theta$ 的条件密度。对于一个样本 $x = (x_1, \dots, x_n)$，$f(x \mid \theta) = \prod_i f(x_i \mid \theta)$ 是 @def:mle-likelihood 的似然 $L_n(\theta)$。$X$ 的边缘分布具有密度
$$ m(x) = \int_\Theta \pi(\theta) f(x \mid \theta) \, d\theta , $$ {#eq:conj-marginal}
当$\Theta$是可数时，用和代替积分。

::: definition def:conj-posterior (后验)
**后验分布**是$\theta$在$X = x$条件下的条件分布。当$m(x) > 0$时，其密度为
$$ \pi(\theta \mid x) = \frac{\pi(\theta) f(x \mid \theta)}{m(x)} . $$ {#eq:conj-posterior}
:::

::: lean def:conj-posterior
:::

对于有限的$\Theta$，@eq:conj-posterior是贝叶斯法则（@thm:bayes），其中事件$\{\theta = \theta_j\}$是原因，事件$\{X = x\}$是结果。对于密度，它就是@def:conditional-density中条件密度的定义。分母$m(x)$不依赖于$\theta$。所以我们通常写作
$$ \pi(\theta \mid x) \propto \pi(\theta) \, L(\theta) : $$ {#eq:conj-proportional}
后验分布与先验分布乘以似然函数成正比。要求后验分布，先相乘，再除以积分。似然函数中不含$\theta$的因子可以约去。因此，两个成比例的似然函数给出相同的后验分布。

::: example ex:conj-grid (网格上的后验分布)
Minh 的 20 粒种子中有 14 粒发芽。假设 $p$只能取 11 个值 $0, 0.1, \dots, 1$，每个值的先验概率为 $\frac{1}{11}$。似然为 $\binom{20}{14} p^{14}(1-p)^6$，二项式系数可约去。后验分布为 $\frac{p^{14}(1-p)^6}{\sum_j p_j^{14}(1-p_j)^6}$：

| $p$ | 0.3 | 0.4 | 0.5 | 0.6 | 0.7 | 0.8 | 0.9 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| $\pi(p \mid x)$ | 0.0005 | 0.0102 | 0.0776 | 0.2613 | 0.4026 | 0.2292 | 0.0186 |

其余四个值的后验概率均低于$10^{-4}$，而$p = 0$和$p = 1$的概率为0。$p \ge 0.6$的后验概率为$0.912$。@fig:conj-grid显示了条形图。
:::

::: figure fig:conj-grid {fig=p2-conj-grid width=0.8}
在20粒种子中有14粒发芽后，网格上的后验分布$p = 0, 0.1, \dots, 1$基于网格上的均匀先验（浅色条形，高度为$\frac{1}{11}$）。后验分布（深色条形）的众数在0.7。曲线是在整个$[0, 1]$上取均匀先验得到的后验密度$\operatorname{Beta}(15, 7)$，并按网格步长0.1进行了缩放。
:::

网格适用于一个或两个参数。使用细密网格可近似任何后验分布，且无需公式。但其成本随维度增长呈指数级上升，因此对于多个参数，后续章节采用蒙特卡洛方法。本章旨在寻找使积分$m(x)$显式化的先验。

这类问题的第一个例子出自托马斯·贝叶斯的一篇论文，理查德·普莱斯在贝叶斯去世后将此文提交给皇家学会（@bayes1763）。把球随机投向平整的桌面，球沿一边的位置服从均匀分布。然后再投掷第二个球$n$次，统计它落在第一个球左侧的次数。贝叶斯求出了第一个球的位置落在两个给定界限之间的概率。这一实验装置使他的均匀先验成为实验事实，而非假设。拉普拉斯于1774年在不知道贝叶斯工作的情况下也得到了类似结果，他把均匀先验当作一条原则（@laplace1774；@stigler1986，第3章）。

::: pitfall pit:conj-zero-prior (先验为0，就无法改变)
若$\pi(\theta_0) = 0$，则由@eq:conj-proportional可知，对所有数据都有$\pi(\theta_0 \mid x) = 0$。任何证据都无法改变被先验排除的值。在@ex:conj-grid中，值$p = 0.73$的概率为零。对每一个你不知道是不可能的取值，都要赋予正的先验概率。
:::

::: check chk:conj-posterior
1. 在@ex:conj-grid中，为何可以去掉因子$\binom{20}{14}$？
2. 一种疾病检测的敏感度为0.9，假阳性率为0.05，患病率为0.01。把状态$\theta \in \{0, 1\}$作为参数。求检测结果为阳性后患病的后验概率。
:::
