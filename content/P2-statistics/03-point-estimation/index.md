---
title: 点估计：偏倚、方差与一致性
---

兰兰掷一枚弯曲的硬币10次，得到3个正面。她对出现正面的概率的最佳猜测是$p$。分数$\frac{3}{10}$是第一个答案。拉普拉斯法则加上一个正面和一个反面，得到$\frac{4}{12}$。另一个法则给出$\frac{3 + \sqrt{10}/2}{10 + \sqrt{10}} \approx 0.348$。每个法则都是数据的函数，每个法则都会出错，因为数据是随机的。@fig:pest-opening显示每个法则的均方误差随真实$p$变化的曲线。当$p$接近0或1时，分数表现最好。当$p$接近$\frac12$时，第三个法则表现最好。没有一个法则对所有$p$都最优。

::: figure fig:pest-opening {fig=p2-pest-opening width=1}
在$n = 10$次投掷中得到$X$个正面时，三个对$p$的估计量的均方误差随真实值$p$变化的曲线。纵轴显示误差的100倍。曲线相交：每个估计量在某些$p$值下是最优的。
:::

本章把“估计量有多好”这个问题说清楚。它从统计模型开始：一族分布，参数的每个值对应其中一个。估计量是数据的函数，我们用它来猜参数。它的均方误差等于偏差的平方加上方差。一致估计量在样本量增大时趋近于真实值，矩法在许多模型中都能给出这样的估计量。

本章后半部分讨论数据的哪些部分重要。充分统计量保留了关于参数的全部信息，因子分解定理能找出这样的统计量。拉奥-布莱克韦尔定理通过以充分统计量为条件来改进估计量，莱曼-谢菲定理则说明什么时候结果是方差最小的无偏估计量。

## 目标

学完本章后，你可以：

- 为抽样方案写出统计模型，并判断它是否可识别；
- 计算估计量的偏差、方差和均方误差，并把$S^2$与分母为$n$的方差进行比较；
- 利用均方误差或大数定律证明估计量是一致的；
- 用矩法求估计量，并证明它们是一致的。
- 利用因子分解定理找出一个充分统计量，并将模型写成指数族形式；
- 用拉奥-布莱克韦尔定理改进无偏估计量，并用完备充分统计量求最小方差无偏估计量；
- 用 Go 语言通过模拟估计估计量的偏差、方差和均方误差。

## 先决条件

从P1第4章，你需要期望和方差（@thm:linearity-expectation、@prop:variance-formula）、切比雪夫不等式（@thm:chebyshev-inequality）和詹森不等式（@thm:jensen）。从P1第5章和第6章，你需要经典分布律（@def:bernoulli、@def:poisson、@def:hypergeometric、@def:normal-law、@def:exponential-law、@def:uniform-law、@def:gamma-law、@thm:gamma-mean-variance）。从P1第7章，你需要独立性和和的方差（@def:independent-random-variables、@thm:variance-of-sum）。从P1第8章，你需要条件期望、塔法则和条件方差公式（@def:conditional-expectation、@thm:tower-rule、@thm:total-variance）。从P1第9章至第11章，你需要矩生成函数（@thm:mgf-moments）、大数定律（@thm:weak-law、@thm:strong-law）和伯利-埃辛界（@prop:berry-esseen）。从第1章，你需要独立同分布样本和样本方差$S^2$（@def:desc-iid-sample、@def:desc-sample-variance）；从第2章，你需要统计量及其抽样分布的概念。
