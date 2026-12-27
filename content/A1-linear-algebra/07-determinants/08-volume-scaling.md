---
title: 体积缩放
---

我们从面积和体积开始，也以它们结束。实$n \times n$矩阵$A$是$\mathbb{R}^n$上的映射$\mathbf{x} \mapsto A\mathbf{x}$。它把单位立方体映成以$A$的列为棱的平行六面体，把任意集合$S$映成集合$A(S)$，即所有$A\mathbf{x}$组成的集合，其中$\mathbf{x}$属于$S$。行列式说明体积如何变化。

::: theorem thm:det-volume (矩阵把体积乘以它的行列式)
设$A$为一个实$n \times n$矩阵，设$S$是$\mathbb{R}^n$中的一个具有体积的集合。则$A(S)$也具有体积，且
$$ \operatorname{vol} A(S) = |\det A| \operatorname{vol} S . $$ {#eq:volume-scaling}
特别地，以$A$的列向量为边的平行六面体，以及以其行向量为边的平行六面体，其体积均为$|\det A|$。
:::

“具有体积的集合”是什么意思，以及弯曲集合的体积是什么，属于后续卷册中的测度论。该卷在此理论下对所有这类集合证明了这个定理。Lean 证明（证明后的 Lean 框给出了名称）使用 Mathlib 中的测度论，涵盖所有集合。这里我们先对盒子证明这个定理，即体积为各边长度$q_i - p_i$之积的集合$[p_1, q_1] \times \dots \times [p_n, q_n]$，再说明为什么其余情形也随之成立。

::: proof
首先设$A$为奇异矩阵。其列向量不能张成$\mathbb{R}^n$（@sec:product-rule），因此所有点$A\mathbf{x}$都位于一个维度更小的子空间中，该子空间在$\mathbb{R}^n$中的体积为0。等式@eq:volume-scaling的两边均为0。

现在设$A$可逆。那么$A = E_1 \cdots E_k$可写成初等矩阵的乘积，且$A(S) = E_1(E_2(\cdots E_k(S)))$成立。由乘积法则，$|\det A| = |\det E_1| \cdots |\det E_k|$。所以只需对单个初等矩阵$E$证明@eq:volume-scaling对每个具有体积的集合成立。

取一个长方体 $S$。交换 $P_{ij}$ 交换每个点的坐标 $i$ 和 $j$，所以 $P_{ij}(S)$ 是一个边长顺序不同的长方体：体积不变，且 $|\det P_{ij}| = 1$。缩放 $D_i(c)$ 把坐标 $i$ 乘以 $c$，所以 $D_i(c)(S)$ 是一个将边 $i$ 乘以 $|c|$ 的长方体：体积乘以 $|c| = |\det D_i(c)|$。剪切 $E_{ij}(c)$ 给坐标 $i$ 加上 $c x_j$，其他坐标不变。固定除 $i$ 和 $j$ 外的所有坐标，把长方体切开。每个切面都是 $(x_i, x_j)$ 平面上的矩形；剪切把它变成底边和高度都相同的平行四边形，所以面积不变，与 @fig:shear-preserves-area 相同。长方体 $E_{ij}(c)(S)$ 的体积等于这些切面在其余坐标上的面积之和，所以等于长方体 $S$ 的体积，且 $|\det E_{ij}(c)| = 1$。

设 $S$ 是任意一个有体积的集合。用由小正方体组成的网格覆盖 $\mathbb{R}^n$。完全在 $S$ 内的正方体，以及与 $S$ 有交的正方体，给出两个长方体区域的并：一个在 $S$ 内，一个包围它。网格足够细时，它们的体积可以任意接近 $\operatorname{vol} S$。映射 $E$ 把它们变成两个集合：一个在 $E(S)$ 内，一个包围 $E(S)$。这两个集合的体积是原来的 $|\det E|$ 倍，因为不同正方体的像只在边界上重叠。所以 $\operatorname{vol} E(S)$ 等于 $|\det E| \operatorname{vol} S$。测度论的工作，就是把最后这一步做严密。
:::

::: lean thm:det-volume
:::

在平面中，@fig:volume-scaling 展示了圆盘情形的定理。单位圆盘在可逆矩阵作用下的像是一个椭圆，面积为 $|\det A|\,\pi$。网格说明了原因：每个单位正方形变成一个面积为 $|\det A|$ 的平行四边形，而圆盘由许多小正方形组成。

::: figure fig:volume-scaling {fig=a1-volume-scaling width=0.95}
一个矩阵把所有面积都乘以同一个数。（a）方格网格上的单位圆盘。（b）它在 $A = \begin{bmatrix} 2 & 1 \\ 0.5 & 1.5 \end{bmatrix}$ 作用下的像，是平行四边形网格上的一个椭圆。每个面积为 1 的正方形都变成面积为 $\det A = 2.5$ 的平行四边形，椭圆的面积为 $2.5\pi \approx 7.85$。
:::

## 定向

绝对值丢掉了 $\det A$ 的正负号。这个符号说明映射保持空间的方向，还是把方向翻转。在平面上，$\det A > 0$ 表示从 $A\mathbf{e}_1$ 到 $A\mathbf{e}_2$ 的转向是逆时针的，和从 $\mathbf{e}_1$ 到 $\mathbf{e}_2$ 的转向一样；而 $\det A < 0$ 表示映射像一面镜子一样把平面翻转，如 @fig:determinants-opening 所示。在每个维度中，我们都用这个符号来命名方向。

::: remark rem:orientation (定向)
在 $\mathbb{R}^n$ 中，由 $n$ 个向量 $\mathbf{v}_1, \dots, \mathbf{v}_n$ 组成的有序列表，如果以这些向量为行的矩阵行列式为正，就称为[正定向]{.idx}；如果行列式为负，就称为[负定向]{.idx}。在 $\mathbb{R}^3$ 中，正定向的列表也称为右手系。如果这些向量连续变化，而且始终线性无关，那么行列式也连续变化，并且始终不为 0，所以它保持原来的符号。
:::

这是 @rem:right-hand 右手法则的精确形式。设 $\mathbf{u} \times \mathbf{v} \neq \mathbf{0}$。根据 @eq:det-triple 和 @prop:triple-product，
$$ \det \begin{bmatrix} \mathbf{u} \\ \mathbf{v} \\ \mathbf{u} \times \mathbf{v} \end{bmatrix} = \mathbf{u} \cdot (\mathbf{v} \times (\mathbf{u} \times \mathbf{v})) = (\mathbf{u} \times \mathbf{v}) \cdot (\mathbf{u} \times \mathbf{v}) = \lVert \mathbf{u} \times \mathbf{v} \rVert^2 > 0 . $$
所以 $\mathbf{u}$、$\mathbf{v}$、$\mathbf{u} \times \mathbf{v}$ 总是右手系，正如 $\mathbf{e}_1$、$\mathbf{e}_2$、$\mathbf{e}_3$ 一样。右手手指的规则只是给画图中 $\mathbf{e}_1$、$\mathbf{e}_2$、$\mathbf{e}_3$ 的定向起了个名字。

叉积本身就是一个行列式。对 $\mathbb{R}^3$ 中的每个 $\mathbf{x}$，@eq:det-triple 给出 $\mathbf{x} \cdot (\mathbf{v} \times \mathbf{w}) = \det[\mathbf{x}; \mathbf{v}; \mathbf{w}]$，即行为 $\mathbf{x}$、$\mathbf{v}$、$\mathbf{w}$ 的行列式。沿第一行展开：$x_1$、$x_2$、$x_3$ 的系数是代数余子式 $C_{11}$、$C_{12}$、$C_{13}$，所以这些就是 $\mathbf{v} \times \mathbf{w}$ 的坐标。这就是那个记忆口诀的来历：
$$ \mathbf{v} \times \mathbf{w} = \begin{vmatrix} \mathbf{e}_1 & \mathbf{e}_2 & \mathbf{e}_3 \\ v_1 & v_2 & v_3 \\ w_1 & w_2 & w_3 \end{vmatrix} , $$
其中第一行是向量；沿这一行展开，是竖线符号唯一的含义。

## 超越线性映射

非线性映射在不同位置按不同的倍数拉伸。在一个点附近，光滑映射几乎像一个线性映射，也就是它的导数，而导数是一个矩阵。这个矩阵的行列式就是体积的局部缩放因子。这就是多元积分中换元法的规则，将在后续分卷中讨论。$dx\,dy = r\,dr\,d\theta$ 中的极坐标因子 $r$ 就是这样的一个行列式。

::: pitfall pit:volume-not-dimension
@thm:det-volume讨论的是$n \times n$矩阵和$\mathbb{R}^n$中的体积。一个$3 \times 2$矩阵把平面映到空间中的一个平面，面积也会按固定倍数变化。这个倍数是$\sqrt{\det(A^{\mathsf T}A)}$。由于$A$不是方阵，它本身没有行列式。第 11 章还会用到矩阵$A^{\mathsf T}A$。
:::

::: check chk:volume-scaling
1. 一个矩阵 $A$ 有 $\det A = -3$。一个面积为 2 的三角形在 $A$ 作用下的像，面积是多少？$A$ 是否保持定向？
2. 求椭圆 $\{(2x, 3y) : x^2 + y^2 \le 1\}$ 的面积，把它看作单位圆盘的像。
3. 列表 $(1, 0, 0)$、$(0, 0, 1)$、$(0, 1, 0)$ 是右手系吗？
:::
