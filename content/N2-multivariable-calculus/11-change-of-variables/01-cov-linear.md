---
title: 变量的线性变换
---

A1 已经证明，方阵$A$会把体积乘以$|\det A|$（@thm:det-volume）。那里的证明对盒子是精确的；对其他集合，则用细小的立方体网格来论证，并把最后一步留到了后面的一卷。有了第10章的积分，我们可以对每个乔丹可测集把这一步变得精确。然后从体积过渡到积分：线性变量替换会把积分乘以$|\det A|$。

## 薄集的像

第一个问题是，$A(D)$是否真的有体积。它的边界必须是零内容集。下面的引理表明，不会过度拉伸距离的映射，会把零内容集映成细集。

::: lemma lem:cov-lipschitz-content-zero (内容为零的集合的像) {lean="none: the proof needs a cover of a set of content zero by small cubes, and it is long"}
1. 设$Z \subseteq \mathbb{R}^n$是零内容集，$\mathbf{g} \colon Z \to \mathbb{R}^n$对所有$Z$中的$\mathbf{x}, \mathbf{y}$满足$\lVert \mathbf{g}(\mathbf{x}) - \mathbf{g}(\mathbf{y}) \rVert \le L \lVert \mathbf{x} - \mathbf{y} \rVert$。则$\mathbf{g}(Z)$是零内容集。
2. 设$U \subseteq \mathbb{R}^n$是开集，$\mathbf{g} \colon U \to \mathbb{R}^n$属于$C^1$类，$Z$是零内容集，且其闭包是$U$的紧子集。则$\mathbf{g}(Z)$是零内容集。
:::

第1部分的条件是 Lipschitz 条件，常数为 $L$，如同 N1（@def:lipschitz）中所述，现考虑同一维度空间之间的映射。

::: proof
1. 设$\varepsilon > 0$，并用盒子$B_1, \dots, B_k$覆盖$Z$，其总体积小于$\varepsilon$。首先把盒子换成立方体。设$s > 0$很小，把$\mathbb{R}^n$划分为边长为$s$的闭立方体网格。边长为$h_1, \dots, h_n$的盒子至多与$(h_1/s + 2) \cdots (h_n/s + 2)$个网格立方体相交，其总体积至多为$(h_1 + 2s) \cdots (h_n + 2s)$。当$s \to 0$时，这趋向于$h_1 \cdots h_n$。因此，当$s$足够小时，与盒子$B_j$相交的网格立方体覆盖$Z$，且总体积小于$2\varepsilon$。设这些立方体为$C_1, \dots, C_m$，于是$m s^n < 2\varepsilon$。

一个立方体 $C_i$ 的两个点之间的距离至多为 $\sqrt{n} \, s$，即该立方体对角线的长度。当集合 $Z \cap C_i$ 非空时，固定其中一点 $\mathbf{z}_i$。$\mathbf{g}(Z \cap C_i)$ 中的每个点到 $\mathbf{g}(\mathbf{z}_i)$ 的距离至多为 $L \sqrt{n} \, s$，因此它位于以 $\mathbf{g}(\mathbf{z}_i)$ 为中心、边长为 $2L\sqrt{n} \, s$ 的立方体内部。这些 $m$ 个立方体覆盖了 $\mathbf{g}(Z)$，它们的总体积为
$$ m \, (2 L \sqrt{n})^n s^n < (2 L \sqrt{n})^n \cdot 2\varepsilon . $$
常数$(2L\sqrt{n})^n$与$\varepsilon$无关，因此$\mathbf{g}(Z)$是零内容集。

