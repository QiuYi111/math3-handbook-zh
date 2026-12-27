---
title: 矩母函数
---

一个概率生成函数需要在$\{0, 1, 2, \ldots\}$中给出数值。等待时间或测量值可以取任意实数值。将$s = e^t$代入$\mathbb{E}[s^X]$，结果$\mathbb{E}[e^{tX}]$对每一个随机变量都成立。对于$X \sim \operatorname{Exp}(\lambda)$（@def:exponential-law）和$t < \lambda$，
$$ \mathbb{E}[e^{tX}] = \int_0^\infty e^{tx} \lambda e^{-\lambda x} \, dx = \lambda \int_0^\infty e^{-(\lambda - t) x} \, dx = \frac{\lambda}{\lambda - t} . $$
把它展开成几何级数：$\frac{\lambda}{\lambda - t} = \sum_{n \ge 0} t^n / \lambda^n$。我们将看到，$t^n / n!$的系数就是矩$\mathbb{E}[X^n]$，所以$\mathbb{E}[X^n] = n! / \lambda^n$，不需要分部积分。当$t \ge \lambda$时，积分是无穷大。

## 定义

::: definition def:mgf (矩母函数)
设$X$为随机变量。$X$的**矩母函数**是
$$ M_X(t) = \mathbb{E}[e^{tX}] , $$
对每个使这个期望为有限的实数$t$。
:::

::: lean def:mgf
:::

简称 mgf。变量$e^{tX}$为正，所以它的期望在$[0, \infty]$（@def:expectation-general）中总有定义，而且$M_X(0) = 1$。mgf 只依赖于$X$的分布。由@thm:lotus可知，对离散的$X$有$M_X(t) = \sum_x e^{tx} p_X(x)$，对有密度函数的$X$有$M_X(t) = \int e^{tx} f_X(x) \, dx$。对取非负整数值的$X$，有$M_X(t) = G_X(e^t)$。

满足$M_X(t) < \infty$的$t$组成的集合$D$是一个包含0的区间。设$0 < s < t$且$t \in D$。则当$X \le 0$时$e^{sX} \le 1$，而当$X > 0$时$e^{sX} \le e^{tX}$。因此$e^{sX} \le 1 + e^{tX}$，且$s \in D$。同样的论证也适用于负值。这个区间可以是整个$\mathbb{R}$，可以是有界的区间，也可以只有点$\{0\}$。

::: example ex:gf-mgf-examples (例：常见分布的矩母函数)
设$\lambda > 0$，$0 < p < 1$，$q = 1 - p$。

1. 对于$X \sim \operatorname{Ber}(p)$，$M_X(t) = q + p e^t$。对于$X \sim \operatorname{Poisson}(\lambda)$，$M_X(t) = G_X(e^t) = e^{\lambda (e^t - 1)}$。两者对所有$t$都有限。
2. 对于$X \sim \operatorname{Unif}(a, b)$（@def:uniform-law）和$t \ne 0$，$M_X(t) = \dfrac{1}{b - a} \displaystyle\int_a^b e^{tx} \, dx = \dfrac{e^{tb} - e^{ta}}{t (b - a)}$，且$M_X(0) = 1$。
3. 对于$X \sim \operatorname{Exp}(\lambda)$，当$t < \lambda$时$M_X(t) = \lambda / (\lambda - t)$，如前所述。
4. 对于$X \sim \operatorname{Gamma}(\alpha, \lambda)$（@def:gamma-law）和$t < \lambda$，速率为$\lambda - t$的伽马密度积分为1，所以
$$ M_X(t) = \frac{\lambda^\alpha}{\Gamma(\alpha)} \int_0^\infty x^{\alpha - 1} e^{-(\lambda - t) x} \, dx = \frac{\lambda^\alpha}{(\lambda - t)^\alpha} = \Big( \frac{\lambda}{\lambda - t} \Big)^\alpha . $$
:::

对于平移和缩放，公式很直接：$M_{a + bX}(t) = \mathbb{E}[e^{at} e^{(bt) X}] = e^{at} M_X(bt)$。

::: proposition prop:mgf-normal (正态分布的矩母函数)
若$X \sim \mathcal{N}(\mu, \sigma^2)$，则对所有实数$t$都有$M_X(t) = \exp\big( \mu t + \tfrac12 \sigma^2 t^2 \big)$。
:::

::: proof
首先设$Z \sim \mathcal{N}(0, 1)$。配方：$tz - \frac12 z^2 = \frac12 t^2 - \frac12 (z - t)^2$。所以
$$ M_Z(t) = \frac{1}{\sqrt{2\pi}} \int_{-\infty}^{\infty} e^{tz - z^2/2} \, dz = e^{t^2/2} \cdot \frac{1}{\sqrt{2\pi}} \int_{-\infty}^{\infty} e^{-(z - t)^2/2} \, dz = e^{t^2/2} , $$
因为最后的积分是$\mathcal{N}(t, 1)$的密度的积分（@thm:normal-density-integrates）。由@thm:normal-affine可知，$X$与$\mu + \sigma Z$同分布。平移和缩放的规则给出$M_X(t) = e^{\mu t} M_Z(\sigma t) = e^{\mu t + \sigma^2 t^2 / 2}$。
:::

