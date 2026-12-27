---
title: 四顶点定理
---

在一条闭合曲线上，曲率取到最大值和最小值，因此其导数至少有两次为零。对于椭圆而言，导数在两个轴的端点处恰好有四次为零。本节证明：对于任意一条闭合凸曲线，若其曲率为$\kappa_s > 0$，则导数为零的次数最少为四次，这是穆库帕达亚于1909年提出的定理。该证明仅使用了两个积分的消失性和一条通过曲线上两点的直线。

::: definition def:gpc-vertex (顶点)
**顶点**是$C^3$类正则平面曲线$\boldsymbol{\beta}$上的点$\boldsymbol{\beta}(s)$，满足$\kappa_s'(s) = 0$。
:::

::: lean def:gpc-vertex
:::

在任何正则参数曲线$t$中，$d\kappa_s/dt = (d\kappa_s/ds)\,(ds/dt)$与$ds/dt > 0$，因此顶点是$d\kappa_s/dt$的零点。在圆上，每个点都是一个顶点。一条闭合曲线至少有两个顶点，其中$\kappa_s$分别取得最大值和最小值（@thm:extreme-value）。

::: example ex:gpc-ellipse-vertices (椭圆的顶点)
对于椭圆 $(a\cos t, b\sin t)$ 与 $a > b > 0$，@eq:gpc-ellipse-curvature 得到 $\kappa_s = ab\,D^{-3/2}$ 与 $D = a^2\sin^2 t + b^2\cos^2 t$。然后 $dD/dt = (a^2 - b^2)\sin 2t$，所以
$$ \frac{d\kappa_s}{dt} = -\frac{3ab}{2}\,(a^2 - b^2)\,\frac{\sin 2t}{D^{5/2}} . $$
这就是$0$，正好在$\sin 2t = 0$的$t = 0, \pi/2, \pi, 3\pi/2$处。椭圆有四个顶点，即它的轴的两端。
:::

## 两个积分

