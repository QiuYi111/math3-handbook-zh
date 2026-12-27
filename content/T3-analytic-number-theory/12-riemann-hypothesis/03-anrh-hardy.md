---
title: 线上的零点
---

实函数$Z(t) = e^{i\vartheta(t)} \zeta(\frac12 + it)$是@eq:gz-hardy-z的函数，它在临界线上与$\zeta$的模相同。如何证明$Z$会无限多次变号？我们来比较两个积分。

| $T$ | $\int_T^{2T} Z(t) \, dt$ | $\int_T^{2T} \lvert Z(t) \rvert \, dt$ |
| --- | --- | --- |
| 100 | $-10.43$ | 159.89 |
| 200 | 17.01 | 329.65 |
| 400 | $-22.06$ | 683.31 |

如果$Z$在$[T, 2T]$上保持同号，那么一排中的两个数应有相同的模。@fig:anrh-hardy说明了它们为何不同：轴上方的面积与下方的面积几乎相互抵消。

::: figure fig:anrh-hardy {fig=t3-anrh-hardy width=0.95}
$100 \le t \le 120$上的函数$Z(t)$。轴上方的面积合计为22.615，轴下方的面积合计为8.924。
:::

::: theorem thm:anrh-hardy (哈代)
函数$\zeta(s)$有无穷多个实部为$\frac12$的零点。对所有充分大的$T$，区间$[T, 2T]$内都有一个$t$，在该点处$Z(t)$变号。
:::

证明需要@thm:anex-second-derivative的积分对应形式。

