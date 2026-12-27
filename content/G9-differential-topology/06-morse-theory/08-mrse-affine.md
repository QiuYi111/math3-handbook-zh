---
title: 仿射簇
---

一个复仿射簇的复维数为$n$，其实维数为$2n$。它的同调在这一数值的一半处终止。原因在于关于平方距离的线性代数中的一条性质。

## 由多项式定义的子流形

设$V \subseteq \mathbb{C}^N$是有限多个复系数多项式$g_1, \dots, g_r$的公共零点集。如果每个$z \in V$都具有如下性质，我们称$V$是一个 *维数为$n$的非奇异仿射簇*：其中有$N - n$个多项式，它们在$z$处的导数在$\mathbb{C}$上线性无关，并且在$z$附近，集合$V$是这些多项式的零点集。

由@thm:sie-regular-level-set，$V$是$\mathbb{C}^N = \mathbb{R}^{2N}$的子流形，实维数为$2n$，并且它是闭子集。多项式在$z$处的导数是复线性映射。所以每个切空间$T_zV$是$N - n$个这样的映射的公共核，是$\mathbb{C}^N$的复维数为$n$的复子空间。最简单的情形是单个多项式$g$，它在$V$的任何点处导数都不为零。此时$n = N - 1$，而$V$是 *非奇异仿射超曲面*。

对于$p \in \mathbb{C}^N$设$L_p(z) = |z - p|^2$。由@cor:mrse-proper可知$L_p$是$V$上的一个恰当的莫尔斯函数，对几乎所有的$p$成立。

## 索引最多是维度的一半

::: proposition prop:mrse-half-index (平方距离的指数) {lean="none: Mathlib has no Morse functions"}
设$V$为一维数为$n$的非奇异仿射簇。则$L_p$在$V$上的每个非退化临界点的索引为$\lambda \leq n$。
:::

::: proof
设$z_0$为临界点。作平移和$\mathbb{C}^N$上的酉变换后，距离保持不变，复子空间也保持不变。于是设$z_0 = \mathbf{0}$且$T_{z_0}V = \mathbb{C}^n \times \{ \mathbf{0} \}$。由隐函数定理，$V$在$\mathbf{0}$附近是光滑映射$g$的图像$\{ (w, g(w)) \}$；该映射把$\mathbf{0}$在$\mathbb{C}^n$中的邻域映到$\mathbb{C}^{N-n}$，且满足$g(\mathbf{0}) = \mathbf{0}$和$dg_{\mathbf{0}} = 0$。

