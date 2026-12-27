---
title: 向量场与庞加莱-霍普夫定理
---

在任何一个时刻，地球上每处的风都有方向和速度。是否总有一处没有风？答案是肯定的，原因在于数字$\chi(S^2) = 2$。在环形的行星上，风可能处处都在吹。所用的工具是向量场零点的指数：它是一个整数，表示场绕零点转了几圈。这个定理说，这些数加起来等于$\chi(S)$。

## 平面上的零点

先看平面上的四个向量场，见@fig:ggb-indices。沿圆周$(r\cos t, r\sin t)$逆时针绕原点一圈，观察向量场的指向。

1. 向量场$(x, y)$的方向背离原点。在圆周上它是$r(\cos t, \sin t)$，逆时针转一圈。
2. 向量场$(-y, x)$绕原点旋转。在圆周上它是$r(-\sin t, \cos t) = r(\cos(t + \frac{\pi}{2}), \sin(t + \frac{\pi}{2}))$，也逆时针转一圈。
3. 这个区域$(x, -y)$是一个鞍点。在圆上它表现为$r(\cos t, -\sin t) = r(\cos(-t), \sin(-t))$，并且顺时针旋转一圈。
4. 该向量场$(x^2 - y^2, \ 2xy)$是$z = x + iy$的平方$z^2$。在圆上，它表现为$r^2(\cos 2t, \sin 2t)$，并逆时针旋转两次。

转弯次数是场线所形成的闭合曲线相对于$\mathbf{0}$（@def:winding-number）的绕数。对于曲线$(\cos nt, \sin nt)$，当$0 \le t \le 2\pi$时，@eq:li-winding给出$\frac{1}{2\pi}\int_0^{2\pi} n\,dt = n$。因此，四个零点的索引分别为$1$、$1$、$-1$和$2$。

::: figure fig:ggb-indices {fig=g3-ggb-indices width=1.0}
平面上四个在原点处为零的向量场：$(x, y)$、$(-y, x)$、$(x, -y)$和$(x^2 - y^2, 2xy)$。在虚线圆上，该向量场有几个箭头被画成深色。当点沿圆逆时针绕行一圈时，该向量场分别旋转$1$、$1$、$-1$和$2$次。这些就是零点的索引。
:::

## 曲面上的索引

有向曲面$S$上的向量场是從$S$到$\mathbb{R}^3$的光滑映射$\mathbf{w}$，且对每个$\mathbf{p}$都有$\mathbf{w}(\mathbf{p}) \in T_{\mathbf{p}}S$。光滑的意思是，对每个坐标图$\mathbf{x}$，$\mathbf{w} \circ \mathbf{x}$都是光滑的。向量场$\mathbf{w}$的零点$\mathbf{p}$是孤立的，如果$\mathbf{p}$的某个邻域内没有其他零点。

