---
title: 叉积
---

在@ex:plane-three-points中，我们需要一个同时与$\mathbf{a} = (-3, 2, 0)$和$\mathbf{b} = (-3, 0, 1)$正交的向量，我们通过解两个方程得到了$(2, 3, 6)$。在$\mathbb{R}^3$中，有一个公式可以直接给出这样的向量。用消元法解$\mathbf{a} \cdot \mathbf{x} = 0$和$\mathbf{b} \cdot \mathbf{x} = 0$，其中$\mathbf{a}$和$\mathbf{b}$为一般向量，其中一个解就是下个定义中的向量。每个分量都用到$\mathbf{a}$和$\mathbf{b}$在另外两个位置上的分量。

::: definition def:cross-product (叉积)
设$\mathbf{u} = (u_1, u_2, u_3)$和$\mathbf{v} = (v_1, v_2, v_3)$为$\mathbb{R}^3$中的向量。它们的**叉积**是向量
$$ \mathbf{u} \times \mathbf{v} = (u_2 v_3 - u_3 v_2,\; u_3 v_1 - u_1 v_3,\; u_1 v_2 - u_2 v_1) . $$
:::

这里有一个记住公式的方法。第1项用到第2、3个位置，第2项用到第3、1个位置，第3项用到第1、2个位置，按循环顺序$1 \to 2 \to 3 \to 1$。对于开头的向量，
$$ (-3, 2, 0) \times (-3, 0, 1) = (2 \cdot 1 - 0 \cdot 0,\; 0 \cdot (-3) - (-3) \cdot 1,\; (-3) \cdot 0 - 2 \cdot (-3)) = (2, 3, 6) , $$
@ex:plane-three-points的法向量。对于标准单位向量，$\mathbf{e}_1 \times \mathbf{e}_2 = \mathbf{e}_3$、$\mathbf{e}_2 \times \mathbf{e}_3 = \mathbf{e}_1$和$\mathbf{e}_3 \times \mathbf{e}_1 = \mathbf{e}_2$。

::: example ex:cross-area (叉积与面积)
对于$\mathbf{u} = (2, 0, 0)$和$\mathbf{v} = (1, \tfrac32, 0)$，$\mathbf{u} \times \mathbf{v} = (0 - 0,\; 0 - 0,\; 3 - 0) = (0, 0, 3)$。两个向量位于$xy$平面内，它们的叉积垂直立于该平面。以$\mathbf{u}$和$\mathbf{v}$为邻边的平行四边形，底边为2，高为$\tfrac32$，因此其面积为3，即向量$\mathbf{u} \times \mathbf{v}$的长度。@fig:cross-area展示了此图。
:::

::: figure fig:cross-area {fig=a1-cross-area width=0.5}
$\mathbf{u} = (2, 0, 0)$和$\mathbf{v} = (1, \tfrac32, 0)$的叉积$\mathbf{u} \times \mathbf{v} = (0, 0, 3)$垂直于由$\mathbf{u}$和$\mathbf{v}$决定的平行四边形。它的长度是3，也就是该平行四边形的面积。
:::

叉积是两个位于$\mathbb{R}^3$中的向量的乘积。其结果是一个向量，而不是一个数。对于$(1, 2, 3)$和$(2, 4, 6)$来说，它是$(12 - 12, 6 - 6, 4 - 4) = \mathbf{0}$：位于同一直线上的两个向量无法构成平行四边形，面积为0。

::: proposition prop:cross-rules (叉积的运算律)
设$\mathbf{u}$、$\mathbf{v}$、$\mathbf{w}$为$\mathbb{R}^3$中的向量，设$c$为一个实数，则：

1. $\mathbf{v} \times \mathbf{u} = -(\mathbf{u} \times \mathbf{v})$，特别是$\mathbf{u} \times \mathbf{u} = \mathbf{0}$；
2. $(\mathbf{u} + \mathbf{v}) \times \mathbf{w} = \mathbf{u} \times \mathbf{w} + \mathbf{v} \times \mathbf{w}$;
3. $(c\mathbf{u}) \times \mathbf{v} = c(\mathbf{u} \times \mathbf{v})$.
:::

::: proof
对于规则1，将定义中的$\mathbf{u}$与$\mathbf{v}$互换：第一个项变为$v_2 u_3 - v_3 u_2 = -(u_2 v_3 - u_3 v_2)$，其余两项以相同方式变号。结合$\mathbf{v} = \mathbf{u}$可得$\mathbf{u} \times \mathbf{u} = -(\mathbf{u} \times \mathbf{u})$，因此得到$\mathbf{u} \times \mathbf{u} = \mathbf{0}$。规则2和规则3成立，因为$\mathbf{u} \times \mathbf{v}$的每一项都是形如$\pm u_i v_j$的乘积和，而这样的表达式关于$\mathbf{u}$是线性的：例如$(u_2 + v_2) w_3 - (u_3 + v_3) w_2 = (u_2 w_3 - u_3 w_2) + (v_2 w_3 - v_3 w_2)$。
:::

## 正交与面积

