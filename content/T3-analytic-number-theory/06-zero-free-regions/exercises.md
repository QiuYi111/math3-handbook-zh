---
title: 练习
---

::: exercise exr:anzr-borel-shift {level=1}
由第1部分证明@lem:anzr-borel-caratheodory的第2部分。证明中哪里用到了$A + |f(a)| \ge 0$？
:::

::: exercise exr:anzr-borel-equality {level=1}
设$f$在$|z| < R$内全纯，且$f(0) = 0$、$\operatorname{Re} f \le A$，$A > 0$。

1. 证明$F = \frac{f}{2A - f}$满足$|F| \le 1$。再利用@thm:conf-schwarz-lemma得到$|f|$在@eq:anzr-borel-caratheodory中成立的界。
2. 证明$f(z) = \frac{2Az}{R + z}$在$z = -r$中两个界限处均取等号。
:::

::: exercise exr:anzr-polynomials {level=1}
1. 证明$5 + 8 \cos\theta + 4 \cos 2\theta + \cos 3\theta = (1 + x)(1 + 2x)^2$，其中$x = \cos\theta$。因此这个和永不为负。
2. 用它代替@eq:anzr-angle。$975$的常数在@ex:anzr-constant中改善了多少倍？
:::

::: exercise exr:anzr-low-heights {level=1}
1. 为什么只要$c < \log 2$，高度$|t| \le 14$在@thm:anzr-zeta中就不对$c$加以限制？
2. 证明中的哪两步对$\gamma$较小的零点不成立？
3. 无需计算零点即可说明某些$c > 0$对所有$|t| \le 14$成立。你失去了什么？
:::

::: exercise exr:anzr-product {level=2}
由@cor:anzf-log-derivative推导出@thm:anzr-zeta，不使用本章的两个引理。证明每一个$c < \frac{(2 - \sqrt3)^2}{5/2} = \frac{1}{34.82\ldots}$对所有足够大的$|\gamma|$处的零点均成立。
:::

::: exercise exr:anzr-log-zeta {level=2}
在@prop:anzr-bounds区域中，对于$|t| \ge 2$，设$\log \zeta(s)$是从$\sigma > 1$的实数值出发，先向上再向左得到的分支。证明$\log \zeta(s) = O(\log\log(|t| + 2))$。
:::

::: exercise exr:anzr-complex {level=2}
1. 设$\chi \neq \chi_0$为模$q$的特征，无论它是否为本原特征，并设$1 < \sigma \le 1.2$。由@eq:anch-log-derivative-real证明$-\operatorname{Re} \frac{L'}{L}(\sigma, \chi) \le \frac12 \log q - \sum_\rho \operatorname{Re} \frac{1}{\sigma - \rho}$，其中求和遍历$0 < \sigma < 1$中的零点。
2. 设$\chi^2 \neq \chi_0$。证明$L(s, \chi)$的每个实零点都满足$\beta < 1 - \frac{1}{35 \log q}$。
:::

::: exercise exr:anzr-entire {level=2}
设$f$是阶为$1$且无零点的整函数。用@lem:anzr-borel-caratheodory证明$f(z) = e^{a + bz}$，其中$a$和$b$为常数。
:::

::: exercise exr:anzr-powers {level=2}
设$A \ge 1$且$c' = \frac{c}{A + 1}$，其中$c$是@def:anzr-exceptional中的常数。设$\chi_1$和$\chi_2$为模$q_1 < q_2$的两个不同的实本原特征，其 L 函数有实零点$\beta_i > 1 - \frac{c'}{\log q_i}$。证明$q_2 > q_1^A$。
:::

::: exercise exr:anzr-coefficients {level=2}
设 $T(\theta) = a_0 + a_1 \cos\theta + \dots + a_n \cos n\theta \ge 0$ 对所有 $\theta$ 成立，且 $a_0 > 0$。

1. 说明如果$a_1 \le a_0$，用@thm:anzr-zeta的方法得不到任何结果。
2. 证明 $a_1 < 2a_0$。
3. 证明$\frac{a_1}{a_0}$可以无限接近于$2$。
:::

::: exercise exr:anzr-partial-sums {level=2}
设$D \neq 1$为基本判别式，且设$S(n) = \sum_{m \le n} \chi_D(m)$。

