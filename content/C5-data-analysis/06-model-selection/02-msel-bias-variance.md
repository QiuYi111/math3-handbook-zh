---
title: 偏差与方差
---

在固定点上，测试误差分为三部分：无法通过任何拟合去除的噪声、拟合的平方偏差及其方差。本节证明这一分解，并在模拟数据上计算各部分，其中我们已知真实值。

## 某点处的分解

设 $Y = f(x) + \varepsilon$，其中 $f$为真实回归函数，噪声 $\varepsilon$的均值为 0，方差为 $\sigma^2$。在固定点 $x_0$处的拟合值 $\hat f(x_0)$是随机的，因为训练数据是随机的。

::: theorem thm:msel-bias-variance (偏差-方差分解)
设$Y^0 = f(x_0) + \varepsilon^0$是$x_0$处的新响应，其中$\varepsilon^0$的均值为0，方差为$\sigma^2$，且与训练数据独立；再设$E \hat f(x_0)^2 < \infty$。则
$$ E\big(Y^0 - \hat f(x_0)\big)^2 = \sigma^2 + \big(f(x_0) - E \hat f(x_0)\big)^2 + \operatorname{Var} \hat f(x_0) . $$ {#eq:msel-bias-variance}
:::

::: proof
记$c = \hat f(x_0)$，$m = f(x_0)$。对所有实数，
$$ (y - c)^2 = (y - m)^2 + 2(y - m)(m - c) + (m - c)^2 . $$
由$y = Y^0$得$y - m = \varepsilon^0$。$(y - m)^2$的均值为$\sigma^2$。因子$m - c$仅依赖于训练数据，因此与$\varepsilon^0$无关，中间项的均值为$2\,E\varepsilon^0\,E(m - c) = 0$。最后一项的均值是$c$作为$m$估计量的均方误差。由@thm:pest-bias-variance可知，其为$\operatorname{Var} c + (m - E c)^2$。
:::

::: lean thm:msel-bias-variance
:::

三个项的行为不同。噪声 $\sigma^2$不依赖于拟合。平方偏差 $\big(f(x_0) - E\hat f(x_0)\big)^2$衡量平均拟合与真实值的距离，通常随模型增大而减小。方差衡量拟合从一个训练集到另一个训练集的变动程度，通常随模型增大而增大。**偏差-方差分解** @eq:msel-bias-variance对点$x_0$取平均后表明，期望测试误差在最后两项之和最小时最小。

## 线性平滑器

许多拟合关于响应是线性的。设设计$x_1, \dots, x_n$固定，并设$y_i = f(x_i) + \varepsilon_i$，噪声相互独立。若存在只依赖于设计及$x_0$、但不依赖于$y$的向量$s(x_0)$，使$\hat f(x_0) = s(x_0)^{\mathsf T} y$成立，则称这个拟合为线性平滑器。那么，记$\mathbf f = (f(x_1), \dots, f(x_n))$，
$$ E \hat f(x_0) = s(x_0)^{\mathsf T} \mathbf f , \qquad \operatorname{Var} \hat f(x_0) = \sigma^2 \lVert s(x_0) \rVert^2 . $$ {#eq:msel-smoother-bv}
基上的最小二乘是一种线性平滑器。若$X$的行是$b(x_i)^{\mathsf T}$且秩为$p$，则$s(x_0)^{\mathsf T} = b(x_0)^{\mathsf T} (X^{\mathsf T} X)^{-1} X^{\mathsf T}$。岭回归把$X^{\mathsf T} X$换成$X^{\mathsf T} X + \lambda I$。因此@eq:msel-smoother-bv以闭式给出两项，无需模拟。

## 带有已知真实值的模拟数据

取$f(x) = e^x \cos 4x$和$\sigma = 0.5$。50个设计点为$x_i = 2u_i - 1$，其中$u_1, \dots, u_{50}$是种子为2的SplitMix64产生的均匀数。我们在$[-1, 1]$的201个等间距点上对平方偏差和方差求平均值。@fig:msel-bias-variance展示了次数从0到12的多项式的结果。

::: figure fig:msel-bias-variance {fig=c5-msel-bias-variance width=1}
带有$f(x) = e^x \cos 4x$和$\sigma = 0.5$的模拟数据，50个点由种子2生成。左图：一个模拟响应（种子3）、真实值（虚线）和5次拟合。右图：0到12次的平方偏差、方差及其和，在$[-1, 1]$的201个点上取平均，用对数刻度表示。其和在5次时最小。
:::

0次时，平方偏差为1.02，方差为0.005。5次时，平方偏差为0.0019，方差为0.038，二者之和0.040最小。12次时，方差为0.399。在50个设计点上，$d$次的平均方差恰好为$\sigma^2 (d + 1)/50$，如下方检验题的第二个问题所示。对于$d \ge 1$，网格给出的值更大，因为它到达了$[-1, 1]$的两端，在那里点很稀疏，多项式会剧烈摆动。

对幂$1, x, \dots, x^{12}$做岭回归，常数项不加惩罚，以连续的权重做同样的权衡。在$\lambda = 0$处是12次拟合。在$\lambda = 10^{k/4}$上对$k = -40, \dots, 12$，和在$\lambda = 0.01$处最小，平方偏差为0.0053，方差为0.051，和为0.057。在$\lambda = 1$处，平方偏差为0.17，方差为0.022。

## 最近邻

使用 $k \le n$ 的 k-近邻回归在 $x_0$ 处预测与 $x_0$ 最近的 $k$ 个设计点处响应的均值。把这些点的集合记为 $N_k(x_0)$，并列时按行的顺序处理。大小 $k$ 起“次数”的作用，但次序相反：小的 $k$ 给出灵活的拟合。

::: proposition prop:msel-knn-bias-variance (最近邻的偏差与方差)
对于固定设计和方差为$\sigma^2$的独立噪声，在$x_0$处的 k-近邻拟合有
$$ E\hat f(x_0) - f(x_0) = \frac{1}{k} \sum_{j \in N_k(x_0)} f(x_j) - f(x_0) , \qquad \operatorname{Var} \hat f(x_0) = \frac{\sigma^2}{k} . $$
:::

::: proof
集合$N_k(x_0)$只取决于设计，因此该拟合是线性平滑器：当$j \in N_k(x_0)$时$s_j(x_0) = 1/k$，其他情况下$s_j(x_0) = 0$。然后@eq:msel-smoother-bv给出均值，方差为$\sigma^2 \cdot k \cdot (1/k)^2 = \sigma^2/k$。
:::

::: lean prop:msel-knn-bias-variance
:::

无论真实情况如何，$1/k$越大，方差越小。只要$k$个近邻都靠近$x_0$，偏差就较小；当它们到达曲线中$f$发生变化的区域时，偏差就会增大。@fig:msel-knn展示了模拟数据上的这两项。

::: figure fig:msel-knn {fig=c5-msel-knn width=0.85}
平方偏差、方差$0.25/k$及其和，在@fig:msel-bias-variance的模拟数据上，针对$[-1, 1]$的201个点，随着$k$从1到50变化。总和在$k = 9$处最小，为0.049。
:::

在$k = 1$处，总和为0.26，几乎包含全部方差。在$k = 9$处，总和为0.049，略高于五阶的0.040。在$k = 50$处，每个预测都是所有响应值的均值，对应零阶拟合，平方偏差为1.02。

::: check chk:msel-bias-variance
1. 一个拟合忽略数据且始终预测为 0 的模型，在$x_0$处的偏差和方差是什么？
2. 利用固定设计的$p$列进行最小二乘法具有$\sum_i \lVert s(x_i) \rVert^2 = p$。设计点上的平均方差是多少？
3. 为什么k近邻法在$k = n$处的拟合与零次多项式一致？
:::
