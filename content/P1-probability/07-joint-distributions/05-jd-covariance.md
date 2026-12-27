---
title: 协方差与相关性
---

掷两个骰子。设$X$为红骰的点数，$S$为两个点数的和。当$X$较大时，$S$也倾向于较大，但并非固定：$X = 6$允许从7到12的所有和值。这两个变量是相关的，且方向一致。本节将用一个数值来衡量这种关系。首先我们需要求乘积的期望值。

## 乘积的期望

第四章承诺了对独立变量的规则$\mathbb{E}[XY] = \mathbb{E}[X] \, \mathbb{E}[Y]$。

::: theorem thm:expectation-product-independent (独立变量乘积的期望值)
设$X$和$Y$相互独立且可积。则$XY$可积，且
$$ \mathbb{E}[XY] = \mathbb{E}[X] \, \mathbb{E}[Y] . $$
同样的结论适用于$X, Y \ge 0$，无需可积性条件，值在$[0, \infty]$中。
:::

::: proof
第一步：有限个值。设$X$取值$s \in S$，$Y$取值$t \in T$，其中$S$和$T$为有限值。变量$XY$在事件$\{X = s, Y = t\}$上取值$st$，因此由@thm:jd-lotus及独立性
$$ \mathbb{E}[XY] = \sum_{s \in S} \sum_{t \in T} st \, \mathbb{P}(X = s) \, \mathbb{P}(Y = t) = \Big( \sum_{s} s \, \mathbb{P}(X = s) \Big) \Big( \sum_{t} t \, \mathbb{P}(Y = t) \Big) . $$

步骤2：$X, Y \ge 0$。设$\psi_n$为@def:expectation-general的舍入函数。变量$\psi_n(X)$和$\psi_n(Y)$由@prop:jd-functions-independent独立，且取值有限。乘积$\psi_n(X) \psi_n(Y) \ge 0$随$n$增加而增大，并趋近于$XY$。由@thm:exp-general-agrees的第一部分及步骤1，
$$ \mathbb{E}[XY] = \lim_n \mathbb{E}[\psi_n(X) \psi_n(Y)] = \lim_n \mathbb{E}[\psi_n(X)] \, \mathbb{E}[\psi_n(Y)] = \mathbb{E}[X] \, \mathbb{E}[Y] . $$

第3步：一般情况。由第2步可知，$\mathbb{E}[|XY|] = \mathbb{E}[|X|] \, \mathbb{E}[|Y|] < \infty$，因此$XY$是可积的。写出$X = X^+ - X^-$和$Y = Y^+ - Y^-$。则$XY = X^+ Y^+ - X^+ Y^- - X^- Y^+ + X^- Y^-$成立，每个$X^\pm$与每个$Y^\pm$相互独立，由@prop:jd-functions-independent可知，第2步适用于四个乘积。线性性给出$\mathbb{E}[XY] = (\mathbb{E}[X^+] - \mathbb{E}[X^-])(\mathbb{E}[Y^+] - \mathbb{E}[Y^-])$。
:::

::: lean thm:expectation-product-independent
:::

@prop:jd-functions-independent、$\mathbb{E}[g(X) h(Y)] = \mathbb{E}[g(X)] \, \mathbb{E}[h(Y)]$ 对于独立的 $X$ 和 $Y$ 以及可积的 $g(X)$、$h(Y)$ 成立。缺乏独立性时，该规则失效：$X$ 等于 $\pm 1$ 的概率为 $\frac12$，$\mathbb{E}[X \cdot X] = 1$ 但 $\mathbb{E}[X]^2 = 0$。

## 协方差

差值$\mathbb{E}[XY] - \mathbb{E}[X] \, \mathbb{E}[Y]$衡量$X$和$Y$偏离这一规则的程度。

::: definition def:covariance (协方差)
设$X$和$Y$具有有限的二阶矩，$\mathbb{E}[X^2] < \infty$和$\mathbb{E}[Y^2] < \infty$。$X$与$Y$的**协方差**是
$$ \operatorname{Cov}(X, Y) = \mathbb{E}\big[(X - \mathbb{E}[X])(Y - \mathbb{E}[Y])\big] . $$
若$\operatorname{Cov}(X, Y) = 0$，则变量是**不相关的**。
:::

