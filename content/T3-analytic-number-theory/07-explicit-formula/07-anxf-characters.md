---
title: 特征标对应的公式
---

对于等差数列中的素数，我们需要这些和：$\psi(x, \chi) = \sum_{n \le x} \chi(n) \Lambda(n)$。思路和$\psi(x)$一样，只是用$-\frac{L'}{L}(s, \chi)$代替$-\frac{\zeta'}{\zeta}(s)$。对$\chi \neq \chi_0$，在$1$处没有极点，所以没有主项$x$。但有三处细节要小心，因为常数不能依赖于$q$。

- *特征标不是本原的。* 这时它由一个本原特征标$\chi^*$诱导，而$\psi(x, \chi)$和$\psi(x, \chi^*)$只在整除$q$的素数$p$的幂次上不同。素数$p$在$x$以内至多有$\frac{\log x}{\log p}$个幂，每个的权重为$\log p$。这样的素数有$O(\log q)$个，所以
$$ |\psi(x, \chi) - \psi(x, \chi^*)| \le \sum_{p \mid q} \log x = O(\log q \log x) . $$ {#eq:anxf-imprimitive}
- *点$0$处。* 偶的本原特征标满足$L(0, \chi) = 0$。所以函数$\frac{L'}{L}(s, \chi) \frac{x^s}{s}$在$0$处有二阶极点。
- *靠近$0$的零点。* 如果$\beta_1$是例外零点（@def:anzr-exceptional），那么$1 - \beta_1$也是零点，并且靠近$0$。这时项$\frac{x^\rho}{\rho}$很大，必须有某种东西来抵消它。

本节中，$L(s, \chi)$的非平凡零点是指本原特征标$\chi^*$的零点。由@thm:anzr-characters、@thm:anpr-nonvanishing和对称性，它们满足$0 < \beta_\rho < 1$。

::: theorem thm:anxf-explicit-l (特征标的显式公式)
设$q \ge 1$，设$\chi$是模$q$的特征标，设$2 \le T \le x$。求和遍历$L(s, \chi)$的非平凡零点，按重数计算。所有常数都是绝对常数。

1. 当$\chi \neq \chi_0$时
$$ \psi(x, \chi) = - \sum_{|\gamma_\rho| \le T} \frac{x^\rho}{\rho} + \sum_{|\gamma_\rho| \le 1} \frac1\rho + O\Big( \frac{x \log^2(qx)}{T} \Big) . $$ {#eq:anxf-explicit-l}
2. 当$\chi \neq \chi_0$时，设$\sum'$是对$|\gamma_\rho| \le T$的求和，去掉同时满足$|\gamma_\rho| \le 1$和$\beta_\rho < \frac12$的零点。则
$$ \psi(x, \chi) = - {\sum_{|\gamma_\rho| \le T}}' \frac{x^\rho}{\rho} + O\Big( \frac{x \log^2(qx)}{T} + \sqrt x \log q \Big) . $$ {#eq:anxf-explicit-l-short}
3. 对于主特征$\psi(x, \chi_0) = \psi(x) + O(\log q \log x)$。
:::

::: proof
第三部分由@eq:anxf-imprimitive推出，其中常数函数$1$充当$\chi^*$。第一部分的思路是证明@thm:anxf-explicit，但左边是$\sigma = -\frac12$。对$T \le x$，@eq:anxf-imprimitive中的误差为$O\big( \frac{x \log^2(qx)}{T} \big)$。因此，我们可以假设$\chi$模$q > 1$是原特征。

*佩龙。* 因为$|\chi(n) \Lambda(n)| \le \Lambda(n)$，所以佩龙公式取$b = 1 + \frac{1}{\log x}$时的误差不超过@ex:anxf-psi-perron中的误差。对$T \le x$，这就是$O\big( \frac{x \log^2 x}{T} \big)$。从$\psi_0(x, \chi)$到$\psi(x, \chi)$的这一步耗费$O(\log x)$，它更小。

*高度。* 由@eq:anxf-unit-interval-l知，有$O(\log qT)$个零点满足$T - 1 \le |\gamma_\rho| \le T + 2$。如同@lem:anxf-good-heights，我们找到一个$T_1 \in [T, T + 1]$，它与所有$|\gamma_\rho|$的距离至少为$\frac{c}{\log qT}$。于是由@eq:anxf-local-sum-l，对$t = \pm T_1$和$\sigma \ge -\frac12$有$\frac{L'}{L}(s, \chi) = O(\log^2 qT)$（对$\sigma \ge 2$，它是有界的）。两条水平边给出$O\big( \frac{x \log^2(qT)}{T \log x} \big)$。

*左边。* 每个零点到直线$\sigma = -\frac12$的距离至少为$\frac12$。所以在那里有$\frac{L'}{L} = O(\log(q(|t| + 2)))$，积分是$O\big( x^{-1/2} \log(qT) \log T \big)$。

*留数。* 一个零点$\rho$给出$-\frac{x^\rho}{\rho}$。从$T_1$到$T$时，我们略去了$O(\log qT)$项，每项大小至多为$\frac xT$。现在让@eq:anxf-local-sum-l中的$s \to 0$：
$$ \frac{L'}{L}(s, \chi) = \frac{1 - a}{s} + b_0 + O_\chi(|s|) , \qquad b_0 = - \sum_{|\gamma_\rho| \le 1} \frac1\rho + O(\log q) . $$ {#eq:anxf-b-zero}
由于$\frac{x^s}{s} = \frac1s + \log x + \dots$，$-\frac{L'}{L}(s, \chi) \frac{x^s}{s}$在$0$处的留数为$-b_0 - (1 - a) \log x$。这就给出第一部分中的第二个和。其余部分是$O(\log qx)$，即为$O\big( \frac{x \log^2(qx)}{T} \big)$。

*第二部分。* 先取一个满足$|\gamma_\rho| \le 1$和$\beta_\rho < \frac12$的零点。把它的两项合并：
$$ \Big| \frac{x^\rho - 1}{\rho} \Big| = \Big| \int_1^x u^{\rho - 1} \, du \Big| \le \int_1^x \frac{du}{\sqrt u} \le 2 \sqrt x . $$
这样的零点有$O(\log q)$个。对满足$|\gamma_\rho| \le 1$的其他零点，有$\frac{1}{|\rho|} \le 2$，所以$\frac1\rho$的和也是$O(\log q)$。
:::

所以，对接近$0$的零点$\rho = 1 - \beta_1$，两个大项$-\frac{x^\rho}{\rho}$和$\frac1\rho$相消到$2 \sqrt x$以内。但例外零点$\beta_1$本身仍留在和中。它的项$-\frac{x^{\beta_1}}{\beta_1}$的大小几乎和$x$一样。第8章只能接受这一项。

对于原特征，也有精确公式。对奇特征$\chi_{-4}$，平凡零点是$-1, -3, -5, \dots$，并且
$$ \psi_0(x, \chi_{-4}) = - \sum_\rho \frac{x^\rho}{\rho} - \frac{L'}{L}(0, \chi_{-4}) + \tfrac12 \log \frac{x + 1}{x - 1} , \qquad \frac{L'}{L}(0, \chi_{-4}) = 0.7832\ldots $$ {#eq:anxf-minus-four}

| $x$ | $\psi(x, \chi_{-4})$ | $0$对 | $10$对 | $50$对 |
| --- | --- | --- | --- | --- |
| $20.5$ | $-0.2806$ | $-0.7344$ | $-0.4165$ | $-0.2640$ |
| $50.5$ | $-1.3130$ | $-0.7634$ | $-1.1205$ | $-0.9282$ |
| $1000.5$ | $-8.7134$ | $-0.7822$ | $-5.4711$ | $-7.3523$ |

::: check chk:anxf-characters
1. 当$q = 6$且$x = 10$时，$\psi(x, \chi_0) - \psi(x)$是什么？
2. 对奇特征，@eq:anxf-explicit-l中哪一项来自点$0$？
3. 为什么不对满足$|\gamma_\rho| \le 1$的所有零点之和直接写$O(\sqrt x \log q)$？
:::
