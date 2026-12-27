---
title: 数域中的大小
---

一个非零整数的绝对值至少为$1$。本卷的所有证明都基于这一事实。数域中的非零元素可以有多小？数$\sqrt2 - 1 = 0.4142\ldots$是代数整数，它的幂趋向于$0$。但这时它的共轭$-\sqrt2 - 1$的幂会很大。因此我们必须同时关注所有共轭值，以及分母。

设$K \subset \mathbb{C}$为次数为$d$的数域，并设$\sigma_1, \dots, \sigma_d$为它到$\mathbb{C}$中的嵌入。对$x \in K$，其高度$\operatorname{house}(x)$定义为各数$\lvert\sigma_i(x)\rvert$中的最大者（@def:nfld-house和@prop:nfld-embeddings）。$\operatorname{den}(x)$是使$mx$为代数整数的最小整数$m \geq 1$，$x$的分母即此数；由@prop:nfld-fractions可知它存在。

::: lemma lem:dgsc-sizes (高度与分母的规则) {lean="none: elementary rules, used on paper only"}
设$x, y \in K$。

1. 使得$mx$为代数整数的整数$m$是$\operatorname{den}(x)$的倍数。
2. $\operatorname{den}(x + y)$整除$\operatorname{den}(x)$与$\operatorname{den}(y)$的最小公倍数，且$\operatorname{den}(xy)$整除$\operatorname{den}(x)\operatorname{den}(y)$。
3. $\operatorname{house}(x + y) \leq \operatorname{house}(x) + \operatorname{house}(y)$ 和 $\operatorname{house}(xy) \leq \operatorname{house}(x)\operatorname{house}(y)$。
:::

::: proof
(1) 这些整数组成的集合对加法封闭，对乘以整数也封闭。因此它是$\mathbb{Z}$的理想，且由其中最小的正元素生成。(2) 若$m$是最小公倍数，则$mx$和$my$是代数整数，$m(x + y)$也是。若$k = \operatorname{den}(x)$和$l = \operatorname{den}(y)$，则$klxy = (kx)(ly)$是代数整数。现在用第 1 部分。(3) 这就是@prop:nfld-house。
:::

这些规则是不等式，而相消可使左边小得多。对$x = \sqrt2$和$y = 1 - \sqrt2$，它们之和的高度为$1$，上界为$\sqrt2 + 1 + \sqrt2$。

## 非零数并不太小

::: lemma lem:dgsc-liouville (利奥维尔不等式) {lean="none: Mathlib has the product formula for the norm but not this inequality"}
设$K \subset \mathbb{C}$为次数是$d$的数域，且设$x \in K$，$x \neq 0$。则
$$ \lvert x\rvert \geq \operatorname{den}(x)^{-d}\operatorname{house}(x)^{-(d-1)} . $$ {#eq:dgsc-liouville}
这里$\lvert x\rvert$是$\mathbb{C}$的绝对值。应用每个嵌入$\sigma_i$时，该不等式对$\lvert\sigma_i(x)\rvert$也成立。
:::

::: proof
设 $m = \operatorname{den}(x)$。代数整数 $mx$ 的范数 $N$ 是一个有理整数，且不为零。它是所有嵌入（@prop:nrmd-embeddings）的乘积。所以
$$ 1 \leq \lvert N\rvert = \prod_{i=1}^d\lvert\sigma_i(mx)\rvert = m^d\prod_{i=1}^d\lvert\sigma_i(x)\rvert . $$
选一个因子。包含关系$K \subset \mathbb{C}$是其中一个嵌入，它给出因子$\lvert x\rvert$。其余$d - 1$个因子每一个都不超过$\operatorname{house}(x)$。这给出$1 \leq m^d\lvert x\rvert\operatorname{house}(x)^{d-1}$。
:::

这是**Liouville 不等式**。对$d = 1$，它说分母为$m$的非零分数，其绝对值至少为$1/m$。一般情形下，它需要关于$x$的两个事实：分母的界，以及*所有*共轭数的界。

在应用中，我们知道一个整数$D \geq 1$使得$Dx$为代数整数，以及一个数$H \geq \operatorname{house}(x)$。则$\lvert x\rvert \geq D^{-d}H^{-(d-1)}$，因为$D \geq \operatorname{den}(x)$。若$H \geq 1$，则也有$\lvert x\rvert \geq (DH)^{-d}$。这种形式更简短，也稍弱一些。

::: pitfall pit:dgsc-house (高度可以小于一)
不等式$\lvert x\rvert \geq (\operatorname{den}(x)\operatorname{house}(x))^{-d}$对某些$x$不成立。对$x = \frac13$和$d = 1$，右边是$1$。当$\operatorname{house}(x) \geq 1$时成立，例如对每个非零代数整数（@prop:nfld-house）。一般情形下，把高度换成$\max(1, \operatorname{house}(x))$。
:::

::: example ex:dgsc-golden (一个二次数)
设 $x = \frac{1 + \sqrt5}{3}$。$x$ 与其共轭数之和为 $\frac23$，乘积为 $-\frac49$。因此最小多项式为 $x^2 - \frac23x - \frac49$，且 $mx$ 满足多项式 $x^2 - \frac{2m}{3}x - \frac{4m^2}{9}$。其系数为整数当且仅当 $3$ 整除 $m$。所以 $\operatorname{den}(x) = 3$。

共轭是$\frac{1 - \sqrt5}{3} = -0.41202\ldots$，所以$\operatorname{house}(x) = x = 1.07868\ldots$。在$d = 2$的情形下，@eq:dgsc-liouville给出两个共轭的下界$1/(9 \cdot 1.07868\ldots) = 0.10300\ldots$。较小那一个的绝对值是$0.41202\ldots$。
:::

这个界对差给出什么？若$p/q$是接近次数为$d$的实数$\beta$的分数，则$x = \beta - \frac pq$有一个大小为$q$的分母，且高度有界。因此$\lvert x\rvert \geq cq^{-d}$，这就是 A5（@thm:aclo-liouville）中的 Liouville 定理。对$d = 2$，$\beta$的渐近分数表明这个指数不能改进。

::: check chk:dgsc-sizes
1. 求$\frac{\sqrt2}{6}$的高度和分母。
2. 设 $x = (\sqrt2 - 1)^{10}$。@eq:dgsc-liouville说了什么，以及 $x$的大小是多少？
3. 为什么$\operatorname{den}(\sqrt2\cdot\sqrt2/2)$不等于$\operatorname{den}(\sqrt2)\operatorname{den}(\sqrt2/2)$？
:::
