---
title: 从流到映射
---

庞加莱把关于微分方程周期轨道的问题，转化成关于映射的问题。N4为平面上的一个环路构建了它的返回映射（@def:pbt-poincare-map）。本节把这种返回映射推广到任意维数，证明每一个同胚都以这种方式出现，并解释为什么本书其余部分主要研究映射。

## $\mathbb{R}^n$中的庞加莱映射

设$\mathbf{x}' = \mathbf{f}(\mathbf{x})$是一个自治系统，它在开集$W \subseteq \mathbb{R}^n$上有$C^1$类的$\mathbf{f}$，其流记为$\varphi_t$。设$\Gamma$是一条周期轨道，周期为$T > 0$，经过点$\mathbf{p}$。过$\mathbf{p}$的*截面*是超平面的一段。
$$ \Sigma = \{ \mathbf{x} : \mathbf{n} \cdot (\mathbf{x} - \mathbf{p}) = 0 \} $$
有一个正常的$\mathbf{n}$，使得$\mathbf{n} \cdot \mathbf{f}(\mathbf{p}) \ne 0$成立，因此轨道在$\Sigma$处相交于$\mathbf{p}$，且不沿其滑动。在平面中，$\Sigma$是N4的横截线。

::: theorem thm:orb-poincare-map (庞加莱映射)
在这种情形下，存在$\mathbf{p}$在$\Sigma$中的一个开邻域$U$，以及一个$C^1$函数$\tau \colon U \to \mathbb{R}$，满足$\tau(\mathbf{p}) = T$，且对所有$\mathbf{x} \in U$都有$\varphi_{\tau(\mathbf{x})}(\mathbf{x}) \in \Sigma$。映射
$$ P(\mathbf{x}) = \varphi_{\tau(\mathbf{x})}(\mathbf{x}) $$ {#eq:orb-poincare-map}
从$U$到$\Sigma$是$C^1$类映射，且$P(\mathbf{p}) = \mathbf{p}$成立。如果$U$足够小，那么$\tau(\mathbf{x})$是$\mathbf{x}$的解在$\mathbf{p}$附近与$\Sigma$相遇的首次时刻$t > 0$。
:::

::: proof
由N4中的@thm:dep-differentiable，流在包含$(T, \mathbf{p})$的开集上是$C^1$类的。令
$$ G(t, \mathbf{x}) = \mathbf{n} \cdot (\varphi_t(\mathbf{x}) - \mathbf{p}) . $$
那么$G$是$C^1$类的，$G(T, \mathbf{p}) = \mathbf{n} \cdot (\mathbf{p} - \mathbf{p}) = 0$成立，且
$$ \partial_t G(T, \mathbf{p}) = \mathbf{n} \cdot \mathbf{f}(\varphi_T(\mathbf{p})) = \mathbf{n} \cdot \mathbf{f}(\mathbf{p}) \ne 0 . $$
由隐函数定理（@thm:bder-implicit-function，其中变量为$\mathbf{x} \in \mathbb{R}^n$，未知量为$t \in \mathbb{R}$），存在一个$C^1$函数$\tau$定义在$\mathbb{R}^n$中$\mathbf{p}$的一个邻域上，满足$\tau(\mathbf{p}) = T$和$G(\tau(\mathbf{x}), \mathbf{x}) = 0$。因此$\varphi_{\tau(\mathbf{x})}(\mathbf{x}) \in \Sigma$。限制到$\Sigma$上就得到$U$，并且$P$是$C^1$个映射的复合。

对于最后一个结论，$\varphi_t(\mathbf{p})$在$\varepsilon \le t \le T - \varepsilon$这段时间内与$\mathbf{p}$保持正的距离，因为$T$是最小周期。由流的连续性，当$\mathbf{x}$接近$\mathbf{p}$时，对这些$t$，$\varphi_t(\mathbf{x})$与$\mathbf{p}$的某个邻域保持距离。对于$0 < t < \varepsilon$，以及当$t$在$T$附近时，函数$t \mapsto G(t, \mathbf{x})$是严格单调的，因为$\partial_t G$接近$\mathbf{n} \cdot \mathbf{f}(\mathbf{p})$。因此，在时间区间$[0, \tau(\mathbf{x})]$内，解只在$t = 0$和$t = \tau(\mathbf{x})$处与$\Sigma$相交，且交点靠近$\mathbf{p}$。
:::

$P$是N4中@eq:orb-poincare-map的庞加莱映射，即$\mathbb{R}^n$情形下的版本。它是从超平面的一块（维数为$n - 1$）到该超平面的映射。不动点$\mathbf{p}$就是这条周期轨道；而$P$的周期为$k$的周期点，则是一条在闭合之前于$\mathbf{p}$附近穿过$\Sigma$$k$次的周期轨道。$P$的轨道记录了某个解相继穿越截面的位置，却遗忘了该解在两次穿越之间的行为。

::: example ex:orb-poincare-cylinder
在柱坐标$(r, \theta, z)$下，考虑
$$ r' = a r (1 - r) , \qquad \theta' = 1 , \qquad z' = -b z , $$
利用$a = 0.12$和$b = 0.1$。圆周$r = 1$、$z = 0$是一个周期为$2\pi$的周期轨道。取截面$\theta = 0$，即通过正$x$轴的半平面。每一个解在时间$2\pi$后返回该截面，对$r$求解逻辑方程得到Poincaré映射。
$$ P(r, z) = \Big( \frac{r E}{1 - r + r E} , \, z e^{-2\pi b} \Big) , \qquad E = e^{2\pi a} . $$
它在不动点$(1, 0)$处的导数是元素为$e^{-2\pi a} = 0.47$和$e^{-2\pi b} = 0.53$的对角矩阵。因此该不动点是吸引的，周期轨道（@fig:orb-poincare-section）也是吸引的。
:::

::: figure fig:orb-poincare-section {fig=n10-orb-poincare-section width=1.0}
@ex:orb-poincare-cylinder在$\mathbb{R}^3$中的流，带有周期轨道$r = 1$，$z = 0$（用强调色标出）和截面$\theta = 0$（灰色）。从$(r, z) = (0.35, 0.7)$出发的解绕$z$轴转三圈。它与截面的交点，是庞加莱映射某条轨道上的前几个点，这条轨道趋向于不动点$(1, 0)$。
:::

第二章表明，$\Gamma$（@def:lvar-floquet-multiplier）的Floquet乘子就是$DP(\mathbf{p})$的特征值，除去平凡乘子$1$；这是@thm:pbt-cycle-stability的推广。当这些乘子都不在单位圆上时，称该周期轨道为双曲的。在@ex:orb-poincare-cylinder中，乘子为$1$、$e^{-2\pi a}$和$e^{-2\pi b}$。

## 每个同胚都是返回映射

反过来，每个同胚都是某个流的庞加莱映射。设$f \colon X \to X$是一个同胚。在$X \times [0, 1]$上，把每个点$(x, 1)$与点$(f(x), 0)$粘合起来，令$Y$为粘合后得到的空间。流$\psi_t(x, s) = (x, s + t)$以单位速度把点向上移动；当点在$(x, 1)$到达顶部时，就从$(f(x), 0)$接着继续。流$\psi$称为$f$的*悬置*。它到截面$X \times \{ 0 \}$的返回映射是$f$，而且各处的返回时间都是$1$。对于旋转$R_\alpha$，空间$Y$就是环面，它的悬置就是环面上斜率为$\alpha$的线性流，这在N4的@sec:pbt-next中遇到过。由@thm:orb-irrational-rotation可知，当$\alpha$为无理数时，其轨道是稠密的；当$\alpha$为有理数时，其轨道是闭合的。

所以，$n$维的流给出$n - 1$维的映射，而$n - 1$维的映射给出$n$维的流。特别地，平面上的映射对应于空间中的流。这解释了本书中的一个规律。直线上的同胚不是递增就是递减，其轨道要么单调，要么交替；与之相应，平面上的流由于庞加莱—本迪克松定理而是规则的。平面上的映射，就像$\mathbb{R}^3$中的流一样，可以出现混沌。判断是否为单射，区间上的映射并不是单射，例如逻辑斯蒂映射，它根本不能由流产生，而且在维数1时就已经是混沌的。

## 本书的规划

从第二章开始，本书主要讨论映射。映射更容易计算：映射的轨道是序列，而流的轨道则需要数值求解器。关于映射的定理可以通过时间一映射和庞加莱映射推广到流的情形，正如第二章对哈特曼-格罗布曼定理所做的那样。

第一部分研究某个映射在不动点附近的表现。第二章说明：在双曲不动点附近，一个映射看起来就像它的线性部分。第三章说明，其轨道趋于该不动点的点构成一条光滑曲线或曲面，即稳定流形。第二部分探讨：映射发生小幅变化时哪些性质保持不变，以及变化穿过分岔时会发生什么。第三部分回到一维情形，研究圆周同胚和逻辑斯蒂族。第四部分讲的是本书的重要里程碑。斯梅尔的马蹄把正方形拉伸成一条长条，再把这长条折回正方形上。第九章证明：始终留在正方形内的点构成一个康托尔集，在这个集合上，马蹄与两个符号的序列移位共轭。因此，马蹄具有任意周期的周期点，还有一条稠密轨道。第五部分转向沿轨道的平均，研究保面积映射以及多项式$z^2 + c$。

::: check chk:orb-flows-maps
1. 对于平面系统$r' = r(1 - r^2)$、$\theta' = 2$，求闭轨$r = 1$的周期以及回到半直线$\theta = 0$的首次返回时间。
2. 在@ex:orb-poincare-cylinder中，计算$P(0.5, 0.5)$至三位数字。
3. 一个点的恒等映射的悬垂是什么？$\{ -1, 1 \}$上映射$x \mapsto -x$的悬垂是什么？
:::
