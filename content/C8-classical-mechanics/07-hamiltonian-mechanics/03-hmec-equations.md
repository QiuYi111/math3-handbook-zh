---
title: 哈密顿方程
---

拉格朗日方程是关于$q(t)$的$n$个二阶方程。在变量$(q, p)$下，它们变为$2n$个一阶方程，且所有方程都由同一个函数给出。

## 哈密顿函数

::: definition def:hmec-hamiltonian-function (哈密顿函数)
设$L$是$Q$上的超正则拉格朗日量，$E$是它的能量函数（@def:lagm-energy-function）。$L$的**哈密顿函数**是$T^*Q$上的函数$H = E \circ (\mathbb{F}L)^{-1}$。在自然坐标系中
$$ H(q, p) = \sum_{i=1}^n p_iv^i - L(q, v) , \qquad \text{where } v \text{ solves } p = \frac{\partial L}{\partial v}(q, v) . $$ {#eq:hmec-hamiltonian}
若$L$依赖$t$，则$H$亦然。
:::

能量函数是$E = \sum v^i\,\partial L/\partial v^i - L$，因此两种描述一致。如果$v \mapsto L(q, v)$如@prop:hmec-legendre-involution所示是凸函数，则$p \mapsto H(q, p)$是它的Legendre变换。在这种情况下，$H$的变换会得到$L$。

对于一个自然系统 $p = Wv$ 和 $T = \frac12v \cdot Wv$。由 @ex:hmec-quadratic，
$$ H(q, p) = \tfrac12p \cdot W(q)^{-1}p + U(q) , \qquad H = T + U . $$ {#eq:hmec-natural}

::: pitfall pit:hmec-express (H 是 q 和 p 的函数)
只有在把$v$用它在$q$和$p$中的表达式代入后，公式$\sum p_iv^i - L$才给出$H$。求偏导数$\partial H/\partial q^i$时保持$p$不变，求偏导数$\partial L/\partial q^i$时保持$v$不变。对于$L = \frac12mr^2\theta'^2$，前者是$\partial H/\partial r = -p_\theta^2/(mr^3)$，后者是$mr\theta'^2 = p_\theta^2/(mr^3)$，两者符号相反。
:::

## 这些方程

::: theorem thm:hmec-hamilton-equations (哈密顿方程)
设$L$是定义在$Q$上的超正则拉格朗日量，可能依赖于$t$，其哈密顿函数为$H$。

1. $Q$中的曲线$q(t)$是$L$的运动，当且仅当$T^*Q$中的曲线$(q, p)(t) = \mathbb{F}L(q(t), q'(t))$在自然坐标系中满足**哈密顿方程**：
    $$ \frac{dq^i}{dt} = \frac{\partial H}{\partial p_i} , \qquad \frac{dp_i}{dt} = -\frac{\partial H}{\partial q^i} , \qquad i = 1, \dots, n . $$ {#eq:hmec-hamilton}
2. @eq:hmec-hamilton的每个解$(q, p)(t)$都具有这种形式。所以$q(t)$是一种运动，并且$p = \mathbb{F}L(q, q')$。
3. 沿每个解有$dH/dt = \partial H/\partial t$，并且在对应的点上有$\partial H/\partial t = -\partial L/\partial t$。特别地，如果$L$不依赖于$t$，则$H$沿每个解保持不变。
:::

::: proof
我们在自然坐标系下工作。映射$(t, q, v) \mapsto (t, q, \partial L/\partial v)$在它的像集上是光滑且双射的，其导数的行列式为$\det W \ne 0$。因此由@thm:inverse-function可知，它的逆映射是光滑的，且具有形式$(t, q, p) \mapsto (t, q, V(t, q, p))$。然后
$$ H = \sum_j p_jV^j - L(t, q, V) , \qquad p_j = \frac{\partial L}{\partial v^j}(t, q, V) . $$
我们求导。在每项求导中，含$V$导数的项都带有因子$p_j - \partial L/\partial v^j = 0$。剩下的部分是
$$ \frac{\partial H}{\partial p_i} = V^i , \qquad \frac{\partial H}{\partial q^i} = -\frac{\partial L}{\partial q^i} , \qquad \frac{\partial H}{\partial t} = -\frac{\partial L}{\partial t} , $$ {#eq:hmec-derivatives}
其中，$L$的导数在$(t, q, V)$处取值。

1. 设沿$q(t)$有$p(t) = \partial L/\partial v$。则$V = q'$，所以@eq:hmec-hamilton的前半部分对每条曲线$q(t)$都成立。后半部分说明沿曲线有$\frac{d}{dt}\partial L/\partial v^i = \partial L/\partial q^i$，而这些就是拉格朗日方程@eq:lagm-lagrange。
2. 设$(q, p)(t)$为一个解。前半部分说明$q' = V(t, q, p)$，所以$p = \mathbb{F}L(q, q')$。现在应用第1部分。
3. 由链式法则及@eq:hmec-hamilton，
    $$ \frac{dH}{dt} = \sum_i \Bigl( \frac{\partial H}{\partial q^i}\frac{\partial H}{\partial p_i} - \frac{\partial H}{\partial p_i}\frac{\partial H}{\partial q^i} \Bigr) + \frac{\partial H}{\partial t} = \frac{\partial H}{\partial t} . $$
    另一个说法见于@eq:hmec-derivatives。
:::

第三部分在新变量下是@thm:lagm-energy。如果$H$不包含$q^i$，那么后半部分立刻得到$p_i' = 0$：循环坐标对应的动量是一个一阶积分。

N4研究了开集$\mathbb{R}^{2n}$上的系统$\mathbf{x}' = J\nabla H(\mathbf{x})$，其中$J = \begin{pmatrix} 0 & I \\ -I & 0 \end{pmatrix}$（@def:lyap-hamiltonian）。当$\mathbf{x} = (q, p)$时，这些就是方程@eq:hmec-hamilton，其中$H$不依赖于$t$。N4直接采用了这些方程的形式。现在我们知道了它的来历：每个不依赖于$t$的超正则拉格朗日量，在每一个自然坐标系中都给出这样一个系统。

::: example ex:hmec-pendulum (从 L 到 H 的单摆)
设$\nu > 0$为质量为$m$、长度为$\ell$的单摆小角度摆动的角频率。则$L = \frac12m\ell^2q'^2 + m\ell^2\nu^2\cos q$，如同@ex:lagm-pendulum，因为重力加速度为$\ell\nu^2$。我们分四步计算。

1. 动量是$p = m\ell^2q'$，即关于支点的角动量。
2. 反过来是$q' = p/(m\ell^2)$。
3. 所以 $H = pq' - L = \dfrac{p^2}{2m\ell^2} - m\ell^2\nu^2\cos q$。
4. 哈密顿方程是$q' = p/(m\ell^2)$和$p' = -m\ell^2\nu^2\sin q$。两式合起来给出$q'' = -\nu^2\sin q$。取$\nu = 1$作为时间单位时，这就是@eq:nwtn-pendulum。

我们以$1/\nu$为时间单位，以$m\ell^2\nu$为动量单位，以$m\ell^2\nu^2$为能量单位。那么$H = \frac12p^2 - \cos q$，其中$q' = p$和$p' = -\sin q$成立。这就是@fig:hmec-opening中的系统。
:::

::: example ex:hmec-time (一个依赖于时间的拉格朗日量)
设$L = e^{ct}\bigl( \frac12mv^2 - U(q) \bigr)$在直线上，其中$m > 0$和$c > 0$为常数。则$p = e^{ct}mv$和
$$ H = e^{-ct}\frac{p^2}{2m} + e^{ct}U(q) . $$ {#eq:hmec-time}
哈密顿方程是$q' = e^{-ct}p/m$和$p' = -e^{ct}U'(q)$。消去$p$，得到$mq'' = -U'(q) - cmq'$。这是一个受摩擦力的质点。所以摩擦力也可以有哈密顿函数，但$H$依赖于时间，而$p$不是$mv$。能量$\frac12mv^2 + U$是$e^{-ct}H$，并且随着质点运动而减小。
:::

::: check chk:hmec-equations
1. 求解哈密顿方程，使用$H = \frac12(p^2 + \nu^2q^2)$、$q(0) = a$和$p(0) = 0$。$(q, p)$沿哪条曲线运动，方向如何？
2. 直线上哪个函数$L(q, v)$在$v$中的变换是$H = \frac34\lvert p\rvert^{4/3} + U(q)$？这个$L$是正则的吗？
3. 设$H(q, p)$不依赖于$t$，且$z_*$是一个静止状态。是否每个从$z_*$附近出发的解，当$t \to \infty$时都趋于$z_*$？
:::
