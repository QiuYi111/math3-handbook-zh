---
title: 积分
---

在第三章中，指数是$0, 1, \dots, m$。一个多项式$f$就够了，且它在$0$处的零点阶数比其他零点小。现在指数是代数数。如果只取一组共轭中的一个指数，就失去了对称性。所以我们为每个指数取一个多项式，再把结果相乘。

在本节及下一节中，我们固定以下数据。设
$$ C = \beta_1[\alpha_1] + \dots + \beta_n[\alpha_n] $$ {#eq:dlwt-complete-sum}
设其为完整形式和：有$n \geq 2$个互不相同的指数和非零整数系数$\beta_i$。设$K \subset \mathbb{C}$是$\mathbb{Q}$上包含$\alpha_i$的伽罗瓦数域。由@prop:nfld-fractions，存在整数$l \geq 1$，使得所有$l\alpha_i$都是代数整数。我们固定一个这样的整数，例如取每个$\alpha_i$的分母之积。

::: definition def:dlwt-integrals (数$J_i$)
设 $p$ 为质数。对于 $1 \leq i \leq n$，令
$$ f_i(x) = l^{np}\,\frac{\bigl((x-\alpha_1) \cdots (x-\alpha_n)\bigr)^p}{x - \alpha_i} . $$ {#eq:dlwt-auxiliary}
设 $F_i = f_i + f_i' + f_i'' + \dots$，且设
$$ I_i(t) = \int_0^te^{t-u}f_i(u)\,du, \qquad J_i = \beta_1I_i(\alpha_1) + \dots + \beta_nI_i(\alpha_n) , $$
沿从$0$到$t$的线段的积分。
:::

多项式$f_i$的次数为$np - 1$。它在$\alpha_i$处有$p - 1$阶零点，在所有其他$\alpha_k$处有$p$阶零点，如@fig:dlwt-polynomials所示。所有这些对象都依赖$p$。在证明末尾，我们选取充分大的$p$。

::: figure fig:dlwt-polynomials {fig=t8-dlwt-polynomials width=0.95}
对应指数$\alpha_1 = 0$、$\alpha_2 = \sqrt2$、$\alpha_3 = -\sqrt2$的多项式$f_1$和$f_2$，其中$p = 3$，$l = 1$。零点旁标出的数是其阶数。阶为$2$的零点标出属于该多项式的指数。
:::

## 一个关系式消去指数项

::: lemma lem:dlwt-values (数$J_i$作为值的和) {lean="none: Mathlib has a related statement in LindemannWeierstrass.exp_polynomial_approx"}
对于每一个$i$我们有
$$ J_i = \operatorname{ev}(C)F_i(0) - \sum_{k=1}^n\beta_kF_i(\alpha_k) . $$ {#eq:dlwt-values}
所以如果$\operatorname{ev}(C) = 0$，那么$J_i = -\sum_k\beta_kF_i(\alpha_k)$。
:::

::: proof
Hermite 恒等式（@lem:dliu-hermite-identity）对复系数多项式和复数$t$成立。它给出$I_i(\alpha_k) = e^{\alpha_k}F_i(0) - F_i(\alpha_k)$。乘以$\beta_k$后相加。
:::

数$F_i(0)$可以很大，我们对其一无所知。它乘以零。剩下的是一个代数数，且有一个很大的公因数。

::: lemma lem:dlwt-divisible (阶乘出现在数值中) {lean="none: a step of the proof on paper"}
设$D_i = \prod_{k \neq i}(l\alpha_i - l\alpha_k)$。这是$K$中的代数整数，且不为零。

1. 对$k \neq i$，数$F_i(\alpha_k)$等于$p!$乘以$K$中的一个代数整数。
2. $F_i(\alpha_i) = (p-1)!\,l^pD_i^p + p!\,\theta$，其中$\theta$是$K$中的代数整数。
:::

::: proof
将$f_i$在$\alpha_k$处展开，写成$f_i(\alpha_k + y) = \sum_jc_jy^j$。由@eq:dlwt-auxiliary，这个关于$y$的多项式是$l$乘以$np - 1$个因式的乘积。
$$ l(\alpha_k - \alpha_m + y) = (l\alpha_k - l\alpha_m) + ly . $$
每个一次因式对应一个因子$l$，最后多出一个。所有因式的系数都是代数整数，所以所有$c_j$也都是。如同@lem:dliu-factorials，Taylor 公式给出$f_i^{(j)}(\alpha_k) = j!\,c_j$和$F_i(\alpha_k) = \sum_jj!\,c_j$。

(1) 对$k \neq i$，$f_i$在$\alpha_k$处的零点阶为$p$。所以$c_j = 0$对$j < p$成立，且当$j \geq p$时$p!$整除$j!$。

(2) 在$\alpha_i$处，零点的阶为$p - 1$。所以$c_j = 0$对$j < p - 1$成立。满足$j \geq p$的项给出$p!\,\theta$。$y^{p-1}$的系数是
$$ c_{p-1} = l^{np}\prod_{k \neq i}(\alpha_i - \alpha_k)^p = l^p\prod_{k \neq i}(l\alpha_i - l\alpha_k)^p = l^pD_i^p . $$
指数互不相同，所以 $D_i \neq 0$。
:::

## 积分值很小

积分路径是从$0$到各指数的线段，如@fig:dlwt-paths所示。令$R = \max_k\lvert\alpha_k\rvert$。所有线段都位于圆盘$\lvert z\rvert \leq R$中。由至少有两个指数可知$R > 0$。

::: figure fig:dlwt-paths {fig=t8-dlwt-paths width=0.6}
指数$\pm1 \pm i$、$\sqrt[3]{2}$和$\sqrt[3]{2}$的共轭对应的积分路径。半径为$R = \sqrt2$的圆盘包含全部路径，且其中两点之间的距离至多为$2R$。
:::

::: lemma lem:dlwt-small (上界) {lean="none: an estimate on paper"}
存在只依赖$n$、$l$、$\alpha_i$和$\beta_i$、但不依赖$p$和$i$的常数$c \geq 1$，使得$\lvert J_i\rvert \leq c^p$对每个$i$和每个素数$p$都成立。
:::

::: proof
对$\lvert u\rvert \leq R$，每个因子$u - \alpha_m$的绝对值至多为$2R$。所以在各线段上$\lvert f_i(u)\rvert \leq l^{np}(2R)^{np-1}$。由$S = \sum_k\lvert\beta_k\rvert$，取@lem:dliu-hermite-identity中的界可得$\lvert J_i\rvert \leq S\,Re^R\,l^{np}(2R)^{np-1}$。$l$和$1 + 2R$都至少为$1$。因此当$c = (1 + S\,Re^R)\bigl(l(1 + 2R)\bigr)^n$时，右端至多为$c^p$。
:::

这个界对每个完整和都成立，无论其值是否为零。只有当值为零时，才由代数得到$J_i$的下界。

::: example ex:dlwt-pair (一对数的数值)
取$C = [\sqrt2] + [-\sqrt2]$，其中$\alpha_1 = \sqrt2$，$\alpha_2 = -\sqrt2$，$l = 1$，$p = 2$。则$f_1(x) = (x - \sqrt2)(x + \sqrt2)^2 = x^3 + \sqrt2\,x^2 - 2x - 2\sqrt2$。在$\alpha_1$处有$f_1 = 0$，$f_1' = 8$，$f_1'' = 8\sqrt2$，$f_1''' = 6$。在$\alpha_2$处有$f_1 = f_1' = 0$，$f_1'' = -4\sqrt2$，$f_1''' = 6$。所以$F_1(\sqrt2) = 14 + 8\sqrt2$，$F_1(-\sqrt2) = 6 - 4\sqrt2$。第二个数的两项都能被$2! = 2$整除。第一个数是$1!\,D_1^2 + 2\theta$，其中$D_1 = 2\sqrt2$，即$8 + 2(3 + 4\sqrt2)$。若$e^{\sqrt2} + e^{-\sqrt2}$为$0$，则$J_1$将是$-(20 + 4\sqrt2)$。
:::

数 $20 + 4\sqrt2$不是有理数，因此“非零整数至少为 $1$”不适用于它。共轭数属于 $J_2$。两者的乘积是 $400 - 32 = 368$，是一个整数。

::: check chk:dlwt-integrals
1. 给出$f_i$的次数，以及$n = 3$、$p = 5$的零点阶数。
2. @lem:dlwt-divisible的证明在哪里用到了因子$l^{np}$？
3. 对于@ex:dlwt-pair，从@eq:dlwt-values出发，利用$F_1(0) = 4$计算$J_1$的真值。
:::
