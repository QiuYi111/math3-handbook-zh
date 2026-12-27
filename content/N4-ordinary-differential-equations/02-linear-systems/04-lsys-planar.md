---
title: 平面线性系统
---

对于平面上的系统$\mathbf{x}' = A\mathbf{x}$，其中$A$是实$2 \times 2$矩阵，我们可以把全部解画在一张图里。每个解$\mathbf{x}(t)$都会描出平面上的一条曲线，即它的轨道；曲线上的箭头表示时间的方向。系统的**相图**就是带有一组轨道的平面，这组轨道能显示所有轨道的行为。A1画过四幅这样的相图（@fig:phase-gallery）。本节给这些相图命名，补上A1没有讲到的情况，并证明迹和行列式决定了我们得到哪一种图。

轨道不会相交。如果两条轨道在某点$\mathbf{p}$相遇，其中$\mathbf{x}(t_1) = \mathbf{y}(t_2) = \mathbf{p}$，那么$t \mapsto \mathbf{y}(t + t_2 - t_1)$将是一个解，它在$t_1$处的值是$\mathbf{p}$；由@thm:lsys-exp-solution可知，它等于$\mathbf{x}$。所以这两条轨道是同一条曲线。原点始终是平衡点；如果$\det A \ne 0$，那么它是唯一的平衡点。

## 四种类型

设$\lambda_1$和$\lambda_2$为$A$的特征值，并假设$\det A = \lambda_1 \lambda_2 \ne 0$。

::: definition def:lsys-saddle (鞍点)
如果$\mathbf{x}' = A\mathbf{x}$的特征值是实数，并且$\lambda_1 < 0 < \lambda_2$，那么平衡点$\mathbf{0}$就是一个**鞍点**。
:::

::: lean def:lsys-saddle
:::

对于鞍点，设$\mathbf{v}_1$和$\mathbf{v}_2$为特征向量。位于$\mathbf{v}_1$直线上的解趋向$\mathbf{0}$，位于$\mathbf{v}_2$直线上的解则远离它。在坐标$\mathbf{x} = y_1 \mathbf{v}_1 + y_2 \mathbf{v}_2$下，解为$y_1 = c_1 e^{\lambda_1 t}$和$y_2 = c_2 e^{\lambda_2 t}$，因此$|y_1|^{\lambda_2} |y_2|^{-\lambda_1} = |c_1|^{\lambda_2} |c_2|^{-\lambda_1}$沿每条解保持不变。偏离这两条直线的轨道是类似双曲线的曲线：它们沿$\mathbf{v}_1$直线进入，沿$\mathbf{v}_2$直线离开。@fig:lsys-saddle展示了这些轨道。

::: figure fig:lsys-saddle {fig=n4-lsys-saddle width=0.55}
鞍点相图：系统$\mathbf{x}' = A\mathbf{x}$，矩阵$A = \begin{bmatrix} 1 & 1 \\ 4 & 1 \end{bmatrix}$，特征值$3$和$-1$。特征线（强调色）上的解沿$(1, 2)$方向直接向外走，沿$(1, -2)$方向直接进入。其他所有轨道都在稳定线附近进入，在不稳定线附近离开。
:::

::: definition def:lsys-node (节点)
平衡点$\mathbf{0}$是一个**节点**，当特征值为实数且符号相同时。若两个特征值均为负，则为稳定节点；若两个特征值均为正，则为不稳定节点。具有$\lambda_1 = \lambda_2$的节点称为[星型节点]{.idx}当且仅当$A = \lambda_1 I$，否则称为[退化节点]{.idx}。
:::

::: lean def:lsys-node
:::

取一个稳定的节点，其对应的特征值为 $\lambda_1 < \lambda_2 < 0$，特征向量为 $\mathbf{v}_1$ 和 $\mathbf{v}_2$。在解 $c_1 e^{\lambda_1 t}\mathbf{v}_1 + c_2 e^{\lambda_2 t}\mathbf{v}_2$ 中，两项均衰减，且第一项衰减更快。若 $c_2 \ne 0$，则
$$ \frac{\mathbf{x}(t)}{e^{\lambda_2 t}} = c_1 e^{(\lambda_1 - \lambda_2)t}\mathbf{v}_1 + c_2 \mathbf{v}_2 \to c_2 \mathbf{v}_2 , $$
所以解沿着$\mathbf{0}$与$\mathbf{v}_2$的直线相切，该直线是衰减较慢的特征向量方向。只有位于$\mathbf{v}_1$方向上的两个解沿$\mathbf{v}_1$进入。对于一个星状节点，所有解都是$e^{\lambda t}\mathbf{x}_0$，轨道为射线。对于一个退化节点，@ex:lsys-double和@fig:lsys-jordan-shear表明解会转向并沿一条特征直线进入。@fig:lsys-nodes展示了这三种情况。