下一个命题说明了公式的由来。它说的是：叉积正如@ex:cross-area所示，与两个因式都垂直，并且其长度是一个面积。

::: proposition prop:cross-orthogonal (叉积的正交性与面积)
设$\mathbf{u}$和$\mathbf{v}$为$\mathbb{R}^3$中的向量。则：

1. $(\mathbf{u} \times \mathbf{v}) \cdot \mathbf{u} = 0$和$(\mathbf{u} \times \mathbf{v}) \cdot \mathbf{v} = 0$；
2. $\lVert \mathbf{u} \times \mathbf{v} \rVert^2 = \lVert \mathbf{u} \rVert^2 \lVert \mathbf{v} \rVert^2 - (\mathbf{u} \cdot \mathbf{v})^2$.

如果$\mathbf{u}$和$\mathbf{v}$都不是$\mathbf{0}$，且$\theta$是它们之间的夹角，那么$\lVert \mathbf{u} \times \mathbf{v} \rVert = \lVert \mathbf{u} \rVert \, \lVert \mathbf{v} \rVert \sin\theta$，这正是以$\mathbf{u}$和$\mathbf{v}$为邻边的平行四边形的面积。
:::

::: proof
对于第1部分，展开：
$$ (\mathbf{u} \times \mathbf{v}) \cdot \mathbf{u} = (u_2 v_3 - u_3 v_2) u_1 + (u_3 v_1 - u_1 v_3) u_2 + (u_1 v_2 - u_2 v_1) u_3 . $$
六个乘积成对抵消：$u_1 u_2 v_3$与$-u_1 u_2 v_3$，等等。与$\mathbf{v}$相乘的乘积为0，这同样可由@prop:cross-rules的规则1得出，因为$(\mathbf{u} \times \mathbf{v}) \cdot \mathbf{v} = -(\mathbf{v} \times \mathbf{u}) \cdot \mathbf{v}$。

对于第2部分，左边是三个平方$(u_i v_j - u_j v_i)^2$的和，对三对指标$i < j$求和。右边展开：
$$ \lVert \mathbf{u} \rVert^2 \lVert \mathbf{v} \rVert^2 - (\mathbf{u} \cdot \mathbf{v})^2 = \sum_{i, j} u_i^2 v_j^2 - \sum_{i, j} u_i v_i u_j v_j . $$
含有$i = j$的项相互抵消。每一对$i < j$保留$u_i^2 v_j^2 + u_j^2 v_i^2 - 2 u_i v_i u_j v_j = (u_i v_j - u_j v_i)^2$，因此两边相等。

对于面积，@def:angle给出$\mathbf{u} \cdot \mathbf{v} = \lVert \mathbf{u} \rVert \, \lVert \mathbf{v} \rVert \cos\theta$，第二部分变为$\lVert \mathbf{u} \times \mathbf{v} \rVert^2 = \lVert \mathbf{u} \rVert^2 \lVert \mathbf{v} \rVert^2 (1 - \cos^2\theta) = \lVert \mathbf{u} \rVert^2 \lVert \mathbf{v} \rVert^2 \sin^2\theta$。因为$0 \leq \theta \leq \pi$，$\sin\theta \geq 0$，所以我们可以开平方根。平行四边形的底为$\lVert \mathbf{u} \rVert$，高为$\lVert \mathbf{v} \rVert \sin\theta$，这就是它的面积。
:::

第二部分是拉格朗日恒等式。由@thm:cauchy-schwarz可知，$\mathbf{u} \times \mathbf{v} = \mathbf{0}$成立当且仅当其中一个向量是另一个向量的倍数，如$(1, 2, 3)$和$(2, 4, 6)$所示。

::: lean prop:cross-orthogonal
:::

两个向量有两个单位方向，均与它们垂直，该公式选取其中之一。选择遵循@rem:right-hand所述的右手定则。

::: remark rem:right-hand (右手定则)
将右手手指沿$\mathbf{u}$指向，并弯向$\mathbf{v}$。若$\mathbf{u} \times \mathbf{v} \neq \mathbf{0}$，则大拇指指向$\mathbf{u} \times \mathbf{v}$。当坐标轴按本章方式画出时，此结论适用于$\mathbf{e}_1 \times \mathbf{e}_2 = \mathbf{e}_3$，且当$\mathbf{u}$和$\mathbf{v}$移动而始终不共线时，该结论依然成立。此陈述的精确形式需借助行列式，第7章会给出相关内容。
:::

## 三重积

三个向量$\mathbf{u}$、$\mathbf{v}$、$\mathbf{w}$在$\mathbb{R}^3$中构成一个盒子，其各个面为平行四边形。取$\mathbf{u}$与$\mathbf{v}$所确定的平行四边形作为底面。该平行四边形的面积是$\lVert \mathbf{u} \times \mathbf{v} \rVert$，盒子的高是向量$\mathbf{w}$在法向量$\mathbf{u} \times \mathbf{v}$上的投影的长度。由@sec:dot-length-angle可知，该投影的长度为$|\mathbf{w} \cdot (\mathbf{u} \times \mathbf{v})| / \lVert \mathbf{u} \times \mathbf{v} \rVert$。因此，体积等于底面积乘以高，即数值$|\mathbf{w} \cdot (\mathbf{u} \times \mathbf{v})|$。

