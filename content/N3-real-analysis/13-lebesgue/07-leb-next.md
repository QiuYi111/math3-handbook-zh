---
title: 接下来
---

@sec:leb-riesz-integral的积分推广了黎曼积分。它的地位来自它的极限定理，本节不加证明地陈述这些定理。证明再次使用了@thm:leb-monotone-lemmas中的两个引理，只是把阶梯函数换成了上函数。它们属于关于测度与积分的N6卷，那一卷从测度出发构造同样的积分。

## 积分号下的极限

::: theorem thm:leb-monotone-convergence (单调收敛)
设$f_1 \le f_2 \le \dots$是$[a, b]$上的勒贝格可积函数，几乎处处成立，且积分有界。那么$(f_n(x))$对几乎每个$x$收敛到一个勒贝格可积函数$f$，并且
$$ \int_a^b f = \lim_{n \to \infty} \int_a^b f_n . $$
:::

::: theorem thm:leb-dominated-convergence (控制收敛)
设$f_n$是$[a, b]$上的勒贝格可积函数，且$f_n \to f$几乎处处成立。假设存在勒贝格可积函数$g$，使得对所有$n$，$|f_n| \le g$几乎处处成立。那么$f$是勒贝格可积的，并且
$$ \int_a^b f = \lim_{n \to \infty} \int_a^b f_n . $$
:::

::: lean thm:leb-dominated-convergence
:::

对于黎曼积分，第7章在一致收敛下交换极限与积分（@prop:nsp-integral-limit）。勒贝格积分只需要几乎处处收敛和一个界。例如，$\mathbf 1_{S_k}$递减到$\mathbf 1_S$，它们都被$1$所界，且积分$\frac12 + 2^{-k-1}$趋于$\frac12 = \int_0^1 \mathbf 1_S$。这个界$g$不能去掉：函数$f_n = n \mathbf 1_{(0, 1/n)}$在$[0, 1]$的每一点处趋于$0$，但对所有$n$有$\int_0^1 f_n = 1$。

## 完备性

对于勒贝格可积函数，$d_1(f, g) = \int_a^b |f - g|$有定义，并像@sec:leb-almost-everywhere中一样，它是几乎处处相等的函数类上的度量。这些函数类构成的空间记作$L^1[a, b]$。

::: theorem thm:leb-l1-complete (空间$L^1$是完备的)
空间$L^1[a, b]$在度量$d_1$下是完备的，并且阶梯函数的类在其中稠密。所以$L^1[a, b]$是阶梯函数在距离$d_1$下的完备化。
:::

::: lean thm:leb-l1-complete
:::

这解答了@prop:leb-l1-not-complete。Cauchy序列$(\mathbf 1_{S_k})$在$L^1[0, 1]$中的极限是$\mathbf 1_S$。由@thm:cmpl-completion-exists可知，度量空间的任意两个完备化都是等距的。因此，几乎处处相等的勒贝格可积函数，正是阶梯函数的抽象完备化，积分则由连续性延拓。黎曼可积函数介于二者之间，但它们不是完备的。@exr:leb-l1-complete概述了@thm:leb-l1-complete的证明，其中使用了@thm:leb-monotone-convergence。

## 测度

对于指示函数是勒贝格可积的集合$A \subseteq [a, b]$，该数
$$ \lambda(A) = \int_a^b \mathbf 1_A $$
就是$A$的勒贝格测度。区间得到它的长度，零测集得到$0$，胖康托集得到$\frac12$。该测度是可数可加的：如果$A_1, A_2, \dots$互不相交，那么$\lambda(\bigcup_n A_n) = \sum_n \lambda(A_n)$；这由@thm:leb-monotone-convergence应用于各指示函数的部分和得到。

用这个测度，可以通过切分值域而非定义域来计算积分。勒贝格是这样描述他的积分的。选择水平线$y_0 < y_1 < \dots < y_m$，使其覆盖$f$的所有取值，并形成这个和
$$ \sum_{i = 1}^{m} y_{i-1} \, \lambda \big( \{ x : y_{i-1} \le f(x) < y_i \} \big) . $$
对于一个有界$f$，其水平集具有测度，这些和在最大空隙$y_i - y_{i-1}$趋于$0$时趋近于$\int_a^b f$。@fig:leb-slicing比较了两种切分方式。体积N6从测度出发。它定义了可测集合和函数，并且以不同于长度的测度进行积分，例如第12章中积分器的勒贝格-斯蒂尔杰斯测度。在体积P1中，概率密度使用相同的积分。

::: figure fig:leb-slicing {fig=n3-leb-slicing width=0.9}
(a) 黎曼积分把定义域切成若干段，在每段上取$f$的一个值。(b) 勒贝格积分在高度$y_i$处把值域分层，并度量满足$y_{i-1} \le f < y_i$的点集的长度。这个点集上方的条形高度是$y_{i-1}$。在两个最高层之间，该点集是两个区间的并，已在坐标轴上标出。
:::

@fig:leb-integrable-classes将本章的例子归入到目前为止所学的函数类别中。

::: figure fig:leb-integrable-classes {fig=n3-leb-integrable-classes width=0.75}
函数类$[0, 1]$：连续函数，包含在黎曼可积函数中，又包含在勒贝格可积函数中。托马斯函数和阶梯函数是黎曼可积但不连续的。胖康托集的指示函数、狄利克雷函数和$x^{-1/2}$是勒贝格可积但不黎曼可积的。函数$1/x$在$0$处取值为$0$，不是勒贝格可积的。
:::

::: check chk:leb-next
1. 使用@thm:leb-dominated-convergence来求$\lim_{n \to \infty} \int_0^1 x^n \, dx$，而无需计算积分。
2. 为何序列$f_n = n \mathbf 1_{(0, 1/n)}$没有可积函数$g$满足对所有$n$有$|f_n| \le g$？
3. 兰兰在$[0, 1]$中的无理数集合中的部分是$\lambda$吗？
:::