::: figure fig:lsys-nodes {fig=n4-lsys-nodes width=1}
三个稳定节点。（a）$A = \begin{bmatrix} -2 & 1 \\ 1 & -2 \end{bmatrix}$，特征值为$-1$和$-3$：轨道以相切于慢特征线$(1, 1)$的方式进入。（b）星型节点$A = -I$：轨道是射线。（c）退化节点$A = \begin{bmatrix} -1 & 1 \\ 0 & -1 \end{bmatrix}$：只有一条特征线，轨道转弯后沿这条线进入。
:::

::: definition def:lsys-focus (焦点)
平衡点$\mathbf{0}$是一个**焦点**，或螺旋点，如果特征值是$a \pm ib$且具有$b \ne 0$和$a \ne 0$。它在$a < 0$时是稳定的，在$a > 0$时是不稳定的。
:::

::: lean def:lsys-focus
:::

::: definition def:lsys-center (中心)
平衡点$\mathbf{0}$是一个**中心**，如果特征值是$\pm ib$且$b \ne 0$。
:::

::: lean def:lsys-center
:::

由@prop:lsys-real-pair可知，在基底$(\mathbf{u}, \mathbf{w})$的坐标下，每个解都是$e^{at}$乘以一个以角速度$b$旋转的变换。因此在这些坐标下，焦点的轨道是对数螺线$r = r_0 e^{-(a/b)\theta}$，中心的轨道是圆。在原始坐标下，圆变成椭圆，螺线被扭曲，如@fig:lsys-spirals所示。螺线仍会绕$\mathbf{0}$无限多次，椭圆仍是闭合轨道：中心系统的每个解都是周期的，周期为$2\pi/b$。

旋转方向可直接从$A$读出。在极坐标中，解的角度变化率为
$$ \theta' = \frac{x_1 x_2' - x_2 x_1'}{x_1^2 + x_2^2} = \frac{a_{21} x_1^2 + (a_{22} - a_{11}) x_1 x_2 - a_{12} x_2^2}{x_1^2 + x_2^2} . $$
按下一部分的记号，分子中的二次型的判别式为$(a_{22} - a_{11})^2 + 4a_{12}a_{21} = T^2 - 4D$，它对于焦点和中心都是负的。因此，该二次型在整个平面上（去掉$\mathbf{0}$）都取同一个符号，这个符号就是它在$(1, 0)$处的值$a_{21}$的符号。若$a_{21} > 0$，旋转为逆时针；若$a_{21} < 0$，为顺时针。

::: figure fig:lsys-spirals {fig=n4-lsys-spirals width=0.75}
（a）@ex:lsys-spiral-exp的稳定焦点，$A = \begin{bmatrix} -1 & -4 \\ 1 & -1 \end{bmatrix}$，特征值$-1 \pm 2i$。因为$a_{21} = 1 > 0$，轨道逆时针盘旋进入$\mathbf{0}$。（b）中心$A = \begin{bmatrix} 0 & 1 \\ -4 & 0 \end{bmatrix}$，特征值$\pm 2i$。轨道是椭圆$4x_1^2 + x_2^2 = \text{const}$，沿顺时针方向运行。
:::

## 迹-行列式平面

