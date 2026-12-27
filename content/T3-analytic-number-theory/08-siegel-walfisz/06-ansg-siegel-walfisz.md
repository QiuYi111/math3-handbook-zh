---
title: 西格尔与瓦尔菲茨定理
---

## 更好的界带来了什么

设$\log x = 10^4$和$q = \log^4 x = 10^{16}$，并假设模$q$存在零点$\beta_1$。它的项是份额的$e^{-(1 - \beta_1) \log x}$倍。我们忽略关于$q$的所有常数和对数。当$1 - \beta_1 = q^{-1/2}$时，指数为$-0.0001$，坏项和份额一样大。当$1 - \beta_1 = q^{-1/16}$时，指数为$-1000$。

由西格尔定理，我们可以在$A$给定之后再选指数$\varepsilon$。对$q = (\log x)^A$和$\varepsilon = \frac{1}{4A}$，坏项约为$e^{-(\log x)^{3/4}}$，比我们已有的误差项还小。

## 定理

::: theorem thm:ansg-siegel-walfisz (西格尔与瓦尔菲茨)
设$\kappa$为@eq:ansg-kappa中的常数，并设$A > 0$。对所有$x \ge 3$，只要$1 \le q \le (\log x)^A$且$\gcd(a, q) = 1$，
$$ \psi(x; q, a) = \frac{x}{\varphi(q)} + O_A\big( x e^{-\kappa \sqrt{\log x}} \big) . $$ {#eq:ansg-siegel-walfisz}
$\theta(x; q, a)$也成立，并且
$$ \pi(x; q, a) = \frac{\operatorname{li}(x)}{\varphi(q)} + O_A\big( x e^{-\kappa \sqrt{\log x}} \big) . $$ {#eq:ansg-siegel-walfisz-pi}
误差项中的常数只依赖于$A$。对$A \ge 1$，这个证明无法计算这些常数。
:::

::: proof
*$x$足够大时即可。* 存在$x_0(A)$，使得对所有$x \ge x_0(A)$，$(\log x)^A \le e^{\sqrt{\log x}}$成立。对$3 \le x < x_0(A)$，@eq:ansg-siegel-walfisz两边都有界，取一个足够大的常数即可。令$x \ge x_0(A)$。于是我们可以使用@thm:ansg-exceptional。

*没有例外零点时*，结论是@eq:ansg-no-exception，而且常数甚至不依赖于$A$。

*存在例外零点$\beta_1$时*，我们必须估计@eq:ansg-exceptional的第二项。由于$\beta_1 > \frac12$，它至多为$2 x^{\beta_1}$。由@cor:ansg-zero，取$\varepsilon = \frac{1}{4A}$，存在$C = C(\varepsilon) > 0$，使得
$$ (1 - \beta_1) \log x \ge C q^{-\varepsilon} \log x \ge C (\log x)^{3/4} . $$
设$u = (\log x)^{1/4}$。$\kappa u^2 - C u^3$作为$u > 0$的函数在$u = \frac{2\kappa}{3C}$处取最大值，最大值为$\frac{4 \kappa^3}{27 C^2}$。所以
$$ 2 x^{\beta_1} \le 2 x e^{-C (\log x)^{3/4}} \le 2 \exp\Big( \frac{4 \kappa^3}{27 C^2} \Big) \, x e^{-\kappa \sqrt{\log x}} . $$ {#eq:ansg-bad-term-small}

*函数$\theta$和$\pi$。* 差$\psi(x; q, a) - \theta(x; q, a)$至多是$\log p$对幂$p^k \le x$（其中$k \ge 2$）之和。这是$O(\sqrt x \log x)$。对$\pi$，我们使用分部求和，但有一个困难：当$t$较小时，模$q$可能大于$(\log t)^A$，因此第一部分不适用。对$t \ge \sqrt x$，用$A + 1$代替$A$后它适用，而更小的$t$只多出$O(\sqrt x)$。@exr:ansg-pi-form要求给出细节。
:::

这就是**西格尔-瓦尔菲茨定理**。先固定$A$，然后$x$增大：该定理对$q = e^{\sqrt{\log x}}$没有任何说明。常数$\kappa$对所有$A$都相同，而且可以计算出来。所有未知的东西都在$O_A$的常数里，因为证明没有说明$C$在@eq:ansg-bad-term-small中有多小。

*有效部分。* 对$A < 1$，可以用@prop:anzr-effective代替@cor:ansg-zero。那么$(1 - \beta_1) \log x$至少是$\frac{(\log x)^{1 - A/2}}{(\log \log x)^3}$的常数倍，而对所有大的$x$，这都大于$\kappa \sqrt{\log x}$。所以对$A < 1$，所有常数都可以计算。对$1 \le A < 2$，同样的论证给出一个误差更大的有效定理，例如对固定的$\delta < 1 - \frac A2$，误差为$x \exp( -(\log x)^\delta )$。

## 等差数列中的莫比乌斯函数

::: corollary cor:ansg-mobius (具有特征的莫比乌斯函数)
设$A > 0$。对所有$x \ge 3$、所有$q \le (\log x)^A$以及每一个模$q$的特征$\chi$（包括主特征），
$$ \sum_{n \le x} \mu(n) \chi(n) = O_A\big( x e^{-\kappa \sqrt{\log x}} \big) . $$ {#eq:ansg-mobius}
对$\gcd(a, q) = 1$，满足$n \equiv a \pmod q$的$n \le x$上的$\mu(n)$之和有相同的界。对$A \ge 1$，这个证明无法计算常数。
:::

*思路。* 第二个结论由正交性从第一个结论推出。设$\chi \neq \chi_0$，$L = \log x$，$T = e^{\sqrt L}$。佩龙公式给出$\frac{x^s}{s \, L(s, \chi)}$的积分，我们把它移到$\sigma_1 = 1 - \frac{c}{2 \log(q(T + 2))}$。在新的边上，只要$s$不靠近例外零点$\beta_1$，@prop:anzr-bounds-l就用$O(\sqrt L)$界定$\frac{1}{L(s, \chi)}$。这里西格尔定理再次起作用：对大的$x$，它表明$1 - \beta_1 \ge C L^{-1/4}$，而$1 - \sigma_1$只有$L^{-1/2}$那么大。所以$\beta_1$远在新直线左边，不需要越过极点。对$\chi_0$和$q = 1$，使用第7章中关于$M(x)$的界。细节见@exr:ansg-mobius。

::: check chk:ansg-siegel-walfisz
1. @thm:ansg-siegel-walfisz对$q = 1$说明了什么？这时它的常数是有效的吗？
2. 如果对$A = 3$使用@prop:anzr-effective，证明会在哪里失效？
3. 设$q \le (\log x)^A$。当$x$较大时，为什么@eq:ansg-siegel-walfisz中的误差小于份额$\frac{x}{\varphi(q)}$的任何一个固定分数？
:::
