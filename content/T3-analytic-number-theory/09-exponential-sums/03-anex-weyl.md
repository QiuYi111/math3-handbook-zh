---
title: 韦伊的方法
---

相位$n^2\alpha$由$n$变到$n + 1$，经过$(2n + 1)\alpha$，对于无理数$\alpha$，它在模1意义下接近每一个值。韦伊的想法是考察$|S|^2$而不是$S$。在正方形中我们发现两个项的乘积，其相位是一个差值。

## 和的平方的展开

设$S = \sum_{n \le N} e(n^2\alpha)$。在$|S|^2 = S \bar S$中，记$n + h$为$S$的变量，$n$为$\bar S$的变量。乘积的相位为$(n + h)^2 \alpha - n^2 \alpha = 2hn\alpha + h^2\alpha$。固定$h$时，它对$n$是线性的，对$n$的求和是等比级数。@fig:anex-differencing展示了这些数对。

::: figure fig:anex-differencing {fig=t3-anex-differencing width=0.6}
正方形中的数对$(n, n + h)$，其中$N = 9$。每条对角线上都有一个$h$值，在每条对角线上相位对$n$是线性的。对角线$h = 3$上的点是黑色的。
:::

这一步称为**韦伊差分**：平方和是关于$h$的和，其中包含相位$f(n + h) - f(n)$的和。如果$f$是次数为$k$的多项式，则差分的次数为$k - 1$。经过$k - 1$步后，相位变为一次。

