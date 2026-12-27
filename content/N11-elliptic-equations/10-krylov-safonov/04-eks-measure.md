---
title: 正测度
---

从这里开始，设$b = 0$和$c = 0$成立。如果一个常数只依赖于$n$、$a_0$和$a_1$，就称为*通用常数*。矩阵$A$可测，并满足这些界，除此之外对它一无所知。我们记$Q_l(x_0)$为以$x_0$为中心、边长为$l$的闭立方体，其边与坐标轴平行，并记$Q_l = Q_l(0)$。

## 接下来三个部分的计划

设$u \ge 0$为一个解，且$u \le 1$在某一点成立。Harnack不等式说明$u$在附近任何一点都不大。我们分三步得到它。

1. 在立方体中，$u$在一个正测度集上至多为$M$（本节）。
2. 立方体中$u$大于$M^k$的部分按幂函数衰减（@sec:eks-covering）。
3. 如果$u$在某一点很大，那么它在附近一点会更大，然后又更大，从而不会有界（@sec:eks-harnack）。

第一步是唯一直接使用方程的一步，它通过@thm:eks-abp来使用方程。接下来的两步是移动立方体。

## 一道屏障

要把最大值原理应用于$u$，我们需要一个用来比较的函数。

::: lemma lem:eks-barrier (屏障)
存在函数$\varphi \in C^2(\mathbb{R}^n)$和通用常数$M \ge 2$、$C_\varphi$，使得

1. $\varphi \ge 2$在$Q_3$上，且$\varphi \le M$在$\mathbb{R}^n$上；
2. $\varphi \le 0$在球$B_{2 \sqrt n}$之外；
3. 对每个对称矩阵$A$，其特征值介于$a_0$和$a_1$之间，有$-A : D^2 \varphi \le C_\varphi \, \mathbf{1}_{Q_1}$。
:::

