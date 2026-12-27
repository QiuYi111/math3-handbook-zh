---
title: 点到直线的距离
---

湖中一点$P$的游泳者希望最快到达一条直岸。哪一点最接近？从几何学中你知道答案：沿垂直于岸边的方向游去。在本节中，我们用向量找出这一点，并给出距离的公式。然后我们解答开篇提到的船的问题。

## 一条直线的最近点

点到直线的距离是点到直线上某点的最小距离。下一个命题找出直线上的那个点，使得该距离达到最小值。

::: proposition prop:line-foot (垂足)
设$\ell$为直线$\mathbf{r} = \mathbf{a} + t\mathbf{d}$，设$P$为位置向量为$\mathbf{p}$的点。设$F$为$\ell$上参数对应的点。
$$ t_0 = \frac{\mathbf{d} \cdot (\mathbf{p} - \mathbf{a})}{\mathbf{d} \cdot \mathbf{d}}. $$ {#eq:line-foot}
则$\overrightarrow{FP}$垂直于$\mathbf{d}$，且$F$是$\ell$上距离$P$最近的点。$\ell$上的其他任意点$Q$都满足$PQ > PF$。
:::

::: proof
点$F$有$\mathbf{f} = \mathbf{a} + t_0\mathbf{d}$。然后
$$ \mathbf{d} \cdot (\mathbf{p} - \mathbf{f}) = \mathbf{d} \cdot (\mathbf{p} - \mathbf{a}) - t_0\,\mathbf{d} \cdot \mathbf{d} = 0 $$
由$t_0$的选择可知。因此$\overrightarrow{FP}$垂直于$\mathbf{d}$。设$Q$是$\ell$上的另一点，且满足$\mathbf{q} = \mathbf{a} + t\mathbf{d}$。则$\overrightarrow{FQ} = (t - t_0)\mathbf{d}$垂直于$\overrightarrow{FP}$，三角形$PFQ$在$F$处有一个直角。由勾股定理，$PQ^2 = PF^2 + FQ^2 > PF^2$，因为$FQ > 0$。
:::

::: lean prop:line-foot
:::

点$F$是点$P$到直线$\ell$（@fig:line-foot）的垂足。若点$P$在直线$\ell$上，则$F = P$成立。向量$t_0\mathbf{d}$是第3章中向量$\mathbf{p} - \mathbf{a}$在方向$\mathbf{d}$上的向量投影。因此，垂足为$A$加上向量$\overrightarrow{AP}$在该直线上的投影。

::: figure fig:line-foot {fig=s23-line-foot width=0.55}
从$P$向直线$\mathbf{r} = \mathbf{a} + t\mathbf{d}$所作垂线的垂足是$F$。这里$\mathbf{a} = (1, 1)$，$\mathbf{d} = (3, 1)$和$\mathbf{p} = (3, 4)$，所以$t_0 = \tfrac{9}{10}$和$F = (3.7, 1.9)$。
:::

在@fig:line-foot、$\mathbf{p} - \mathbf{a} = (2, 3)$中，所以$\mathbf{d} \cdot (\mathbf{p} - \mathbf{a}) = 6 + 3 = 9$和$\mathbf{d} \cdot \mathbf{d} = 10$。然后$t_0 = \tfrac{9}{10}$、$F = (1 + 2.7, \; 1 + 0.9) = (3.7, 1.9)$和$\overrightarrow{FP} = (-0.7, 2.1)$。距离是$\lVert \overrightarrow{FP} \rVert = \sqrt{0.49 + 4.41} = \sqrt{4.9} = 7 / \sqrt{10} \approx 2.21$。

## 距离的公式

当直线的方程为$n_1 x + n_2 y = c$时，距离有简洁的公式。

::: theorem thm:distance-point-line (点到直线的距离)
设$\ell$为直线$n_1 x + n_2 y = c$与$\mathbf{n} = (n_1, n_2) \ne \mathbf{0}$的交点，且设$P = (x_0, y_0)$。点$P$到$\ell$的距离是
$$ \frac{|n_1 x_0 + n_2 y_0 - c|}{\sqrt{n_1^2 + n_2^2}} = \frac{|\mathbf{n} \cdot \mathbf{p} - c|}{\lVert \mathbf{n} \rVert}. $$ {#eq:distance-point-line}
:::

::: proof
计划：我们从$P$出发，沿法线方向行走，直到到达$\ell$，并证明到达的点就是垂足。

放入$k = (\mathbf{n} \cdot \mathbf{p} - c) / (\mathbf{n} \cdot \mathbf{n})$，设$F$为具有$\mathbf{f} = \mathbf{p} - k\mathbf{n}$的点。则$\mathbf{n} \cdot \mathbf{f} = \mathbf{n} \cdot \mathbf{p} - k\,\mathbf{n} \cdot \mathbf{n} = c$，因此$F$在$\ell$上。对于$\ell$上的每一个点$Q$，都有$\mathbf{n} \cdot \mathbf{q} = c$，所以
$$ \overrightarrow{FP} \cdot \overrightarrow{FQ} = k\mathbf{n} \cdot (\mathbf{q} - \mathbf{f}) = k(c - c) = 0. $$
所以三角形$PFQ$在$F$处有一个直角，且$PQ^2 = PF^2 + FQ^2 \ge PF^2$。因此，从$P$到$\ell$的距离是$PF = \lVert k\mathbf{n} \rVert = |k| \, \lVert \mathbf{n} \rVert$。由于$\mathbf{n} \cdot \mathbf{n} = \lVert \mathbf{n} \rVert^2$，距离等于$|\mathbf{n} \cdot \mathbf{p} - c| / \lVert \mathbf{n} \rVert$。
:::

::: lean thm:distance-point-line
:::

上面的框中显示了定理，正如证明助手Lean所表述的那样。

@fig:line-distance从另一个角度展示这个公式。取直线上的任意一点$A$，所求距离就是$\overrightarrow{AP}$在法线方向上的投影长度，且$\mathbf{n} \cdot (\mathbf{p} - \mathbf{a}) = \mathbf{n} \cdot \mathbf{p} - c$。

::: example ex:line-distance
点$P = (5, 4)$到直线$3x + 4y = 12$的距离是
$$ \frac{|3 \cdot 5 + 4 \cdot 4 - 12|}{\sqrt{3^2 + 4^2}} = \frac{19}{5} = 3.8. $$
点$(1, 1)$对应$|3 + 4 - 12| / 5 = 1$。数$3x_0 + 4y_0 - 12$在$P$时为正，在$(1, 1)$时为负，因此这两个点位于直线的两侧。
:::

::: figure fig:line-distance {fig=s23-line-distance width=0.55}
点$P = (5, 4)$到直线$3x + 4y = 12$的距离。阴影矩形表明$PF$的长度等于$\overrightarrow{AP}$在通过$A = (4, 0)$的法线$\mathbf{n} = (3, 4)$上的投影$AN$。两者长度均为$3.8$。
:::

::: pitfall pit:line-distance-absolute (保持绝对值，再除以长度)
不加绝对值时，@eq:distance-point-line可能为负数，而距离绝不会为负。符号只表示点$P$位于直线的哪一侧。另一个错误是忘记除以$\lVert \mathbf{n} \rVert$。先把直线写成$n_1 x + n_2 y = c$的形式，右边只保留$c$。
:::

## 船与灯塔

现在我们可以回答开头提出的问题了。

::: example ex:line-lighthouse
船位于$\mathbf{r} = (1, 1) + t(2, 1)$，其中$t$以10分钟为步长，从12:00之后算起；灯塔位于$L = (6, 6)$。根据@eq:line-foot，其中$\mathbf{l} - \mathbf{a} = (5, 5)$，
$$ t_0 = \frac{(2, 1) \cdot (5, 5)}{(2, 1) \cdot (2, 1)} = \frac{15}{5} = 3. $$
所以船在$t = 3$时离灯塔最近，也就是12:30，位置在点$C = (7, 4)$（@fig:line-lighthouse）。距离为$\lVert (6, 6) - (7, 4) \rVert = \sqrt{1 + 4} = \sqrt{5} \approx 2.24$公里。公式@thm:distance-point-line给出相同结果：路径为$x - 2y = -1$，且$|6 - 12 + 1| / \sqrt{5} = 5 / \sqrt{5} = \sqrt{5}$。
:::

::: figure fig:line-lighthouse {fig=s23-line-lighthouse width=0.7}
船在中午12时30分最接近灯塔$L$，位于点$C = (7, 4)$。此时从$L$到该点的连线垂直于航线，距离为$LC = \sqrt{5} \approx 2.24$公里。
:::

第一种方法给出时间和地点。公式只给出距离，但更快。用能回答你问题的方法。

::: check chk:distance
1. 求点$(2, 3)$到直线$4x - 3y = 5$的距离。
2. 求点$(0, 5)$到直线$\mathbf{r} = t(1, 2)$的垂足。
3. 一个点$P$到一条直线的距离为0。这说明了$P$什么？
:::
