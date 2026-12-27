---
title: 拉格朗日方程
---

达朗贝尔原理给出关于 $n$ 个坐标的 $n$ 个方程。按这种形式，每个方程都需要每个点的加速度。拉格朗日发现，只需要动能和势能就足够了 [@lagrange1788]。

## 从原理到方程

设已知力有势能 $\mathbf{F} = -\nabla U(\mathbf{x}, t)$，其梯度在 $\mathbf{x}$ 中取。设 $\mathbf{x} = \mathbf{X}(q, t)$，其中对每个固定的 $t$，映射 $\mathbf{X}(\cdot, t)$ 是 $Q_t$ 的一个图表的逆。对于不随时间移动的约束，$\mathbf{X}$ 不依赖于 $t$。运动 $q(t)$ 的速度是 $\mathbf{x}' = \mathbf{V}(q, q', t)$，其中
$$ \mathbf{V}(q, v, t) = \sum_{i=1}^n v^i \frac{\partial\mathbf{X}}{\partial q^i}(q, t) + \frac{\partial\mathbf{X}}{\partial t}(q, t) . $$ {#eq:lagm-velocity}
所以动能变成函数$T(q, v, t) = \frac12\mathbf{V} \cdot m\mathbf{V}$，势能变成函数$U(q, t) = U(\mathbf{X}(q, t), t)$。这里$q$和$v$是$2n$个独立变量。

::: proposition prop:lagm-lagrange-equations (拉格朗日方程)
设 $L(q, v, t) = T(q, v, t) - U(q, t)$。对每条光滑曲线 $q(t)$ 和 $\mathbf{x}(t) = \mathbf{X}(q(t), t)$，
$$ (m\mathbf{x}'' + \nabla U) \cdot \frac{\partial\mathbf{X}}{\partial q^i} = \frac{d}{dt}\frac{\partial L}{\partial v^i}(q, q', t) - \frac{\partial L}{\partial q^i}(q, q', t) , \qquad i = 1, \dots, n . $$ {#eq:lagm-identity}
所以$\mathbf{x}(t)$是一个具有理想约束的运动，当且仅当$q(t)$成立。
$$ \frac{d}{dt}\frac{\partial L}{\partial v^i}(q, q', t) = \frac{\partial L}{\partial q^i}(q, q', t) , \qquad i = 1, \dots, n . $$ {#eq:lagm-lagrange}
:::

::: proof
策略：两个恒等式将导数从$\mathbf{x}''$移到$T$。

由@eq:lagm-velocity，$\partial\mathbf{V}/\partial v^i = \partial\mathbf{X}/\partial q^i$。此外，在曲线上，
$$ \frac{d}{dt}\frac{\partial\mathbf{X}}{\partial q^i} = \sum_j \frac{\partial^2\mathbf{X}}{\partial q^j \partial q^i}(q^j)' + \frac{\partial^2\mathbf{X}}{\partial t \, \partial q^i} = \frac{\partial\mathbf{V}}{\partial q^i}(q, q', t) . $$
所以$\partial T/\partial v^i = m\mathbf{x}' \cdot \partial\mathbf{X}/\partial q^i$和$\partial T/\partial q^i = m\mathbf{x}' \cdot \partial\mathbf{V}/\partial q^i$，以及乘积法则得
$$ \frac{d}{dt}\frac{\partial T}{\partial v^i} = m\mathbf{x}'' \cdot \frac{\partial\mathbf{X}}{\partial q^i} + m\mathbf{x}' \cdot \frac{\partial\mathbf{V}}{\partial q^i} = m\mathbf{x}'' \cdot \frac{\partial\mathbf{X}}{\partial q^i} + \frac{\partial T}{\partial q^i} . $$
由链式法则得$\nabla U \cdot \partial\mathbf{X}/\partial q^i = \partial U/\partial q^i$，以及$\partial U/\partial v^i = 0$。将两个结果相加得到@eq:lagm-identity。最后一条陈述是@thm:lagm-dalembert的第3部分，在移动约束的每个固定时刻成立。
:::

::: lean prop:lagm-lagrange-equations
:::

方程 @eq:lagm-lagrange 是**拉格朗日方程**。它们不需要约束力，也不需要加速度。如果有其他没有势能的力 $\mathbf{F}_1$ 作用，同样的证明会把 $\mathbf{F}_1 \cdot \partial\mathbf{X}/\partial q^i$ 放到右边。

这个方法分四步。选坐标 $q$。先写出位置，再写速度，然后计算 $T$ 和 $U$。令 $L = T - U$。每个坐标写一个方程。

## 四个系统

::: example ex:lagm-pendulum (摆动)
由 $\mathbf{X}(q) = \ell(\sin q, -\cos q)$ 得 $\mathbf{x}' = \ell q'(\cos q, \sin q)$。所以
$$ L = \frac12 m\ell^2 v^2 + mg\ell\cos q , \qquad \frac{d}{dt}(m\ell^2 q') = -mg\ell\sin q , \qquad q'' = -\frac{g}{\ell}\sin q . $$
这是第一章的方程。杆的张力从未出现。
:::

::: example ex:lagm-double-pendulum (双摆)
设两个质量都是 $m$，两根杆长都是 $\ell$。由 @eq:lagm-pendulum-charts，$\mathbf{x}_1' = \ell\theta_1'(\cos\theta_1, \sin\theta_1)$ 和 $\mathbf{x}_2' = \mathbf{x}_1' + \ell\theta_2'(\cos\theta_2, \sin\theta_2)$。这两个单位向量的夹角为 $\theta_1 - \theta_2$，所以
$$ \begin{aligned} T &= \tfrac12 m\lvert\mathbf{x}_1'\rvert^2 + \tfrac12 m\lvert\mathbf{x}_2'\rvert^2 = m\ell^2\bigl( \theta_1'^2 + \tfrac12\theta_2'^2 + \theta_1'\theta_2'\cos(\theta_1 - \theta_2) \bigr) , \\ U &= -mg\ell(2\cos\theta_1 + \cos\theta_2) . \end{aligned} $$
把 $L$ 除以 $m\ell^2$，这不改变方程，并选择时间单位使 $g/\ell = 1$：
$$ L = \theta_1'^2 + \tfrac12\theta_2'^2 + \theta_1'\theta_2'\cos(\theta_1 - \theta_2) + 2\cos\theta_1 + \cos\theta_2 . $$ {#eq:lagm-double-l}
设 $\Delta = \theta_1 - \theta_2$。对于 $\theta_1$我们有
$$ \frac{d}{dt}\bigl( 2\theta_1' + \theta_2'\cos\Delta \bigr) = 2\theta_1'' + \theta_2''\cos\Delta - \theta_2'(\theta_1' - \theta_2')\sin\Delta , \qquad \frac{\partial L}{\partial\theta_1} = -\theta_1'\theta_2'\sin\Delta - 2\sin\theta_1 . $$
$\theta_1'\theta_2'\sin\Delta$的乘积相消。$\theta_2$的方程类似，两者一起
$$ \begin{aligned} 2\theta_1'' + \cos\Delta \, \theta_2'' &= -\sin\Delta \, \theta_2'^2 - 2\sin\theta_1 , \\ \cos\Delta \, \theta_1'' + \theta_2'' &= \sin\Delta \, \theta_1'^2 - \sin\theta_2 . \end{aligned} $$ {#eq:lagm-double-equations}
小角度时，这些是线性方程 $2\theta_1'' + \theta_2'' = -2\theta_1$ 和 $\theta_1'' + \theta_2'' = -\theta_2$。取 $\theta_2 = \mp\sqrt2\,\theta_1$ 时，它们的解对应频率 $\sqrt{2 \pm \sqrt2}$，即 $1.847759$ 和 $0.765367$。第四章对每个平衡位置求出这类频率。
:::

::: example ex:lagm-spherical-pendulum (球面单摆)
在@eq:lagm-pendulum-charts的$\theta, \varphi$坐标系中，向量$\partial\mathbf{X}/\partial\theta$与$\partial\mathbf{X}/\partial\varphi$互相垂直，长度分别为$\ell$和$\ell\sin\theta$。所以
$$ L = \tfrac12 m\ell^2\bigl( \theta'^2 + \sin^2\theta \, \varphi'^2 \bigr) + mg\ell\cos\theta , $$ {#eq:lagm-spherical-l}
拉格朗日方程是
$$ \theta'' = \sin\theta\cos\theta \, \varphi'^2 - \frac{g}{\ell}\sin\theta , \qquad \frac{d}{dt}\bigl( m\ell^2\sin^2\theta \, \varphi' \bigr) = 0 . $$ {#eq:lagm-spherical}
角度$\varphi$不出现在$L$中，因此量$m\ell^2\sin^2\theta \, \varphi'$是常数。它是关于竖直轴的角动量。第五章说明，$L$的每一个对称性都会产生这样的常数。
:::

::: example ex:lagm-hoop-equation (转动的环上的小珠)
一颗小珠在半径为 $R$ 的光滑环上滑动，电机使环绕其竖直直径以恒定速率 $\Omega$ 转动。以 $q$ 表示从最低点量起的角度，
$$ \mathbf{X}(q, t) = R(\sin q\cos\Omega t, \sin q\sin\Omega t, -\cos q) . $$
这个约束在运动。速度包含沿环的分量 $Rq'$ 和垂直于环的分量 $R\Omega\sin q$，所以
$$ L = \tfrac12 mR^2\bigl( v^2 + \Omega^2\sin^2 q \bigr) + mgR\cos q , \qquad q'' = \Omega^2\sin q\cos q - \frac{g}{R}\sin q . $$ {#eq:lagm-hoop}
当 $\Omega = 0$ 时，这就是一个单摆。@sec:lagm-rotating 求出快速转动的环的新的平衡位置。
:::

::: check chk:lagm-equations
1. 质量为 $m$ 的质点在平面内运动，具有 $U = U(r)$。将 $L$ 写成极坐标形式 $(r, \theta)$，并求拉格朗日方程。
2. 在 @ex:lagm-double-pendulum 中，检验 @eq:lagm-double-equations 中关于 $\theta_2$ 的方程。
3. 在 @ex:lagm-spherical-pendulum 中，摆球初始满足 $\varphi' = 0$ 和 $\theta \ne 0$。由此得到什么运动？
:::
