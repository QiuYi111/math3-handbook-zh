---
title: 证明中未提及的内容
---

**有效界**是指证明给出的、能从数据（这里指$\alpha$和$\varepsilon$）计算出的数值界。数$c(\alpha)$、$Q_0$和$m_0$是有效的。但@prop:dsie-two-solutions用$q_1^{m_0}$来界定其他解，其中$q_1$是一个大解的分母。证明并未说明$q_1$有多大，也未说明它是否存在。因此没有任何一步能算出比所有分母都大的数。

## 好的分数相距较远

解的个数是另一回事。分母较小的两个不同分数不可能彼此接近。这称为**间隙原理**。

::: lemma lem:dsie-gap (间隙原理) {lean="none: a short computation that we state for this chapter only"}
设$\alpha$为实数，且$\tau > 2$。设$\frac pq \neq \frac{p'}{q'}$是@eq:dsie-tau的两个最简分数解，满足$q \leq q'$。则
$$ q' > \tfrac12q^{\tau-1} . $$ {#eq:dsie-gap}
:::

::: proof
整数$pq' - p'q$不为$0$。因此
$$ \frac1{qq'} \leq \left\lvert\frac pq - \frac{p'}{q'}\right\rvert < \frac1{q^\tau} + \frac1{q'^\tau} \leq \frac2{q^\tau} . $$
乘以$\frac12q^\tau q'$。
:::

由于$\tau - 1 > 1$，大解的个数$\log q$至少以几何级数增长，因此@fig:dsie-gaps采用尺度$\log\log q$。

::: figure fig:dsie-gaps {fig=t8-dsie-gaps width=0.85}
解的分母$2 \leq q \leq 10^{12}$对应于$\tau = 2.2$、$\alpha = \sqrt[3]{2}$、$\sqrt[3]{3}$、$\sqrt[3]{5}$，画在尺度为$\log\log q$的数轴上。对$q > 32$中的$q$到$\frac12q^{\tau-1}$画一条横条；前几条横条很短，它们的点把横条遮住了。由@lem:dsie-gap，下一个解在横条的右边。
:::

::: corollary cor:dsie-count (解的个数) {lean="none: rests on Thue's theorem"}
设$\alpha$、$\varepsilon \leq 1$、$Q_0$和$m_0$如@prop:dsie-two-solutions所述。则@eq:dsie-thue至多有
$$ 2Q_0 + 1 + \frac{\log m_0}{\log\frac32} $$ {#eq:dsie-count}
个最简分数解。
:::

::: proof
对于$q < Q_0$，数$p$是长度为$2q^{1-\tau} \leq 2$的开区间内的一个整数。因此，对每个$q$至多有两个，全部至多有$2Q_0$个解。

现在取满足$q \geq Q_0$的解。我们有$\tau - 1 \geq \frac32 + \varepsilon$，并由@eq:dsie-q-zero得到$Q_0^\varepsilon \geq 2$。因此，对于其中两个满足$q \leq q'$的解，间隙原理给出$q' > q^{3/2}$。设$q_1 < q_2 < \dots$是它们的分母，则$q_i \geq q_1^{(3/2)^{i-1}}$。由@prop:dsie-two-solutions，对$i \geq 2$有$q_i < q_1^{m_0}$。因此，对每个出现的$i$都有$(\frac32)^{i-1} < m_0$，并且这样的数至多有$1 + \log m_0/\log\frac32$个。
:::

::: example ex:dsie-count (2 的立方根，指数为 2.6)
由@ex:dsie-constants可知$m_0 = 53$，因此满足$q \geq Q_0$的解至多有$10$个。间隙原理对小于$Q_0$的情况也适用。对于满足$4 \leq q < Q_0$的解，设$u_i = \log_2q_i - \frac53$。则$u_{i+1} > \frac85u_i$且$u_1 \geq \frac13$，而$\log_2Q_0 < 167490$。这样至多还剩$28$个。满足$q \leq 3$的只有两个解$\frac11$和$\frac21$。总共至多有$40$个。我们已知三个解：$\frac11$、$\frac21$和$\frac54$，而我们的定理并未排除一个有一千位数字的第四个解。有效的界可以做到这一点：Bennett 证明了$\lvert\sqrt[3]{2} - p/q\rvert > \frac14q^{-5/2}$[@bennett1997]。因此每个解都满足$q < 4^{10}$，而在连分数的收敛项中搜索，只会找到这三个解。
:::

## 关于大小已知什么

对于$\sqrt[3]{2}$以及一些其他数，其他方法给出了指数低于次数的有效界（第十章）。Baker 定理对每个次数为$n \geq 3$的$\alpha$，给出一个略低于$n$的有效指数。对于一般的$\alpha$，以及每个高于$\frac n2 + 1$的指数，或每个高于$2$的指数，我们在同行评审文献中都不知道有这样的有效界（2026年12月24日）。2026年12月11日的一篇预印本声称，在数域上给出了 Vojta 高度猜想的有效形式[@openai2026al]。该预印本尚未经过同行评审。它也将给出 Roth 定理中的可计算常数，这一点是我们自己的评论，本书没有任何内容依赖于此。

::: check chk:dsie-ineffective
1. 朋友说：“取$\varepsilon = \frac1{10}$，计算$Q_0$，检验所有$q < Q_0$，这样就得到所有解。” 这哪里错了？
2. 设 $\tau = 3$，设 $\frac pq$ 是一个满足 $q = 1000$ 的解。下一个解在哪里？
3. 兰兰：为$q^{\tau - n}$给出的界$1/c(\alpha)$来自刘维尔定理，它是有效的吗？
:::