::: proposition prop:triple-product (三重积)
设$\mathbf{u}$、$\mathbf{v}$、$\mathbf{w}$为$\mathbb{R}^3$中的向量，则
$$ \mathbf{u} \cdot (\mathbf{v} \times \mathbf{w}) = u_1 v_2 w_3 + u_2 v_3 w_1 + u_3 v_1 w_2 - u_1 v_3 w_2 - u_2 v_1 w_3 - u_3 v_2 w_1 , $$
和 $\mathbf{u} \cdot (\mathbf{v} \times \mathbf{w}) = \mathbf{v} \cdot (\mathbf{w} \times \mathbf{u}) = \mathbf{w} \cdot (\mathbf{u} \times \mathbf{v})$。
:::

::: proof
根据定义，
$$ \mathbf{u} \cdot (\mathbf{v} \times \mathbf{w}) = u_1 (v_2 w_3 - v_3 w_2) + u_2 (v_3 w_1 - v_1 w_3) + u_3 (v_1 w_2 - v_2 w_1) , $$
这就是六项公式。将$\mathbf{u} \to \mathbf{v} \to \mathbf{w} \to \mathbf{u}$中的向量按循环顺序重命名：三个带正号的项相互对应，三个带负号的项也相互对应。因此，该公式及其数值保持不变。
:::

数 $\mathbf{u} \cdot (\mathbf{v} \times \mathbf{w})$是 $\mathbf{u}$、$\mathbf{v}$、$\mathbf{w}$的**三重积**。六项公式是行分别为 $\mathbf{u}$、$\mathbf{v}$、$\mathbf{w}$的 3 行 3 列数组的行列式。第七章定义了各种尺寸的行列式，并在此背景下再次证明该结论。

::: example ex:triple-product (一个体积)
取$\mathbf{u} = (2, 0, 0)$、$\mathbf{v} = (1, 3, 0)$和$\mathbf{w} = (1, 1, 2)$，构成一个@fig:triple-product的盒子。然后取$\mathbf{v} \times \mathbf{w} = (3 \cdot 2 - 0 \cdot 1,\; 0 \cdot 1 - 1 \cdot 2,\; 1 \cdot 1 - 3 \cdot 1) = (6, -2, -2)$和$\mathbf{u} \cdot (\mathbf{v} \times \mathbf{w}) = 12$。用底面积乘以高来验证：$\mathbf{u} \times \mathbf{v} = (0, 0, 6)$，因此底面面积为6，而$\mathbf{w}$在$xy$平面上的高为2。体积是$6 \cdot 2 = 12$。
:::

::: figure fig:triple-product {fig=a1-triple-product width=0.45}
$\mathbf{u} = (2, 0, 0)$、$\mathbf{v} = (1, 3, 0)$和$\mathbf{w} = (1, 1, 2)$的盒子。有色底面面积为6，虚线段是$\mathbf{w}$以底面为基准的高度2。体积$6 \cdot 2 = 12$是三重积$\mathbf{u} \cdot (\mathbf{v} \times \mathbf{w})$。点划线边是位于盒子后面的隐藏边。
:::

三重积为0当且仅当盒子是扁平的，即三个向量共面于过原点的一个平面。这给出了判断@sec:linear-combinations的方法：三个向量在$\mathbb{R}^3$中张成$\mathbb{R}^3$当且仅当它们的三重积不为0。对于$\mathbf{w}_1 = (1, 0, 1)$、$\mathbf{w}_2 = (0, 1, 1)$和$\mathbf{w}_3 = (1, 1, 2)$，三重积为$1 \cdot (2 - 1) + 0 + 1 \cdot (0 - 1) = 0$，而@ex:three-vectors发现它们仅张成一个平面。第七章证明了这一判别法适用于任意数量的向量。

::: pitfall
叉积不具备结合律。$(\mathbf{e}_1 \times \mathbf{e}_1) \times \mathbf{e}_2 = \mathbf{0} \times \mathbf{e}_2 = \mathbf{0}$，但$\mathbf{e}_1 \times (\mathbf{e}_1 \times \mathbf{e}_2) = \mathbf{e}_1 \times \mathbf{e}_3 = -\mathbf{e}_2$。务必写上括号。
:::

::: pitfall
顺序很重要：$\mathbf{v} \times \mathbf{u} = -(\mathbf{u} \times \mathbf{v})$。叉积中的符号错误会使法向量指向相反方向，违背右手定则，但向量仍位于同一条线上。
:::

::: check chk:cross-product
1. 计算 $(1, 0, 0) \times (0, 0, 1)$，并用右手定则验证之。
2. 求顶点为$(0, 0, 0)$、$(1, 2, 0)$和$(3, 1, 0)$的三角形的面积。
3. $(1, 1, 0)$、$(0, 1, 1)$和$(1, 0, -1)$是否共面且经过原点？
:::
