---
title: 洛朗级数
---

一个幂级数在某个圆盘内收敛。一个负幂的$z - a$形式的级数是$w = 1/(z - a)$的幂级数，因此它在圆盘外收敛。包含两种类型幂的级数在两部分都收敛的地方收敛，这个集合是一个环。

## 环域与洛朗级数

::: definition def:laur-annulus (环域)
设$a \in \mathbb{C}$和$0 \le r < R \le \infty$。以$a$为圆心、内半径$r$、外半径$R$的**环域**是开集
$$ A(a; r, R) = \{ z \in \mathbb{C} : r < |z - a| < R \} . $$
:::

::: lean def:laur-annulus
:::

对于$r = 0$，环域是去心圆盘$D'(a, R) = D(a, R) \setminus \{a\}$。对于$R = \infty$，它是闭圆盘$\bar D(a, r)$的外部，而$A(a; 0, \infty)$是去掉点$a$后的平面。

::: definition def:laur-laurent-series (洛朗级数)
一个以$a$为中心的**洛朗级数**是一个级数
$$ \sum_{n = -\infty}^{\infty} c_n (z - a)^n $$ {#eq:laur-series}
其中复系数为$c_n$，$n \in \mathbb{Z}$。当两个级数$\sum_{n \ge 0} c_n (z - a)^n$和$\sum_{n \ge 1} c_{-n} (z - a)^{-n}$都收敛时，它在$z$处收敛，此时其和等于两部分之和。
:::

::: lean def:laur-laurent-series
:::

两部分的非负部分和负部分。设$1/R = \limsup |c_n|^{1/n}$和$r = \limsup |c_{-n}|^{1/n}$，极限取自$n \to \infty$。由柯西-阿达马公式（@thm:cps-cauchy-hadamard），非负部分在$|z - a| < R$时绝对收敛，在$|z - a| > R$时发散。负部分是幂级数$\sum_{n \ge 1} c_{-n} w^n$，其中$w = 1/(z - a)$，其收敛半径为$1/r$。因此它在$|z - a| > r$时绝对收敛，在$|z - a| < r$时发散。

若$r < R$，洛朗级数在环域$A(a; r, R)$上绝对收敛，在每个闭环域$\rho_1 \le |z - a| \le \rho_2$上（满足$r < \rho_1 \le \rho_2 < R$）一致收敛。根据@thm:cps-holomorphic及链式法则，每一部分均有全纯和，因此洛朗级数的和在其收敛环域上是全纯的。在闭环域之外，级数发散。若$r > R$，则级数处处发散；若$r = R$，则级数仅可能在圆周$|z - a| = r$上收敛。

::: example ex:laur-geometric (两部分的级数)
级数$\sum_{n \ge 1} z^{-n} 2^{-n} + \sum_{n \ge 0} z^n 3^{-n}$的$r = 1/2$，且$R = 3$。在环域$1/2 < |z| < 3$上两个几何级数都收敛，其和为
$$ \frac{1/(2z)}{1 - 1/(2z)} + \frac{1}{1 - z/3} = \frac{1}{2z - 1} + \frac{3}{3 - z} . $$
这个和是有理函数，在$1/2$和$3$处有极点，这两点分别在围成该环域的两个圆上。
:::

## 洛朗定理

逆命题是本节的主要定理。环域上的每个全纯函数都可表示为该环域上的洛朗级数之和。证明从两个圆的柯西公式@eq:cif-annulus开始，并把每个积分展开为几何级数，如第四章对一个圆所做的那样。@fig:laur-two-circles展示了这两个圆。

::: figure fig:laur-two-circles {fig=n5-laur-two-circles width=0.5}
环域$A(a; r, R)$，其中$r = 1$和$R = 3$；圆$C(a, \rho_1)$和$C(a, \rho_2)$，其中$\rho_1 = 1.5$和$\rho_2 = 2.5$；以及一个点$z$，满足$|z - a| = 2$。在外圆上$|z - a| / |\zeta - a| = 0.8$，在内圆上$|\zeta - a| / |z - a| = 0.75$。两个比值都小于$1$，所以两个几何级数都收敛。
:::

::: theorem thm:laur-laurent (洛朗定理) {lean="none: Mathlib has no Laurent expansion on an annulus"}
设$f$在环域$A = A(a; r, R)$上全纯。则
$$ f(z) = \sum_{n = -\infty}^{\infty} c_n (z - a)^n \quad (z \in A), \qquad c_n = \frac{1}{2\pi i} \oint_{C(a, \rho)} \frac{f(\zeta)}{(\zeta - a)^{n + 1}} \, d\zeta , $$ {#eq:laur-coefficients}
其中$\rho$是满足$r < \rho < R$的任一半径。系数与$\rho$无关。该级数在$A$上绝对收敛，并在每个满足$r < \rho_1 \le \rho_2 < R$的闭圆环$\rho_1 \le |z - a| \le \rho_2$上一致收敛。
:::

::: proof
对每个$n$，函数$\zeta \mapsto f(\zeta) (\zeta - a)^{-n - 1}$在$A$上全纯。由@eq:cint-annulus，它在$A$中以$a$为圆心的两个圆上的积分相等，所以$c_n$与$\rho$无关。

设$z \in A$，选择满足$r < \rho_1 < |z - a| < \rho_2 < R$的$\rho_1$和$\rho_2$。记$C_1 = C(a, \rho_1)$和$C_2 = C(a, \rho_2)$。由@eq:cif-annulus，以$a$代替$c$，
$$ f(z) = \frac{1}{2\pi i} \oint_{C_2} \frac{f(\zeta)}{\zeta - z} \, d\zeta - \frac{1}{2\pi i} \oint_{C_1} \frac{f(\zeta)}{\zeta - z} \, d\zeta . $$
在$C_2$上，设$q_2 = |z - a| / \rho_2 < 1$。几何级数
$$ \frac{1}{\zeta - z} = \frac{1}{\zeta - a} \cdot \frac{1}{1 - \frac{z - a}{\zeta - a}} = \sum_{n = 0}^{\infty} \frac{(z - a)^n}{(\zeta - a)^{n + 1}} $$
各项的模不超过$q_2^n/\rho_2$。乘以$f(\zeta)$，它在$C_2$上有界。由 M 判别法，级数在$C_2$上一致收敛，故可逐项积分（@prop:cint-uniform-limit）。第一个积分变为$\sum_{n \ge 0} c_n (z - a)^n$。

在$C_1$上，设$q_1 = \rho_1 / |z - a| < 1$。现在按$(\zeta - a)/(z - a)$的幂展开：
$$ -\frac{1}{\zeta - z} = \frac{1}{z - a} \cdot \frac{1}{1 - \frac{\zeta - a}{z - a}} = \sum_{m = 1}^{\infty} \frac{(\zeta - a)^{m - 1}}{(z - a)^m} . $$
各项的模不超过$q_1^{m-1}/|z - a|$，且级数在$C_1$上一致收敛。再次逐项积分。第二项变为
$$ \sum_{m = 1}^{\infty} (z - a)^{-m} \, \frac{1}{2\pi i} \oint_{C_1} f(\zeta) (\zeta - a)^{m - 1} \, d\zeta = \sum_{m = 1}^{\infty} c_{-m} (z - a)^{-m} . $$
所以洛朗级数在$A$的每一点处收敛到$f(z)$。它的两部分都在整个$A$上收敛，因此@def:laur-laurent-series之后讨论中的半径满足$1/\limsup |c_n|^{1/n} \ge R$和$\limsup |c_{-n}|^{1/n} \le r$。绝对收敛与一致收敛由该讨论可得。
:::

公式@eq:laur-coefficients（关于$n \ge 0$）看起来像泰勒系数的公式@eq:cif-coefficients。但$c_n$不一定等于$f^{(n)}(a)/n!$，因为$f$在$a$处可能没有定义。若$f$在整个圆盘$D(a, R)$上全纯，则对$n \le -1$，被积函数$f(\zeta)(\zeta - a)^{-n-1}$在该圆盘上全纯，由柯西定理得$c_n = 0$。于是洛朗级数就是泰勒级数。

## 唯一性与系数的大小

::: proposition prop:laur-uniqueness (洛朗级数的唯一性) {lean="none: needs the uniform convergence of a Laurent series on circles and an integration term by term; the proof is long"}
设$\sum_{n \in \mathbb{Z}} b_n (z - a)^n$在环域$A(a; r, R)$的每一点处收敛到$f(z)$。则对所有$n$都有$b_n = c_n$，其中$c_n$如@eq:laur-coefficients所述。
:::

::: proof
级数在$A$上收敛，因此如上所述，它在每个满足$r < \rho < R$的圆$C(a, \rho)$上一致收敛。乘以在圆上有界的$(z - a)^{-k-1}$，再逐项积分。由@prop:cint-circle-powers，只有满足$n - k - 1 = -1$的项给出非零积分，且
$$ \frac{1}{2\pi i} \oint_{C(a, \rho)} \frac{f(z)}{(z - a)^{k + 1}} \, dz = \sum_{n} b_n \, \frac{1}{2\pi i} \oint_{C(a, \rho)} (z - a)^{n - k - 1} \, dz = b_k . $$
:::

所以，任何在环域上产生$f$的洛朗级数的方法，都能得到该洛朗级数。下一节将利用这一点，从已知的幂级数出发计算级数，而无需使用积分。

系数满足柯西估计，现在对正、负$n$都成立。

::: proposition prop:laur-coefficients (系数的估计)
设$f$在$A(a; r, R)$上全纯，取$r < \rho < R$，并令$M(\rho)$为$|f|$在$C(a, \rho)$上的最大值。则对所有$n \in \mathbb{Z}$，
$$ |c_n| \le \frac{M(\rho)}{\rho^n} . $$ {#eq:laur-estimate}
:::

::: proof
圆的长度为$2\pi\rho$，其上$|f(\zeta) (\zeta - a)^{-n-1}| \le M(\rho) \rho^{-n-1}$。把长度估计@thm:cint-estimate应用于@eq:laur-coefficients。
:::

::: lean prop:laur-coefficients
:::

对$n < 0$，上界是$M(\rho) \rho^{|n|}$，当$\rho$很小而$M(\rho)$保持有界时，这个上界很小。这就是@sec:laur-classification中黎曼定理的思想。

::: pitfall pit:laur-which-annulus (一个函数有许多洛朗级数)
一个洛朗级数属于一个环域，而不属于一个函数。函数$1/(z(z - 1))$在$0 < |z| < 1$上有一个洛朗级数，在$|z| > 1$上又有另一个洛朗级数，下节将说明这一点。唯一性在每个环域内成立，而不跨环域成立。
:::

::: check chk:laur-annulus
1. $\sum_{n \in \mathbb{Z}} 2^{-|n|} z^n$收敛于何处？求其和。
2. 设$f$在$A(0; 1, 3)$上全纯，且在该处有$|f| \le 5$。证明对所有$n$有$|c_n| \le 5 \cdot 2^{-n}$。
3. 为何洛朗级数不能同时在$|z| < 1$和$|z| > 2$上收敛，却在$1 < |z| < 2$上不收敛？
:::
