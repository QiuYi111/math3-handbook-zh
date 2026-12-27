---
title: 图形与局部形状
---

在每个点附近，曲面都是其切平面上的图形（@prop:rsf-local-graph）。因此，图形的公式描述了所有曲面在一点附近的形状，并且在高度函数的临界点处，这些公式形式简短。

## 图的曲率

::: proposition prop:gcv-graph (图的曲率)
设$h$是$\mathbb{R}^2$的开集上的光滑函数，并设$\mathbf{x}(u, v) = (u, v, h(u, v))$，其坐标法向量为$\mathbf{N} = (-h_u, -h_v, 1)/w$，其中$w = \sqrt{1 + h_u^2 + h_v^2}$。则
$$ K = \frac{h_{uu}h_{vv} - h_{uv}^2}{w^4} , \qquad H = \frac{(1 + h_v^2)\,h_{uu} - 2h_uh_v\,h_{uv} + (1 + h_u^2)\,h_{vv}}{2w^3} . $$ {#eq:gcv-graph}
在$h$的临界点处，$K$是$h$的海森矩阵的行列式，而$H$是其迹的一半。
:::

::: proof
由$\mathbf{x}_u = (1, 0, h_u)$和$\mathbf{x}_v = (0, 1, h_v)$得$E = 1 + h_u^2$、$F = h_uh_v$、$G = 1 + h_v^2$和$EG - F^2 = 1 + h_u^2 + h_v^2 = w^2$。由@exr:gmap-graph、$e = h_{uu}/w$、$f = h_{uv}/w$和$g = h_{vv}/w$。将这些代入@eq:gcv-formulas。在极值点处$h_u = h_v = 0$和$w = 1$。
:::

::: lean prop:gcv-graph
:::

@fig:gcv-graph展示了$h(x, y) = x^2/2 - y^2/2 + x^3/3$的图形。它的海森矩阵是$\operatorname{diag}(1 + 2x, -1)$，所以$K = -(1 + 2x)/w^4$。原点是临界点，且$K = -1$。曲面在原点处穿过切平面$z = 0$，并且在原点附近，$h$的等值线看起来和它的二次部分的等值线相似。

::: figure fig:gcv-graph {fig=g3-gcv-graph width=1.0}
左图：函数$h(x, y) = x^2/2 - y^2/2 + x^3/3$的图形，以及它在原点处与切平面$z = 0$相交的曲线（粗线）。右图：等值线$h = c$（实线）和二次部分的等值线$x^2/2 - y^2/2$（虚线），对应$c = 0, \pm 0.15, \pm 0.3$。在临界点附近，二者到二阶都一致。
:::

## 局部形状

$K$的符号决定曲面在一点附近位于其切平面的哪一侧。@fig:gcv-three-shapes展示了三种情况。

::: figure fig:gcv-three-shapes {fig=g3-gcv-three-shapes width=1.0}
三个在原点处有切平面$z = 0$的图形。左图：抛物面$z = (x^2 + y^2)/2$，其$K = 1$，位于平面的一侧。中图：马鞍面$z = (x^2 - y^2)/2$，其$K = -1$，位于平面的两侧。右图：柱面$z = x^2/2$，其$K = 0$，沿一条直线与平面相切。
:::

::: theorem thm:gcv-local-shape (K的符号与切平面)
设$\mathbf{p}$为$S$上的一点，设$P = \mathbf{p} + T_{\mathbf{p}}S$为$\mathbf{p}$处的切平面。

1. 若$K(\mathbf{p}) > 0$，则$\mathbf{p}$在$S$中存在一个邻域$V$，使得$V$中除$\mathbf{p}$外的所有点严格位于$P$的一侧。该侧是$\mathbf{N}(\mathbf{p})$在$H(\mathbf{p}) > 0$时所指的方向，而在$H(\mathbf{p}) < 0$时指向另一侧。
2. 若$K(\mathbf{p}) < 0$，则$\mathbf{p}$在$S$中的每个邻域内都有严格位于$P$两侧的点。
:::

::: proof
按@prop:gmap-height选取坐标，其中$\mathbf{p} = \mathbf{0}$，$T_{\mathbf{p}}S$为$xy$平面，且$\mathbf{N}(\mathbf{p}) = (0, 0, 1)$。在$\mathbf{p}$附近，曲面是图形$z = h(x, y)$，满足$h(0, 0) = 0$和$\nabla h(0, 0) = \mathbf{0}$。点$(x, y, h(x, y))$位于$\mathbf{N}(\mathbf{p})$的一侧，当且仅当$h(x, y) > 0$。由@prop:gcv-graph，海森矩阵$\operatorname{Hess} h(0, 0)$的行列式为$K(\mathbf{p})$，迹为$2H(\mathbf{p})$。

若$K(\mathbf{p}) > 0$，海森矩阵的两个特征值同号，则$H(\mathbf{p})$的符号相同。因此当$H(\mathbf{p}) > 0$时，海森矩阵为正定矩阵，且$h$在原点处有严格局部极小值$0$，依据@thm:second-derivative-test-rn。则$h > 0$在原点附近成立，除原点外。当$H(\mathbf{p}) < 0$时，海森矩阵为负定矩阵，且$h < 0$在原点附近情形类似。

若$K(\mathbf{p}) < 0$，则特征值符号相反，Hessian为不定矩阵。由@thm:second-derivative-test-rn的第3部分可知，在任意接近原点的点处，存在$h > 0$的方向和$h < 0$的方向。
:::

该定理在$K(\mathbf{p}) = 0$时无意义，所有情形均出现。表面$z = x^4 + y^4$在原点处有平面点，且位于其切平面之上。表面$z = y^2 + x^3$在该点处有抛物点，且在$x$轴上取正负两种符号。表面$z = x^3 - 3xy^2$即函数@fig:gmap-monkey的猴鞍，有平面点，并在六个扇区中取正负两种符号。曲面@fig:gcv-three-shapes位于切平面的一侧，并沿一条整条直线与切平面相切。

设$S$上的点$K > 0$为椭圆点，在它附近，$S$看起来像一个帽盖。因此在所有点处都有$K > 0$的曲面，在每一点都朝同一方向弯曲，就像球面一样。在所有点处都有$K < 0$的曲面，在每一点都是鞍点。它不含帽盖，因此不能在任一点处从一侧与平面相切。

::: check chk:gcv-graphs
1. 求图形$z = x^2 + xy + 2y^2$在原点处的$K$和$H$，并判断它在该点附近位于切平面的哪一侧。
2. 证明$(\pi/2, \pi/2)$和$(0, 0)$是函数$h(x, y) = \sin x \sin y$的临界点，并求其图像在两点处的$K$。
:::