2. 设$K$为$Z$的闭包。$K$中的每一点都是一个闭立方体的中心，这个闭立方体位于$U$内，因为$U$是开集。这些立方体的内部覆盖了紧集$K$，因此其中有限多个就能覆盖它，不妨设它们是$Q_1, \dots, Q_k$的内部。函数$\mathbf{g}$的偏导数在紧立方体$Q_j$上连续，因此算子范数$D\mathbf{g}$（@def:operator-norm）在这个立方体上有界，不超过某个数$M_j$。立方体是凸的，因此中值不等式（@thm:mean-value-inequality）给出：对$\mathbf{x}, \mathbf{y}$∈$Q_j$，有$\lVert \mathbf{g}(\mathbf{x}) - \mathbf{g}(\mathbf{y}) \rVert \le M_j \lVert \mathbf{x} - \mathbf{y} \rVert$。由第1部分可知，每个集合$\mathbf{g}(Z \cap Q_j)$的测度为0，且$\mathbf{g}(Z)$是它们的并集。
:::

线性映射满足第1部分的条件，其中$L = \lVert A \rVert$是算子范数，因为$\lVert A\mathbf{x} - A\mathbf{y} \rVert \le \lVert A \rVert \lVert \mathbf{x} - \mathbf{y} \rVert$。可逆矩阵是$\mathbb{R}^n$上的连续双射，且其逆也连续，因此它把内部点映到内部点，把边界点映到边界点：$\partial \big( A(D) \big) = A(\partial D)$。所以，Jordan可测集在可逆矩阵下的像也是Jordan可测集。

## 体积

