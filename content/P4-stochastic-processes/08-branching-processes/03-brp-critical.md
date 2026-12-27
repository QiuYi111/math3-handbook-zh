---
title: 临界家族线灭绝有多快
---

一条关键谱系几乎必然消亡，但其平均规模保持为1。所以，在时间$n$仍存活的少数谱系必定很大。本节要确定这样的谱系有多稀少、有多大。

::: example ex:brp-geometric (几何分布后代)
设 $p_k = 2^{-k-1}$（$k \ge 0$）：统计抛一枚公平硬币时，在第一次出现反面之前出现正面的次数。则 $f(s) = \frac{1}{2 - s}$、$m = 1$ 和 $\sigma^2 = 2$。由归纳法可得迭代式
$$ f_n(s) = \frac{n - (n - 1) s}{n + 1 - n s} , \qquad \mathbb{P}(Z_n > 0) = 1 - f_n(0) = \frac{1}{n + 1} . $$
由于$\mathbb{E}[Z_n] = 1$，在时间$n$时仍存活的谱系的平均规模为$n + 1$。
:::

观察$1/(1 - f_n(0)) = n + 1$时，这个例子就变得简单了。它每一步增长1。对于一般的临界分布，$1/(1 - f_n(s))$每一步大约增长$\sigma^2/2$。

::: lemma lem:brp-iterates (临界分布的迭代) {lean="none: the proof needs a Taylor estimate of the iterates of the generating function near 1, a long estimate that is not in Lean yet"}
设 $m = 1$ 和 $0 < \sigma^2 < \infty$。那么，对 $s \in [0, 1)$ 一致地有
$$ \frac1n \Big( \frac{1}{1 - f_n(s)} - \frac{1}{1 - s} \Big) \to \frac{\sigma^2}{2} \qquad (n \to \infty) . $$
:::

::: proof
*一步。* 对于$s < 1$，令
$$ g(s) = \frac{1}{1 - f(s)} - \frac{1}{1 - s} = \frac{f(s) - s}{(1 - s)(1 - f(s))} . $$
当$s \uparrow 1$时，$f'(s) \uparrow \mathbb{E}[\xi] = 1$，$f''(s) \uparrow \mathbb{E}[\xi(\xi - 1)] = \sigma^2$，由单调收敛可得。令$f(s) = s + \frac{\sigma^2}{2} (1 - s)^2$对所有$s > 1$成立。则$f$在$(0, \infty)$上有连续的二阶导数。在点1处（@thm:taylor-lagrange）应用泰勒定理，当$0 < s < 1$时，有$f(s) = s + \frac12 f''(\theta) (1 - s)^2$，其中$s < \theta < 1$。于是
$$ g(s) = \tfrac12 f''(\theta) \, \frac{1 - s}{1 - f(s)} \to \tfrac12 \sigma^2 \qquad (s \uparrow 1) , $$
因为 $\frac{1 - f(s)}{1 - s} \to f'(1) = 1$。函数 $g$在 $[0, 1)$上连续，且在1处的极限有限，所以它是有界的。

*多步。* $g(f_j(s)) = \frac{1}{1 - f_{j+1}(s)} - \frac{1}{1 - f_j(s)}$在$j = 0, \ldots, n - 1$上求和会相消：
$$ \frac{1}{1 - f_n(s)} - \frac{1}{1 - s} = \sum_{j=0}^{n-1} g(f_j(s)) . $$
设 $\varepsilon > 0$。由于 $f_j(s) \ge f_j(0) \to q = 1$，存在一个 $J$，对所有 $j \ge J$ 和所有 $s \in [0, 1)$ 都有 $\lvert g(f_j(s)) - \frac{\sigma^2}{2} \rvert < \varepsilon$。因此，$n$ 项的平均值与 $\frac{\sigma^2}{2}$ 的差至多为 $\varepsilon + \frac{J}{n} \sup \lvert g - \frac{\sigma^2}{2} \rvert$，而对于所有足够大的 $n$ 和所有 $s$，这个差值小于 $2 \varepsilon$。
:::

当$s = 0$时，该引理就是柯尔莫哥洛夫的一个定理。

::: theorem thm:brp-kolmogorov-critical (临界谱系的存活) {lean="none: the proof rests on the estimate for the iterates of a critical law, which is not in Lean yet"}
设 $m = 1$ 和 $0 < \sigma^2 < \infty$。则
$$ n \, \mathbb{P}(Z_n > 0) \to \frac{2}{\sigma^2} , \qquad \text{and so} \qquad \frac1n \, \mathbb{E}[Z_n \mid Z_n > 0] \to \frac{\sigma^2}{2} . $$
:::

