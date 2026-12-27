---
title: 面积与体积
---

取平面内的两个向量$\mathbf{u} = (a, b)$和$\mathbf{v} = (c, d)$，它们是平行四边形的两条边，其中一个顶点在原点。它的面积是多少？第一章中有一种方法可以求出。将这两个向量置于空间中表示为$(a, b, 0)$和$(c, d, 0)$。它们的叉积是$(0, 0, ad - bc)$，由@prop:cross-orthogonal可知，其长度即为面积。所以
$$ \text{area} = |ad - bc| . $$ {#eq:area-two}
对于$\mathbf{u} = (3, 1)$和$\mathbf{v} = (1, 2)$，面积是$|3 \cdot 2 - 1 \cdot 1| = 5$。你可以用图画来验证：平行四边形位于矩形$[0, 4] \times [0, 3]$内，该矩形的面积为12。矩形中位于平行四边形外部的部分是两个面积为$\tfrac32$的三角形、两个面积为1的三角形以及两个单位正方形，它们的总面积为7。

## 有向面积

数$ad - bc$不只表示面积，它的符号还告诉我们两条边的顺序。把$\mathbf{u}$转向$\mathbf{v}$，取小于$180^\circ$的角。若转向是逆时针，如从$\mathbf{e}_1$到$\mathbf{e}_2$，则$ad - bc > 0$。若转向是顺时针，则$ad - bc < 0$。交换$\mathbf{u}$和$\mathbf{v}$，这个数就变号：$cb - da = -(ad - bc)$。@fig:signed-area展示了一个平行四边形以及它的两种顺序。

::: figure fig:signed-area {fig=a1-signed-area width=0.85}
同一个平行四边形，两种符号。（a）从$\mathbf{u} = (3, 1)$到$\mathbf{v} = (1, 2)$是逆时针转向，有向面积为$3 \cdot 2 - 1 \cdot 1 = 5$。（b）从$\mathbf{v}$到$\mathbf{u}$是顺时针转向，有向面积为$1 \cdot 1 - 2 \cdot 3 = -5$。
:::

为什么符号跟转向有关？把两个向量同时旋转同一个角度，使$\mathbf{u}$沿$x$轴正方向。这个旋转不改变数$ad - bc$。它的绝对值是面积，而旋转不改变面积。两个向量转动时，这个数连续变化，所以要从$5$变到$-5$，必须经过 0；而只有当平行四边形变平，这个数才为 0。旋转后，$\mathbf{u} = (a, 0)$与$a > 0$，且$ad - bc = ad$。这恰好当$d > 0$时为正；也就是$\mathbf{v}$位于轴的上方，这时从$\mathbf{u}$到$\mathbf{v}$的转向是逆时针。@sec:volume-scaling把这个论证对各种维度都给出了精确形式。

我们把$ad - bc$称为有序对$\mathbf{u}$、$\mathbf{v}$的[有向面积]{.idx}。这个符号不是缺陷；它正是让有向面积在加法下表现良好的原因，下一节会说明这一点。

## 平行六面体

在空间中，三个向量可以围成一个斜边的盒子。在$\mathbb{R}^n$中，$n$个向量也一样。

::: definition def:parallelepiped (平行六面体)
设$\mathbf{v}_1, \dots, \mathbf{v}_n$是$\mathbb{R}^n$中的向量。由$\mathbf{v}_1, \dots, \mathbf{v}_n$生成的**平行六面体**是满足下列条件的点的集合：
$$ t_1 \mathbf{v}_1 + t_2 \mathbf{v}_2 + \dots + t_n \mathbf{v}_n \quad \text{with } 0 \le t_i \le 1 \text{ for each } i . $$
向量$\mathbf{v}_i$是其在原点处的[边]{.idx}。
:::

::: lean def:parallelepiped
:::

对于$n = 2$，平行六面体是由两个向量张成的平行四边形；对于$n = 1$，它是从 0 到$v_1$的线段。对于$\mathbf{e}_1, \dots, \mathbf{e}_n$，它是[单位立方体]{.idx}，即所有坐标都在 0 与 1 之间的点的集合。如果其中一个向量是其他向量的线性组合，平行六面体就是扁平的：它落在一个更小的空间中，就像两条平行边张成的平行四边形落在一条直线上一样。

在$\mathbb{R}^3$中，第一章已经求出了体积。三重积$\mathbf{u} \cdot (\mathbf{v} \times \mathbf{w})$是以$\mathbf{u}$、$\mathbf{v}$、$\mathbf{w}$为边的平行六面体的体积（不考虑符号），而@prop:triple-product把它写成六个坐标乘积之和。@fig:parallelepiped给出了一个例子。符号同样表示顺序：当$\mathbf{u}$、$\mathbf{v}$、$\mathbf{w}$的方向与$\mathbf{e}_1$、$\mathbf{e}_2$、$\mathbf{e}_3$一致，也就是符合右手定则的顺序时，符号为正。

::: figure fig:parallelepiped {fig=a1-parallelepiped width=0.5}
由$\mathbf{u} = (2, 0, 0)$、$\mathbf{v} = (1, 2, 0)$和$\mathbf{w} = (0.5, 0.5, 1.5)$为边的平行六面体。以$\mathbf{u}$和$\mathbf{v}$为边的底面面积为 4，$\mathbf{w}$在底面上方的高为 1.5，体积为$4 \cdot 1.5 = 6$，即三重积$\mathbf{u} \cdot (\mathbf{v} \times \mathbf{w})$。
:::

::: example ex:area-triangle (三角形的面积)
求顶点为$P = (1, 1)$、$Q = (4, 2)$和$R = (2, 5)$的三角形的面积。从$P$出发的两条边是$\overrightarrow{PQ} = (3, 1)$和$\overrightarrow{PR} = (1, 4)$。以它们为边的平行四边形的有向面积为$3 \cdot 4 - 1 \cdot 1 = 11$，三角形是它的一半。所以面积为$\tfrac{11}{2}$。符号为正，所以顶点$P$、$Q$、$R$按逆时针方向依次排列。
:::

## 体积的三个性质

我们希望为$\mathbb{R}^n$中的$n$个向量定义有向体积，并且对每个$n$都这样做。像$ad - bc$这样的公式不能告诉我们怎样往更高维推广，所以我们改为寻找性质。用$D(\mathbf{u}, \mathbf{v}) = ad - bc$表示有向面积。有三个性质很突出。

首先，单位正方形的面积是 1：$D(\mathbf{e}_1, \mathbf{e}_2) = 1$。

其次，如果把一条边伸长到原来的$t$倍，面积就乘以$t$：$D(t\mathbf{u}, \mathbf{v}) = t\, D(\mathbf{u}, \mathbf{v})$。当$t > 0$时，底边伸长到原来的$t$倍，高不变。当$t < 0$时，这条边还会掉头，符号随之改变。对第二条边也有同样的结论。

第三，如果两条边相同，平行四边形就变平了：$D(\mathbf{u}, \mathbf{u}) = 0$。

第四条性质可以从这些性质以及下一节的另一条规则推出，但你也可以直接看出来：把一条边的若干倍加到另一条边上，平行四边形的形状变了，面积却不变：$D(\mathbf{u}, \mathbf{v} + t\mathbf{u}) = D(\mathbf{u}, \mathbf{v})$。新的平行四边形底边$\mathbf{u}$不变，$\mathbf{v} + t\mathbf{u}$的终点位于过$\mathbf{v}$的终点且平行于$\mathbf{u}$的直线上，所以高也不变。@fig:shear-preserves-area展示了这种[剪切]{.idx}。用坐标表示，就是$a(d + tb) - b(c + ta) = ad - bc$。

::: figure fig:shear-preserves-area {fig=a1-shear-preserves-area width=0.6}
剪切不改变面积。由$\mathbf{u}$、$\mathbf{v}$和由$\mathbf{u}$、$\mathbf{v} + t\mathbf{u}$为边的两个平行四边形，底边$\mathbf{u}$相同，高也都是 2，因为$\mathbf{v}$和$\mathbf{v} + t\mathbf{u}$的终点在同一条与$\mathbf{u}$平行的直线上。两者的面积都是 6。
:::

把一行的倍数加到另一行上，是消元的主要步骤。所以有向面积在消元过程中保持不变，这正是可以用消元法计算行列式的原因（@sec:by-elimination）。下一节中，我们把各条边写成矩阵的各行，并把上述性质作为任意阶数行列式的定义。

::: pitfall pit:triangle-half
行列式给出的是平行四边形的面积，不是三角形的面积。以$\mathbf{u}$和$\mathbf{v}$为两边的三角形，面积是它的一半。在空间中，以$\mathbf{u}$、$\mathbf{v}$、$\mathbf{w}$为边的四面体，体积是相应平行六面体的六分之一。
:::

::: pitfall pit:sign-order
有向面积取决于边的顺序。比较两个有向面积之前，先检查两者取边的顺序是否相同。求通常的面积时，取绝对值。
:::

::: check chk:volume
1. 求平行四边形在$(2, 5)$和$(1, 3)$、以及在$(1, 3)$和$(2, 5)$上的有向面积。
2. 证明：对平面中每个$\mathbf{u}$，都有$D(\mathbf{u}, 3\mathbf{u}) = 0$，并描述这个平行四边形。
3. 求以$(1, 0, 0)$、$(0, 2, 0)$和$(1, 1, 3)$为边的平行六面体的体积。
:::
