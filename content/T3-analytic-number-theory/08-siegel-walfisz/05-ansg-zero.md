---
title: 与零点的距离
---

## 从数值到零

西格尔定理涉及$L(1, \chi)$，但显式公式需要零点$\beta$的界。函数$L(s, \chi)$必须从$0$处的$\beta$上升到$L(1, \chi)$处的$1$，且其斜率不大。

::: corollary cor:ansg-zero (西格尔关于实零点的界)
对每一个$\varepsilon > 0$，存在一个数$C(\varepsilon) > 0$，使得对每一个$q > 1$和每一个模$q$的非主实特征$\chi \neq \chi_0$，$L(s, \chi)$的每个实零点$\beta$都满足
$$ \beta \le 1 - C(\varepsilon) \, q^{-\varepsilon} . $$ {#eq:ansg-zero}
对$\varepsilon < \frac12$，这个证明给出的常数不是有效的。
:::

::: proof
*约化。* 对$C(\varepsilon) \le 1$，若$\beta \le 0$成立，则无需证明。诱导特征的零点满足$\beta > 0$，它们就是本原特征$\chi^*$的零点，而本原特征的模至多为$q$。因此设$\chi$为本原特征。满足$q < 8$的特征只有有限个，对这些特征，一个较小的常数就足够了。设$q \ge 8$。

*远离1的情形。* 若$\beta < 1 - \frac{1}{\log q}$，则结论成立，因为$\frac{1}{\log q} \ge \varepsilon q^{-\varepsilon}$。这仍然是$\log y \le y$，其中$y = q^\varepsilon$。

*接近1的情形。* 设$1 - \frac{1}{\log q} \le \beta < 1$。由中值定理，在$\beta$与$1$之间存在一个$\xi$，使得$L(1, \chi) = (1 - \beta) L'(\xi, \chi)$。因此，@eq:anzr-derivative-l给出
$$ L(1, \chi) \le 3 \, (1 - \beta) \log^2 q . $$ {#eq:ansg-value-from-zero}
左边使用@thm:ansg-siegel，取$\frac\varepsilon2$；右边使用$\log q \le \frac4\varepsilon q^{\varepsilon/4}$。这给出$1 - \beta \ge \frac{\varepsilon^2}{48} \, C'\big( \frac\varepsilon2 \big) \, q^{-\varepsilon}$，其中$C'$是西格尔定理中的常数。
:::

对$\varepsilon > \frac12$，我们知道的更多。@prop:anzr-effective给出$1 - \beta \ge \frac{1}{355 \sqrt q \log^3 q}$，对$q \ge 8$成立，且常数是有效的。

## 一个零点的三个界限

设$\beta_1$为模$q$的例外零点。@thm:ansg-exceptional中的坏项只占份额的一小部分，而且只有当$\log x$远大于$\frac{1}{1 - \beta_1}$时才是这样。下表显示这个数能有多大。

| 有界 | $\frac{1}{1 - \beta_1}$ 至多 | 常数 |
|---|---|---|
| 第6.7节 | $355 \sqrt q \log^3 q$ | 有效 |
| 西格尔 | $\frac{1}{C(\varepsilon)} q^\varepsilon$，每个$\varepsilon > 0$ | 对$\varepsilon < \frac12$不是有效的 |
| 无例外零点 | $\frac1c \log 2q$ | 有效，对所有$q$是猜想 |

对$q = 10^6$，第一行是$9.4 \cdot 10^8$，即数$x$有$4 \cdot 10^8$位数字。

## 返回来

西格尔定理的两种形式说的是同一件事。假设我们知道$\beta \le 1 - C q^{-\varepsilon}$对所有模$q$的实零点成立。令$\eta = \min\big( \frac C2 q^{-\varepsilon}, \frac18 \big)$。那么$L(s, \chi)$在$[1 - \eta, 1]$中没有零点，我们可以像情形1那样在$s = 1 - \eta$处使用@eq:ansg-two-below。左边是负数，所以$L(1, \chi) \ge \frac\eta2 (256 \, q)^{-6\eta}$。由于$\eta \log q$有界，这至少是$q^{-\varepsilon}$的常数倍。这一步是有效的（@exr:ansg-way-back）：只要有零点常数的人，就能得到函数值的常数。

::: check chk:ansg-zero
1. 假设对某个$q \ge 8$，$L(1, \chi) \ge \frac{1}{10 \log q}$成立。由此能得出实零点的什么界？
2. 为什么“返回来”这一步需要整个区间$[1 - \eta, 1]$内都没有零点，而不只是点$1 - \eta$处没有零点？
:::
