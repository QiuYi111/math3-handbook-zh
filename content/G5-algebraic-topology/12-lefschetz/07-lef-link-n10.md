---
title: 链接：周期点与ζ函数
---

N10 研究猫映射作为动力系统，并通过行列式来计数其周期点。本节将这一计数解读为勒施茨数，并将其转化为一个ζ函数。G5后续内容均不依赖于此。

## 猫映射的周期点 {#sec:lef-link-periodic link=N10}

N10 称$f_A$为双曲环面自同构，当$\det A = \pm 1$成立且$A$的任一特征值的模不等于$1$时，猫映射是@eq:sst-cat-matrix（@def:sst-cat-map）的情况。若某点在$f_A^n = f_{A^n}$下不变，则称该点周期整除$n$。由@thm:lef-torus可知，这样的点共有$|L(f_A^n)|$个，其中
$$ L(f_A^n) = \det(I - A^n) = 1 - \operatorname{tr} A^n + \det A^n = 2 - (\lambda^n + \lambda^{-n}) , $$
其中$\lambda = \frac{3 + \sqrt{5}}{2}$和$\lambda^{-1}$是$A$的特征值。由于对$n \ge 1$有$\lambda^n + \lambda^{-n} > 2$，被$f_A^n$固定的点数为
$$ N_n = \lambda^n + \lambda^{-n} - 2 , $$
即@prop:sst-cat-periodic中的@eq:sst-cat-count。N10 用@lem:sst-lattice-count的格点计数证明了它，即利用@thm:lef-torus的第2部分处理$2 \times 2$矩阵。这里勒施茨数还给出符号：$L(f_A^n) = -N_n$，所以每个周期点的指数为$-1$。

这些数$\lambda^n + \lambda^{-n}$都是整数，是$A^n$的迹。用黄金比$\phi = \frac{1 + \sqrt{5}}{2}$，有$\lambda = \phi^2$。所以$\operatorname{tr} A^n = \phi^{2n} + \phi^{-2n}$是卢卡斯数$\ell_{2n}$，其中$\ell_0 = 2$，$\ell_1 = 1$，$\ell_{m+1} = \ell_m + \ell_{m-1}$。数值$\ell_2, \ell_4, \ldots, \ell_{10}$为$3, 7, 18, 47, 123$，由$N_n = \ell_{2n} - 2$得到$1, 5, 16, 45, 121$。这些计数按$\lambda^n$增长，所以$\frac{1}{n} \log N_n \to \log \lambda = 2 \log \phi$（@fig:lef-counts）。

::: figure fig:lef-counts {fig=g5-lef-counts width=0.8}
猫映射的计数$N_n = |\det(I - A^n)|$，取$n = 1, \ldots, 20$，用对数刻度画出。这些点靠近曲线$\lambda^n$，其斜率为$\log \lambda$，其中$\lambda = \phi^2$，并且$N_{20} = \ell_{40} - 2 = 228826125$。
:::

## zeta 函数 {#sec:lef-link-zeta link=N10}

阿廷（Artin）和马祖尔（Mazur）把映射的计数汇集为一个函数[@artin1965]，即@def:symb-zeta的ζ函数$\zeta_f(t) = \exp \big( \sum_{n \ge 1} N_n t^n / n \big)$。对猫映射，$\sum_n \lambda^n t^n / n = - \log(1 - \lambda t)$，所以
$$ \zeta_{f_A}(t) = \frac{(1 - t)^2}{(1 - \lambda t)(1 - \lambda^{-1} t)} = \frac{(1 - t)^2}{1 - 3 t + t^2} . $$
它是一个有理函数，就像有限型移位的ζ函数一样，在@thm:symb-zeta中。

勒施茨数解释了这种有理性。对有限CW复形的任意映射$f$，令$\zeta^L_f(t) = \exp \big( \sum_n L(f^n) t^n / n \big)$。设$f_{*k}$是$H_k(X; \mathbb{Q})$上的映射。那么$L(f^n) = \sum_k (-1)^k \operatorname{tr} f_{*k}^n$，且对方阵$B$有$\sum_n \operatorname{tr}(B^n) t^n / n = - \log \det(I - t B)$。所以
$$ \zeta^L_f(t) = \prod_k \det(I - t f_{*k})^{(-1)^{k+1}} , $$
它总是有理函数。对猫映射，$L(f^n) = - N_n$，且$\zeta^L_{f_A} = 1 / \zeta_{f_A}$，即$\det(I - t A) / (1 - t)^2$。Smale 曾问：每个 Axiom A 微分同胚的ζ函数是否有理[@smale1967]，Manning 证明了是有理的[@manning1971]。在那里周期点可以有正负两种符号，证明需要比勒施茨数更多的东西。