::: lemma lem:anrh-oscillation (一个波的积分)
设$F$是定义在$[a, b]$上的实值函数，属于类$C^2$，且满足$F'' \ge \lambda > 0$，或满足$F'' \le -\lambda < 0$。设$G \ge 0$在$[a, b]$上属于类$C^1$且非减。则
$$ \Big| \int_a^b G(t) \, e^{iF(t)} \, dt \Big| \le \frac{12 \, G(b)}{\sqrt\lambda} . $$ {#eq:anrh-oscillation}
:::

::: proof
取共轭会改变$F$的符号，因此设$F'' \ge \lambda$。于是$F'$递增。使$|F'| < \sqrt\lambda$成立的集合是一个长度至多为$\frac{2}{\sqrt\lambda}$的区间，它对$\int e^{iF}$的贡献至多为这个数。至多剩下两个区间，分居两侧，在其上$|F'| \ge \sqrt\lambda$。在这样的区间上，$[c, d]$
$$ \int_c^d e^{iF} \, dt = \Big[ \frac{e^{iF}}{iF'} \Big]_c^d + \int_c^d \frac{F''}{i(F')^2} \, e^{iF} \, dt , $$
且其模至多为$\frac{1}{|F'(c)|} + \frac{1}{|F'(d)|} + \big| \frac{1}{F'(c)} - \frac{1}{F'(d)} \big| \le \frac{2}{\sqrt\lambda}$。总计，$I(x) = \int_a^x e^{iF} dt$对一切$[a, b]$中的$x$满足$|I(x)| \le \frac{6}{\sqrt\lambda}$。现在$\int_a^b G e^{iF} dt = G(b) I(b) - \int_a^b G'(x) I(x) \, dx$，且$\int_a^b G' = G(b) - G(a) \le G(b)$。
:::

::: proof (哈代定理的证明)
设$T \ge 2$。所有常数都是绝对常数。

*第一步：$|Z|$的积分很大。* 我们有$\int_T^{2T} |Z| \, dt \ge \big| \int_T^{2T} \zeta(\frac12 + it) \, dt \big|$。把路径从$\sigma = \frac12$移到$\sigma = 2$。在水平边上，由@thm:anzf-convexity和@prop:anzf-near-one可得$\zeta(s) = O(T^{1/2})$。在$\sigma = 2$上，$\zeta(2 + it) = 1 + \sum_{n \ge 2} n^{-2 - it}$中除第一项外，各项的积分都有界，其和为$O(1)$。因此$\int_T^{2T} |Z(t)| \, dt \ge T - O(T^{1/2})$。

*第二步：作为全纯函数的 Z。* 对$t > 0$，令
$$ \Phi(s) = \exp\Big( -\tfrac12 \big( s - \tfrac12 \big) \log \pi - \tfrac12 \log \Gamma\big( \tfrac{1 - s}{2} \big) + \tfrac12 \log \Gamma\big( \tfrac s2 \big) \Big) $$
其中$\log \Gamma$取@thm:anzf-stirling中的分支。由@eq:anzf-factor-symmetric得$\Phi(s)^{-2} = X(s)$，$\zeta(s) = X(s) \zeta(1 - s)$中的因子在临界线上，$\log\Gamma$的两个值互为共轭，且$\Phi(\frac12 + it) = e^{i\vartheta(t)}$。所以，$\int_T^{2T} Z(t) \, dt$是$\frac1i \Phi(s) \zeta(s)$从$\frac12 + iT$到$\frac12 + 2iT$的积分。

*第三步：路径移到$\sigma = \frac54$。* 由@prop:anzf-factor-size，$|\Phi(s)| = O(t^{\frac12(\sigma - \frac12)})$对$\frac12 \le \sigma \le \frac54$成立。结合$\zeta(s) = O_\varepsilon(t^{\frac12(1 - \sigma) + \varepsilon})$对$\sigma \le 1$成立、以及$O(\log t)$对$\sigma \ge 1$成立，水平边给出$O_\varepsilon(T^{\frac38 + \varepsilon})$。斯特林公式在新直线上给出
$$ \Phi\big( \tfrac54 + it \big) = e^{-\pi i/8} \Big( \frac{t}{2\pi} \Big)^{3/8} e^{\frac{it}{2} \log \frac{t}{2\pi e}} \Big( 1 + O\Big( \frac1t \Big) \Big) . $$ {#eq:anrh-phi}
模长来自@prop:anzf-factor-size，辐角来自@thm:anzf-stirling，其中$\frac{\sigma + it}{2}$取$\sigma = \frac54$或$\sigma = -\frac14$。

*第四步：每个 n 对应一个波。* @eq:anrh-phi中的误差贡献$O(T^{3/8})$，因为$\zeta(\frac54 + it)$有界。代入$\zeta(\frac54 + it) = \sum n^{-5/4 - it}$，该级数在$t$中一致收敛。$n$的项等于$n^{-5/4}$乘以一个与@lem:anrh-oscillation同形的积分，其中
$$ G(t) = \Big( \frac{t}{2\pi} \Big)^{3/8} , \qquad F(t) = \frac t2 \log \frac{t}{2\pi e} - t \log n , \qquad F''(t) = \frac{1}{2t} \ge \frac{1}{4T} . $$
所以它至多为$12 \, n^{-5/4} (\frac T\pi)^{3/8} \cdot 2 T^{1/2}$。关于$n$的级数收敛，于是
$$ \int_T^{2T} Z(t) \, dt = O(T^{7/8}) . $$ {#eq:anrh-hardy-upper}

*第五步：结论。* 若$Z$在$[T, 2T]$中不变号，则$T - O(T^{1/2}) \le O(T^{7/8})$。但对所有充分大的$T$，该式不成立。每次变号都是一个零点，而区间$[T, 2T]$、$[4T, 8T]$、$\dots$给出无穷多个。
:::

同样的方法也适用于短得多的区间（@exr:anrh-hardy-interval）。

## 零点占多少份额？

设$N_0(T)$为满足$\beta_\rho = \frac12$且$0 < \gamma_\rho \le T$的零点个数。我们不加证明地陈述以下结果。

| 年份 | 对大的$T$成立的结果 | 出处 |
| --- | --- | --- |
| 1921 | 对某个$K > 0$，有$N_0(T) > KT$ | 哈代和利特尔伍德 [@hardylittlewood1921] |
| 1942 | 对某个$c > 0$，有$N_0(T) > c \, N(T)$ | 塞尔伯格 [@selberg1942] |
| 1974 | $N_0(T) > \frac13 N(T)$ | 莱文森 [@levinson1974] |
| 1989 | $N_0(T) \ge \frac25 N(T)$ | 康雷 [@conrey1989] |
| 2020 | $N_0(T) > \frac{5}{12} N(T)$ | 普拉特、罗夫莱斯、扎哈雷斯库、蔡因德勒 [@prattetal2020] |

从莱文森起，这些证明都把$\zeta$乘以一个接近$\frac1\zeta$的短狄利克雷多项式。下一节用这个思路研究不在直线上的零点。即使占比达到100%，也不能证明该猜想，因为极限看不出单个零点。

::: check chk:anrh-hardy
1. 根据@fig:anrh-hardy计算$\int_{100}^{120} |Z(t)| \, dt$。为什么由此可知$Z$在那里变号？
2. 证明中何时使用了$Z$是实数这一条件？
3. 对哪些项$n^{-5/4 - it}$，相位$F$在$[T, 2T]$中有满足$F'(t) = 0$的点？
:::
