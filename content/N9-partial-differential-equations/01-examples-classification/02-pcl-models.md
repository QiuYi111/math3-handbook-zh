---
title: 模型方程
---

本卷的核心是四个方程。每个方程都来自一条守恒定律和一条通量定律。

## 守恒定律

一个数量通过一个开集$U \subseteq \mathbb{R}^3$扩散，其密度为$u(x, t)$，即单位体积内的数量。通量$\mathbf{F}(x, t)$是一个向量场：在单位时间内，数量$\mathbf{F} \cdot \nu$以单位法向量$\nu$穿过单位面积。源使得单位体积内每单位时间的数量增加$f(x, t)$。平衡定律适用于每一个闭合盒子$Q \subseteq U$。盒子$Q$内的数量变化仅由穿过盒子$\partial Q$的流动和源引起：
$$ \frac{d}{dt} \int_Q u \, dx = - \int_{\partial Q} \mathbf{F} \cdot \nu \, dS + \int_Q f \, dx . $$ {#eq:pcl-balance}
这里$\nu$是外法向量，因此$\mathbf{F} \cdot \nu > 0$表示损失（@fig:pcl-balance）。

::: figure fig:pcl-balance {fig=n9-pcl-balance width=0.7}
从$x$到$x + h$之间盒子内的平衡，对应沿$x$轴的$F$流。$F(x)$从左边流入，$F(x + h)$从右边流出，源项增加$f$。
:::

::: proposition prop:pcl-balance (（守恒定律的微分形式）) with a time derivative under the integral over all boxes"}
设$J$为开区间。设$u$和$u_t$在$U \times J$上连续，$f$连续。设$\mathbf{F}(\cdot, t)$在$U$上属于$C^1$类，且$\operatorname{div} \mathbf{F}$在$U \times J$上连续。则@eq:pcl-balance对所有闭盒子$Q \subseteq U$和所有$t \in J$成立，当且仅当
$$ u_t + \operatorname{div} \mathbf{F} = f \qquad \text{on } U \times J . $$ {#eq:pcl-balance-pde}
:::

::: proof
固定一个盒子$Q$，取$t \in J$。在紧集$Q \times [t - \eta, t + \eta] \subseteq U \times J$上，函数$u_t$一致连续。由中值定理，$u$关于$t$的差商在$Q$上一致趋于$u_t$。因此$\frac{d}{dt} \int_Q u \, dx = \int_Q u_t \, dx$。由@thm:gauss-general，得$\int_{\partial Q} \mathbf{F} \cdot \nu \, dS = \int_Q \operatorname{div} \mathbf{F} \, dx$。因此@eq:pcl-balance正是命题$\int_Q (u_t + \operatorname{div} \mathbf{F} - f) \, dx = 0$。若@eq:pcl-balance-pde成立，则结论成立。反之，被积函数连续，且它在每个盒子上的积分都是$0$，因此由@lem:sg-zero-integral知它为$0$。
:::

该证明对每一维$n$都成立，第三章给出了散度定理在$\mathbb{R}^n$中的形式。当$n = 1$时，它只用到$\int_a^b F_x \, dx = F(b) - F(a)$。当$f = 0$时，方程@eq:pcl-balance-pde就是连续性方程。第二条定律必须给出通量。

## 通量的四种定律

在输运中，流体以恒定速度$b \in \mathbb{R}^n$携带物质。则$\mathbf{F} = u b$，且
$$ u_t + b \cdot \nabla u = 0 . $$ {#eq:pcl-transport}
对于$g \in C^1(\mathbb{R}^n)$，函数$u(x, t) = g(x - bt)$由链式法则可知是它的解。图形平移，形状不变。

对于热量，设$T(x, t)$为温度。单位体积的热量是$\kappa T$，其中$\kappa > 0$是材料的常数。傅里叶定律指出，热量从高温流向低温，其流量与温度梯度成正比：$\mathbf{F} = -\lambda \nabla T$，其中$\lambda > 0$为常数[@fourier1822]。由于$\operatorname{div} \nabla T = \Delta T$，平衡定律给出$\kappa T_t = \lambda \Delta T$。结合$k = \lambda/\kappa$和$u = T$，这就是热传导方程。
$$ u_t = k \, \Delta u . $$ {#eq:pcl-heat}

对于波，一根弦的单位长度质量为$\rho$，张力为$\tau$，两者均为常数，$u(x, t)$为其微小位移。平衡式中的量是动量，其密度为$\rho u_t$。在$x$右侧的弦段对左侧部分施加竖直方向的力$\tau u_x(x, t)$，只要斜率较小即可。因此，向右的动量通量为$-\tau u_x$，平衡定律给出$\rho u_{tt} = \tau u_{xx}$。代入$c = \sqrt{\tau/\rho}$后得$u_{tt} = c^2 u_{xx}$。膜的通量为$-\tau \nabla u$，在$n$变量下，波动方程为
$$ u_{tt} = c^2 \Delta u . $$ {#eq:pcl-wave}

在平衡状态下，一个不随时间变化的温度满足拉普拉斯方程。
$$ \Delta u = 0 , $$ {#eq:pcl-laplace}
其解是调和函数。当源$f$不随时间变化时，方程是$-\Delta u = f$，即泊松方程（当$k = 1$时）。

这些物理术语给出了这类方程的直观提示。本卷中的证明都不使用它们。

::: example ex:pcl-models-check (模型方程的解)
在平面中，$x^2 - y^2$和$e^x \cos y$是调和的：二阶导数为$2$和$-2$，且$e^x \cos y$和$-e^x \cos y$。对于每一个$a \in \mathbb{R}$，函数$e^{-k a^2 t} \sin ax$满足$u_t = k u_{xx}$，因为两边都是$-k a^2 u$。函数$\sin(ax) \cos(act)$满足$u_{tt} = c^2 u_{xx}$，因为两边都是$-a^2 c^2 u$。因此，在热方程中，正弦函数会以更大的$|a|$更快地趋于$0$，而在波动方程中，它会始终振荡。
:::

## 方程图

还有三个常用名称。Burgers 方程$u_t + u u_x = 0$是一种输运方程，其速度就是未知函数本身；第10章说明它的解可能发生断裂。平板方程$u_{tt} + \Delta^2 u = 0$（其中$\Delta^2 u = \Delta(\Delta u)$）的阶为$4$。Schrödinger 方程$i u_t + \Delta u = 0$的解是复值的，其中$|u|^2$是概率密度。@fig:pcl-map汇总了这些方程。

::: figure fig:pcl-map {fig=n9-pcl-map width=0.95}
本节的方程。行表示阶数，列表示类型，来自第1.3节。三种类型对应于二阶实方程，因此最后一列用于其他情况。
:::

::: check chk:pcl-models
1. 一条河以速度$b$携带盐分，盐分也以通量$-k \nabla u$扩散。密度$u$满足哪个方程？
2. 对于哪些数$a$和$b$，$e^{at} \sin bx$是$u_t = 3 u_{xx}$的解？
3. 在守恒定律中，为什么含$\mathbf{F} \cdot \nu$的项带负号？
:::
