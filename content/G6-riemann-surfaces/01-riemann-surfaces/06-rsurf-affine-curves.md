---
title: 光滑仿射平面曲线
---

$\sqrt{z}$的黎曼面是$\mathbb{C}^2$中的集合$w^2 = z$。更多曲面以同样方式出现：它们是二元多项式的零点集。本节说明：没有奇点时，这种零点集的每个连通分支都是黎曼曲面，并研究曲线$y^2 = h(x)$。

## 没有奇点的曲线

::: definition def:rsurf-affine-curve (光滑仿射平面曲线)
设$F \in \mathbb{C}[x, y]$是一个非常数多项式，且设$C = \{ (x, y) \in \mathbb{C}^2 : F(x, y) = 0 \}$。若$C$上的某点满足$F_x$和$F_y$同时为零，则该点是奇点。集合$C$称为**光滑仿射平面曲线**，当且仅当它没有奇点，即$F$、$F_x$和$F_y$在$\mathbb{C}^2$中无公共零点。
:::

::: lean def:rsurf-affine-curve
:::

抛物线$y = x^2$和圆$x^2 + y^2 = 1$是光滑的。曲线$y^2 = x^3$在$(0, 0)$处有一个奇点，是尖点；$y^2 = x^2 (x + 1)$在$(0, 0)$处有一个，是结点。曲线不是空集：若$F$关于$y$的次数为$m \ge 1$，则对大多数$x$，多项式$F(x, y)$有零点$y$。若$m = 0$，就交换$x$和$y$。

::: theorem thm:rsurf-affine-curve (光滑仿射曲线的连通分支是黎曼曲面) {lean="none: Mathlib has no complex manifold structure on a smooth affine plane curve, and its charts by the implicit function theorem are a long construction"}
设$C$为一条光滑的仿射平面曲线，由$F$给出，且设$(a, b) \in C$。

1. 若$F_y(a, b) \neq 0$，则存在一个以$a$为中心的圆盘$D$，$(a, b)$在$\mathbb{C}^2$中的一个邻域$W$，以及一个全纯函数$g \colon D \to \mathbb{C}$，使得$C \cap W$是$g$的图形，且$g' = -F_x / F_y$在该图形上成立。映射$(x, y) \mapsto x$是$C \cap W$上的一个复坐标图。
2. 若$F_x(a, b) \neq 0$成立，则$x$与$y$互换也成立。
3. 第1部分和第2部分的坐标图构成$C$上的全纯图册。有了它，$C$的每个连通分支都是黎曼曲面，其上$x$和$y$都是全纯函数。
:::

::: proof
第一部分：写出$x = x_1 + i x_2$、$y = y_1 + i y_2$和$F = u + i v$，使得$F$成为光滑映射$\mathbb{R}^4 \to \mathbb{R}^2$。由每个变量中的柯西-黎曼方程可知，函数$F$在变量$(y_1, y_2)$处的导数是复数$F_y = \alpha + i \beta$乘法的矩阵。
$$ B = \begin{pmatrix} \alpha & -\beta \\ \beta & \alpha \end{pmatrix} , \qquad \det B = \alpha^2 + \beta^2 = |F_y|^2 . $$
同样，在$(x_1, x_2)$处的导数$A$是乘以$F_x$。在$(a, b)$处，矩阵$B$可逆。由@thm:implicit-function，存在开集$D \ni a$和$W \ni (a, b)$，以及$D$上的光滑函数$g$，使得$C \cap W$是$g$的图像，并且$Dg = -B^{-1} A$。这是乘以$-F_x/F_y$，是一个复线性映射。若一个光滑映射在每一点的导数都是复线性的，它就满足柯西-黎曼方程，因此$g$是全纯的，且$g' = -F_x/F_y$。把$D$缩小为一个盘，并把$W$缩小为这个盘上方的部分。到$x$的投影将$C \cap W$同胚映满$D$，其逆映射为$x \mapsto (x, g(x))$。

