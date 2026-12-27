---
title: 形式级数何时是函数
---

到目前为止，$x$只是一个符号，本章的任何定理都不需要它的取值。许多生成函数同时也是实变量的函数，这时微积分能提供更多信息：已知函数的公式（见N1第15章）以及系数的估计。本节是通向N1第15章的链接。本书其余部分不依赖本节。

## 具有收敛半径的形式级数 {#sec:gf-convergence-link link=N1}

设$A(x) = \sum a_n x^n$是一个收敛半径$R$为正的形式幂级数（@def:radius-of-convergence）。那么该幂级数在$\lvert x \rvert < R$上定义一个函数$f_A(x) = \sum a_n x^n$。N1第15章的三条结果说明，本章的形式运算与这些函数上的运算一致：

- 如果$A$和$B$的收敛半径为正，那么形式乘积$AB$的收敛半径也为正，并且在0附近有$f_{AB} = f_A f_B$，这是幂级数乘积的结论（@prop:ps-product）；求和情形相同；
- 形式导数$A'$的收敛半径相同，并且有$f_{A'} = (f_A)'$（@thm:power-series-differentiable）；
- 在0附近定义同一函数的两个级数，其系数相同（@cor:ps-uniqueness）。

因此，0附近的函数恒等式会给出形式级数之间的恒等式；反之，当恒等式中的所有级数收敛半径都为正时也成立。例如，由指数函数的级数（@ex:ps-exp-sin-cos）可知，对所有$x$有$f_E(x) = e^x$，而@prop:gf-exp-add就成为规则$e^{ax} e^{bx} = e^{(a+b)x}$。对$\lvert x \rvert < 1/\lvert c \rvert$，形式级数$\frac{1}{1 - cx}$是等比级数之和。

## 收敛半径反映增长速度 {#sec:gf-radius-growth link=N1}

由比值判别法（@prop:ps-ratio-radius），如果$\lvert a_{n+1}/a_n \rvert$趋于极限$L > 0$，那么$R = 1/L$。所以收敛半径衡量系数增长的速度。

- 对斐波那契数列，$F_{n+1}/F_n$趋于$\phi$，所以级数@eq:gf-fibonacci的收敛半径为$1/\phi = \phi - 1 \approx 0.618$。这正是$1 - x - x^2$最接近0的根，函数$\frac{x}{1 - x - x^2}$在该处无定义。N1在@ex:ps-fibonacci中讨论了该级数。
- 对卡塔兰数，由@eq:gf-catalan-ratio知$C_{n+1}/C_n = \frac{4n + 2}{n + 2}$趋于4，因此$R = \frac14$。
- 对分拆数，由于$p(n) \ge 1$，@eq:gf-euler-product的收敛半径至多为1。@exr:gf-partition-radius表明它恰好等于1：对每个$c > 1$，$p(n)$的增长比$c^n$慢。
- 对阶乘，普通级数$\sum n! \, x^n$的收敛半径为0。它不定义任何函数，但第6节的形式方法仍对它适用。错排的指数级数$\frac{E(-x)}{1 - x}$的收敛半径为1，它就是函数$\frac{e^{-x}}{1 - x}$。其系数$D_n/n!$趋于$e^{-1}$，如第5章所证（@prop:ie-derangement-limit）。

## 卡塔兰级数作为函数 {#sec:gf-catalan-function link=N1}

@thm:catalan-formula的证明用到了满足下列两个性质的级数$D(x) = 1 - 2x C(x)$：它含有$D(x)^2 = 1 - 4x$这一项，且常数项为1。这样的形式级数只有一个。事实上，若$G^2 = H^2$，且$G$和$H$的常数项都为1，则$(G - H)(G + H) = 0$。级数$G + H$的常数项为2，所以它有逆级数（@prop:gf-inverse），且$G = H$。由二项式级数（@thm:binomial-series）取$\alpha = \frac12$，函数$\sqrt{1 - 4x}$在$\lvert x \rvert < \frac14$上是幂级数，常数项为1，其平方为$1 - 4x$。由唯一性，它的系数与$D$相同：
$$ D(x) = \sum_{n \ge 0} \binom{1/2}{n} (-4)^n x^n , \qquad C_n = -\frac12 \, d_{n+1} = -\frac12 \binom{1/2}{n+1} (-4)^{n+1} . $$
N1中的系数$\binom{1/2}{n+1}$（@def:ps-binomial-series）还原出$\frac{1}{n+1}\binom{2n}{n}$，如@exr:gf-catalan-binomial所要求验证的那样。写成函数，
$$ C(x) = \frac{1 - \sqrt{1 - 4x}}{2x} \qquad \text{for } 0 < \lvert x \rvert < \tfrac14 , $$
这就是由求根公式得到的@eq:gf-catalan-equation的解，其中符号的选取使$C(0) = 1$。

::: check chk:gf-convergence
1. 排列序列的指数生成函数$\sum n! \, x^n/n!$的收敛半径是多少？
2. $\frac{1}{(1 - 2x)(1 - 3x)}$的收敛半径是多少？
3. 计算$\binom{1/2}{2}$，并验证$-\frac12 \binom{1/2}{2} (-4)^2 = C_1$。
:::
