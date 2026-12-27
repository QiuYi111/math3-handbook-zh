---
title: 凸集与凸组合
---

回顾N2的内容，一个集合$C \subseteq \mathbb{R}^n$是凸集，当且仅当它包含其中任意两点之间的线段（@sec:top-connected）。对于$x, y \in \mathbb{R}^n$，该线段是
$$ [x, y] = \{ (1 - t) x + t y : 0 \le t \le 1 \} . $$
空集和一个点都是凸集。在本卷中，向量不加粗，$\langle x, y \rangle = x^{\mathsf T} y$是$\mathbb{R}^n$的内积。

圆盘和没有向内凹角的多边形是凸的，L形集合不是。要证明一个集合不是凸的，只需找一条两端都在集合内、但又离开集合的线段。

## 凸组合

::: definition def:cvxs-convex-combination (凸组合)
设 $x_1, \dots, x_k \in \mathbb{R}^n$。$x_1, \dots, x_k$的**凸组合**是一个点
$$ \lambda_1 x_1 + \dots + \lambda_k x_k \qquad \text{with } \lambda_i \ge 0 \text{ and } \lambda_1 + \dots + \lambda_k = 1 . $$ {#eq:cvxs-convex-combination}
:::

::: lean def:cvxs-convex-combination
:::

权重$\lambda_i$是混合物的比例。对于$k = 2$，凸组合构成线段$[x_1, x_2]$。对于平面内不共线的三个点，它们形成以这些点为顶点的三角形，而权重就是该点的重心坐标。例：$(1, 1) = \frac12 (0, 0) + \frac14 (4, 0) + \frac14 (0, 4)$，该点位于以这些点为顶点的三角形内部。

::: lemma lem:cvxs-combinations (凸集包含其凸组合。)
一个集合$C$是凸集，当且仅当它包含其有限多个点的每一个凸组合。
:::

::: proof
如果$C$包含所有凸组合，则它也包含两点的组合，因此是凸集。对于逆命题，我们对点的个数$k$进行归纳。当$k = 1$时，该组合为$x_1 \in C$。设$k \ge 2$，且设$x = \sum_{i=1}^k \lambda_i x_i$是$C$中各点的凸组合。若$\lambda_k = 1$，则$x = x_k \in C$。否则令$s = 1 - \lambda_k > 0$。权重$\lambda_i / s$对应于$i < k$是非负的且总和为1，所以$z = \sum_{i < k} (\lambda_i/s) x_i$在$C$中，由归纳法可知。则$x = s z + (1 - s) x_k$位于线段$[z, x_k]$上，因此$x \in C$。
:::

::: lean lem:cvxs-combinations
:::

## 保持凸性的运算

通常，从简单的凸集构造一个集合比验证定义更容易。对于集合$A, B \subseteq \mathbb{R}^n$和一个数$c$，记$A + B = \{ a + b : a \in A, \ b \in B \}$为闵可夫斯基和，记$cA = \{ ca : a \in A \}$为。映射$F \colon \mathbb{R}^n \to \mathbb{R}^m$是仿射的，当且仅当$F(x) = Mx + v$对某个矩阵$M$和向量$v$成立。

::: proposition prop:cvxs-operations (保持凸性的运算)
1. 任意一族凸集的交集是凸集。
2. 若$C \subseteq \mathbb{R}^n$是凸的且$F \colon \mathbb{R}^n \to \mathbb{R}^m$是仿射的，则像$F(C)$是凸的。若$D \subseteq \mathbb{R}^m$是凸的，则原像$F^{-1}(D)$是凸的。
3. 如果$A, B \subseteq \mathbb{R}^n$是凸的且$c \in \mathbb{R}$，那么$A + B$和$cA$是凸的。
4. 如果$A \subseteq \mathbb{R}^n$和$B \subseteq \mathbb{R}^m$是凸集，那么$A \times B \subseteq \mathbb{R}^{n+m}$是凸集。
:::

::: proof
固定$0 \le t \le 1$。（1）如果$x$和$y$都在该族的每个集合中，那么$(1 - t) x + t y$也在其中。（2）仿射映射保持凸组合：$F((1 - t) x + t y) = (1 - t) F(x) + t F(y)$，因为$(1 - t) v + t v = v$。所以当$x, y \in C$时，点$(1 - t) F(x) + t F(y)$在$F(C)$中；若$F(x), F(y) \in D$，它也在$D$中。（3）$A + B$是$A \times B$在线性映射$(a, b) \mapsto a + b$下的像，$cA$是$A$在$x \mapsto cx$下的像。应用（4）和（2）。（4）$(1 - t)(a, b) + t (a', b')$的每个坐标块，分别是$A$或$B$中某个线段上的点。
:::

::: lean prop:cvxs-operations
:::

两个凸集的并集不一定凸（两个不相交的圆盘），且一个凸集的补集也不一定凸（圆盘的补集）。

## 凸集目录

1. 超平面与半空间。设$a \ne 0$和$\beta \in \mathbb{R}$。超平面$\{ x : \langle a, x \rangle = \beta \}$和闭半空间$\{ x : \langle a, x \rangle \le \beta \}$是凸集：若$\langle a, x \rangle \le \beta$和$\langle a, y \rangle \le \beta$，则$\langle a, (1 - t) x + t y \rangle \le (1 - t) \beta + t \beta = \beta$。具有$<$的开半空间也是凸的。由@prop:cvxs-operations可知，满足有限个线性不等式的解集$\{ x : Ax \le b \}$是凸集。此处及以下，向量间的不等式逐项成立。@eq:cvxs-diet的饮食区域就是这样的集合。它无界，但其位于直线$x + y = s$下方且满足$s \ge 6$的部分是一个凸多边形。
2. 范数球。设$\lVert \cdot \rVert$是定义在$\mathbb{R}^n$（@def:rn-norm）上的任意范数。球$\{ x : \lVert x - c \rVert \le r \}$是凸的：对其中任意两点$x, y$，三角不等式给出$\lVert (1 - t) x + t y - c \rVert \le (1 - t) \lVert x - c \rVert + t \lVert y - c \rVert \le r$。在平面上，1-范数、最大范数和欧几里得范数的单位球分别是一个菱形、一个正方形和一个圆盘。
3. 标准单纯形。集合
$$ \Delta_n = \{ x \in \mathbb{R}^n : x \ge 0 , \ x_1 + \dots + x_n = 1 \} $$ {#eq:cvxs-simplex}
是$n$个半空间和一个超平面的交集。它的点就是$n$种结果上的概率向量，也是$n$个点的凸组合的权重。每个$x \in \Delta_n$都是单位向量的凸组合$\sum_i x_i e_i$。
4. 椭球体。设$A$为可逆的$n \times n$矩阵，且$c \in \mathbb{R}^n$。集合$E = \{ c + Au : \lVert u \rVert \le 1 \}$是欧几里得单位球的仿射像，因此是凸集。令$P = A A^{\mathsf T}$，它是正定矩阵，且$E = \{ x : (x - c)^{\mathsf T} P^{-1} (x - c) \le 1 \}$，因为$u = A^{-1}(x - c)$。
5. 二阶锥。集合
$$ \mathcal{Q}_n = \{ (x, t) \in \mathbb{R}^{n} \times \mathbb{R} : \lVert x \rVert \le t \} $$ {#eq:cvxs-soc}
是凸的：如果$\lVert x \rVert \le t$和$\lVert y \rVert \le s$，则$\lVert (1 - \lambda) x + \lambda y \rVert \le (1 - \lambda) t + \lambda s$。对于$n = 2$，它是冰激凌覆盖圆盘的实心锥，如@fig:cvxs-cones所示。
6. 正定锥。设$\mathbb{S}^n$为对称$n \times n$矩阵的空间，$\mathbb{S}^n_+$为其正定矩阵的集合，即所有满足$v^{\mathsf T} X v \ge 0$的矩阵（对任意$v$（@def:positive-semidefinite））。对于每一个$v$，条件$v^{\mathsf T} X v \ge 0$在$X$的各个元素上是线性的，因此$\mathbb{S}^n_+$是$\mathbb{S}^n$中若干半空间的交集，且是凸集。对于$n = 2$，行分别为$(a, b)$和$(b, c)$的矩阵是正定矩阵当且仅当$a \ge 0$、$c \ge 0$和$ac \ge b^2$。

最后两个集合在@sec:cvxs-cones的意义下是锥体。@exr:cvxs-psd-not-polyhedral表明，有限个半空间无法割出最后一个集合。

## 内点与闭包

凸集的内部和闭包都是凸集，这可由后文各节要用到的关于线段的引理得到。

::: lemma lem:cvxs-segment (线段原理)
设$C \subseteq \mathbb{R}^n$是凸集，$x$是$C$的内点，且$y \in \overline{C}$。那么对$0 \le t < 1$的每个点$(1 - t) x + t y$，它都是$C$的内点。
:::

::: proof
设$B(x, r) \subseteq C$为一个开球，设$z = (1 - t) x + t y$且$0 \le t < 1$。若$t = 0$，则$z = x$。设$t > 0$。由于$y$在闭包中，存在$y' \in C$使得$\lVert y - y' \rVert < (1 - t) r / (2t)$。设$w$在球$B(z, (1 - t) r/2)$内，令$x' = (w - t y')/(1 - t)$，使得$w = (1 - t) x' + t y'$。则
$$ \lVert x' - x \rVert = \frac{\lVert w - z + t (y - y') \rVert}{1 - t} \le \frac{\lVert w - z \rVert + t \lVert y - y' \rVert}{1 - t} < \frac{(1 - t) r/2 + (1 - t) r/2}{1 - t} = r . $$
所以$x' \in B(x, r) \subseteq C$，且$w \in [x', y'] \subseteq C$。因此$B(z, (1 - t) r/2) \subseteq C$。
:::

::: lean lem:cvxs-segment
:::

若$x, y \in \operatorname{int} C$，则该引理将整个线段$[x, y]$置于$\operatorname{int} C$内，因此其内部是凸的。若$x_k \to x$与$y_k \to y$满足$x_k, y_k \in C$，则$(1 - t) x_k + t y_k \in C$趋近于$(1 - t) x + t y$，因此其闭包是凸的。

::: check chk:cvxs-sets
1. 将$(2, 1)$表示为$(0, 0)$、$(4, 0)$和$(0, 4)$的凸组合。
2. 集合$\{ (x, y) : y \ge x^2 \}$是凸集吗？集合$\{ (x, y) : y \le x^2 \}$呢？
3. 设 $C = \{ x \in \mathbb{R}^2 : \lVert x \rVert \le 1 \}$ 和 $F(x) = (2x_1, x_2)$。描述 $F(C)$ 和 $F^{-1}(C)$，并验证二者均为凸集。
:::
