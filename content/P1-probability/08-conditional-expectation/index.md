---
title: 条件分布与条件期望
---

掷一枚公平的骰子，然后按骰子显示的点数抛一枚公平硬币。设$N$为骰子的点数，$H$为正面出现的次数。平均能得到多少个正面？你可以先求出分布$\mathbb{P}(H = h) = \frac16 \sum_{n=1}^{6} \binom{n}{h} 2^{-n}$，再计算$\sum_h h \, \mathbb{P}(H = h)$：这需要写一整页的分数。

有一种更短的方法。假设你已经知道骰子的结果。如果骰子显示$n$，那么你抛$n$次，正面的平均个数为$\frac{n}{2}$。因此，在骰子显示1的游戏组中平均为$\frac12$，在骰子显示2的游戏组中平均为1，依此类推，直到3。每组的权重都是$\frac16$，所以所有游戏的平均值是各组平均值的平均：
$$ \mathbb{E}[H] = \frac16 \Big( \frac12 + 1 + \frac32 + 2 + \frac52 + 3 \Big) = \frac{21}{12} = \frac74 . $$
@fig:ce-tower展示了两个步骤。首先我们对每组内的数据求平均值，然后对各组平均值求平均。

::: figure fig:ce-tower {fig=p1-tower width=1}
两步求平均。（a）对于骰子的每个面$n$，在$n$次抛掷中出现正面的次数分布，其均值$\frac{n}{2}$用三角形标出。（b）六个组的均值，每个均值带有权重$\frac16$。它们的均值是$\frac74$，即正面的平均出现次数。
:::

组均值$\frac{n}{2}$是在给定$N = n$条件下$H$的条件期望。它是$n$的函数。当我们用随机变量$N$代替$n$时，就得到随机变量$\frac{N}{2}$，即给定$N$条件下$H$的条件期望。上面的计算说明，这个随机变量的均值等于$H$的均值。这就是塔法则，也是本章最常用的工具。

第1节和第2节定义了在给定$X = x$条件下$Y$的分布，分别针对离散的$X$和具有密度的随机变量对。第3节把$\mathbb{E}[Y \mid X = x]$转化为随机变量$\mathbb{E}[Y \mid X]$，并证明塔法则。第4节把方差分解为组内的离散程度和组间的离散程度。第5节说明，$\mathbb{E}[Y \mid X]$是从$X$预测$Y$的最佳预测，即正交投影。第6节给出一般定义，并解释为什么以概率为0的事件为条件需要谨慎。第7节把以上内容应用于项数随机的和，例如上面的$H$。

## 目标

学完本章后，你可以：

- 由表格计算条件概率质量函数，由联合密度计算条件密度，并在全概率公式和贝叶斯法则中应用它们。
- 计算$\mathbb{E}[Y \mid X = x]$作为$x$的函数，并解释为什么$\mathbb{E}[Y \mid X]$是随机变量；
- 证明并使用塔法则$\mathbb{E}[\mathbb{E}[Y \mid X]] = \mathbb{E}[Y]$，并通过以第一步为条件来解决问题；
- 用条件方差公式$\operatorname{Var}(Y) = \mathbb{E}[\operatorname{Var}(Y \mid X)] + \operatorname{Var}(\mathbb{E}[Y \mid X])$分解方差；
- 解释为什么$\mathbb{E}[Y \mid X]$是$Y$的均方最佳预测，并将其画成投影；
- 给出条件期望的一般定义，并解释博雷尔和柯尔莫哥洛夫悖论。
- 利用Wald恒等式计算项数随机的和的均值与方差。

## 预备知识

第二章：需要条件概率、全概率公式和贝叶斯法则（@def:conditional-probability、@thm:total-probability、@thm:bayes）。第三、四章：需要概率质量函数、密度、期望、无意识统计学家定律和方差（@def:pmf、@def:density、@def:expectation-discrete、@def:expectation-density、@thm:lotus、@def:variance）。例题用到第五章的泊松分布，以及第六章的指数分布和正态分布（@def:poisson、@def:exponential-law、@def:normal-law）。第七章：需要联合概率质量函数和联合密度、边缘分布、随机变量的独立性、协方差和二元正态分布（@def:joint-density、@def:marginal、@def:independent-random-variables、@def:covariance、@def:bivariate-normal）。第5节用到A1第10章的内积和正交投影（@def:inner-product-space、@def:orthogonal-projection、@thm:best-approximation），但文中会解释所需内容。
