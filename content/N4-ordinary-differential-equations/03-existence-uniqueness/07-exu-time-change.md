---
title: 时间变换与第一积分
---

轨道是$W$中的一个曲线，时间是其上的一个参数。本节将两者分开。将向量场乘以一个正函数会改变速度，但不改变轨道。一个在解上保持不变的函数可以描述脱离时间的轨道。这两个想法常常能用于求解平面系统的轨道，而无需实际求解系统。

## 改变速度

::: proposition prop:exu-time-change (正因数维持着轨道)
设$\mathbf{f} \colon W \to \mathbb{R}^n$和$g \colon W \to (0, \infty)$为局部利普希茨连续的，设$\varphi$为$\mathbf{x}' = \mathbf{f}(\mathbf{x})$的流。设$\mathbf{y}$为以下方程的最大解；
$$ \mathbf{y}' = g(\mathbf{y}) \, \mathbf{f}(\mathbf{y}) , \qquad \mathbf{y}(0) = \boldsymbol{\xi} , $$ {#eq:exu-time-changed}
在区间$J_g$上，且设$s(t) = \int_0^t g(\mathbf{y}(r)) \, dr$。则$s$是从$J_g$到$J(\boldsymbol{\xi})$的严格递增双射，且对所有$t \in J_g$有$\mathbf{y}(t) = \varphi_{s(t)}(\boldsymbol{\xi})$。因此两个系统具有相同的轨道，且运动方向相同。
:::

::: proof
乘积$g\mathbf{f}$是局部利普希茨连续的，因为在紧集上两个因子都有界且利普希茨连续，所以最大解$\mathbf{y}$存在。函数$s$属于$C^1$类，且满足$s' = g(\mathbf{y}) > 0$，因此严格递增，并把$J_g$映射到一个包含$0$的开区间$I$。设$\tau \colon I \to J_g$为其反函数，且满足$\tau'(\sigma) = 1/g(\mathbf{y}(\tau(\sigma)))$。根据链式法则，映射$\mathbf{z}(\sigma) = \mathbf{y}(\tau(\sigma))$有
$$ \mathbf{z}'(\sigma) = \mathbf{y}'(\tau(\sigma)) \, \tau'(\sigma) = g(\mathbf{z}) \, \mathbf{f}(\mathbf{z}) \cdot \frac{1}{g(\mathbf{z})} = \mathbf{f}(\mathbf{z}(\sigma)) , $$
且$\mathbf{z}(0) = \boldsymbol{\xi}$。由@thm:exu-maximal、$I \subseteq J(\boldsymbol{\xi})$和$\mathbf{z}(\sigma) = \varphi_\sigma(\boldsymbol{\xi})$可知。结合$\sigma = s(t)$，这就得到$\mathbf{y}(t) = \varphi_{s(t)}(\boldsymbol{\xi})$。

对于反向包含关系，从在$J(\boldsymbol{\xi})$上的解$\sigma \mapsto \varphi_\sigma(\boldsymbol{\xi})$出发，将时间乘以因子$1/g$。相同的计算可得在区间$I'$上关于@eq:exu-time-changed到$\boldsymbol{\xi}$的解。它还给出$J(\boldsymbol{\xi})$到$I'$的一个递增双射$\sigma \mapsto t(\sigma)$，使得该解在$t(\sigma)$处为$\varphi_\sigma(\boldsymbol{\xi})$。由@thm:exu-maximal、$I' \subseteq J_g$及该解在$\mathbf{y}$处成立，可知$\frac{d}{d\sigma} s(t(\sigma)) = g(\varphi_\sigma(\boldsymbol{\xi})) \cdot 1/g(\varphi_\sigma(\boldsymbol{\xi})) = 1$，因此$s(t(\sigma)) = \sigma$且$\sigma \in I$。所以$I = J(\boldsymbol{\xi})$。
:::

新的时间$s$衡量了解的轨迹在旧系统轨道上的移动距离。当$g$较大时，新系统运行较快；当$g$较小时，它运行较慢。最大时间区间会发生变化，但轨道保持不变。

::: example ex:exu-bounded-speed (每一个轨道都属于一个全局流。)
设$\mathbf{f} \colon \mathbb{R}^n \to \mathbb{R}^n$局部利普希茨连续，并设$g = 1/(1 + \lVert \mathbf{f} \rVert)$。则$g$为正且局部利普希茨连续，且$\lVert g\mathbf{f} \rVert < 1$。由@prop:exu-linear-growth，取$a = 1$和$b = 0$，方程$\mathbf{y}' = g(\mathbf{y})\mathbf{f}(\mathbf{y})$的所有解对所有$t \in \mathbb{R}$都存在。根据该命题，轨道即为$\mathbf{x}' = \mathbf{f}(\mathbf{x})$的轨道。对于$x' = x^2$，新场为$x^2/(1 + x^2)$。从$x(0) = 1$出发的解在所有时间沿轨道$(0, \infty)$运动，而旧解在$t = 1$之前经过同一轨道。
:::

关于轨道的问题，比如轨道是否闭合或其走向，并不依赖于速度。而关于时间的问题，比如有限时间发散或周期，则依赖于速度。第11章和第12章利用这种自由度，在研究轨道之前先简化场。

## 第一积分

