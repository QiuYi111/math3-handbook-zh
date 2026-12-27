---
title: 线性递推与不同根
---

第1节中的递推关系$T_n = 2T_{n-1} + 1$、$L_n = L_{n-1} + n$和$F_n = F_{n-1} + F_{n-2}$有一个共同点：每个递推关系都把某一项写成前面若干项的固定倍数之和，再加上可能只依赖于$n$的一项。本节和接下来两节将求解所有这类递推关系。

## 线性递推关系

::: definition def:linear-recurrence (线性递推关系)
设$k \ge 1$，设$c_1, \dots, c_k$为数且$c_k \ne 0$，设$(f(n))_{n \ge k}$为一个数列。规则
$$ a_n = c_1 a_{n-1} + c_2 a_{n-2} + \dots + c_k a_{n-k} + f(n) \qquad \text{for } n \ge k $$ {#eq:rec-linear}
称为阶数为$k$的常系数**线性递推**。如果对每个$n$都有$f(n) = 0$，则称它是齐次的。解是满足对每个$n \ge k$都符合该规则的数列$(a_n)_{n \ge 0}$。
:::

::: lean def:linear-recurrence
:::

斐波那契规则是二阶齐次的，其中$c_1 = c_2 = 1$。汉诺规则是一阶的，其中$c_1 = 2$，$f(n) = 1$。第5章的规则$D_n = n D_{n-1} + (-1)^n$是线性的，但它的系数$n$不是常数，所以本章的方法不适用于它。规则$a_n = a_{n-1}^2$不是线性的。条件$c_k \ne 0$表明，该规则恰好向前回溯$k$位。

::: proposition prop:rec-solutions (线性递推的解)
取一个阶数为$k$的线性递推关系。

1. 对任意数$u_0, \dots, u_{k-1}$，该递推关系恰有一个解满足：对$i = 0, \dots, k - 1$，有$a_i = u_i$。
2. 如果递推关系是齐次的，$(a_n)$和$(b_n)$是它的解，并且$s$和$t$是数，那么$(s a_n + t b_n)$也是它的解。
:::

::: proof
第1部分是一个递归定义，有$k$个初始值：规则由前面的项给出每一项，所以这样的数列恰有一个（@prop:recursion-unique）。对于第2部分，把$a_n$的规则乘以$s$，把$b_n$的规则乘以$t$，然后相加。
:::

::: lean prop:rec-solutions
:::

一个解由其前$k$项确定，求解递推关系意味着在给定前几项的条件下，找出该解的公式。第二部分让我们从简单解构造出解。

## 几何数列解

哪些几何数列$a_n = r^n$满足$r \ne 0$，是齐次线性递推关系的解？把$r^n$代入@eq:rec-linear，并取$f = 0$：
$$ r^n - c_1 r^{n-1} - \dots - c_k r^{n-k} = r^{n-k} \left( r^k - c_1 r^{k-1} - \dots - c_{k-1} r - c_k \right) . $$
对每个$n \ge k$，这个式子都为零，当且仅当括号内的多项式在$r$处为零。

::: definition def:recurrence-characteristic-polynomial (特征多项式)
递推关系@eq:rec-linear的**特征多项式**是
$$ p(x) = x^k - c_1 x^{k-1} - c_2 x^{k-2} - \dots - c_{k-1} x - c_k . $$
:::

::: lean def:recurrence-characteristic-polynomial
:::

$p$的常数项是$-c_k \ne 0$，所以0不是$p$的根。规则$F_n = F_{n-1} + F_{n-2}$的特征多项式是$x^2 - x - 1$，而$a_n = 5a_{n-1} - 6a_{n-2}$的特征多项式是$x^2 - 5x + 6 = (x - 2)(x - 3)$。要写出$p$，把规则的所有项移到左边，并把$a_{n-i}$换成$x^{k-i}$。

::: proposition prop:rec-geometric-solution (几何数列解)
设$r \ne 0$。数列$(r^n)$是特征多项式为$p$的齐次递推关系的解，当且仅当$p(r) = 0$。
:::

::: proof
由上面的计算，该规则不成立，在$n$处的差为$r^{n-k} p(r)$，且$r^{n-k} \ne 0$。
:::

::: lean prop:rec-geometric-solution
:::

所以$2^n$和$3^n$是$a_n = 5a_{n-1} - 6a_{n-2}$的解，由@prop:rec-solutions可知，对任意数$b_1$和$b_2$，$b_1 2^n + b_2 3^n$也是解。这些是全部解吗？是的。原因是这样的解足够多，可以满足任意两个初始值。

## 定理

::: theorem thm:distinct-roots-solution (不同的根)
取一个阶数为$k$的齐次线性递推关系，其特征多项式有$k$个互不相同的根$r_1, \dots, r_k$，它们可以是实数或复数。那么，数列$(a_n)$是解，当且仅当存在数$b_1, \dots, b_k$使得
$$ a_n = b_1 r_1^n + b_2 r_2^n + \dots + b_k r_k^n \qquad \text{for each } n \ge 0 . $$
:::

::: proof
由@prop:rec-geometric-solution及@prop:rec-solutions的第2部分可知，这种形式的数列都是解。我们在这里先对$k = 2$证明反方向，在第3节中再对所有$k$证明，作为@thm:repeated-roots-solution的一个特例。

设$k = 2$，其根为$r_1 \ne r_2$，且设$(a_n)$为一解。我们寻求$b_1$和$b_2$，使其满足
$$ b_1 + b_2 = a_0 , \qquad b_1 r_1 + b_2 r_2 = a_1 . $$
用第二个方程减去$r_1$乘以第一个方程，得$b_2 (r_2 - r_1) = a_1 - r_1 a_0$。由于$r_2 \ne r_1$，可得$b_2$，再得$b_1 = a_0 - b_2$。取这些数时，数列$b_1 r_1^n + b_2 r_2^n$是解，且前两项与$(a_n)$相同。由@prop:rec-solutions的第1部分，这两个数列相等。
:::

::: lean thm:distinct-roots-solution
:::

这个证明同时也是方法。求解齐次递推关系的步骤如下：

1. 写出特征多项式，并求其根；
2. 若根互异，则解写作 $b_1 r_1^n + \dots + b_k r_k^n$，其中未知数为 $b_i$。
3. 由初始值求出$b_i$，可得到$k$个线性方程。

::: example ex:rec-two-roots (两个根)
解$a_n = a_{n-1} + 6 a_{n-2}$，其中$n \ge 2$，已知$a_0 = 1$和$a_1 = 8$。特征多项式是$x^2 - x - 6 = (x - 3)(x + 2)$，根为3和$-2$。所以$a_n = b_1 3^n + b_2 (-2)^n$，初始值给出$b_1 + b_2 = 1$和$3b_1 - 2b_2 = 8$。于是$5b_1 = 10$，所以$b_1 = 2$，$b_2 = -1$，且
$$ a_n = 2 \cdot 3^n - (-2)^n . $$
检验：规则给出$a_2 = 8 + 6 = 14$，公式给出$18 - 4 = 14$。当$n$很大时，项$2 \cdot 3^n$远大于其他项，因此$a_n$的增长趋势类似于$3^n$。
:::

除非系数为零，否则绝对值最大的根决定了解的增长速度。负根会使它对应项的符号交替变化。

## 复数根

即使系数是实数，特征多项式的根也可能是复数。定理及其证明仍然成立，因为证明只用到算术规则，而复数也满足这些规则。即使公式中出现复数，初始值为实数的递推关系的解仍是实数。

::: example ex:rec-complex-roots (周期为6的规则)
设 $a_n = a_{n-1} - a_{n-2}$，其中 $a_0 = 0$ 和 $a_1 = 1$。各项为
$$ 0, 1, 1, 0, -1, -1, 0, 1, 1, 0, \dots , $$
它们经过六步后重复：$a_{n+3} = a_{n+2} - a_{n+1} = -a_n$，所以$a_{n+6} = a_n$。特征多项式$x^2 - x + 1$的根为$\omega = \frac{1 + i\sqrt{3}}{2}$和$\bar\omega = \frac{1 - i\sqrt{3}}{2}$。初始值给出$b_1 + b_2 = 0$和$b_1 \omega + b_2 \bar\omega = 1$，所以$b_1 = 1/(\omega - \bar\omega) = 1/(i\sqrt{3})$和$b_2 = -b_1$。因此
$$ a_n = \frac{\omega^n - \bar\omega^n}{i \sqrt{3}} . $$
根在单位圆上，且$\omega^3 = -1$，所以$\omega^6 = 1$，这解释了周期性。
:::

@fig:rec-roots展示了三个规则的根。斐波那契规则的根是实数，且互不相同；我们将在第5节中研究它们。中间那个规则有一个重根，@thm:distinct-roots-solution对它不适用。下一节讲这种情况。

::: figure fig:rec-roots {fig=d1-characteristic-roots width=0.9}
三个特征多项式的根，画成平面上的点。左图：$\phi$和$\psi$，对应斐波那契规则，如第5节所述。中图：$x^2 - 4x + 4$的二重根 2，用圆环标出。右图：$x^2 - x + 1$的根$\omega$和$\bar\omega$，在单位圆上，对应@ex:rec-complex-roots的规则。
:::

::: check chk:rec-distinct
1. 写出$a_n = 7a_{n-1} - 12a_{n-2}$的特征多项式及其根。
2. 用$a_0 = 2$和$a_1 = 7$解这个递推关系。
3. 哪些等比数列$r^n$满足$a_n = 4a_{n-2}$？
:::