::: lean def:covariance
:::

乘积是可积的，因为对实数$a$和$b$，有$|ab| \le \frac12 (a^2 + b^2)$。当$X$和$Y$倾向于同时高于各自的均值时，协方差为正；当其中一个倾向于高于均值而另一个低于均值时，协方差为负。

::: proposition prop:jd-covariance-rules (协方差的规则)
设$X$、$Y$、$Z$具有有限的二阶矩，且设$a, b, c \in \mathbb{R}$。则：

1. $\operatorname{Cov}(X, Y) = \mathbb{E}[XY] - \mathbb{E}[X] \, \mathbb{E}[Y]$;
2. $\operatorname{Cov}(X, Y) = \operatorname{Cov}(Y, X)$ 和 $\operatorname{Cov}(X, X) = \operatorname{Var}(X)$；
3. $\operatorname{Cov}(aX + bY + c, Z) = a \operatorname{Cov}(X, Z) + b \operatorname{Cov}(Y, Z)$;
4. 如果$X$和$Y$相互独立，则$\operatorname{Cov}(X, Y) = 0$。
:::

::: proof
把$\mu = \mathbb{E}[X]$和$\nu = \mathbb{E}[Y]$放在一起。展开$(X - \mu)(Y - \nu) = XY - \nu X - \mu Y + \mu\nu$，并利用线性性取期望：$\mathbb{E}[XY] - \nu\mu - \mu\nu + \mu\nu$。这是第一部分。第二部分由定义和@def:variance得出。对于第三部分，$aX + bY + c$减去其均值是$a(X - \mu) + b(Y - \nu)$，线性性给出结论。第四部分由第一部分和@thm:expectation-product-independent推出。
:::

::: lean prop:jd-covariance-rules
:::

::: example ex:jd-die-and-sum (一个骰子和点数之和)
设$X$和$Y$为两个独立的公平骰子，$S = X + Y$。由第3部分、第4部分和第2部分，$\operatorname{Cov}(X, S) = \operatorname{Cov}(X, X) + \operatorname{Cov}(X, Y) = \operatorname{Var}(X) = \frac{35}{12}$。协方差为正，符合预期。对于单位正方形上的密度$x + y$（@ex:jd-x-plus-y），$\mathbb{E}[XY] = \frac13$且$\mathbb{E}[X] = \mathbb{E}[Y] = \int_0^1 x(x + \frac12) \, dx = \frac{7}{12}$，所以$\operatorname{Cov}(X, Y) = \frac13 - \frac{49}{144} = -\frac{1}{144}$，是一个很小的负值。
:::

## 和的方差

::: theorem thm:variance-of-sum (和的方差)
设$X_1, \ldots, X_n$具有有限的二阶矩。则
$$ \operatorname{Var}(X_1 + \cdots + X_n) = \sum_{i=1}^n \operatorname{Var}(X_i) + 2 \sum_{1 \le i < j \le n} \operatorname{Cov}(X_i, X_j) . $$
如果$X_i$两两不相关，尤其当它们相互独立时，则$\operatorname{Var}(X_1 + \cdots + X_n) = \operatorname{Var}(X_1) + \cdots + \operatorname{Var}(X_n)$。
:::

::: proof
在第1项和第2项中分别应用@prop:jd-covariance-rules的第2部分和第3部分，
$$ \operatorname{Var}\Big( \sum_i X_i \Big) = \operatorname{Cov}\Big( \sum_i X_i, \sum_j X_j \Big) = \sum_{i} \sum_{j} \operatorname{Cov}(X_i, X_j) . $$
其中$i = j$的项是方差。其中$i \ne j$的项成对出现，$\operatorname{Cov}(X_i, X_j) = \operatorname{Cov}(X_j, X_i)$。由@prop:jd-covariance-rules的第4部分，独立变量不相关。
:::

::: lean thm:variance-of-sum
:::