::: theorem thm:linear-change-volume (变量的线性变换)
设$A$为可逆的$n \times n$矩阵，设$D \subseteq \mathbb{R}^n$为Jordan可测集。则$A(D)$为Jordan可测集，且
$$ v\big( A(D) \big) = |\det A| \, v(D) . $$ {#eq:cov-linear-volume}
如果$f$在$A(D)$上有界且连续，则
$$ \int_{A(D)} f = |\det A| \int_D f \circ A . $$ {#eq:cov-linear-integral}
:::

::: lean thm:linear-change-volume
:::

@fig:cov-det-volume展示了平面上的图形。单位正方形的网格变为相同平行四边形的网格，每个平行四边形的面积为$|\det A|$。由许多小正方形组成的集合，会变为由同样数量的小平行四边形组成的集合。

::: figure fig:cov-det-volume {fig=n2-det-volume width=0.85}
矩阵$A = \begin{bmatrix} 2 & 1 \\ 0.5 & 1.5 \end{bmatrix}$，其中$\det A = 2.5$。（a）阴影部分是单位正方形，以及边长为$\frac14$的正方形网格。（b）它们的像。单位正方形映到由列向量$A\mathbf{e}_1 = (2, 0.5)$和$A\mathbf{e}_2 = (1, 1.5)$张成的平行四边形，面积为2.5；每个小正方形映到一个面积为$2.5/16$的小平行四边形。
:::

::: proof
我们看到$A(D)$是Jordan可测的。体积公式的证明分为三步。

*第一步：一个初等矩阵和一个矩形框。* 设 $E$ 为一个初等矩阵，$Q = [a_1, b_1] \times \dots \times [a_n, b_n]$ 为一个矩形框。如果 $E$ 交换两个坐标，$E(Q)$ 是一个具有相同边长但边长顺序不同的矩形框。如果 $E$ 将坐标 $i$ 乘以 $c \ne 0$，$E(Q)$ 是一个其边长 $i$ 变为 $|c|$ 倍的矩形框。在两种情况下均有 $v(E(Q)) = |\det E| \, v(Q)$。设 $E$ 为将 $c x_j$ 加到坐标 $i$ 上的剪切变换，且 $j \ne i$，因此有 $\det E = 1$。当一个点 $\mathbf{y}$ 的除 $i$ 外的所有坐标均在其区间内时，该点位于 $E(Q)$ 中。
$$ a_i + c \, y_j \le y_i \le b_i + c \, y_j . $$
记$\mathbf{y} = (\mathbf{y}', y_i)$，其中$\mathbf{y}'$列出其他坐标，并设$Q'$为由其他边长构成的长方体。固定$\mathbf{y}'$。当$\mathbf{y}'$在$Q'$中时，取$\mathbf{y}$在$E(Q)$中的$y_i$构成一个长度为$b_i - a_i$的区间；否则没有取值。考虑在$E(Q)$上取1、其他地方取0的函数。因为$E(Q)$是Jordan可测的，所以它在大长方体上可积。由Fubini定理（@thm:fubini-box），可得
$$ v\big( E(Q) \big) = \int_{Q'} (b_i - a_i) \, d\mathbf{y}' = v(Q) . $$
@fig:cov-shear展示了$n = 2$时的情形：剪切把每个水平切片沿自身平移，不改变其长度。

*第2步：初等矩阵和Jordan可测集。* 设$Q$为包含$D$的长方体，设$P$为以为$Q$的划分。设$S_1$为$P$中包含于$D$的子长方体的并，$S_2$为与$D$相交的子长方体的并。则$S_1 \subseteq D \subseteq S_2$，所以$E(S_1) \subseteq E(D) \subseteq E(S_2)$。两个子长方体相交于零测度集，它们的像也相交于零测度集，这是由@lem:cov-lipschitz-content-zero得到的。因此，由@prop:volume-additive和第1步可得
$$ |\det E| \sum_{R \subseteq D} v(R) \le v\big( E(D) \big) \le |\det E| \sum_{R \cap D \ne \emptyset} v(R) . $$
设$\mathbf{1}_D$为在$D$上取1、在$Q \setminus D$上取0的函数。左边的和是下和$L(\mathbf{1}_D, P)$，因为$m_R(\mathbf{1}_D) = 1$当且仅当$R$在$D$中。右边的和是上和$U(\mathbf{1}_D, P)$，因为$M_R(\mathbf{1}_D) = 1$当且仅当$R$与$D$相交。函数$\mathbf{1}_D$可积，积分为$v(D)$（@prop:mult-continuous-region），所以由@prop:mult-riemann-criterion，存在一些划分，使得两个和都任意接近$v(D)$。因此$v(E(D)) = |\det E| \, v(D)$。

*第3步：任意可逆矩阵。* 把$A = E_1 E_2 \cdots E_k$写成初等矩阵的乘积，如A1中那样。于是$A(D) = E_1(E_2(\cdots E_k(D)))$，每一步都把Jordan可测集映成Jordan可测集，并且每一步都把体积乘以$|\det E_j|$。这些数的乘积是$|\det A|$，因为矩阵乘积的行列式等于各行列式的乘积。

对于积分，设$g = f \circ A$，它在$D$上有界且连续。设$Q$和$P$如第2步中那样，设$g_D$在$D$上等于$g$，在$Q \setminus D$上取0；设$f_{A(D)}$在$A(D)$上等于$f$，其他地方取0。$f_{A(D)}$在$A(R)$上的取值就是$g_D$在$R$上的取值，所以它们介于$m_R(g_D)$和$M_R(g_D)$之间。集合$A(R)$是Jordan可测的，它们覆盖$A(Q)$，并且其中任意两个的交是零测度集。函数$f_{A(D)}$在每个$A(R)$上可积，因为在大长方体上，在$A(R)$上取$f_{A(D)}$、其他地方取0的函数除在零测度集$\partial A(D) \cup \partial A(R)$上外都连续（@thm:mult-integrable-content-zero）。因此，由@prop:volume-additive和体积公式，
$$ |\det A| \, L(g_D, P) \le \sum_R \int_{A(R)} f_{A(D)} = \int_{A(D)} f \le |\det A| \, U(g_D, P) . $$
这里我们还用到了：$f_{A(D)}$在$A(Q)$上的积分等于$f$在$A(D)$上的积分，因为$f_{A(D)}$在$A(D)$之外为0。函数$g_D$在$Q$上可积，这由@prop:mult-continuous-region可得，因此对合适的$P$，两个界都任意接近$|\det A| \int_Q g_D = |\det A| \int_D g$。
:::

::: figure fig:cov-shear {fig=n2-shear width=0.85}
剪切保持面积。（a）一个矩形被切成水平薄片。（b）它在$(x, y) \mapsto (x + 0.8 y, \, y)$下的像。每片沿自身滑动$0.8 y$，长度不变，因此由Fubini定理，平行四边形和矩形的面积相同。
:::

如果$A$不可逆，那么$A(D)$位于一个维数更小的子空间$W$中。可逆矩阵$B$把$W$映到超平面$x_n = 0$中，而这个超平面的一个有界部分位于一个扁长方体里，所以它是零测度集。由@lem:cov-lipschitz-content-zero对$B^{-1}$的应用，集合$A(D)$是零测度集，且@eq:cov-linear-volume两边都为0。

## 例

::: example ex:cov-ellipse (椭圆的面积)
设$a, b > 0$。椭圆$E = \{ (x, y) : x^2/a^2 + y^2/b^2 \le 1 \}$是单位圆盘$D$在矩阵$A = \begin{bmatrix} a & 0 \\ 0 & b \end{bmatrix}$下的像：点$(u, v)$映到$(au, bv)$，并且$u^2 + v^2 \le 1$当且仅当$(au)^2/a^2 + (bv)^2/b^2 \le 1$。单位圆盘的面积是$\pi$，所以由@eq:cov-linear-volume，椭圆的面积是$ab\pi$。用对角矩阵$3 \times 3$做同样的论证，可得半轴为$a$、$b$和$c$的椭球体积为$\frac43 \pi abc$，这需要先知道单位球的体积$\frac43 \pi$，而@sec:cov-spherical计算了它。
:::

实际中，我们常常知道新变量作为旧变量的函数，即$\mathbf{u} = B\mathbf{x}$。这时$\mathbf{x} = A\mathbf{u}$，其中$A = B^{-1}$，且$|\det A| = 1/|\det B|$。

::: example ex:cov-parallelogram (一个平行四边形)
设$T$是由直线$x + y = 0$、$x + y = 1$、$x - 2y = 0$和$x - 2y = 3$围成的平行四边形。我们计算$\iint_T (x + y)^2 \, dA$。新变量$u = x + y$和$v = x - 2y$把$T$变成矩形$R = [0, 1] \times [0, 3]$。写成矩阵形式$\mathbf{u} = B\mathbf{x}$，其中
$$ B = \begin{bmatrix} 1 & 1 \\ 1 & -2 \end{bmatrix}, \qquad \det B = -3 , $$
所以$T = A(R)$，其中$A = B^{-1}$且$|\det A| = \frac13$。被积函数在新变量下为$u^2$。由@eq:cov-linear-integral，
$$ \iint_T (x + y)^2 \, dA = \frac13 \iint_R u^2 \, du \, dv = \frac13 \cdot \frac13 \cdot 3 = \frac13 . $$
在旧变量下，$T$不容易归入第10章中的任何一类，积分需要分成三块。
:::

::: pitfall pit:cov-inverse-factor
@eq:cov-linear-integral中的因子属于从新变量到旧变量的映射，即$\mathbf{x} = A\mathbf{u}$。当换元以$\mathbf{u} = B\mathbf{x}$的形式给出时，因子是$1/|\det B|$，而不是$|\det B|$。验证：新区域$R$在@ex:cov-parallelogram中的面积是3，而$T$的面积是$v(T) = \frac13 \cdot 3 = 1$。如果用错因子，$v(T)$会是9。
:::

::: check chk:cov-linear
1. 求平行四边形$\{ (x, y) : 0 \le x - y \le 2, \ 0 \le x + 3y \le 4 \}$的面积。
2. 矩阵$A$把平面旋转角度$\alpha$，$D$是以原点为中心的圆盘。证明：对每个在$D$上连续的$f$，都有$\iint_D f(A\mathbf{u}) \, d\mathbf{u} = \iint_D f \, dA$。
:::
