---
title: 曲面片上的斯托克斯定理
---

设$R = [a, b] \times [c, d]$是$uv$平面内的矩形，设$\mathbf{r}$将$R$映射到空间中。按正向边界规则，@def:positively-oriented-boundary的正向边界$\partial R$依次沿着$R$的四条边。它的像是空间中的一条闭曲线，
$$ \mathbf{r}(\partial R) : \quad \text{the four curves } \mathbf{r}(u, c), \ \mathbf{r}(b, v), \ \mathbf{r}(u, d), \ \mathbf{r}(a, v) , $$
$u$在第一条边上递增，$v$在第二条边上递增，$u$在第三条边上递减，$v$在第四条边上递减。我们称它为曲面片的[边界曲线]{.idx}。@fig:sg-stokes-patch画出了一个曲面片、它的边界曲线和它的法向量$\mathbf{N} = \mathbf{r}_u \times \mathbf{r}_v$。如果你沿着边界曲线走，头朝向$\mathbf{N}$的方向，曲面就在你的左边。这就是[右手定则]{.idx}：当右手的四指沿边界曲线弯曲时，拇指指向$\mathbf{N}$的方向。

::: figure fig:sg-stokes-patch {fig=n2-stokes-patch width=0.95}
(a) 矩形$R = [0, 1] \times [0, 1]$及其正向边界。(b) 它在曲面片映射$\mathbf{r}(u, v) = (u, v, 0.3 + 0.4 \sin(2.5u) \cos(2v))$下的像，边界曲线$\mathbf{r}(\partial R)$及由$\partial R$得到的箭头，以及点$\mathbf{r}(0.5, 0.5)$处的法向量$\mathbf{N} = \mathbf{r}_u \times \mathbf{r}_v$。按右手定则，两者的方向一致。
:::

## 定理

::: lemma lem:sg-curl-antisymmetric (旋度与导数)
设$\mathbf{F}$在开集$U \subseteq \mathbb{R}^3$上属于$C^1$类，$J = D\mathbf{F}(\mathbf{x})$是它在$U$中一点$\mathbf{x}$处的雅可比矩阵，并设$\mathbf{c} = \operatorname{curl} \mathbf{F}(\mathbf{x})$。那么对$\mathbb{R}^3$中的任意向量$\mathbf{w}$、$\mathbf{v}$和$\mathbf{u}$，
$$ (J - J^{\mathsf{T}}) \mathbf{w} = \mathbf{c} \times \mathbf{w} , \qquad \mathbf{v} \cdot J \mathbf{u} - \mathbf{u} \cdot J \mathbf{v} = \mathbf{c} \cdot (\mathbf{u} \times \mathbf{v}) . $$
:::

::: proof
矩阵$J$在第$i$行第$j$列的元素是$\partial F_i / \partial x_j$。向量$(J - J^{\mathsf{T}}) \mathbf{w}$的第一个坐标是
$$ (P_y - Q_x) w_2 + (P_z - R_x) w_3 = c_2 w_3 - c_3 w_2 , $$
$\mathbf{c} \times \mathbf{w}$的第一个坐标。其余两个坐标是把字母循环换位后同样计算出来的。对于第二个公式，$\mathbf{v} \cdot J\mathbf{u} - \mathbf{u} \cdot J\mathbf{v} = \mathbf{v} \cdot J\mathbf{u} - \mathbf{v} \cdot J^{\mathsf{T}}\mathbf{u} = \mathbf{v} \cdot (\mathbf{c} \times \mathbf{u})$。根据第一卷中三重积的法则（A1的@prop:triple-product），它等于$\mathbf{c} \cdot (\mathbf{u} \times \mathbf{v})$。
:::

::: lean lem:sg-curl-antisymmetric
:::

