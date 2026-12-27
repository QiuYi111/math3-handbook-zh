---
title: 鞍点与退化情形
---

不是极值的临界点有自己的名称。该名称来自马鞍的形状：马鞍前后高起，两侧下降。

::: definition def:saddle-point (鞍点)
设$U \subseteq \mathbb{R}^n$为开集，设$\mathbf{a}$是$f \colon U \to \mathbb{R}$的临界点。当$f$在$\mathbf{a}$处无局部极值时，点$\mathbf{a}$是$f$的**鞍点**。因此，以$\mathbf{a}$为中心的每个邻域内都包含点$\mathbf{x}$和点$\mathbf{y}$，且满足$f(\mathbf{x}) < f(\mathbf{a}) < f(\mathbf{y})$。
:::

::: lean def:saddle-point
:::

::: example ex:ext-saddle (标准鞍面)
设$f(x, y) = x^2 - y^2$。其梯度$(2x, -2y)$只在原点处为零。沿$x$轴，$f(x, 0) = x^2$在 0 处取最小值；沿$y$轴，$f(0, y) = -y^2$在 0 处取最大值。所以原点是鞍点，如@fig:ext-saddle所示。海森矩阵$\operatorname{diag}(2, -2)$不定，@thm:second-derivative-test-rn的第 3 部分也说明了这一点。等值线$f = 0$是两条直线$y = \pm x$。它们把平面分成四个区域，在这些区域内$f$交替为正和负。
:::

::: figure fig:ext-saddle {fig=n2-saddle width=0.6}
鞍面$z = x^2 - y^2$。沿$x$轴，图形沿抛物线$z = x^2$变化，开口向上。沿$y$轴，图形沿$z = -y^2$变化，开口向下。
:::

由@thm:second-derivative-test-rn可知，海森矩阵不定的临界点是鞍点。但其逆命题不成立。鞍点的海森矩阵可以是半定的，此时@sec:ext-second-test的判别法给不出结论。这种临界点，即满足$\det H_f(\mathbf{a}) = 0$的临界点，称为退化临界点。

## 退化临界点

在下面的例子中，原点都是退化临界点，由三次项或四次项决定。

::: example ex:ext-same-hessian (三个具有相同海森矩阵的函数)
函数
$$ x^2 + y^4, \qquad x^2 - y^4, \qquad x^2 + y^3 $$
它们在原点处的海森矩阵都是$\operatorname{diag}(2, 0)$。第一个函数在原点以外处处为正，所以在原点有严格极小值。第二个函数在$y$轴上为$-y^4 < 0$，在$x$轴上为$x^2 > 0$，所以原点是鞍点。第三个函数在$y$轴上为$y^3$，它取正负两种符号，所以原点也是鞍点。二阶导数无法区分这三种情况。
:::

::: example ex:ext-monkey-saddle (猴子鞍)
设 $f(x, y) = x^3 - 3xy^2$。其梯度为 $(3x^2 - 3y^2, \ -6xy)$，仅在原点处为零，且所有二阶偏导数在那里均为零。在极坐标下 $x = r\cos\theta$ 和 $y = r\sin\theta$，
$$ f = r^3 (\cos^3\theta - 3\cos\theta\sin^2\theta) = r^3 \cos 3\theta . $$
$\cos 3\theta$的符号在圆周上改变六次，分别在$\theta = 30°, 90°, 150°, 210°, 270°$和$330°$处。因此，图像在原点附近有三个山峰和三个谷底，原点是一个鞍点。骑手需要两个谷底供双腿使用，猴子则需要第三个谷底供尾巴悬挂：这就是该名称的由来。@fig:ext-monkey-saddle展示了该图像及其扇区。
:::

::: figure fig:ext-monkey-saddle {fig=n2-monkey-saddle width=0.9}
猴子鞍形曲面 $x^3 - 3xy^2 = r^3 \cos 3\theta$。（a）在单位圆盘上的图形，具有三条脊线和三条谷线。（b）$f$的符号：过原点的直线$30°$、$90°$和$150°$将平面分为六个扇区，且$f$在阴影区域为正。
:::

## 直线还不够

如果 $f$ 沿每条通过 $\mathbf{a}$ 的直线在 $\mathbf{a}$ 处有严格最小值，那么 $f$ 是否在 $\mathbf{a}$ 处有严格局部最小值？佩亚诺的一个例子表明答案是否定的。

::: example ex:ext-peano (每条直线上都有最小值，但没有最小值)
设
$$ f(x, y) = (y - x^2)(y - 2x^2) = y^2 - 3x^2 y + 2x^4 . $$
梯度$(-6xy + 8x^3, \ 2y - 3x^2)$在原点处为零，且$H_f(\mathbf{0}) = \operatorname{diag}(0, 2)$，因此原点是一个退化的临界点。在直线$y = mx$上，其中$m \ne 0$，
$$ f(t, mt) = t^2 (m - t)(m - 2t) , $$
当$0 < |t| < |m|/2$时，其为正。在$x$轴上$f = 2x^4$，在$y$轴上$f = y^2$。因此，在每条过原点的直线上，$f$在原点处有严格的局部极小值。但在抛物线$y = \tfrac32 x^2$上，位于两条抛物线$y = x^2$与$y = 2x^2$之间，
$$ f\big(x, \tfrac32 x^2\big) = \tfrac12 x^2 \cdot \big(-\tfrac12 x^2\big) = -\tfrac14 x^4 < 0 . $$
所以每个以原点为中心的邻域内包含满足$f < 0 = f(\mathbf{0})$的点，原点是一个鞍点。
:::

::: pitfall pit:ext-lines-not-enough
每条过$\mathbf{a}$的直线上的严格最小值，并不能保证在$\mathbf{a}$处有局部极小值。在@ex:ext-peano中，直线$y = mx$上满足$f > 0$的区间长度为$|m|$，当直线转向$x$轴时，该长度趋于零。没有一个球能适用于所有直线。当海森矩阵正定时，@lem:ext-definite-bound给出了与方向无关的界，这就是为什么@thm:second-derivative-test-rn成立。
:::

局部极小值仍迫使海森矩阵为半正定（@exr:ext-hessian-necessary）。如果海森矩阵是不定的，则该点是鞍点（由@thm:second-derivative-test-rn的第3部分可知），即使它是退化的。因此困难的情况是海森矩阵为半正定但非正定。

::: check chk:ext-saddle
1. 证明原点是$x^4 - y^4$的鞍点。
2. 证明原点是$x^3 + y^2$的鞍点。该点处的海森矩阵是什么？
:::
