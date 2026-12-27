---
title: 证明
---

@thm:drot-roth的证明现在只是选择的顺序问题（@fig:drot-plan）。每次选择可以依赖于前面的选择，但绝不依赖于后面的选择。

## 选择

由@lem:drot-integer，可假设$\alpha$是次数为$n \geq 2$的实代数整数。设$f$为其首一极小多项式，并如@prop:drot-polynomial和@prop:drot-index-at-fractions那样设$c = 4(1 + H(f))$和$C_1 = 16c\max(1, \lvert\alpha\rvert)$。假设对某个$\varepsilon > 0$，不等式@eq:drot-roth有无穷多个解。取更小的$\varepsilon$可保留所有这些解，所以可假设$\varepsilon \leq 1$。由第8.1节，其中有无穷多个解是既约分数，且分母无界，因为对每个$q$，只有有限个$p$满足@eq:drot-roth。

1. *一些小常数。* 设$\eta = \varepsilon/12$和$\gamma = \frac12 - \eta - \frac{(1 + \eta)^2}{2 + \varepsilon}$。则当$\varepsilon \leq 1$时，$\gamma + \eta = \frac{\varepsilon - 4\eta - 2\eta^2}{2(2+\varepsilon)} = \frac{\varepsilon(\frac23 - \frac\varepsilon{72})}{2(2 + \varepsilon)} \geq \frac{47\varepsilon}{432}$，所以$\gamma \geq \frac{47\varepsilon - 36\varepsilon}{432} = \frac{11\varepsilon}{432} > \frac\varepsilon{40}$。
2. *变量的个数。* 设$m$为满足$m > \log(2n)/\eta^2 = 144\log(2n)/\varepsilon^2$的整数。
3. *次数的递减。* 设$\omega = (\varepsilon/400)^{2^{m-1}}$。则$\omega \leq 10^{-2^{m-1}}$，且$10\,\omega^{2^{1-m}} = \frac\varepsilon{40}$。
4. *第一个分数。* 选取一个既约解$p_1/q_1$，使得$q_1^\eta \geq C_1$且$q_1^\omega \geq c^2$。由于$c \geq 8$，也有$q_1^\omega \geq 64$。
5. *其余的分数。* 选取既约解$p_2/q_2, \dots, p_m/q_m$，使得对$1 \leq h < m$有$\log q_{h+1} \geq \frac2\omega\log q_h$。这里需要用到有无穷多个解。
6. *次数。* 选取整数$d_1$，满足$\eta d_1\log q_1 \geq \log q_m$和$\omega d_1\log q_1 \geq 2\log q_m$，并对$h = 1, \dots, m$令$d_h = \lceil d_1\log q_1/\log q_h\rceil$。

次数放在最后，因为它们必须与分母平衡，如@eq:drot-balance和@fig:drot-degrees所示。

::: lemma lem:drot-degrees (这些次数是可接受的。) {lean="none: for this chapter only"}
在这些选择下，对于$1 \leq h \leq m$，
$$ q_1^{d_1} \leq q_h^{d_h} \leq q_1^{(1+\eta)d_1}, \qquad d_{h+1} \leq \omega d_h \ (h < m), \qquad d_1 + \dots + d_m \leq 2d_1 . $$
:::

::: proof
由$d_h \geq d_1\log q_1/\log q_h$得$q_h^{d_h} \geq q_1^{d_1}$。由$d_h < d_1\log q_1/\log q_h + 1$得$d_h\log q_h < d_1\log q_1 + \log q_h \leq d_1\log q_1 + \log q_m \leq (1 + \eta)d_1\log q_1$，这里用到了$d_1$的第一个条件。接着，由第二个条件得$d_h \geq d_1\log q_1/\log q_h \geq d_1\log q_1/\log q_m \geq 2/\omega$；再由第5步得（见下文）。
$$ d_{h+1} < \frac{d_1\log q_1}{\log q_{h+1}} + 1 \leq \frac\omega2\,\frac{d_1\log q_1}{\log q_h} + 1 \leq \frac\omega2d_h + \frac\omega2d_h = \omega d_h . $$
于是$d_1 + \dots + d_m \leq d_1(1 + \omega + \omega^2 + \dots) \leq 2d_1$。
:::

## 两个上界

::: proof (@thm:drot-roth的证明)
*多项式。* 按选择1至6。在@prop:drot-polynomial中，以$\eta$代替$\varepsilon$：我们有$0 < \eta < \frac12$和$m > \log(2n)/\eta^2$。它给出$P \in \mathbb{Z}[x_1, \dots, x_m]$、$P \neq 0$，关于$x_h$的次数至多为$d_h$，满足$H(P) \leq c^{d_1+\dots+d_m}$，并且在$(\alpha, \dots, \alpha)$处的指标至少为$(\frac12 - \eta)m$。