::: theorem thm:stokes-patch (曲面片上的斯托克斯定理) {lean="none: the proof needs the line integral pulled back to the rectangle and the symmetry of the second derivatives of r, and it is long"}
设$R = [a, b] \times [c, d]$，设$\mathbf{r}$是从包含$R$的开集到$\mathbb{R}^3$的$C^2$类映射。设$\mathbf{F}$是包含$\mathbf{r}(R)$的开集$U$上的$C^1$类向量场。则
$$ \oint_{\mathbf{r}(\partial R)} \mathbf{F} \cdot d\mathbf{r} = \iint_R \operatorname{curl} \mathbf{F}\big( \mathbf{r}(u, v) \big) \cdot \big( \mathbf{r}_u \times \mathbf{r}_v \big) \, du \, dv . $$ {#eq:sg-stokes-patch}
如果$\mathbf{r}$是$R$上的一个正则曲面片，像为$S$，那么等号右边是@def:flux-integral通过该曲面的通量$\iint_S \operatorname{curl} \mathbf{F} \cdot d\mathbf{S}$。
:::

公式@eq:sg-stokes-patch是**斯托克斯定理**。证明将线积分移回矩形区域，应用格林定理，再计算链式法则中出现的标量旋度。

::: proof
在包含$R$的开集上定义两个函数：
$$ p(u, v) = \mathbf{F}\big( \mathbf{r}(u, v) \big) \cdot \mathbf{r}_u(u, v) , \qquad q(u, v) = \mathbf{F}\big( \mathbf{r}(u, v) \big) \cdot \mathbf{r}_v(u, v) . $$
它们属于 $C^1$ 类，因为 $\mathbf{F}$ 属于 $C^1$ 类，而 $\mathbf{r}$ 属于 $C^2$ 类。

首先处理线积分。设$t \mapsto (u(t), v(t))$沿$\partial R$的一条边移动。由链式法则（@thm:chain-rule-rn），它的像$t \mapsto \mathbf{r}(u(t), v(t))$的速度为$\mathbf{r}_u u' + \mathbf{r}_v v'$。所以
$$ \mathbf{F}(\mathbf{r}) \cdot \frac{d}{dt} \mathbf{r}\big( u(t), v(t) \big) = p \, u' + q \, v' , $$
而向量场$\mathbf{F}$沿这条边的像的线积分，等于平面向量场$(p, q)$沿这条边的线积分。把四条边加起来，得到
$$ \oint_{\mathbf{r}(\partial R)} \mathbf{F} \cdot d\mathbf{r} = \int_{\partial R} p \, du + q \, dv . $$

接下来，矩形上的格林公式（@thm:green-rectangle）将此式化为 $\iint_R (q_u - p_v) \, du \, dv$。我们计算被积函数。写出 $J = D\mathbf{F}(\mathbf{r}(u, v))$。由链式法则以及点积的乘积法则，
$$ q_u = J\mathbf{r}_u \cdot \mathbf{r}_v + \mathbf{F}(\mathbf{r}) \cdot \mathbf{r}_{vu} , \qquad p_v = J\mathbf{r}_v \cdot \mathbf{r}_u + \mathbf{F}(\mathbf{r}) \cdot \mathbf{r}_{uv} . $$
映射$\mathbf{r}$属于类别$C^2$，因此由施瓦茨定理（@thm:schwarz）可知$\mathbf{r}_{uv} = \mathbf{r}_{vu}$，且第二项相互抵消。由@lem:sg-curl-antisymmetric结合$\mathbf{u} = \mathbf{r}_u$与$\mathbf{v} = \mathbf{r}_v$，
$$ q_u - p_v = \mathbf{r}_v \cdot J\mathbf{r}_u - \mathbf{r}_u \cdot J\mathbf{r}_v = \operatorname{curl} \mathbf{F}(\mathbf{r}) \cdot (\mathbf{r}_u \times \mathbf{r}_v) . $$
这就是@eq:sg-stokes-patch的被积函数。定理的最后一句就是@def:flux-integral，取$D = R$。
:::

该定理不要求$\mathbf{r}$是一对一的，也不要求$\mathbf{N} \ne \mathbf{0}$。这使它适用于圆盘和半球面这类曲面：它们在矩形上的自然映射在边界上不是一对一的。当$R$的一条边被映成一个点时，它对线积分的贡献为 0。当两条边被映成同一条曲线且方向相反时，它们的贡献相互抵消。这两种情况下，边界曲线都化简成我们看到的边。

::: example ex:sg-stokes-paraboloid (抛物面)
设$\mathbf{F} = (z, x, y)$，设$S$是抛物面$z = 1 - x^2 - y^2$在$xy$平面上方的部分。在$R = [0, 1] \times [0, 2\pi]$上使用映射$\mathbf{r}(s, \theta) = (s \cos\theta, \ s \sin\theta, \ 1 - s^2)$。边$s = 0$映到顶点$(0, 0, 1)$。边$\theta = 0$和$\theta = 2\pi$映到同一条曲线，方向相反。边$s = 1$映到$xy$平面内的单位圆，按逆时针方向。所以线积分就是这个单位圆的环量。取$\mathbf{r} = (\cos\theta, \sin\theta, 0)$，得到$\mathbf{F} = (0, \cos\theta, \sin\theta)$，以及
$$ \oint \mathbf{F} \cdot d\mathbf{r} = \int_0^{2\pi} (0, \cos\theta, \sin\theta) \cdot (-\sin\theta, \cos\theta, 0) \, d\theta = \int_0^{2\pi} \cos^2\theta \, d\theta = \pi . $$
另一边，$\operatorname{curl} \mathbf{F} = (1 - 0, \ 1 - 0, \ 1 - 0) = (1, 1, 1)$，以及
$$ \mathbf{r}_s \times \mathbf{r}_\theta = (\cos\theta, \sin\theta, -2s) \times (-s \sin\theta, s \cos\theta, 0) = (2s^2 \cos\theta, \ 2s^2 \sin\theta, \ s) . $$
含有$\cos\theta$和$\sin\theta$的项在$[0, 2\pi]$上积分结果为0，因此通量为$\int_0^{2\pi} \int_0^1 s \, ds \, d\theta = \pi$。两边结果一致。法向量的第三坐标为正，指向向上，而圆周从上方看是逆时针方向，符合右手定则。
:::

## 旋度的意义

现在我们可以证明@eq:sg-curl-limit。设$\mathbf{n}$是单位向量，选取单位向量$\mathbf{a}$和$\mathbf{b}$，使$\mathbf{a}$、$\mathbf{b}$、$\mathbf{n}$两两正交且都是单位向量，并且$\mathbf{a} \times \mathbf{b} = \mathbf{n}$。以$\mathbf{p}$为中心、半径为$\rho$、垂直于$\mathbf{n}$的圆盘$D_\rho$，是$[0, \rho] \times [0, 2\pi]$在如下映射下的像：
$$ \mathbf{r}(s, \theta) = \mathbf{p} + s \cos\theta \, \mathbf{a} + s \sin\theta \, \mathbf{b} . $$

::: proposition prop:sg-curl-circulation (旋度表示环量的密度) {lean="none: the proof needs Stokes's theorem for a patch, which this library has not stated yet"}
设$\mathbf{F}$在包含点$\mathbf{p}$的开集$U$上属于$C^1$类，并设$\mathbf{n}$、$D_\rho$、$\mathbf{r}$如上。设$C_\rho$是$D_\rho$的边界圆，由$\theta \mapsto \mathbf{r}(\rho, \theta)$描出。那么@eq:sg-curl-limit成立。
:::

::: proof
这里 $\mathbf{r}_s \times \mathbf{r}_\theta = (\cos\theta \, \mathbf{a} + \sin\theta \, \mathbf{b}) \times s(-\sin\theta \, \mathbf{a} + \cos\theta \, \mathbf{b}) = s (\cos^2\theta + \sin^2\theta) \, \mathbf{a} \times \mathbf{b} = s \, \mathbf{n}$。如同 @ex:sg-stokes-paraboloid，$\mathbf{r}$的边界曲线简化为 $C_\rho$。因此 @thm:stokes-patch给出
$$ \oint_{C_\rho} \mathbf{F} \cdot d\mathbf{r} = \int_0^{2\pi} \int_0^\rho g\big( \mathbf{r}(s, \theta) \big) \, s \, ds \, d\theta , \qquad g = \mathbf{n} \cdot \operatorname{curl} \mathbf{F} . $$
设$\varepsilon > 0$。函数$g$连续，所以当$\rho$足够小时，在$D_\rho$上成立$\lvert g(\mathbf{x}) - g(\mathbf{p}) \rvert < \varepsilon$。函数$s$在$[0, \rho] \times [0, 2\pi]$上的积分是$\pi \rho^2$。因此右边与$\pi \rho^2 g(\mathbf{p})$之差至多为$\pi \rho^2 \varepsilon$，除以$\pi \rho^2$后即得极限。
:::

::: check chk:sg-stokes-patch
1. 在$\mathbf{F} = (-y, x, 0)$和单位球面的上半部分上验证@thm:stokes-patch，使用球坐标到$[0, \pi/2] \times [0, 2\pi]$的映射$\mathbf{r}(\varphi, \theta)$。矩形的哪些边对线积分有贡献？
2. 设$\mathbf{r}(u, v) = (v, u, 0)$在$[0, 1]^2$上。计算$\mathbf{r}_u \times \mathbf{r}_v$及边界曲线的方向。检验右手定则。
:::