::: lean prop:mgf-normal
:::

@fig:gf-mgf-curves展示了这两类分布的 mgf。三个均值为0、方差为1的分布，它们的 mgf 在$t = 0$处相切，斜率和曲率都相同。指数分布和伽马分布的 mgf 只在$t = \lambda$的左侧有限。

::: figure fig:gf-mgf-curves {fig=p1-mgf-curves width=1}
矩生成函数。(a) $\mathcal{N}(0, 1)$、$\operatorname{Unif}(-\sqrt3, \sqrt3)$以及取值$\pm 1$且每个值概率均为$\frac12$的分布的矩生成函数分别是：$e^{t^2/2}$、$\sinh(\sqrt3 t)/(\sqrt3 t)$和$\cosh t$。这三个分布的均值都为0，方差都为1，因此三条曲线在$t = 0$处直到二阶导数都相同。(b) $\operatorname{Exp}(1)$的矩生成函数为$1/(1 - t)$，$\operatorname{Gamma}(2, 1)$的矩生成函数为$1/(1 - t)^2$。两者都在虚线$t = 1$处趋于$\infty$，在虚线右侧趋于无穷大。
:::

## 从矩生成函数求矩

名字说明了它的作用：它生成矩（@def:moment）。证明将期望与无穷级数互换。对于符号相同项的情况，这种交换始终是允许的。

::: lemma lem:gf-series-expectation (级数的期望值)
设$Y_0, Y_1, Y_2, \ldots$为随机变量，满足$Y_k \ge 0$，且设$S = \sum_{k \ge 0} Y_k$，其取值在$[0, \infty]$中。则$\mathbb{E}[S] = \sum_{k \ge 0} \mathbb{E}[Y_k]$成立，其中两边可能均为$+\infty$。
:::

::: proof
一般性的证明见N6。这里考虑这样的情形：$Y_k$都是一维离散变量$X$的函数，即$Y_k = g_k(X)$。由@thm:lotus得$\mathbb{E}[S] = \sum_x \sum_k g_k(x) p_X(x)$。各项非负，因此交换两个求和的顺序不改变结果，最终得到$\sum_k \sum_x g_k(x) p_X(x) = \sum_k \mathbb{E}[Y_k]$。
:::

::: lean lem:gf-series-expectation
:::

::: theorem thm:mgf-moments (从矩生成函数求矩)
设$h > 0$，且对所有满足$t$在$(-h, h)$中的情形，都有$M_X(t) < \infty$。则$X$的所有矩都有限，且对$|t| < h$，
$$ M_X(t) = \sum_{n \ge 0} \frac{\mathbb{E}[X^n]}{n!} \, t^n . $$
所以$M_X$在$(-h, h)$上具有所有阶导数，并且对每个$n$有$M_X^{(n)}(0) = \mathbb{E}[X^n]$。
:::

::: proof
固定满足$|t| < h$的$t$，并令$u = |t|$。由于$e^{u|X|} \le e^{uX} + e^{-uX}$，我们有$\mathbb{E}[e^{u|X|}] \le M_X(u) + M_X(-u) < \infty$。级数$e^{u|X|} = \sum_n u^n |X|^n / n!$的各项非负，因此由@lem:gf-series-expectation可得
$$ \sum_{n \ge 0} \frac{u^n \, \mathbb{E}[|X|^n]}{n!} = \mathbb{E}[e^{u|X|}] < \infty . $$
特别地，每一个$\mathbb{E}[|X|^n]$都是有限的。现在将$e^{tX} = \sum_n (tX)^n / n!$中的每一项拆分为其正部$P_n$和负部$N_n$，因此得到$(tX)^n / n! = P_n - N_n$和$P_n + N_n = u^n |X|^n / n!$。对$\sum P_n$和$\sum N_n$应用@lem:gf-series-expectation。两个期望都是有限的，因此由线性性（@thm:linearity-expectation）可得
$$ M_X(t) = \mathbb{E}\Big[ \sum_n P_n \Big] - \mathbb{E}\Big[ \sum_n N_n \Big] = \sum_n \big( \mathbb{E}[P_n] - \mathbb{E}[N_n] \big) = \sum_n \frac{t^n \, \mathbb{E}[X^n]}{n!} . $$
所以$M_X$是幂级数，收敛半径至少为$h$。由@thm:power-series-differentiable知，它在$(-h, h)$上具有各阶导数，且它在0处的第$n$阶导数为$n!$乘以$t^n$的系数，即$\mathbb{E}[X^n]$。
:::

::: lean thm:mgf-moments
:::

所以$\mathbb{E}[X] = M_X'(0)$和$\operatorname{Var}(X) = M_X''(0) - M_X'(0)^2$。@fig:gf-mgf-moments展示了指数律的级数的前两项。

