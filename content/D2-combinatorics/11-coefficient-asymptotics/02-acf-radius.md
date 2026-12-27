---
title: 收敛半径
---

## 增长率与半径 {#sec:acf-radius-link link=N1}

本节将本章与 N1 的幂级数联系起来，本章的基本部分仅使用其陈述。D1 的形式幂级数$A(x) = \sum a_n x^n$在某点上没有值。如果其系数不会增长过快，则该级数在小的复数$z$处收敛，且$A(z)$是一个函数。N1 通过收敛域、收敛半径和极限上确界确定了它的收敛范围。按照@def:acf-growth-rate的说法，$(a_n)$的增长速率$K$为$\limsup \lvert a_n \rvert^{1/n}$，N1 的@thm:cauchy-hadamard如下所述。

::: theorem thm:acf-growth-radius (增长率与半径) {lean="none: this library has it only for real sequences and a finite growth rate"}
设$(a_n)$具有指数增长率$K$。则级数$\sum a_n z^n$对满足$\lvert z \rvert < 1/K$的复数$z$绝对收敛，对$\lvert z \rvert > 1/K$发散，其中$1/0 = \infty$，且$1/\infty = 0$。因此，其收敛半径为$R = 1/K$。
:::

::: proof
@thm:cauchy-hadamard的证明对复数$z$同样成立。设$\lvert z \rvert < 1/K$，选取$q$满足$K \lvert z \rvert < q < 1$。则$\varepsilon = q/\lvert z \rvert - K > 0$，且@def:acf-growth-rate的条件1给出$\lvert a_n z^n \rvert \le q^n$（当$n$充分大时），因此该级数可与$\sum q^n$比较而绝对收敛。设$\lvert z \rvert > 1/K$。则条件2给出$\lvert a_n z^n \rvert \ge 1$对无穷多个$n$成立，项不趋于0，故级数发散。
:::

增长率和半径是相同的信息：$K = 1/R$。一个具有$R > 0$的计数最多呈指数增长，其生成函数是定义在开圆盘$\lvert z \rvert < R$上的函数。在圆盘内部，形式级数上的D1运算与函数上的运算一致。求和、乘积、除以一个具有$A(0) \ne 0$的形式级数以及与$B(0) = 0$的复合$A(B(z))$，都在两边逐项进行，且当两个因子都收敛时，级数也绝对收敛。例如，第8章的形式级数$1/(2 - e^x)$在0附近就是函数$1/(2 - e^z)$。

## 最近的奇点

半径是从0到最近奇点的距离。精确表述需要复分析中的解析函数，N5卷将详细讲解。复变量函数$f$在开集$U$上解析，是指它在$U$的每一点都有复导数。解析函数的和、积、分母非零的商以及复合函数都解析，$e^z$、$\sin z$和多项式也解析。我们直接引用N5卷中的两个结论，不给出证明。

1. 一个收敛半径为$R > 0$的幂级数在圆盘$\lvert z \rvert < R$上是解析的。
2. 若$f$在圆盘$\lvert z \rvert < \rho$上解析，则其在0处的泰勒级数在整个圆盘上收敛于$f$，因此其收敛半径至少为$\rho$。

第二个事实是令人惊讶的。函数$1/(1 + x^2)$在0点的泰勒级数收敛半径为1，尽管该函数在实轴上是光滑的，其原因是存在一对点$\pm i$使得函数在此处未定义。对于实函数，不存在这样的规则。对于解析函数，收敛圆盘会不断扩展，直到遇到一个点，在该点$f$无法作为解析函数来定义。因此，如果$A(z)$在$\lvert z \rvert < \rho$内是解析的，且不能被延拓到任何更大的圆盘上的解析函数，则$R = \rho$，且系数的增长速率是$1/\rho$。函数$1/(2 - e^z)$在$e^z = 2$处不解析，其奇点位于$\log 2 + 2\pi i k$处的@fig:acf-opening上，最近的一个奇点是$\log 2$。因此，有序集合划分的生长速率是$1/\log 2 \approx 1.4427$，适用于$a_n / n!$。

对于系数非负的级数，实轴足以定位一个最近奇点。

::: theorem thm:acf-pringsheim (范蒂和普林斯海姆) {lean="none: not in Mathlib; needs the Taylor expansion of the sum at an inner point"}
设$a_n \ge 0$对所有$n$成立。设$\sum a_n z^n$的收敛半径为$R$，且$0 < R < \infty$。则函数$A(z)$不能延拓为点$z = R$周围任何圆盘上的解析函数。
:::

我们陈述这个定理，不给出证明。G. Vivanti 和 A. Pringsheim 在19世纪90年代发现了它，[@flajolet2009，第 IV.3 节]中有证明。基本想法是：对非负系数有$\lvert A(z) \rvert \le A(\lvert z \rvert)$，所以在每个圆周上，正实轴上的点是最“坏”的点。对于计数问题，这个定理说明应先看正实轴：如果$A(r)$在$0 < r < \rho$上有限，且当$r \to \rho$时趋于$\infty$，那么$R = \rho$。Catalan 级数$(1 - \sqrt{1 - 4z})/(2z)$在$r = 1/4$处的值为2，是有限的，但它的平方根作为解析函数不能延拓过$1/4$，因此$R = 1/4$。

该定理并不排除圆周$\lvert z \rvert = R$上还有其他奇点。级数$1/(1 - z^2)$有两个这样的奇点，分别在$1$和$-1$，其系数$1, 0, 1, 0, \dots$显示了这种影响：圆周上的奇点相互干扰，使系数振荡。因此，即使计数问题的系数都是正的，下面几节仍需要用到复平面。

::: check chk:acf-radius-link
1. 从系数的生长速率求出$\sum C_n z^n$和$\sum z^n / n!$的半径。
2. $1/(1 - z - z^2)$在何处不解析？求其半径，并用斐波那契数列的增长速率验证之。
3. 利用@thm:acf-pringsheim求级数$\exp\bigl(z/(1 - z)\bigr)$的收敛半径。
:::
