---
title: 精确方程
---

许多一阶方程最终化为如下形式
$$ M(t, y) + N(t, y) \, y' = 0 , $$ {#eq:foe-mn-form}
常写作$M \, dt + N \, dy = 0$。当$N \ne 0$时，这化为$y' = -M/N$，是一个标准形式的方程@eq:foe-normal-form。形式@eq:foe-mn-form有一个优点：数对$(M, N)$是$(t, y)$平面上的一个向量场，N2中的保守场理论适用于它。

假设$F(t, y)$是$C^1$类函数，且$y$是可导函数。由链式法则，
$$ \frac{d}{dt} F(t, y(t)) = F_t(t, y(t)) + F_y(t, y(t)) \, y'(t) . $$ {#eq:foe-chain}
若$F_t = M$和$F_y = N$成立，则右边就是@eq:foe-mn-form的左边。因此该方程说明$F$沿解是常数。

::: definition def:foe-exact (精确方程)
设 $U$ 是平面的一个开集，且 $M, N \colon U \to \mathbb{R}$ 连续。方程 $M + N y' = 0$ 在 $U$ 上是**恰当方程**，当且仅当存在一个属于 $C^1$ 类的函数 $F \colon U \to \mathbb{R}$，使得
$$ F_t = M \qquad\text{and}\qquad F_y = N \qquad \text{on } U . $$
这样的函数$F$是该方程的势函数。
:::

::: lean def:foe-exact
:::

在N2的语言中，若场$(M, N)$是保守场，则$F$是它的势函数（@def:conservative-field）。解位于势函数的等值曲线之上。

::: proposition prop:foe-exact-levels (精确方程的解)
$M + N y' = 0$在$U$上是恰当的，其势函数为$F$。

1. 一个在区间$J$上可导的函数$y$，其图像位于$U$中，当且仅当$F(t, y(t))$在$J$上为常数时，该函数满足方程。
2. 设 $(t_0, y_0) \in U$ 与 $N(t_0, y_0) \ne 0$。存在包含 $t_0$ 的开区间 $I$，在此区间内恰有一个解 $y$ 满足 $I$ 且 $y(t_0) = y_0$。其图像为水平集 $F = F(t_0, y_0)$ 在接近 $(t_0, y_0)$ 处的部分。
:::

::: proof
第1部分由@eq:foe-chain推出：$t \mapsto F(t, y(t))$的导数是$M + N y'$，并且区间上的一个函数是常数，当且仅当它的导数为零。对于第2部分，将隐函数定理（@thm:implicit-function-two-variables）应用于$G = F - F(t_0, y_0)$，其中$G_y(t_0, y_0) = N(t_0, y_0) \ne 0$。该定理给出区间$I \ni t_0$和$K \ni y_0$，以及一个$C^1$函数$\varphi \colon I \to K$，使得$I \times K$中的水平集是$\varphi$的图像。由第1部分，$\varphi$是一个解。如果$y$是第二个解，满足$y(t_0) = y_0$，那么当$t$在$t_0$附近取值时，$y(t) \in K$成立；由第1部分可得$F(t, y(t)) = F(t_0, y_0)$。因此在$t_0$附近，$y(t) = \varphi(t)$。
:::

::: lean prop:foe-exact-levels
:::

唯一性的证明没有用到利普希茨条件。它用到了势函数，这是一个守恒量。第三章把这样的函数称为首次积分，并用这种方法求单摆的轨道。

## 精确性检验

若方程是恰当的，且$F$属于类$C^2$，则$M_y = F_{ty}$与$N_t = F_{yt}$成立，且二者相等。在星形域上，此结论成立其逆命题也成立。

