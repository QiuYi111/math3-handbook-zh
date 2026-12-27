---
title: 沿着一条曲线
---

联络也能够对仅在曲线上定义的向量进行微分。方程“导数是$0$”是线性的，其解将纤维中的向量从一个纤维传递到另一个纤维，如@fig:lcc-transport所示。

## 曲线上的导数

设$c \colon I \to M$是一条光滑曲线。$E$沿$c$的一个截面是光滑映射$s \colon I \to E$，满足$s(t) \in E_{c(t)}$。

::: theorem thm:lcc-along-curve (沿曲线的协变导数)
设$\nabla$是$E \to M$上的一个联络，设$c \colon I \to M$是一条光滑曲线。存在唯一一个从$c$上的截面到$c$上的截面的映射$D_t$，该映射是可加的，并具有如下性质：

1. 对$I$上的每个光滑函数$f$（实的，复丛则为复的），都有$D_t(fs) = f' s + f D_t s$；
2. 若$s(t) = \tilde{s}(c(t))$对$E$在$M$上的一个区域$\tilde{s}$成立，则$D_t s = \nabla_{c'(t)} \tilde{s}$。
:::

映射$D_t$是**曲线上的协变导数**。

::: proof
唯一性。由规则1以及在$I$上的一个光滑截断函数（如@lem:lcc-local所示），值$(D_t s)(t_0)$仅依赖于$s$在$t_0$附近。取一个在$c(t_0)$附近的$E$的框架$s_1, \dots, s_r$，其联络形式为$\omega^i_j$，并在$t_0$附近写出$s(t) = y^j(t) \, s_j(c(t))$关于$t$的表达式。曲线可能离开框架的定义域。因此，将每个$s_j$乘以一个在$M$上的截断函数，该函数在$c(t_0)$附近为$1$，并使用规则2对乘积进行处理。在$t_0$附近，这些规则强制
$$ D_t s = \big( \dot{y}^i + \omega^i_j(c'(t)) \, y^j \big) \, s_i(c(t)) . $$ {#eq:lcc-along-curve}

存在性。在将区间$c$映射到框架定义域内的区间上，定义$D_t s$为@eq:lcc-along-curve。它具有可加性，规则1是乘积法则。规则2是@eq:lcc-local-formula以及链式法则。在两个这样的区间交集上，定义一致，由唯一性保证。
:::

在$M$的一个坐标卡中，向量场$V = V^k \partial_k$沿$c$的导数是
$$ D_t V = \big( \dot{V}^k + \Gamma^k_{ij} \, \dot{c}^i V^j \big) \partial_k . $$ {#eq:lcc-along-chart}
曲线也可以停住不动。在一条定常曲线上，$s$是同一个向量空间中的一条曲线，$D_t s$是它的普通导数。对于由@ex:lcc-projection的投影所定义的联络，$D_t V$是$V'(t)$投影到$T_{c(t)}M$上的结果。

## 平行移动

::: definition def:lcc-parallel (平行截面)
**平行截面**沿$c$是指沿$c$的截面$s$，具有$D_t s = 0$。沿一条分段光滑曲线，它是一个在每一段光滑部分上都为平行的连续截面。一个$s$在开集上的$E$的截面是平行的，当且仅当对每个向量场$X$，都有$\nabla_X s = 0$。
:::

::: figure fig:lcc-transport {fig=g8-lcc-transport width=1.0}
在三个半轴分别为$2$、$1.5$和$1$的椭球面上做平行移动。 (a) 一条闭合曲线及一个向量，该向量沿箭头方向绕曲线移动。 (b) 曲线起点和终点处的切平面。向量回到起点时，转过了$37.6^\circ$。
:::

::: theorem thm:lcc-parallel-transport (平行移动)
设$\nabla$是$E$上的一个联络，设$c \colon [a, b] \to M$是一条分段光滑曲线，并设$v \in E_{c(a)}$。存在唯一一条沿$c$的平行截面$s$，满足$s(a) = v$。映射$P_c \colon E_{c(a)} \to E_{c(b)}$，其中$P_c(v) = s(b)$，是一个线性同构。
:::

::: proof
由于$[a, b]$是紧的，所以它可以写成有限个区间$[t_{m-1}, t_m]$的并，在每个区间上$c$光滑，并且落在某个框架的定义域内。在那里$D_t s = 0$表明
$$ \dot{y}(t) = -\omega(c'(t)) \, y(t) . $$ {#eq:lcc-parallel-equation}
矩阵在紧区间上连续，因此右边关于$y$是利普希茨连续的。由@thm:cmap-picard-lindelof可知，对于每一个初值，在整个$[t_{m-1}, t_m]$上都存在唯一一个解。每个区间的末尾值成为下一个区间的初值。

解的线性组合仍是解，所以$P_c$是线性的。沿反向曲线做平行移动是$P_c$的逆，因为$s(a + b - t)$沿该曲线平行。
:::

映射$P_c$就是沿$c$的平行移动，和 G3 中曲面的情形一样（@def:geo-parallel-transport）。改变参数会使@eq:lcc-parallel-equation两边同乘一个因子，所以$P_c$只取决于路径及其方向。如果先走$c$再走$c_1$，沿整条的平行移动就是$P_{c_1} P_c$。解对系数中的参数光滑依赖。要看出这一点，把$t$和参数当作未知函数加进去，导数分别取$1$和$0$。于是@eq:lcc-parallel-equation成为向量场，它的流在一个开区域上是光滑的（@thm:vff-fundamental-flows）。方程是线性的，所以每个解都能走到区间终点，该区域包含所有这些时刻。

::: proposition prop:lcc-from-transport (由平行移动定义的联络)
设$c$是一条光滑曲线，满足$c(0) = p$和$c'(0) = v$，并设$P_t$是沿$c$从$E_p$到$E_{c(t)}$的平行移动。对$p$附近$E$的每个截面$s$
$$ \nabla_v s = \frac{d}{dt} \Big|_{t = 0} P_t^{-1} \big( s(c(t)) \big) . $$ {#eq:lcc-from-transport}
:::

::: proof
把$E_p$的一组基沿$c$平行移动。由此得到平行截面$u_1(t), \dots, u_r(t)$，它们构成$E_{c(t)}$的一组基。记$s(c(t)) = y^i(t) \, u_i(t)$。由$D_t u_i = 0$得$D_t(s \circ c) = \dot{y}^i u_i$。又$P_t^{-1}(s(c(t))) = y^i(t) \, u_i(0)$，它在$0$处的导数是$\dot{y}^i(0) \, u_i(0) = \nabla_v s$。
:::

## 在纬度圈周围

::: example ex:lcc-latitude (纬线圈)
取单位球面上由投影定义的联络，以及满足$\varphi = \text{const}$和$\theta = t$的圆。由@eq:lcc-sphere-forms可知，平行场在框架$e_1, e_2$中的分量满足$\dot{y}^1 = \cos\varphi \, y^2$和$\dot{y}^2 = -\cos\varphi \, y^1$。于是向量相对于框架以恒速$\cos\varphi$旋转，从$e_2$转向$e_1$。绕一圈后它转过$-2\pi\cos\varphi$，这等于绕过
$$ 2\pi (1 - \cos\varphi) . $$ {#eq:lcc-latitude-angle}
当$\varphi = 60^\circ$时，角度是$\pi$：每个向量回来时都变成它的相反向量。当$\varphi = 30^\circ$时，角度是$0.8418$，即$48.2^\circ$。在赤道上，角度是$2\pi$，即不旋转。这个角度是圆内球冠的面积，正如@thm:lgb-holonomy所说明的，此时$K = 1$。@fig:lcc-latitude画出了三个圆。
:::

::: figure fig:lcc-latitude {fig=g8-lcc-latitude width=1.0}
沿三条纬线从极点出发做平行移动，三条纬线分别距极点$30^\circ$、$60^\circ$和$90^\circ$。向量从前方开始，指向北，绕纬线向东走。粗箭头表示向量回来时的样子，它分别转过了$48.2^\circ$、$180^\circ$和$0$。
:::

不用方程也能看出这个角度。沿圆与球面相切的圆锥，在圆上具有相同的切平面，所以给出的平行移动相同。去掉顶点的圆锥展开后是平的，在平面上平行向量是常量。圆锥的斜边长为$\tan\varphi$，圆的长度为$2\pi\sin\varphi$。所以圆锥展开成角度为$2\pi \sin\varphi / \tan\varphi = 2\pi\cos\varphi$的扇形（@fig:lcc-cone）。

::: figure fig:lcc-cone {fig=g8-lcc-cone width=1.0}
同样，把同一段平行移动画在平纸上。[题图] 该圆锥沿$60^\circ$处的圆与球面相切。（b）把圆锥沿粗线剪开并展开：得到一个角度为$2\pi\cos 60^\circ = \pi$的扇形。箭头在平面内互相平行。在第一条边上，箭头指向顶点；在最后一条边上，箭头背离顶点。
:::

::: check chk:lcc-curves
1. 设$c$为常数，满足$c(t) = p$，并设$s(t) = (\cos t) u + (\sin t) v$，其中$u, v \in E_p$。计算$D_t s$。沿$c$的哪些截面是平行的？
2. 在极点处角度$\varphi$取哪些值时，每个向量绕纬度圈走一圈后回到原向量？走两圈后呢？
3. 设 $E = M \times \mathbb{R}$ 对于 $\nabla_X s = Xs + \alpha(X) s$ 成立，其中 $1$-形式为 $\alpha$。计算 $P_c$，其中曲线为 $c$。
:::