::: example ex:jd-negative-binomial-variance (负二项分布的方差)
设$N_r$为成功概率$p$的独立试验中，第$r$次成功出现时的试验序号，因此$N_r \sim \operatorname{NegBin}(r, p)$。由@ex:jd-geometric-gaps，$N_r = G_1 + \cdots + G_r$，其中$G_i \sim \operatorname{Geom}(p)$相互独立，且每个的方差为$(1 - p)/p^2$（@prop:dl-geometric-mean-variance）。由@thm:variance-of-sum，
$$ \operatorname{Var}(N_r) = r \, \frac{1 - p}{p^2} . $$
同样，二项变量是$n$个独立指示变量之和，每个指示变量的方差为$p(1 - p)$，由此再次得到$\operatorname{Var}(X) = np(1 - p)$（@thm:binomial-mean-variance）。
:::

::: example ex:jd-sample-mean (例题：多次测量的平均值)
设$X_1, \ldots, X_n$相互独立，具有相同的均值$\mu$和相同的方差$\sigma^2$，例如对同一长度进行的$n$次测量。它们的平均值$\bar X = (X_1 + \cdots + X_n)/n$满足$\mathbb{E}[\bar X] = \mu$，且
$$ \operatorname{Var}(\bar X) = \frac{1}{n^2} \operatorname{Var}(X_1 + \cdots + X_n) = \frac{1}{n^2} \cdot n \sigma^2 = \frac{\sigma^2}{n} . $$
样本均值的标准差是 $\sigma / \sqrt n$：测量值数量变为原来的四倍时，误差减半。切比雪夫不等式（@thm:chebyshev-inequality）给出 $\mathbb{P}(|\bar X - \mu| \ge \varepsilon) \le \sigma^2 / (n \varepsilon^2)$，当 $n \to \infty$ 趋于无穷大时，它趋于 0。这就是大数定律的弱形式，见第10章。
:::

## 相关性

协方差的单位是：当长度单位为米时，其单位是平方米。为了得到一个无量纲的数，需除以标准差。

::: definition def:correlation (相关性)
设$X$和$Y$具有有限的二阶矩和正的方差。$X$和$Y$的**相关系数**，或称它们之间的**相关性**，为
$$ \rho(X, Y) = \frac{\operatorname{Cov}(X, Y)}{\sqrt{\operatorname{Var}(X) \operatorname{Var}(Y)}} . $$
:::

::: lean def:correlation
:::

对于$a, c > 0$，$\rho(aX + b, cY + d) = \rho(X, Y)$：相关性不随单位改变。其取值在$[-1, 1]$内，这由期望的不等式给出；该不等式是向量柯西-施瓦茨不等式的概率形式（@prop:rn-cauchy-schwarz-sums）。

::: theorem thm:cauchy-schwarz-expectation (Cauchy-Schwarz 不等式)
设$X$和$Y$具有有限的二阶矩。则
$$ \mathbb{E}[XY]^2 \le \mathbb{E}[X^2] \, \mathbb{E}[Y^2] . $$
等号成立当且仅当对某两个不全为0的数$a$和$b$，有$\mathbb{P}(aX = bY) = 1$。
:::

::: proof
若$\mathbb{E}[X^2] = 0$，则对$X^2$和每一水平$1/k$应用马尔可夫不等式，得$X = 0$以概率1成立。于是$XY = 0$以概率1成立，两边均为0，而$a = 1$、$b = 0$可用。现设$\mathbb{E}[X^2] > 0$。对每个实数$t$，
$$ 0 \le \mathbb{E}\big[(tX - Y)^2\big] = t^2 \, \mathbb{E}[X^2] - 2t \, \mathbb{E}[XY] + \mathbb{E}[Y^2] . $$
关于$t$的二次多项式，首项系数为正，且从不取负值，因此至多有一个实根，所以其判别式至多为0：$4 \mathbb{E}[XY]^2 - 4 \mathbb{E}[X^2] \mathbb{E}[Y^2] \le 0$。等号成立意味着有二重根$t_0$，此时$\mathbb{E}[(t_0 X - Y)^2] = 0$，故$t_0 X = Y$以概率1成立。反之，若$aX = bY$以概率1成立，则当$b = 0$时$X = 0$，或$Y = tX$且$t = a/b$，两种情况下两边都相等。
:::

::: lean thm:cauchy-schwarz-expectation
:::

