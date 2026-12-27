---
title: 带证明的函数
---

许多组合函数没有凸性。但一个值$f(x)$通常有证书：一张列出对它重要的坐标及其权重的清单，权重说明各坐标的重要程度。如果$y$在重要坐标上与$x$一致，那么$f(y)$不可能比$f(x)$小很多。凸距离正是为这类函数设计的，因为它允许对每个$x$取不同的权重。

::: theorem thm:tcd-weights (带权重的函数) {lean="none: rests on thm:tcd-talagrand"}
设$f : S \to \mathbb{R}$为博雷尔函数，且设$\sigma > 0$。假设对每个$x \in S$，存在向量$\alpha(x) \in \mathbb{R}^n$，满足$\alpha_i(x) \ge 0$和$\lvert \alpha(x) \rvert \le \sigma$，使得
$$ f(x) \le f(y) + \sum_{i=1}^n \alpha_i(x) \, \mathbf{1}_{x_i \ne y_i} \qquad \text{for all } y \in S . $$ {#eq:tcd-weights}
设$Mf$为$f(X)$的中位数。则对每个$t \ge 0$，
$$ \mathbb{P}\big( f(X) \ge Mf + t \big) \le 2e^{-t^2/(4\sigma^2)} , \qquad \mathbb{P}\big( f(X) \le Mf - t \big) \le 2e^{-t^2/(4\sigma^2)} . $$ {#eq:tcd-weights-tails}
:::

权重取决于$x$，而不取决于$y$。我们不要求$\alpha$是$x$的可测函数。有界差是特例$\alpha_i(x) = c_i$，其中$\sigma^2 = \sum c_i^2$。

::: proof
设$a \in \mathbb{R}$和$t > 0$，并设$A = \{ f \le a \}$和$D = \{ f \ge a + t \}$。假设两个集合都非空，并设$x \in D$。对所有$y \in A$，由@eq:tcd-weights得$\sum_i \alpha_i(x) \mathbf{1}_{x_i \ne y_i} \ge f(x) - f(y) \ge t$。因此$\alpha(x) \ne 0$。取@def:tcd-convex-distance中的价格$\alpha(x)/\lvert \alpha(x) \rvert$，得到$d_T(x, A) \ge t/\lvert \alpha(x) \rvert \ge t/\sigma$。由@cor:tcd-borel得$\mathbb{P}(f \le a) \, \mathbb{P}(f \ge a + t) \le e^{-t^2/(4\sigma^2)}$。若其中一个集合为空，结论显然成立。水平$a = Mf$给出上尾，$a = Mf - t$给出下尾。对于$t = 0$，两个界都等于$2$。
:::

## 取决于取值的权重

对于一个计算某事物数量的函数，$\alpha(x)$的长度通常随$f(x)$增长。

::: proposition prop:tcd-self (由函数控制的权重) {lean="none: rests on thm:tcd-talagrand"}
设$f : S \to [0, \infty)$为博雷尔函数，满足@eq:tcd-weights，其中$\alpha_i(x) \ge 0$且$\lvert \alpha(x) \rvert^2 \le f(x)$。则对$a \ge 0$和$t > 0$，
$$ \mathbb{P}\big( f(X) \le a \big) \, \mathbb{P}\big( f(X) \ge a + t \big) \le \exp\Big( -\frac{t^2}{4(a + t)} \Big) . $$ {#eq:tcd-self}
特别地，$\mathbb{P}(f(X) \ge Mf + t) \le 2 e^{-t^2/(4(Mf + t))}$；若$Mf > 0$，则$\mathbb{P}(f(X) \le Mf - t) \le 2e^{-t^2/(4Mf)}$。
:::

::: proof
设$A = \{ f \le a \}$非空，且设$f(x) \ge a + t$。对所有$y \in A$，式@eq:tcd-weights中的和至少为$f(x) - a > 0$。除以$\lvert \alpha(x) \rvert \le \sqrt{f(x)}$：
$$ d_T(x, A) \ge \frac{f(x) - a}{\sqrt{f(x)}} = \sqrt{f(x)} - \frac a{\sqrt{f(x)}} \ge \sqrt{a + t} - \frac a{\sqrt{a + t}} = \frac t{\sqrt{a + t}} , $$
因为差值随$f(x)$增大。现在由@cor:tcd-borel得@eq:tcd-self。水平$a = Mf$和$a = Mf - t$给出两个尾界。对于$t > Mf$，下尾为$0$，因为$f \ge 0$。
:::

一个例子是$\{0, 1\}^n$中满足$x_i = 1$的坐标个数，其中$\alpha_i(x) = x_i$。

## 递增子列

设$X_i = (U_i, V_i)$为正方形$[0, 1]^2$中的$n$个独立均匀点。递增链是这些点的一个子集，其中$U_i < U_j$蕴含$V_i < V_j$，且任意两点没有相同的坐标。设$L_n$为递增链的最大大小。@fig:tcd-increasing展示了一个样本。若按第一个坐标将点排序，则其第二个坐标的顺序是均匀随机的。因此，$L_n$服从$n$个数的随机排列中最长递增子序列长度的分布。

::: figure fig:tcd-increasing {fig=p8-tcd-increasing width=1.0 panels=2}
左图：正方形中的$200$个随机点，以及一个规模最大的递增链，共$25$个点。右图：$2{,}000$个样本中$L_n$的取值，其中$n = 10^4$。中位数为$192$（圆点）。轴下方的条形是从@cor:tcd-increasing出发、概率至少为$0.95$的区间。
:::

::: corollary cor:tcd-increasing (最长链的波动) {lean="none: rests on thm:tcd-talagrand"}
设$M$为$L_n$的中位数。则$1 \le M \le 3 \sqrt n$，且对$t > 0$，
$$ \mathbb{P}(L_n \ge M + t) \le 2e^{-t^2/(4(M + t))} , \qquad \mathbb{P}(L_n \le M - t) \le 2e^{-t^2/(4M)} . $$ {#eq:tcd-increasing}
特别是 $\mathbb{P}\big( \lvert L_n - M \rvert \ge s n^{1/4} \big) \le 4e^{-s^2/16}$ 对于 $0 \le s \le n^{1/4}$。
:::

::: proof
*权重。* 对$x \in ([0, 1]^2)^n$，令$L(x)$为链的最大大小。它是博雷尔函数，因为有限多个指标集中的每一个都是博雷尔集上的链。选取一个最大链$I(x)$，并令$\alpha_i(x) = 1$（当$i \in I(x)$时），否则令$0$。对任意$y$，满足$x_i = y_i$的指标$i \in I(x)$构成$y$的一个链，因此$L(y) \ge L(x) - \sum_i \alpha_i(x) \mathbf{1}_{x_i \ne y_i}$。这就是@eq:tcd-weights，且$\lvert \alpha(x) \rvert^2 = L(x)$。所以由@prop:tcd-self得@eq:tcd-increasing。

*中位数。* 因为$L_n \ge 1$，所以$M \ge 1$。当$n = 1$时，中位数是$1$。设$n \ge 2$和$k = \lceil 3\sqrt n \rceil$，于是$k \ge 5$。一个固定的$k$个指标构成的集合成为链的概率为$1/k!$。由并集界和$k! \ge (k/e)^k$，
$$ \mathbb{P}(L_n \ge k) \le \binom nk \frac1{k!} \le \frac{n^k}{(k!)^2} \le \Big( \frac{e^2n}{k^2} \Big)^k \le \Big( \frac{e^2}9 \Big)^5 < 0.38 . $$
如果中位数高于$3 \sqrt n$，那么$L_n \ge k$的概率至少为$\frac12$。

*窗口。* 对于$t = sn^{1/4} \le \sqrt n$，有$M + t \le 4 \sqrt n$，所以两个指数至多为$-\frac{s^2 \sqrt n}{16 \sqrt n}$。对于$s = 0$，该界显然成立。
:::

所以$L_n$至多为$\sqrt n$阶，其波动至多为$n^{1/4}$阶。

::: example ex:tcd-lis (一万个点)
在$2{,}000$个样本中，当$n = 10^4$时，$L_n$的中位数为$192$，标准差为$4.0$。取$M = 192$，@eq:tcd-increasing给出长度为$125.4$的区间，它以至少$0.95$的概率包含$L_n$。
:::

::: check chk:tcd-certificate
1. 设$f(x) = \max_i x_i$在$[0, 1]^n$上。求权重，使$\sigma = 1$。
2. 为什么$\alpha_i(x) = 1$对所有$i$也是最长链的有效选择？它会带来什么结果？
:::