第二部分是第一部分中变量互换得到的结果。第三部分。由于$C$没有奇点，因此这些坐标图覆盖了$C$。由$x$提供的两个坐标图在重叠区域上一致，因此它们的过渡映射是恒等映射。在由$x$和$y$提供的坐标图的重叠区域上，过渡映射是$x \mapsto g(x)$，这是一个全纯映射。集合$C$是$\mathbb{C}^2$的一个子空间，因此它是豪斯多夫空间且具有可数基。它局部同胚于圆盘，所以其连通分支在$C$中都是开集，且每一个连通分支都是黎曼面。在由$x$提供的坐标图中，函数$x$是恒等映射，而$y$是$g$，因此两者都是全纯的。
:::

一条光滑的仿射平面曲线不必连通。例如，$x (x - 1) = 0$由两条不相交的直线组成。

没有光滑仿射平面曲线是紧致的。确实，紧致分支$K$上带有全纯函数$x$和$y$，由@thm:rsurf-compact-constant，二者都是常数。于是$K$会是一个点，但$K$在$C$中是开的，且它在每点附近同胚于圆盘。第1.7节添加无穷远点使曲线紧致。

## 曲线 y² = h(x)

设$h$为一个次数为$n \ge 1$、根互异的多项式，其根为$a_1, \dots, a_n$，设$C$为曲线$y^2 = h(x)$。在非根点$x$处，$C$有两个点$(x, \pm y)$，对应$\sqrt{h(x)}$的两个值。在根$a_j$处，它只有一个点$(a_j, 0)$。