*从下方（估计）指标。* 分别取$t = (\frac12 - \eta)m$、$\varepsilon$和$\eta$，应用@prop:drot-index-at-fractions。假设1成立，因为$p_h/q_h$是解；假设2由@lem:drot-degrees和第5步成立；假设3由第4步成立。因此，$P$在$r = (p_1/q_1, \dots, p_m/q_m)$处的指标至少为
$$ \Bigl(\frac12 - \eta\Bigr)m - \frac{m(1 + \eta)^2}{2 + \varepsilon} = m\gamma > \frac{m\varepsilon}{40} \geq \frac\varepsilon{40} . $$

*从上方（估计）指标。* 应用@thm:drot-roth-lemma。假设1由第3步成立，假设2和假设3由@lem:drot-degrees和第4步成立。对于假设4，由@lem:drot-degrees和第4步得$H(P) \leq c^{d_1+\dots+d_m} \leq (c^2)^{d_1} \leq q_1^{\omega d_1}$。因此，$P$在$r$处的指标至多为$10\,\omega^{2^{1-m}} = \frac\varepsilon{40}$。

两个上界相互矛盾。所以@eq:drot-roth只有有限多个解。
:::

@fig:drot-two-bounds展示了$n = 3$和$\varepsilon = 1$时的数据，其中$m = 259$是第2步的最小整数。

::: figure fig:drot-two-bounds {fig=t8-drot-two-bounds width=0.9}
$P$在$r = (p_1/q_1, \dots, p_m/q_m)$处的指标的两个上界，其中$n = 3$、$\varepsilon = 1$、$m = 259$，横轴刻度从$0$到$m$。在$(\alpha, \dots, \alpha)$处的指标减去@prop:drot-index-at-fractions的损失后，至少还剩$m\gamma = 6.59$。罗特定理的界$\frac\varepsilon{40}$在左端，下方刻度把它放大了。
:::

::: pitfall pit:drot-order (分数之后的次数)
次数不能排在前面：解不是我们能选择的，所以只能让次数去适应@eq:drot-balance。但$m$和$\omega$必须在分数之前确定，因为第5步用到了$\omega$。顺序$\varepsilon$、$m$、$\omega$、$q_1, \dots, q_m$、$d_1, \dots, d_m$、$P$是唯一可行的。
:::

## 证明没有给出的东西

如果只有一个具有极大$q_1$的解，证明还需要$m - 1$个更大的解才能导出矛盾，而我们无法判断这些解是否存在。所以该证明没有给出@eq:drot-roth的解的大小的界：它不是有效的，就像第7.7节中图埃定理的证明一样。

::: remark rem:drot-ineffective (没有可计算的界)
截至2026年12月24日，据我们所知的同行评审文献，对于任何次数至少为$3$的代数$\alpha$，对每个$\varepsilon > 0$，都还没有已知的可计算界来限制@eq:drot-roth的解。一篇2026年12月11日的预印本[@openai2026al]（未经同行评审）声称，在数域上，Vojta的截断高度猜想有一个带可计算常数的有效形式。在以$\alpha$的共轭点为标记点的直线上，这样的不等式会给罗特定理一个可计算常数。这一推论是我们的评注，不是该预印本摘要中的陈述。
:::

该证明确实能限制解的个数。一个窗口$Q \leq q \leq Q^{2/\omega}$中只有少数解，因为它们彼此相隔很远（@lem:dsie-gap），而$m - 1$个这样的窗口包含所有具有较大$q$的解（@exr:drot-window）。达文波特和罗特把这一点明确化了。

::: theorem thm:drot-davenport-roth (达文波特与罗特) {lean="none: rests on Roth's theorem, which is not in Mathlib"}
设$\alpha$是次数为$n \geq 2$的实代数数，并设$0 < \varepsilon \leq 1$。满足@eq:drot-roth且以最简形式写出的分数$p/q$（其中$q \geq 1$）的个数，至多是一个可以由$\varepsilon$和$\alpha$的最小多项式计算出的数。
:::

我们不证明这个定理[@davenportroth1955]。

::: check chk:drot-proof
1. 求步骤2中，当$\alpha = \sqrt2$和$\varepsilon = 1$时$m$的值。
2. 为什么第5步需要$q_{h+1}$是解，而不是任意一个大整数？
3. 如果@eq:drot-roth只有$m - 1$个解，证明中的哪一步会失败？
:::