::: proof
一个$|x|$次幂。设$\alpha = n \, \frac{a_1}{a_0}$。对于$x \ne 0$，函数$|x|^{-\alpha}$的海森矩阵是$\alpha |x|^{-\alpha - 2} \big( (\alpha + 2) \frac{x \otimes x}{|x|^2} - I \big)$。所以
$$ A : D^2 |x|^{-\alpha} = \alpha \, |x|^{-\alpha - 2} \Big( (\alpha + 2) \frac{Ax \cdot x}{|x|^2} - \operatorname{tr} A \Big) \ge \alpha \, |x|^{-\alpha - 2} \big( (\alpha + 2) a_0 - n a_1 \big) > 0 . $$ {#eq:eks-power}
高阶导数胜出，因为一个正的二阶导数战胜了$n - 1$个负的二阶导数。

*修复于 $0$。* 设 $g(s) = s^{-\alpha/2}$ 对于 $s \ge \frac1{16}$，且对于 $0 \le s < \frac1{16}$，设 $g$ 为该函数在 $\frac1{16}$ 处的次数为 $2$ 的泰勒多项式。则 $g$ 属于类 $C^2$。它呈递减趋势，因为在区间 $[0, \frac1{16}]$ 上导数 $g'(s) = g'(\frac1{16}) + g''(\frac1{16}) (s - \frac1{16})$ 为负。设
$$ \varphi(x) = K \big( g(|x|^2) - (4n)^{-\alpha/2} \big) , \qquad K = \frac{2}{(9n/4)^{-\alpha/2} - (4n)^{-\alpha/2}} . $$ {#eq:eks-barrier}

三个命题（@fig:eks-barrier）。对于$x \in Q_3$，我们有$|x|^2 \le \frac{9n}{4}$，所以$\varphi(x) \ge 2$。对于$|x|^2 \ge 4n$，我们有$\varphi(x) \le 0$。设$M = \varphi(0)$为最大值。对于$|x| \ge \frac14$，命题3由@eq:eks-power推出。球$B_{1/4}$位于$Q_1$内，且在其中$-A : D^2 \varphi \le \sqrt n \, a_1 \sup_{B_{1/4}} |D^2 \varphi| = C_\varphi$。
:::

::: figure fig:eks-barrier {fig=n11-eks-barrier width=0.85}
平面中@eq:eks-barrier作为$|x|$的函数，在对数坐标下，对应$\frac{a_1}{a_0} = 1$（下曲线$0$）和$\frac{a_1}{a_0} = 2$（上曲线）。它在$|x| \ge \frac14$中表现为幂函数减去一个常数。在$Q_3$的角点处，其值为$2$，其中$|x| = \frac{3}{\sqrt2}$，且$0$对应$|x| = 2 \sqrt2$。在$0$处的高度为$985$，约为$91000$。
:::

## 测度估计

::: lemma lem:eks-measure (测度估计)
存在通用常数$\varepsilon_0 > 0$和$\mu \in (0, \frac12]$，使得当$M$取自@lem:eks-barrier时，以下结论成立。设$Q_{4 \sqrt n} \subset U$，且设$u \in W^{2,n}_{\mathrm{loc}}(U)$在$Q_{4 \sqrt n}$中满足$u \ge 0$。设$-A : D^2 u \ge f$在$Q_{4 \sqrt n}$中几乎处处满足$\lVert f_- \rVert_{L^n(Q_{4 \sqrt n})} \le \varepsilon_0$，并设$\min_{Q_3} u \le 1$。则
$$ |\{ x \in Q_1 : u(x) < M \}| \ge \mu . $$ {#eq:eks-measure}
:::

该陈述是**测度估计**。$W^{2,n}_{\mathrm{loc}}(U)$中的函数由@thm:esm-embedding可知连续，因此在$Q_3$上可取得最小值。

::: proof
设$B = B_{2 \sqrt n}$和$w = \varphi - u$。$B$的闭包在$Q_{4 \sqrt n}$中，且在$\partial B$上有$w \le 0$，因为$\varphi \le 0 \le u$。在$Q_3$中的一点$u \le 1$处，有$w \ge 2 - 1 = 1$，且$Q_3 \subset B$。在$B$中几乎处处成立。
$$ -A : D^2 w \le C_\varphi \, \mathbf{1}_{Q_1} + f_- . $$
我们把@thm:eks-abp应用于$w$在$B$中，以$m = 0$为条件。$B$的直径是$4 \sqrt n$。利用$C_* = \frac{4 \sqrt n}{a_0} C_n$和闵可夫斯基不等式
$$ 1 \le \max_{\bar B} w \le C_* \Big( C_\varphi \, |\{ w > 0 \} \cap Q_1|^{1/n} + \lVert f_- \rVert_{L^n(B)} \Big) . $$
令$\varepsilon_0 = \frac{1}{2 C_*}$。则最后一项至多贡献$\frac12$。当$w > 0$时，有$u < \varphi \le M$。所以$\frac12 \le C_* C_\varphi \, |\{ u < M \} \cap Q_1|^{1/n}$，且@eq:eks-measure成立，其中$\mu$取$\frac12$和$(2 C_* C_\varphi)^{-n}$中的较小者。
:::

@eq:eks-abp中的积分只在函数为正的集合上进行。测度正是由此而来。若对一个界，其范数取在整个$B$上，那么这个界就什么都说明不了。

为什么这个估计是成立的？如果$u$在$Q_1$中几乎处处大于$M$，那么障碍函数在那里的值低于$u$，而在$Q_1$外，障碍函数是次解。所以$u$会在到$Q_3$为止一直保持在障碍函数之上，因而不可能在$\le 1$。用概率的语言说：从$Q_3$出发的随机游走以正概率进入$Q_1$，甚至还会击中$Q_1$中每个几乎满测度的集合。关于这个随机游走的更多内容见@sec:eks-computing的末尾。

::: check chk:eks-measure
1. 令$n = 1$。在$[-2, 2]$上的凹函数$u \ge 0$在点$x_0 \in [-\frac32, \frac32]$处满足$u(x_0) \le 1$。证明$u \le 7$在$[-\frac32, \frac32]$上成立。
2. 如果去掉$\varphi = K(|x|^{-\alpha} - (4n)^{-\alpha/2})$中的修正，$\varphi$的哪条性质不再成立？
3. 假设@eq:eks-abp只对某一个$p > n$成立，此时范数取$L^p$，常数取另一个。引理还成立吗？哪些数值会变？
:::