::: proposition prop:correlation-bounds (相关性的界限)
设$X$和$Y$具有有限的二阶矩和正的方差。则$-1 \le \rho(X, Y) \le 1$。此外，$\rho(X, Y) = 1$当且仅当对某个$a > 0$和$b$，$Y = aX + b$以概率1成立；而$\rho(X, Y) = -1$当且仅当对某个$a < 0$，此式成立。
:::

::: proof
对$X' = X - \mathbb{E}[X]$和$Y' = Y - \mathbb{E}[Y]$应用@thm:cauchy-schwarz-expectation，得到$\operatorname{Cov}(X, Y)^2 \le \operatorname{Var}(X) \operatorname{Var}(Y)$，因此$\rho^2 \le 1$。若$|\rho| = 1$，则取等号，所以对某个$t$，$Y' = t X'$以概率1成立（这里定理中的$b \ne 0$，因为$\operatorname{Var}(Y) > 0$）。于是$Y = tX + (\mathbb{E}[Y] - t\,\mathbb{E}[X])$，且$\operatorname{Cov}(X, Y) = t \operatorname{Var}(X)$与$t$同号。反之，若$Y = aX + b$，则$\operatorname{Cov}(X, Y) = a \operatorname{Var}(X)$且$\operatorname{Var}(Y) = a^2 \operatorname{Var}(X)$，因此$\rho = a / |a|$。
:::

::: lean prop:correlation-bounds
:::

对于骰子与点数之和，$\operatorname{Var}(S) = 2 \cdot \frac{35}{12}$且$\rho(X, S) = \frac{35/12}{\sqrt{35/12 \cdot 35/6}} = \frac{1}{\sqrt2} \approx 0.71$。@fig:jd-correlation-gallery展示了具有不同相关系数的点云。相关性衡量点云接近一条直线的程度，而不是直线的斜率。

::: figure fig:jd-correlation-gallery {fig=p1-correlation-gallery width=1}
来自二元正态分布（@sec:jd-bivariate-normal）的200组模拟数据对，相关系数分别为$-0.9$、$-0.5$、$0$、$0.5$和$0.9$。$|\rho|$越接近1，点云越接近一条直线。符号给出直线的方向。
:::

## 不相关不等于独立

独立变量是不相关的。反之不成立。设$X$取值$-1$、$0$、$1$，每种取值的概率均为$\frac13$，且设$Y = X^2$。则$\mathbb{E}[X] = 0$与$XY = X^3 = X$，因此$\operatorname{Cov}(X, Y) = \mathbb{E}[X] - \mathbb{E}[X] \, \mathbb{E}[Y] = 0$。但$Y$是$X$的函数：$\mathbb{P}(X = 0, Y = 0) = \frac13$，而$\mathbb{P}(X = 0) \, \mathbb{P}(Y = 0) = \frac19$。@fig:jd-zero-correlation-dependent展示了这个例子以及一个连续的例子。

::: figure fig:jd-zero-correlation-dependent {fig=p1-zero-correlation-dependent width=1}
不相关但相依。(a) $X$在$\{-1, 0, 1\}$上均匀分布，$Y = X^2$：联合概率质量函数的三个点，每个点的概率为$\frac13$。(b) $X$在$[-1, 1]$上均匀分布，$Y = X^2$，200组模拟数据对。穿过这些点的最佳直线是水平线$y = \mathbb{E}[Y] = \frac13$（虚线）：没有线性趋势，尽管$Y$是$X$的函数。
:::

::: pitfall pit:jd-correlation-linear (相关性衡量线性依赖关系。)
相关性接近0并不意味着$X$和$Y$无关。它意味着没有一条直线能描述它们，就像图中的抛物线一样。相关性接近1并不意味着$X$导致$Y$：两者可能都随第三个变量变化，例如冰淇淋销量和晒伤人数都随天气变化。
:::

::: check chk:jd-covariance
1. 设$X$与$Y$相互独立，且具有$\operatorname{Var}(X) = 4$与$\operatorname{Var}(Y) = 9$。求$\operatorname{Var}(2X - Y)$与$\operatorname{Cov}(X + Y, X - Y)$。
2. 求变量$X$的$\rho(X, -3X + 5)$，设其方差为正。
3. 一枚公平硬币抛掷10次；$H$是正面的次数，$T$是反面的次数。求$\operatorname{Cov}(H, T)$和$\rho(H, T)$。
:::
