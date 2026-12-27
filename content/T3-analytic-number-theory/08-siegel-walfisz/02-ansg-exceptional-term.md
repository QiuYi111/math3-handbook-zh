---
title: 含有一个异常项的数列
---

## 一个零出现在 0.99 的世界

假设对于某个实特征$\chi_1$模$q$，$L(s, \chi_1)$有零点$\beta_1 = 0.99$。目前已知不存在这样的零点，也没有人预期存在。在$\psi(x, \chi_1)$的显式公式中，它产生项$-\frac{x^{0.99}}{0.99}$。所有其他模$q$的特征的零点都离$1$更远，因此这里我们忽略它们。由正交性，类$a$则得到
$$ \frac{x}{\varphi(q)} \Big( 1 - \chi_1(a) \, \frac{x^{-0.01}}{0.99} \Big) . $$
对于$x = 10^{10}$我们有$\frac{x^{-0.01}}{0.99} = 0.8024$。拥有$\chi_1(a) = 1$的班级获得其份额的$0.198$，而拥有$\chi_1(a) = -1$的班级获得其份额的$1.802$。在$x = 10^{100}$时，数值分别为$0.899$和$1.101$。@fig:ansg-bad-term显示了两部分逐渐趋近的缓慢过程。

::: figure fig:ansg-bad-term {fig=t3-ansg-bad-term width=0.85}
假设一个零点$\beta_1 = 0.99$会产生什么影响。曲线显示了某类函数主项与其份额之比$\frac{x}{\varphi(q)}$：对于$\chi_1(a) = -1$（虚线）和对于$\chi_1(a) = 1$（实线）。若没有这个零点，两者都将呈现虚线。目前尚不知存在这样的零点。
:::

## 定理

该定理指出，这类项至多有一个，其余部分是较小的误差。我们将在全章中为误差项选择一个常数$\kappa$。

::: theorem thm:ansg-exceptional (等差数列中的例外零点与素数)
存在一个常数$\kappa > 0$，具有以下性质：设$x \ge 2$、$1 \le q \le e^{\sqrt{\log x}}$和$\gcd(a, q) = 1$。