::: example ex:gf-mgf-moments (例：从矩生成函数求矩)
1. 对于$X \sim \operatorname{Exp}(\lambda)$，$M_X(t) = \sum_n t^n / \lambda^n$，当$|t| < \lambda$时成立。$t^n$的系数是$\mathbb{E}[X^n] / n!$，因此$\mathbb{E}[X^n] = n! / \lambda^n$。特别地，$\mathbb{E}[X] = 1/\lambda$，$\operatorname{Var}(X) = 2/\lambda^2 - 1/\lambda^2 = 1/\lambda^2$。
2. 对于$Z \sim \mathcal{N}(0, 1)$，$e^{t^2/2} = \sum_k t^{2k} / (2^k k!)$。奇数阶矩为0，且$\mathbb{E}[Z^{2k}] = (2k)! / (2^k k!) = 1 \cdot 3 \cdot 5 \cdots (2k - 1)$。因此$\mathbb{E}[Z^2] = 1$和$\mathbb{E}[Z^4] = 3$。
3. 对于$X \sim \operatorname{Poisson}(\lambda)$、$M_X'(t) = \lambda e^t M_X(t)$和$M_X''(t) = (\lambda e^t + \lambda^2 e^{2t}) M_X(t)$。在0处，它们给出$\mathbb{E}[X] = \lambda$和$\mathbb{E}[X^2] = \lambda + \lambda^2$，所以得到$\operatorname{Var}(X) = \lambda$，如@thm:poisson-mean-variance所示。
:::

::: figure fig:gf-mgf-moments {fig=p1-mgf-moments width=1}
$\operatorname{Exp}(1)$的矩母函数$1/(1 - t)$在$t = 0$附近，其切线为$1 + t$，抛物线为$1 + t + t^2$。在0处的斜率是均值$\mathbb{E}[X] = 1$，$t^2$的系数是$\mathbb{E}[X^2]/2! = 1$。
:::

## 独立变量的和

@thm:pgf-sum-independent的乘积法则对矩生成函数也成立，证明相同。

::: theorem thm:mgf-sum-independent (和的矩生成函数)
设$X$和$Y$为独立的随机变量。则对每个$t$，有$M_{X+Y}(t) = M_X(t) \, M_Y(t)$，其中$M_X(t)$和$M_Y(t)$均为有限值。对于独立的$X_1, \ldots, X_n$，$X_1 + \cdots + X_n$的矩生成函数是其$n$矩生成函数的乘积。
:::

::: proof
由@prop:jd-functions-independent知，$e^{tX}$和$e^{tY}$相互独立。它们的期望都有限，因此由@thm:expectation-product-independent得$\mathbb{E}[e^{tX} e^{tY}] = \mathbb{E}[e^{tX}] \, \mathbb{E}[e^{tY}]$，进而$e^{tX} e^{tY} = e^{t(X+Y)}$。对于$n$个变量，和$X_1 + \cdots + X_{n-1}$与$X_n$相互独立，因此对$n$归纳可得第二个结论。
:::

::: lean thm:mgf-sum-independent
:::

例如，设$X_1$和$X_2$相互独立，都服从分布$\operatorname{Exp}(1)$。$X_1 + X_2$的矩生成函数为$1/(1 - t)^2$，当$t < 1$时成立；$\operatorname{Gamma}(2, 1)$的矩生成函数为@fig:gf-mgf-sum。下一节将说明，这一事实确定了和的分布。

::: figure fig:gf-mgf-sum {fig=p1-mgf-sum width=1}
两个独立的 $\operatorname{Exp}(1)$ 随机变量之和。（a）$\operatorname{Exp}(1)$ 和 $\operatorname{Gamma}(2, 1)$ 的密度分别为 $e^{-x}$ 和 $x e^{-x}$。（b）它们的矩生成函数 $1/(1 - t)$ 和 $1/(1 - t)^2$ 在 $(-1, 0.6)$ 上。第二条曲线是第一条曲线的平方。
:::

::: pitfall pit:gf-mgf-infinite (矩生成函数可以是无穷大。)
并非每个分布的矩生成函数在0附近都有限。对于标准柯西分布（@def:cauchy-law）和$t > 0$，当$x \to \infty$时，被积函数$e^{tx} / (\pi (1 + x^2))$趋于$\infty$，因此$M_X(t) = \infty$。对$t < 0$也成立。此时区间$D$就是$\{0\}$，@thm:mgf-moments不给出任何信息。所有矩都有限的分布，也可能对每个$t > 0$都有$M_X(t) = \infty$，如@sec:gf-uniqueness所示。
:::

::: check chk:gf-mgf
1. 求具有$\mathbb{P}(X = -1) = \mathbb{P}(X = 1) = \frac12$的分布的矩生成函数，并用它求出$\mathbb{E}[X^4]$。
2. 设 $X \sim \mathcal{N}(0, 4)$。求 $M_X(t)$ 和 $\mathbb{E}[X^2]$。
3. 设$M_X(t) = (1 - 2t)^{-3}$，当$t < \frac12$时。求$\mathbb{E}[X]$。
:::