::: theorem thm:foe-exact-test (精确性检验)
设$U$是平面上的一个开集，且为星形区域，例如圆盘或开矩形，设$M$和$N$在$U$上属于类$C^1$。方程$M + N y' = 0$在$U$上是恰当的，当且仅当
$$ \frac{\partial M}{\partial y} = \frac{\partial N}{\partial t} \qquad \text{on } U . $$ {#eq:foe-exact-test}
:::

::: proof
假设方程是恰当的，势函数为$F$。则$F_t = M$和$F_y = N$属于类$C^1$，因此$F$属于类$C^2$，而施瓦茨定理（@thm:schwarz）给出$M_y = F_{ty} = F_{yt} = N_t$。反之，假设@eq:foe-exact-test成立。则$(M, N)$是$U$上的闭场（@def:closed-field）。由庞加莱引理（@thm:poincare-lemma），星形集上的闭场是保守的。该场的势就是方程的势。
:::

在包含点$(t_0, y_0)$的矩形内，势函数有一个更简单的表达式。沿从$(t_0, y_0)$到$(t, y_0)$的水平线段积分$M$，然后沿从$(t, y_0)$到$(t, y)$的垂线段积分$N$：
$$ F(t, y) = \int_{t_0}^{t} M(s, y_0) \, ds + \int_{y_0}^{y} N(t, s) \, ds . $$ {#eq:foe-rectangle-potential}
@exr:foe-exact-test-proof证明了$F_t = M$和$F_y = N$。

::: example ex:foe-exact-cubic (精确方程)
考虑整个平面上的$(2ty + 1) + (t^2 + 3y^2) y' = 0$。这里$M_y = 2t = N_t$，所以该方程是恰当的。公式@eq:foe-rectangle-potential结合$(t_0, y_0) = (0, 0)$得到
$$ F(t, y) = \int_0^t 1 \, ds + \int_0^y (t^2 + 3s^2) \, ds = t + t^2 y + y^3 . $$
具有$y(0) = 1$的解满足$t^2 y + t + y^3 = 1$。对每个$t$，函数$y \mapsto t + t^2 y + y^3$严格递增，从$-\infty$到$\infty$。因此，每条等值线都是定义在整个$t$轴上的一个函数的图像，如@fig:foe-exact-levels所示。等值线$F = 0$经过原点，在此处$N = 0$。该点的切线是竖直的，函数在$t = 0$处不可导。其他等值线都不经过原点，在整个直线上给出解。
:::

::: figure fig:foe-exact-levels {fig=n4-foe-exact-levels width=0.8}
势函数@ex:foe-exact-cubic的等值线$t^2 y + t + y^3 = C$（其中$C = -3, \dots, 3$），灰色为斜率场$-M/N$。等值线$C = 1$（强调色）是满足$y(0) = 1$的解。等值线$C = 0$在原点的切线竖直，在此处$N = 0$。
:::

::: pitfall pit:foe-exact-local (这个测试是局部的)
在非星形集上，判别法可能在方程并不恰当时也成立。在去掉原点的平面上，取
$$ M = \frac{-y}{t^2 + y^2} , \qquad N = \frac{t}{t^2 + y^2} , $$
N2的角度场（@def:angle-field）。则$M_y = N_t$，但该场在穿孔平面上没有势函数，因为它在单位圆上的积分为$2\pi$。在每个半平面上，方程都是恰当的。在$t > 0$上，势函数是极角$\arctan(y/t)$，解是射线$y = ct$。定理在每个星形区域内给出势函数，但这些区域不必拼合在一起。
:::

## 积分因子

一个不精确的方程在乘以某个函数后可以变为精确方程。一个没有零点的函数$\mu$是$M + N y' = 0$的积分因子，如果$\mu M + \mu N y' = 0$是精确的。两个方程具有相同的解，因为$\mu \ne 0$。对于线性方程，这是N1的积分因子。一般情况下，$\mu$必须满足$(\mu M)_y = (\mu N)_t$，这是一个关于$\mu$的偏微分方程，其难度不亚于原方程。两种情形比较简单：$\mu$仅依赖于$t$，或仅依赖于$y$。

::: proposition prop:foe-integrating-factor (单变量积分因子)
设$M$和$N$在开矩形$U$上属于类$C^1$。

1. 若在$U$上$N \ne 0$，且$(M_y - N_t)/N = p(t)$只依赖于$t$，则积分因子是$\mu(t) = e^{P(t)}$，其中$P' = p$。
2. 若在$U$上$M \ne 0$，且$(N_t - M_y)/M = q(y)$只依赖于$y$，则积分因子是$\mu(y) = e^{Q(y)}$，其中$Q' = q$。
:::

::: proof
在情况1中，$\mu$与$y$无关，且$\mu' = p \mu$。因此
$$ (\mu M)_y = \mu M_y , \qquad (\mu N)_t = \mu' N + \mu N_t = \mu \big( (M_y - N_t) + N_t \big) = \mu M_y . $$
两者相等，且@thm:foe-exact-test适用于矩形。情况2是将$t$和$y$的角色互换后的相同计算：$(\mu M)_y = \mu' M + \mu M_y = \mu (N_t - M_y) + \mu M_y = \mu N_t = (\mu N)_t$。
:::

::: example ex:foe-linear-exact (线性方程)
线性方程$y' + a(t) y = b(t)$是$M + N y' = 0$，其中$M = a(t) y - b(t)$，$N = 1$。这里$(M_y - N_t)/N = a(t)$，所以$\mu = e^{A(t)}$，其中$A' = a$，即N1的积分因子。乘以该因子后，势函数为$F = e^{A(t)} y - \int e^{A(t)} b(t) \, dt$，而$F = C$就是公式@eq:foe-linear-solution。
:::

::: example ex:foe-mu-t (t 的因子)
对$t > 0$和$y > 0$，考虑$(3ty + y^2) + (t^2 + ty) y' = 0$。此时$M_y = 3t + 2y$，$N_t = 2t + y$，所以该方程不恰当。但是
$$ \frac{M_y - N_t}{N} = \frac{t + y}{t(t + y)} = \frac{1}{t} , $$
所以 $\mu = e^{\ln t} = t$。方程 $(3t^2 y + t y^2) + (t^3 + t^2 y) y' = 0$是恰当的，其势函数为 $F = t^3 y + \tfrac12 t^2 y^2$。其解满足 $t^3 y + \tfrac12 t^2 y^2 = C$。这是关于 $y$的二次方程，其正根为 $y = -t + \sqrt{t^2 + 2C/t^2}$。
:::

欧拉深入研究了积分因子，并为许多类方程求出了积分因子（见注释）。在满足$N \ne 0$的点附近，积分因子总是存在。若$F$是$C^1$函数，且满足$F_y \ne 0$，并且这个条件沿每条解保持不变，则@eq:foe-chain给出$F_t = F_y M/N$，所以$\mu = F_y/N$是一个积分因子。但要找到$F$，必须先解方程，因此这个事实并不给出求解方法。

::: check chk:foe-exact
1. $(y \cos t + 2t) + (\sin t - 1) y' = 0$是恰当方程吗？如果是，求其势函数。
2. 求微分方程 $y + (2t - y e^y) y' = 0$ 的积分因子 $\mu(y)$。
3. 为什么满足$y(0) = 1$的@ex:foe-exact-cubic的解对所有$t$都存在？
:::
