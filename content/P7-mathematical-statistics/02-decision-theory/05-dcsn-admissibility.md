---
title: 可容许规则
---

对于像正态数据均值这样的广义贝叶斯规则，科林·布莱思（Colin Blyth）提出了一种方法，将这类规则与一系列贝叶斯规则进行比较 [@blyth1951]。

## 布莱思的方法

我们也将@eq:dcsn-bayes-risk用于$\pi(\Theta) \ne 1$不成立的有限测度$\pi$。如果把$\pi$乘以$c > 0$，则$r(\pi, \delta)$和$r(\pi)$都乘以$c$，而贝叶斯规则保持不变。

::: theorem thm:dcsn-blyth (布莱思的方法) {lean="none: Mathlib has no admissible rules"}
假设每个具有有限风险函数的规则都具有连续的风险函数。设$\delta$为一个具有有限风险函数的规则，设$\pi_1, \pi_2, \ldots$为定义在$\Theta$上的有限测度，且具有以下性质。

1. 对每个$j$，有$r(\pi_j, \delta) < \infty$。
2. 对$\Theta$的每个非空开子集$U$，都存在$c > 0$和$j_0$，使得对所有$j \ge j_0$有$\pi_j(U) \ge c$。
3. 当$j \to \infty$时，$r(\pi_j, \delta) - r(\pi_j) \to 0$。

则$\delta$是可容许的。
:::