::: lemma lem:anex-differencing (重复差分)
设$k \ge 1$，$K = 2^{k - 1}$，$N \ge 1$。设$f$是次数至多为$k$的实系数多项式，$\alpha$是它在$x^k$处的系数，并设$I$是至多含$N$个整数的区间。对所有满足$|h_i| < N$的整数$h_1, \dots, h_{k - 1}$，存在区间$I(h)$（可能为空），每个都是$I$的一部分，使得
$$ \Big|\sum_{n \in I} e(f(n)) \Big|^K \le (2N)^{K - k} \sum_{|h_1| < N} \dots \sum_{|h_{k - 1}| < N} \Big|\sum_{n \in I(h)} e(k! \, h_1 \cdots h_{k - 1} \, n\alpha) \Big| . $$ {#eq:anex-differencing}
:::

::: proof
我们对 $k$ 进行归纳。当 $k = 1$ 时，该多项式为 $\alpha x + \beta$，且 $e(\beta)$ 的绝对值为 1。两边均为 $|\sum_{n \in I} e(n\alpha) |$。

设$k \ge 2$。对$|h| < N$，设$I_h$是由满足$n + h \in I$的$n \in I$组成的区间，并设$S_h = \sum_{n \in I_h} e(f(n + h) - f(n))$。则$|S|^2 = \sum_{|h| < N} S_h$。$h$至多取$2N$个值。指数为$\frac K2 \ge 1$时，均值不等式给出
$$ |S|^K \le \Big( \sum_{|h| < N} |S_h| \Big)^{K/2} \le (2N)^{K/2 - 1} \sum_{|h| < N} |S_h|^{K/2} . $$
多项式$f(x + h) - f(x)$的次数至多为$k - 1$，它在$x^{k - 1}$处的系数为$kh\alpha$。这对$h = 0$也成立，此时多项式为 0。对每个$S_h$应用$k - 1$的引理。相位变为$(k - 1)! \, h_2 \cdots h_{k - 1} \cdot kh \, n\alpha$，至多相差一个常数。$2N$的次数为$\frac K2 - 1 + \frac K2 - (k - 1) = K - k$。
:::

## 韦伊不等式

::: theorem thm:anex-weyl (韦伊)
设$k \ge 2$和$N \ge 1$为整数。设$f(x) = \alpha x^k + \alpha_1 x^{k - 1} + \dots + \alpha_k$，系数为实数，并设$|\alpha - \frac aq| \le \frac{1}{q^2}$，其中$a$和$q \ge 1$为整数，$\gcd(a, q) = 1$。则对每个$\varepsilon > 0$
$$ \sum_{n \le N} e(f(n)) = O_{k, \varepsilon}\Big( N^{1 + \varepsilon} \Big( \frac1q + \frac1N + \frac{q}{N^k} \Big)^{2^{1 - k}} \Big) . $$ {#eq:anex-weyl}
这个常数与系数或$q$无关。
:::

::: proof
设 $K = 2^{k - 1}$。若 $q > N^k$，则括号大于 1，平凡界已足够。因此设 $q \le N^k$。

*第1步：线性求和。* 由@lem:anex-differencing和@lem:anex-geometric可知，对$h_i$中的$\min(N, \frac12 \lVert k! \, h_1 \cdots h_{k - 1} \alpha \rVert^{-1})$求和后，$|S|^K$至多是该和的$(2N)^{K - k}$倍。

*第2步：单变量。* 如果$h_i$的乘积为0，那么其中至少有一个为0。这样的选择最多有$(k - 1) (2N)^{k - 2}$种，每种给出$N$个解。其余各项中令$m = k! \, |h_1 \cdots h_{k - 1}|$，于是$1 \le m \le k! \, N^{k - 1}$。一个给定的$m$最多来自$2^{k - 1} \tau(m)^{k - 1}$种选择，因为每个$|h_i|$都整除$m$。对每个$\varepsilon > 0$，由*除数界*$\tau(m) = O_\varepsilon(m^\varepsilon)$，这至多是$O_{k, \varepsilon}(N^\varepsilon)$。（证明：$\tau(m) m^{-\varepsilon}$是$\frac{j + 1}{p^{j\varepsilon}}$在$m$中各素数幂$p^j$上的乘积。若$p^\varepsilon \ge 2$，则每个这样的数至多为$\frac{j + 1}{2^j} \le 1$。对剩下的有限个素数，其值也有界。）因此$|S|^K = O_{k, \varepsilon}(N^{K - k + \varepsilon} (N^{k - 1} + \sum_m \min(N, \frac{1}{2 \lVert m\alpha \rVert})))$，其中求和遍历$m \le k! \, N^{k - 1}$。

*第3步：最小值之和。* 由@lem:anex-sum-minima(a)可知，对$m$的求和至多为$(k! \, N^{k - 1} q^{-1} + 1) (3N + q \log 8q)$。这等于$O_{k, \varepsilon}(N^\varepsilon (N^k q^{-1} + N^{k - 1} + N + q))$，因为$\log 8q = O_{k, \varepsilon}(N^\varepsilon)$在$q \le N^k$和$N \ge 2$处成立。（对于$N = 1$，定理无说明。）由于$k \ge 2$，项$N$至多为$N^{k - 1}$。合计
$$ |S|^K = O_{k, \varepsilon}\Big( N^{K + 2\varepsilon} \Big( \frac1q + \frac1N + \frac{q}{N^k} \Big) \Big) . $$
取阶数为$K$的根。$N$的指数变为$1 + \frac{2\varepsilon}{K} \le 1 + \varepsilon$。
:::

这是**韦伊关于指数和的不等式**。只有第一个系数有条件，因为差分会消去其余项。

如果$q$位于$N$与$N^{k - 1}$之间，括号至多为$\frac3N$，总和是$O(N^{1 - 2^{1 - k} + \varepsilon})$。对于$k = 2$来说，这是$N^{1/2 + \varepsilon}$，是通常的大小。

::: example ex:anex-golden-squares (第二次行走)
$\alpha = \frac{\sqrt 5 - 1}{2}$的渐近分数是$\frac{F_{j - 1}}{F_j}$，其中涉及斐波那契数$F_j$。对每个$N \ge 1$，都存在斐波那契数$q$满足$N \le q < 2N$。取这个$q$和$k = 2$，@eq:anex-weyl中的括号小于$\frac4N$。因此对每个$N$都有$\sum_{n \le N} e(n^2\alpha) = O_\varepsilon(N^{1/2 + \varepsilon})$。
:::

::: pitfall pit:anex-weyl-small
对于小的 $q$，这个界很弱，且该和确实很大。对于 $\alpha = \frac13$，我们得到 $|S| \approx 0.577 N$。一个无理数 $\alpha$，它非常接近分母较小的分数，对于某些 $N$，其和几乎达到这一数值。
:::

@fig:anex-weyl展示了$|S|$关于$k = 2$和$N = 60$作为$\alpha$的函数。峰值出现在分母较小的分数处。在$\frac aq$处，该和大约由$\frac Nq$个长度为$q$的块组成。对于奇素数$q$，每个块是大小为$\sqrt q$的二次高斯和，因此高度约为$\frac{N}{\sqrt q}$。

::: figure fig:anex-weyl {fig=t3-anex-weyl width=0.9}
$\sum_{n \le 60} e(n^2\alpha)$的大小，其中$0 \le \alpha \le 1$。虚线表示$\sqrt{60} = 7.75$。最高峰出现在$0$、$\frac14$、$\frac13$、$\frac23$、$\frac34$和$1$。在$\frac12$处，各项为$(-1)^n$，和是0。
:::

## 更大次幂的和

对于大的$k$，Vinogradov的方法更优。它使用了$J_{s, k}(N)$个$k$方程$x_1^i + \dots + x_s^i = x_{s + 1}^i + \dots + x_{2s}^i$在$1 \le i \le k$和所有$x_j \le N$上的解的数量。如同@prop:anex-mean-square中所述，这是所有系数上$|\sum_{n \le N} e(\alpha_1 n + \dots + \alpha_k n^k)|^{2s}$的平均值。Bourgain、Demeter和Guth证明了[@bourgaindemeterguth2016]对$s \ge 1$和$k \ge 2$，有$J_{s, k}(N) = O_{s, k, \varepsilon}(N^{s + \varepsilon} + N^{2s - k(k + 1)/2 + \varepsilon})$。我们不给出证明。在诸如@thm:anex-weyl这样的结果中，它将$2^{1 - k}$替换为大约$\frac{1}{k(k - 1)}$，这对$k \ge 6$而言更优。

::: check chk:anex-weyl
1. 如果在@thm:anex-weyl中取$k = 2$、$\alpha = \sqrt 2$、$N = 985$，并取$q = 985$、忽略$\varepsilon$和常数，会得到什么？
2. 对于哪些$q$，@thm:anex-weyl的界是平凡的？
:::
