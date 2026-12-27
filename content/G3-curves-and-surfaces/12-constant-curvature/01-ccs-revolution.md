---
title: 常曲率旋转曲面
---

当旋转曲面的轮廓满足一个二阶线性微分方程时，该曲面具有常曲率。本节对$K = 0$、$1$和$-1$求解该方程，并在这些解中找到伪球面。

## 轮廓方程

设$\boldsymbol{\beta}(s) = (\varphi(s), \psi(s))$是$xz$平面中按弧长参数化的曲线，且满足$\varphi > 0$。将它绕$z$轴旋转，得到坐标卡
$$ \mathbf{x}(s, \theta) = \big( \varphi(s)\cos\theta, \ \varphi(s)\sin\theta, \ \psi(s) \big) , $$ {#eq:ccs-chart}
其中$E = 1$、$F = 0$、$G = \varphi^2$且$K = -\varphi''/\varphi$（@prop:gcv-revolution）。所以$K$为常数，当且仅当
$$ \varphi'' + K\varphi = 0 . $$ {#eq:ccs-profile}
由于$\varphi'^2 + \psi'^2 = 1$，高度为
$$ \psi(s) = \int_0^s \sqrt{1 - \varphi'(t)^2}\, dt , $$ {#eq:ccs-height}
相差一个符号和常数。所以@eq:ccs-profile的解只在其上$\lvert \varphi' \rvert \le 1$的区间上给出轮廓。

位似$\mathbf{p} \mapsto c\,\mathbf{p}$（$c > 0$）把长度乘以$c$，把高斯曲率乘以$1/c^2$。所以只需找出满足$K = 1$、$0$和$-1$的曲面。

::: theorem thm:ccs-revolution (常曲率旋转曲面)
设$S$为一个旋转曲面，其轮廓曲线$(\varphi, \psi)$在某个区间上以弧长参数化，且满足$\varphi > 0$，并设$K$在$S$上为常数。经过对$s$的平移，以及必要时的变换$s \mapsto -s$后，函数$\varphi$为以下形式之一，且$\psi$由@eq:ccs-height给出。

1. 如果 $K = 0$，则 $\varphi = as + b$，其中 $\lvert a \rvert \le 1$。
2. 如果$K = 1$，则$\varphi = C\cos s$，其中$C > 0$。
3. 如果$K = -1$，则$\varphi = C\cosh s$或$\varphi = C\sinh s$，其中$C > 0$，或者$\varphi = e^{-s}$。
:::

::: proof
@eq:ccs-profile的解是：当$K = 0$时，解为$as + b$，以及$\lvert a \rvert = \lvert \varphi' \rvert \le 1$。当$K = 1$时，解为$A\cos s + B\sin s = C\cos(s - s_0)$，其中$C = \sqrt{A^2 + B^2}$，以及$C > 0$，因为$\varphi > 0$。当$K = -1$时，解为$\varphi = A\cosh s + B\sinh s$。

- 如果$\lvert A \rvert > \lvert B \rvert$，令$C = \sqrt{A^2 - B^2}$和$\tanh s_0 = -B/A$。则$\varphi = \pm C\cosh(s - s_0)$，而$\varphi > 0$给出符号$+$。
- 如果$\lvert A \rvert < \lvert B \rvert$，令$C = \sqrt{B^2 - A^2}$和$\tanh s_0 = -A/B$。则$\varphi = \pm C\sinh(s - s_0)$。变换$s \mapsto -s$会改变符号，因为$\sinh$是奇函数。
- 如果$\lvert A \rvert = \lvert B \rvert$，则$\varphi = A e^{\pm s}$，其中$A > 0$。作变换$s \mapsto -s$得到$A e^{-s}$，再平移$\log A$得到$e^{-s}$。

情形$A = B = 0$不会出现，因为$\varphi > 0$。
:::

::: lean thm:ccs-revolution
:::

## 曲率为1与曲率为0

当$K = 1$且$C = 1$时，轮廓是$(\cos s, \sin s)$，而$S$是去掉两极的单位球面。当$C < 1$时，有$\lvert \varphi' \rvert = C\lvert \sin s \rvert < 1$，并且在$(-\pi/2, \pi/2)$上的轮廓两端都到达轴线。在两端处，它与轴线成非零夹角，因为$\boldsymbol{\beta}' = (\mp C, \sqrt{1 - C^2})$在$s = \pm\pi/2$处成立。该曲面是一个[纺锤体]{.idx}，它有两个像圆锥顶点那样的顶点。当$C > 1$时，轮廓只存在于$\lvert \sin s \rvert \le 1/C$的区域。在两端有$\psi' = 0$，因此切平面是水平的，轮廓无法再按$\lvert \varphi' \rvert \le 1$延伸。该曲面是一个[鼓包]{.idx}，即两个半径为$\sqrt{C^2 - 1}$的圆之间的桶形曲面。@fig:ccs-revolution展示了一个纺锤体和一个鼓包。只有$C = 1$给出没有顶点也没有边界的紧致曲面，而@sec:ccs-liebmann中的利布曼定理说明这并非偶然。

当$K = 0$时，轮廓是一条直线。当$a = 0$时，它给出圆柱；当$0 < \lvert a \rvert < 1$时，给出圆锥；当$\lvert a \rvert = 1$时，给出平面环带。

## 曲率为$-1$

$K = -1$的三种情形给出三个曲面。

- [双曲面型]{.idx}，$\varphi = C\cosh s$在$\lvert s \rvert \le \operatorname{arsinh}(1/C)$上。它是一个线轴形的曲面，其最窄的圆位于$s = 0$，半径为$C$。在两端有$\lvert \varphi' \rvert = 1$，因此那里的切平面是水平的，半径为$\sqrt{C^2 + 1}$。
- [锥面型]{.idx}，$\varphi = C\sinh s$在$0 < s \le \operatorname{arcosh}(1/C)$上，需要$C < 1$。在$s = 0$处，轮廓与轴线成非零夹角，就像圆锥一样。在另一端，切平面是水平的。
- 情形$\varphi = e^{-s}$，其中$s > 0$。在$s = 0$处，半径为$1$，切平面是水平的。当$s \to \infty$时，曲面靠近轴线，但永远不到达轴线。这就是下一定义中的伪球面。

::: figure fig:ccs-revolution {fig=g3-ccs-revolution width=1.0}
常曲率旋转曲面。上图：$K = 1$，球面（$C = 1$）、纺锤体（$C = 0.7$）和鼓包（$C = 1.5$）。下图：$K = -1$，双曲面型（$C = 1$）、锥面型（$C = 0.5$）和伪球面。
:::

具有$K = -1$的曲面，没有一个能越过其边缘以相同的曲率继续延伸。希尔伯特在@sec:ccs-hilbert中证明，这对所有具有$K = -1$的曲面都成立，而不仅限于旋转曲面。

## 曳物线与伪球面

::: definition def:ccs-pseudosphere (曳物线与伪球面)
**曳物线**是这条曲线：
$$ \boldsymbol{\beta}(v) = \Big( \sin v, \ \cos v + \log\tan\frac{v}{2} \Big) , \qquad 0 < v < \pi , $$ {#eq:ccs-tractrix}
在$xz$平面中。**伪球面**是这样一个旋转曲面：将它满足$\pi/2 < v < \pi$的那一段绕$z$轴旋转得到。
:::

::: lean def:ccs-pseudosphere
:::

当$\boldsymbol{\beta}(v) = (x, z)$时，曳物线有$\boldsymbol{\beta}(\pi/2) = (1, 0)$和$\boldsymbol{\beta}(\pi - v) = (x, -z)$。因此它的两半关于$x$轴互为镜像。它的速度是
$$ \boldsymbol{\beta}'(v) = \Big( \cos v, \ -\sin v + \frac{1}{\sin v} \Big) = \frac{\cos v}{\sin v}\,(\sin v, \cos v) , $$
它在$v = \pi/2$处等于$\mathbf{0}$，曲线在那里有一个尖点。这个名称来自拉丁语 *trahere*，意为“拖”。在平面上，一个重物系在长为$1$的绳子上；一只手沿$z$轴行走并拖着它，重物就沿曳物线移动，因为绳子始终与它的路径相切。@fig:ccs-tractrix展示了这一性质。

::: proposition prop:ccs-pseudosphere (伪球面)
1. 当$v \ne \pi/2$时，曳物线在$\boldsymbol{\beta}(v)$处的切线与$z$轴相交，交点与$\boldsymbol{\beta}(v)$的距离为$1$。
2. 令$s = -\log\sin v$，其中$\pi/2 < v < \pi$。则$s$是曳物线的弧长参数，其取值范围为$(0, \infty)$，而伪球面有坐标图@eq:ccs-chart，其中$\varphi = e^{-s}$。它的系数为$E = 1$、$F = 0$、$G = e^{-2s}$，并且$K = -1$。
:::

::: proof
1. 切线是$\boldsymbol{\beta}(v) + \lambda\,(\sin v, \cos v)$。它与直线$x = 0$相交于$\lambda = -1$，并且$(\sin v, \cos v)$是单位向量。
2. 当$\pi/2 < v < \pi$时，$\lVert \boldsymbol{\beta}' \rVert = -\cos v/\sin v = ds/dv$。所以$s$随$v$增大，从$v = \pi/2$处的$0$到$v = \pi$处的$\infty$，并且它是一个弧长参数。于是$\varphi = \sin v = e^{-s}$，由@prop:gcv-revolution可得$K = -\varphi''/\varphi = -1$。
:::

::: lean prop:ccs-pseudosphere
:::

::: figure fig:ccs-tractrix {fig=g3-ccs-tractrix width=0.8}
曳物线@eq:ccs-tractrix，其中$z$轴画成水平方向；以及它的尖点$\boldsymbol{\beta}(\pi/2) = (1, 0)$。从曲线上任一点到$z$轴的切线段长度都是$1$。
:::

伪球面是@thm:ccs-revolution中$\varphi = e^{-s}$的情形。它的边界是圆$s = 0$，子午线经过有限长度就到达该圆。它的面积是$2\pi$（@exr:ccs-pseudosphere-area），与半径为$1$的半球面积相同。贝尔特拉米把常负曲率的曲面称为伪球面，因为它们和球面一样具有常曲率，但曲率的符号相反。

::: check chk:ccs-revolution
1. 证明：当$C = 1/2$时，纺锤体的轮廓在$s = \pi/2$处与轴线成角$\pi/6$。
2. 求当$C = 1$时双曲面型曲面两端圆的半径。
3. 证明：满足$z \ge 0$的那一半曳物线是$z = \operatorname{arcosh}(1/x) - \sqrt{1 - x^2}$在$0 < x \le 1$上的图形。
:::
