---
title: 本章小结
---

- 对于互不相同的代数数$\alpha_i$，数$e^{\alpha_i}$在$\overline{\mathbb{Q}}$上线性无关（@thm:dlwt-linear）。对于在$\mathbb{Q}$上线性无关的代数数$\alpha_i$，它们代数无关（@thm:dlwt-independence）。这两种形式等价（@prop:dlwt-equivalent）。
- 指数形式和构成的环没有零因子（@lem:dlwt-no-zero-divisors），它借助$\mathbb{C}$上的一个顺序，且该顺序与加法相容（@lem:dlwt-order）。
- 对各共轭取乘积两次，便可把一个关系式变成完备的关系式，其整数系数在各共轭指数上相等（@prop:dlwt-reduction）。
- 埃尔米特积分给出很小的数$J_i$（@lem:dlwt-small）。在某个关系下，它们的乘积是一个能被$((p-1)!)^n$整除的整数，而且当素数$p$很大时它不为零（@prop:dlwt-product）。
- 代数数据的指数和是代数的，仅当除$0$外没有别的指数（@prop:dlwt-decide）。所以$\exp$、$\sin$、$\cos$、$\tan$和$\log$在代数点处的值都是超越数，例外为$0$和$1$（@cor:dlwt-functions）。
- 这里陈述的西格尔-希德洛夫斯基定理对$E$-函数起同样的作用（@thm:dlwt-siegel-shidlovskii）。
- 沙努埃尔猜想（@rem:dlwt-schanuel）蕴含该定理。它将给出$e$与$\pi$的代数无关性（@prop:dlwt-conditional）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $[\alpha]$ | 以$\alpha$为指数的形式指数 | @sec:dlwt-ring |
| $\mathcal{E}$ | $\sum\beta_i[\alpha_i]$的形式和的环 | @sec:dlwt-ring |
| $\operatorname{ev}$ | 形式$A$的值$\operatorname{ev}(A) = \sum\beta_ie^{\alpha_i}$ | @sec:dlwt-ring |
| $z \prec w$ | $\mathbb{C}$上的顺序：先按实部排，再按虚部排 | @sec:dlwt-ring |
| $A^\sigma$、$B_\rho$ | 作用于$A$的系数的自同构，作用于$B$的指数的自同构 | @sec:dlwt-reduction |
| $f_i$、$F_i$ | $\alpha_i$的辅助多项式及其导数之和 | @sec:dlwt-integrals |
| $I_i(t)$、$J_i$ | $f_i$的埃尔米特积分，以及$\sum_k\beta_kI_i(\alpha_k)$ | @sec:dlwt-integrals |
| $D_i$、$D$ | $l\alpha_i - l\alpha_k$对$k \neq i$取乘积，以及所有$D_i$的乘积 | @sec:dlwt-integrals |