::: definition def:exu-first-integral (第一积分)
属于$C^1$类的函数$H \colon W \to \mathbb{R}$是$\mathbf{x}' = \mathbf{f}(\mathbf{x})$的**第一积分**，如果
$$ \nabla H(\mathbf{x}) \cdot \mathbf{f}(\mathbf{x}) = 0 \qquad \text{for all } \mathbf{x} \in W . $$ {#eq:exu-first-integral}
:::

::: lean def:exu-first-integral
:::

对于解$\mathbf{x}$，链式法则给出$\frac{d}{dt} H(\mathbf{x}(t)) = \nabla H(\mathbf{x}(t)) \cdot \mathbf{x}'(t) = 0$。因此$H$沿每个解为常数，每个轨道都位于$H$的一个水平集内。常数函数是平凡的第一积分，它不说明任何信息。有用的第一积分是水平集为平面中的曲线或$\mathbb{R}^n$中的超曲面的积分。第一章在@sec:foe-exact中遇到过这一思想：恰当方程有一个势函数，其水平集就是解。在力学中，第一积分常常是能量。

这个定义在时间变换下不变：如果$H$是$\mathbf{f}$的一个第一积分，那么它也是$g\mathbf{f}$的一个第一积分，对每个函数$g$都是如此。因此，我们可以在用时间变换简化了场之后，再寻找第一积分。

::: example ex:exu-pendulum-energy (单摆的能量)
对于单摆 @eq:exu-pendulum，设 $H(x_1, x_2) = \tfrac12 x_2^2 - \cos x_1$，即动能与势能之和。则 $\nabla H \cdot \mathbf{f} = (\sin x_1) x_2 + x_2(-\sin x_1) = 0$。水平集 $H = c$是满足 $x_2 = \pm\sqrt{2(c + \cos x_1)}$的所有点的集合。@fig:exu-orbits展示了三种类型的水平集。对于 $-1 < c < 1$，水平集由围绕平衡点 $(2k\pi, 0)$的闭合曲线组成：单摆来回摆动。对于 $c > 1$，它由轴上下两条曲线构成，沿这些曲线 $x_1$随时间持续增加或减少：单摆越过顶部。水平集 $c = 1$包含位于顶部的平衡点 $(\pm\pi, 0)$以及连接它们的曲线 $x_2 = \pm 2\cos(x_1/2)$。
:::

::: figure fig:exu-orbits {fig=n4-exu-orbits width=0.9}
单摆的轨道$x_1' = x_2$、$x_2' = -\sin x_1$是$H = \tfrac12 x_2^2 - \cos x_1$的等值线。水平线$c = -0.8, -0.4, 0.2, 0.7$的闭合轨道环绕平衡点$(0, 0)$和$(\pm 2\pi, 0)$（点表示）。水平线$c = 1$（带重音）连接平衡点$(\pm\pi, 0)$（空心圆表示）。水平线$c = 1.6$和$c = 3$分别代表上方和下方的旋转。箭头表示时间方向：在上半平面向右。
:::

一个闭合曲线所在的等高线尚不足以构成周期解。轨道位于该曲线上，但它可能并未绕行一圈。当曲线不包含平衡点时，第11章证明轨道就是整个曲线。此时解会回到起点，且@exr:exu-periodic表明，能回到起点的解是周期解。

::: example ex:exu-lotka-volterra-time-change (时间变换可得一个一阶积分)
系统$x' = x(1 - y)$、$y' = y(x - 1)$在开象限$W = \{ x > 0, \, y > 0 \}$上是猎物$x$和捕食者$y$的模型，第11章研究这个模型。把向量场除以$xy > 0$，得到一个时间变换，其中$g = 1/(xy)$：
$$ x' = \frac{1}{y} - 1 , \qquad y' = 1 - \frac{1}{x} . $$
新的向量场是$(-\partial H/\partial y, \, \partial H/\partial x)$，此时
$$ H(x, y) = x - \log x + y - \log y , $$
所以$\nabla H \cdot (g\mathbf{f}) = -H_x H_y + H_y H_x = 0$。根据上面的说明，$H$也是原系统的首次积分。函数$u - \log u$在$u = 1$处取得最小值$1$，当$u \to 0$时和当$u \to \infty$时都趋于$\infty$。因此，当$c > 2$时，等值集$H = c$是围绕平衡点$(1, 1)$的闭合曲线。@fig:exu-time-change展示了一条同时给出两种速度的轨道。
:::

::: figure fig:exu-time-change {fig=n4-exu-time-change panels=2 cols=2 width=1.0}
捕食者-猎物系统中$(3, 1)$的轨道。（a）$x' = x(1 - y)$、$y' = y(x - 1)$的解，每隔$0.25$个时间单位画一个点：在右上方跑得快，靠近坐标轴时跑得慢。（b）时间变换后的系统$x' = 1/y - 1$、$y' = 1 - 1/x$的解，每隔$0.25$个时间单位的自身时间画一个点：在右上方跑得慢，靠近坐标轴时跑得快。轨道是同一条闭合曲线，是$H$的一个等值集，但点的间隔方式不同。
:::

等值集为紧集的首次积分能立即给出整体存在性。如果$H$在$W$中的每个等值集都是紧集，那么每个点的轨道都留在一个紧集里，也就是经过该点的那个等值集。把@thm:exu-blowup用于紧集$[t_0, T] \times \{ H = c \}$，就能得到每条解对所有时间都有定义。弹簧$x'' = -x - x^3$的能量$H = \tfrac12 y^2 + \tfrac12 x^2 + \tfrac14 x^4$就是一个例子（@exr:exu-hard-spring）。当$H$沿着解递减而不是保持常数时，同样的论证也成立，第10章正是在此基础上建立了稳定性理论。

::: check chk:exu-time-change
1. 证明$H = x^2 + y^2$是$x' = -y(1 + x^2)$、$y' = x(1 + x^2)$的首次积分，并描述轨道。
2. 系统$x' = 1$和$x' = e^{x}$在$\mathbb{R}$上具有相同的轨道。哪一个系统的所有解对所有时间都有定义？
3. 证明函数$H$（见@ex:exu-lotka-volterra-time-change）的等值集$H = 2$是单个点$(1, 1)$。
:::
