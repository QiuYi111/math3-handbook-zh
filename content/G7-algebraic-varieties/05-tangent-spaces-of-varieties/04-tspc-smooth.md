---
title: 光滑点
---

## 定义

由@eq:tspc-dim-bound可知，点$p$处的切空间维数至少等于$X$在点$p$处的维数。满足等式的点称为好点。

::: definition def:tspc-smooth (光滑点)
设$X$为一个拟射影簇。点$p \in X$是簇$X$的**光滑点**，当且仅当$\dim T_pX = \dim_p X$。否则$p$是*奇点*。所有奇点组成的集合称为**奇点集**$\operatorname{Sing} X$。若该集合为空，则$X$是一个**光滑簇**。
:::

::: lean def:tspc-smooth
:::

这里$\dim_p X$是经过$p$的不可约分支中的最大维数。对一个平面和一条不与它相交的直线，直线上的点是光滑点，因为在那里$\dim_p X = 1$。

由@thm:tspc-cotangent可知，点$p$是光滑点，当且仅当$\operatorname{edim} \mathcal{O}_{X,p} = \dim \mathcal{O}_{X,p}$。这说明$\mathcal{O}_{X,p}$是正则局部环（A7，@def:rlr-regular-local）。对于$X \subseteq \mathbb{A}^n$及其生成元$f_1, \dots, f_m$（生成$I(X)$），@eq:tspc-kernel再次给出雅可比判别法：
$$ p \text{ is smooth} \iff \operatorname{rank} J(p) = n - \dim_p X . $$ {#eq:tspc-smooth-rank}

秩总是不超过$n - \dim_p X$。因此，要判断是否光滑，只需找出$n - \dim_p X$个$I(X)$中的多项式，使它们在点$p$处的线性部分线性无关。这些多项式不必生成$I(X)$。

::: example ex:tspc-threefold (一个奇点)
设 $X = V(f) \subseteq \mathbb{A}^4$ 与 $f = xy - z^2 - w^3$。作为关于 $x$ 的多项式，$f$ 的次数为 $1$，其系数 $y$ 和 $-z^2 - w^3$ 互素。因此 $f$ 不可约，$I(X) = (f)$，且 $\dim X = 3$。偏导数为
$$ \frac{\partial f}{\partial x} = y , \quad \frac{\partial f}{\partial y} = x , \quad \frac{\partial f}{\partial z} = -2z , \quad \frac{\partial f}{\partial w} = -3w^2 . $$
奇点满足$x = y = 0$。若$\operatorname{char} k \ne 2, 3$，我们也得到$z = w = 0$。特征是$2$时，三阶导数是$0$。我们得到$w = 0$，再由方程$f = 0$得到$z^2 = 0$。特征是$3$时，四阶导数是$0$。我们得到$z = 0$，再由$f = 0$得到$w^3 = 0$。所以在任何特征下，原点都是唯一奇点。
:::

后两种情况显示了一个规则：奇点必须满足方程本身，而不仅满足导数。

曲面可以有奇点曲线（@fig:tspc-singular）。

::: figure fig:tspc-singular {fig=g7-tspc-singular width=0.95}
三个曲面及其奇点集：锥面$xz = y^2$的顶点，两个平面$xy = 0$的公共直线，伞面$x^2 = y^2z$的直线$x = y = 0$。在实像中，最后一条直线的$z < 0$部分是薄薄的一根柄，伸在伞面之外。
:::

在两条不可约分支相交的点上，方向太多了。这是一个定理（@fig:tspc-singular，中）。

::: proposition prop:tspc-one-component (一个组成部分) {lean="none: Mathlib has no regular local rings of varieties at points and no components through a point, so this statement is not there"}
$X$上的光滑点仅位于$X$的一个分支上。
:::

::: proof
若点$p$是光滑点，则$\mathcal{O}_{X,p}$是正则局部环，因而是整环（A7，@thm:rlr-domain）。于是它只有一个极小素理想，即$0$。$\mathcal{O}_{X,p}$的极小素理想对应于经过$p$的$X$的不可约分支。
:::

逆命题不成立。尖点$y^2 = x^3$是不可约的，其原点是奇点。

## 大多数点都是光滑的

::: theorem thm:tspc-smooth-dense (光滑点是稠密的) {lean="none: Mathlib has no Jacobian criterion over a variety, so the openness and density of the smooth points have no statement there"}
设$X$为一个非空的拟射影簇。$X$的光滑点集合在$X$中是开且稠密的。特别地，$\operatorname{Sing} X$是一个闭集。
:::

::: proof
不可约$X$：闭的。设$r = \dim X$。则$\dim_p X = r$对每一个$p$成立。用有限多个仿射开集覆盖$X$。在每个开集中，嵌入到某个$\mathbb{A}^n$中，一个点是奇点当且仅当$\operatorname{rank} J(p) \le n - r - 1$。这由$J$的大小为$n - r$的子式给出，因此是一个闭条件。

*不可约$X$：并非所有点。* 由@thm:vdim-hypersurface-model，$X$与不可约超曲面$Y = V(G) \subseteq \mathbb{A}^{r + 1}$双有理。因此存在同构的非空开集$U \subseteq X$和$U' \subseteq Y$（@cor:mrat-birational）。光滑性只取决于局部环，而$Y$的非空开子集两两相交。因此只需在$Y$上找到一个光滑点，因为$Y$的光滑点构成开集。

假设$Y$的所有点都是奇点。那么每个$\partial G/\partial x_i$在$Y$上恒为零，因此是$G$的倍数。它的次数小于$G$，所以对所有$i$都有$\partial G/\partial x_i = 0$。在特征$0$时，这使得$G$为常数。在特征$p$时，这意味着$G$中只出现变量的$p$次幂。系数也是$p$次幂，因为$k$是代数闭域。所以$G$是某个多项式的$p$次幂。两者都与$G$不可约矛盾。

*一般情形$X$。* 设各分量为$X_1, \dots, X_l$。若$p$只位于其中一个分量上，比如$X_i$，则$X$与$X_i$在$p$附近一致，因此$p$在$X$上光滑当且仅当它在$X_i$上光滑。若$p$位于两个分量上，由@prop:tspc-one-component可知它是奇点。因此
$$ \operatorname{Sing} X = \bigcup_i \operatorname{Sing} X_i \ \cup \ \bigcup_{i < j} (X_i \cap X_j) . $$ {#eq:tspc-sing-union}
这是有限个闭集的并，且其中不含$X_i$：当$j \ne i$时，闭集$\operatorname{Sing} X_i$和$X_i \cap X_j$都是不可约集$X_i$的真子集。因此$X$的光滑点与每个$X_i$的交集是$X_i$中的非空开集，它在$X_i$中稠密。
:::

有时一个光滑点足以推出所有点都光滑。在由多项式定义的群中，乘法可把每个点移到另一个点，因此所有点都光滑（@exr:tspc-group）。所以$\mathrm{SL}_n(k)$是维数为$n^2 - 1$的光滑簇。

::: pitfall pit:tspc-real-picture (图看起来光滑，不等于有证明。)
在$\mathbb{R}$上，曲线$y^3 = x^4$是函数$y = x^{4/3}$的图像，该函数具有连续的导数。图中显示原点处没有尖点。但$y^3 - x^4$的偏导数在原点处为零，因此原点是奇点。在$\mathbb{C}$上，每个小的$x \ne 0$内有三个小的$y$值。实际图像中只显示其中一个。
:::

::: check chk:tspc-smooth
1. 在每种特征下，求$\mathbb{A}^2$中$y^2 = x^3 + x$的奇点。
2. 设$X \subseteq \mathbb{A}^4$是平面$x = y = 0$与平面$z = w = 0$的并。求$\operatorname{Sing} X$，以及其中每点处切空间的维数。
3. 设$X$和$Y$为非空簇。证明：$(p, q)$是$X \times Y$的光滑点，当且仅当$p$和$q$都是光滑点。
:::