$A$的特征多项式是$x^2 - Tx + D$，其中$T = \operatorname{tr} A$，$D = \det A$。它的根是
$$ \lambda_{1,2} = \frac{T}{2} \pm \sqrt{\frac{T^2}{4} - D} , $$ {#eq:lsys-eigen-td}
所以两个数$T$和$D$决定了特征值，从而确定了平衡点的类型。**迹-行列式平面**是坐标为$(T, D)$的平面，其中每一个$2 \times 2$矩阵对应一个点。

::: theorem thm:lsys-classification (平面系统的分类)
设$A$是实$2 \times 2$矩阵，其中$T = \operatorname{tr} A$，$D = \det A \ne 0$。系统$\mathbf{x}' = A\mathbf{x}$的平衡点$\mathbf{0}$是

1. 一个鞍点，如果$D < 0$；
2. 若$0 < D < T^2/4$，则是一个节点；若$D = T^2/4$，则是星型节点或退化节点；
3. 一个焦点，如果$D > T^2/4$且$T \ne 0$；
4. 一个中心，如果$D > 0$且$T = 0$。

在情形2和3中，当$T < 0$时，该平衡点是稳定的；当$T > 0$时，是不稳定的。所有解在$t \to \infty$时趋向$\mathbf{0}$，当且仅当$T < 0$且$D > 0$。
:::

::: proof
特征值的乘积是$D$，和是$T$。如果$T^2/4 - D \ge 0$，那么由@eq:lsys-eigen-td可知特征值是实数。此时：$D < 0$表示异号，是鞍点；$D > 0$表示同号，是节点，其符号取决于$T$的符号。特征值恰好相等，当且仅当$D = T^2/4$。如果$T^2/4 - D < 0$，那么$D > 0$，特征值是$T/2 \pm ib$，其中$b \ne 0$：若$T \ne 0$，则是焦点；若$T = 0$，则是中心。若$T < 0$，则稳定。这些情况涵盖了所有满足$D \ne 0$的$(T, D)$。最后一条论断是@cor:dyn-trace-det；它也可由前面的描述推出，因为稳定节点和焦点的解趋向$\mathbf{0}$，而鞍点、不稳定类型和中心的解则不趋向它。
:::

::: lean thm:lsys-classification
:::

@fig:lsys-trace-det画出了这一分类。直线$D = 0$和抛物线$D = T^2/4$把平面分成若干区域，正$D$轴上是各个中心。

::: figure fig:lsys-trace-det {fig=n4-lsys-trace-det width=1}
迹-行列式平面。在$D = 0$轴下方是鞍点。在它上方，抛物线$D = T^2/4$（强调色）把节点（外部）和焦点（内部）分开；$T = 0$、$D > 0$所在的半轴上是各个中心。左半平面稳定，右半平面不稳定。每个区域中都画有一幅小型相图。
:::

平面开区域中的一个点，在$A$的各个分量有微小变化时仍留在原区域内，因为$T$和$D$连续依赖于这些分量。所以鞍点、特征值互异的节点和焦点在微小变化下仍保持原来的类型。中心则不然：当$A$有微小变化时，会变成$T \ne 0$，闭合轨道会张开成螺线。抛物线上的星型节点和退化节点也是如此。第9章会再讨论这一点，因为它决定了非线性系统在平衡点附近何时看起来像它的线性部分。

## 退化情形

如果$D = 0$，那么$0$是特征值，$A$的核是一条直线，或者是整个平衡点平面。如果$A = 0$，那么每个点都是平衡点。如果$A \ne 0$且$T \ne 0$，那么另一个特征值是$T$，对应的特征向量是$\mathbf{v}$，解为$\mathbf{x}(t) = \mathbf{p} + c e^{Tt}\mathbf{v}$，其中$\mathbf{p}$在核中。若$T < 0$，这些解沿平行线趋向平衡线；若$T > 0$，则远离平衡线。如果$A \ne 0$且$T = D = 0$，那么$A^2 = 0$，解为$\mathbf{x}_0 + tA\mathbf{x}_0$，图形是@fig:lsys-jordan-shear中的剪切。

## 按程序分类

分类只需要做几次比较。下面的程序返回类型，以及是否所有解都趋向$\mathbf{0}$。它的规则是：与直线、抛物线或轴的距离在容差$\varepsilon$以内的值，都视为在这条线上。计算出的迹和行列式带有舍入误差，因此，检查是否严格相等的测试几乎永远无法识别出中心。

::: algorithm alg:lsys-classify (平面系统的类型)
1. $\Delta \gets T^2 - 4D$
2. 如果 $|D| \le \varepsilon$：返回退化
3. 如果 $D < 0$：返回鞍点
4. 如果 $|T| \le \varepsilon$：返回中心
5. 若$|\Delta| \le \varepsilon$：返回退化或星型节点，若$T < 0$则稳定
6. 若$\Delta > 0$：返回节点，若$T < 0$则稳定
7. 返回焦点，若$T < 0$则稳定
:::

```go file=examples/N4/linear/linear.go region=classify
disc := tr*tr - 4*det
switch {
case math.Abs(det) <= eps:
    return Degenerate, false
case det < 0:
    return Saddle, false
case math.Abs(tr) <= eps:
    return Center, false
case math.Abs(disc) <= eps:
    return DegenerateNode, tr < 0
case disc > 0:
    return Node, tr < 0
default:
    return Focus, tr < 0
}
```

::: pitfall pit:lsys-portrait-not-graph
相图并不显示时间。同一螺旋上的两条解可能在时间上相差很远，弧长并不能说明解沿其运行所需的时间。要看到时间，需将坐标对$t$进行作图，如@fig:lsys-opening所示。
:::

::: check chk:lsys-planar
1. 对$\mathbf{x}' = A\mathbf{x}$进行$A = \begin{bmatrix} 1 & 2 \\ 3 & 4 \end{bmatrix}$和$A = \begin{bmatrix} -1 & 2 \\ -2 & -1 \end{bmatrix}$的分类。
2. 对于哪个$c \ge 0$，弹簧$y'' + cy' + y = 0$是焦点、节点还是中心？
3. 鞍点的特征值是$-1$和$2$。轨道沿哪条特征线离开$\mathbf{0}$邻域？
:::
