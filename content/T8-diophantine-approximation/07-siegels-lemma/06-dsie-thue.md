---
title: 图埃定理
---

现在我们把四个步骤合在一起。

::: theorem thm:dsie-thue (图埃) {lean="none: Mathlib has no approximation theorem for algebraic numbers beyond Liouville's"}
设$\alpha$是次数为$n \geq 3$的实代数数，并设$\varepsilon > 0$。则只有有限多个分数$p/q$满足
$$ \left\lvert\alpha - \frac pq\right\rvert < \frac1{q^{\frac n2 + 1 + \varepsilon}} . $$ {#eq:dsie-thue}
:::

这是**图埃逼近定理**。当$n = 2$时，刘维尔界更好。首先我们估计$P$及其在$(\alpha, \alpha)$附近的值。

::: lemma lem:dsie-upper (这个值很小) {lean="none: rests on the auxiliary polynomial of this chapter"}
设$P$和$c$如@prop:dsie-thue-polynomial所述，并令
$$ C = c\,(2 + \lvert\alpha\rvert)^{2n} . $$ {#eq:dsie-big-c}
对于满足$\lvert x - \alpha\rvert \leq 1$的实数$x, y$，以及$0 \leq j \leq m$，有
$$ \lvert\partial_{j0}P(x, y)\rvert \leq C^m\bigl(\lvert x - \alpha\rvert^{m-j} + \lvert y - \alpha\rvert\bigr) . $$ {#eq:dsie-upper}
:::

::: proof
设$R(x) = P(x, \alpha) = \sum_lr_lx^l$，则$\lvert r_l\rvert \leq c^m(1 + \lvert\alpha\rvert)$，并设$B = 2 + \lvert\alpha\rvert$。由@eq:dsie-split
$$ \partial_{j0}P(x, y) = \partial_{j0}R(x) - (y - \alpha)\,\partial_{j0}P_1(x) . $$
*第一部分。* $R$在$\alpha$处关于$i$阶的泰勒系数是$\sum_l\binom lir_l\alpha^{l-i}$，当$i < m$时它为$0$。所以
$$ \partial_{j0}R(x) = \sum_{i \geq m}\binom ij(x - \alpha)^{i-j}\sum_{l \geq i}\binom lir_l\alpha^{l-i} . $$
利用$\lvert x - \alpha\rvert^{i-j} \leq \lvert x - \alpha\rvert^{m-j}$、$\binom ij \leq 2^i$和$\sum_i\binom li2^i\lvert\alpha\rvert^{l-i} = B^l$。由$B \geq 2$，得到界$\lvert x - \alpha\rvert^{m-j}c^m(1 + \lvert\alpha\rvert)\sum_{l \leq k}B^l \leq \lvert x - \alpha\rvert^{m-j}c^mB^{k+2}$。

*第二部分。* 由于$\lvert x\rvert \leq 1 + \lvert\alpha\rvert$，我们有$\lvert\partial_{j0}P_1(x)\rvert \leq c^m\sum_{l \leq k}(1 + \lvert x\rvert)^l \leq c^mB^{k+1}$。

最后$k + 2 \leq nm + 1 \leq 2nm$，因此两个因子都不超过$c^mB^{2nm} = C^m$。
:::

## 选取的次序

设$\tau = \frac n2 + 1 + \varepsilon$。只需考虑$\varepsilon \leq 1$，因为较小的$\varepsilon$会使对$p/q$的条件更弱。各数按如下顺序选取。

1. 已知$\varepsilon$。令$\delta = \frac\varepsilon{2n}$，则$0 < \delta < 1$。
2. 常数$c = (8H)^{n/\delta}$和$C = c\,(2 + \lvert\alpha\rvert)^{2n}$依赖于$\alpha$和$\varepsilon$。数$Q_0$和$m_0$也如此，它们满足
$$ \log Q_0 = \frac4\varepsilon\bigl(3(\tau - 1)\log c + \log(2C)\bigr), \qquad m_0 = \Bigl\lfloor\frac{2\tau}\varepsilon\Bigr\rfloor + 1 . $$ {#eq:dsie-q-zero}
3. $p_1/q_1$是满足$q_1 \geq Q_0$的解。
4. $p_2/q_2$是满足$q_2 \geq q_1^{m_0}$的解。
5. $m$是满足$q_1^m \leq q_2 < q_1^{m+1}$的整数。所以$m \geq m_0$。
6. $P$是这个$m$对应的图埃多项式，而$j$来自@lem:dsie-nonvanishing。

多项式最后选取，因为$m$依赖于两个分数。这能成立，是因为$c$不依赖于$m$。@fig:dsie-two-solutions显示了取值所在的点。

::: figure fig:dsie-two-solutions {fig=t8-dsie-two-solutions width=0.8}
点$(p_1/q_1, p_2/q_2) = (\frac54, \frac{63}{50})$靠近$(\alpha, \alpha)$，取$\alpha = \sqrt[3]{2}$。方框是集合$\lvert x - \alpha\rvert \leq q_1^{-2.4}$，$\lvert y - \alpha\rvert \leq q_2^{-2.4}$。纵向放大$100$倍。曲线$P = 0$经过该点，其中$P = 2x^3 + 2 - 3x^2y$。
:::

下一个命题是图埃定理的精确形式。

::: proposition prop:dsie-two-solutions (两个解不能同时存在) {lean="none: rests on the auxiliary polynomial of this chapter"}
设$\alpha$是次数为$n \geq 3$的实代数数，设$0 < \varepsilon \leq 1$和$\tau = \frac n2 + 1 + \varepsilon$。设$Q_0$和$m_0$为@eq:dsie-q-zero中的数。若$p_1/q_1$是@eq:dsie-thue的解且满足$q_1 \geq Q_0$，则每个解$p_2/q_2$都满足$q_2 < q_1^{m_0}$。
:::

::: proof
假设存在满足$q_1 \geq Q_0$和$q_2 \geq q_1^{m_0}$的解，且二者都是最简分数。按列表选取$m$和$P$。设$\theta = \frac{3\log c}{\log q_1}$和$\gamma = \frac{\log(2C)}{\log q_1}$。由@eq:dsie-q-zero
$$ (\tau - 1)\theta + \gamma \leq \frac\varepsilon4 . $$ {#eq:dsie-small-parameters}
由@lem:dsie-nonvanishing给出一个整数$j \leq 1 + \theta m$，满足$u = \partial_{j0}P(p_1/q_1, p_2/q_2) \neq 0$。我们有$\tau - 1 \geq \frac32$，所以$\theta \leq \frac16$。由于$m \geq m_0 \geq 2$，可知$j \leq m$。

*下界。* 多项式$\partial_{j0}P$有整数系数，关于$x$的次数至多为$k - j$，关于$y$的次数至多为$1$。因此$q_1^{k-j}q_2u$是整数。它不为零，且$\lvert u\rvert \geq q_1^{-(k-j)}q_2^{-1}$。

*上界。* 第一个解给出$\lvert p_1/q_1 - \alpha\rvert^{m-j} \leq q_1^{-\tau(m-j)}$。第二个解给出$\lvert p_2/q_2 - \alpha\rvert < q_2^{-\tau} \leq q_1^{-\tau m} \leq q_1^{-\tau(m-j)}$。由@lem:dsie-upper，得$\lvert u\rvert \leq 2C^mq_1^{-\tau(m-j)}$。

*一起。* 我们使用 $q_2 < q_1^{m+1}$ 和 $2C^m \leq (2C)^m = q_1^{\gamma m}$。两个界限给出
$$ 1 \leq q_1^{k-j}\,q_2\,\lvert u\rvert < q_1^E, \qquad E = k - j + (m + 1) + \gamma m - \tau(m - j) . $$
现在插入 $k \leq \frac n2(1 + \delta)m$、$j \leq 1 + \theta m$ 和 $\tau = \frac n2 + 1 + \varepsilon$：
$$ \begin{aligned} E &= k + m + 1 - \tau m + (\tau - 1)j + \gamma m \\ &\leq \Bigl(\frac n2(1 + \delta) + 1 - \tau + (\tau - 1)\theta + \gamma\Bigr)m + \tau \\ &= \Bigl(\frac{n\delta}2 - \varepsilon + (\tau - 1)\theta + \gamma\Bigr)m + \tau \\ &\leq \Bigl(\frac\varepsilon4 - \varepsilon + \frac\varepsilon4\Bigr)m + \tau = \tau - \frac\varepsilon2m < 0 , \end{aligned} $$ {#eq:dsie-chain}
因为 $m \geq m_0 > 2\tau/\varepsilon$。所以 $1 < q_1^E < 1$，矛盾。
:::

::: proof (@thm:dsie-thue的证明)
设 $\varepsilon \leq 1$。对每个 $q$，存在有限个 $p$ 满足 @eq:dsie-thue。因此只需有界分母。若所有解都满足 $q < Q_0$，则问题得证。否则取一个解 $p_1/q_1$ 满足 $q_1 \geq Q_0$。由 @prop:dsie-two-solutions 知，其余解均满足 $q < q_1^{m_0}$。
:::

$E$的主要项是：$x$的分母中的$\frac n2m$，$q_2$的$m$，以及表示大小的$-\tau m$。这就是$\frac n2 + 1$的来源。参数$\delta$、$\theta$和$\gamma$使误差低于$\varepsilon$。

::: example ex:dsie-constants (常数的大小)
设$\alpha = \sqrt[3]{2}$、$\varepsilon = \frac1{10}$，因此$\tau = 2.6$。于是$\delta = \frac1{60}$和$c = 16^{180}$。我们得到$\log c = 499.06\ldots$、$\log C = 506.15\ldots$和$m_0 = 53$。数$Q_0$约为$10^{50419}$。对于$q_1 = Q_0$和$m = 53$，精确指数$E$在所有允许的$j$下至多为$-1.968$，因此这条链几乎不留余量。
:::

::: check chk:dsie-thue
1. 哪些数$\delta$、$c$、$Q_0$、$m$依赖于$p_1/q_1$或$p_2/q_2$？
2. 在@eq:dsie-chain中，$\tau = \frac n2 + 1$为何会出错？
3. 对$n = 4$和$\varepsilon = \frac12$计算$m_0$。
:::
