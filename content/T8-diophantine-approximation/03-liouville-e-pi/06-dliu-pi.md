---
title: $\pi$是超越数
---

对$\pi$，我们没有一串幂。只有一个方程$e^{i\pi} = -1$。如果$\pi$是代数数，那么$i\pi$也是代数数。林德曼看到了如何利用这一点。把所有$\alpha$（即$i\pi$的共轭）对应的因子$1 + e^{\alpha}$相乘。$i\pi$对应的因子是$0$，所以乘积是$0$。然后展开这个乘积。埃尔米特积分随后也适用于新的指数，只是这些指数是代数数，而不是整数。

::: theorem thm:dliu-pi (林德曼定理) {lean="none: not in the pinned Mathlib, which has irrational_pi; later versions have Real.transcendental_pi"}
数$\pi$是超越数。
:::

$\pi$是超越数，这个定理叫**林德曼定理**。证明的思路：

1. 代数数$i\pi$满足一个关系式$A + e^{\beta_1} + \dots + e^{\beta_n} = 0$，其中$A \geq 1$是整数，$\beta_j$非零。辅助函数在所有$\beta_j$处有零点，阶数为$p$；在$0$处有零点，阶数为$p - 1$。
2. 积分$I(\beta_j)$的和除以$(p-1)!$后很小。
3. 同一个数也是整数，因为求和遍历了所有$\beta_j$。素数$p$不能整除这个数。
4. 一个非零整数的绝对值至少为$1$。

::: proof
假设$\pi$是代数数。代数数构成一个域，包含$i$，所以$i\pi$是代数数。设$\alpha_1 = i\pi, \alpha_2, \dots, \alpha_d$是其关于$\mathbb{Q}$的最小多项式的根。

