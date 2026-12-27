---
title: 数直线外的零点
---

对于$\frac12 \le \sigma \le 1$和$T > 0$，设$N(\sigma, T)$为具有$\beta_\rho \ge \sigma$和$0 < \gamma_\rho \le T$的零点个数，计重数。黎曼猜想指出，对所有$\sigma > \frac12$，该数值为0。我们能证明什么？一个远小于$T$的$N(\sigma, T)$的上界称为**零密度估计**。

## 利特尔伍德引理

在下一个公式中，每个零点都按它到矩形左边的距离计数。

设$f$在包含矩形$a \le \sigma \le b$、$T_1 \le t \le T_2$的开集上全纯，$f$在边$\sigma = b$以及两条水平边上无零点。在边$\sigma = b$上选取$\log f$的连续分支。对于每个无零点的高度$t$，将其沿从$b + it$向左的水平线段继续下去。这在矩形上定义了$\log f = \log |f| + i \arg f$，除了在零点左侧的割线处（@fig:anrh-littlewood）。

::: figure fig:anrh-littlewood {fig=t3-anrh-littlewood width=0.8}
利特尔伍德引理中的矩形，含三个零点。对数从右向左延拓。每个零点处有一条割线（虚线），长度为$\beta - a$。
:::

::: lemma lem:anrh-littlewood (利特尔伍德引理)
设$\nu(\sigma)$为$f$在实部大于$\sigma$的矩形内零点的个数（计重数）。则
$$ \begin{aligned} 2\pi \int_a^b \nu(\sigma) \, d\sigma = & \int_{T_1}^{T_2} \log |f(a + it)| \, dt - \int_{T_1}^{T_2} \log |f(b + it)| \, dt \\ & + \int_a^b \arg f(\sigma + iT_2) \, d\sigma - \int_a^b \arg f(\sigma + iT_1) \, d\sigma , \end{aligned} $$ {#eq:anrh-littlewood}
$$ \int_{T_1}^{T_2} \arg f(a + it) \, dt - \int_{T_1}^{T_2} \arg f(b + it) \, dt = \int_a^b \log |f(\sigma + iT_2)| \, d\sigma - \int_a^b \log |f(\sigma + iT_1)| \, d\sigma . $$ {#eq:anrh-littlewood-real}
左边上的零点可以计入。
:::

::: proof
@eq:anrh-littlewood的左边是$2\pi \sum (\beta - a)$除以零点$\beta + i\gamma$。我们证明了
$$ \int_a^b \log f(\sigma + iT_2) \, d\sigma - \int_a^b \log f(\sigma + iT_1) \, d\sigma = i \int_{T_1}^{T_2} \big( \log f(b + it) - \log f(a + it) \big) \, dt + 2\pi i \sum (\beta - a) . $$ {#eq:anrh-littlewood-complex}
这个引理的两个部分是它的虚部和实部。

在矩形内的零点上写$f(s) = g(s) \prod (s - \rho)$，其中$g$内没有零点。乘积的对数等于对数之和加上一个常数，而这个常数在两边都抵消了。因此，只需证明$g$以及其中一个因子$s - \rho$的公式成立。对于$g$，这是矩形上的柯西定理。

对于$s - \rho$与$\rho = \beta + i\gamma$，从右侧延续得到主对数，其分支割线位于$\sigma \le \beta$，$t = \gamma$。我们为矩形上下两部分在高度$\gamma$处添加柯西定理。在$\rho$处的奇点是可积的，无害。位于高度$\gamma$的线段仍保留。在此处，割线上方的对数减去下方的对数为$2\pi i$对于$a \le \sigma < \beta$，且为$0$对于$\sigma > \beta$。由此得到$2\pi i (\beta - a)$。
:::

## 卡尔松定理

第一个想法是将引理应用于$\zeta$。这得到$O_\sigma(T)$个$\sigma > \frac12$（@exr:anrh-few-zeros）的零点。为节省一个$T$的幂，将$\zeta$乘以$\frac1\zeta$的一个部分和：
$$ P(s) = \sum_{n \le X} \frac{\mu(n)}{n^s} , \qquad f(s) = \zeta(s) P(s) - 1 . $$ {#eq:anrh-mollifier}
当$\zeta$为零时，$f = -1$成立。我们证明$f$在平均意义下很小。

::: theorem thm:anrh-density (卡尔森)
存在一个绝对常数$C$，使得对$\frac12 \le \sigma \le 1$和$T \ge 2$成立。
$$ N(\sigma, T) \le C \, T^{4\sigma(1 - \sigma)} (\log T)^6 . $$ {#eq:anrh-density}
:::

::: proof
设 $e(\sigma) = 4\sigma(1 - \sigma) = 1 - (2\sigma - 1)^2 \ge 0$。所有常数都是绝对的。

*第一步：块。* 只需证明，当$T$足够大时，仅有$O(T^{e(\sigma)} \log^5 T)$个零点满足$T < \gamma_\rho \le 2T$，因为下方有$O(\log T)$个$\frac T2, \frac T4, \dots$块。若$\sigma < \frac12 + \frac{2}{\log T}$，则$T^{e(\sigma)} \ge T e^{-16/\log T}$，且所有零点的上界为$O(T \log T)$。因此设$\sigma \ge \frac12 + \frac{2}{\log T}$，并令$\sigma_0 = \sigma - \frac{1}{\log T}$和$X = T^{2\sigma_0 - 1}$。则$e^2 \le X \le T$，且$T^{e(\sigma_0)} \le e^4 \, T^{e(\sigma)}$，因为$|e'| \le 4$。

*第二步：引理。* 设 $h = 1 - f^2 = \zeta P \, (2 - \zeta P)$。每个 $\zeta$ 的零点都是 $h$ 的零点，且阶数至少相同。取 @eq:anrh-littlewood 作为 $h$，满足 $a = \sigma_0$ 和 $b = 3$，并在高度 $T_1 \in [T - 1, T]$ 和 $T_2 \in [2T, 2T + 1]$ 处，$h$ 无零点。具有 $\beta_\rho \ge \sigma$ 的零点至少贡献 $\frac{2\pi}{\log T}$ 给左边。因此，该区块中的零点个数至多为 $\frac{\log T}{2\pi}$ 乘以右边的值。

*第3步：矩形的左边。* 我们有 $\log|h| \le \log(1 + |f|^2) \le |f|^2$。对这一边应用 @lem:anzf-approximation $\zeta(s) = \sum_{n \le 2T} n^{-s} + O(T^{-\sigma_0})$。乘以 $P(s)$。两个和的积是 $\sum c_n n^{-s}$除以 $n \le 2TX$，其中 $c_n = \sum \mu(d)$在 $n$的约数 $d \le X$上，有 $\frac nd \le 2T$。所以 $c_1 = 1$，$c_n = 0$对应于 $1 < n \le X$，且 $|c_n| \le \tau(n)$。因此 $f = \sum_{X < n \le 2TX} c_n n^{-s} + O(T^{-\sigma_0} |P|)$。现在 @thm:anls-mean-value给出
$$ \int_{T_1}^{T_2} |f(\sigma_0 + it)|^2 \, dt = O\Big( \sum_{X < n \le 2TX} \frac{\tau(n)^2}{n^{2\sigma_0}} (T + n) + T^{-2\sigma_0} \sum_{n \le X} \frac{T + n}{n^{2\sigma_0}} \Big) . $$
这里 $2\sigma_0 > 1$，且 $\sum_{n \le y} \frac{\tau(n)^2}{n} \le \big( \sum_{n \le y} \frac1n \big)^4$，因为 $\tau(n)^2$ 至多等于将 $n$ 写成四个有序因子乘积的方法数 $d_4(n)$。所以第一个和为
$$ O\big( ( T X^{1 - 2\sigma_0} + (TX)^{2 - 2\sigma_0} ) \log^4 T \big) = O\big( T^{e(\sigma_0)} \log^4 T \big) . $$ {#eq:anrh-density-balance}
选择$X$使得两项都等于$T^{e(\sigma_0)}$。第二个和贡献了$O(\log T)$。

*第4步：右边部分。* 在$\sigma = 3$中，我们有$f = \sum_{n > X} c'_n n^{-s}$加上$|c'_n| \le \tau(n)$。所以得到$|f|^2 \le (\zeta(3)^2 - 1)^2 < 0.21$和$f = O(X^{-2} \log X)$。因此$-\log |h| \le 2 |f|^2$，这部分贡献为$O(T X^{-4} \log^2 X) = O(T X^{1 - 2\sigma_0} \log^2 T)$。

*第5步：水平边。* 在$\sigma = 3$上，$h$的实部大于$0.7$，我们从$|\arg h| < \frac\pi2$处开始。如同@prop:anxf-s-bound所示，$\arg h(\sigma + iT_j)$等于$O(m + 1)$，其中$m$是$\operatorname{Re} h(\sigma + iT_j)$在$[\frac12, 3]$上的零点个数。这个实部延伸到全纯函数$\frac12 ( h(z + iT_j) + \overline{h(\bar z + iT_j)} )$，该函数在$|z - 3| \le \frac{11}{4}$上满足$O(T^A)$。所讨论的零点距离$3$至多为$\frac52$。因此，詹森公式给出$m = O(\log T)$。

因此，引理的右边是$O(T^{e(\sigma)} \log^4 T)$，且由第2步可知该块有$O(T^{e(\sigma)} \log^5 T)$个零。
:::

对于固定的$\sigma > \frac12$，几乎所有的零点位于$\sigma$的左侧。

## 更好的指数

我们把密度估计写作$N(\sigma, T) = O_\varepsilon(T^{A(\sigma)(1 - \sigma) + \varepsilon})$。卡尔森有$A = 4\sigma$。英格马的界限、胡克斯利的界限，以及古斯和梅纳德的界限均未证明。中间四列显示了指数$A(\sigma)(1 - \sigma)$。

| 年份 | $A(\sigma)$ | $\sigma = 0.6$ | $0.7$ | $0.8$ | $0.9$ | 来源 |
| --- | --- | --- | --- | --- | --- | --- |
| 1921 | $4\sigma$ | 0.960 | 0.840 | 0.640 | 0.360 | 卡尔森 [@carlson1921] |
| 1940 | $\frac{3}{2 - \sigma}$ | 0.857 | 0.692 | 0.500 | 0.273 | 兰兰 [@ingham1940] |
| 1972 | $\frac{3}{3\sigma - 1}$ | 1.500 | 0.818 | 0.429 | 0.176 | 兰兰 [@huxley1972] |
| 2026 | $\frac{15}{3 + 5\sigma}$ | 1.000 | 0.692 | 0.429 | 0.200 | 兰兰和梅纳德 [@guthmaynard2026] |
| | $2$ | 0.800 | 0.600 | 0.400 | 0.200 | 未证明对所有 $\sigma$ |

其中，英格汉姆的界适用于$\sigma \le \frac{7}{10}$，新的界适用于$\frac{7}{10} \le \sigma \le \frac45$，此后是胡克斯利的界（@fig:anrh-density）。

::: figure fig:anrh-density {fig=t3-anrh-density width=0.95}
$T$的指数。从上到下在$\sigma = \frac34$处：卡尔森（短虚线）、英格拉姆与胡克斯利（长虚线，二者在此相交）、古斯与梅纳德（实线）、密度猜想（点划线）。
:::

对于素数，最大的$A(\sigma)$值具有重要意义。在英格拉姆与胡克斯利的工作中，它是$\frac{12}{5}$，在$\sigma = \frac34$处取得。在古斯与梅纳德的界值下，它是$\frac{30}{13}$，在$\sigma = \frac{7}{10}$处取得。

::: definition def:anrh-density-hypothesis (密度猜想)
**密度假设**认为：对每一个$\varepsilon > 0$，对$\frac12 \le \sigma \le 1$和$T \ge 2$，
$$ N(\sigma, T) = O_\varepsilon\big( T^{2(1 - \sigma) + \varepsilon} \big) . $$ {#eq:anrh-density-hypothesis}
:::

黎曼猜想蕴含了这一点，因为此时$N(\sigma, T) = 0$对于$\sigma > \frac12$成立。关于$\sigma \ge \frac56$已知，因为在该情形下胡克斯利的$A(\sigma)$至多为2。

::: check chk:anrh-density
1. 对于$f(s) = s - \rho$与$\rho = 0.8 + 5i$，$a = \frac12$和$b = 2$，求在高度从0到10范围内@eq:anrh-littlewood左边的表达式。
2. 在证明的第3步中，$X = 1$的界发生了什么变化？
3. 求 $\sigma$ 与 $\frac{3}{2 - \sigma} = \frac{15}{3 + 5\sigma}$ 的值。
:::
