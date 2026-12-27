---
title: 似然区间
---

沃尔区间在其最高点附近用抛物线代替对数似然。当对数似然偏斜时，抛物线是糟糕的参考。另一种区间直接使用对数似然本身：它保留似然不低于最大值太多的$\theta$。第四章曾用这一思想处理轮廓似然（@def:mle-profile），其中使用数值1.92。本节解释这个数值。

::: definition def:cint-likelihood-interval (似然区间)
设$\hat\theta_n$使对数似然$\ell_n$最大。水平为$1 - \alpha$的**似然区间**是集合
$$ \bigl\{ \theta \in \Theta : 2\bigl(\ell_n(\hat\theta_n) - \ell_n(\theta)\bigr) \le \chi^2_{1, \alpha} \bigr\} . $$
对于$\alpha = 0.05$，$\chi^2_{1, 0.05} = 3.841 = 1.96^2$，因此该集合保留满足$\ell_n(\theta) \ge \ell_n(\hat\theta_n) - 1.92$的$\theta$。
:::

::: lean def:cint-likelihood-interval
:::

若$\ell_n$为凹函数，如同指数族（第三章）的情形，该集合是一个区间。一般情况下它可能是若干区间的并集，此名称仅为习惯用法。

::: proposition prop:cint-likelihood-asymptotic (似然区间具有渐近水平) {lean="none: rests on thm:mle-asymptotic-normal"}
在@thm:mle-asymptotic-normal的条件下，真值为$\theta_0$时，
$$ P_{\theta_0}\Bigl( 2\bigl(\ell_n(\hat\theta_n) - \ell_n(\theta_0)\bigr) \le \chi^2_{1,\alpha} \Bigr) \to 1 - \alpha . $$
:::

::: proof
设$B_n$为@thm:mle-asymptotic-normal的证明中的事件，在该事件上$S_n(\hat\theta_n) = 0$且$|\hat\theta_n - \theta_0| < \delta$；$P(B_n) \to 1$。在$B_n$上，对$\ell_n$在$\hat\theta_n$处使用泰勒定理，可得$\hat\theta_n$与$\theta_0$之间的某个点$\tilde\theta_n$，使得
$$ \ell_n(\theta_0) = \ell_n(\hat\theta_n) + 0 + \tfrac12 \ell_n''(\tilde\theta_n)(\theta_0 - \hat\theta_n)^2 . $$
所以 $\Lambda_n = 2(\ell_n(\hat\theta_n) - \ell_n(\theta_0)) = Y_n \cdot Z_n^2$，其中 $Z_n = \sqrt{n I(\theta_0)} (\hat\theta_n - \theta_0)$，且 $Y_n = -\frac{\ell_n''(\tilde\theta_n)}{n I(\theta_0)}$。由中值定理，对位于二者之间的点 $\theta_n^{**}$ 写出 $-\frac1n\ell_n''(\tilde\theta_n) = -\frac1n S_n'(\theta_0) - (\tilde\theta_n - \theta_0) \frac1n S_n''(\theta_n^{**})$。该证明的第2、3部分表明，这在概率上趋于 $I(\theta_0)$，因此 $Y_n \to 1$。同样有 $\sqrt{Y_n} \to 1$，其中 $Y_n > 0$；由 Slutsky 定理（@thm:sdist-slutsky），得 $W_n = \sqrt{Y_n} Z_n \to \mathcal N(0, 1)$依分布收敛。现在，由于 $\chi^2_{1,\alpha} = z_{\alpha/2}^2$，在 $B_n$ 上有 $\{\Lambda_n \le \chi^2_{1,\alpha}\} = \{|W_n| \le z_{\alpha/2}\}$。其概率趋于 $1 - \alpha$，而落在 $B_n$ 之外的事件不改变极限。
:::

统计量 $2(\ell_n(\hat\theta_n) - \ell_n(\theta_0))$ 是第6章的似然比统计量。该章的 Wilks 定理给出了它在多个参数情形下的极限分布。

::: example ex:cint-poisson-likelihood (Kenji 的汽车)
Kenji 在一分钟长的十个时段里数他窗前经过的汽车，共 12 辆。在泊松模型中，$\ell(\lambda) = 12 \ln\lambda - 10\lambda$ 相差一个常数，且 $\hat\lambda = 1.2$。似然区间是如下方程的解：
$$ 12 \ln\frac{\lambda}{1.2} - 10(\lambda - 1.2) \ge -1.92 , $$
用二分法解得 $[0.643, 2.013]$。Wald 区间为 $1.2 \pm 1.96 \sqrt{0.12} = [0.521, 1.879]$，关于 1.2 对称。似然区间右侧更长，与对数似然一致（@fig:cint-likelihood）。仿照 Clopper-Pearson 区间构造的泊松均值精确区间为 $[0.620, 2.096]$，似然区间与它更接近。
:::

::: figure fig:cint-likelihood {fig=p2-cint-likelihood width=1}
Kenji 的汽车：对数似然 $\ell(\lambda) - \ell(1.2)$（实线）及其顶部的抛物线（虚线），Wald 区间用的是后者。高度为 $-1.92$ 的水平线截对数似然于 0.643 和 2.013，截抛物线于 0.521 和 1.879。
:::

## 不变性

设 $\psi = g(\theta)$，其中 $g$ 严格单调。则 $\psi$ 在 $g(\theta)$ 处的似然等于 $\theta$ 的似然，且最大值相同。因此，$\psi$ 的似然区间是 $\theta$ 的似然区间的像。对于 Kenji 的汽车，一分钟内没有车的概率为 $e^{-\lambda}$，其 95% 似然区间为 $[e^{-2.013}, e^{-0.643}] = [0.134, 0.526]$。Wald 区间没有这一性质：把 delta 方法用于 $e^{-\lambda}$，所得区间并不是 $\lambda$ 的 Wald 区间的像。我们可以选择抛物线拟合得最好的参数，但似然区间免去了这一选择。

::: pitfall pit:cint-wald-boundary (Wald 区间可能离开参数空间)
十分钟内观察到 2 辆车时，$\hat\lambda = 0.2$，Wald 区间为 $0.2 \pm 0.277$，其中含有负的速率。在 0 处截断只是掩盖了问题，并没有修正覆盖率。同一数据的似然区间为 $[0.033, 0.618]$，由构造方式可知它位于 $(0, \infty)$ 内，因为当 $\lambda \to 0$ 时 $\ell(\lambda) \to -\infty$。
:::

有多个参数时，把 $\ell_n$ 换成感兴趣参数的轮廓对数似然。对于第4章 Sara 的十个体重数据，$\sigma$ 的轮廓区间是 $[0.85, 2.08]$。同一数据的精确区间（@prop:cint-variance-interval）是 $[0.904, 2.399]$。轮廓区间过短且偏左：轮廓法把估计值 $\bar x$ 当作真实均值 $\mu$，因而少用了一个自由度。样本量为十时这一差别看得见，为一百时则很小。

::: check chk:cint-likelihood
1. 对于 20 次试验中 7 次成功的数据，写出定义 $p$ 的 95% 似然区间的不等式。
2. 证明：由 $n$ 个观测值（其和为 $s$）得到的指数分布速率的似然区间，是均值 $\frac1\lambda$ 的似然区间在 $x \mapsto \frac1x$ 下的像。
3. 为什么当总计数为正时，泊松均值的似然区间永不包含 0？
:::
