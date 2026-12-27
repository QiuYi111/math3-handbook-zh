---
title: 莱维连续性定理
---

设$X_n$服从正态分布$N(0, n)$。由@prop:chf-basic可知，其特征函数为$\varphi_n(t) = e^{-nt^2/2}$。下面的 Go 程序列出了一些数值：

| $n$ | $\varphi_n(0.1)$ | $\varphi_n(0.3)$ | $\varphi_n(1)$ |
| --- | --- | --- | --- |
| $1$ | $0.9950$ | $0.9560$ | $0.6065$ |
| $10$ | $0.9512$ | $0.6376$ | $0.0067$ |
| $100$ | $0.6065$ | $0.0111$ | $0.0000$ |

对于每个固定的$t \ne 0$，$\varphi_n(t) \to 0$，而$\varphi_n(0) = 1$对所有$n$成立。所以特征函数在每一点都收敛。但极限$g$在$t \ne 0$时满足$g(0) = 1$和$g(t) = 0$，却在$0$处不连续。由@prop:chf-basic的第 3 部分可知，$g$不是特征函数。实际上，分布$N(0, n)$没有弱收敛的子列（@prop:wconv-escape）：一半质量逃逸到$+\infty$，另一半逃逸到$-\infty$。@fig:chf-not-continuous画出了函数$\varphi_n$，以及$n$取三个值时相应分布的密度。

::: figure fig:chf-not-continuous {fig=p3-chf-not-continuous width=1.0 panels=2}
(a) $N(0, n)$在$n = 1$、$10$和$100$时的特征函数$e^{-nt^2/2}$。它们在$t = 0$处（点）趋近于$1$，在其余各处（虚线）趋近于$0$。(b) 这些分布的密度。随着质量逃逸，密度变得越来越平坦。
:::

本节说明，质量逃逸是唯一可能出问题的地方。逃到远处的质量会使$e^{itX_n}$转得快，因此$\varphi_n$在$0$附近迅速下降。如果极限在$0$处连续，就没有质量逃逸。

## 由特征函数得到尾部

::: proposition prop:chf-tail-bound (尾部估计)
设$X$的特征函数为$\varphi$，且设$u > 0$。则$\frac{1}{u} \int_{-u}^{u} \big(1 - \varphi(t)\big) \, dt$为实数，且
$$ \mathbb{P}\big(\lvert X \rvert > 2/u\big) \le \frac{1}{u} \int_{-u}^{u} \big(1 - \varphi(t)\big) \, dt = 2 \, \mathbb{E}\Big[ 1 - \frac{\sin uX}{uX} \Big] , $$
其中$\frac{\sin uX}{uX}$是$1$当$X = 0$时。
:::

::: proof
对于实数 $x \ne 0$，由 @lem:chf-complex-exp可知，
$$ \frac{1}{u} \int_{-u}^{u} \big(1 - e^{itx}\big) \, dt = 2 - \frac{e^{iux} - e^{-iux}}{iux} = 2 - \frac{2 \sin ux}{ux} , $$
而$x = 0$时两边都是$0$。被积函数$1 - e^{itx}$在$[-u, u] \times \mathbb{R}$上不超过$2$，所以由富比尼定理（@thm:fub-fubini）得到这一等式。由于$\lvert \sin y \rvert \le \lvert y \rvert$，函数$1 - \frac{\sin y}{y}$不小于$0$。当$\lvert y \rvert > 2$时，它不小于$1 - \frac{1}{\lvert y \rvert} > \frac12$。所以
$$ 2 \, \mathbb{E}\Big[ 1 - \frac{\sin uX}{uX} \Big] \ge 2 \cdot \tfrac12 \, \mathbb{P}(\lvert uX \rvert > 2) = \mathbb{P}(\lvert X \rvert > 2/u) . $$
:::

这个估计很粗，但它只需要$\varphi$在$[-u, u]$上的值。对标准柯西分布，$\frac{1}{u} \int_{-u}^{u} (1 - e^{-\lvert t \rvert}) \, dt = 2 - 2(1 - e^{-u})/u$，精确的尾部为$\mathbb{P}(\lvert X \rvert > 2/u) = 1 - \frac{2}{\pi} \arctan(2/u)$。下面的 Go 程序用辛普森法则检验这个估计：

