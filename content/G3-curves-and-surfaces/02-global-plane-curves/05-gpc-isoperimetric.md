---
title: 等周不等式
---

在所有周长相同的封闭围栏中，哪一个能围出最大的面积？答案是圆形。本节证明了区域的周长与面积之间的不等式$L^2 \ge 4\pi A$，且等号成立当且仅当该区域为圆形。该证明是埃哈德·施密特提出的，其方法是将曲线与同宽度的圆进行比较。

## 面积与长度

设$\boldsymbol{\beta}$是一条简单闭曲线，分段有限，每段都正则且属于$C^1$类，长度为$L$。由若尔当曲线定理（@thm:jordan-curve），它围成一个区域，记其面积为$A$。我们把曲线按该区域的正向边界来走。于是格林公式把面积表示为线积分（@prop:area-line-integral）：
$$ A = \oint_{\boldsymbol{\beta}} x\,dy = -\oint_{\boldsymbol{\beta}} y\,dx = \int_0^L x(s)\,y'(s)\,ds . $$ {#eq:gpc-area}

::: theorem thm:gpc-isoperimetric (等周不等式)
设$\boldsymbol{\beta}$是一条简单闭平面曲线，分段有限，每段都正则且属于$C^1$类，长度为$L$，并设$A$为它围成区域的面积。则
$$ L^2 \ge 4\pi A , $$ {#eq:gpc-isoperimetric}
当且仅当$\boldsymbol{\beta}$是圆时，等号成立。
:::

::: proof
设$\boldsymbol{\beta}$具有单位速度，并沿正向边界走。它的第一个坐标$x$有最大值和最小值。平移后，这些值是$r$和$-r$，其中$r > 0$，所以曲线位于直线$x = r$与$x = -r$之间，并与两条直线都相切。改变起点后，对某个$s_1 \in (0, L)$，有$x(0) = r$和$x(s_1) = -r$。

现在取以原点为圆心、半径为$r$的圆，它与同样的两条直线相切。按与曲线相同的方式取它的第一坐标。对$s \in [0, L]$，令
$$ \bar y(s) = \sqrt{r^2 - x(s)^2} \ \text{ for } 0 \le s \le s_1 , \qquad \bar y(s) = -\sqrt{r^2 - x(s)^2} \ \text{ for } s_1 \le s \le L . $$
点$\bar{\boldsymbol{\alpha}}(s) = (x(s), \bar y(s))$在圆上：当$\boldsymbol{\beta}$从右线到左线时它在上半圆，返回时在下半圆，如图@fig:gpc-schmidt。函数$F(x) = \int_{-r}^x \sqrt{r^2 - u^2}\,du$满足$F' = \sqrt{r^2 - x^2}$，因此由链式法则得
$$ -\int_0^{s_1} \bar y\,x'\,ds = -\big( F(x(s_1)) - F(x(0)) \big) = F(r) - F(-r) = \frac{\pi r^2}{2} , $$
半圆的面积。同样地，积分$[s_1, L]$等于$\pi r^2/2$。因此得到$-\int_0^L \bar y\,x'\,ds = \pi r^2$。这一步不需要$x$是单调的。

把它加到@eq:gpc-area上：
$$ A + \pi r^2 = \int_0^L \big( x\,y' - \bar y\,x' \big)\,ds = \int_0^L (x, -\bar y) \cdot (y', x')\,ds . $$
在每一点$s$，向量$(x, -\bar y)$的长度为$r$，而$(y', x')$的长度为$1$。由柯西-施瓦茨不等式，被积函数至多为$r$，所以
$$ A + \pi r^2 \le L r . $$ {#eq:gpc-schmidt}
由算术-几何平均不等式（@prop:lag-am-gm）得$2\sqrt{A\,\pi r^2} \le A + \pi r^2 \le Lr$。平方并除以$r^2$，得$4\pi A \le L^2$。

等号情形。若$L^2 = 4\pi A$，则两个不等式都取等号。由第一个不等式得$A = \pi r^2$，所以$L = 2\pi r$且$r = L/2\pi$。由@eq:gpc-schmidt，连续函数$r - (x, -\bar y) \cdot (y', x')$满足$\ge 0$，在每一段上的积分为$0$，因此它恒为$0$。柯西-施瓦茨不等式取等号给出$(x, -\bar y) = r\,(y', x')$，特别地有$x = r\,y'$。同样的论证在旋转后的坐标中也成立，且$r = L/2\pi$与方向无关。取坐标$(X, Y) = (y, -x)$，即旋转$-\pi/2$。这个旋转是保向旋转，所以曲线仍为正向。它的两条直线可写成$X = c \pm r$，其中$c$为常数，而结果$X - c = r\,dY/ds$变为$y - c = -r\,x'$。于是
$$ x^2 + (y - c)^2 = r^2\big( y'^2 + x'^2 \big) = r^2 , $$
所以$\boldsymbol{\beta}$在一个圆上。因为它是简单闭曲线，所以它恰好绕圆一周。反之，半径为$r$的圆满足$L^2 = 4\pi^2 r^2 = 4\pi A$。
:::

::: figure fig:gpc-schmidt {fig=g3-gpc-schmidt width=0.7}
施密特的比较圆。曲线位于两条直线$x = \pm r$之间，并与两条直线都相切。半径为$r$的圆与同样的两条直线相切。圆上的点$\bar{\boldsymbol{\alpha}}(s)$与$\boldsymbol{\beta}(s)$的第一坐标相同；当$\boldsymbol{\beta}$从右向左走时，该点在上半圆。
:::

## 等周比

::: definition def:gpc-isoperimetric-ratio (等周比)
长度$L$围成面积$A$的简单闭曲线，其[等周比]{.idx}为$Q = 4\pi A/L^2$。
:::

::: lean def:gpc-isoperimetric-ratio
:::

这个比值在刚体运动和缩放变换下不变。由@thm:gpc-isoperimetric，有$0 < Q \le 1$，并且只有圆满足$Q = 1$。所以$Q$衡量曲线的圆度。边长为$1$的正方形有$Q = 4\pi/16 = \pi/4 \approx 0.785$。不等式$L^2 \ge 4\pi A$就是@thm:gpc-isoperimetric中的**等周不等式**。@fig:gpc-polygons展示了正多边形的比值。

::: proposition prop:gpc-polygons (正多边形)
正$n$边形的等周比为
$$ Q_n = \frac{\pi}{n\tan(\pi/n)} . $$ {#eq:gpc-polygon-ratio}
比值随$n$增大而增大，并趋近于$1$。
:::

::: proof
取内接于单位圆的正$n$边形。它由$n$个三角形组成，每个三角形有两条边$1$，夹角为$2\pi/n$。因此$A = \frac{n}{2}\sin(2\pi/n) = n\sin(\pi/n)\cos(\pi/n)$，且每条边的长度为$2\sin(\pi/n)$，所以$L = 2n\sin(\pi/n)$。然后$Q_n = 4\pi n \sin\cos/(4n^2\sin^2) = \pi/(n\tan(\pi/n))$。

放入$x = \pi/n$，使得$Q_n = x/\tan x$与$0 < x \le \pi/3$成立。函数$g(x) = \tan x/x$的导数为$(x - \sin x\cos x)/(x^2\cos^2 x)$，由于$\sin 2x < 2x$成立，故导数为正。因此$g$递增，且$Q_n = 1/g(\pi/n)$随$n$递增。当$x \to 0$时，$\tan x/x \to 1$。
:::

::: lean prop:gpc-polygons
:::

::: figure fig:gpc-polygons {fig=g3-gpc-polygons width=1.0}
左图：边数为$n$的正$n = 3, 4, 6, 12$边形内接于单位圆。右图：@eq:gpc-polygon-ratio与$3 \le n \le 24$的比值$Q_n$，趋近于圆的值$1$。左图中四个多边形的比值$0.605$、$0.785$、$0.907$和$0.977$已标出。
:::

一个多边形是一种具有顶点的简单闭合曲线，因此该定理适用于它。在@sec:gpc-numeric中，一个程序计算了成千上万随机多边形的比值，且没有一个比具有相同边数的正多边形的比值更高。在所有$n$边形中，正多边形具有最大比值，这是一个经典定理，我们不予以证明。

还有许多其他关于@thm:gpc-isoperimetric的证明。阿道夫·胡尔维茨于1902年用傅里叶级数给出了一个证明@hurwitz1902。他将曲线的坐标用弧长表示为傅里叶级数，并比较了$L^2$和$A$公式中的系数。@exr:gpc-wirtinger对坐标为三角多项式的曲线完成了胡尔维茨的证明。

::: check chk:gpc-isoperimetric
1. 求边长为$1$和$2$的矩形以及等边三角形的等周比。
2. 周长为$100$米的封闭围栏围出一个场地。最大可能的面积是多少？
3. 在施密特的证明中，证明何时使用了曲线同时接触两条直线$x = \pm r$？
:::