::: proof
由@lem:brp-iterates取$s = 0$，得$\frac{1}{n \, \mathbb{P}(Z_n > 0)} = \frac{1}{n (1 - f_n(0))} \to \frac{\sigma^2}{2}$。至于第二个极限，$1 = \mathbb{E}[Z_n] = \mathbb{E}[Z_n \mid Z_n > 0] \, \mathbb{P}(Z_n > 0)$。
:::

证明所用的条件就是$m = 1$和有限方差，不需要三阶矩。@fig:brp-critical展示了两条分布。在$\sigma^2 = 1$时，对$p_0 = p_2 = \frac12$而言，乘积$n \, \mathbb{P}(Z_n > 0)$在$n = 100$处为$1.879$，在$n = 1000$处为$1.983$，并趋向2。

::: figure fig:brp-critical {fig=p4-brp-critical width=1.0 panels=2}
（a）两条临界分布的乘积$n \, \mathbb{P}(Z_n > 0)$。它趋于$2/\sigma^2$，对于几何分布为1，对于分布$p_0 = p_2 = \frac12$为2。（b）分布$p_0 = p_2 = \frac12$在20 000条模拟谱系中的表现：在$n = 100$时仍存活的谱系取值为$Z_{100}/50$，其密度为$e^{-x}$。有六个值介于5和7之间，在图中未画出。
:::

在（b）图中，20 000条模拟谱系中有$407$条在$n = 100$时仍存活。精确概率$0.01879$预测为$376$，标准差为$19$。它们的平均规模为$58.7$，精确平均值为$1/0.01879 = 53.2$。所以，在$n = 100$时的整个群体大约源自2%的初始个体。

该引理对所有$s$成立，不只对$s = 0$成立，所以它给出的不只是均值。它给出了规模的极限分布。

::: proposition prop:brp-yaglom (雅格隆定律) {lean="none: the proof rests on the estimate for the iterates of a critical law, which is not in Lean yet"}
设 $m = 1$ 和 $0 < \sigma^2 < \infty$。则对每个 $x \ge 0$
$$ \mathbb{P}\Big( \frac{Z_n}{n} > x \;\Big|\; Z_n > 0 \Big) \to e^{-2x/\sigma^2} : $$
在$n$时仍然存活的条件下，缩放后的规模$Z_n/n$在极限下服从均值为$\frac{\sigma^2}{2}$的指数分布。
:::

::: proof
设$a = \frac{\sigma^2}{2}$和$u > 0$，并令$s_n = e^{-u/n}$。则$n (1 - s_n) \to u$，而引理及其对$s$的一致性给出$\frac{1}{n (1 - f_n(s_n))} \to \frac1u + a$。所以
$$ \mathbb{E}\big[ e^{-u Z_n/n} \,\big|\, Z_n > 0 \big] = \frac{f_n(s_n) - f_n(0)}{1 - f_n(0)} = 1 - \frac{1 - f_n(s_n)}{1 - f_n(0)} \to 1 - \frac{a}{1/u + a} = \frac{1}{1 + a u} . $$
这是均值为$a$的指数变量$Y$的$\mathbb{E}[e^{-uY}]$。

接下来要从这些均值过渡到概率。设$Y_n$在给定$Z_n > 0$的条件下服从$Z_n/n$的分布。我们知道$\mathbb{E}[h(e^{-Y_n})] \to \mathbb{E}[h(e^{-Y})]$对$h(y) = y^k$（$k = 0, 1, 2, \ldots$）成立，因此对每个多项式$h$也成立。每个在$[0, 1]$上连续的函数$h$都是多项式的一致极限（@thm:sw-weierstrass），所以收敛对它们也成立。对于$x > 0$和$0 < \delta < x$，取一个取值在$[0, 1]$中的连续函数$h$，它在$[0, e^{-x}]$上等于1，在$[e^{-(x - \delta)}, 1]$上等于$0$。则
$$ \limsup_n \mathbb{P}(Y_n > x) \le \lim_n \mathbb{E}[h(e^{-Y_n})] = \mathbb{E}[h(e^{-Y})] \le \mathbb{P}(Y \ge x - \delta) . $$
同理可得 $\liminf_n \mathbb{P}(Y_n > x) \ge \mathbb{P}(Y > x + \delta)$。令 $\delta \to 0$：$Y$的分布没有原子点。当$x = 0$时，两边都等于1。
:::

如果方差无穷大，这些谱系消亡得更快：$n \, \mathbb{P}(Z_n > 0) \to 0$（@exr:brp-infinite-variance）。

::: check chk:brp-critical
1. 一个临界分布的 $\sigma^2 = 0.5$。经过200代后，一条谱系仍存活的概率大约是多少？此时它的平均规模有多大？
2. 对于几何分布，给定$Z_n > 0$时，$Z_n$的精确分布是什么？
3. 这条谱系是临界的，从$n$个个体开始，而不是从1个开始。它在时间$n$仍存活的概率的极限是多少？
:::