| $u$ | $0.1$ | $0.5$ | $1$ | $2$ |
| --- | --- | --- | --- | --- |
| 柯西尾部 | $0.0318$ | $0.1560$ | $0.2952$ | $0.5000$ |
| 柯西上界 | $0.0967$ | $0.4261$ | $0.7358$ | $1.1353$ |
| 正态尾部 | $0.0000$ | $0.0001$ | $0.0455$ | $0.3173$ |
| 正态上界 | $0.0033$ | $0.0803$ | $0.2888$ | $0.8037$ |

$u$较小时，这个估计约为柯西尾部的三倍。正态尾部下降得比这个估计显示的快得多，但当$u \to 0$时，这个估计仍趋于$0$，这正是下一个证明所需要的。@fig:chf-tail-bound画出了给出该估计的区域，并比较了柯西尾部与它的上界。

::: figure fig:chf-tail-bound {fig=p3-chf-tail-bound width=1.0 panels=2}
(a) 标准柯西分布的函数$1 - e^{-\lvert t \rvert}$，其中$[-1, 1]$上的区域用阴影标出。该区域除以$u = 1$后，等于$2/e = 0.7358$。(b) $0 < u \le 2$时柯西尾部$\mathbb{P}(\lvert X \rvert > 2/u)$（实线）及其上界（虚线）。
:::

## 连续定理

::: theorem thm:chf-levy-continuity (莱维连续性定理)
设$\mu_n$是$\mathbb{R}$上的概率分布，其特征函数为$\varphi_n$。

1. 若$\mu_n \Rightarrow \mu$，则$\varphi_n(t) \to \varphi_\mu(t)$对每一个实数$t$成立。
2. 若对每个实数$t$，$\varphi_n(t)$都收敛于极限$g(t)$，且$g$在$0$处连续，则$g$是某个概率分布$\mu$的特征函数，且$\mu_n \Rightarrow \mu$。
:::

我们称这个结果为**莱维连续性定理**。它把弱收敛（一个涉及所有有界连续函数的陈述）转化为一个只依赖$t$的函数的收敛。

::: proof
1. 对于固定的$t$，函数$x \mapsto \cos tx$和$x \mapsto \sin tx$有界且连续。由@def:wconv-weak可知它们的积分收敛，因此$\varphi_n(t) \to \varphi_\mu(t)$。

2. 第一步：紧性。由于$\varphi_n(0) = 1$，$g(0) = 1$。任取$\varepsilon > 0$。由于$g$在$0$处连续，存在$u > 0$，使得$\lvert t \rvert \le u$时$\lvert 1 - g(t) \rvert \le \varepsilon/4$成立。于是$\frac{1}{u} \big\lvert \int_{-u}^{u} (1 - g) \big\rvert \le \frac{\varepsilon}{2}$。在$[-u, u]$上，逐点有$\lvert 1 - \varphi_n \rvert \le 2$和$1 - \varphi_n \to 1 - g$。由有界收敛定理（@cor:mct-bounded），$\frac{1}{u} \int_{-u}^{u} (1 - \varphi_n) \to \frac{1}{u} \int_{-u}^{u} (1 - g)$。所以存在$N$，使得$n \ge N$时，由@prop:chf-tail-bound，
$$ \mu_n\big(\{ x : \lvert x \rvert > 2/u \}\big) \le \frac{1}{u} \int_{-u}^{u} (1 - \varphi_n) \le \varepsilon . $$
有限的这$\mu_1, \ldots, \mu_{N-1}$个概率分布，各自都满足：当$a \to \infty$时，$\mu_n(\{ \lvert x \rvert > a \}) \to 0$。选取足够大的$a \ge 2/u$，使$\mu_n(\{ \lvert x \rvert > a \}) \le \varepsilon$对这些$n$也成立。于是对所有$n$，都有$\mu_n([-a, a]) \ge 1 - \varepsilon$。由于$\varepsilon$是任意的，这个序列是紧的（@def:wconv-tight）。

