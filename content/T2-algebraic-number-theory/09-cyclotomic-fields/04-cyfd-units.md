---
title: 单位
---

从现在起，$p$是奇素数，$\zeta = \zeta_p$，$\lambda = 1 - \zeta$。1847的证明需要关于$\mathbb{Z}[\zeta]$的单位的信息。在本节中，我们先写出许多单位。然后我们证明，每个单位都是$\zeta$的幂乘以一个实数。

## 可以写出的单位

对于$p \nmid a$，商$(1 - \zeta^a)/(1 - \zeta)$是单位，由@eq:cyfd-ratio可知；由同一公式可知，商$(1 - \zeta^a)/(1 - \zeta^b)$对于$p \nmid ab$也是单位。对于$a = 2$和$b = 1$，这是$1 + \zeta$。

::: definition def:cyfd-cyclotomic-unit (循环单位)
$\mathbb{Q}(\zeta_p)$的一个**分圆单位**，是形如$\pm\zeta^k$的数和形如$(1 - \zeta^a)/(1 - \zeta)$的数（其中$p \nmid a$）及其倒数的乘积。
:::

::: lean def:cyfd-cyclotomic-unit
:::

::: example ex:cyfd-units-five ($p = 5$的单位)
设 $\gamma = \frac{1 + \sqrt5}{2}$。我们有 $1 + e^{it} = 2\cos\frac t2 \, e^{it/2}$。由 $t = \frac{2\pi}{5}$ 和 $2\cos\frac{\pi}{5} = \gamma$ 得到 $1 + \zeta_5 = \gamma e^{i\pi/5}$。另外 $e^{i\pi/5} = -e^{6\pi i/5} = -\zeta_5^3$。所以
$$ 1 + \zeta_5 = -\zeta_5^3 \, \gamma . $$ {#eq:cyfd-one-plus-zeta}
单位$1 + \zeta_5$是单位根乘以实单位$\gamma$。$\gamma$的幂互不相同，所以$\mathbb{Z}[\zeta_5]$有无穷多个单位。如果我们为$\zeta_5$选择另一个本原五次单位根，那么$\gamma$可以变为它的共轭$\frac{1 - \sqrt5}{2}$。
:::

对于每一个奇数$p$，我们可以将单位$(1 - \zeta^a)/(1 - \zeta)$乘以$\zeta$的某次幂，得到一个实数。设$s$为一个整数，且满足$2s \equiv 1 - a \pmod p$。则
$$ \varepsilon_a = \zeta^s \, \frac{1 - \zeta^a}{1 - \zeta} $$ {#eq:cyfd-real-unit}
是实数。事实上$\frac{1 - \zeta^{-a}}{1 - \zeta^{-1}} = \zeta^{1-a}\,\frac{1 - \zeta^a}{1 - \zeta}$，所以$\bar\varepsilon_a = \zeta^{-s + 1 - a}\,\frac{1 - \zeta^a}{1 - \zeta} = \varepsilon_a$。忽略符号，$\varepsilon_a$就是$\sin\frac{\pi a}{p}/\sin\frac{\pi}{p}$。

## Kummer引理

现在设$u$为任意单位。它可能与分圆单位相差甚远，但商$u/\bar u$始终在单位圆上，它的所有共轭也都在单位圆上。这就是证明的思路，@fig:cyfd-units给出了一个例子。

::: lemma lem:cyfd-kummer-units (Kummer关于单位的引理) {lean="none: the lemma of Kummer on units needs the real subfield and an argument of Kronecker on conjugates, a long proof that Mathlib does not have"}
设$u$为$\mathbb{Z}[\zeta]$的单位。则$u/\bar u = \zeta^k$，其中$k$是某个整数。存在整数$r$和$\mathbb{Z}[\zeta]$的实单位$\varepsilon$，使得$u = \zeta^r\varepsilon$。
:::

::: proof
复共轭是自同构$\sigma_{-1}$。所以$\bar u$是$\mathbb{Z}[\zeta]$的单位，且$v = u/\bar u$是整数。伽罗瓦群是阿贝尔群，所以对每个$\sigma_a$有$\sigma_a(\bar u) = \overline{\sigma_a(u)}$。因此$\sigma_a(v)$是一个复数除以它的共轭，其绝对值为$1$。由克罗内克定理（@thm:nfld-kronecker），$v$是单位根。$\mathbb{Q}(\zeta)$中的单位根是形如$\pm\zeta^k$的数（@ex:nfld-cyclotomic-w）。所以$u = \zeta^k\bar u$或$u = -\zeta^k\bar u$。

我们排除第二种情况。将$u = \sum a_i\zeta^i$写成整数$a_i$。由于$\zeta \equiv 1 \pmod\lambda$，$u$和$\bar u = \sum a_i\zeta^{-i}$都同余于$\sum a_i$模$\lambda$。因此$u \equiv \bar u \pmod\lambda$。若$u = -\zeta^k\bar u$，则$u \equiv -\bar u \equiv -u$，且$\lambda$整除$2u$。于是$\lambda$整除$2$，且$\operatorname{N}(\lambda) = p$整除$\operatorname{N}(2) = 2^{p-1}$。这对奇数$p$不成立。

所以 $u = \zeta^k\bar u$。由于 $p$是奇数，存在 $r$满足 $2r \equiv k \pmod p$。令 $\varepsilon = \zeta^{-r}u$。则 $\bar\varepsilon = \zeta^r\bar u = \zeta^{r-k}u = \zeta^{-r}u = \varepsilon$。
:::

这就是**Kummer关于单位的引理**。还有一个名称相近的命题，它说明一个单位何时是$p$次幂。我们在第8节中陈述它，第二种情况需要用到它。

::: figure fig:cyfd-units {fig=t2-cyfd-units width=0.95}
$\mathbb{Z}[\zeta_5]$中的单位$u = 1 + \zeta - \zeta^3$及其像$\sigma_2(u)$，连同它们的复共轭。商$u/\bar u$是$\zeta$，它的像$\sigma_2(u)/\sigma_2(\bar u)$是$\zeta^2$。两者都在单位圆上。
:::

非单位未必具有这一性质。对于$x = 2 + \zeta_5$，商$x/\bar x$的绝对值为$1$，但它不是整数，因为$x$和$\bar x$生成范数为$11$的不同素因子。

::: remark rem:cyfd-hypothesis (假设在何处起作用)
在$\mathbb{Z}[i]$中，排除符号的步骤失败，因为素数$1 - i$整除$2$。对于合数$n$，结论也可能不成立。数$u = 1 - \zeta_{15}$是单位，且具有$u/\bar u = -\zeta_{15}$，而这并非该域中根单位的平方。证明还利用了复共轭与所有自同构可交换这一性质。在域$\mathbb{Q}(\sqrt[3]{2}, \zeta_3)$中，这一性质不成立，且在那里单位$u$的商$u/\bar u$可能不是根单位。
:::

## 实子域

$\mathbb{Q}(\zeta)$中的实数元素构成域$K^+ = \mathbb{Q}(\zeta + \zeta^{-1})$，其次数为$\frac{p-1}{2}$。引理说：$\mathbb{Z}[\zeta]$中的单位，是$\zeta$的某个幂与$K^+$中一个单位的乘积。当$p = 3$时，实域是$\mathbb{Q}$，单位是六个数$\pm\zeta_3^j$。

当$p = 5$时，域$K^+$就是$\mathbb{Q}(\sqrt5)$。设$\varepsilon = \frac{a + b\sqrt5}{2} > 1$是它的一个单位，其中$a$和$b$是整数。它的共轭$\varepsilon'$是$\pm1/\varepsilon$，所以$a = \varepsilon + \varepsilon' > 0$，且$b\sqrt5 = \varepsilon - \varepsilon' > 0$。因此$a, b \geq 1$，且$\varepsilon \geq \gamma$。所以$\gamma$是大于$1$的最小单位。对任意单位$\varepsilon > 0$，选取$k$，使$\gamma^k \leq \varepsilon < \gamma^{k+1}$。此时$\varepsilon\gamma^{-k}$是$[1, \gamma)$中的一个单位，所以它等于$1$。因此，$\mathbb{Z}[\zeta_5]$的单位恰好是这些数$\pm\zeta_5^j\gamma^k$，它们都是分圆单位。

::: corollary cor:cyfd-units-integer (与共轭有关的同余式) {lean="none: the proof uses the lemma of Kummer on units, which Mathlib does not have"}
设$x$和$y$是整数，令$\alpha \in \mathbb{Z}[\zeta]$，再设$u$是一个满足$x + \zeta y = u\alpha^p$的单位。那么存在整数$k$，使得
$$ x + \zeta y \equiv \zeta^k(x + \zeta^{-1}y) \pmod p . $$ {#eq:cyfd-conjugate-congruence}
:::

::: proof
写出$\alpha = \sum a_i\zeta^i$。模$p$取$p$次幂时加法是相容的，所以$\alpha^p \equiv \sum a_i^p\zeta^{ip} = \sum a_i^p$。这是一个整数$c$。因此也有$\bar\alpha^p \equiv c$。取$u = \zeta^k\bar u$，得到$x + \zeta y \equiv \zeta^k\bar u c \equiv \zeta^k\bar u\bar\alpha^p$；而$\bar u\bar\alpha^p$是$x + \zeta y$的共轭。
:::

同余式@eq:cyfd-conjugate-congruence有四项，系数都是整数，这将在第一种情形下导致矛盾。单位$u$已经消去了。证明只用了关于它的一个信息，即指数$k$。

::: check chk:cyfd-units
1. 在$\mathbb{Z}[\zeta_7]$中，把单位$1 + \zeta_7$写成$\zeta_7^r\varepsilon$，其中$\varepsilon$是实单位，且$0 \leq r < 7$。
2. $1 - \zeta$是否等于$\zeta$的某个幂乘以一个实数？为什么这不与引理矛盾？
3. 对$u = \zeta_5 + \zeta_5^2$，求$r$和实单位$\varepsilon$。
:::
