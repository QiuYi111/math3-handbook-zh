---
title: 特殊值与符号
---

仍有两件事待解决：常数$B$中的值$\zeta'(0)$，以及证明不存在位于我们所见的第一个零点之下的零点。

## 实数轴上的值

::: proposition prop:anzf-zeta-prime-zero (在0处的值)
$\zeta(0) = -\frac12$ 和 $\zeta'(0) = -\frac12 \log 2\pi$。
:::

::: proof
第一个值是@ex:anzf-zero-value。第二个值，对@eq:anzf-zeta-first在$s = 0$处求导。第一项给出$-1$。最后一项是$\frac{s (s + 1)}{2}$倍的全纯函数，这个因子在$0$处取值为零，导数为$\frac12$。所以$\zeta'(0) = -1 + \frac12 J$，其中$J = \int_1^\infty \frac{\{x\} - \{x\}^2}{x^2} \, dx$。同一个积分出现在斯特林公式中。在@eq:anzf-stirling中，平移$x \mapsto x - 1$给出$R(1) = \frac12 J$。因为$\log \Gamma(1) = 0$，$z = 1$处的公式给出$0 = -1 + \frac12 \log 2\pi + \frac12 J$。所以$\zeta'(0) = -1 + 1 - \frac12 \log 2\pi$。
:::

