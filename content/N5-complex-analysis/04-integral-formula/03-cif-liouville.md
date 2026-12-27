---
title: 柯西估计与利奥维尔定理
---

系数公式@eq:cif-coefficients结合第三章的长度估计，用全纯函数在圆上的大小来界定它在某点的导数。这个界足够强，可以证明：整函数只要有界，就必为常数。

## 估计

::: theorem thm:cif-estimates (柯西估计)
设$f$在包含$\bar D(a, r)$的开集上全纯，且$M_r$为$|f|$在$C(a, r)$上的最大值。则对每个$n \ge 0$，
$$ |f^{(n)}(a)| \le \frac{n! \, M_r}{r^n} , \qquad |a_n| \le \frac{M_r}{r^n} . $$ {#eq:cif-estimates}
:::

::: proof
在圆上，$|f(\zeta)/(\zeta - a)^{n + 1}| \le M_r / r^{n + 1}$，圆的周长是$2\pi r$。把长度估计@eq:cint-estimate用于@eq:cif-coefficients，得到$|a_n| \le \frac{1}{2\pi} \cdot 2\pi r \cdot M_r / r^{n + 1} = M_r / r^n$。再乘以$n!$。
:::

::: lean thm:cif-estimates
:::

这些界称为**柯西估计**。它们说明：一个函数在半径为$r$的圆盘上以$M$为界，则它的泰勒系数至少以$M r^{-n}$的速度衰减。实函数可以在一个区间上很小，却有很大的导数：$\varepsilon \sin(x/\varepsilon^2)$的大小至多为$\varepsilon$，但它在$0$处的导数是$1/\varepsilon$。对全纯函数，这不可能发生。

::: example ex:cif-estimates ($e^z$的估计)
对于$f = e^z$和$a = 0$，$|e^z| = e^{\operatorname{Re} z}$在$C(0, r)$上的最大值是$e^r$。所以由@eq:cif-estimates，对每个$r > 0$有$1/n! = |a_n| \le e^r / r^n$。右边在$r = n$时最小，等于$e^n / n^n$。这就是下界$n! \ge n^n e^{-n}$，它是斯特林公式的一个较弱形式，精确到阶为$\sqrt n$的因子。
:::

## 利奥维尔定理

把$n = 1$的估计用于有界整函数。界$M$在每个圆上相同，而半径可以任意大。@fig:cif-liouville画出了三个圆上的界$M/R$。

::: figure fig:cif-liouville {fig=n5-cif-liouville width=1}
(a) 以$a$为中心、半径分别为$1$、$2$和$3$的圆。(b) 若在$\mathbb{C}$上$|f| \le M$，则半径为$R$的圆给出$|f'(a)| \le M/R$。图中画出$M = 1$时这个界，并标出了值$1$、$1/2$和$1/3$。当$R$增大时，它趋于$0$，所以$f'(a) = 0$。
:::

::: theorem thm:cif-liouville (利奥维尔定理)
有界整函数是常数。
:::

::: proof
设$|f(z)| \le M$对所有$z$成立。对每个$a$和每个$R > 0$，由@eq:cif-estimates取$n = 1$得到$|f'(a)| \le M/R$。令$R \to \infty$，则$f'(a) = 0$。所以$f' = 0$在$\mathbb{C}$上成立，由@thm:hol-zero-derivative知$f$是常数。
:::

::: lean thm:cif-liouville
:::

这是**利奥维尔定理**。它对实函数不成立：$\sin x$和$1/(1 + x^2)$在$\mathbb{R}$上有界，且具有各阶导数。在复平面上，$|\sin(iy)| = \sinh |y|$无界，$1/(1 + z^2)$不是整函数。在$\mathbb{R}$上有界且非常值的函数，不可能全纯延拓到整个$\mathbb{C}$上。

同样的证明取更大的$n$，可证明具有多项式增长的整函数是多项式。

::: proposition prop:cif-polynomial-growth (多项式增长的整函数)
设$f$是整函数，并假设有常数$A$、$B$和整数$N \ge 0$，使$|f(z)| \le A + B |z|^N$对所有$z$成立。则$f$是次数不超过$N$的多项式。
:::

::: proof
由@thm:cif-analytic，$f(z) = \sum_n a_n z^n$在整个$\mathbb{C}$上成立。对$n > N$，在$C(0, R)$上的估计给出$|a_n| \le (A + B R^N)/R^n$，当$R \to \infty$时它趋于$0$。所以对$n > N$有$a_n = 0$。
:::

::: lean prop:cif-polynomial-growth
:::

## 代数基本定理

S23 表明，每一个次数至少为 $1$ 的多项式都有一个复数根，这就是代数基本定理。利奥维尔定理提供了一个简短的证明，我们称之为 **利奥维尔对代数基本定理的证明**，以区别于该命题本身。

::: theorem thm:cif-fta (代数基本定理)
每个复系数多项式$p(z) = c_n z^n + \dots + c_1 z + c_0$（其中$n \ge 1$且$c_n \neq 0$）在$\mathbb{C}$中都有根。所以$p(z) = c_n (z - z_1) \cdots (z - z_n)$，其中$z_1, \dots, z_n \in \mathbb{C}$。
:::

::: proof
假设$p$无根。则$f = 1/p$是整函数。对于$|z| \ge 1$，
$$ |p(z)| \ge |c_n| |z|^n - \big( |c_{n-1}| + \dots + |c_0| \big) |z|^{n-1} = |z|^{n-1} \big( |c_n| |z| - S \big) , $$
其中$S = |c_{n-1}| + \dots + |c_0|$。所以当$|z| \ge R = \max(1, 2S/|c_n|)$时$|p(z)| \ge |c_n| |z|^n / 2$，且此时$|f(z)| \le 2/|c_n|$。在紧圆盘$\bar D(0, R)$上，连续函数$f$也有界（@thm:mcont-extreme-value）。所以$f$是有界整函数，由@thm:cif-liouville可知它是常数。于是$p$是常数，这与$n \ge 1$和$c_n \neq 0$矛盾。

对于因式分解，设$z_1$是一个根。除以$z - z_1$得到$p(z) = (z - z_1) q(z)$，其中$q$的次数为$n - 1$，且首项系数相同。对$n$归纳即可完成证明。
:::

::: lean thm:cif-fta
:::

这个证明只说明$p$在无穷远处的大小，不说明根在哪里。第七章用幅角原理数出曲线内的根，并用罗歇定理求出它们。

::: check chk:cif-liouville
1. 设$f$在$\bar D(0, 2)$的某个邻域内全纯，且在$C(0, 2)$上$|f| \le 5$。估计$|f'(0)|$、$|f''(0)|$和$|f^{(10)}(0)|$。
2. 设$f$是整函数且满足$|f(z)| \le 3 + |z|^2$。$f$可能是什么？给出两个例子。
3. 设$f$在整个复平面上解析，且对所有$z$有$|f(z)| \ge 1$。证明$f$为常数。
:::
