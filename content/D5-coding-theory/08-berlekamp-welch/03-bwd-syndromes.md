---
title: 综合征与关键方程
---

第2.5节的综合征只取决于错误，而且只有$n - k$个字母。后面三节的译码器都从它开始。

从这里到第8.6节，代码是$\operatorname{RS}_q[n, k]$的@thm:rsb-cyclic-rs循环码，具有$n = q - 1$，$1 \le k < n$，以及生成多项式$\alpha$的$\mathbb{F}_q^\times$。位置从0到$n - 1$编号，码字是满足$c(\alpha^j) = 0$的$1 \le j \le n - k$。我们假设$t \ge 1$。

## 误差的幂和

设 $y = c + e$，其中 $e$在位置 $i_1, \dots, i_w$处有非零字母 $Y_1, \dots, Y_w$。我们称 $X_l = \alpha^{i_l}$为错误的位置，称 $Y_l$为错误的值。位置互不相同且不为0。校验值为
$$ S_j = y(\alpha^j) = e(\alpha^j) = \sum_{l=1}^{w} Y_l X_l^j \qquad (1 \le j \le 2t) . $$ {#eq:bwd-syndromes}
接收方知道等式左边，想要求出$X_l$和$Y_l$。这些方程对$X_l$不是线性的，但和之前一样，构造一个零点恰好的多项式会有帮助。

::: definition def:bwd-error-locator (误码定位多项式)
$e$的**错误定位多项式**为$\Lambda(x) = \prod_{l=1}^{w} (1 - X_l x) = 1 + \Lambda_1 x + \dots + \Lambda_w x^w$。
:::

::: lean def:bwd-error-locator
:::

它的零点是逆元$X_l^{-1}$，每个零点都是单零点。对于$w = 0$我们有$\Lambda = 1$。

::: definition def:bwd-error-evaluator (误差评估多项式)
$e$的**错误求值多项式**为$\Omega(x) = \sum_{l=1}^{w} Y_l X_l \prod_{m \ne l} (1 - X_m x)$。
:::

::: lean def:bwd-error-evaluator
:::

它的次数小于$w$，且当$w = 0$时，有$\Omega = 0$。综合征是$S(x) = S_1 + S_2 x + \dots + S_{2t} x^{2t - 1}$的系数。

::: definition def:bwd-key-equation (关键方程)
$S$的**关键方程**要求求出$\mathbb{F}_q$上的多项式$A \ne 0$和$B$，使下式成立
$$ A(x) S(x) \equiv B(x) \pmod{x^{2t}} , \qquad \deg A \le t , \quad \deg B < t . $$ {#eq:bwd-key}
:::

::: lean def:bwd-key-equation
:::

::: theorem thm:bwd-key-equation (关键方程成立) {lean="none: needs the syndromes as power series and the coprimality of the locator and the evaluator; the proof is long"}
对于每一个误差 $e$，我们有 $\Lambda S \equiv \Omega \pmod{x^{2t}}$ 和 $\gcd(\Lambda, \Omega) = 1$。如果 $w \le t$，则 $(\Lambda, \Omega)$ 是关键方程的解。
:::

::: proof
由@eq:bwd-syndromes，得$S(x) = \sum_{l=1}^{w} Y_l X_l \sum_{j=0}^{2t-1} (X_l x)^j$。几何级数满足$(1 - X_l x) \sum_{j=0}^{2t-1} (X_l x)^j = 1 - (X_l x)^{2t} \equiv 1 \pmod{x^{2t}}$。因此，$\Lambda$与项数$l$的乘积同余于$Y_l X_l \prod_{m \ne l} (1 - X_m x)$。这些项的和为$\Omega$。

$\Lambda$ 和 $\Omega$ 的一个正次公因式将会有某个 $X_l^{-1}$ 作为零点，因为 $\Lambda$ 是若干一次因式的乘积。但
$$ \Omega(X_l^{-1}) = Y_l X_l \prod_{m \ne l} (1 - X_m X_l^{-1}) \ne 0 , $$ {#eq:bwd-omega-value}
因为$Y_l \ne 0$且位置各不相同。对于$w = 0$，1 和 0 的最大公约数是 1。次数为$\deg \Lambda = w \le t$和$\deg \Omega < w$，或$\Omega = 0$。
:::

对于$w \le t$，比较同余式$w < j \le 2t$中$x^{j-1}$的系数。右边的系数均为0，所以
$$ S_j + \Lambda_1 S_{j-1} + \dots + \Lambda_w S_{j-w} = 0 \qquad (w < j \le 2t) . $$ {#eq:bwd-recurrence}
所以，综合征满足一个线性递推关系，其系数为$\Lambda$的系数。

::: example ex:bwd-key (第八章第二节的内容再次提及)
设 $q = 7$，$\alpha = 3$ 和 $k = 2$，因此得 $t = 2$。在 @ex:bwd-welch 中，位置 1 处有 $Y_1 = 6 - 5 = 1$ 的错误，位置 4 处有 $Y_2 = 2 - 6 = 3$ 的错误。错误的位置是 $X_1 = 3$ 和 $X_2 = 3^4 = 4$。接收到的词为 $S_1, \dots, S_4 = 1, 1, 2, 2$。两个多项式分别为 $\Lambda = (1 - 3x)(1 - 4x) = 1 + 5x^2$ 和 $\Omega = 3(1 - 4x) + 12(1 - 3x) = 1 + x$。乘积 $S\Lambda$ 为 $(1 + x + 2x^2 + 2x^3)(1 + 5x^2) \equiv 1 + x + 7x^2 + 7x^3 = 1 + x \pmod{x^4}$。
:::

## 牛顿恒等式及其他乘数

假设所有错误值都是1，每个二元码都是如此（第8.7节）。那么$S_j$是幂和$p_j(X_1, \dots, X_w)$，且$\Lambda_m = (-1)^m e_m(X_1, \dots, X_w)$，其中$e_m$是初等对称多项式。牛顿恒等式（@prop:splf-newton-identities）指出，对$1 \le m \le 2t$，有$S_m + \Lambda_1 S_{m-1} + \dots + \Lambda_{m-1} S_1 = -m \Lambda_m$；对$m > w$，有$\Lambda_m = 0$。左边是$\Lambda S$中$x^{m-1}$的系数，右边是$-\Lambda'$中的对应系数。所以在这种情况下，关键方程就是一组牛顿恒等式，并且有$\Omega = -\Lambda'$。

一个GRS码的校验矩阵的元素为$u_i \alpha_i^j$（@thm:rsb-grs-dual）。其syndromes为$\sum_i u_i e_i \alpha_i^j$，对应于$0 \le j < n - k$。它们的形式与@eq:bwd-syndromes相同，其中$u_i e_i$代替了$Y_l X_l$，$\alpha_i$代替了$X_l$。如果没有任何点为0，则本节内容依然成立。

::: check chk:bwd-syndromes
1. 所有$2t$综合征均为0，且$w \le t$。你知道关于$e$的什么信息？
2. 在$t = 2$的情况下，计算$\mathbb{F}_7$上的单个错误的$\Lambda$、$\Omega$和$S$，其中一个错误满足$X_1 = 2$和$Y_1 = 4$。
3. $(x\Lambda, x\Omega)$是否是关键方程的解，如果$w < t$？
:::