第二步：极限。由@prop:wconv-tight-real，存在子列$\mu_{n_k}$弱收敛于某个概率分布$\mu$。由第 1 部分，$\varphi_{n_k}(t) \to \varphi_\mu(t)$，所以$\varphi_\mu = g$。如果另一个子列弱收敛于概率分布$\nu$，则同样有$\varphi_\nu = g$。由@thm:chf-uniqueness，$\nu = \mu$。所以每个弱收敛的子列都以$\mu$为极限，而@prop:wconv-tight-real的后半部分给出$\mu_n \Rightarrow \mu$。
:::

::: pitfall pit:chf-limit-not-cf (特征函数的极限未必还是特征函数)
$g$在$0$处的条件不能去掉。在开头的例子中，每一点都有$\varphi_n \to g$，但$g$在$0$处不连续，不是特征函数，并且$\mu_n$不弱收敛。只要有单点$0$处的连续性就够了：一旦成立，证明就表明$g$是特征函数，从而处处连续。
:::

## 第一个应用：弱大数定律

本章的证明都在比较复数的乘积，这些复数的模都不超过$1$。只需一个不等式就够了。

::: lemma lem:chf-power-gap (单位圆盘内数的乘积)
设$a_1, \ldots, a_n$和$b_1, \ldots, b_n$为模长不超过$1$的复数。则
$$ \Big\lvert \prod_{k=1}^{n} a_k - \prod_{k=1}^{n} b_k \Big\rvert \le \sum_{k=1}^{n} \lvert a_k - b_k \rvert . $$
特别地，当$\lvert a \rvert, \lvert b \rvert \le 1$时，$\lvert a^n - b^n \rvert \le n \lvert a - b \rvert$。
:::

::: proof
当$n = 1$时无需证明。令$A = \prod_{k < n} a_k$和$B = \prod_{k < n} b_k$，它们的模都不超过$1$。则
$$ A a_n - B b_n = a_n (A - B) + B (a_n - b_n) , $$
所以$\lvert A a_n - B b_n \rvert \le \lvert A - B \rvert + \lvert a_n - b_n \rvert$。对$n$进行归纳。
:::

::: example ex:chf-wlln (由特征函数推出弱大数定律)
设$X_1, X_2, \ldots$独立同分布，且$\mathbb{E} \lvert X_1 \rvert < \infty$，$\mathbb{E} X_1 = m$。令$\bar X_n = (X_1 + \cdots + X_n)/n$。由@prop:chf-basic和@prop:chf-sum，$\bar X_n$的特征函数为$\varphi(t/n)^n$。固定$t$。在@thm:chf-moments中取$n = 1$，得$\varphi(s) = 1 + ims + o(s)$，再由@prop:chf-taylor-bound得$e^{ims} = 1 + ims + O(s^2)$。于是$\lvert \varphi(t/n) - e^{imt/n} \rvert = o(1/n)$，而@lem:chf-power-gap给出
$$ \big\lvert \varphi(t/n)^n - e^{imt} \big\rvert \le n \, \big\lvert \varphi(t/n) - e^{imt/n} \big\rvert \to 0 . $$
极限$e^{imt}$是位于$m$处的点质量分布的特征函数，并且连续。由@thm:chf-levy-continuity，$\bar X_n \Rightarrow m$。这比强大数定律（@prop:slaw-iid-truncation）弱，但证明不需要截断。对本章开头例子中的柯西分布，对所有$n$都有$\varphi(t/n)^n = e^{-\lvert t \rvert}$，所以平均值不会稳定下来。
:::

::: check chk:chf-levy
1. 设$X_n$在$[-n, n]$上服从均匀分布。求每个$t$的$\lim \varphi_n(t)$。$X_n$是否依分布收敛？
2. 设$X_n$是位于$1/n$处的点质量分布。证明对每个$t$，$\varphi_n(t) \to 1$，并写出极限分布的名称。
3. 在@thm:chf-levy-continuity的证明中，为什么对单个分布，当$a \to \infty$时$\mu_n(\{ \lvert x \rvert > a \}) \to 0$？
:::
