---
title: 特征与例外零点
---

## 证明到哪里结束

设$\chi$是模$q$的特征，且$\chi \neq \chi_0$，并令$\sigma > 1$。若$\gcd(n, q) = 1$，则对某个$\theta$有$\chi(n) n^{-it} = e^{i\theta}$。把不等式@eq:anzr-angle按权重$\Lambda(n) n^{-\sigma}$对这些$n$求和：
$$ -\operatorname{Re} \Big( 3 \, \frac{L'}{L}(\sigma, \chi_0) + 4 \, \frac{L'}{L}(\sigma + it, \chi) + \frac{L'}{L}(\sigma + 2it, \chi^2) \Big) \ge 0 . $$ {#eq:anzr-three-characters}
第三项属于特征$\chi^2$。若$\chi$是实的，则$\chi^2 = \chi_0$，且$L(s, \chi_0)$在$1$处有极点。当$t = 0$时，第三项在$\sigma = 1 + \delta$处约为$\frac1\delta$。于是实零点$\beta$给出不等式$\frac{4}{\delta + 1 - \beta} \le \frac3\delta + \frac1\delta + \dots$，而这$\beta < 1$都成立。证明什么也得不到。不等式$1 + \chi(n) \ge 0$也好不了多少：它只能给出$\frac{1}{\delta + 1 - \beta} \le \frac1\delta + \dots$。

所以这种方法无法排除实特征在$1$附近有实零点。但它能排除两个这样的零点，因为$\frac2\delta$大于$\frac1\delta$。

## 特征的局部公式

我们需要@lem:anzr-local对所有的$L(s, \chi)$都成立，且常数相同。

::: lemma lem:anzr-near-zeros (L函数的局部公式)
存在一个绝对常数$C_1 \ge 12$，具有如下性质：设$\chi$为模$q \ge 1$的特征，设$t$为实数，定义$s_0 = \frac{17}{16} + it$和$\mathcal{L} = \log(q (|t| + 2))$。令$E_0 = 1$当$\chi = \chi_0$成立时，否则令$E_0 = 0$。那么对于$|s - s_0| \le \frac18$，若$s$不是$L(s, \chi)$的零点，且$s \neq 1$对$\chi = \chi_0$成立。
$$ \Big| \frac{L'}{L}(s, \chi) + \frac{E_0}{s - 1} - \sum_{|\rho - s_0| \le 1/4} \frac{1}{s - \rho} \Big| \le C_1 \mathcal{L} , $$ {#eq:anzr-near-zeros}
其中$\rho$遍历$L(s, \chi)$的零点。
:::

::: proof
首先令 $\chi \neq \chi_0$。在区域 $|s - s_0| \le \frac12$ 中，我们有 $\sigma \ge \frac{9}{16}$ 和 $|s| \le |t| + 3$。由 @eq:anch-l-tail，得 $|L(s, \chi)| \le \frac{q |s|}{\sigma} \le 2q (|t| + 3)$。此外 $\frac{1}{|L(s_0, \chi)|} \le \sum_n n^{-17/16} \le 17$。因此可以在 @lem:anzr-local 中取 $M = \log(34 q (|t| + 3))$。这至多是常数乘以 $\mathcal{L}$，因为 $\mathcal{L} \ge \log 2$。

对于$\chi = \chi_0$使用$f(s) = (s - 1) \zeta(s)$，后者是整函数。由@cor:anzf-polynomial-growth，且在低于$1$的高度处连续，其在圆盘内的绝对值至多是$|t| + 2$的幂次的常数倍。此外$|f(s_0)| \ge \frac{1}{16} \cdot \frac{1}{17}$。因此该公式对$\frac{f'}{f} = \frac{\zeta'}{\zeta} + \frac{1}{s - 1}$成立。在$\sigma > 0$中，$L(s, \chi_0)$的零点即为$\zeta(s)$的零点，由@eq:anch-l-induced
$$ \frac{L'}{L}(s, \chi_0) = \frac{\zeta'}{\zeta}(s) + \sum_{p \mid q} \frac{\log p}{p^s - 1} . $$ {#eq:anzr-principal}
对于$\sigma \ge \frac{15}{16}$，最后一个和最多为$\sum_{p \mid q} \frac{\log p}{2^{15/16} - 1} \le 1.1 \log q$。现在取较大的常数。
:::

如同@eq:anzr-one-sided所示，我们可以去掉零。对于$1 < \sigma \le \frac{19}{16}$及任何具有$|\rho - s_0| \le \frac14$的零集$S$，
$$ -\operatorname{Re} \frac{L'}{L}(\sigma + it, \chi) \le \operatorname{Re} \frac{E_0}{\sigma + it - 1} - \sum_{\rho \in S} \operatorname{Re} \frac{1}{\sigma + it - \rho} + C_1 \mathcal{L} . $$ {#eq:anzr-one-sided-l}
在$s = \sigma$和$\chi = \chi_0$处有一个更好的界，无需$C_1$。由@eq:anzr-principal和@eq:anzr-pole可知，$-\frac{L'}{L}(\sigma, \chi_0) \le -\frac{\zeta'}{\zeta}(\sigma) < \frac{1}{\sigma - 1}$。

## 两个实特征

::: lemma lem:anzr-two-characters (两个实特征)
设$\chi_1$模$q_1$、及$\chi_2$模$q_2$为实特征，又设$\chi_1 \chi_2$为特征$n \mapsto \chi_1(n) \chi_2(n)$（模$q_1 q_2$）。则对$\sigma > 1$，
$$ -\frac{\zeta'}{\zeta}(\sigma) - \frac{L'}{L}(\sigma, \chi_1) - \frac{L'}{L}(\sigma, \chi_2) - \frac{L'}{L}(\sigma, \chi_1 \chi_2) \ge 0 . $$ {#eq:anzr-two-characters}
若不同的本原特征分别诱导$\chi_1$和$\chi_2$，则$\chi_1 \chi_2$不是主特征。
:::

::: proof
左边是$\sum_n \Lambda(n) n^{-\sigma} (1 + \chi_1(n))(1 + \chi_2(n))$，每个因子$1 + \chi_i(n)$是$0$、$1$或$2$。若$\chi_1 \chi_2$是主特征，则对所有与$q_1 q_2$互素的$n$有$\chi_1(n) = \chi_2(n)$。因此$\chi_1$和$\chi_2$诱导出模$q_1 q_2$的同一特征，由@thm:anch-primitive可知，两者都来自同一个本原特征。
:::

## 定理

::: theorem thm:anzr-characters (特征的零点自由区域)
存在一个绝对常数$c$，满足$0 < c \le \frac{1}{4100}$，使得对每个$q \ge 1$，模$q$的所有特征的乘积$\prod_\chi L(s, \chi)$在该区域内至多有一个零点。
$$ \sigma \ge 1 - \frac{c}{\log(q (|t| + 2))} . $$ {#eq:anzr-characters}
若存在这样的零点，则它是实零点且为单零点，并且是某个实特征$\chi \neq \chi_0$对应的$L(s, \chi)$的零点。
:::

::: proof
*选择。* 设 $a = \frac{1}{24 C_1}$ 和 $c = \frac{a}{20} = \frac{1}{480 C_1}$。由于 $C_1 \ge 12$，故有 $c < \frac{1}{4100}$。所以由 @thm:anzr-zeta可知，函数 $L(s, \chi_0)$在该区域内无零点。设 $\rho = \beta + i\gamma$是 $L(s, \chi)$在该区域内的一个零点，且满足 $\chi \neq \chi_0$，并令 $\mathcal{L} = \log(q (|\gamma| + 2))$、$\delta = \frac{a}{\mathcal{L}}$和 $\sigma = 1 + \delta$。则有 $1 - \beta \le \frac{\delta}{20}$，且由欧拉乘积得 $\beta \le 1$。因此 $\rho$足够接近，可代入 @eq:anzr-one-sided-l，且有 $\operatorname{Re} \frac{1}{\sigma + i\gamma - \rho} = \frac{1}{\sigma - \beta} \ge \frac{1}{1.05 \, \delta}$。我们还注意到 $C_1 \mathcal{L} = \frac{1}{24 \delta}$。在高度 $2\gamma$处，对数至多为 $2 \mathcal{L}$。

*复特征。* 设$\chi^2 \neq \chi_0$。则@eq:anzr-three-characters在$t = \gamma$处给出$\frac{4}{1.05 \, \delta} < \frac3\delta + 4 C_1 \mathcal{L} + 2 C_1 \mathcal{L} = \frac{3.25}{\delta}$。这不可能，因为$\frac{4}{1.05} > 3.8$。

*实特征且$|\gamma|$较大。* 设$\chi^2 = \chi_0$且$|\gamma| \ge \frac\delta2$。第三项有一附加部分$\operatorname{Re} \frac{1}{\delta + 2i\gamma} = \frac{\delta}{\delta^2 + 4\gamma^2} \le \frac{1}{2\delta}$。于是右边变为$\frac{3.75}{\delta}$，这仍小于$\frac{3.8}{\delta}$。

*实特征且$|\gamma|$较小。* 设$0 < |\gamma| < \frac\delta2$。则$\bar\rho$也是零点。在实点$\sigma$处用$1 + \chi(n) \ge 0$，取以$\frac{17}{16}$为中心的圆盘，并使它包含这两个零点。这两项给出$\frac{2x}{x^2 + \gamma^2}$，其中$x = \sigma - \beta \in [\delta, 1.05 \, \delta]$。对$|\gamma| < x$，该式随$x$或$|\gamma|$的增大而变小。因此它至少是$\frac{2 \cdot 1.05}{1.05^2 + 0.25} \cdot \frac1\delta > \frac{1.55}{\delta}$。于是
$$ 0 \le -\frac{L'}{L}(\sigma, \chi_0) - \frac{L'}{L}(\sigma, \chi) < \frac1\delta - \frac{1.55}{\delta} + \frac{1}{24 \delta} < 0 , $$
产生矛盾。因此该区域内的所有零点都是实数。

*一个特征的两个实零点。* 设$\delta = \frac{a}{\log 2q}$。若$L(s, \chi)$在该区域内有两个实零点，或有一个二重零点，则同一不等式中用$\frac{2}{1.05 \, \delta} > \frac{1.9}{\delta}$代替$\frac{1.55}{\delta}$。这是不可能的。

*两个实特征。* 设$\chi_1 \neq \chi_2$为模$q$的非主实特征，其零点$\beta_1$和$\beta_2$在该区域内。则$\chi_1 \chi_2$是模$q$的特征且不是主特征。于是在实点$\sigma$处，@lem:anzr-two-characters、@eq:anzr-pole和@eq:anzr-one-sided-l给出
$$ 0 \le \frac1\delta - \frac{1}{\sigma - \beta_1} - \frac{1}{\sigma - \beta_2} + 3 C_1 \log 2q < \frac{1 - 1.9 + 0.125}{\delta} < 0 . $$ {#eq:anzr-two-zeros}
因此，在该区域内至多有一个特征有零点。
:::

该证明不要求特征是本原特征。其他特征多的零点，来自因子$1 - \chi^*(p) p^{-s}$，位于$\sigma = 0$上。

::: definition def:anzr-exceptional (例外零点)
从现在起，本书中$c$是上一证明中的常数$\frac{1}{480 C_1}$。设$\chi \neq \chi_0$是模$q$的实特征。若$L(s, \chi)$的实零点$\beta_1$满足
$$ \beta_1 \ge 1 - \frac{c}{\log 2q} $$ {#eq:anzr-exceptional}
是一个**例外零点**。则$\chi$称为例外特征，$q$称为例外模。
:::

每个$q$至多有一个例外零点（@fig:anzr-exceptional），且至多有一个例外特征。该零点小于$1$，因为$L(1, \chi) \neq 0$（@thm:anpr-nonvanishing）。例外零点也称为 *Siegel 零点*。什么构成例外取决于$c$：当$c$较小时，零点可能不再属于例外。第7章和第8章使用相同的$c$。目前尚未发现任何例外零点，且有人猜想，对于某个合适的$c$，不存在例外零点。一份OpenAI于2026年10月1日发布的预印本[@openai2026n]声称已证明该结论。该论文在撰写时尚未经过同行评审，本卷未采用此结果。

::: figure fig:anzr-exceptional {fig=t3-anzr-exceptional width=0.7}
@thm:anzr-characters在固定$q$时的区域（阴影部分）。它没有零点，除了可能在实轴上的粗线段上有一个单零点。此图不按真实比例绘制。
:::

::: example ex:anzr-minus-163 (一个看似危险的特征)
函数$L(\frac12 + it, \chi_{-163})$的第一个零点在$t = 0.2029$，远低于函数$\zeta$的第一个零点。在实轴上，函数值很小：

| $\sigma$ | $0.5$ | $0.55$ | $0.6$ | $0.7$ | $0.8$ | $0.9$ | $1$ |
|---|---|---|---|---|---|---|---|
| $L(\sigma, \chi_{-163})$ | $0.0685$ | $0.0677$ | $0.0739$ | $0.1020$ | $0.1439$ | $0.1933$ | $0.2461$ |

最小值约为 $0.067$。第6.9节表明，经四舍五入后，该函数在 $[\frac12, 1]$上没有零点。
:::

## 特征的界

::: proposition prop:anzr-bounds-l (区域中的特征界)
设$\chi \neq \chi_0$为模$q$的特征，且设$\sigma \ge 1 - \frac{c}{2 \mathcal{L}}$满足$\mathcal{L} = \log(q (|t| + 2))$。

1. 如果$L(s, \chi)$没有例外零点，则$\frac{L'}{L}(s, \chi) = O(\mathcal{L})$和$\frac{1}{L(s, \chi)} = O(\mathcal{L})$。
2. 如果$\beta_1$是$L(s, \chi)$的例外零点，则对于$s \neq \beta_1$
$$ \frac{L'}{L}(s, \chi) - \frac{1}{s - \beta_1} = O(\mathcal{L}) , \qquad \frac{1}{L(s, \chi)} = O\Big( \mathcal{L} \Big( 1 + \frac{1}{|s - \beta_1| \mathcal{L}} \Big) \Big) . $$ {#eq:anzr-bounds-l}

这些常数仅依赖于$c$。
:::

::: proof
仿照@prop:anzr-bounds的证明，取$\ell = \mathcal{L}$、$\eta = \frac{c}{\mathcal{L}}$、$s' = 1 + \eta + it$和@lem:anzr-near-zeros。当$\sigma \ge 1 + \eta$时，有$\big| \frac{L'}{L} \big| \le \frac1\eta$、$\frac{1}{|L|} \le 1 + \frac1\eta$和$\frac{1}{|s - \beta_1|} \le \frac1\eta$。

*对数导数。* 设$1 - \frac\eta2 \le \sigma \le 1 + \eta$。对接近零点的$\rho \neq \beta_1$，有$|\gamma| \le |t| + \frac14$和$\log(q (|t| + \frac94)) \le \mathcal{L} + 0.12 < \frac{\mathcal{L}}{0.9}$，因为$q \ge 3$。于是$\beta \le 1 - 0.9 \eta$，且@eq:anzr-compare成立。在第一种情形下其余部分不变。在第二种情形下，比较时去掉$\beta_1$的那一项。在$s'$处所有项的实部都为正，因此其余零点之和仍为$O(\mathcal{L})$，且$\frac{1}{|s' - \beta_1|} \le \frac1\eta$成立。若$\beta_1$不是近零点，则$|s - \beta_1| \ge \frac18$，且$\frac{1}{s - \beta_1}$有界。两种情形下都有$\frac{L'}{L}(s, \chi) - \frac{1}{s - \beta_1} = O(\mathcal{L})$。

*倒数。* 第一部分同前。第二部分设$G(s) = \frac{L(s, \chi)}{s - \beta_1}$。该函数在从$s$到$s'$的线段上无零点，即使$\beta_1$在这条线段上也一样。在这条线段上$\frac{G'}{G} = O(\mathcal{L})$，且其长度至多为$1.5 \eta$。因此$\big| \frac{G(s')}{G(s)} \big| = O(1)$，即
$$ \frac{1}{|L(s, \chi)|} = O(1) \cdot \frac{1}{|L(s', \chi)|} \cdot \frac{|s' - \beta_1|}{|s - \beta_1|} = O\Big( \frac1\eta \Big( 1 + \frac{1.5 \eta}{|s - \beta_1|} \Big) \Big) , $$
因为 $|s' - \beta_1| \le |s - \beta_1| + 1.5 \eta$。这是上界。
:::

主特征因其极点被排除在外。对$\chi_0$，同一证明给出$\frac{L'}{L}(s, \chi_0) + \frac{1}{s - 1} = O(\mathcal{L})$，且无例外零点。

## 假设

::: definition def:anzr-grh (广义黎曼猜想)
**广义黎曼猜想**说：对每一个$q \ge 1$和每一个模$q$的特征$\chi$，函数$L(s, \chi)$的每一个满足$0 < \sigma < 1$的零点都有$\sigma = \frac12$。
:::

情形$q = 1$是黎曼猜想。条件$0 < \sigma < 1$排除了平凡零点以及非本原特征上位于$\sigma = 0$的零点。在开带域$L(s, \chi)$中，$L(s, \chi^*)$具有相同的零点。因此只需考虑本原特征。在该假设下不存在例外零点。有一个定理使用了这一点。

::: check chk:anzr-characters
1. 在@thm:anzr-characters证明之后的五个情况中，哪一个对$q = 5$的推导是不必要的？
2. 设$\beta_1$是模数$q$的一个例外零点。它是否是模$3q$某个特征的零点？在那里它是否例外？
3. 广义黎曼假设为何无需对点$s = \frac12$作出说明？
:::