1. 若模 $q$不存在例外零点，则
$$ \psi(x; q, a) = \frac{x}{\varphi(q)} + O\big( x e^{-\kappa \sqrt{\log x}} \big) . $$ {#eq:ansg-no-exception}
2. 如果$\beta_1$是模$q$的例外零点，且$\chi_1$是其特征，则
$$ \psi(x; q, a) = \frac{x}{\varphi(q)} - \frac{\chi_1(a)}{\varphi(q)} \cdot \frac{x^{\beta_1}}{\beta_1} + O\big( x e^{-\kappa \sqrt{\log x}} \big) . $$ {#eq:ansg-exceptional}

常数$\kappa$及误差项中的常数是绝对常数，且可以计算。
:::

::: proof
存在一个常数$c$，使它具有以下性质。设@def:anzr-exceptional、$\kappa_0 \le \frac12$和@thm:anxf-prime-number-error。
$$ \kappa = \min\Big( \frac c8 , \frac{\kappa_0}{2} \Big) . $$ {#eq:ansg-kappa}
终于给出了$x$和$q$，零点的高度为$T = e^{\sqrt L}$与$L = \log x$。我们可以假设$L \ge 1$，因为对于$x < e$，所有项都有界。则$2 \le T \le x$。

*人物.* 由 @eq:anch-orthogonality-chi
$$ \psi(x; q, a) = \frac{1}{\varphi(q)} \sum_{\chi} \overline{\chi(a)} \, \psi(x, \chi) , $$ {#eq:ansg-average}
其中$\chi$遍历模$q$的$\varphi(q)$个特征。这是一个带有绝对值为$1$的因子的平均值。若每个$\psi(x, \chi)$的误差至多为$E$，则平均值也是如此。

*主要人物。* 由@thm:anxf-explicit-l的第3部分及@thm:anxf-prime-number-error可知$\psi(x, \chi_0) = \psi(x) + O(\log q \log x) = x + O\big( x e^{-\kappa_0 \sqrt L} + L^{3/2} \big)$。

其他角色。设 $\chi \neq \chi_0$。使用 @eq:anxf-explicit-l-short。由于 $\log(qx) \le 2L$，其误差为 $O\big( L^2 \, x e^{-\sqrt L} + \sqrt{x L} \big) = O\big( x e^{-\kappa \sqrt L} \big)$。这同样适用于 $\chi$非本原的情况：@eq:anxf-imprimitive中的额外项 $O(\log q \log x)$属于误差部分。

其中$|\gamma_\rho| \le T$遍取模$|\gamma_\rho| \le 1$的全部$\beta_\rho < \frac12$个特征。这是一个平均值，各项的绝对值都为$1 - \beta_1$。如果每个@thm:anxf-explicit-l的误差至多为$2 \sqrt x$，那么平均值也是如此。

*非例外的零点。* $L(s, \chi)$的非平凡零点也是$L(s, \chi)$本身的零点，无论$\chi$是否为本原形式。因此，对于模$q$，@thm:anzr-characters适用于这些零点。从$q (T + 2) \le 2q T \le 2 e^{2 \sqrt L}$开始，有$\log(q (|\gamma_\rho| + 2)) \le 3 \sqrt L$。因此有$\beta_\rho \le 1 - \frac{c}{3 \sqrt L}$和$|x^\rho| \le x e^{-\frac c3 \sqrt L}$。到@eq:anxf-unit-interval-l时，存在$O(\log q (n + 2))$个零点具有$n \le |\gamma_\rho| < n + 1$。那些和的零点具有$|\gamma_\rho| \le 1$，则具有$\frac{1}{|\rho|} \le 2$。因此，在和的零点上
$$ \sum \frac{1}{|\rho|} = O\Big( \log 2q + \sum_{1 \le n \le T} \frac{\log q (n + 2)}{n} \Big) = O(L) . $$
这些零相加得到$O\big( L x e^{-\frac c3 \sqrt L} \big) = O\big( x e^{-\kappa \sqrt L} \big)$，因为$\kappa < \frac c3$。

*例外零点。* 由@thm:anzr-characters，模$q$至多一个特征有例外零点，且这个零点是单零点。它大于$\frac12$，所以它出现在其特征$\chi_1$的求和中。在该求和中它贡献$-\frac{x^{\beta_1}}{\beta_1}$。在@eq:ansg-average中，这一项得到因子$\frac{\overline{\chi_1(a)}}{\varphi(q)} = \frac{\chi_1(a)}{\varphi(q)}$，因为$\chi_1$为实数。
:::

误差中不包含因子$\frac{1}{\varphi(q)}$。因此，定理只有在$\varphi(q)$小于$e^{\kappa \sqrt{\log x}}$时才有意义。对于你所写出的所有$x$，以$\kappa \le \frac{c}{8} < \frac{1}{32000}$来看，这个范围非常小。

## 仅有一族模是不良的。

页定理还说明更多内容。设$Q = e^{\sqrt{\log x}} \ge 3$。由@thm:anzr-page可知，最多存在一个模$q_1 \le Q$的本原特征，其具有实零点$\beta > 1 - \frac{c}{2 \log Q}$。若$q \le Q$不是该$q_1$的倍数，则模$q$的例外零点属于另一个本原特征。它满足$\beta_1 \le 1 - \frac{c}{2 \sqrt{\log x}}$，且@eq:ansg-exceptional的第二项至多为$2 x^{\beta_1} \le 2 x e^{- \frac c2 \sqrt{\log x}}$，这部分属于误差项。因此，对每一个$x$，公式@eq:ansg-no-exception在所有模$q \le e^{\sqrt{\log x}}$上成立，除非是某个特定数$q_1$的倍数。此处的所有常数均可计算得出。这通常已足够，例如当对多个模的误差进行累加时。但关于每一个单独模的定理必须处理$q_1$。

::: check chk:ansg-exceptional-term
1. 将@eq:ansg-exceptional中的主要项在所有$a$中带有$\gcd(a, q) = 1$的情况下相加。坏项会变成什么？
2. 在哪个证明步骤中，如果$\chi$不是本原的，会出现$L(s, \chi)$在直线$\sigma = 0$上的零点？
3. 设$\beta_1$对$q$是例外的。对于哪些$x$，有$x^{\beta_1 - 1} = \frac{1}{10}$？
:::