::: lemma lem:gpc-moment (曲率的两个积分)
设$\boldsymbol{\beta}$为一类$C^3$的闭单位速度平面曲线，其长度为$L$。则
$$ \int_0^L \kappa_s'(s)\,ds = 0 , \qquad \int_0^L \kappa_s'(s)\,\boldsymbol{\beta}(s)\,ds = \mathbf{0} . $$ {#eq:gpc-moment}
:::

::: proof
第一个积分是 $\kappa_s(L) - \kappa_s(0) = 0$。对于第二个积分，分部积分：
$$ \int_0^L \kappa_s'\,\boldsymbol{\beta}\,ds = \big[ \kappa_s\boldsymbol{\beta} \big]_0^L - \int_0^L \kappa_s\,\mathbf{T}\,ds = -\int_0^L \kappa_s\,\mathbf{T}\,ds . $$
由于$J$是线性的且$J^2 = -I$，$(J\mathbf{T})' = J\mathbf{T}' = \kappa_s J^2\mathbf{T} = -\kappa_s\mathbf{T}$。因此最后一个积分是$-\big[ J\mathbf{T} \big]_0^L = \mathbf{0}$。
:::

::: lean lem:gpc-moment
:::

## 卵形曲线

定理的证明需要一条曲线，该曲线被一条直线分割成两段弧，分别位于直线的两侧。具有$\kappa_s > 0$和索引$1$的曲线具备这一性质。

$C^2$类闭合正则平面曲线，若处处$\kappa_s > 0$且旋转指数为$1$，则称为[卵形曲线]{.idx}。

::: proposition prop:gpc-oval (卵形曲线是简单且凸的。)
设$\boldsymbol{\beta}$为一条长度为$L$的卵形曲线，按弧长计算。

1. 对于每一个$s$，高度函数@eq:gpc-height在所有不比$s$相差$L$倍的$u$上具有$h_s(u) > 0$。因此$\boldsymbol{\beta}$是简单且凸的。
2. 设$p < q < p + L$，且$\mathbf{w} \ne \mathbf{0}$与$\boldsymbol{\beta}(q) - \boldsymbol{\beta}(p)$正交。则函数$g(s) = (\boldsymbol{\beta}(s) - \boldsymbol{\beta}(p)) \cdot \mathbf{w}$在$(p, q)$上具有一致的严格符号，在$(q, p + L)$上具有相反的严格符号。
:::

::: proof
1. 设$\theta$为一个角函数。它严格递增，因为$\theta' = \kappa_s > 0$，且$\theta(s + L) = \theta(s) + 2\pi$。由于$J\mathbf{T}(s) = \mathbf{e}(\theta(s) + \pi/2)$，
$$ h_s'(u) = \mathbf{T}(u) \cdot J\mathbf{T}(s) = \sin\big( \theta(u) - \theta(s) \big) . $$
设$u^*$为$(s, s + L)$中的参数，满足$\theta(u^*) = \theta(s) + \pi$。则$h_s' > 0$在$(s, u^*)$上成立，$h_s' < 0$在$(u^*, s + L)$上成立。因此$h_s$从$h_s(s) = 0$开始递增，随后递减至$h_s(s + L) = 0$，且在$(s, s + L)$上有$h_s > 0$。特别地，在$\boldsymbol{\beta}(u) \ne \boldsymbol{\beta}(s)$处成立，所以曲线是简单的；由@def:gpc-convex-curve可知它是凸的。

2. 首先，曲线上不存在三个共线的点。假设$\boldsymbol{\beta}(s_1), \boldsymbol{\beta}(s_2), \boldsymbol{\beta}(s_3)$共线，其中$\boldsymbol{\beta}(s_2) = \lambda\boldsymbol{\beta}(s_1) + (1 - \lambda)\boldsymbol{\beta}(s_3)$对于某些$0 < \lambda < 1$成立。函数$\mathbf{x} \mapsto (\mathbf{x} - \boldsymbol{\beta}(s_2)) \cdot J\mathbf{T}(s_2)$是仿射的，因此由第1节可知，$0 = h_{s_2}(s_2) = \lambda h_{s_2}(s_1) + (1 - \lambda) h_{s_2}(s_3) > 0$，矛盾。所以$g$在$[p, p + L)$内除了$p$和$q$外没有零点，并且在两个开弧段上严格保持符号。假设这两个弧段上的符号相同，比如处处为$g \ge 0$。则$g$在$p$处取得最小值，故$g'(p) = \mathbf{T}(p) \cdot \mathbf{w} = 0$，且$\mathbf{T}(p)$与弦平行。于是$\boldsymbol{\beta}(q)$位于$\boldsymbol{\beta}(p)$处的切线上，这与$h_p(q) > 0$矛盾。
:::

## 定理

**四顶点定理**指出，$C^3$类正则简单闭合曲线至少有四个顶点。我们针对卵形曲线证明，那里证明最短，本节最后再回到一般简单闭合曲线。@fig:gpc-four-vertex展示了一个椭圆及其四个顶点，以及一个仅有两个顶点的蚶线。

::: theorem thm:gpc-four-vertex (卵形的四顶点定理)
$C^3$类的卵形曲线至少有四个顶点。
:::

::: proof
设$\boldsymbol{\beta}$为卵形曲线，按弧长参数化，周期为$L$。若它在$[0, L)$内有无穷多个顶点，则无需证明。否则$\kappa_s'$在一个周期内只有有限个零点，且在相邻两个零点之间符号不变。沿曲线走一圈，符号改变的次数为偶数。若符号从不改变，则处处有$\kappa_s' \ge 0$或处处有$\kappa_s' \le 0$。由@lem:gpc-moment得$\int_0^L \kappa_s' = 0$，于是处处有$\kappa_s' = 0$，每个点都是顶点。

假设符号恰好在参数$p < q < p + L$处改变两次。则$\kappa_s'$在$(p, q)$上取一种符号，在$(q, p + L)$上取另一种符号，且它在$(p, q)$上并非处处为$0$。按@prop:gpc-oval第2部分取$\mathbf{w}$和$g$。则$g$在$(p, q)$上严格取一种符号，在$(q, p + L)$上取相反的符号。因此乘积$\kappa_s'\,g$在整个周期上符号相同，为$\ge 0$或$\le 0$。由@lem:gpc-moment，
$$ \int_0^L \kappa_s'(s)\,g(s)\,ds = \Big( \int_0^L \kappa_s'\,\boldsymbol{\beta}\,ds \Big) \cdot \mathbf{w} - \big( \boldsymbol{\beta}(p) \cdot \mathbf{w} \big) \int_0^L \kappa_s'\,ds = 0 . $$
连续函数若在一个周期上符号不变，且积分$0$为零，则处处为$0$。因此$\kappa_s'\,g = 0$；又因$g \ne 0$在$(p, q)$上成立，得$\kappa_s' = 0$在$(p, q)$上成立，矛盾。

