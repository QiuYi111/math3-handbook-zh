---
title: 泰勒方法
---

欧拉法是解的一阶泰勒多项式：$y(t + h) \approx y(t) + h y'(t)$，其中包含$y'(t) = f(t, y(t))$。若能从$f$计算出$y$的高阶导数，则可得到高阶的泰勒多项式方法。

## 沿解的导数

设$y$解$y' = f(t, y)$，且$f$具有连续的偏导数。由链式法则，
$$ y'' = \frac{\partial f}{\partial t} + \frac{\partial f}{\partial y} \, f , $$
其中$\partial f / \partial y$是雅可比矩阵，所有函数都在$(t, y(t))$处取值。一般地，在$[t_0, T] \times \mathbb{R}^{n}$上定义函数$f^{[k]}$：
$$ f^{[0]} = f , \qquad f^{[k + 1]} = \frac{\partial f^{[k]}}{\partial t} + \frac{\partial f^{[k]}}{\partial y} \, f . $$ {#eq:osm-total-derivative}
然后$y^{(k + 1)}(t) = f^{[k]}(t, y(t))$，由数学归纳法和链式法则：若$y^{(k + 1)} = f^{[k]}(t, y)$，则$y^{(k + 2)} = \partial_t f^{[k]} + (\partial_y f^{[k]}) \, y'$，且$y' = f$。

::: definition def:osm-taylor (泰勒方法)
**泰勒方法**的阶为$p$时，它是一步法，且
$$ \Phi(t, y; h) = \sum_{k = 1}^{p} \frac{h^{k - 1}}{k!} f^{[k - 1]}(t, y) , \qquad y_{n + 1} = y_n + h f(t_n, y_n) + \frac{h^{2}}{2} f^{[1]}(t_n, y_n) + \dots + \frac{h^{p}}{p!} f^{[p - 1]}(t_n, y_n) . $$ {#eq:osm-taylor}
:::

::: lean def:osm-taylor
:::

::: proposition prop:osm-taylor-order (泰勒方法的阶数) {lean="none: the proof needs the total derivatives of f along a solution up to order p, which Mathlib does not have in this form"}
若$f$在$[t_0, T] \times \mathbb{R}^{n}$上直到$p$阶的偏导数都连续，则阶为$p$的泰勒方法具有阶$p$。
:::

::: proof
解$y$具有$p + 1$阶连续导数，且$y^{(k)} = f^{[k - 1]}(t, y)$。根据带有拉格朗日余项的泰勒定理（@thm:taylor-lagrange），对每个分量$i$
$$ y_i(t_n + h) = \sum_{k = 0}^{p} \frac{h^{k}}{k!} y_i^{(k)}(t_n) + \frac{h^{p + 1}}{(p + 1)!} y_i^{(p + 1)}(\xi_i) . $$
前$k = p$项的和为$y_i(t_n) + h \Phi_i(t_n, y(t_n); h)$。所以$\lvert \tau_{n + 1} \rvert \le h^{p + 1} \max \lvert y^{(p + 1)} \rvert / (p + 1)!$在最大范数下成立，且在紧区间$[t_0, T]$上的最大值是有限的。
:::

例：对$y' = y^{2}$，有$f^{[1]} = 2 y \cdot y^{2} = 2 y^{3}$，由归纳法得$f^{[k]} = (k + 1)! \, y^{k + 2}$。阶为$p$的泰勒方法是
$$ y_{n + 1} = y_n + h y_n^{2} + h^{2} y_n^{3} + \dots + h^{p} y_n^{p + 1} . $$
由$y_0 = 1$和$h = 0.1$，2阶方法给出$y_1 = 1.11$，4阶方法给出$y_1 = 1.1111$。解$1/(1 - t)$满足$y(0.1) = 1.1111\ldots$，所以局部误差分别为$1.1 \cdot 10^{-3}$和$1.1 \cdot 10^{-5}$，接近$h^{3}$和$h^{5}$。

## 为什么泰勒方法很少被使用

对于标量方程，下一个导数已经很长了：
$$ f^{[2]} = f_{tt} + 2 f_{ty} f + f_{yy} f^{2} + f_y (f_t + f_y f) . $$
项数随$k$迅速增长，对于一个系统，每一项都是由$f$的雅可比矩阵及高阶导数张量构成的向量。因此，高阶泰勒方法的程序需要这些导数的代码。它无法使用仅返回$f(t, y)$的黑箱程序，而大多数程序都提供这样的功能。

自动微分从$f$的程序出发，按和、积及标准函数的规则[@griewank2008]，直接计算$y(t_n + s) = \sum_{k} a_k s^{k}$的泰勒系数。对$y' = y^{2}$，乘积的规则给出
$$ (k + 1) \, a_{k + 1} = \sum_{j = 0}^{k} a_j a_{k - j} , \qquad a_0 = y_n , $$
直到$p$次的系数共需$O(p^{2})$次运算，无需求出$f^{[k]}$的公式。通过这种方式计算的20阶或30阶泰勒方法，用于需要高精度的情形，例如天体力学中的长轨道问题，以及用于证明解的界限的区间方法。

::: check chk:osm-taylor
1. 写出对$y' = -y + t$的2阶泰勒方法。
2. 对$y' = y$，证明阶为$p$的泰勒方法给出$y_{n + 1} = (1 + h + \dots + h^{p}/p!) \, y_n$。
3. 对于$y' = y^{2}$，从递推关系计算$a_3$，并与$f^{[2]} / 3!$比较。
:::
