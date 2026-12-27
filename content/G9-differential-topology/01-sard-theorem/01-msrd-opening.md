---
title: 一个函数在导数为零时还能上升吗？
---

设$f \colon M \to N$是光滑流形之间的$C^1$类映射。与G4中一样，若微分$df_p$不是满射，则点$p \in M$是临界点，而临界点的像称为临界值（@def:sie-critical-point，@def:sie-regular-value）。对于实值函数，临界意味着$df_p = 0$。

## 一元

::: example ex:msrd-circle (临界点的圆)
设 $f(x, y) = (x^2 + y^2 - 1)^2$。则 $df = 4(x^2 + y^2 - 1)(x \, dx + y \, dy)$。临界点是原点和单位圆上的所有点。只有两个临界值：原点处为$f = 1$，圆上为$f = 0$。
:::

所以我们必须数数值，而不是数点。取一个$C^1$类函数$f \colon [a, b] \to \mathbb{R}$，并设$\varepsilon > 0$。导数是均匀连续的。因此存在$\delta > 0$，使得在每个包含临界点、长度至多为$\delta$的区间上都有$|f'| \leq \varepsilon$。把$[a, b]$分成$s$个区间，每个长度为$(b - a)/s \leq \delta$。含有临界点的区间，其像的长度至多为$\varepsilon(b - a)/s$。因此这些像的总长度至多为
$$ s \cdot \varepsilon \, \frac{b - a}{s} = \varepsilon(b - a) . $$ {#eq:msrd-line}
所以临界值的测度为零。它们不必可数。

::: example ex:msrd-uncountable (不可数个临界值)
设$K$为中三分之一康托集。由@prop:pou-zero-set可知，存在一个光滑函数$w \colon \mathbb{R} \to [0, 1]$，它在$0$上恰好等于$K$。令$W(x) = \int_0^x w(t) \, dt$。光滑函数$W$的临界点是$K$中的点。若$x < y$，则区间$(x, y)$包含$K$外的一点，因为$K$不含任何区间。所以$w$在某个子区间上为正，且$W(x) < W(y)$。因此$W$是单射的，其临界值有不可数多个（@thm:cpt-cantor-set）。
:::

## 两个变量

尝试对定义在单位正方形上的$C^1$类函数，将正方形划分为$s^2$个边长为$1/s$的子正方形。若$s$足够大，则包含临界点的每个子正方形的像的长度至多为$\varepsilon\sqrt{2}/s$。所有子正方形的长度之和为$\varepsilon\sqrt{2} \, s$，而$s$趋于无穷大。

有两个导数时，计数结果更好。设$f$属于$C^2$类，且$df_p = 0$。由泰勒公式（@thm:taylor-higher-order-rn）可知，在$p$附近存在常数$c$，满足$|f(q) - f(p)| \leq c|q - p|^2$。因此，含临界点的正方形的像的长度至多为$4c/s^2$，这些长度之和至多为$4c$。这仍不为零。但我们只需要临界点处的值。设$q = p + v$也是临界点。函数$f$的一阶导数在$p$和$q$处均为$0$。以二阶导数矩阵$D^2f(p)$，对$\nabla f$和$f$应用泰勒公式可得
$$ 0 = \nabla f(q) = D^2f(p)v + o(|v|) , \qquad f(q) - f(p) = \tfrac12 v \cdot D^2f(p)v + o(|v|^2) = o(|v|^2) . $$
误差项在单位正方形上是一致的，因为二阶导数是均匀连续的。所以如果$s$较大，一个小正方形内的临界点的函数值落在长度为$\varepsilon/s^2$的区间内。总和至多为$\varepsilon$，而平面上属于$C^2$类的函数的临界值的测度为零。

## 三个变量

困难从三阶导数开始。在空间中有$s^3$个立方体，我们希望有
$$ |f(q) - f(p)| \leq \varepsilon |q - p|^3 \qquad \text{for critical points } p \text{ and } q \text{ near each other.} $$ {#eq:msrd-wish}
但三个导数无法给出这个估计。

::: example ex:msrd-third-order (临界点对)
设$b(y) = y^8\bigl(2 + \sin\frac1y\bigr)$和$b(0) = 0$。这个函数属于$C^3$类，$f(x, y, z) = x^3 - 3b(y)x$也属于此类。我们有$b'(y) = y^6\bigl(8y(2 + \sin\frac1y) - \cos\frac1y\bigr)$。当$y \to 0$时，括号内的符号无限次改变，因此存在点$y_n \to 0$，使得$y_n > 0$且$b'(y_n) = 0$。设$a_n = \sqrt{b(y_n)}$。则点$(a_n, y_n, 0)$和$(-a_n, y_n, 0)$为临界点，其函数值分别为$-2a_n^3$和$2a_n^3$。距离为$2a_n$，函数值之差为$4a_n^3 = \frac12(2a_n)^3$。所以@eq:msrd-wish在原点附近对$\varepsilon < \frac12$不成立。
:::

对于三个或更多变量，我们不能将临界点视为一个整体集合。@sec:msrd-flat将这样的集合分割为可数多部分，而在每一部分上，我们得到了所需的估计。

一般来说，从$\mathbb{R}^m$到$\mathbb{R}^n$的映射包含$s^m$个边长为$1/s$的立方体。如果坏立方体的直径接近$s^{-k}$，则它们的体积接近$s^{-kn}$。若$kn \geq m$成立，则总体积保持有界。对于一个函数$n = 1$，我们预计需要$m$阶导数。

## 本章为G4增加了什么内容

Sard 定理（@thm:pou-sard）指出，光滑映射的临界值测度为零。G4 中的证明在每次变换坐标时都要用掉一个导数，所以它需要的导数比定理本身需要的多。在本章中，若$m \geq n$，则$k \geq m - n + 1$阶导数就够了；若$m < n$，则一阶导数就够了（@thm:msrd-morse-sard）。@sec:msrd-sharp表明，少一个导数是不够的。

::: check chk:msrd-opening
1. 求$f(x, y) = x^2(y - 1)$的临界点及临界值。
2. 康托尔函数（N3，第12章）在$K$的每个空隙上取常值，并把$K$映到$[0, 1]$上。为什么这不与计数@eq:msrd-line矛盾？
3. 设$f \colon \mathbb{R}^2 \to \mathbb{R}$属于$C^1$类，且只有有限个临界值。它的临界点能构成一个非空开集吗？
:::
