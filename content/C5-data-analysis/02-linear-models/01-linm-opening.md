---
title: 燃料与重量
---

J. R. Quinlan 用一张包含 1970 至 1982 年款 398 辆汽车的表，来比较预测燃油经济性的方法@quinlan1993。第 1 章将其加载为 Auto MPG。有 6 辆车缺少马力数据，因此我们始终使用其余 392 辆数据完整的汽车。

响应$y$是燃油经济性，单位为每加仑英里数，简称 mpg。汽车行驶固定距离所消耗的燃料与$1/y$成正比，而@sec:linm-diagnostics讨论哪种尺度更适合线性模型。

## 直线

@fig:linm-opening显示了燃油经济性随重量的变化。重型汽车每加仑行驶的英里数更少，样本相关系数为$-0.832$。记$x_i$为第$i$辆车的重量，单位为 1000 磅。S22 的最小二乘直线是直线$b_0 + b_1 x$，它使各点到直线的竖直距离平方和最小。对这些汽车，该直线为
$$ \hat y = 46.217 - 7.647\, x . $$ {#eq:linm-line}
因此，每增加 1000 磅，平均每加仑少行驶 7.6 英里；重 3000 磅的汽车由该直线得 23.27 英里/加仑。残差平方和为$\mathrm{RSS} = 7321.2$。相对于总平方和$\sum_i (y_i - \bar y)^2 = 23819.0$，该直线解释了变异的比例
$$ R^2 = 1 - \frac{\mathrm{RSS}}{\sum_i (y_i - \bar y)^2} = 0.693 $$
即相关系数的平方。

## 回顾线性模型

P2 第 10 章把这个直线放进了统一的框架。线性回归模型说
$$ y = X \beta + \varepsilon , $$ {#eq:linm-model}
其中$y \in \mathbb{R}^n$存放响应值，设计矩阵$X \in \mathbb{R}^{n \times p}$存放自变量，$\beta \in \mathbb{R}^p$是未知参数，误差$\varepsilon$的均值为 0（@def:ols-design-matrix）。对于这条直线，$X = [\mathbf{1} \ x]$，$p = 2$。当$X$的秩为$p$时，最小二乘估计量是
$$ \hat\beta = (X^{\mathsf T} X)^{-1} X^{\mathsf T} y , $$
它是正规方程$X^{\mathsf T} X \hat\beta = X^{\mathsf T} y$（@thm:normal-equations，@thm:ols-estimator-formula）的唯一解。

拟合值为 $\hat y = X \hat\beta = H y$，帽子矩阵为 $H = X (X^{\mathsf T} X)^{-1} X^{\mathsf T}$。P2 证明了 $H$ 是对称且幂等的，其迹为 $p$，因此它是到 $X$ 的列空间上的正交投影（@prop:ols-hat-properties）。残差 $r = y - \hat y = (I - H) y$ 位于列空间的正交补中，所以 $X^{\mathsf T} r = 0$。当 $X$ 包含一列全为 1 的列时，残差之和为 0。@exr:linm-lean 在 Lean 中证明了关于正交补的结论。

@eq:linm-model中并未要求$X$的列是原始测量值。一列可以是数据的任意固定函数，例如幂函数、对数、指示变量或两列的乘积。模型在$\beta$中仍保持线性，P2的理论依然适用。

## 两个预测变量

马力也能预测燃油经济性。它的回归线是$\hat y = 39.936 - 0.1578\, \text{hp}$，其中$R^2 = 0.606$，比重量的回归线更弱。使用两个预测变量，并将重量以千磅为单位，
$$ \hat y = 45.640 - 5.794\, \text{weight} - 0.0473\, \text{hp} , \qquad \mathrm{RSS} = 6993.8 , \quad R^2 = 0.706 . $$ {#eq:linm-two}
当马力进入模型时，重量的系数从$-7.65$变为$-5.79$，因为重型汽车有更大的发动机。在@eq:linm-two中，它比较的是马力相同的汽车。

## 回归线漏掉了什么

- 必须可靠地计算拟合，而正规方程会把条件数平方（@sec:linm-computing）。
- 数据云是弯曲的，曲线可以用一组基函数上的线性模型表示（@sec:linm-basis）。
- 这些汽车来自三个地区，各地区的回归线可以不同（@sec:linm-categorical）。
- 残差呈现出某种模式，且其离散程度随燃油经济性的增大而增大（@sec:linm-diagnostics）。
- 一个异常值就可能让最小二乘拟合发生任意大的偏移（@sec:linm-robust）。
- 买家可能关心某一重量下最差的车型，而不是平均车型（@sec:linm-quantile）。

::: check chk:linm-opening
1. @eq:linm-line 给出的 4000 磅汽车的燃油经济性是多少？
2. 为什么带截距的模型的残差之和为 0？
3. 为什么当马力进入模型时，重量的系数会发生变化？
:::
