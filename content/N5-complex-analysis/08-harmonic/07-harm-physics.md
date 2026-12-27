---
title: 平面中的物理
---

调和函数描述平衡状态。本节给出平面内的三个模型，并展示解析函数如何描述流动。

## 三个模型

第一个模型是稳态温度。平板中的热量从热处流向冷处，温度为$T$时，热流为$-k \nabla T$。在稳态下，每个小圆盘的进出热量相等。因此热流的散度为$0$，且$\Delta T = 0$。边缘温度由@cor:harm-uniqueness唯一确定内部的$T$。

第二个模型是静电学。在没有电荷的区域，势为$\varphi$时，电场为$E = -\nabla \varphi$，高斯定律给出$\operatorname{div} E = 0$。所以$\varphi$是调和函数。导体是使$\varphi$为常数的集合。

第三个模型是理想流动。速度场为$\mathbf{v}$的平面流动，在$\operatorname{div} \mathbf{v} = 0$时是不可压缩的；当其旋度$\partial_x v_2 - \partial_y v_1$为$0$时，是无旋的。在单连通区域上，无旋场是一个梯度场，即$\mathbf{v} = \nabla \varphi$，于是不可压缩性给出$\Delta \varphi = 0$。

## 复势

::: definition def:harm-complex-potential (复势)
设$\varphi$在区域$U$上是调和的，且$\psi$是$\varphi$的调和共轭函数。复变函数$\Phi = \varphi + i\psi$是速度场为$\nabla \varphi$的流动的**复势**。函数$\varphi$是速度势，$\psi$是流函数。
:::

::: lean def:harm-complex-potential
:::

速度作为复数是 $v = \varphi_x + i\varphi_y$。柯西-黎曼方程给出 $\Phi' = \varphi_x + i\psi_x = \varphi_x - i\varphi_y$。所以
$$ v = \overline{\Phi'(z)} , \qquad |v| = |\Phi'(z)| . $$ {#eq:harm-velocity}
流体质点沿着$\psi$的等值线运动。沿质点路径$\gamma$，由@sec:harm-conjugates有$\frac{d}{ds} \psi(\gamma(s)) = \nabla \psi \cdot \nabla \varphi = 0$。这些等值线就是流线。在$\Phi' = 0$处流体静止；这些点称为驻点。

最简单的例子是$\Phi(z) = Uz$，其中$U > 0$。它的流线是水平线，流动的速度恒为$U$，方向向右。@exr:harm-source-vortex讨论$\Phi = \log z$和$\Phi = -i \log z$这两种流动，它们分别是位于$0$的源和以$0$为中心的涡旋。

## 一个圆盘周围的流动

::: example ex:harm-flow-disc (均匀流中的圆盘)
设$\Phi(z) = z + 1/z$在$|z| > 1$上。以$z = x + iy$为基准，
$$ \psi(z) = \operatorname{Im} \Big( z + \frac{1}{z} \Big) = y - \frac{y}{x^2 + y^2} . $$
在单位圆上$\psi = 0$，因此这个圆是一条流线，没有流体穿过它。当$z \to \infty$时，$\Phi'(z) = 1 - 1/z^2 \to 1$，流动趋近于速度为$1$的均匀流。驻点是$z = \pm 1$，在那里$\Phi' = 0$。在$z = \pm i$处，速度是$|1 - 1/i^2| = 2$，是远处速度的两倍。
:::

@fig:harm-flow展示了流线。流体在$-1$处分开，经过圆盘的顶部和底部时加速，又在$1$处重新汇合。

::: figure fig:harm-flow {fig=n5-harm-flow width=0.7}
当$c = 0, \pm 0.25, \pm 0.5, \pm 1, \pm 1.5$时，$\Phi(z) = z + 1/z$绕单位圆盘的流动的流线$\psi = c$。流线$\psi = 0$由圆盘外的实轴和单位圆组成。驻点$\pm 1$已标出。在$\pm i$附近流线密集，那里的速度是$2$。
:::

第九章将用共形映射把圆盘外部映射到其他形状的外部。调和函数与共形映射复合后仍是调和函数，因此这种流动给出了机翼周围的流动。

## 半平面

上半平面$\mathbb{H} = \{ \operatorname{Im} z > 0 \}$上的狄利克雷问题有自己的核。对$y > 0$，令
$$ Q_y(x) = \frac{1}{\pi} \frac{y}{x^2 + y^2} = \frac{1}{\pi} \operatorname{Im} \frac{1}{x - iy} . $$ {#eq:harm-half-kernel}
@fig:harm-half-plane展示了这一点。

::: figure fig:harm-half-plane {fig=n5-harm-half-plane width=0.6}
上半平面的泊松核 $Q_y(x) = \frac{1}{\pi} \frac{y}{x^2 + y^2}$ 对应于 $-3 \le x \le 3$ 和高度 $y = 0.25$、$0.5$、$1$。峰值分别为 $1/(\pi y) \approx 1.27$、$0.64$、$0.32$。每条曲线在 $\mathbb{R}$ 上的积分均为 $1$。
:::

::: proposition prop:harm-half-plane (半平面中的狄利克雷问题) {lean="none: the Poisson integral of the half plane is not in Mathlib; the proof is long"}
设$g$在$\mathbb{R}$上连续且有界。则
$$ u(x + iy) = \int_{-\infty}^{\infty} Q_y(x - t) \, g(t) \, dt = \frac{1}{\pi} \int_{-\infty}^{\infty} \frac{y \, g(t)}{(x - t)^2 + y^2} \, dt $$
在$\mathbb{H}$上是调和的，满足$|u| \le \sup |g|$，并且当$z \to x_0 \in \mathbb{R}$由$\mathbb{H}$趋近时，$u(z) \to g(x_0)$。
:::

::: proof
核是正的，且$\int_{-\infty}^{\infty} Q_y(s) \, ds = \frac{1}{\pi} \big[ \arctan(s/y) \big]_{-\infty}^{\infty} = 1$。因此积分收敛，并且$|u| \le \sup |g|$。对$\delta > 0$，$Q_y$在$[-\delta, \delta]$外的质量为$1 - \frac{2}{\pi} \arctan(\delta/y)$，它随$y \to 0$趋于$0$。有了这两个事实，@thm:harm-dirichlet-disc的证明就给出边界值。对$z = x + iy$，有$Q_y(x - t) = \frac{1}{\pi} \operatorname{Im} \frac{1}{t - z}$。因此$[-n, n]$上的积分是$z$的一个全纯函数（@prop:cif-integral-holomorphic）的虚部，所以是调和的。尾部在$\mathbb{H}$上局部一致地趋于$0$，而调和函数的局部一致极限是调和的（@thm:harm-mean-value-converse）。
:::

解不唯一：$u + cy$对每个$c$都有相同的边界值。但它是唯一的有界解（@exr:harm-unbounded）。在概率论中，$Q_y$是尺度为$y$的柯西分布的密度函数。

::: check chk:harm-physics
1. 求流动$\Phi(z) = z + 1/z$的驻点，以及$z = 2$处的速度。
2. 在第一象限上，复势为$\Phi(z) = z^2$的是什么流动？描述它的流线。
3. 利用@prop:harm-half-plane求$\mathbb{H}$上的有界调和函数，使其在$(0, \infty)$上取边界值$1$，在$(-\infty, 0)$上取边界值$0$。数据在$0$处有跳跃，但公式在远离$0$的地方仍成立。
:::