在曲面上没有固定的参考方向来计数旋转，因此我们使用正则图$\mathbf{e}_1$$\mathbf{e}_2$的框架（@eq:lgb-frame）。设$\mathbf{x} \colon U \to S$为一个正则图。该场给出光滑映射
$$ \mathbf{c}(u, v) = \big( \mathbf{w} \cdot \mathbf{e}_1, \ \mathbf{w} \cdot \mathbf{e}_2 \big) \quad \text{at } \mathbf{x}(u, v) , $$ {#eq:ggb-components}
从$U$到$\mathbb{R}^2$，它在$\mathbf{w}$的零点处恰好等于$\mathbf{0}$。

::: definition def:ggb-index (零点的索引)
设$\mathbf{p}$是向量场$\mathbf{w}$在定向曲面上的一个孤立零点，设$\mathbf{x} \colon U \to S$为一个正则坐标图，且满足$\mathbf{x}(\mathbf{q}) = \mathbf{p}$。设$r > 0$足够小，使得以$\mathbf{q}$为中心、半径为$r$的闭圆盘包含于$U$内，并且不含其他零点。对$0 \le t \le 2\pi$，定义$\boldsymbol{\beta}_r(t) = \mathbf{q} + r(\cos t, \sin t)$。向量场$\mathbf{w}$在$\mathbf{p}$处的**索引**是环绕数
$$ I_{\mathbf{p}}(\mathbf{w}) = w(\mathbf{c} \circ \boldsymbol{\beta}_r, \mathbf{0}) . $$ {#eq:ggb-index}
:::

由@thm:winding-integer可知它是整数。它计算的是沿$\mathbf{p}$逆时针绕行一周时，$\mathbf{w}$相对于框架的旋转圈数。在满足$\mathbf{w}(\mathbf{p}) \ne \mathbf{0}$的点$\mathbf{p}$处，同一个数等于$0$，因为当$r$很小时，曲线$\mathbf{c} \circ \boldsymbol{\beta}_r$始终靠近$\mathbf{c}(\mathbf{q}) \ne \mathbf{0}$，处在一个不含$\mathbf{0}$的开半平面内（@prop:li-winding-rules）。

写 $\mathbf{c} = (c_1, c_2)$。当 $\mathbf{c} \ne \mathbf{0}$ 时，代入
$$ P = \frac{c_1 \, \partial_u c_2 - c_2 \, \partial_u c_1}{c_1^2 + c_2^2} , \qquad Q = \frac{c_1 \, \partial_v c_2 - c_2 \, \partial_v c_1}{c_1^2 + c_2^2} . $$
由链式法则，形式$P\,du + Q\,dv$沿$U$中闭曲线$\boldsymbol{\beta}$的线积分，等于@eq:li-winding中的形式沿$\mathbf{c} \circ \boldsymbol{\beta}$的线积分，所以它等于$2\pi\,w(\mathbf{c} \circ \boldsymbol{\beta}, \mathbf{0})$。在每个满足$\mathbf{c} \ne \mathbf{0}$的点附近，映射$\mathbf{c}/\lVert \mathbf{c} \rVert$有光滑的角度函数$\psi$，并且$P = \psi_u$，$Q = \psi_v$。因此$Q_u - P_v = \psi_{vu} - \psi_{uv} = 0$。

::: lemma lem:ggb-index-region (简单区域内的零点)
设$\mathbf{x} \colon U \to S$为一个正则坐标图，设$R = \mathbf{x}(D)$是该坐标图中的一个单连通区域，其正向边界为$\boldsymbol{\alpha} = \mathbf{x} \circ \boldsymbol{\beta}$。设$\mathbf{w}$为一个在$\boldsymbol{\alpha}$上无零点、且在$R$内仅有有限个零点$\mathbf{p}_1, \dots, \mathbf{p}_k$的向量场，满足$\mathbf{p}_j = \mathbf{x}(\mathbf{q}_j)$。设$\mathbf{u} = \mathbf{w}/\lVert \mathbf{w} \rVert$沿$\boldsymbol{\alpha}$，弧长为$s$。则：

1. $w(\mathbf{c} \circ \boldsymbol{\beta}, \mathbf{0}) = \sum_{j=1}^{k} w(\mathbf{c} \circ \boldsymbol{\beta}_j, \mathbf{0})$，其中$\boldsymbol{\beta}_j$是以$\mathbf{q}_j$为圆心逆时针绕行的圆，其闭圆盘位于$\boldsymbol{\beta}$内部，且不含其他零点；
2. $2\pi\,w(\mathbf{c} \circ \boldsymbol{\beta}, \mathbf{0}) = \displaystyle\oint_{\boldsymbol{\alpha}} \Big[ \frac{D\mathbf{u}}{ds} \Big] ds + \iint_R K\,dA$.
:::

::: proof
1. 把圆缩小，直到它们的闭圆盘互不相交。设$D'$为$D$去掉这些圆的内部。函数$P$和$Q$在包含$D'$的开集上是$C^1$类，即$U$去掉零点。由格林公式（@thm:green-general）得
$$ \oint_{\boldsymbol{\beta}} P\,du + Q\,dv - \sum_{j=1}^{k} \oint_{\boldsymbol{\beta}_j} P\,du + Q\,dv = \iint_{D'} (Q_u - P_v)\,du\,dv = 0 , $$
因为圆在$\partial D'$中按顺时针运行。两边除以$2\pi$。对于先选取的圆，它们可能更大，对较大圆与较小圆之间的区域应用同样的论证。每个圆给出相同的环绕数。
2. 设 $\psi$ 为 $\mathbf{u}$ 相对于 $\mathbf{e}_1$ 沿整个闭曲线 $\boldsymbol{\alpha}$ 的角。它在顶点处也连续，因为 $\mathbf{u}$ 是 $S$ 上的场，而非曲线的切线。其总变化为 $2\pi\,w(\mathbf{c} \circ \boldsymbol{\beta}, \mathbf{0})$。由 @eq:lgb-frame-derivative，在每一条边 $[D\mathbf{u}/ds] = \psi' + a\,u' + b\,v'$ 上。将各边上的积分相加。这些项 $\psi'$ 给出 $2\pi\,w(\mathbf{c} \circ \boldsymbol{\beta}, \mathbf{0})$。函数 $a$ 与 $b$ 在 $U$ 上光滑，其包含 $D$，因此格林定理与 @eq:lgb-frame-curvature 给出
$$ \oint_{\boldsymbol{\beta}} a\,du + b\,dv = \iint_D (b_u - a_v)\,du\,dv = -\iint_R K\,dA , $$
如同证明@thm:lgb-gauss-bonnet一样。所以$\oint [D\mathbf{u}/ds]\,ds = 2\pi\,w(\mathbf{c} \circ \boldsymbol{\beta}, \mathbf{0}) - \iint_R K\,dA$。
:::

::: proposition prop:ggb-index-independent (这个索引是良好定义的)
索引$I_{\mathbf{p}}(\mathbf{w})$与半径$r$或正则坐标图$\mathbf{x}$无关。
:::

::: proof
半径：@lem:ggb-index-region的第1项中，$D$是较大半径的圆盘，$k = 1$，这说明两个圆给出相同的环绕数。

坐标图：设$\mathbf{x}$和$\mathbf{y}$是正则坐标图，且$\mathbf{x}(\mathbf{q}) = \mathbf{y}(\mathbf{q}') = \mathbf{p}$。选取足够小的$r$，使得对以$\mathbf{q}'$为中心、半径为$r$的闭圆盘$\bar{B}$，有$R = \mathbf{y}(\bar{B})$，它落在$\mathbf{x}$的像中，而且除$\mathbf{p}$外不含其他零点。映射$\mathbf{x}^{-1} \circ \mathbf{y}$是微分同胚。它把圆映成简单闭曲线$\boldsymbol{\beta}$，并把开圆盘映成连通开集，其边界是$\boldsymbol{\beta}$，即$\boldsymbol{\beta}$的内部（@thm:jordan-curve）。所以在两个坐标图中$R$都是简单区域。它的正向边界$\boldsymbol{\alpha}$在两个坐标图中相同，因为该曲线上在各点处有$\mathbf{N} \times \boldsymbol{\alpha}'$指向$R$内部（@sec:ggb-triangulations）。对于坐标图$\mathbf{x}$，@lem:ggb-index-region的第1项说明沿$\boldsymbol{\beta}$的环绕数等于在$\mathbf{x}$中计算的索引，第2项说明$2\pi$乘以它等于
$$ \oint_{\boldsymbol{\alpha}} \Big[ \frac{D\mathbf{u}}{ds} \Big] ds + \iint_R K\,dA . $$
对于坐标图$\mathbf{y}$和圆，第2项把$2\pi$乘以在$\mathbf{y}$中计算的索引，结果与上述表达式相同。这个表达式与坐标图无关。所以两个索引一致。
:::

## 定理

一个向量场的索引之和与该向量场无关。这称为**庞加莱-霍普夫定理**。

::: theorem thm:ggb-poincare-hopf (Poincaré–Hopf 定理)
设$S$是紧致定向曲面，$\mathbf{w}$是$S$上的向量场，其零点是孤立的。那么$\mathbf{w}$只有有限个零点$\mathbf{p}_1, \dots, \mathbf{p}_k$，并且
$$ \sum_{j=1}^{k} I_{\mathbf{p}_j}(\mathbf{w}) = \chi(S) . $$ {#eq:ggb-poincare-hopf}
:::

::: proof
如果存在无穷多个零点，它们在紧集$S$中必有一个聚点。这个点是一个零点，因为$\mathbf{w}$是连续的，且它不是孤立的。所以零点是有限个。

由@thm:ggb-triangulations-exist可知，$T_1, \dots, T_F$是$S$的一个三角剖分，其中每个零点位于某个三角形内部，不在边上。每个三角形在正坐标图中都是一个简单区域，且$\mathbf{w}$在其边界上没有零点。由@lem:ggb-index-region和@prop:ggb-index-independent可知，
$$ 2\pi \sum_{\mathbf{p}_j \in T_i} I_{\mathbf{p}_j}(\mathbf{w}) = \oint_{\partial T_i} \Big[ \frac{D\mathbf{u}}{ds} \Big] ds + \iint_{T_i} K\,dA $$
对每个$i$，有$\mathbf{u} = \mathbf{w}/\lVert \mathbf{w} \rVert$。把这$F$个方程相加。每个零点恰好在一个三角形内，所以左边相加等于$2\pi$乘以所有索引之和。每条边属于两个三角形，而这两个三角形沿它方向相反。如果$\tilde{\boldsymbol{\alpha}}(s) = \boldsymbol{\alpha}(\ell - s)$且$\tilde{\mathbf{u}}(s) = \mathbf{u}(\ell - s)$，那么由$\tilde{\mathbf{u}}' = -\mathbf{u}'$和@eq:lgb-algebraic得$[D\tilde{\mathbf{u}}/ds] = -[D\mathbf{u}/ds]$。所以线积分两两抵消。$K$的积分加起来是$\iint_S K\,dA$，由@thm:ggb-gauss-bonnet它等于$2\pi\chi(S)$。
:::

在平面上，框架是常值的，$K = 0$，@lem:ggb-index-region的第1项就是熟悉的事实：沿大曲线的环绕数等于其内部各索引之和。

下一个定理叫作**毛球定理**：球面上的头发不可能梳得处处平顺而不留一个旋，也就是头发竖起来的一点。

::: theorem thm:ggb-hairy-ball (毛球定理)
设$S$是紧致定向曲面，且$\chi(S) \ne 0$，例如同胚于球面的曲面。那么$S$上的每个向量场都有零点。
:::

::: proof
如果$\mathbf{w}$没有零点，那么它的零点都是孤立的（因为根本没有），并且@eq:ggb-poincare-hopf变成$0 = \chi(S)$。
:::

在亏格为$g \ge 2$的紧致曲面上，有$\chi(S) < 0$。该曲面上的每一个向量场都有零点，若这些零点是孤立的，则至少有一个零点具有负指数。

## 例

::: example ex:ggb-sphere-field (球面上的一个带一个零点的向量场)
设$\mathbf{x}(u, v) = (2u, \ 2v, \ 1 - u^2 - v^2)/(1 + u^2 + v^2)$是从南极出发的单位球面立体投影坐标图，满足$\mathbf{x}(0, 0) = \mathbf{n} = (0, 0, 1)$，设$\mathbf{y}(s, t) = (2s, \ 2t, \ s^2 + t^2 - 1)/(1 + s^2 + t^2)$是从北极出发的坐标图，$\mathbf{n}$为北极。那么$\mathbf{y}(s, t) = \mathbf{x}(u, v)$当$(u, v) = (s, t)/(s^2 + t^2)$。设$S^2 \setminus \{\mathbf{n}\}$上$\mathbf{w} = \mathbf{y}_s$，且$\mathbf{w}(\mathbf{n}) = \mathbf{0}$。这个向量场除$\mathbf{n}$以外没有零点，@fig:ggb-sphere-field说明了这一点。

由链式法则$\mathbf{y}_s = \mathbf{x}_u \, \partial_s u + \mathbf{x}_v \, \partial_s v$，再结合$\rho^2 = s^2 + t^2$，可得$\partial_s u = (t^2 - s^2)/\rho^4$和$\partial_s v = -2st/\rho^4$。换成变量$u$、$v$，其中$s = u/(u^2 + v^2)$、$t = v/(u^2 + v^2)$，它们变为$v^2 - u^2$和$-2uv$。因此在坐标图$\mathbf{x}$中，
$$ \mathbf{w} = (v^2 - u^2)\,\mathbf{x}_u - 2uv\,\mathbf{x}_v , $$
它在$(0, 0)$附近光滑，在$\mathbf{n}$处也光滑。坐标图$\mathbf{x}$对外法向为正，且是等温的，满足$\lVert \mathbf{x}_u \rVert = \lVert \mathbf{x}_v \rVert = \lambda = 2/(1 + u^2 + v^2)$和$\mathbf{x}_u \cdot \mathbf{x}_v = 0$（@prop:lgb-hemisphere）。所以$\mathbf{e}_1 = \mathbf{x}_u/\lambda$、$\mathbf{e}_2 = \mathbf{x}_v/\lambda$，并且
$$ \mathbf{c} = -\lambda\,(u^2 - v^2, \ 2uv) . $$
在圆$(r\cos\tau, r\sin\tau)$上，这个场为$-\lambda r^2(\cos 2\tau, \sin 2\tau) = \lambda r^2(\cos(2\tau + \pi), \sin(2\tau + \pi))$，它绕了两圈。所以$I_{\mathbf{n}}(\mathbf{w}) = 2 = \chi(S^2)$，正如@thm:ggb-poincare-hopf所说。
:::

::: figure fig:ggb-sphere-field {fig=g3-ggb-sphere-field width=0.9}
单位球面@ex:ggb-sphere-field上的场$\mathbf{w}$。它的流线是经过北极$\mathbf{n}$的圆，在北极处都沿同一个方向相切。唯一的零点在$\mathbf{n}$，其指标为$2$。左：从侧面看到的球面。右：在坐标图$\mathbf{x}$中$\mathbf{n}$附近的场，它是$-(u^2 - v^2, 2uv)$乘以一个正因子。
:::

::: example ex:ggb-torus-field (环面上没有零点的场)
在旋转环面$\mathbf{x}(u, v) = ((a + r\cos v)\cos u, \ (a + r\cos v)\sin u, \ r\sin v)$上，场$\mathbf{w} = \mathbf{x}_u$与纬线相切，且$\lVert \mathbf{x}_u \rVert = a + r\cos v > 0$。所以它没有零点，正如@fig:ggb-torus-field所示。沿经线方向的场$\mathbf{x}_v$，满足$\lVert \mathbf{x}_v \rVert = r$，也没有零点。这与$\chi = 0$一致：没有零点，求和为$0$。
:::

::: figure fig:ggb-torus-field {fig=g3-ggb-torus-field width=0.9}
旋转环面上无零点的两个场：沿纬线的场$\mathbf{x}_u$（左）和沿经线的场$\mathbf{x}_v$（右）。
:::

::: example ex:ggb-height-gradient (球面上高度的梯度)
在单位球面上，令$\mathbf{w}$为$\mathbf{e}_3 = (0, 0, 1)$与球面$S^2$相切的分量，即$\mathbf{w}(\mathbf{p}) = \mathbf{e}_3 - p_3\,\mathbf{p}$。它沿球面向上，指向北极，零点为两个极点。在@ex:ggb-sphere-field的坐标图$\mathbf{x}$中，高度为$z = (1 - u^2 - v^2)/(1 + u^2 + v^2)$，且$\mathbf{w} \cdot \mathbf{x}_u = \mathbf{e}_3 \cdot \mathbf{x}_u = z_u = -4u/(1 + u^2 + v^2)^2$；对于$v$同样如此。所以$\mathbf{c}$是$(u, v)$的负倍数，它在圆上绕一圈：北极处的指标为$1$。在南极处，场沿所有方向都背离极点，在坐标图$\mathbf{y}$中交换$s$和$t$后，同样的计算使其为正，再次得到$1$。总和为$2 = \chi(S^2)$。
:::

::: pitfall pit:ggb-index-sink
指标表示场如何旋转，而不是场指向内还是向外。源$(x, y)$和汇$(-x, -y)$的指标都是$1$：在圆上，汇是$r(\cos(t + \pi), \sin(t + \pi))$，它也逆时针绕一圈。鞍点的指标是$-1$。在@ex:ggb-height-gradient中，场指向北极，背离南极，两个指标都是$1$。
:::

::: check chk:ggb-poincare-hopf
1. 求平面场$(y, x)$和$(-y, -x)$在$\mathbf{0}$处的指标。
2. 亏格为$2$的曲面上的场只有指标为$-1$的零点。这样的零点有多少个？
3. 为何@thm:ggb-hairy-ball不适用于环面？
:::
