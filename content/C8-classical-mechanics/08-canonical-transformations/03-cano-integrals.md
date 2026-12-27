---
title: 积分与泊松定理
---

第一积分是沿每个解都保持不变的函数。利用括号可以通过代数方法找到积分。

## 变化率

::: proposition prop:cano-first-integral (沿流动方向的变化率)
设$H$和$f$是$\mathbb{R} \times N$上的光滑函数，即$(t, z)$的函数。对$H$的哈密顿方程的每个解$z(t)$，
$$ \frac{d}{dt}f(t, z(t)) = \Bigl( \frac{\partial f}{\partial t} + \{f, H\} \Bigr)(t, z(t)) . $$ {#eq:cano-rate}
这里括号在固定时刻取值。所以$f$沿所有解保持不变，当且仅当$\partial f/\partial t + \{f, H\} = 0$。若$f$和$H$不依赖于$t$，则$f$是$X_H$的第一积分，当且仅当$\{f, H\} = 0$。
:::

::: proof
由链式法则得$\partial f/\partial t + df(X_H)$，由@eq:cano-bracket-derivative得$df(X_H) = \{f, H\}$。对每个$(t, z)$，都至少存在一个短时间定义的解。所以沿所有解，导数都等于$0$，当且仅当右端在每一点都为$0$。
:::

条件$\{f, H\} = 0$具有对称性。如果$f$是$H$的积分，则$H$是$f$的积分：$X_f$的流动保持能量。这是对称性与@thm:symn-noether的积分之间联系的另一种形式。

::: theorem thm:cano-poisson-theorem (泊松定理)
设$f$和$g$在$H$的所有解上为常数，其中$f$、$g$和$H$可能依赖于$t$。则$\{f, g\}$在所有解上为常数。
:::

::: proof
由@prop:cano-first-integral得$\partial f/\partial t = -\{f, H\}$和$\partial g/\partial t = -\{g, H\}$。$t$中的导数与@eq:cano-bracket-coordinates中的导数可交换。在标准坐标下，最后一步用到@eq:cano-jacobi-derivation，
$$ \frac{\partial}{\partial t}\{f, g\} = \Bigl\{ \frac{\partial f}{\partial t}, g \Bigr\} + \Bigl\{ f, \frac{\partial g}{\partial t} \Bigr\} = -\{\{f, H\}, g\} - \{f, \{g, H\}\} = -\{\{f, g\}, H\} . $$
所以$\{f, g\}$满足@prop:cano-first-integral的条件。在没有给定标准坐标的流形上，注意$X_{\partial f/\partial t} = \partial X_f/\partial t$，因为$\omega$与$t$无关。因此这一步在那里也成立。
:::

这是**泊松定理**。但它不能保证$\{f, g\}$是新的。对自由粒子$H = \frac1{2m}p^2$，函数$p$和$f = q - tp/m$沿解保持不变，它们的括号是$\{f, p\} = 1$。在其他情形下，括号是$0$，或是$f$和$g$的函数。最好的情形是下一个。

## 角动量

设 $N = \mathbb{R}^3 \times \mathbb{R}^3$ 与 $\omega = \sum dq^i \wedge dp_i$，并将 $\mathbf{q}$ 和 $\mathbf{p}$ 作为两个向量。角动量为 $\mathbf{M} = \mathbf{q} \times \mathbf{p}$，其分量为 $M_1 = q^2p_3 - q^3p_2$，依循环顺序类推。设 $\varepsilon_{ijk}$ 为 $1$ 或 $-1$，若 $(i, j, k)$ 是 $(1, 2, 3)$ 的偶数或奇数排列，否则为 $0$。

::: proposition prop:cano-angular-brackets (角动量的括号)
对于$i, j \in \{1, 2, 3\}$，
$$ \{M_i, q^j\} = \sum_k \varepsilon_{ijk}\,q^k , \qquad \{M_i, p_j\} = \sum_k \varepsilon_{ijk}\,p_k , \qquad \{M_i, M_j\} = \sum_k \varepsilon_{ijk}\,M_k . $$ {#eq:cano-angular}
若$f$是$\lvert\mathbf{q}\rvert^2$、$\lvert\mathbf{p}\rvert^2$和$\mathbf{q} \cdot \mathbf{p}$的光滑函数，则对$i = 1, 2, 3$有$\{M_i, f\} = 0$。特别地，$\{M_i, \lvert\mathbf{M}\rvert^2\} = 0$。
:::

::: lean prop:cano-angular-brackets
:::

你将在@exr:cano-angular中证明这一点。展开写出，$\{M_1, M_2\} = M_3$、$\{M_2, M_3\} = M_1$和$\{M_3, M_1\} = M_2$。

::: example ex:cano-angular-point (某点处的括号)
我们用@eq:cano-bracket-coordinates计算$\{M_1, M_2\}$。我们有$M_1 = q^2p_3 - q^3p_2$和$M_2 = q^3p_1 - q^1p_3$。唯一同时包含两者的变量对是$q^3$和$p_3$，所以
$$ \{M_1, M_2\} = \frac{\partial M_1}{\partial q^3}\frac{\partial M_2}{\partial p_3} - \frac{\partial M_1}{\partial p_3}\frac{\partial M_2}{\partial q^3} = (-p_2)(-q^1) - q^2p_1 = M_3 . $$
在$\mathbf{q} = (1, 2, 0)$和$\mathbf{p} = (0, 1, 3)$处得到$\mathbf{M} = (6, -3, 1)$，因此在那里$\{M_1, M_2\} = 1$。此时，$M_1$的流以速率$X_{M_1}M_2 = \{M_2, M_1\} = -1$改变$M_2$。
:::

@fig:cano-angular展示了其含义。沿着$M_3$的流，向量$\mathbf{M}$的变化率为$\{\mathbf{M}, M_3\} = (-M_2, M_1, 0) = \mathbf{e}_3 \times \mathbf{M}$。因此，这个流使$\mathbf{M}$绕第三轴转动，而$\lvert\mathbf{M}\rvert$不变。

::: figure fig:cano-angular {fig=c8-cano-angular width=0.95}
(a) $\mathbf{M}$的分量之间的括号。沿箭头方向的两个分量的括号是第三个分量，逆箭头方向的是第三个分量的相反数。(b) 球面$\lvert\mathbf{M}\rvert^2 = 46$和向量$\mathbf{M} = (6, -3, 1)$。$M_3$的流使$\mathbf{M}$沿圆周运动，方向为$\mathbf{e}_3 \times \mathbf{M} = (3, 6, 0)$。
:::

由泊松定理，空间中不存在恰好有两个$\mathbf{M}$的分量是积分的系统。若$M_1$和$M_2$是积分，则$M_3 = \{M_1, M_2\}$也是积分。

## 开普勒问题的代数

设$H = \frac1{2m}\lvert\mathbf{p}\rvert^2 - k/\lvert\mathbf{q}\rvert$，其中$m, k > 0$。@def:nwtn-runge-lenz的朗格-恩泽向量，取$\mathbf{x}' = \mathbf{p}/m$，为
$$ \mathbf{A} = \frac1m\,\mathbf{p} \times \mathbf{M} - k\frac{\mathbf{q}}{\lvert\mathbf{q}\rvert} . $$ {#eq:cano-lenz}
它在每条运动上都是常数（@thm:nwtn-runge-lenz）。椭圆属于$H < 0$。在开集$N_- = \{\mathbf{q} \ne \mathbf{0}, \; H < 0\}$上我们令
$$ \mathbf{D} = \sqrt{\frac{m}{-2H}}\;\mathbf{A} . $$ {#eq:cano-scaled-lenz}

::: proposition prop:cano-kepler-algebra (开普勒问题的积分)
在$\{\mathbf{q} \ne \mathbf{0}\}$上，
$$ \{M_i, A_j\} = \sum_k \varepsilon_{ijk}A_k , \qquad \{A_i, A_j\} = -\frac{2H}{m}\sum_k \varepsilon_{ijk}M_k . $$ {#eq:cano-lenz-brackets}
在$N_-$上，六个函数$M_i$、$D_i$是积分，它们线性无关，且
$$ \{M_i, M_j\} = \sum_k \varepsilon_{ijk}M_k , \quad \{M_i, D_j\} = \sum_k \varepsilon_{ijk}D_k , \quad \{D_i, D_j\} = \sum_k \varepsilon_{ijk}M_k . $$ {#eq:cano-so4}
它们的张成在括号下是李代数，同构于斜$4 \times 4$矩阵的李代数$\mathfrak{so}(4)$，即$SO(4)$的李代数。
:::

::: lean prop:cano-kepler-algebra
:::

你将在@exr:cano-kepler-algebra中证明这一点。空间的旋转只能解释$\mathbf{M}$。其余三个积分没有如此简单的来源（@prop:symn-not-from-space），因此人们称之为隐藏对称性。组合$\mathbf{B}^\pm = \frac12(\mathbf{M} \pm \mathbf{D})$将代数分开：由@eq:cano-so4
$$ \{B^\pm_i, B^\pm_j\} = \sum_k \varepsilon_{ijk}B^\pm_k , \qquad \{B^+_i, B^-_j\} = 0 . $$
它们是两个互相交换的、$\mathbf{M}$的代数副本。该陈述只涉及括号。它并未说明群$SO(4)$作用在整个$N_-$上。满足$\mathbf{M} = \mathbf{0}$的轨道在有限时间内进入中心，因此$H$的流在那里不完备。

::: check chk:cano-integrals
1. 用括号证明$H = \frac1{2m}(p_1^2 + p_2^2) + U(q^1 - q^2)$有积分$p_1 + p_2$。
2. 对于$H = \frac12(p_1^2 + p_2^2 + (q^1)^2 + (q^2)^2)$，设$f = p_1p_2 + q^1q^2$和$g = q^1p_2 - q^2p_1$。证明两者均为积分，并计算$\{f, g\}$。
3. 证明$\lvert\mathbf{D}\rvert^2 + \lvert\mathbf{M}\rvert^2 = mk^2/(-2H)$。使用$\lvert\mathbf{A}\rvert = ke$以及@eq:nwtn-p-e中关于$e$的公式。
:::