符号至少改变四次，且每次改变都发生在不同的顶点。
:::

::: figure fig:gpc-four-vertex {fig=g3-gpc-four-vertex width=1.0}
椭圆$(2\cos t, \sin t)$和蚶线$r = \frac12 + \cos t$的图形，各图画出有向曲率关于$t$的函数。圆点标出顶点。椭圆有四个顶点。蚶线有$\kappa_s > 0$个，但旋转指数为$2$，所以只有两个顶点。
:::

旋转指数为$1$的假设不能去掉。蚶线$\boldsymbol{\gamma}(t) = (b + \cos t)(\cos t, \sin t)$取$b > 0$时，速度为$(b^2 + 1 + 2b\cos t)^{1/2}$，因此当$b \ne 1$时它是正则的。极坐标曲线$r(t)$的有向曲率为$(r^2 + 2r'^2 - r r'')/(r^2 + r'^2)^{3/2}$（@exr:gpc-limacon-vertices），所以这里
$$ \kappa_s(t) = \frac{b^2 + 2 + 3b\cos t}{(b^2 + 1 + 2b\cos t)^{3/2}} . $$ {#eq:gpc-limacon-curvature}
当$b = \frac12$时，分子至少为$\frac34$，因此$\kappa_s > 0$，并由@ex:gpc-index-examples得指数为$2$。导数为$d\kappa_s/dt = 3b\sin t\,(1 + b\cos t)/(b^2 + 1 + 2b\cos t)^{5/2}$；当$b = \frac12$时，它只在$t = 0$和$t = \pi$处为零。在此$\kappa_s$为$\frac{10}{9}$和$6$。因此这条曲线有两个顶点。

## 卵形曲线之外

四顶点定理对每个不是圆的$C^3$类简单闭合曲线都成立，即使$\kappa_s$变号也成立。穆库帕达亚于1909年证明卵形曲线的情形[@mukhopadhyaya1909]，阿道夫·克内泽尔于1912年证明所有简单闭合曲线的情形。所有简单闭合曲线的一个简短证明由罗伯特·奥瑟曼给出[@osserman1985]。他使用包含该曲线的最小圆。假设曲线与该圆相交成$n$个独立片段。则$n \ge 2$，或其中一段是圆弧，且曲线至少有$2n$个顶点；若某段是圆弧，则多两个[@deturck2006]。

在@thm:gpc-four-vertex的证明中，$\kappa_s'$至少改变符号四次，因此$\kappa_s$至少有两个局部极大值和两个局部极小值。反之亦然，这表明简单闭合曲线的曲率只需满足这一条件。

::: theorem thm:gpc-dahlberg (达尔伯格)
设$\kappa$是定义在圆上的连续函数，且要么为非零常数，要么至少有两个局部极大值和至少两个局部极小值。则存在一条简单闭合曲线，其在参数为$t$的点处的曲率是$\kappa(t)$[@dahlberg2005]。
:::

赫尔曼·格鲁克于1971年证明了$\kappa > 0$。比约恩·达尔伯格于1997年证明了一般情形。他于1998年1月去世，其论文由同事于2005年编辑出版[@deturck2006]。在该定理中，曲线的参数$t$不必是弧长。否则就需要满足$\int \kappa = 2\pi$中的@thm:gpc-hopf条件。

::: check chk:gpc-four-vertex
1. 为什么$\kappa_s'$在一类为$C^3$的闭合曲线中，经过有限个顶点时，符号改变偶数次？
2. 对于哪个$b > 1$，@eq:gpc-limacon-curvature的蚶形线是卵形线？
3. 曲线$y = x^4$的顶点在哪里？为什么这不与定理矛盾？
:::
