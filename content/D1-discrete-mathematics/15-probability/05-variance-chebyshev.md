---
title: 方差与切比雪夫不等式
---

期望给出了随机变量的中心位置，但它并不说明各个取值偏离中心有多远。一枚均匀的骰子，和一枚以相同概率支付1或6的硬币，期望都是$7/2$，但后者的取值更分散。方差衡量这种分散程度，切比雪夫不等式则把它转化为对概率的上界。

## 方差

::: definition def:variance-finite (方差)
设$X$是有限样本空间上的随机变量，其均值$\mu = \mathbb{E}[X]$。$X$的**方差**是
$$ \operatorname{Var}(X) = \mathbb{E}\bigl[(X - \mu)^2\bigr] = \sum_{\omega \in \Omega} p(\omega) \bigl(X(\omega) - \mu\bigr)^2 . $$
它的平方根是$X$的标准差。
:::

::: lean def:variance-finite
:::

方差是若干非负项之和，所以 $\operatorname{Var}(X) \ge 0$。它等于 0，当且仅当在每个权重为正的结果上，$X$都等于 $\mu$。标准差与 $X$ 的单位相同；方差计算起来更方便。

::: proposition prop:dp-variance-rules (方差的规则)
设$X$和$Y$是定义在有限样本空间上的随机变量，设$a$和$b$为实数。

1. $\operatorname{Var}(X) = \mathbb{E}[X^2] - \mathbb{E}[X]^2$.
2. $\operatorname{Var}(aX + b) = a^2 \operatorname{Var}(X)$.
3. 如果$X$和$Y$相互独立，那么$\operatorname{Var}(X + Y) = \operatorname{Var}(X) + \operatorname{Var}(Y)$。
:::

::: proof
第一部分：展开平方，$(X - \mu)^2 = X^2 - 2\mu X + \mu^2$，再用线性性质：$\mathbb{E}[X^2] - 2\mu \cdot \mu + \mu^2 = \mathbb{E}[X^2] - \mu^2$。第二部分：$aX + b$ 的均值是 $a\mu + b$，所以 $(aX + b) - (a\mu + b) = a(X - \mu)$，它的平方是 $a^2 (X - \mu)^2$。

第三部分：设 $\nu = \mathbb{E}[Y]$。那么 $X + Y$ 减去它的均值，得到 $(X - \mu) + (Y - \nu)$，并且
$$ \operatorname{Var}(X + Y) = \operatorname{Var}(X) + \operatorname{Var}(Y) + 2 \, \mathbb{E}\bigl[(X - \mu)(Y - \nu)\bigr] . $$
随机变量$X - \mu$和$Y - \nu$相互独立，因为每个事件$\{X - \mu = s\}$都是事件$\{X = s + \mu\}$。由@prop:dp-product-mean可知，最后的期望为$\mathbb{E}[X - \mu] \, \mathbb{E}[Y - \nu] = 0 \cdot 0$。
:::

::: lean prop:dp-variance-rules
:::

第3部分的证明只用到了一对随机变量满足$\mathbb{E}[XY] = \mathbb{E}[X] \, \mathbb{E}[Y]$。因此，若随机变量两两独立，它们之和的方差等于各自方差之和。

::: example ex:dp-variance-trials (成功次数的方差)
一个指示变量$\chi_A$满足$\mathbb{P}(A) = q$，有$\chi_A^2 = \chi_A$，所以 $\operatorname{Var}(\chi_A) = q - q^2 = q(1 - q)$。在$n$次独立试验中，每次成功的概率为$q$，成功次数是$n$个独立指示变量之和。所以它的期望是$nq$，方差是$nq(1 - q)$。对于一枚均匀的骰子，$\mathbb{E}[X^2] = 91/6$，方差为$91/6 - 49/4 = 35/12$。
:::

## 马尔可夫不等式与切比雪夫不等式

取值从不为负的随机变量，通常不会远大于其期望：因为大的取值会把期望拉高。

::: proposition prop:dp-markov (马尔可夫不等式)
设随机变量$X$对所有$\omega$满足$X(\omega) \ge 0$，且设$a > 0$。则
$$ \mathbb{P}(X \ge a) \le \frac{\mathbb{E}[X]}{a} . $$
:::

::: proof
设 $A = \{X \ge a\}$。在每个结果处都有 $X \ge a \chi_A$：当结果在 $A$ 中时，右边是 $a \le X$；当结果不在 $A$ 中时，右边是 $0 \le X$。计算 $\mathbb{E}[X]$ 的各求和项中，每一项都至少是 $a \chi_A$ 的对应项，所以 $\mathbb{E}[X] \ge a \, \mathbb{E}[\chi_A] = a \, \mathbb{P}(A)$。
:::

::: lean prop:dp-markov
:::

::: theorem thm:chebyshev-finite (切比雪夫不等式)
设$X$是有限样本空间上的随机变量，其期望为$\mu$，且设$t > 0$。那么
$$ \mathbb{P}\bigl(\lvert X - \mu \rvert \ge t\bigr) \le \frac{\operatorname{Var}(X)}{t^2} . $$
:::

::: proof
事件$\{\lvert X - \mu \rvert \ge t\}$和$\{(X - \mu)^2 \ge t^2\}$是相同的。将@prop:dp-markov应用于随机变量$(X - \mu)^2 \ge 0$，条件为$a = t^2$；其期望值为$\operatorname{Var}(X)$。
:::

::: lean thm:chebyshev-finite
:::

切比雪夫不等式表明，随机变量很少偏离其期望达到多个标准差那么远：当取$t = k \sqrt{\operatorname{Var}(X)}$时，该上界为$1/k^2$。这个上界往往与实际情况相差甚远，但它对每个随机变量都成立，而且只需要知道方差。

## 模拟有多好？

设$\hat p$是@alg:simulate-finite的估计值：它是$T$个独立指示变量的平均值，每个指示变量的期望为$p = \mathbb{P}(A)$。由@prop:dp-variance-rules可知，$T \hat p$的方差为$T p (1 - p)$。所以$\hat p$的方差为$p(1 - p)/T \le 1/(4T)$，因为$p(1 - p) \le 1/4$。切比雪夫不等式给出
$$ \mathbb{P}\bigl(\lvert \hat p - p \rvert \ge \varepsilon\bigr) \le \frac{1}{4 T \varepsilon^2} . $$ {#eq:dp-simulation-error}
当运行$T = 100\,000$次、并取$\varepsilon = 0.01$时，这个上界是$0.025$：在整场模拟中，估计值与$p$的误差达到$0.01$或更大的运行，最多占四十分之一。要把$\varepsilon$减半，需要把运行次数增加到原来的四倍。模拟误差的减小速度与$1/\sqrt{T}$同一量级，这很慢。

同样的论证表明：一枚均匀硬币掷$n$次，正面向上的比例趋于$1/2$：该比例落在$(1/2 - \varepsilon, 1/2 + \varepsilon)$之外的概率至多为$1/(4n\varepsilon^2)$，而它会趋于 0。这是关于硬币的大数弱定律；P1 对一切有方差的随机变量证明了它。

::: check chk:dp-variance
1. 求一枚均匀硬币掷 100 次时，正面向上次数的方差。
2. 随机变量$X \ge 0$的期望为 2。马尔可夫不等式对$\mathbb{P}(X \ge 10)$说明了什么？
3. 要使$\varepsilon = 0.005$取指定值，并使误差上界为$0.05$，@eq:dp-simulation-error需要多少次运行？
:::
