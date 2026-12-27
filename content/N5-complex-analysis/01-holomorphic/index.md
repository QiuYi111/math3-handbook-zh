---
title: 复数与全纯函数
---

复变量$z = x + iy$的函数$f(z) = z^2$是平面上的映射$(x, y) \mapsto (x^2 - y^2, 2xy)$。@fig:hol-opening展示了它对正方形网格的作用。网格线变成抛物线，这些抛物线仍以直角相交。每个小正方形都变成一个弯曲的四边形，接近一个经过旋转和缩放的正方形。这正是具有复导数的函数的特征，全书研究的正是这类函数。

::: figure fig:hol-opening {fig=n5-hol-opening width=1}
(a) $z$平面中的网格：由直线$x = k/4$和$y = k/4$组成，其中$k = 0, \dots, 6$。(b) 它在$z \mapsto z^2$下的像。直线$x = a$变成抛物线$u = a^2 - v^2/4a^2$，直线$y = b$变成抛物线$u = v^2/4b^2 - b^2$。点$1 + i$变成$2i$，$x = 1$和$y = 1$的像在此以直角相交。
:::

本章用实数对构造复数，其乘法具有旋转和缩放的作用，再添加一个无穷远点，使平面成为紧致的球面。然后，用复增量【？】定义了复导数：它由 N1 中的 N1 差商给出。复导数的存在等价于柯西-黎曼方程，这些方程表明实导数就是旋转和缩放。

## 目标

学完本章后，你可以：

- 用直角坐标形式和极坐标形式进行复数运算，求一个数的$n$次方根，并运用模长和共轭的性质；
- 解释为什么$\mathbb{C}$没有序，以及为什么主辐角不能在$\mathbb{C} \setminus \{0\}$上连续；
- 以平面作为度量空间，识别区域，并用折线连接区域内的点；
- 计算立体投影与弦距，并证明它将圆和直线映射为球面上的圆。
- 用柯西-黎曼方程或 Wirtinger 导数$\partial / \partial \bar z$，判断函数在何处复可微；
- 证明：区域上的全纯函数，若导数恒为零、模为常数或实部为常数，则它是常数；
- 用程序绘制全纯函数的网格图像及其等值线，并解释为什么这些曲线互相垂直。

## 先决条件

从 N3 需要度量空间、开集、完备性、紧致性和连通性（$\mathbb{R}^2$、@def:ms-ball、@def:mtop-open-set、@prop:cmpl-rm-complete、@thm:cpt-heine-borel、@thm:mcon-open-path-connected）。从 N2 需要全导数和雅可比矩阵、连续偏导数、施瓦茨定理和调和函数（@def:total-derivative、@thm:jacobian-represents-derivative、@thm:c1-implies-differentiable、@thm:schwarz、@def:harmonic）。从 N1 需要导数及其运算法则，以及正弦、余弦和它们的加法公式（@def:derivative、@thm:derivative-rules、@thm:chain-rule、@prop:elem-addition、@prop:elem-circle）。