::: proof
假设$\delta'$比$\delta$好，则$\delta'$也有有限的风险函数，且两个风险函数都是连续的。如同@prop:dcsn-bayes-admissible的证明，存在$\varepsilon > 0$和非空开集$U$，使得对$\theta \in U$有$R(\theta, \delta') \le R(\theta, \delta) - \varepsilon$。在其他地方$R(\theta, \delta') \le R(\theta, \delta)$。关于$\pi_j$积分。当$j \ge j_0$时，
$$ r(\pi_j, \delta) - r(\pi_j) \ge r(\pi_j, \delta) - r(\pi_j, \delta') \ge \varepsilon \, \pi_j(U) \ge \varepsilon c > 0 , $$
这与性质3矛盾。由性质1，这些差值是有意义的。
:::

这就是**布莱思的方法**。性质2说明，这些测度在$\Theta$的任何部分上都不会消失。

## 一维的均值

::: theorem thm:dcsn-mean-admissible (正态数据的均值是可容许的) {lean="none: Mathlib has no admissible rules"}
设$X_1, \ldots, X_n$是来自$N(\theta, \sigma^2)$的样本，其中$\theta \in \mathbb{R}$，且$\sigma^2 > 0$已知。对平方损失，$\bar X$是可容许的。
:::

::: proof
*归约。* 均值$\bar X$是充分统计量。由@prop:dcsn-sufficient-rules，只需将$\bar X$与仅使用$\bar X$的规则进行比较。改变长度单位后，$\bar X$变为方差为$1$的变量，所有风险都乘以同一个数。因此，设$X$服从分布$N(\theta, 1)$，设$\delta(X) = X$，其风险为$1$。

*有限风险函数是连续的。* 设一条规则对所有$\theta$都有有限的风险。其风险为
$$ R(\theta) = \int_{\mathbb{R}} h(\theta, x) \, \varphi_0(x - \theta) \, dx , \qquad h(\theta, x) = \int (a - \theta)^2 \, \delta'(x, da) . $$
固定数值$b < c$，设$\theta \in [b, c]$。对实数$x$，有$e^{\theta x} \le e^{bx} + e^{cx}$，所以存在仅依赖于$b$和$c$的常数$C$，满足$\varphi_0(x - \theta) \le C \, (\varphi_0(x - b) + \varphi_0(x - c))$。另外有$(a - \theta)^2 \le 2 (a - b)^2 + 2 (c - b)^2$，并且第一项中的$c$换成$b$时也成立。因此，被积函数至多为
$$ C \, \big( 2 h(b, x) + 2 (c - b)^2 \big) \varphi_0(x - b) + C \, \big( 2 h(c, x) + 2 (c - b)^2 \big) \varphi_0(x - c) , $$
它是可积的，因为$R(b)$和$R(c)$有限。对几乎每个$x$，函数$h(\cdot, x)$是$\theta$的多项式，因此被积函数对$\theta$连续。由控制收敛定理（@thm:mct-dominated），$R$在$[b, c]$上连续。

*测度。* 设$\pi_j = \sqrt j \cdot N(0, j)$，它是总质量为$\sqrt j$的测度。由@eq:dcsn-normal-bayes-risk取$d = n = \sigma = 1$和$\tau^2 = j$，先验$N(0, j)$的贝叶斯风险为$\frac{j}{1 + j}$。规则$X$在各处的风险都是$1$。所以
$$ r(\pi_j, \delta) - r(\pi_j) = \sqrt j \, \Big( 1 - \frac{j}{1 + j} \Big) = \frac{\sqrt j}{1 + j} \to 0 . $$ {#eq:dcsn-blyth-gap}
测度$\pi_j$的密度为$\sqrt j \cdot \frac{1}{\sqrt{2 \pi j}} \, e^{-\theta^2/(2j)} = \frac{1}{\sqrt{2\pi}} \, e^{-\theta^2/(2j)}$，其中$\pi$是圆周率。该密度随$j$增大。因此，对每个非空开集$U$和所有$j$，有$\pi_j(U) \ge \pi_1(U) > 0$。@thm:dcsn-blyth的所有条件都满足。
:::

$N(0, j)$的贝叶斯规则是$\frac{j}{1 + j} X$。它在$0$附近的风险比$X$小，在远离$0$的地方风险更大（@fig:dcsn-blyth）。

::: figure fig:dcsn-blyth {fig=p7-dcsn-blyth width=1.0 panels=2}
(a) $X$的风险，为$1$（粗线），以及当$j = 1$、$4$、$16$时，先验$N(0, j)$所对应贝叶斯规则的风险$(j^2 + \theta^2)/(1 + j)^2$。(b) 测度$j^{d/2} \cdot N(0, j \mathbf{1}_d)$的贝叶斯风险之差，对每个$j$，其在$0$处的密度均为$(2\pi)^{-d/2}$。在一维中，该差为$\sqrt j/(1 + j)$，趋于$0$。在二维中，该差为$2j/(1 + j)$，趋于$2$。
:::

## 二维，以及更多

对于$d = 2$，同样的测度不再适用。使在$0$处的密度保持不变的测度是$j \cdot N(0, j \mathbf{1}_2)$，贝叶斯风险之差为$j \cdot \frac{2}{1 + j} \to 2$。均值在$d = 2$时仍可容许。查尔斯·斯坦于1956年证明了这一点 [@stein1956a]。用布莱思方法证明，需要密度比正态分布下降得更慢的先验，@exr:dcsn-plane给出了完整证明。对于$d \ge 3$，无论选择什么先验都不行，因为该命题是错的。

::: pitfall pit:dcsn-admissible-good (可容许不等于好)
常数规则$3$是可容许的，但毫无用处。如果每条更好的规则都难以计算，不可容许的规则也可能是合理的选择。要在两条可容许规则之间做出选择，需要先验、最大风险，或像@sec:dcsn-equivariance中的对称性条件。
:::

::: check chk:dcsn-admissibility
1. 计算规则$\frac{j}{1 + j} X$对$N(\theta, 1)$的风险。对于哪些$\theta$，它比$1$小？
2. @thm:dcsn-blyth的哪个性质对概率测度$\pi_j = N(0, j)$不成立？哪个对$\pi_j = j \cdot N(0, j)$不成立？
3. 设$X$服从分布$N(\theta, 1)$，且$\Theta = [0, \infty)$。$X$对平方损失是否可容许？
:::
