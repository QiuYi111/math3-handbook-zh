---
title: 例外零点很罕见
---

对于一个模，至多有一个例外零点。对于每一个模都存在一个例外零点吗？使用两个实特征的证明并不要求这些模相等。

## 两个模数

::: theorem thm:anzr-landau (兰道)
设$\chi_1$对$q_1$取模与$\chi_2$对$q_2$取模为两个不同的实原始特征，且满足$q_1, q_2 > 1$。设$\beta_1$为$L(s, \chi_1)$的实零点，$\beta_2$为$L(s, \chi_2)$的实零点。则，以@def:anzr-exceptional中的常数$c$为基准，
$$ \min(\beta_1, \beta_2) \le 1 - \frac{c}{\log(q_1 q_2)} . $$ {#eq:anzr-landau}
:::

::: proof
设$l = \log(q_1 q_2)$和$\delta = \frac{1}{24 C_1 l}$，且假设两个零点均大于$1 - \frac{\delta}{20} = 1 - \frac cl$。由@lem:anzr-two-characters可知，模$q_1 q_2$的特征$\chi_1 \chi_2$不是主特征，因为原始特征$\chi_1$与$\chi_2$不同。使用@eq:anzr-pole代替$\zeta$，并在点$1 + \delta$处对三个特征应用@eq:anzr-one-sided-l。保持$\beta_1$和$\beta_2$。三个误差之和为
$$ C_1 \big( \log 2q_1 + \log 2q_2 + \log 2 q_1 q_2 \big) = C_1 (2l + 3 \log 2) \le 3 C_1 l = \frac{1}{8\delta} , $$
因为 $q_1 q_2 \ge 3 \cdot 4$ 得到 $l > 3 \log 2$。所以 @eq:anzr-two-characters 说 $0 \le \frac1\delta \big( 1 - \frac{2}{1.05} + \frac18 \big)$。这是错误的，因为 $\frac{2}{1.05} > 1.9$。
:::

::: example ex:anzr-landau (模数 67 和 163)
取$\chi_{-67}$和$\chi_{-163}$。它们的乘积是$\chi_D$，带有$D = 67 \cdot 163 = 10921$。表格有$-\frac{\zeta'}{\zeta}(\sigma)$，三个数字$-\frac{L'}{L}(\sigma, \chi)$以及四个数的和。

| $\sigma$ | $\zeta$ | $\chi_{-67}$ | $\chi_{-163}$ | $\chi_{10921}$ | 总和 |
|---|---|---|---|---|---|
| $1.1$ | $9.441$ | $-0.701$ | $-1.765$ | $1.372$ | $8.347$ |
| $1.01$ | $99.425$ | $-0.665$ | $-2.124$ | $1.505$ | $98.141$ |

在$L(s, \chi_{-67})$的$0.999$处的零点会向最后一行添加$-\frac{1}{0.011} = -91$。若两个函数都在$0.999$处有零点，则会添加$-182$，而其他正项远远不足以弥补这一差距。
:::

靠近$1$的实零点会把其他实本原特征的实零点推离（@fig:anzr-repulsion）。这种现象称为“排斥”，8.3 节以此为基础展开。

::: figure fig:anzr-repulsion {fig=t3-anzr-repulsion width=0.6}
两个实零点与兰兰界。坐标轴显示$1 - \beta_1$和$1 - \beta_2$，单位为$\frac{c}{\log(q_1 q_2)}$。阴影方块是被禁止的：两个零点中一个可以接近$1$，但不能同时接近。
:::

## 所有模直到 Q

::: theorem thm:anzr-page (页)
设 $Q \ge 3$。在所有模为 $q \le Q$ 的原始特征 $\chi$ 中，至多有一个其函数 $L(s, \chi)$ 有实零点。
$$ \beta > 1 - \frac{c}{2 \log Q} . $$ {#eq:anzr-page}
如果存在一个，则$\chi$为实数，零点是单零点，且$L(s, \chi)$没有其他满足@eq:anzr-page的实数零点。这里$c$是@def:anzr-exceptional的常数，因此页常数为$\frac c2$。
:::

::: proof
设$1 < q \le Q$。因为$2q \le 2Q < Q^2$，所以$\frac{c}{2 \log Q} < \frac{c}{\log 2q}$。于是@eq:anzr-page中的零点落在模$q$的区域@thm:anzr-characters内。因此$\chi$是实数，该零点是单零点，也是$L(s, \chi)$在该区域内唯一的零点。当$q = 1$时，函数是$\zeta(s)$，它在区域内没有实零点。假设两个不同的模$q_1$$q_2$有这种零点。由@thm:anzr-landau，其中一个至多为$1 - \frac{c}{\log(q_1 q_2)} \le 1 - \frac{c}{2 \log Q}$，因为$q_1 q_2 \le Q^2$。矛盾。
:::

对于所有不超过$Q$的模，至多有一个不良本原特征。它的模$q_1$的倍数就是其余的“坏模”。只要常数足够小，每个例外本原特征的模都大于前一个模的给定次幂（@exr:anzr-powers）。要说明$q_1$很大，需要一个针对单个零点的界。

::: check chk:anzr-rare
1. 两个不同的模数$q_1$和$q_2$能否因为同一个本原特征而都是例外情况？
2. 为何帕奇定理需要比$c$更小的常数？
:::
