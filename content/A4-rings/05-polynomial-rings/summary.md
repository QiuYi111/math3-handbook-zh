---
title: 本章小结
---

- 多项式环$R[x]$在交换环$R$上，是有限系数序列构成的环，其乘法为卷积（@def:pring-polynomial-ring）。在整环$\deg fg = \deg f + \deg g$上，$R[x]$也是整环，其单位是$R$的单位（@prop:pring-degree，@prop:pring-units）。从$R[x]$出发的同态由其在$R$和$x$上的取值所决定（@prop:pring-universal）。
- 带余除法在每一个交换环上成立，当且仅当除数是首一多项式（@thm:pring-division）。多项式$f$除以$x - a$的余式是$f(a)$。在整域上，一个非零多项式若次数为$n$，则至多有$n$个根（@thm:pring-roots），但$x^2 - 1$在$\mathbb{Z}/8$中有四个根。在$\mathbb{F}_p$上，$x^p - x$是所有$x - a$的乘积。
- $R[x, y] = R[x][y]$，以及$R[x_1, \dots, x_n]$是以相同方式构建的。在$F[x, y]$中，理想$(x, y)$不是主理想，而在$\mathbb{Z}[x]$中，理想$(2, x)$也不是主理想。
- 在分式域为$K$的唯一分解整环$R$上，$f$的含量是其系数的最大公因数，而$f$在含量为单位时称为本原多项式（@def:pring-content，@def:pring-primitive）。$R[x]$中每个非零元素$f$都等于它的含量乘以一个本原多项式；$K[x]$中每个非零元素$h$都等于$K$中某个元素乘以一个本原多项式，并且在不计$R$中单位的前提下该分解唯一。
- 高斯引理：本原多项式的乘积是本原多项式（@thm:pring-gauss-lemma）。证明先模一个素数$p$约化，此时$(R/(p))[x]$是整环。因此$\operatorname{cont}(fg) \sim \operatorname{cont}(f) \operatorname{cont}(g)$，且本原多项式在$R$上不可约当且仅当它在$K$上不可约（@prop:pring-irreducible-over-fraction-field）。
- 若$R$是UFD，则$R[x]$（@thm:pring-ufd）也是UFD。其不可约元素是$R$中的不可约常数和$K$上不可约的本原多项式。因此$\mathbb{Z}[x]$、$\mathbb{Z}[x_1, \dots, x_n]$和$F[x_1, \dots, x_n]$是UFD，而$\mathbb{Z}[x]$和$F[x, y]$是UFD，但不是PID（@cor:pring-z-ufd）。
- $f \in R[x]$的最简形式根$a/b$满足$a \mid a_0$和$b \mid a_n$；首一多项式$f$属于$K$，其根属于$R$（@cor:pring-rational-roots）。在$\mathbb{Z}$上，由此可以对所有有理根做有限次搜索（@alg:pring-rational-roots）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $R[x]$ | 系数取自交换环$R$的$x$中的多项式 | @sec:pring-polynomials |
| $\deg(f)$ | 非零多项式$f$的次数 | @sec:pring-polynomials |
| $\overline{f}$ | $f$对素数逐系数模约化 | @sec:pring-polynomials |
| $R[x, y]$, $R[x_1, \dots, x_n]$ | 系数取自$R$的多元多项式 | @sec:pring-several |
| $\operatorname{cont}(f)$ | $f$的含量，即其系数的最大公因数 | @sec:pring-content |
