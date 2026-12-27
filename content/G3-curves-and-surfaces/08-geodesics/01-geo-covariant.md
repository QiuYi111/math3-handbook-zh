---
title: 协变导数
---

平面中沿曲线的向量场若是平行的，则它是常数，即其导数为零。在曲面上，除非沿曲线的切平面一致，否则切向量场不可能在空间中为常数。切向量场的导数有沿法向的部分和切向部分，前者来自曲面在空间中的弯曲。曲面上的虫子只能看到切向部分。我们证明这部分是内在的，并用它来说明切向量场何时不转向。

本章中$S$是一个正则曲面，所有曲线和向量场都是光滑的，除非我们说明它们是分段光滑的。对于一条曲线$\boldsymbol{\alpha} \colon I \to S$，沿$\boldsymbol{\alpha}$的切向量场是光滑映射$\mathbf{w} \colon I \to \mathbb{R}^3$，满足$\mathbf{w}(t) \in T_{\boldsymbol{\alpha}(t)}S$对所有$t$成立。速度$\boldsymbol{\alpha}'$是一个例子。

## 导数的切向部分

::: definition def:geo-covariant-derivative (协变导数)
设$\mathbf{w}$为曲线$\boldsymbol{\alpha} \colon I \to S$上的切向量场，设$\mathbf{N}$为$S$在$\boldsymbol{\alpha}$各点处的单位法向量。$\mathbf{w}$的**协变导数**是$\mathbf{w}'(t)$在$T_{\boldsymbol{\alpha}(t)}S$上的正交投影。
$$ \frac{D\mathbf{w}}{dt} = \mathbf{w}' - \langle \mathbf{w}', \mathbf{N} \rangle \, \mathbf{N} . $$ {#eq:geo-covariant}
:::

::: lean def:geo-covariant-derivative
:::

投影与$\mathbf{N}$的正负号无关，因此无需对$S$指定方向。在平面上，法向量恒定且为$\langle \mathbf{w}, \mathbf{N} \rangle = 0$，所以$\langle \mathbf{w}', \mathbf{N} \rangle = 0$和$D\mathbf{w}/dt = \mathbf{w}'$。在曲面上，两者不同。在单位球面的赤道$\boldsymbol{\alpha}(t) = (\cos t, \sin t, 0)$上，速度的导数为$\boldsymbol{\alpha}'' = -\boldsymbol{\alpha}$，该导数是法向的，因此$D\boldsymbol{\alpha}'/dt = \mathbf{0}$。赤道从球体上看不发生转动，但在空间中却发生转动。

定义使用了法向量，这是一个外在的对象。下一个定理表明，结果仅依赖于$E$、$F$、$G$。

::: theorem thm:geo-covariant-intrinsic (在局部坐标系中的协变导数)
设$\mathbf{x}$为坐标图，设$\boldsymbol{\alpha}(t) = \mathbf{x}(u(t), v(t))$，且设$\mathbf{w} = a\,\mathbf{x}_u + b\,\mathbf{x}_v$为沿$\boldsymbol{\alpha}$的切向量场，其中$a$、$b$是$t$的光滑函数。则
$$ \begin{aligned} \frac{D\mathbf{w}}{dt} &= \big( a' + \Gamma^1_{11}\,a u' + \Gamma^1_{12}\,(a v' + b u') + \Gamma^1_{22}\,b v' \big)\,\mathbf{x}_u \\ &\quad + \big( b' + \Gamma^2_{11}\,a u' + \Gamma^2_{12}\,(a v' + b u') + \Gamma^2_{22}\,b v' \big)\,\mathbf{x}_v , \end{aligned} $$ {#eq:geo-covariant-chart}
其中克里斯托费尔符号在$(u(t), v(t))$处取值。因此$D\mathbf{w}/dt$仅依赖于曲线，$a$、$b$，以及$E$、$F$、$G$及其一阶导数。
:::

::: proof
由链式法则，$(\mathbf{x}_u)' = u'\,\mathbf{x}_{uu} + v'\,\mathbf{x}_{uv}$和$(\mathbf{x}_v)' = u'\,\mathbf{x}_{uv} + v'\,\mathbf{x}_{vv}$。所以
$$ \mathbf{w}' = a'\,\mathbf{x}_u + b'\,\mathbf{x}_v + a u'\,\mathbf{x}_{uu} + (a v' + b u')\,\mathbf{x}_{uv} + b v'\,\mathbf{x}_{vv} . $$
将二阶导数替换为@eq:egr-frame。含$\mathbf{N}$的项是$\mathbf{w}'$的法向部分，投影将它们消去。其余项是@eq:geo-covariant-chart。由@prop:egr-christoffel-formulas，这些符号仅依赖于$E$、$F$、$G$及其一阶导数。
:::

::: lean thm:geo-covariant-intrinsic
:::

用第7章的指标记法，写出$x^1 = u$、$x^2 = v$和$\mathbf{w} = w^1\mathbf{x}_u + w^2\mathbf{x}_v$。然后@eq:geo-covariant-chart表示为
$$ \Big( \frac{D\mathbf{w}}{dt} \Big)^k = (w^k)' + \sum_{i, j = 1}^{2} \Gamma^k_{ij}\,(x^i)'\,w^j , \qquad k = 1, 2 . $$ {#eq:geo-covariant-index}
对于抽象曲面（@def:egr-abstract-metric），没有法向量，我们以@eq:geo-covariant-index作为$U$中沿曲线$(u(t), v(t))$的场$(w^1, w^2)$的协变导数的定义。

设$\boldsymbol{\varphi}$为局部等距，且设$\bar{\mathbf{x}} = \boldsymbol{\varphi} \circ \mathbf{x}$。两个坐标图具有相同的克里斯托费尔符号。沿$\boldsymbol{\alpha}$的场$\mathbf{w} = a\,\mathbf{x}_u + b\,\mathbf{x}_v$变为沿$\boldsymbol{\varphi} \circ \boldsymbol{\alpha}$的场$d\boldsymbol{\varphi}(\mathbf{w}) = a\,\bar{\mathbf{x}}_u + b\,\bar{\mathbf{x}}_v$，其中$a$和$b$相同。因此@eq:geo-covariant-chart给出
$$ \frac{D}{dt}\, d\boldsymbol{\varphi}(\mathbf{w}) = d\boldsymbol{\varphi}\Big( \frac{D\mathbf{w}}{dt} \Big) . $$ {#eq:geo-covariant-isometry}
局部等距保持协变导数，如同所有内蕴量一样。

协变导数遵循普通导数的规则。

::: proposition prop:geo-covariant-rules (协变导数的法则)
设$\mathbf{v}$和$\mathbf{w}$是沿$\boldsymbol{\alpha}$的切向量场，设$f$是定义在$I$上的光滑函数。则
$$ \frac{D(\mathbf{v} + \mathbf{w})}{dt} = \frac{D\mathbf{v}}{dt} + \frac{D\mathbf{w}}{dt} , \qquad \frac{D(f\mathbf{w})}{dt} = f'\,\mathbf{w} + f\,\frac{D\mathbf{w}}{dt} , \qquad \frac{d}{dt} \langle \mathbf{v}, \mathbf{w} \rangle = \Big\langle \frac{D\mathbf{v}}{dt}, \mathbf{w} \Big\rangle + \Big\langle \mathbf{v}, \frac{D\mathbf{w}}{dt} \Big\rangle . $$ {#eq:geo-covariant-rules}
:::

::: proof
投影到$T_{\boldsymbol{\alpha}(t)}S$上是线性的，因此第一条规则由$(\mathbf{v} + \mathbf{w})' = \mathbf{v}' + \mathbf{w}'$得出。第二条由$(f\mathbf{w})' = f'\mathbf{w} + f\mathbf{w}'$得出，因为$f'\mathbf{w}$是切向量。对于第三条，$\langle \mathbf{v}, \mathbf{w} \rangle' = \langle \mathbf{v}', \mathbf{w} \rangle + \langle \mathbf{v}, \mathbf{w}' \rangle$。向量$\mathbf{w}$是切向量，因此$\langle \mathbf{v}', \mathbf{w} \rangle = \langle D\mathbf{v}/dt, \mathbf{w} \rangle$，同样地$\langle \mathbf{v}, \mathbf{w}' \rangle = \langle \mathbf{v}, D\mathbf{w}/dt \rangle$。
:::

::: lean prop:geo-covariant-rules
:::

## 平行场与平行传输

::: definition def:geo-parallel-field (平行场)
沿$\boldsymbol{\alpha}$的切向量场$\mathbf{w}$若对所有$t$都有$D\mathbf{w}/dt = \mathbf{0}$，就称为**平行场**，或称它是平行的。
:::

::: lean def:geo-parallel-field
:::

平行场只在法向方向上变化，因此曲面上的虫子看到它是不变的。在平面上，平行场就是常向量场。球面赤道的速度沿赤道是平行的。由@eq:geo-covariant-chart，场$\mathbf{w} = a\,\mathbf{x}_u + b\,\mathbf{x}_v$为平行场当且仅当
$$ \begin{aligned} a' &= -\Gamma^1_{11}\,a u' - \Gamma^1_{12}\,(a v' + b u') - \Gamma^1_{22}\,b v' , \\ b' &= -\Gamma^2_{11}\,a u' - \Gamma^2_{12}\,(a v' + b u') - \Gamma^2_{22}\,b v' . \end{aligned} $$ {#eq:geo-transport-system}
对于一条给定的曲线，这是关于$(a, b)$的线性系统，其系数是$t$的光滑函数。

::: proposition prop:geo-transport-exists (存在平行向量场)
设$\boldsymbol{\alpha} \colon [t_0, t_1] \to S$为一条曲线，$\mathbf{w}_0 \in T_{\boldsymbol{\alpha}(t_0)}S$。存在唯一一个沿$\boldsymbol{\alpha}$的平行场$\mathbf{w}$，满足$\mathbf{w}(t_0) = \mathbf{w}_0$。
:::

::: proof
首先设$\boldsymbol{\alpha}$位于一个坐标图的像中。那么@eq:geo-transport-system是$[t_0, t_1]$上的线性系统，由@thm:scv-linear-ode恰好得到一个在$t_0$处取给定值的解。一般情形下，$[t_0, t_1]$是紧致的，因此存在点$t_0 = s_0 < s_1 < \dots < s_m = t_1$，使得每个$\boldsymbol{\alpha}([s_{i-1}, s_i])$都位于某个坐标图的像中。先在$[s_0, s_1]$上求解，再由$s_1$处的值在$[s_1, s_2]$上求解，依此类推。条件$D\mathbf{w}/dt = \mathbf{0}$与坐标图无关，因此在两个坐标图重叠处解一致，该场光滑且唯一。
:::

::: definition def:geo-parallel-transport (平行移动)
设$\boldsymbol{\alpha} \colon [t_0, t_1] \to S$是从$\mathbf{p} = \boldsymbol{\alpha}(t_0)$到$\mathbf{q} = \boldsymbol{\alpha}(t_1)$的曲线。沿$\boldsymbol{\alpha}$的**平行传输**是映射$P_{\boldsymbol{\alpha}} \colon T_{\mathbf{p}}S \to T_{\mathbf{q}}S$，它将$\mathbf{w}_0$映射到$\mathbf{w}(t_1)$，其中$\mathbf{w}$是具有$\mathbf{w}(t_0) = \mathbf{w}_0$的平行场。对于分段光滑曲线，依次对每一段光滑部分进行传输。
:::

::: lean def:geo-parallel-transport
:::

::: theorem thm:geo-transport-isometry (平行移动保持内积)
平行移动$P_{\boldsymbol{\alpha}}$是$T_{\mathbf{p}}S$到$T_{\mathbf{q}}S$的线性等距变换。
:::

::: proof
若$\mathbf{v}$和$\mathbf{w}$是平行的，则由@eq:geo-covariant-rules，对每个数$c$，$c\mathbf{v} + \mathbf{w}$也是平行的。由唯一性，它是初值为$c\mathbf{v}_0 + \mathbf{w}_0$的平行场，因此$P_{\boldsymbol{\alpha}}$是线性的。由@eq:geo-covariant-rules的第三条规则，$\langle \mathbf{v}, \mathbf{w} \rangle' = 0$，所以$\langle \mathbf{v}(t_1), \mathbf{w}(t_1) \rangle = \langle \mathbf{v}_0, \mathbf{w}_0 \rangle$。保持内积的线性映射是单射，且$T_{\mathbf{p}}S$与$T_{\mathbf{q}}S$维数相同，因此$P_{\boldsymbol{\alpha}}$是满射。
:::

::: lean thm:geo-transport-isometry
:::

因此平行场保持其长度，两个平行场保持它们之间的夹角。在平面上，沿从$\mathbf{p}$到$\mathbf{q}$的任意曲线移动都是恒等映射。在曲面上，移动依赖于曲线，沿闭合曲线移动可能使向量发生旋转。

## 沿纬圈的移动

::: example ex:geo-transport-latitude (沿纬圈)
取单位球面的坐标图$\mathbf{x}(u, v) = (\cos v\cos u, \cos v\sin u, \sin v)$，其中经度为$u$，纬度为$v$。它是具有$\varphi = \cos v$的旋转曲面的坐标图，因此由@ex:egr-revolution，非零的符号是$\Gamma^1_{12} = -\tan v$和$\Gamma^2_{11} = \sin v\cos v$。设$0 < v_0 < \pi/2$，并对$0 \le t \le 2\pi$设$\boldsymbol{\alpha}(t) = \mathbf{x}(t, v_0)$。则$u' = 1$和$v' = 0$，而@eq:geo-transport-system变为
$$ a' = \tan v_0 \, b , \qquad b' = -\sin v_0\cos v_0 \, a . $$
向量$\mathbf{e}_1 = \mathbf{x}_u/\cos v_0$和$\mathbf{e}_2 = \mathbf{x}_v$是沿$\boldsymbol{\alpha}$处切平面的标准正交基，且$\mathbf{w} = A\,\mathbf{e}_1 + B\,\mathbf{e}_2$，其中$A = a\cos v_0$和$B = b$。令$s = \sin v_0$，该系统变为$A' = sB$、$B' = -sA$，所以
$$ \begin{pmatrix} A(t) \\ B(t) \end{pmatrix} = \begin{pmatrix} \cos st & \sin st \\ -\sin st & \cos st \end{pmatrix} \begin{pmatrix} A(0) \\ B(0) \end{pmatrix} . $$ {#eq:geo-latitude-rotation}
场以恒定速率$s$相对于基准$\mathbf{e}_1$、$\mathbf{e}_2$旋转，基准本身转一圈后回到初始位置。转一圈后，向量转过的角度为$-2\pi\sin v_0$。在赤道处它不发生转动，在靠近极点处则几乎转了一整圈。
:::

一个圆锥解释了角度。设$C$为与球面沿圆周相切的圆锥，其顶点位于轴线上，高度为$1/\sin v_0$。在圆周上，圆锥与球面具有相同的切平面。沿该圆周的场的协变导数仅依赖于该场及其切平面。因此，一个沿圆周的场在球面上平行，当且仅当它在圆锥上平行。从顶点到圆周的距离（沿圆锥）是$\cos v_0/\sin v_0$，圆周的长度是$2\pi\cos v_0$。因此，将圆锥沿一条从顶点出发的直线剪开并展开后，得到一个半径为$\cot v_0$、角度为$2\pi\cos v_0/\cot v_0 = 2\pi\sin v_0$（@exr:ffm-cone）的平面扇形。展开是一种局部等距映射，因此由@eq:geo-covariant-isometry可知，它将圆锥上的平行场映射为平面上的平行场，这些场是常量。@fig:geo-transport-latitude显示了扇形上的常量场。当我们把扇形卷回时，两条边相遇，最终指向顶点的方向与初始方向相差扇形的角度。

::: figure fig:geo-transport-latitude {fig=g3-geo-transport-latitude width=1.0}
(a) 单位球面上的一个向量沿纬线圆$v_0 = 0.6$平行移动一周：图中在十二个点处画出该向量，并画出沿该圆与球面相切的圆锥。终点的向量与起点的向量相差角度$2\pi\sin v_0$。(b) 将圆锥展平为半径为$\cot v_0$、圆心角为$2\pi\sin v_0$的扇形，在该扇形上平行场是常向量场。计算机用@alg:geo-transport的 Runge-Kutta 方法求解@eq:geo-transport-system，并检验@eq:geo-latitude-rotation，精度达到$10^{-9}$。
:::

球面上圆上方帽状区域的面积是$2\pi(1 - \sin v_0)$。直到一个倍数的$2\pi$，运输的角度$-2\pi\sin v_0$等于这个面积，即帽状区域上$K = 1$的积分。这并非偶然。第九章证明，围绕一个小区域边界进行运输时，向量的转向角度等于该区域内$K$的积分。

::: check chk:geo-covariant
1. 设$\mathbf{w}$为$xy$平面内一条曲线上的切向量场。证明$D\mathbf{w}/dt = \mathbf{w}'$。
2. 球面图@ex:geo-transport-latitude中的赤道$v = 0$上，场$\mathbf{x}_v$是否平行？在圆$v = \pi/4$上它是否平行？
3. 在哪个纬度上，绕圈传输会使每个向量变为它的相反向量？
:::