::: proposition prop:rsurf-hyperelliptic-chart (y² = h(x) 的坐标图) {lean="none: the charts are those of a smooth affine plane curve, and Mathlib has no complex manifold structure on such a curve"}
曲线$C$是光滑的仿射平面曲线，也是黎曼曲面。在满足$y \neq 0$的点附近，函数$x$是坐标图。在$(a_j, 0)$附近，函数$y$是坐标图；在这个坐标图中，
$$ x = a_j + \frac{y^2}{h'(a_j)} + O(y^4) . $$ {#eq:rsurf-branch-chart}
所以映射$(x, y) \mapsto x$在$(a_j, 0)$处的重数为$2$，在其他各处的重数为$1$。
:::

::: proof
对$F = y^2 - h(x)$，我们有$F_y = 2y$和$F_x = -h'(x)$。$F$、$F_x$和$F_y$的公共零点满足$y = 0$，于是$h(x) = 0$且$h'(x) = 0$，而有互异根的多项式的根不能满足这一点。所以$C$是光滑的。在满足$y \neq 0$的点处，$F_y \neq 0$，由@thm:rsurf-affine-curve，$x$是坐标图。在$(a_j, 0)$处，$F_x = -h'(a_j) \neq 0$，所以$y$是坐标图，且$x = g(y)$在$0$附近全纯。方程$h(g(y)) = y^2$关于$y$是偶的，且$h$在$a_j$附近是单射，所以$g$是偶的。比较$2$次项，得@eq:rsurf-branch-chart。$x$的重数是$g - a_j$在$0$处的零点阶数，即为$2$。

还需证明$C$是连通的。设$B = \{ a_1, \dots, a_n \}$，$C' = C \setminus \{ y = 0 \}$。由@thm:rsurf-affine-curve的第1部分，每个$x_0 \notin B$都有一个盘，$C'$在其上方由两个图$\pm g$组成，因此$x \colon C' \to \mathbb{C} \setminus B$是一个两层的覆叠。由于$C'$的每个连通分支在$C'$中既开又闭，它是$\mathbb{C} \setminus B$的单层或双层覆叠。在$(a_1, 0)$处的坐标卡$y$中，去心盘$0 < |y| < r$是连通的，且包含于$C'$中。它包含$y$和$-y$两点，这两点的$x$相同，因此$C'$的某个连通分支同时经过同一纤维中的这两个点。这个分支有两层，所以它就是整个$C'$。每个点$(a_j, 0)$都是$C'$中点的极限，因此$C$是连通集$C'$的闭包，从而是连通的。
:::

例题是$y^2 = x^5 - 1$，其根是五个五次单位根。@fig:rsurf-real-hyperelliptic展示了它的实点，以及$x$-平面中的环路，第1.1节教过我们追踪这些环路。绕一个根转一圈的环路会改变$y$的符号，这一点由@eq:rsurf-branch-chart说明，因为$y$是该处的坐标图，而$x - a_j$是绕$y^2/h'(a_j)$的环路。大圆$|x| = R$绕过全部五个根。在大圆上，$y$大致为$\pm x^{5/2}$，转一圈后变号。因此，两片页在无穷远处也被交换，第1.7节在此处加了一个点。

::: figure fig:rsurf-real-hyperelliptic {fig=g6-rsurf-real-hyperelliptic width=0.95}
(a) $y^2 = x^5 - 1$的实点，其中$x \ge 1$，关于$y \mapsto -y$对称。曲线与$x$轴交于$(1, 0)$，该处切线竖直，且$y$是坐标图。(b) $x$-平面，标出了$x^5 = 1$的五个根、绕$x = 1$的小环以及绕全部五个根的大环。沿每个环，$y$的两个值被交换。
:::

## 电脑追踪根的路径

$y$在$x$平面内的路径上的取值可以数值计算。其思想是将$x$分步移动，并在每一步中通过在$y$上使用牛顿法来修正$y$，初始预测基于导数$g' = -F_x/F_y$。步长必须远小于$y$到$F(x, \cdot)$其他根的距离。因此，路径必须远离两根相交的点，即$F_y$在$C$上的零点。

::: algorithm alg:rsurf-continue (沿路径延续根) {lean="none: the proof that the method is correct needs error bounds for Newton steps along a path, which Mathlib does not have"}
1. 输入：一个多项式$F(x, y)$，一条路径$x(t)$，其中$0 \le t \le 1$，一个根$y_0$满足$F(x(0), y)$和$F_y(x(0), y_0) \ne 0$，初始步长$h$和容差$\tau$。
2. 置$t = 0$和$y = y_0$。
3. 当$t < 1$时，置$s = \min(t + h, 1)$。从$(t, y)$到$s$的一步预测出$Y = y - (F_x/F_y)(x(t), y) \, (x(s) - x(t))$，然后最多迭代$20$次，将$Y$替换为$Y - F(x(s), Y)/F_y(x(s), Y)$，直到$|F(x(s), Y)| < \tau$成立。
4. 从$t$到$s$走一步算出$Y_1$，再分两步经过$(t + s)/2$算出$Y_2$。
5. 如果某一步遇到$F_y = 0$，或未能达到$|F| < \tau$，或者$|Y_1 - Y_2| > \sqrt{\tau}$，就把$h$减半。若$h < 10^{-9}$，则因路径太靠近满足$F_y = 0$的点而报错停止；否则，若仍未收敛，返回第3步。否则置$t = s$和$y = Y_2$，并在$h$小于初始步长时将它加倍。
6. 返回$y$，即$y_0$沿$x(t)$延拓的终点。
:::

Go 包`continuation`实现@alg:rsurf-continue。对$F = y^2 - x$和从$x = 1$出发的单位圆，它返回从$y_0 = 1$得到的$-1$，如@ex:rsurf-sqrt-loop所示。对$y^3 = x$，转一圈后返回$e^{2 \pi i/3}$，转三圈后返回$1$。对$y^2 = x^5 - 1$，它沿@fig:rsurf-real-hyperelliptic的两个环交换两个根。

::: check chk:rsurf-affine-curves
1. 证明曲线$xy = 1$是光滑的，并且$x$在其全体上构成一个坐标图。它是哪个黎曼曲面？
2. 求$y^2 = x^3 - 3x + 2$的奇点。
3. 在$y^2 = x^5 - 1$上，计算$dy/dx$在$(2, \sqrt{31})$处的值，并写出$x$在$(1, 0)$处的坐标图$y$中的前几项。
:::