*关系式。*$\prod_k(1 + e^{\alpha_k})$的一个因式是$1 + e^{i\pi} = 0$。展开乘积。对$\{1, \dots, d\}$的每个子集$S$，我们得到一项$e^{\sigma_S}$，其中$\sigma_S = \sum_{k \in S}\alpha_k$，所以
$$ \sum_Se^{\sigma_S} = 0 \qquad (2^d \text{ terms}) . $$
有些和$\sigma_S$等于$0$。设这样的和有$A$个。空集给出$\sigma_{\varnothing} = 0$，所以$A \geq 1$。设$\beta_1, \dots, \beta_n$为其余的和，每个和出现几次就写几次，且$n = 2^d - A$。那么
$$ A + e^{\beta_1} + \dots + e^{\beta_n} = 0 . $$ {#eq:dliu-pi-relation}
特别地，$n \geq 1$，因为$A \neq 0$。

一个整系数多项式。$\prod_S(x - \sigma_S)$的系数是$\alpha_1, \dots, \alpha_d$的多项式，系数都是整数。$\alpha_k$的一个置换会置换这些子集，所以这些多项式是对称的。由@cor:splf-symmetric-roots可知，它们的系数是有理数。乘积是$x^A\prod_j(x - \beta_j)$，所以$g(x) = \prod_j(x - \beta_j)$的系数也是有理数。选取整数$l \geq 1$，使$h = lg$的系数都是整数。$h$的首项系数是$l$，并且$h(0) = l(-1)^n\beta_1 \cdots \beta_n \neq 0$。

数$\beta_j$不一定是代数整数，但$l\beta_j$是代数整数。它们是以下多项式的根：
$$ \prod_{j=1}^{n}(x - l\beta_j) = l^{n-1}h(x/l) , $$
这是一个首一且具有整数系数的多项式。因此，根据@thm:splf-symmetric-fundamental，对于每个$i \geq 0$，和$\sum_j(l\beta_j)^i$都是整数。

辅助函数。对素数$p$，令
$$ f(x) = l^{np-1}x^{p-1}h(x)^p . $$ {#eq:dliu-pi-function}
次数是$np + p - 1$。取@lem:dliu-hermite-identity中的$F$和$I$。由@eq:dliu-pi-relation，
$$ J = \sum_{j=1}^{n}I(\beta_j) = F(0)\sum_{j=1}^{n}e^{\beta_j} - \sum_{j=1}^{n}F(\beta_j) = -AF(0) - \sum_{j=1}^{n}F(\beta_j) . $$ {#eq:dliu-pi-sum}

关于$\beta_j$的和能被$p!$整除。因为$f$在$\beta_j$处至少有$p$阶零点，所以在$F(\beta_j)$中只有满足$i \geq p$的导数$f^{(i)}$有贡献。这样的导数形如$i!\,l^{np-1}g_i(x)$，其中$g_i \in \mathbb{Z}[x]$，因为$f^{(i)}/i!$的系数是整数乘二项式系数。$g_i$的次数至多为$np + p - 1 - i \leq np - 1$。所以$l^{np-1}g_i(\beta_j)$是数$l^{np-1-r}(l\beta_j)^r$的线性组合，其中$r \leq np - 1$，系数为整数，且不依赖$j$。关于$j$的和是整数。因此$\sum_jF(\beta_j)$是$p!$的整数倍。

而在$0$处的值不是整数。$f$中$x$的最低次幂是$x^{p-1}$，其系数为$l^{np-1}h(0)^p$。所以$F(0)$是整数，且
$$ \frac{F(0)}{(p-1)!} \equiv l^{np-1}h(0)^p \pmod p . $$
选择大于$A$、$l$和$\lvert h(0)\rvert$的$p$。那么$J/(p-1)!$是一个整数，且
$$ \frac{J}{(p-1)!} \equiv -A\,l^{np-1}h(0)^p \not\equiv 0 \pmod p . $$
所以 $\lvert J\rvert \geq (p-1)!$。

$J$很小。设$B$是最大的$\lvert\beta_j\rvert$，设$M$是$\lvert h\rvert$在圆盘$\lvert x\rvert \leq B$上的最大值。这个圆盘包含从$0$到$\beta_j$的线段。由@lem:dliu-hermite-identity中的界可得
$$ \lvert J\rvert \leq nBe^B \cdot l^{np-1}B^{p-1}M^p \leq C^p $$
其中常数$C$依赖于$n$、$l$、$B$和$M$，但不依赖于$p$。对于大素数$p$，有$C^p < (p-1)!$，矛盾。
:::

新的要点是：单个$F(\beta_j)$不必是整数。但它们的和是整数，因为它是对称的。

::: example ex:dliu-root-ten ($\pi$等于十的平方根吗？)
数 $\sqrt{10} = 3.162\ldots$ 接近 $\pi$。我们来验证假设 $\pi = \sqrt{10}$ 的证明。$i\sqrt{10}$ 的共轭是 $\pm i\sqrt{10}$，因此 $d = 2$。四个和分别为 $0$、$i\sqrt{10}$、$-i\sqrt{10}$ 和 $0$。其中两个是 $0$，所以 $A = 2$ 和 $n = 2$。
$$ h(x) = g(x) = x^2 + 10, \qquad l = 1, \qquad f(x) = x^{p-1}(x^2+10)^p . $$
这个假设会推出$2 + 2\cos\sqrt{10} = 0$。当$p = 3$时，整数$-\bigl(2F(0) + F(i\sqrt{10}) + F(-i\sqrt{10})\bigr)/2!$等于$1360$。它模$3$余$1$，正如关于$-2 \cdot 10^3$的同余式所说。证明取$p > 10$，然后取一个大的$p$。$2 + 2\cos\sqrt{10}$的真值是$0.00042\ldots$
:::

## 圆与正方形

::: corollary cor:dliu-circle (圆不能化为正方形) {lean="none: rests on Lindemann's theorem"}
给定一个半径为$1$的圆。用直尺和圆规作不出与它面积相等的正方形。
:::

::: proof
圆的面积是$\pi$，所以正方形的边长是$\sqrt\pi$，如@fig:dliu-circle所示。假设这个长度可以作出。那么$\sqrt\pi$是可构造数（@def:rcc-constructible-number），$\pi = \sqrt\pi \cdot \sqrt\pi$也是可构造数（@prop:rcc-field）。由@thm:rcc-wantzel，可构造数是代数数。但$\pi$是超越数。
:::

::: figure fig:dliu-circle {fig=t8-dliu-circle width=0.55}
一个半径为$1$的圆和一个面积相同的正方形。正方形的边长为$\sqrt\pi = 1.772\ldots$，且无法通过直尺和圆规作出。
:::

A5证明了其他不可能的作图问题，用的是域的次数。对于化圆为方，它不得不不加证明地陈述关于$\pi$的定理；这个缺口现在已经补上。

两个证明有相同的框架。第4章用它处理任意代数数$\gamma_j$和$\alpha_j$之间的关系$\sum\gamma_je^{\alpha_j} = 0$。那里的林德曼-魏尔斯特拉斯定理包含了本章的两个定理（@prop:aclo-hermite-lindemann陈述了它的一部分）。

::: check chk:dliu-pi
1. 为什么是$A \geq 1$，又为何证明需要$A \neq 0$？
2. 如果仅用$\beta_1 = i\pi$代替所有$\beta_j$，哪一步会出错？
3. $\sqrt\pi$是超越数吗？$\pi^2 + \pi$是吗？
:::