$V$的切空间是复的，因此$dg_w$对每个$w$都是复线性的。故二阶导数$B(v, v') = D^2g_{\mathbf{0}}(v, v')$在$v'$上是复线性的。它具有对称性，因此也在$v$上是复线性的。
$$ B(iv, iv) = -B(v, v) . $$ {#eq:mrse-minus}
$L_p$在$\mathbf{0}$点沿$v \in \mathbb{C}^n$方向的导数是$-2\operatorname{Re}\langle v, p \rangle$，且等于$0$。因此$p = (\mathbf{0}, p'')$，并在图像上
$$ L_p = |w|^2 + |p''|^2 - 2\operatorname{Re}\langle g(w), p'' \rangle + |g(w)|^2 . $$
最后一项在四阶上消失。因此$L_p$在$V$上的海森矩阵是
$$ H(v, v) = 2|v|^2 - 2 \operatorname{Re}\langle B(v, v), p'' \rangle , \qquad H(v, v) + H(iv, iv) = 4|v|^2 . $$ {#eq:mrse-half}
设$E \subseteq \mathbb{C}^n$为一个实子空间，且在该子空间上$H$为负定。若$v \in E$和$iv \in E$，则@eq:mrse-half中的和至多为$0$，因此$v = \mathbf{0}$。故$E \cap iE = \{ \mathbf{0} \}$。所以$2\dim_{\mathbb{R}} E \leq 2n$。
:::

所以，若$V$在$p$方向上强烈弯曲使得距离变小，则存在一个相反的方向，即$V$在$p$方向上远离弯曲。对于$n = 1$，这在曲面中是已知的：复曲线在$\mathbb{C}^2$中构成最小曲面，且对每一个法向量，其两个主曲率互为相反数。@fig:mrse-affine展示了一条具有极小点和鞍点的曲线。

::: figure fig:mrse-affine {fig=g9-mrse-affine width=0.95}
曲线$z_1z_2 = 1$在$\mathbb{C}^2$中与$z_1 = e^{s + i\theta}$相关，是一个坐标为$\theta$和$s$的圆柱面。（a）函数$L_p$在$p = (0.8, 0.3)$上的等高线，包含一个极小值点和一个鞍点。侧边$\theta = -\pi$和$\theta = \pi$属于同一部分。（b）函数$L_p$沿两条线$\theta = 0$和$\theta = \pi$的取值。
:::

## 有限个临界点

对于$n \geq 1$，变种$V$不是紧致的，因此其上的梅尔函数可能有无穷多个临界点。但在这里这种情况不会发生，因为所有方程都是多项式。

::: lemma lem:mrse-finite (多项式的非退化零点) {lean="none: Mathlib has no bound for the number of nondegenerate zeros of a square system of polynomials"}
设$F \colon \mathbb{R}^m \to \mathbb{R}^m$是一个各分量均为多项式的映射。则仅有有限个点$x$满足$F(x) = \mathbf{0}$，在此处$dF_x$是可逆的。
:::

::: proof
*每个坐标对应一个关系。* 固定$i$，令$e \geq 1$大于$F_1, \dots, F_m$的次数。关于$m + 1$个变量$s_1, \dots, s_m, T$、次数不超过$d$的单项式共有$\binom{d+m+1}{m+1}$个。将$s = F(x)$和$T = x_i$代入这些单项式，得到关于$x_1, \dots, x_m$、次数不超过$de$的多项式。它们构成一个$\binom{de+m}{m}$维空间。当$d$很大时，第一个数更大，因为它按$d^{m+1}$的量级增长，而第二个按$d^m$的量级增长。因此存在多项式$P_i(s, T) \neq 0$，使对所有的$x$都有$P_i(F(x), x_i) = 0$。令$k_i$为它关于$T$的次数，令$a_i(s) \neq 0$为$T^{k_i}$的系数。

*计数*。对于$s \in \mathbb{R}^m$，当$a_i(s) \neq 0$对所有$i$成立时，且对每个解$x$ of $F(x) = s$，坐标$x_i$是$P_i(s, T)$的至多$k_i$个零点之一。这适用于每一个$i$。因此，解的个数至多为$C = k_1 \cdots k_m$。

假设$F$有$C + 1$个零点，且导数可逆。根据反函数定理，这些零点具有互不相交的邻域，且$F$将这些邻域映射到$\mathbf{0}$的邻域上。因此，对于每个接近$\mathbf{0}$的$s$，方程$F(x) = s$至少有$C + 1$个解。但存在一个接近$\mathbf{0}$的$s$，使得$a_1(s) \cdots a_m(s) \neq 0$成立，因为非零多项式不会在开集上恒为零。这导致矛盾。
:::

::: proposition prop:mrse-finite (有限个临界点) {lean="none: Mathlib has no Morse functions"}
若$L_p$是非奇点仿射变种$V$上的莫塞函数，则其仅有有限个临界点。
:::

::: proof
选择定义$V$的$N - n$个多项式的方式是有限的。因此，只需证明在关键点$z$处的命题成立，其中固定一种选择，比如$g_1, \dots, g_m$带有$m = N - n$，它在$z$附近描述了$V$。对于一个多项式$g$，令$\overline{\nabla g}$为共轭导数的向量$\overline{\partial g/\partial z_k}$。所以$dg_z(v) = \langle v, \overline{\nabla g}(z) \rangle$，其中内积为$\langle v, u \rangle = \sum v_k \bar{u}_k$。考虑如下方程
$$ z - p - \sum_{j=1}^{m} \mu_j \overline{\nabla g_j}(z) = \mathbf{0} , \qquad g_1(z) = \dots = g_m(z) = 0 $$ {#eq:mrse-lagrange}
对于$z \in \mathbb{C}^N$和$\mu \in \mathbb{C}^m$。实部与虚部是$2N + 2m$个关于$2N + 2m$个实变量的多项式。

点$z \in V$是临界点当且仅当$z - p$与$T_zV$正交，这意味着$z - p$是向量$\overline{\nabla g_j}(z)$的线性组合。因此，$z$恰好属于一个解$(z, \mu)$ of @eq:mrse-lagrange。我们证明在此处系统的导数是可逆的。然后@lem:mrse-finite完成证明。

设$(v, \nu)$在导数的核中。最后的方程给出$dg_j(v) = 0$，因此得到$v \in T_zV$。取向量$u \in T_zV$与第一个方程的内积的实部。含有$\nu_j$的项消失，因为$dg_j(u) = 0$，于是得到
$$ \operatorname{Re}\Bigl( \langle u, v \rangle - \sum_j \bar{\mu}_j \, D^2g_j(u, v) \Bigr) = 0 \qquad \text{for all } u \in T_zV . $$
左边是$L_p$在$V$上的Hessian的一半。为了看到这一点，设$\gamma$是$V$中的一条曲线，满足$\gamma(0) = z$和$\gamma'(0) = v$。则$(L_p \circ \gamma)''(0) = 2|v|^2 + 2\operatorname{Re}\langle \gamma''(0), z - p \rangle$。其中$\langle \gamma''(0), z - p \rangle = \sum_j \bar\mu_j \, dg_j(\gamma''(0))$，且$dg_j(\gamma''(0)) = -D^2g_j(v, v)$，因为$g_j \circ \gamma = 0$。Hessian是非退化的，所以$v = \mathbf{0}$。于是$\sum \nu_j \overline{\nabla g_j}(z) = \mathbf{0}$，且$\nu = \mathbf{0}$，因为导数是独立的。
:::

## 定理

::: theorem thm:mrse-affine-varieties (安德雷奥蒂-弗兰克尔定理) {lean="none: Mathlib has no Morse functions"}
设$V \subseteq \mathbb{C}^N$为一个非奇异的复维数为$n$的仿射簇。则$V$同伦等价于一个维数不超过$n$的有限CW复流形。特别地，$H_k(V; \mathbb{Z}) = 0$对$k > n$成立，且$H_n(V; \mathbb{Z})$是有限秩的自由阿贝尔群。
:::

这是**安德里奥蒂-弗兰克尔定理**。

::: proof
选择$p$使得$L_p$在$V$上是一个恰当的莫尔斯函数。由@prop:mrse-finite知其临界点有限个，由@prop:mrse-half-index知其索引最多为$n$。因此@thm:mrse-cw给出复形$K$。该复形的细胞链群在$n$以上消失，而$H_n(K)$是$\partial_n$在有限秩自由阿贝尔群中的核。
:::

设$W$是$\mathbb{C}P^N$中的一个非空闭复子流形，由齐次多项式给出，设$n$为其复维数。它具有定向性，因此其上同调在最高维$2n$处不为$0$。但$W$在超平面$P$外的部分是一个仿射簇。该定理将$W$与$W \cap P$进行比较，这就是Lefschetz的超平面截面定理（@exr:mrse-lefschetz）。

::: example ex:mrse-cubic (一条三次曲线)
设$V$为曲线$w^2 = z^3 - z$在$\mathbb{C}^2$中的部分。函数$g = w^2 - z^3 + z$的导数是$(1 - 3z^2, 2w)$。它仅在$w = 0$和$z^2 = \frac13$处为零，而这些点不在$V$上。因此，$V$是$\mathbb{R}^4$中的一个曲面，具有$n = 1$。

由@thm:mrse-affine-varieties可知，$V$同伦等价于一个图。要确定是哪一个图，使用坐标$z$。在每一个$z$上，有两个$V$的点，除了在$0$和$\pm 1$上，只有一个点。平面收缩到线段$[-1, 1]$上，而$V$上的点可以跟随这一运动。$V$在该线段上的部分有$3$个顶点和$4$条边：两个圆在$0$上方的点处相交。因此，$\chi(V) = -1$、$b_0 = 1$和$b_1 = 2$。

$L_p$的临界点个数取决于$p$。牛顿法用于求解@eq:mrse-lagrange时，可找到一个索引为$0$的点和两个索引为$1$的点，适用于$p = (0.2 + 0.1i, 0.3 + 0.4i)$。对于$p = (0.3 + 0.2i, 0.4 + 0.1i)$，它找到两个索引为$0$的点和三个索引为$1$的点。在两种情况下$c_0 - c_1 = -1$，符合@eq:mrse-euler的要求。第一个函数是完美的，第二个则不是。
:::

::: pitfall pit:mrse-closed (开集)
该定理需要一个由多项式给出的闭子集$\mathbb{C}^N$。开集$\mathbb{C}^2 \setminus \{ \mathbf{0} \}$是一个复流形，维度为$2$，具有$H_3 \cong \mathbb{Z}$。因此它不与光滑仿射簇同构。到某点的距离平方在其上不是良定义的。
:::

::: check chk:mrse-affine
1. 双曲面 $V = \{ z_1^2 + z_2^2 + z_3^2 = 1 \} \subset \mathbb{C}^3$ 同伦等价于 $S^2$。对照 @thm:mrse-affine-varieties 检查此结论。$|z|^2$ 在 $V$ 上有哪些临界点？
2. 为何没有正维的闭流形是光滑仿射簇？
3. 兰兰的@prop:mrse-half-index的证明为何需要$dg_w$对所有$w$都是复线性的，而不仅仅对$w = \mathbf{0}$成立？
:::
