---
title: 狄利克雷级数在哪里收敛
---

::: definition def:ands-dirichlet-series (狄利克雷级数)
设$a_1, a_2, \dots$为复数。以这些系数构成的狄利克雷级数，是关于复变量$s = \sigma + it$的级数$F(s) = \sum_{n = 1}^{\infty} a_n n^{-s}$。如果部分和$\sum_{n \le N} a_n n^{-s}$有极限，就说它在$s$处收敛。
:::

幂级数在一个圆盘内收敛，并且在圆盘内每一点都绝对收敛。对狄利克雷级数来说，这两方面都会改变。看这个交错级数
$$ \sum_{n = 1}^{\infty} \frac{(-1)^{n + 1}}{n^s} = 1 - \frac{1}{2^s} + \frac{1}{3^s} - \frac{1}{4^s} + \cdots . $$ {#eq:ands-alternating}
对实数$s > 0$，各项交替变号并趋于0，因此级数收敛。对$\sigma \le 0$，各项不趋于0，级数发散。但绝对值级数是$\zeta(\sigma)$，它需要$\sigma > 1$。在带形$0 < \sigma \le 1$内，级数只靠符号才收敛。在$s = \frac12$处，部分和$S_{1000} = 0.5891$和$S_{1001} = 0.6207$位于极限$0.6049$的两侧。在$s = -\frac15$处，它们为$-1.5371$和$2.4448$。@fig:ands-half-planes在三个复数点处显示了同样的情况。

::: figure fig:ands-half-planes {fig=t3-ands-half-planes width=1}
（a）交错级数在$\sigma > 0$（浅色）处收敛，在$\sigma > 1$（深色）处绝对收敛。三个标记点都有$t = 5$。（b）至（d）部分和$S_1, \dots, S_{40}$在复平面上这些点处，按顺序连接。在（b）和（c）中，空心圆是极限。
:::

## 半平面与角

::: theorem thm:ands-convergence (在半平面内收敛)
设狄利克雷级数 $F(s) = \sum a_n n^{-s}$ 在 $s_0 = \sigma_0 + it_0$ 处收敛。这可能是条件收敛。

（a）级数在每个满足$\sigma > \sigma_0$的$s$处收敛。对每个角$0 < \alpha < \frac\pi2$，它在所有满足$\lvert \arg(s - s_0) \rvert \le \alpha$的$s$中$s_0$组成的集合上一致收敛。

（b）函数$F$在$\sigma > \sigma_0$内全纯，并且对每个$k \ge 1$有$F^{(k)}(s) = \sum_{n = 1}^{\infty} \frac{(-\log n)^k a_n}{n^s}$。
:::

::: proof
（a）设$\varepsilon > 0$。选择$N$，使得$R(u) = \sum_{N < n \le u} a_n n^{-s_0}$对所有$u > N$满足$\lvert R(u) \rvert \le \varepsilon$。设$w = s - s_0$的实部为$\delta > 0$。对于$M > N$，用系数$a_n n^{-s_0}$作分部求和，取$f(u) = u^{-w}$，并取$m = N + 1$，得到
$$ \sum_{N < n \le M} \frac{a_n}{n^s} = R(M) M^{-w} + w \int_{N + 1}^{M} R(u)\, u^{-w - 1}\, du . $$ {#eq:ands-tail}
这里$\lvert u^{-w - 1} \rvert = u^{-\delta - 1}$，且$\int_1^\infty u^{-\delta - 1}\, du = \frac1\delta$。所以
$$ \Big\lvert \sum_{N < n \le M} \frac{a_n}{n^s} \Big\rvert \le \varepsilon + \varepsilon\, \frac{\lvert w \rvert}{\delta} = \varepsilon \Big( 1 + \frac{1}{\cos \arg w} \Big) \le \varepsilon \Big( 1 + \frac{1}{\cos \alpha} \Big) , $$
当$\lvert \arg w \rvert \le \alpha$时成立。数$N$不依赖于$s$。在$s = s_0$处，和至多为$\varepsilon$。由柯西准则，级数在这个集合上一致收敛。每个满足$\sigma > \sigma_0$的$s$都在某个这样的集合中。

（b）在半平面$\sigma > \sigma_0$内的任一闭圆盘上，连续函数$\lvert \arg(s - s_0) \rvert$有最大值，且小于$\frac\pi2$。所以由（a），部分和在每个闭圆盘上一致收敛。由@thm:cif-weierstrass，极限函数全纯，并且可以逐项求导。
:::

因子$\frac{\lvert w \rvert}{\delta} = \frac{1}{\cos \arg w}$正是我们所损失的（@fig:ands-sector）。当$s$在远离$s_0$处靠近直线$\sigma = \sigma_0$时，它没有界。更好的证明能否给出整个半平面上的均匀收敛？下一个例子说明不能。

::: figure fig:ands-sector {fig=t3-ands-sector width=0.9}
（a）以$s_0$为顶点的角，在其中收敛是一致的。对于$w = s - s_0$，$\lvert w \rvert$与实部$\delta$之比为$1/\cos \arg w$。（b）这个比作为角的函数。
:::

::: example ex:ands-not-uniform (在半平面内不一致收敛)
设$F(s) = \sum_{n \ge 2} \frac{1}{n^s \log n}$，$s_0 = 1 + i$。

级数在$s_0$处收敛。为此，把$n^{-1 - i}$与积分比较。对于$n \le u \le n + 1$，有$\lvert n^{-1 - i} - u^{-1 - i} \rvert \le \frac{2}{n^2}$，因为$u^{-1 - i}$的导数的绝对值为$\sqrt2\, u^{-2}$。而$\int_1^x u^{-1 - i}\, du = i(x^{-i} - 1)$有界。因此，和$S(x) = \sum_{2 \le n \le x} n^{-1 - i}$有界。由分部求和，$\frac{1}{n^{1 + i} \log n}$到$x$的和为$\frac{S(x)}{\log x} + \int_2^x \frac{S(u)}{u \log^2 u}\, du$，而它有极限。

在$s = 1$处，由积分判别法可知级数$\sum \frac{1}{n \log n}$发散。各项均为正数，因此$F(\sigma)$在$\sigma \to 1$时没有上界。如果收敛在$\sigma > 1$上是一致的，那么$F$与它的某个部分和之差的绝对值至多为 1，对所有这样的$s$都成立。但部分和在$s = 1$附近有界，而$F$无界。因此收敛在$\sigma > 1$上不一致。$1 + i$处的角避开了点 1。
:::

## 两个横坐标

设$\sigma_c$为级数收敛点实部的下确界。由@thm:ands-convergence知，级数在$\sigma > \sigma_c$处收敛，在$\sigma < \sigma_c$处发散。数$\sigma_c$是该级数的**收敛轴**。若级数处处收敛，则记为$\sigma_c = -\infty$；若处处发散，则记为$\sigma_c = \infty$。在直线$\sigma = \sigma_c$上，这两种情况都可能发生。

绝对收敛仅取决于$\sigma$，且$\sigma$越大越有利。因此也存在一个数$\sigma_a$，使得当$\sigma > \sigma_a$时级数绝对收敛，而当$\sigma < \sigma_a$时则不绝对收敛。这个数称为**绝对收敛的横坐标**。

::: proposition prop:ands-abscissas (横坐标的距离)
对于每一个狄利克雷级数$\sigma_c \le \sigma_a \le \sigma_c + 1$都成立。
:::

::: proof
绝对收敛意味着收敛，因此 $\sigma_c \le \sigma_a$。对于第二个不等式，设级数在 $s_0$处收敛，并设 $\sigma > \sigma_0 + 1$。项 $a_n n^{-s_0}$趋于 0，所以 $\lvert a_n \rvert \le C n^{\sigma_0}$对某个常数 $C$成立。于是 $\lvert a_n n^{-s} \rvert \le C n^{-(\sigma - \sigma_0)}$，且 $\sum n^{-(\sigma - \sigma_0)}$收敛。
:::

交错级数具有$\sigma_c = 0$和$\sigma_a = 1$，因此距离1出现。对于系数$\ge 0$，两个数相等。在@exr:ands-gap中，你为0到1之间的每个距离构建一个级数。

## 函数作为积分

::: proposition prop:ands-integral-formula (积分公式)
设$A(x) = \sum_{n \le x} a_n$，并设$\sigma_c$为$F(s) = \sum a_n n^{-s}$的收敛横坐标。对每个$\theta > \max(0, \sigma_c)$，当$x \ge 1$时都有$A(x) = O(x^\theta)$。该常数依赖于$\theta$和序列。对于$\sigma > \max(0, \sigma_c)$，
$$ F(s) = s \int_1^\infty \frac{A(x)}{x^{s + 1}}\, dx , $$ {#eq:ands-integral-formula}
且该积分绝对收敛。
:::

::: proof
该级数在$\theta$处收敛，因此和$B(x) = \sum_{n \le x} a_n n^{-\theta}$有界，即$\lvert B(x) \rvert \le C$。对系数$a_n n^{-\theta}$和$f(u) = u^\theta$进行部分求和，得到
$$ \lvert A(x) \rvert = \Big\lvert B(x) x^\theta - \theta \int_1^x B(u) u^{\theta - 1}\, du \Big\rvert \le C x^\theta + C (x^\theta - 1) \le 2C x^\theta . $$
现在设 $\sigma > \max(0, \sigma_c)$，并在这两个数之间选取 $\theta$。用 $a_n$ 和 $f(u) = u^{-s}$ 进行部分求和得到
$$ \sum_{n \le x} \frac{a_n}{n^s} = \frac{A(x)}{x^s} + s \int_1^x \frac{A(u)}{u^{s + 1}}\, du . $$
第一项最多为$2C x^{\theta - \sigma}$，且趋于0。被积函数最多为$2C u^{\theta - \sigma - 1}$，因此积分绝对收敛。
:::

对于交错级数$A(x)$仅取1或0，且积分在$\sigma > 0$上绝对收敛，尽管级数在$\sigma \le 1$上不收敛。

::: pitfall pit:ands-zero
$\sigma > 0$是必要条件。设$a_1 = 1$和$a_n = 0$对$n \ge 2$成立。则$F(s) = 1$对所有$s$成立。但$A(x) = 1$对$x \ge 1$成立，且$\int_1^\infty x^{-s - 1}\, dx$在$\sigma \le 0$时发散。
:::

当级数在$0$处收敛时，会发生什么变化？那么$A(x)$的极限是$F(0)$，且一般情况下这个极限不为0。我们用尾部$R(x) = F(0) - A(x) = \sum_{n > x} a_n$代替$A(x)$。对于每一个$\sigma > \sigma_c$，包括负数，我们都得到
$$ F(s) = F(0) - s \int_1^\infty \frac{R(x)}{x^{s + 1}}\, dx . $$ {#eq:ands-tail-formula}
把$A = F(0) - R$代入证明的最后一个等式。含$F(0)$的项相加得$F(0)$，其余各项为$-\frac{R(x)}{x^s} - s \int_1^x \frac{R(u)}{u^{s + 1}}\, du$。假设$\sigma_c < 0$，并取$\theta$满足$\sigma_c < \theta < \min(0, \sigma)$。证明中的第一个论证针对关于$n > x$的求和，给出$R(x) = O(x^\theta)$。因此边界项趋于 0，积分收敛。若$\sigma_c = 0$，则$\sigma > 0$，此时只需$R(x)$有界。

::: check chk:ands-convergence
1. 一个级数在$2 + 3i$处收敛，在$1 - i$处发散。你知道关于$\sigma_c$和$\sigma_a$的什么信息？
2. 系数满足$\lvert a_n \rvert \le 5 \sqrt n$。对于哪些$s$，能确信级数收敛？
3. 使用@eq:ands-integral-formula证明$\big\lvert \sum (-1)^{n + 1} n^{-s} \big\rvert \le \frac{\lvert s \rvert}{\sigma}$对$\sigma > 0$成立。
:::
