---
title: 光滑态射
---

## 标准形式

设$f = (f_1, \dots, f_r)$为$n$个变量的$r$个函数。在分析中，集合$f = c$是维数为$n - r$的流形，其中导数矩阵的秩为$r$。我们将这一点转化为一个定义。矩阵的秩为$r$，如果某个$r \times r$阶子式不为$0$。我们排列变量的顺序，使这个子式成为第一个子式。

::: definition def:smo-smooth (光滑态射)
一个代数$B$关于$A$是「标准光滑」的，当且仅当它同构于
$$ A[x_1, \dots, x_n]/(f_1, \dots, f_r) \quad\text{with}\quad 0 \le r \le n \quad\text{and}\quad \det\Bigl(\frac{\partial f_i}{\partial x_j}\Bigr)_{1 \le i, j \le r} \in B^\times . $$ {#eq:smo-standard}
若存在仿射开集$U = \operatorname{Spec} B \ni x$和$V = \operatorname{Spec} A$，满足$f(U) \subseteq V$，并且$B$在$A$上是标准光滑的，则态射$f : X \to S$在$x \in X$处是*光滑的*。数$n - r$是$f$在$x$处的**相对维数**。若它在每一点都光滑，则称它为**光滑态射**；若另外在每一点都有$n - r = d$，则称它为*相对维数为$d$的光滑态射*。
:::

::: lean def:smo-smooth
:::

使$f$光滑的点集是开集。下一个命题表明$n - r$不依赖于表示方式。[@grothendieck1967]中的定义不同：$f$是局部有限表示的，并且具有@sec:smo-lifting的提升性质。那里的一种等价形式是“平坦、局部有限表示，且几何正则纤维”。光滑态射是平坦的这一点是第11章中的@thm:flm-smooth，我们在此之前不使用它。

::: proposition prop:smo-locally-free (光滑态射的微分)
1. 设$B$在$A$上是标准光滑的，如@eq:smo-standard所述。则$\Omega_{B/A}$是自由的，其基为$dx_{r + 1}, \dots, dx_n$。因此，若$f : X \to S$在$x$处光滑，则$\Omega_{X/S}$在$x$附近是自由的，其秩为在$x$处的相对维数。
2. 设$f : X \to Y$是$S$上的光滑态射。则
$$ 0 \to f^\ast\Omega_{Y/S} \to \Omega_{X/S} \to \Omega_{X/Y} \to 0 $$ {#eq:smo-smooth-sequence}
是正合的，并且在小开集上分裂。
:::

::: proof
1. 由@prop:smo-jacobian可知，对于$i = 1, \dots, r$，关系式为$\sum_j (\partial f_i/\partial x_j)dx_j = 0$。该方程组的前$r$列构成一个可逆矩阵（A6，@prop:talg-det-unit）。因此我们可以解出$dx_1, \dots, dx_r$，其余的$dx_j$不再有关系的约束。对于每种表示，$\Omega_{X/S}$在$x$处的纤维维数都是$n - r$。
2. 这个问题是局部的。因此，由@def:smo-smooth可知，我们可以取$S = \operatorname{Spec} A$、$Y = \operatorname{Spec} B$和$X = \operatorname{Spec} C$，其中$C = B[x_1, \dots, x_n]/(f_1, \dots, f_r)$是$B$上的标准光滑结构。设$D : B \to M$为一个$A$-导数，作用到$C$-模上。对于$D(x_{r + 1}) = \dots = D(x_n) = 0$，元素$D(x_1), \dots, D(x_r)$必须满足
$$ f_i^D(x) + \sum_{j = 1}^{r} \frac{\partial f_i}{\partial x_j}\,D(x_j) = 0 \qquad (i = 1, \dots, r), $$
其中$f_i^D$是$f_i$应用$D$后的系数。该矩阵在$C$上可逆，因此存在解，并且$D$可以延拓到$C$。由@thm:smo-sequences可知，第一个映射是单射且分裂。
:::

::: lean prop:smo-locally-free
:::

在一点处有一个不为$0$的子式就够了，因为我们可以对它求逆。

::: lemma lem:smo-minor (一点处的一个子式) {lean="none: the proof is long and is left to a later pass"}
设$B = A[x_1, \dots, x_n]/(f_1, \dots, f_r)$和$x \in \operatorname{Spec} B$。假设矩阵$(\partial f_i/\partial x_j)$的某个$r \times r$阶余子式在$\kappa(x)$中不是$0$。则$\operatorname{Spec} B \to \operatorname{Spec} A$在$x$处是光滑的，相对维数为$n - r$。若$B$在$A$和$b \in B$上是标准光滑的，则$B_b$在$A$上是标准光滑的。
:::

::: proof
将变量排序，使得余子式为$h = \det(\partial f_i/\partial x_j)_{i, j \le r}$。对于任意$b \in B$，若其有提升$g \in A[x_1, \dots, x_n]$，则有
$$ B_b = A[y, x_1, \dots, x_n]/(gy - 1, f_1, \dots, f_r) . $$
该表示关于变量$y, x_1, \dots, x_r$的子式为$g \cdot h$，因为$y$不在$f_i$中出现。在第一个断言中取$b = h$。在第二个断言中，$h$在$B$中是单位。两种情形下，$gh$在$B_b$中都是单位，相对维数为$(n + 1) - (r + 1)$。
:::

## 例

$\mathbb{A}^n_S$和$\mathbb{P}^n_S$在$S$上是光滑的，相对维数为$n$，且$r = 0$。开浸入是相对维数为$0$的光滑态射。

::: example ex:smo-circles (圆)
设$q : \mathbb{A}^2_k \to \mathbb{A}^1_k$等于$(x, y) \mapsto x^2 + y^2$，且$k$的特征不等于$2$。以$c$为目标上的坐标，源空间为$\operatorname{Spec} k[c][x, y]/(x^2 + y^2 - c)$。导数为$2x$和$2y$。因此，除原点（@fig:smo-standard）外，$q$在每一点都是相对维数为$1$的光滑态射。在原点处，$\Omega_{\mathbb{A}^2/\mathbb{A}^1}$的纤维维数为$2$，附近则为$1$。因此该层在原点附近不是自由的，$q$在那里不光滑。在特征$2$下，该层是秩为$2$的自由层，但$q$的纤维是曲线。由@thm:smo-regular可知，$q$处处不光滑。
:::

::: figure fig:smo-standard {fig=g13-smo-standard width=0.65}
$(x, y) \mapsto x^2 + y^2$的某些纤维的实点。除原点外，每一点处的导数向量$(2x, 2y)$的秩都是$1$。纤维在该点光滑，其切空间与该向量正交。向量按实际长度的四分之一绘制。
:::

::: example ex:smo-good-reduction ($\mathbb{Z}[1/2]$上的一条曲线)
设$B = \mathbb{Z}[x, y]/(y^2 - x^3 + x)$，$X = \operatorname{Spec} B$。@ex:smo-tangent-line的计算在每个剩余域上都成立。两个导数$2y$和$1 - 3x^2$在$X$上的公共零点只出现在特征为$2$的点处。因此由@lem:smo-minor，$X$在$\mathbb{Z}[1/2]$上是相对维数为$1$的光滑态射。$2$处的纤维是$\mathbb{F}_2$上的曲线$y^2 = x^3 - x$。它的导数是$0$和$(1 + x)^2$。因此，除$z = (2, x - 1, y)$外，$X \to \operatorname{Spec}\mathbb{Z}$在每一点都光滑。在$z$处，$\Omega_{X/\mathbb{Z}}$的纤维维数为$2$。若$X$在$z$处光滑，则它在$z$附近的相对维数应为$2$。但其他点处的相对维数是$1$，而$z$的每个邻域都包含其中一些点。
:::

## 基变换与复合

::: proposition prop:smo-permanence (基变换与复合)
1. 若$X \to S$是相对维数为$d$的光滑态射，且$S' \to S$是任意态射，则$X \times_S S' \to S'$是相对维数为$d$的光滑态射。特别地，纤维$X_s$在域$\kappa(s)$上是光滑的。
2. 若$f : X \to Y$在$x$处光滑，且$g : Y \to S$在$f(x)$处光滑，则$g \circ f$在$x$处光滑。相对维度相加。
:::

::: lean prop:smo-permanence
:::

第1部分的证明很简短：@eq:smo-standard是$B$在$A$上的一个表示，也是$B \otimes_A A'$在$A'$上的一个表示，环同态将单位映射为单位。第2部分的证明是@exr:smo-composition。

纤维光滑还不足以保证态射光滑。原点在$\mathbb{A}^1_k$中的闭浸入的纤维是$\operatorname{Spec} k$和$\varnothing$，二者都是光滑的。但这个态射并不光滑。否则，由@thm:smo-lifting可知，$\operatorname{Spec} k$的恒等态射会提升为直线上的一个态射$\operatorname{Spec} k[t]/(t^2) \to \operatorname{Spec} k$。于是$t = 0$在$k[t]/(t^2)$中成立，这是错的。缺少的性质是平坦性（第11章）。

::: check chk:smo-smooth
1. 对哪些环$A$，$\operatorname{Spec} A[x]/(x^2 - 2)$在$\operatorname{Spec} A$上是光滑的？检验$A = \mathbb{Z}$、$\mathbb{Z}[1/2]$和$\mathbb{F}_2$。
2. 证明$\mathbb{G}_{m, S}$在$S$上是光滑的。你使用哪种表示形式？
3. 节点$xy = 0$到$x$轴的投影在哪里光滑？利用$\Omega$的纤维维数。
4. 设$X \to S$是相对维数为$d$的光滑态射，$S' \to S$是一个态射。$X \times_S S'$可以是空集吗？若是，它的相对维数是多少？
:::