在$(0, 1)$上，ζ函数为负。取$K = 0$和$N = 1$时，@eq:anzf-zeta-em中的余项介于$0$和$\frac\sigma{12}$之间，所以
$$ \zeta(\sigma) \le \frac{1}{\sigma - 1} + \frac12 + \frac{\sigma}{12} < -1 + \frac12 + \frac1{12} < 0 \qquad (0 < \sigma < 1) . $$ {#eq:anzf-negative}
例如，$\zeta(\frac12) = -1.4603545\ldots$因此，非平凡零点永远不会是实数。

在正偶整数处，$\zeta(2k)$是$\pi^{2k}$的有理倍数，倍数由@eq:gz-zeta-even给出；在负整数处，其值为有理数（@prop:gz-zeta-bernoulli）。在奇整数$3, 5, 7, \dots$处，还不知道有这样的公式。公式@eq:anzf-zeta-em取$N = 10$和$K = 5$，给出$\zeta(3) = 1.2020569031596$，误差小于$2 \cdot 10^{-14}$。阿佩里证明了$\zeta(3)$是无理数[@apery1979]。我们陈述这个结论，不加证明。截至2026年12月，$\zeta(5)$是无理数还没有经过同行评审的证明。OpenAI一份日期为2026年12月9日的预印本声称，$\pi, \zeta(3), \zeta(5), \zeta(7), \dots$代数无关[@openai2026q]，本章不使用这一结果。

## 高度14以下没有零点

符号的变化说明有零点。怎样证明某个区域内没有零点？所有零点对应的项之和为$0.0230957\ldots$，各项都为正，而高度小的零点会贡献一个很大的项。所以只需要少数几个已知零点，就容不下一个低高度的零点。

::: proposition prop:anzf-no-low-zero (没有低处的零点)
$\zeta$没有非平凡零点$\rho$满足$|\gamma_\rho| \le 14$。
:::

::: proof
我们在$14$上方找到十个零点，把它们的项从和中减去。低于$14$的零点至少两个一组出现，而两个就够了，容不下。

*第1步：十个零点。* @eq:gz-hardy-z的Hardy函数$Z(t) = e^{i\vartheta(t)} \zeta(\frac12 + it)$是实值函数，它的相位是$\vartheta(t) = \operatorname{Im} \log\Gamma(\frac14 + \frac{it}{2}) - \frac t2 \log \pi$。我们在十一个点上计算了它。

| $t$ | $14$ | $14.2$ | $21.1$ | $25.1$ | $30.5$ | $33$ |
|---|---|---|---|---|---|---|
| $Z(t)$ | $-0.106$ | $0.052$ | $-0.088$ | $0.124$ | $-0.096$ | $0.091$ |

| $t$ | $37.6$ | $41$ | $43.4$ | $48.1$ | $49.8$ |
|---|---|---|---|---|---|
| $Z(t)$ | $-0.027$ | $0.120$ | $-0.137$ | $0.142$ | $-0.037$ |

$\zeta$的值由@eq:anzf-zeta-em取$N = 20$和$K = 6$得到，在所有点上误差的界都小于$2 \cdot 10^{-6}$。相位由@eq:anzf-stirling在$z = \frac14 + \frac{it}{2}$处的主项得到。由@eq:anzf-stirling-bound取$\delta = \frac\pi2$，其误差至多为$\frac{1}{6|z|} \le 0.024$。相位的误差使值的变化至多为该误差乘以$|\zeta(\frac12 + it)|$。所以表中的每个符号都得到了证明。

符号交替出现。所以任意相邻两项之间，$Z$都有一个零点，而$\zeta$在临界线上有十个不同的零点。如果$p$是其区间的右端点，那么零点$\frac12 + i\gamma_\rho$及其共轭使$\operatorname{Re} \frac1\rho$的和增加$\frac{1}{1/4 + \gamma_\rho^2} \ge \frac{1}{1/4 + p^2}$。十个右端点$14.2, 21.1, \dots, 49.8$合起来至少贡献$0.01344$。由@eq:anzf-b-sum和@eq:anzf-b-value，所有零点对应的项之和小于$0.02310$。所以其余零点合起来贡献的项之和小于$0.00966$。

*第2步：直线下方的14以内的零点。* 在$s = \frac12 + it$处有$s (s - 1) = -(\frac14 + t^2)$，而@eq:anzf-xi给出
$$ \xi\big( \tfrac12 + it \big) = -\tfrac12 \big( \tfrac14 + t^2 \big) \, \pi^{-1/4} \, \big| \Gamma\big( \tfrac14 + \tfrac{it}{2} \big) \big| \, Z(t) . $$ {#eq:anzf-xi-hardy}
所以$\xi(\frac12 + 14i) > 0$，因为$Z(14) < 0$。又$\xi(\frac12) > 0$，因为$\zeta(\frac12) < 0$。实函数恰好在奇数重零点处变号。所以$0 < t < 14$的零点个数（计入重数）是偶数。如果不是$0$，则至少有两个，连同它们的共轭，它们对应的项之和至少为$\frac{2}{1/4 + 14^2} = 0.01019\ldots$。这大于$0.00966$。所以不存在这样的零点。

*第3步：直线以外的零点。* 设$\rho = \beta_\rho + i\gamma_\rho$是满足$|\gamma_\rho| \le 14$的这样一个零点。由@eq:anzf-negative知它不是实数。所以由@prop:anzf-zeros，有四个不同的零点$\beta_\rho \pm i\gamma_\rho$和$1 - \beta_\rho \pm i\gamma_\rho$。它们对应的项之和为
$$ \frac{2\beta_\rho}{\beta_\rho^2 + \gamma_\rho^2} + \frac{2 (1 - \beta_\rho)}{(1 - \beta_\rho)^2 + \gamma_\rho^2} \ge \frac{2\beta_\rho + 2 (1 - \beta_\rho)}{1 + \gamma_\rho^2} \ge \frac{2}{197} = 0.01015\ldots $$
这大于$0.00966$，所以没有。
:::

第一个零点在$14.1347\ldots$。这个证明没有用零点表，只用了$\zeta$的十一个值，它们的误差都已证明。第7.3节用辐角原理数出任意高度以内的零点个数。

::: check chk:anzf-values
1. 假设我们只知道$\zeta$在$14.13$附近有一个零点。关于直线以外的零点，第3步会给出$|\gamma_\rho|$的什么上界？
2. 为何必须使项 $\operatorname{Re} \frac1\rho$为正数才能完成此证明？
3. $\zeta(\sigma)$在$(1, \infty)$、$(0, 1)$和$(-2, 0)$上的符号是什么？
:::
