---
title: 平面内的圆锥曲线
---

学校用两个焦点定义椭圆，用一个焦点和一条准线定义抛物线，又用两个焦点定义双曲线。一个定义涵盖这三种曲线。它使用一个点、一条直线和一个比值。

::: definition def:cnq-conic-focus (用焦点和准线定义的圆锥曲线)
设$F$为平面上的一点，设$d$为不经过$F$的一条直线，且设$e > 0$。点$P$的集合满足
$$ |PF| = e \cdot \operatorname{dist}(P, d) $$
这是焦点为$F$、准线为$d$且离心率为$e$的圆锥曲线。
:::

::: lean def:cnq-conic-focus
:::

::: definition def:cnq-eccentricity (偏心率与类型)
由@def:cnq-conic-focus定义的圆锥曲线，当$e < 1$时是椭圆，当$e = 1$时是抛物线，当$e > 1$时是双曲线。数$e$是它的离心率。
:::

::: lean def:cnq-eccentricity
:::

@fig:cnq-focus-directrix展示了每种类型的一条圆锥曲线，它们有相同的焦点和准线。

::: figure fig:cnq-focus-directrix {fig=g2-cnq-focus-directrix}
三条圆锥曲线，焦点为$F$，准线为$d$。（a）椭圆，$e = 1/2$。（b）抛物线，$e = 1$。（c）双曲线，$e = 2$，包含两支。在每个标出的点$P$处，线段$PF$的长度是从$P$到$d$的线段长度的$e$倍。
:::

## 这些方程