1. 假设$L(s, \chi_D)$有一个实零点$\beta \ge \frac12$。证明：某些$S(n)$是负数。
2. 设$D > 0$。证明：某些$S(n)$是负数。因此，@alg:anzr-real-zeros的第一步仅对$D < 0$有帮助。
3. 证明$L(\sigma, \chi_5) > 0$对$\sigma > 0$成立。因此，第1部分的逆命题不成立。
:::

::: exercise exr:anzr-small-l-one {level=3}
设$\chi \neq \chi_0$是模$q$的实特征。设$A \ge 1$和$y \ge A^2 \sqrt q \log q$，并假设对所有素数$p \le y$，都有$\chi(p) = -1$。证明$L(1, \chi) \le \frac5A$。（用两种方法计算$\sum_{n \le y} r(n)$对$r = 1 * \chi$的和，并使用@thm:anch-polya-vinogradov。）
:::

::: exercise exr:anzr-littlewood {level=3}
假设$|\zeta(\sigma + it)| \le C \log^5 t$对$t \ge 3$和$\sigma \ge 1 - \frac{(\log\log t)^2}{\log t}$成立。证明：存在常数$c > 0$，使得$\zeta(s)$在$\sigma \ge 1 - \frac{c \log\log t}{\log t}$、$t \ge 3$处没有零点。检验@thm:anzr-general-region的每个假设。
:::

::: exercise exr:anzr-l-one-lower {level=3}
设$\chi \neq \chi_0$是模$q$的实特征。字母$c'$是一个正的绝对常数，但每次出现时不一定相同。

1. 假设$L(s, \chi)$没有例外零点。证明$L(1, \chi) \ge \frac{c'}{\log q}$。
2. 假设$\beta_1$是$L(s, \chi)$的例外零点，且$q \ge 8$。证明$c' (1 - \beta_1) \le L(1, \chi) \le 3 (1 - \beta_1) \log^2 q$。
3. 证明：对满足$1 < q \le Q$的所有实原始特征，都有$L(1, \chi) \ge \frac{c'}{\log Q}$，至多有一个例外。
:::

::: exercise exr:anzr-vallee-poussin {level=4 source=vallee1899}
查阅 de la Vallée Poussin 的论文，或达文波特书中的第13章，了解他在1899年如何找到自己的区域。将他的论证与@exr:anzr-product比较。他需要$\zeta(s)$的哪些性质，而我们的证明没有用到？两种方法中，哪一种更容易推广到只知道上界的函数？
:::

::: exercise exr:anzr-page-paper {level=4 source=page1935}
设$x$很大且$Q = e^{\sqrt{\log x}}$。假设模$q_1 \le Q$的特征在@thm:anzr-page中是例外。

1. 证明 $q_1 \ge \frac{c' \log x}{(\log\log x)^6}$，其有效常数为 $c' > 0$。
2. 阅读佩奇（Page）的论文，或达文波特书中的第14章和第20章。他的定理对所有模数$q \le Q$的等差数列中的素数说明了什么？这与$q_1$的倍数有什么关系？
:::

::: exercise exr:anzr-compute {level=2 compute=true}
用@alg:anzr-real-zeros证明：对$|D| \le 10^4$的所有$L(s, \chi_D)$，在$[\frac12, 1]$中没有实零点。哪些$D$需要的步骤最多？当极限增大时，$L$的最小值会发生什么变化？
:::

::: exercise exr:anzr-lean {level=2 lean=true}
数学库（Mathlib）中有博雷尔-卡拉泰奥多里不等式`Complex.borelCaratheodory_zero`，适用于开圆盘上满足$f(0) = 0$的函数，且它在点$z$处有界。在 Lean 中推导出@eq:anzr-borel-caratheodory中的第一个界，对所有$|z| \le r$成立。
:::

## 谈一谈

- 向朋友解释：为什么不含零点、但越来越窄的区域，仍然足以给出误差项。
- 讲解为什么$\zeta(s)$的极点与零点会相互排斥。
- 项目：用计算机找出其他永远不为负的余弦和。在@thm:anzr-zeta中，你能得到多好的常数？
