---
title: 线性微分方程
---

弗雷内方程说明，当$\kappa$和$\tau$已知时，标架如何变化。要根据给定的$\kappa$和$\tau$构造一条曲线，就必须解这些方程，求出标架。它们构成一个由九个方程组成的线性方程组，$\mathbf{T}$、$\mathbf{N}$和$\mathbf{B}$的每个坐标各对应一个方程。N1证明了：在短区间上（@thm:picard-lindelof），方程$y' = f(x, y)$有唯一解。对线性方程组，同样的方法能给出更多结论：解在整个区间上都存在，只要系数在该区间上有定义。本节证明这一点。

## 函数向量与函数矩阵

若函数$X : [a, b] \to \mathbb{R}^n$的每个坐标都连续、可导或可积，则称此函数连续、可导或可积；它的导数和积分都按坐标逐个取。需要用到两个关于长度的事实。第一，对$[a, b]$上的连续$\mathbf{f}$，
$$ \Big\lVert \int_a^b \mathbf{f}(u)\,du \Big\rVert \le \int_a^b \lVert \mathbf{f}(u) \rVert\,du . $$ {#eq:scv-integral-norm}
为看清这一点，令$\mathbf{w}$为左边的积分。则由Cauchy–Schwarz不等式，$\lVert \mathbf{w} \rVert^2 = \int_a^b \mathbf{f}(u) \cdot \mathbf{w}\,du \le \lVert \mathbf{w} \rVert \int_a^b \lVert \mathbf{f}(u) \rVert\,du$；若$\lVert \mathbf{w} \rVert$不为$0$，就除以它。其次，对矩阵$A = (a_{ij})$，令$\lVert A \rVert = (\sum_{i,j} a_{ij}^2)^{1/2}$。对每一行应用Cauchy–Schwarz不等式，得到$\lVert A\mathbf{x} \rVert \le \lVert A \rVert\,\lVert \mathbf{x} \rVert$。

## 存在性与唯一性

::: theorem thm:scv-linear-ode (线性方程组)
设$A : [a, b] \to \mathbb{R}^{n \times n}$和$\mathbf{c} : [a, b] \to \mathbb{R}^n$连续，$s_0 \in [a, b]$，$X_0 \in \mathbb{R}^n$。则恰有一个可导函数$X : [a, b] \to \mathbb{R}^n$满足
$$ X'(s) = A(s)X(s) + \mathbf{c}(s) \quad\text{for all } s \in [a, b] , \qquad X(s_0) = X_0 . $$ {#eq:scv-linear-system}
解属于$C^1$类，若$A$和$\mathbf{c}$属于$C^k$类，则$X$属于$C^{k+1}$类。
:::

::: proof
第一步：积分形式。一个连续的$X$满足@eq:scv-linear-system当且仅当
$$ X(s) = X_0 + \int_{s_0}^s \big(A(u)X(u) + \mathbf{c}(u)\big)\,du \quad\text{for all } s \in [a, b] . $$ {#eq:scv-integral-form}
如果$X$解了这个方程组，那么$X'$是连续的，我们用@thm:ftc-second来积分它。如果$X$满足@eq:scv-integral-form，那么被积函数是连续的，因此$X$可导，其导数为$X' = AX + \mathbf{c}$，由@thm:ftc-first得出，且$X(s_0) = X_0$。

*第2步：迭代。* 对所有$s$，设$X_0(s) = X_0$，且
$$ X_{k+1}(s) = X_0 + \int_{s_0}^s \big(A(u)X_k(u) + \mathbf{c}(u)\big)\,du . $$
由归纳法，每个$X_k$在$[a, b]$上连续。设$M$为$\lVert A(s) \rVert$在$[a, b]$上的最大值，$C$为$\lVert X_1(s) - X_0(s) \rVert$的最大值。

*第3步：差在缩小。* 我们对$k$作归纳，证明对所有$s \in [a, b]$都有
$$ \lVert X_{k+1}(s) - X_k(s) \rVert \le C\,\frac{M^k |s - s_0|^k}{k!} . $$ {#eq:scv-picard-bound}
当$k = 0$时，这就是$C$的定义。若它对$k - 1$成立，则$X_{k+1}(s) - X_k(s) = \int_{s_0}^s A(u)\big(X_k(u) - X_{k-1}(u)\big)\,du$，由@eq:scv-integral-norm，对$s \ge s_0$有
$$ \lVert X_{k+1}(s) - X_k(s) \rVert \le \int_{s_0}^s M \cdot C\,\frac{M^{k-1}(u - s_0)^{k-1}}{(k-1)!}\,du = C\,\frac{M^k (s - s_0)^k}{k!} . $$
$s < s_0$的情形相同，只需交换积分上下限。

*第4步：迭代收敛。* 由@eq:scv-picard-bound，$X_{k+1} - X_k$的每个坐标在$[a, b]$上的绝对值至多为$C(M(b - a))^k/k!$，而这些数构成收敛级数，其和为$Ce^{M(b - a)}$。由Weierstrass M判别法（@thm:weierstrass-m-test），级数$X_k = X_0 + \sum_{j<k}(X_{j+1} - X_j)$在$[a, b]$上一致收敛到连续函数$X$。

*第5步：极限是解。* 因为$\lVert A(X_k - X) \rVert \le M \lVert X_k - X \rVert$，被积函数$AX_k + \mathbf{c}$一致收敛到$AX + \mathbf{c}$。由@thm:uniform-limit-integral，可以在$X_{k+1}$的定义式中交换积分与极限，并且$X$满足@eq:scv-integral-form。由第1步，它满足该方程组。

*第6步：唯一性。* 设$Y$为第二个解，$D$为$\lVert X(s) - Y(s) \rVert$的最大值。两者都满足@eq:scv-integral-form，所以$X - Y = \int_{s_0}^s A(X - Y)$。第3步的归纳给出：对每个$k$都有$\lVert X(s) - Y(s) \rVert \le D M^k|s - s_0|^k/k!$，而右边趋于$0$。因此$X = Y$。

*第7步：光滑性。* $X' = AX + \mathbf{c}$是连续的。若$A$和$\mathbf{c}$属于$C^k$类，且$X$属于$C^j$类，满足$j \le k$，则$AX + \mathbf{c}$属于$C^j$类，因此$X$属于$C^{j+1}$类。从$j = 1$出发，我们得到$j = k + 1$。
:::

同样的定理对一个未知矩阵也成立，如$F' = K(s)F$中的$F(s) \in \mathbb{R}^{3 \times 3}$。我们把$F$看作九个数的向量，乘积$K F$关于它是线性的。下一节就是这样使用它的。

线性情形与一般情形有两点不同。解在整个区间$[a, b]$上都存在，无论区间多长，因为界@eq:scv-picard-bound不需要用到$X_0$周围的区域。而且常数$M$控制$A$，而N1需要右端的利普希茨常数；对线性右端，这两者是同一个常数。

::: example ex:scv-picard-exponential (常矩阵的迭代)
设$A$为常矩阵，$\mathbf{c} = \mathbf{0}$，$s_0 = 0$。则$X_1(s) = X_0 + sAX_0$，$X_2(s) = X_0 + sAX_0 + \frac{s^2}{2}A^2X_0$，由归纳法
$$ X_k(s) = \Big(I + sA + \frac{s^2A^2}{2!} + \dots + \frac{s^kA^k}{k!}\Big)X_0 . $$
这些是矩阵指数级数的部分和（@def:matrix-exponential），解是$X(s) = e^{sA}X_0$。当$A = \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}$、$X_0 = (1, 0)$时，解是$(\cos s, \sin s)$，即单位圆以单位速度运行。
:::

## 一般定理

若右端不是线性的，解可能在区间结束前就不存在：方程$y' = y^2$、$y(0) = 1$的解$y = 1/(1 - x)$当$x \to 1$时趋于无穷大。一般定理是局部的。

::: theorem thm:scv-picard-lindelof (方程组的Picard–Lindelöf定理)
设$U \subseteq \mathbb{R}^n$是开集，$J$是开区间，$\mathbf{f} : J \times U \to \mathbb{R}^n$是连续的，且对所有$s \in J$和$\mathbf{x}, \mathbf{y} \in U$，有$\lVert \mathbf{f}(s, \mathbf{x}) - \mathbf{f}(s, \mathbf{y}) \rVert \le L \lVert \mathbf{x} - \mathbf{y} \rVert$。对每个$s_0 \in J$和$X_0 \in U$，存在区间$[s_0 - h, s_0 + h]$，满足$h > 0$，在该区间上$X' = \mathbf{f}(s, X)$、$X(s_0) = X_0$恰有一个解。若$\mathbf{f}$属于$C^k$类，且$k \ge 1$，则解是$s$、$s_0$和$X_0$的$C^k$函数。
:::

::: lean thm:scv-picard-lindelof
:::

第一部分给出了@thm:picard-lindelof的证明，其中用向量的长度代替绝对值，并包含上述第三步的界限。第二部分，即初始值的光滑依赖性，需要更多工作；N4完成了该部分的证明。本书在第8章中使用了该定理，其中测地线解的是一个非线性的方程组，而光滑依赖性使得指数映射是光滑的。在Mathlib中，该定理的假设条件是结构`IsPicardLindelof`。

::: check chk:scv-linear-ode
1. 计算$y' = 2sy$、$y(0) = 1$的前三个皮卡迭代，并猜测解。
2. 为何方程组$X' = A(s)X$、$X(s_0) = \mathbf{0}$仅有解$X = \mathbf{0}$？
3. 设$X$和$Y$都满足$X' = A(s)X$。证明：若对某个$s_1 \in [a, b]$有$X(s_1) = Y(s_1)$，则在$[a, b]$上有$X = Y$。
:::