把焦点放在$F = (0, 0)$，把准线放在$x = -p$，其中$p > 0$。将条件两边平方，得$x^2 + y^2 = e^2 (x + p)^2$，即
$$ (1 - e^2) x^2 - 2 e^2 p x + y^2 = e^2 p^2 . $$ {#eq:cnq-focus-equation}
当$e = 1$时，这是$y^2 = 2p(x + p/2)$，一条顶点为$(-p/2, 0)$的抛物线，顶点在焦点和准线的中点。当$e \ne 1$时，对$x$配方。令$x_0 = e^2 p / (1 - e^2)$和$a = e p / |1 - e^2|$，方程变为
$$ \frac{(x - x_0)^2}{a^2} + \frac{y^2}{a^2 (1 - e^2)} = 1 . $$
若$e < 1$，则置$b^2 = a^2 (1 - e^2)$。此时二次曲线为坐标$X = x - x_0$中的椭圆$X^2/a^2 + y^2/b^2 = 1$。若$e > 1$，则置$b^2 = a^2 (e^2 - 1)$。此时二次曲线为双曲线$X^2/a^2 - y^2/b^2 = 1$。

在坐标$X$中，焦点是点$X = -x_0$，到中心的距离为$|x_0| = e a$，准线是距离为$|x_0 + p| = a / e$的直线。方程在$X \mapsto -X$下对称，因此反射得到第二个焦点和另一条准线。所以有标准形式：

- 椭圆$x^2/a^2 + y^2/b^2 = 1$（其中$a > b > 0$）有$e = \sqrt{1 - b^2/a^2}$，焦点为$(\pm e a, 0)$，准线为$x = \pm a / e$；
- 双曲线$x^2/a^2 - y^2/b^2 = 1$具有$e = \sqrt{1 + b^2/a^2}$，焦点为$(\pm e a, 0)$，准线为$x = \pm a / e$；
- 抛物线$y^2 = 2 p x$有$e = 1$，焦点$(p/2, 0)$和准线$x = -p/2$。

每一步都可以逆向进行，因此该列表中的每条曲线都是以这些数据为特征的@def:cnq-conic-focus型二次曲线。圆是$e \to 0$的极限情况，此时准线在无穷远处。它在@def:cnq-conic-focus的意义下不是二次曲线，但在后续几节的意义下是椭圆。

## 两个焦点

::: theorem thm:cnq-two-foci (两焦点定义) {lean="none: the proof is long and is left to a later pass"}
设$F_1 \ne F_2$为具有$|F_1 F_2| = 2c$的点，且设$a > 0$。

1. 若$a > c$，满足$|PF_1| + |PF_2| = 2a$的点$P$的集合是以$F_1$、$F_2$为焦点、离心率为$c/a$的椭圆。
2. 若$a < c$，满足$\bigl| |PF_1| - |PF_2| \bigr| = 2a$的点$P$的集合是焦点为$F_1$、$F_2$且离心率为$c/a$的双曲线。
:::

::: proof
取$F_1 = (c, 0)$和$F_2 = (-c, 0)$，令$e = c/a$。对任意点$P = (x, y)$，
$$ |PF_2|^2 - |PF_1|^2 = (x + c)^2 - (x - c)^2 = 4 c x . $$
第一部分中设$|PF_1| + |PF_2| = 2a$。用和相除得$|PF_2| - |PF_1| = 2 c x / a = 2 e x$，因此$|PF_1| = a - e x$。将其平方：
$$ x^2 - 2 c x + c^2 + y^2 = a^2 - 2 a e x + e^2 x^2 . $$
由于$a e = c$，$x$中的各项相消，得到$(1 - e^2) x^2 + y^2 = a^2 - c^2$。这是$x^2/a^2 + y^2/b^2 = 1$，其中$b^2 = a^2 - c^2$。反之，该椭圆上的点满足$|x| \le a < a/e$，因此它到准线$x = a/e$的距离为$a/e - x$。所以$|PF_1| = e (a/e - x) = a - e x$，同样地$|PF_2| = a + e x$。两式相加得$2a$。

第二部分是同样的计算，只是用$|PF_1| = |e x - a|$和$|PF_2| = |e x + a|$，并用$b^2 = c^2 - a^2$。
:::

## 达恩德林球

设$K$为$\mathbb{R}^3$中的双锥面$x^2 + y^2 = z^2 \tan^2 \alpha$，顶点为$V = 0$，以$z$轴为轴，半顶角为$\alpha$，其中$0 < \alpha < \pi/2$。设$\Pi$为不经过$V$的平面，$\beta \in [0, \pi/2]$是$\Pi$与轴的夹角。$K$和$\Pi$的**达恩德林球**是与$K$沿一个圆相切、并与$\Pi$相切于一点的球。

::: theorem thm:cnq-dandelin (Dandelin 定理) {lean="none: the statement uses cones and Dandelin spheres, which this library has not defined yet"}
存在一个$K$和$\Pi$的达恩德林球$S$。设它与$\Pi$相切于$F$，并与$K$沿平面$\sigma$内的一个圆相切。

1. 若$\beta = \pi/2$，则截面$\Pi \cap K$是以$F$为圆心的圆。
2. 若$\beta < \pi/2$，则截面$\Pi \cap K$是焦点为$F$、准线为$d = \Pi \cap \sigma$、离心率为$e = \cos\beta / \cos\alpha$的圆锥曲线。
:::

::: proof
设$S$的球心为$O = (0, 0, t)$。圆锥中过$V$的直线与轴的夹角为$\alpha$，因此以$O$为球心的球与$K$相切，当且仅当其半径为$r = |t| \sin\alpha$。将$\Pi$写成$n \cdot x = h$，其中$n$是单位法向量，$h > 0$。则$n \cdot (0, 0, 1) = \pm \sin\beta$，并且可以把图形上下翻转，使$+\sin\beta$。点$O$到$\Pi$的距离为$|t \sin\beta - h|$，而$t = h / (\sin\alpha + \sin\beta) > 0$使它等于$t \sin\alpha = r$。所以$S$存在。

该球在$K$的直线上距$V$为$t \cos\alpha$的点处与锥面相切，所以$\sigma$是平面$z = t \cos^2\alpha$。对任意点$P = (x, y, z)$，
$$ |PO|^2 - r^2 - \frac{(z - t\cos^2\alpha)^2}{\cos^2\alpha} = x^2 + y^2 - z^2 \tan^2\alpha , $$ {#eq:cnq-dandelin-identity}
由于$tz$和$t^2$中的各项相消。所以$P \in K$当且仅当$|PO|^2 - r^2 = h_P^2 / \cos^2\alpha$，其中$h_P = |z - t \cos^2\alpha|$是$P$到$\sigma$的距离。

现在设$P \in \Pi$。线段$OF$垂直于$\Pi$，所以$|PO|^2 - r^2 = |PO|^2 - |OF|^2 = |PF|^2$。若$\beta = \pi/2$，平面$\Pi$平行于$\sigma$，并且$h_P$对所有$P \in \Pi$都相同。所以$\Pi \cap K$是以$F$为圆心的圆。若$\beta < \pi/2$，平面$\Pi$与$\sigma$交于直线$d$，夹角为$\pi/2 - \beta$，因为$\sigma$垂直于轴。所以$h_P = \operatorname{dist}(P, d) \cos\beta$，并且$P \in K$当且仅当$|PF| = (\cos\beta / \cos\alpha) \operatorname{dist}(P, d)$。
:::

@fig:cnq-dandelin展示了证明背后的图形。对于$P \in \Pi \cap K$，圆锥中的直线$VP$在$\sigma$中圆周上的一点$Q$处与$S$相切。线段$PF$和$PQ$是从$P$到$S$的两条切线段，所以它们长度相同。这正是恒等式@eq:cnq-dandelin-identity的文字表述。

::: figure fig:cnq-dandelin {fig=g2-cnq-dandelin width=0.62}
一个达恩德林球。该球沿平面$\sigma$内的一个圆与圆锥相切，并在焦点$F$处与截平面相切。两个平面的交线$d$是准线。对于截面上的点$P$，切线段$PF$和$PQ$长度相等。
:::

当平面比圆锥的母线平缓（$\beta > \alpha$）时，离心率$\cos\beta / \cos\alpha$小于$1$，此时$\Pi$只截$K$的一半，得到椭圆。当$\Pi$平行于一条母线时，离心率为$1$；当$\Pi$更陡时，离心率大于$1$。这与@fig:cnq-opening中的情形一致。对于椭圆，在$\Pi$的另一侧还有第二个达恩德林球，它给出第二个焦点（@exr:cnq-two-spheres）。

## 反射性质

圆锥曲线的切线是与其交于二重交点的直线。@sec:cnq-five-points对此作了精确说明（@def:cnq-tangent）。这里我们使用一个事实。设$q$是次数为$2$的多项式，其零点集为该圆锥曲线。若$q$在经过圆锥曲线上一点$P$的直线上除$P$外处处为正，则该直线是$P$处的切线。事实上，$t \mapsto q(P + t v)$是次数至多为$2$的多项式，它在$t = 0$处为$0$且在其他处为正，所以$t = 0$是二重根。

::: proposition prop:cnq-reflective (反射性质) {lean="none: the proof is long and is left to a later pass"}
1. 设$P$是椭圆上一点，焦点为$F_1$和$F_2$。在$P$处的切线与$PF_1$和$PF_2$成等角。
2. 设$P$为抛物线上一点，焦点为$F$，准线为$d$，$D$是点$P$向$d$所作垂线的垂足。在点$P$处的切线平分角$FPD$。
:::

::: proof
第一部分中，设$\ell$为经过$P$且与$PF_1$和$PF_2$成等角、位于角$F_1 P F_2$外部的直线。设$F_2'$为$F_2$关于$\ell$的镜像。则$F_1$、$P$、$F_2'$共线，符合反射定律。对于$X \in \ell$与$X \ne P$，
$$ |XF_1| + |XF_2| = |XF_1| + |XF_2'| > |F_1 F_2'| = |PF_1| + |PF_2| = 2a $$
由三角不等式。现在在标准坐标中设$g(X) = x^2/a^2 + y^2/b^2 - 1$。若$g(X) \le 0$，则从$F_1$出发经过$X$的射线在椭圆上一点$Y$处离开凸区域$g \le 0$，并且$X$在线段$F_1 Y$上。于是$|XF_1| + |XF_2| \le |XF_1| + |XY| + |YF_2| = 2a$。所以在$\ell$上除$P$外有$g > 0$，而$\ell$是$P$处的切线。

第二部分中，设$\ell$为角$FPD$的角平分线。由于$|PF| = |PD|$，关于$\ell$的反射交换$F$和$D$。对$X \in \ell$且$X \ne P$，我们得到$|XF| = |XD| > \operatorname{dist}(X, d)$，因为$XD$不垂直于$d$。所以$q(X) = |XF|^2 - \operatorname{dist}(X, d)^2$是次数为$2$的多项式，它在$\ell$上除$P$外为正。
:::

从椭圆镜的一个焦点发出的光线会到达另一个焦点，而平行于抛物线镜轴的光线则会汇聚于焦点。@fig:cnq-reflective展示了这两种情况。双曲线也有反射性质（@exr:cnq-hyperbola-reflect）。

::: figure fig:cnq-reflective {fig=g2-cnq-reflective}
反射性质。（a）在椭圆上一点$P$处，切线与$PF_1$和$PF_2$成等角。（b）在抛物线上一点$P$处，切线与$PF$以及平行于轴指向$P$的射线成等角。
:::

::: check chk:cnq-conics
1. 求椭圆 $x^2/25 + y^2/9 = 1$ 的离心率、焦点和准线。
2. 一个平面与半顶角为$45°$的圆锥的轴成$60°$角。这个截面是什么类型？
3. 求焦点为$(\pm 5, 0)$和$\bigl| |PF_1| - |PF_2| \bigr| = 6$的双曲线方程。
:::
