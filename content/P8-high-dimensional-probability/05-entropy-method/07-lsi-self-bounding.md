---
title: 自身给出界的函数
---

对最长递增链@thm:lsi-bounded-differences，取$c_i = 1$给出量级为$\sqrt n$的涨落范围。但由@eq:lsi-chain，标准差至多为$\sqrt{\mathbb{E}L_n}$，小得多。

::: theorem thm:lsi-modified (修正的log-Sobolev不等式) {lean="none: rests on thm:lsi-tensorization"}
设 $Z = f(X)$，对每个 $i$，令 $Z_i$为坐标 $X_j$的实可测函数，且满足 $j \ne i$。定义 $\phi(u) = e^u - 1 - u$。若 $\lambda \in \mathbb{R}$且 $\mathbb{E} e^{\lambda Z} < \infty$，则
$$ \operatorname{Ent}(e^{\lambda Z}) \le \sum_{i=1}^n \mathbb{E}\big[ e^{\lambda Z} \phi\big( -\lambda (Z - Z_i) \big) \big] . $$ {#eq:lsi-modified}
:::

这个想法来自@eq:lsi-leave-out：方差是$(Y - u)^2$的最小平均值，熵是类似表达式的最小平均值。

::: proof
设$Y \ge 0$的均值为$m > 0$，且设$u > 0$。则
$$ \mathbb{E}\Big[ Y \log \frac Yu - Y + u \Big] = \operatorname{Ent}(Y) + m \log \frac mu - m + u \ge \operatorname{Ent}(Y) , $$ {#eq:lsi-entropy-least}
因为 $\log \frac um \le \frac um - 1$。将此结论用于对 $X_i$ 求平均，其中取 $Y = e^{\lambda Z}$ 和 $u = e^{\lambda Z_i}$。左侧的变量变为
$$ e^{\lambda Z} \lambda (Z - Z_i) - e^{\lambda Z} + e^{\lambda Z_i} = e^{\lambda Z} \phi\big( -\lambda(Z - Z_i) \big) . $$
取平均，并用@thm:lsi-tensorization求和。
:::

::: definition def:lsi-self-bounding (自界函数)
一个可测函数$f \ge 0$在$S_1 \times \cdots \times S_n$上称为**自界函数**，如果存在可测函数$f_i$，其中$f_i$与$x_i$无关，使得对所有$x$成立。
$$ 0 \le f(x) - f_i(x) \le 1 \quad (i = 1, \ldots, n) , \qquad \sum_{i=1}^n \big( f(x) - f_i(x) \big) \le f(x) . $$ {#eq:lsi-self-bounding}
:::

如果$x$和$y$在一个坐标上不同，那么$f(x) \le f_i(x) + 1 = f_i(y) + 1 \le f(y) + 1$。因此，自界函数是有界的。长度 $L_n$ 为 1，这由@eq:lsi-chain可知。另一个例子是$x_1, \ldots, x_n$中不同取值的个数。如果去掉$x_i$，那么当$x_i$只出现一次时，这个数减少 $1$，否则不变。

::: theorem thm:lsi-self-bounding (自界函数的尾部) {lean="none: rests on thm:lsi-modified"}
设$f$为自界函数，$Z = f(X)$，且$m = \mathbb{E}Z > 0$。那么对所有$\lambda \in \mathbb{R}$
$$ \log \mathbb{E} e^{\lambda(Z - m)} \le m \big( e^\lambda - 1 - \lambda \big) . $$ {#eq:lsi-poisson-mgf}
设$h(u) = (1 + u) \log(1 + u) - u$适用于$u \ge -1$，
$$ \mathbb{P}(Z \ge m + t) \le e^{-m h(t/m)} \quad (t \ge 0) , \qquad \mathbb{P}(Z \le m - t) \le e^{-m h(-t/m)} \le e^{-t^2/(2m)} \quad (0 \le t \le m) . $$ {#eq:lsi-self-bounding-tails}
:::

@eq:lsi-poisson-mgf的右边是均值为$m$的泊松变量同一平均值的对数。

::: proof
函数$\phi$是凸函数，且$\phi(0) = 0$，因此当$0 \le u \le 1$时$\phi(-\lambda u) \le u \, \phi(-\lambda)$。结合$Z_i = f_i(X)$、@thm:lsi-modified以及@eq:lsi-self-bounding的第二部分，可得
$$ \operatorname{Ent}(e^{\lambda Z}) \le \phi(-\lambda) \, \mathbb{E}\Big[ e^{\lambda Z} \sum_{i=1}^n (Z - Z_i) \Big] \le \phi(-\lambda) \, \mathbb{E}[Z e^{\lambda Z}] . $$
设 $G(\lambda) = \log \mathbb{E} e^{\lambda Z}$。由 @eq:lsi-herbst-identity，除以 $\mathbb{E} e^{\lambda Z}$得 $\lambda G' - G \le \phi(-\lambda) G'$。由于 $\lambda - \phi(-\lambda) = 1 - e^{-\lambda}$，此式为
$$ (1 - e^{-\lambda}) G'(\lambda) \le G(\lambda) . $$ {#eq:lsi-self-bounding-ode}
对于泊松分布，我们有 $G(\lambda) = m(e^\lambda - 1)$，且等号成立。因此我们与这个函数比较。当$\lambda \ne 0$时
$$ \frac{d}{d\lambda} \, \frac{G(\lambda)}{e^\lambda - 1} = \frac{e^\lambda \big( (1 - e^{-\lambda}) G'(\lambda) - G(\lambda) \big)}{(e^\lambda - 1)^2} \le 0 . $$
当$\lambda \to 0$时，商趋于$G'(0) = m$。因此当$\lambda > 0$时，它至多为$m$；当$\lambda < 0$时，它至少为$m$，此时分母$e^\lambda - 1$为负。两种情况下都有$G(\lambda) \le m(e^\lambda - 1)$，即@eq:lsi-poisson-mgf。

现在使用切诺夫界。对于上尾，取$\lambda = \log(1 + \frac tm)$。对于下尾，当$t < m$时取$\lambda = \log(1 - \frac tm)$；当$t = m$时令$\lambda \to -\infty$。指数为$-m h(\pm \frac tm)$。当$0 \le u \le 1$时，由对数的幂级数可得$h(-u) = \sum_{k \ge 2} \frac{u^k}{k(k-1)} \ge \frac{u^2}2$。
:::

由@eq:sgv-h-lower可知，上尾至多为$\exp\big( -\frac{t^2}{2m + 2t/3} \big)$。

::: example ex:lsi-chain-tails (再次考察最长递增链)
对于$n = 10^4$，取$m = 192.3$，即样本均值。@eq:lsi-self-bounding-tails中的界在$m - 36.4$处和$m + 38.9$处均为$0.025$。凸距离给出的窗口从低于中位数 $58.1$ 到高于中位数 $67.5$（@sec:tcd-limits）。数量级$n^{1/4}$相同，而真实数量级为$n^{1/6}$（@thm:tcd-bdj）。@fig:lsi-self-bounding展示了$n = 1{,}000$的情形。
:::

::: figure fig:lsi-self-bounding {fig=p8-lsi-self-bounding width=0.9 panels=1}
对于$n = 1{,}000$个点，长度 $L_n$ 的尾部的分布，采用对数刻度。实线：$20{,}000$个样本中满足$L_n \le x$的占比（均值左侧）以及满足$L_n \ge x$的占比（均值右侧）。虚线：@eq:lsi-self-bounding-tails的界，其中样本均值为$58.2$。
:::

熵方法也用于处理和的上确界。下面陈述下一个定理，不给出证明。

::: theorem thm:lsi-bousquet (Bousquet 不等式) {lean="none: not in Mathlib; the statement is quoted"}
设$X_1, \ldots, X_n$独立同分布，设$\mathcal{F} \ne \emptyset$是可数个可测函数组成的集合，满足$\mathbb{E}f(X_1) = 0$和$f \le 1$。设对每个$f \in \mathcal{F}$，$\sigma^2 < \infty$至少为$f(X_1)$的方差。令$Z = \sup_{f \in \mathcal{F}} \sum_{i=1}^n f(X_i)$，$v = n\sigma^2 + 2\mathbb{E}Z$，其中$v > 0$。那么对$t \ge 0$
$$ \mathbb{P}(Z \ge \mathbb{E}Z + t) \le e^{-v h(t/v)} . $$ {#eq:lsi-bousquet}
:::

这是 [@bousquet2002] 中的主要定理。[@boucheron2013，第 12 章] 中的证明使用了熵方法。对于单个函数$f$，我们有$\mathbb{E}Z = 0$，此时该定理就是 Bennett 不等式。

::: check chk:lsi-self-bounding
1. 证明：取值于$[0, 1]$的独立随机变量之和是自界函数。由此得到哪种尾部界？
2. $n$个取值于$[0, 1]$的数中的最大值是自界函数吗？
:::
