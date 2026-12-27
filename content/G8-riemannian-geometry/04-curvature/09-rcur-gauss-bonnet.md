---
title: 任意度量的高斯–博内公式
---

设$M$为一个带黎曼度量的紧致曲面，可能是连通的，也可能不连通。设$dA$为其面积测度，设$\chi(M) = V - E + F$由一个光滑三角剖分（@thm:pou-triangulation）计算得出。G4断言存在这样的三角剖分，但未给出证明。G3证明了$\int K \, dA = 2\pi \chi$对$\mathbb{R}^3$中的曲面成立。此处的证明使用了一个仅连续的向量场。孤立零点的索引是@def:ggb-index的绕数。

## 向量场的指标

::: lemma lem:rcur-index-sum ($K$的积分与指数)
设$M$有定向，且设$X$是定义在$M$上的连续向量场，其零点$p_1, \dots, p_k$是孤立的。
$$ \int_M K \, dA = 2\pi \sum_{j} \operatorname{ind}_{p_j}(X) . $$ {#eq:rcur-index-sum}
:::

::: proof
设$D_1, \dots, D_k$为正坐标图中零点周围的不相交闭圆盘，设$M'$为$M$去掉其内部部分。在紧集$M'$上，有$|X| \ge c > 0$。由光滑划分单位，存在一个光滑向量场$Y$，在$M'$上满足$|Y - X| < c$。因此$Y \ne 0$在$M'$上成立，从$X$到$Y$的线段不会穿过$0$。故$X$与$Y$沿$\partial D_j$的绕行数相同，其值为$\operatorname{ind}_{p_j}(X)$。

在$M'$上定义$e_1 = Y/|Y|$，并令$e_2$构成$(e_1, e_2)$的一个正交归一框架。设$\alpha = \omega^2_1$，则$\nabla e_1 = \alpha \, e_2$。由@thm:rcur-cartan-second可知$d\alpha = \Omega^2_1 = -K \, dA$。斯托克斯定理给出
$$ \int_{M'} K \, dA = -\int_{\partial M'} \alpha = \sum_j \int_{\partial D_j} \alpha , $$ {#eq:rcur-outside}
其中$\partial D_j$的方向是$D_j$的边界方向。

在$D_j$的邻域内，设$(f_1, f_2)$是Gram-Schmidt正交化步骤从坐标图框架得到的正正交归一框架。设$\beta = \langle \nabla f_1, f_2 \rangle$。沿$\partial D_j$写出$e_1 = \cos\psi \, f_1 + \sin\psi \, f_2$。则$\nabla e_1 = (d\psi + \beta) e_2$，因此$\alpha = \beta + d\psi$。绕一圈后，$\psi$增加$2\pi \operatorname{ind}_{p_j}(X)$。指数是用坐标图框架定义的，但这些步骤通过框架将该框架形变为$(f_1, f_2)$。且$\int_{\partial D_j} \beta = \int_{D_j} d\beta = -\int_{D_j} K \, dA$。因此@eq:rcur-outside的右边等于$\sum_j \big( 2\pi \operatorname{ind}_{p_j}(X) - \int_{D_j} K \, dA \big)$。把$D_j$上的积分移到左边。
:::

左边不含$X$，右边不含度量。因此，一个适当的场就给出了所有度量的值。

## 一个三角剖分上的向量场

::: lemma lem:rcur-triangulation-field (自动取值为$V + E + F$的零点场)
设$M$是带光滑三角剖分的紧致定向曲面。在$M$上存在一个连续向量场，其零点为顶点、边的中点和三角形的中心，指数分别为$1$、$-1$和$1$。
:::

::: proof
设$\lambda_0, \lambda_1, \lambda_2$为三角形$T$上的重心坐标，取场
$$ \lambda_i' = \lambda_i \, (s - \lambda_i) , \qquad s = \lambda_0^2 + \lambda_1^2 + \lambda_2^2 . $$ {#eq:rcur-replicator}
由于$\lambda_0 + \lambda_1 + \lambda_2 = 1$，三个右边之和为$0$。在边$\lambda_0 = 0$上，有$\lambda_0' = 0$。因此，该场在该边上与边相切，且只依赖于$\lambda_1$和$\lambda_2$。三角剖分在每个闭三角形上是光滑嵌入$h_T$，两个三角形在公共边上给出相同的映射。因此，场$dh_T(\lambda')$在公共边上一致，并形成一个在$M$上的连续场$X$。在每个零点处，每个$\lambda_i$都是$0$或$s$。所以所有$\lambda_i \ne 0$都相等，零点就是引理中的点。

现在取一个零点的正坐标图，把零点放在$0$处，并把满足$r(x)/|x| \to 0$的项$r(x)$记为$o$。

*顶点。* 设它是$\lambda_0 = 1$。在它附近，对$i = 1, 2$有$\lambda_i' = \lambda_i + o$。用$x = h_T(\lambda)$可得每个三角形在该顶点处的$X = x + o$。因此$X$的旋转方式与场$x$相同，指数为$1$。

*中心。* 对于$\lambda_i = \frac{1}{3} + \epsilon_i$，有$\sum_i \epsilon_i = 0$、$s = \frac{1}{3} + o$和$\epsilon_i' = -\frac{1}{3} \epsilon_i + o$。所以$X = -\frac{1}{3} x + o$，指数同样是$1$。

*中点。* 设$t = \lambda_0$和$q = \frac{1}{2} (\lambda_1 - \lambda_2)$。则$s = \frac{1}{2} - t + o$，并且
$$ t' = \tfrac{1}{2} t + o , \qquad q' = -\tfrac{1}{2} q + o . $$ {#eq:rcur-saddle}
选择坐标图，使边在$0$处方向为$(1, 0)$，且$x = q \, (1, 0) + t \, (a_\pm, b_\pm) + o$在两个三角形上。这两个三角形位于边的两侧，因此可取$b_+ > 0 > b_-$。于是
$$ X = \big( {-\tfrac{1}{2}} x_1 + a_\pm t , \; \tfrac{1}{2} x_2 \big) + o , \qquad t = x_2 / b_\pm + o . $$
将$a_\pm$替换为$\tau a_\pm$，并让$\tau$从$1$变到$0$。主部仅在$x = 0$处对每个$\tau$消失。因此$X$具有$(-x_1, x_2)$的指标，即$-1$。
:::

::: theorem thm:rcur-gauss-bonnet (紧致曲面上黎曼度量的高斯-博内定理)
对于紧致曲面$M$上的每个黎曼度量
$$ \int_M K \, dA = 2\pi \chi(M) . $$ {#eq:rcur-gauss-bonnet}
:::

::: proof
若$M$有定向，则用两个引理：指数之和为$V - E + F$。若无定向，令$\pi \colon \tilde{M} \to M$为定向双覆盖（@prop:stk-double-cover），带度量$\pi^* g$。它是紧致定向的，且$\pi$是局部等距且二对一的。因此$\int_{\tilde{M}} K \, dA = 2 \int_M K \, dA$。$M$的每个三角形、边和顶点都恰好有两个提升，所以$\chi(\tilde{M}) = 2 \chi(M)$。
:::

因此$V - E + F$对所有三角剖分都相同，$\int K \, dA$对所有度量都相同。若曲面处处$K > 0$，则$\chi > 0$。环面上的度量要么处处$K = 0$，要么$K$取两种符号。

## 无法放入空间的环面

::: example ex:rcur-torus (不是$\mathbb{R}^3$中曲面的环面)
在环面$\mathbb{R}^2 / (2\pi \mathbb{Z})^2$上，设$g = e^{2u} (dx^2 + dy^2)$，其中$u = \frac{1}{4} \cos x \cos y$。由@prop:rcur-conformal，$K \, dA = -\Delta u \, dx \, dy = \frac{1}{2} \cos x \cos y \, dx \, dy$，这里用的是平坦度量的拉普拉斯算子。$|\cos|$在一个周期上的积分为$4$，所以$|K|$的积分为$8$。$K > 0$和$K < 0$的部分分别给出$+4$和$-4$（@fig:rcur-gauss-bonnet）。

$\mathbb{R}^3$中的紧致连通曲面有外单位法向量（@thm:stk-jordan-brouwer），且在其$K > 0$的部分上$\int K \, dA \ge 4\pi = 12.566$成立。事实上，对单位向量$v$，设$\langle x, v \rangle$在$x$处取最大值。满足$s > 0$的点$x + sv$在外部，所以$v$是$x$处的外法向量，且在那里$K \ge 0$。于是满足$K \ge 0$的点处的法向量覆盖$S^2$。$K$的积分至少是法映射像的面积，而满足$K = 0$的点由@thm:pou-sard给出面积$0$。因此，我们的环面不与$\mathbb{R}^3$中任何光滑曲面等距。
:::

::: figure fig:rcur-gauss-bonnet {fig=g8-rcur-gauss-bonnet width=1.0}
@ex:rcur-torus的环面。(a) 边长$2\pi$的正方形上的曲率$K$，深色部分为正，浅色部分为负。(b) 在$K > 0$部分的$K$积分、在$K < 0$部分的积分，以及总和$0$。虚线是$4\pi$，即$\mathbb{R}^3$中光滑紧致曲面第一个积分的最小值。
:::

::: algorithm alg:rcur-gauss-bonnet ($K$的积分)
输入：坐标图中矩形上的度量$g$，以及数$n$。

1. 取矩形网格的$n^2$个中点。
2. 在每一点，通过@alg:rcur-riemann计算$K \sqrt{\det g} = R_{1221} / \sqrt{\det g}$。
3. 将这些数的和乘以一个单元格的面积。
:::

这是该软件包的函数`Total`。球面需要两个圆盘，分别来自两个球极投影图，每个圆盘使用极坐标（`TotalDisc`）。对于环面上的十个度量，总和为$0$，误差不超过$4 \cdot 10^{-16}$。对于球面上的十个度量，结果为$12.566371$，即$4\pi$。

::: check chk:rcur-gauss-bonnet
1. 为$\mathbb{R}P^2$上的每个度量求$\int K \, dA$。
2. 由该定理，哪些紧致连通曲面可以具有处处$K < 0$的度量？
3. 在四面体的表面上验证@lem:rcur-triangulation-field：每种指数的零点各有多少个？
:::
