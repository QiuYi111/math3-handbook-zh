---
title: 一个关系及其所有共轭关系
---

$1 - \sqrt2\,e$能等于零吗？若能，则$e = 1/\sqrt2$，于是可以算出$e = 2.718\ldots$，发现它不为零。我们寻找一种不需要估计$e$大小的论证。乘以共轭系数所对应的数：
$$ (1 - \sqrt2\,e)(1 + \sqrt2\,e) = 1 - 2e^2 . $$ {#eq:dlwt-first-product}
如果第一个因子为零，则$1 - 2e^2 = 0$。这是$e$的一个整系数关系，而@thm:dliu-e排除了它。另一个因子不必为零。它之所以存在，是为了使系数成为有理数。

这两个数为$1 - \sqrt2\,e = -2.8442\ldots$和$1 - 2e^2 = -13.7781\ldots$。同样地，对所有不全为零的代数数$\beta_0, \dots, \beta_m$，有$\beta_0 + \beta_1e + \dots + \beta_me^m \neq 0$：将系数乘以其共轭。所以$e$在$\overline{\mathbb{Q}}$上也是超越的。指数也能是代数数吗，像在$1 + e^{\sqrt2} - 3e^{\sqrt3}$中那样？

## 定理的两种形式

::: theorem thm:dlwt-linear (林德曼-魏尔斯特拉斯定理，线性形式) {lean="none: the pinned Mathlib has only LindemannWeierstrass.exp_polynomial_approx; later versions have linearIndependent_exp"}
设$\alpha_1, \dots, \alpha_n$为互不相同的代数数，设$\beta_1, \dots, \beta_n$为不是全部为零的代数数。则
$$ \beta_1e^{\alpha_1} + \dots + \beta_ne^{\alpha_n} \neq 0 . $$
:::

换句话说，数 $e^\alpha$ 与 $\alpha \in \overline{\mathbb{Q}}$ 在 $\overline{\mathbb{Q}}$ 上线性无关。**林德曼-魏尔斯特拉斯定理** 就是这个命题，或者以下这个命题。

::: theorem thm:dlwt-independence (林德曼-魏尔斯特拉斯定理（独立形式）) {lean="none: not in the pinned Mathlib; later versions have algebraicIndependent_exp"}
设$\alpha_1, \dots, \alpha_n$是在$\mathbb{Q}$上线性无关的代数数。则$e^{\alpha_1}, \dots, e^{\alpha_n}$在$\mathbb{Q}$上代数无关。
:::

第二种形式最好地展现了新内容。例如，$1$和$\sqrt2$在$\mathbb{Q}$上线性无关，因此$e$与$e^{\sqrt2}$之间不存在多项式关系。这个条件是必要的：由$\alpha_3 = 2\alpha_1 - \alpha_2$可得$e^{\alpha_3}e^{\alpha_2} = (e^{\alpha_1})^2$。

取$\alpha_1 = 0$和$\alpha_2 = \alpha \neq 0$，第一种形式说明$e^\alpha$是超越数。这就是A5未加证明而陈述的结论（@prop:aclo-hermite-lindemann）。取$\alpha = i\pi$，它再次给出@thm:dliu-pi。

::: proposition prop:dlwt-equivalent (两种形式是等价的) {lean="none: a step of the proof on paper"}
@thm:dlwt-linear与@thm:dlwt-independence中任一个都蕴含另一个。线性形式还说明：第二种形式中的数$e^{\alpha_i}$在$\overline{\mathbb{Q}}$上代数无关。
:::

第一个方向需要对指数做一个观察。对于第二个方向，我们把指数用一组基表示，并取公分母。

::: proof
*从线性到独立。* 设$\alpha_1, \dots, \alpha_n$是代数数，且在$\mathbb{Q}$上线性无关；设$P \neq 0$是$\overline{\mathbb{Q}}$系数下关于$x_1, \dots, x_n$的多项式。写成$P = \sum_kp_kx^k$，其中$k = (k_1, \dots, k_n)$取遍有限个指数向量，且$p_k \neq 0$。则
$$ P(e^{\alpha_1}, \dots, e^{\alpha_n}) = \sum_kp_ke^{k_1\alpha_1 + \dots + k_n\alpha_n} . $$ {#eq:dlwt-monomials}
不同的向量$k$和$k'$给出不同的指数。事实上，由$\sum_ik_i\alpha_i = \sum_ik'_i\alpha_i$得$\sum_i(k_i - k'_i)\alpha_i = 0$，系数是整数，所以$k = k'$。因此@eq:dlwt-monomials是@thm:dlwt-linear那样的和，且不为零。

*从独立到线性。* 假设$\sum_{i=1}^n\beta_ie^{\alpha_i} = 0$，其中$\alpha_i$互不相同。去掉$\beta_i = 0$的项。有一项$\beta_1e^{\alpha_1}$，且$\beta_1 \neq 0$，所以它不是零，因此至少剩两项，且有一个指数不是$0$。因此这些指数张成的$\mathbb{Q}$-向量空间有基$\gamma_1, \dots, \gamma_m$，其中$m \geq 1$。各$\alpha_i$在线性组合中的坐标 \(c_{ij}\) 是有理数。取公分母$d$，令$\delta_j = \gamma_j/d$。则$\alpha_i = \sum_{j=1}^mk_{ij}\delta_j$，其中$k_{ij} \in \mathbb{Z}$。数$\delta_j$是代数数，且在$\mathbb{Q}$上线性无关。由@thm:dlwt-independence，数$y_j = e^{\delta_j}$在$\mathbb{Q}$上代数无关。取整数$M$，使$k_{ij} + M \geq 0$对所有$i$和$j$成立。把该关系乘以$(y_1 \cdots y_m)^M$：
$$ P(y_1, \dots, y_m) = 0 \quad\text{for}\quad P = \sum_{i=1}^n\beta_ix_1^{k_{i1}+M} \cdots x_m^{k_{im}+M} . $$
$\alpha_i$各不相同，因此单项式也各不相同且$P \neq 0$。

$P$的系数是代数数，不是有理数。设$L$是$\mathbb{C}$中包含这些系数、且在$\mathbb{Q}$上为伽罗瓦扩张的数域，其伽罗瓦群为$G$。设$P^\sigma$是通过对$P$的系数作用$\sigma \in G$得到的。若对系数作用$G$的元素，乘积$R = \prod_{\sigma \in G}P^\sigma$不变，所以它们是有理数（@thm:ftgt-galois-equiv）。它不为零，因为域上的多项式环没有零因子。但$R(y_1, \dots, y_m) = 0$，因为$P$是其中的一个因子。这与$y_j$的线性无关性矛盾。
:::

最后一段是多项式上的@eq:dlwt-first-product技巧。我们还要再用两次。只需证明线性形式，这需要接下来四节。

## 证明的思路

1. 把该关系换成系数为整数、指数成完整共轭组、且每组共轭上系数相等的关系（@sec:dlwt-ring和@sec:dlwt-reduction）。
2. 对每个指数$\alpha_i$，取辅助函数$f_i$，用埃尔米特积分构造数$J_i$。该关系把$J_i$变成导数取值的和（@sec:dlwt-integrals）。
3. 乘积$N = J_1 \cdots J_n$是整数。它能被$((p-1)!)^n$整除，且不为零（@sec:dlwt-proof）。
4. 积分得到$\lvert N\rvert \leq c^p$加上一个常数$c$。对于一个大的素数$p$，这小于$((p-1)!)^n$，矛盾。

这个证明参考 Baker [@baker1975b，第1章]。Lindemann 于 1882 年陈述该定理 [@lindemann1882]，Weierstrass 于 1885 年给出第一个完整证明 [@weierstrass1885b]。

::: example ex:dlwt-degree-sine (一个度和一个弧度)
$\sin 1^\circ$是超越数吗？1 度等于$\frac{\pi}{180}$弧度。数$\zeta = e^{i\pi/180}$满足$\zeta^{360} = 1$，所以它是代数数中的一种，$\sin1^\circ = \frac{\zeta - \zeta^{-1}}{2i} = 0.01745\ldots$也是。这里的指数$i\pi/180$不是代数数，定理没有说明任何情况。但$2i\sin1 = e^i - e^{-i}$中的指数是代数数，其中角度以弧度为单位。如果$s = \sin 1$是代数数，那么$e^i - e^{-i} - 2is\,e^0 = 0$就是一个关系式，其中$i$、$-i$、$0$是不同的指数。因此$\sin 1 = 0.84147\ldots$是超越数。
:::

::: check chk:dlwt-opening
1. 将$1 - \zeta e$在三个单位立方根$\zeta$上相乘并展开。
2. $e^{\sqrt2}$和$e^{\sqrt8}$代数无关吗？这些指数有什么问题？
3. 在证明的后半部分，设$n = 2$，$\alpha_1 = \frac12$，$\alpha_2 = -\frac13$。给出$\delta_1$、量$k_{i1}$，以及最小的$M$。
:::
