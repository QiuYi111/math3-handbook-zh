---
title: 射影切空间与贝尔蒂尼定理
---

## 射影空间中的切空间

设$X \subseteq \mathbb{P}^n$为一个射影簇，$p = [a]$是$X$上的一个点，且满足$a \in k^{n + 1}$。我们可以转到一个标准仿射片$U_i \cong \mathbb{A}^n$，我们也将其称为一个*坐标图*。但齐次坐标给出的公式不依赖于坐标图。

::: definition def:tspc-projective (射影切空间)
$X$ 在 $p = [a]$ 处的**射影切空间**是线性子空间
$$ \mathbb{T}_pX = \Big\{ [v] \in \mathbb{P}^n : \sum_{j = 0}^n \frac{\partial F}{\partial x_j}(a) \, v_j = 0 \text{ for all forms } F \in I(X) \Big\} . $$
:::

::: lean def:tspc-projective
:::

$p$ 的另一个向量表示 $a$ 会使每个方程乘以一个常数。和之前一样，能生成 $I(X)$ 的形就足够了。由欧拉恒等式，点 $p$ 位于 $\mathbb{T}_pX$ 中：次数为 $d$ 的形 $F$ 满足
$$ \sum_{j = 0}^n x_j \frac{\partial F}{\partial x_j} = d \cdot F . $$ {#eq:tspc-euler}
对单项式，左边数的是它的变量个数，共有 $d$ 个。

::: lemma lem:tspc-chart (在坐标图中的切空间) {lean="none: Mathlib has no projective closure of an affine subspace, so the comparison of the projective and affine tangent spaces has no statement there"}
设 $p \in X \cap U_0$。则 $\mathbb{T}_pX$ 是仿射空间 $p + T_p(X \cap U_0)$ 在 $U_0 = \mathbb{A}^n$ 中的射影闭包。特别地，$\dim \mathbb{T}_pX = \dim T_pX$。
:::

::: proof
设 $a = (1, a_1, \dots, a_n)$。 $X \cap U_0$ 的理想由多项式 $f(x_1, \dots, x_n) = F(1, x_1, \dots, x_n)$ 组成，其中 $F \in I(X)$。确实，这样的 $f$ 在 $X \cap U_0$ 上为零。反之，若 $f$ 在那里为零，则 $x_0f^{\mathrm{h}}$ 在 $X$ 上为零。对 $j \ge 1$，我们有 $\partial f/\partial x_j(a_1, \dots, a_n) = \partial F/\partial x_j(a)$。由 @eq:tspc-euler 和 $F(a) = 0$，得到 $\partial F/\partial x_0(a) = -\sum_{j \ge 1} a_j \, \partial F/\partial x_j(a)$。所以 $F$ 在 @def:tspc-projective 中的方程是
$$ \sum_{j = 1}^n \frac{\partial f}{\partial x_j}(a_1, \dots, a_n) \, (v_j - a_jv_0) = 0 . $$
对 $v_0 = 1$，这些是 $p + T_p(X \cap U_0)$ 的方程。这些方程定义了 $\mathbb{P}^n$ 中包含 $p \in U_0$ 的线性子空间，所以它是其在 $U_0$ 中那部分的闭包。
:::

所以 $X$ 在 $p$ 处光滑，当且仅当 $\dim \mathbb{T}_pX = \dim_p X$，我们可以用齐次坐标来检验。对一个方程，这给出以下结论。称 $x_0, \dots, x_n$ 中次数为 $d \ge 1$ 的形 $F$ 为 *光滑形*，如果 $F$ 及其所有偏导数在 $\mathbb{P}^n$ 中没有公共零点。否则，称它为 *奇异形*。

::: proposition prop:tspc-smooth-form (光滑形) {lean="none: Mathlib has no Jacobian criterion for hypersurfaces and no smooth hypersurfaces in P^n, so this criterion has no statement there"}
设 $n \ge 1$，并设 $F$ 是次数为 $d \ge 1$ 的形。则 $F$ 是光滑形，当且仅当 $F$ 没有重因式且超曲面 $V(F)$ 是光滑代数簇。对光滑形，$I(V(F)) = (F)$，且 $V(F)$ 具有纯维数 $n - 1$。
:::

::: proof
若 $F = G^2H$ 且 $\deg G \ge 1$，那么 $F$ 和它的各个偏导数都在 $V(G)$ 上为零，而这个集合非空。因此，光滑的齐次多项式没有重因子。反过来，设 $F$ 没有重因子。此时 $V(F)$ 非空，且每个不可约分支的维数都是 $n - 1$（@thm:vdim-hypersurface）。根据 @thm:pvar-nullstellensatz，理想 $I(V(F))$ 是 $(F)$ 的根理想。由 $k[x_0, \dots, x_n]$ 中的唯一分解性，它就是 $(F)$。因此 $\mathbb{T}_pV(F)$ 由一个方程给出。它的维数等于 $n - 1$，当且仅当至少有一个偏导数 $\partial F/\partial x_j$ 在 $p$ 处的值不为 $0$。
:::

::: example ex:tspc-fermat (费马三次曲面)
设 $F = x^3 + y^3 + z^3 + w^3$。偏导数为 $3x^2, 3y^2, 3z^2, 3w^2$。若 $\operatorname{char} k \ne 3$，它们在 $\mathbb{P}^3$ 中没有公共零点。所以 $F$ 是光滑形，$V(F)$ 是光滑曲面。若 $\operatorname{char} k = 3$，则 $F = (x + y + z + w)^3$。该形在 $V(F)$ 的每一点处都是奇异的。此时集合 $V(F)$ 是一个平面。所以费马三次曲面光滑，当且仅当特征不是 $3$。
:::

若 $d$ 在 $k$ 中不为 $0$，则偏导数的公共零点也是 $F$ 的零点（@exr:tspc-euler）。否则这可能不成立。

::: pitfall pit:tspc-euler (特征 p 下的欧拉恒等式)
设 $\operatorname{char} k = 2$，且 $F = x^2 + yz$ 在 $\mathbb{P}^2$ 中。偏导数为 $0$、$z$ 和 $y$。它们有公共零点 $[1 : 0 : 0]$。但 $F = 1$ 在此处成立，所以该点不在二次曲线上，且 $F$ 是光滑形。若特征整除次数，务必也检验 $F = 0$。
:::

## 一般超平面截面

一个一般平面与 $\mathbb{P}^3$ 中的光滑二次曲面相交，截得光滑二次曲线。只有切平面是例外：它们把它截成两条直线（@fig:tspc-bertini）。这些例外平面构成维数为 $2$ 的族，每个点对应一个，而所有平面构成的族维数为 $3$。

$\mathbb{P}^n$ 中的超平面 $c_0x_0 + \dots + c_nx_n = 0$ 是 *对偶射影空间* $\check{\mathbb{P}}^n$ 中的点 $[c_0 : \dots : c_n]$，也就是 $\mathbb{P}^n$ 的另一个副本。我们说一个 *一般* 超平面具有某性质，是指 $\check{\mathbb{P}}^n$ 中存在一个非空开子集，其中每个超平面都具有该性质。

::: figure fig:tspc-bertini {fig=g7-tspc-bertini width=0.95}
二次曲面 $x^2 + y^2 - z^2 = 1$ 的平面截面。左：一个一般平面把它截成光滑二次曲线。右：在 $p$ 处的切平面把它截成两条相交于 $p$ 的直线。
:::

::: theorem thm:tspc-bertini (贝尔蒂尼定理) {lean="none: Mathlib has no theorem on the dimension of fibres and no incidence varieties of hyperplanes, which Bertini's theorem needs"}
设$X \subseteq \mathbb{P}^n$为一个维数为$r \ge 1$的光滑不可约射影簇。存在一个非空开集$U \subseteq \check{\mathbb{P}}^n$，使得对每一个超平面$H \in U$，簇$X \cap H$均非空且光滑，且纯维数为$r - 1$。
:::

**贝尔蒂尼定理**在任意特征下成立。证明计算由点和坏超平面组成的对。

::: proof
设 $Z = \{ (p, H) \in X \times \check{\mathbb{P}}^n : \mathbb{T}_pX \subseteq H \}$。

*集合 $Z$ 是闭集。* 设 $F_1, \dots, F_m$ 是生成 $I(X)$ 的形，$J(a)$ 是它们在 $p = [a]$ 处的偏导数矩阵。其秩为 $n - r$，因为 $X$ 是光滑的。系数向量为 $c$ 的超平面包含 $\mathbb{T}_pX$，当且仅当 $c$ 是 $J(a)$ 各行的线性组合。这说明，在 $J(a)$ 中加上一行 $c$ 后，所得矩阵的秩至多为 $n - r$。所以所有大小为 $n - r + 1$ 的子式都为零，而这些子式是关于 $a$ 和 $c$ 的齐次多项式。由 @prop:mrat-product，它们定义了 $X \times \check{\mathbb{P}}^n$ 中的一个闭子集。

*其维数。* $Z \to X$ 在 $p$ 处的纤维由 $J(a)$ 的行空间中所有 $c \ne 0$ 组成。它是维数为 $n - r - 1$ 的线性空间。若 $r = n$，则它是空的。设 $Z'$ 是 $Z$ 的一个分支。由 @thm:vdim-fibres，对从 $Z'$ 到其在 $X$ 中的像的闭包的映射，有 $\dim Z' \le r + (n - r - 1) = n - 1$。所以 $\dim Z \le n - 1$。

*坏超平面。* $Z$ 在 $\check{\mathbb{P}}^n$ 中的像是闭集（@cor:mrat-image），其维数至多为 $n - 1$。所以它的补集 $U$ 是开集且非空。

*好的超平面。* 设 $H \in U$。则 $X \not\subseteq H$，否则对每一个 $p \in X$都有 $\mathbb{T}_pX \subseteq H$。由 @thm:vdim-hypersurface知，$X \cap H$非空且具有纯维数 $r - 1$。设 $p \in X \cap H$。空间 $\mathbb{T}_pX$不包含于 $H = \mathbb{T}_pH$。在局部坐标下，这意味着 $T_pX$不包含于 $T_p\mathbb{P}^n$的超平面 $T_pH$中。因此它们的和为 $T_p\mathbb{P}^n$，且 $X$与 $H$在 $p$处相交于横截方式。由 @prop:tspc-transversal知，$p$是 $X \cap H$的一个光滑点。
:::

若$X$是一个点，一般超平面不会与之相交，因此我们假设$r \ge 1$。若$X$位于超平面$H_0$内，则$H_0$是其中一个坏超平面。该定理并未说明$X \cap H$是不可约的。一条一般直线与光滑圆锥相交于两个点，这两个点构成一个光滑变种，其维数为$0$。对于$r \ge 2$，其截面再次是不可约的[@hartshorne1977]，但我们并不使用这一性质。

在@prop:mrat-veronese下的$X$上的次数为$d$的形式是线性形式。因此，该定理也适用于一般次数为$d$的超曲面的截面。

## 一般超曲面

次数为$d$的$x_0, \dots, x_n$的形式，除常数因子外，构成一个射影空间$\mathbb{P}^N$中的点，共有$N = \binom{n + d}{d} - 1$个。其中有多少个是奇点？

::: proposition prop:tspc-general-hypersurface (光滑微分形式是普遍的) {lean="none: Mathlib has no discriminant of forms of degree d and no incidence variety of singular forms, so this statement is not there"}
设$n \ge 1$和$d \ge 1$。光滑形式是$\mathbb{P}^N$的一个非空开子集。若$d \ge 2$，奇异形式是维数为$N - 1$的不可约闭子集，且是系数中一个多项式的零点。
:::

::: proof
对于$d = 1$所有形式都是光滑的。设$d \ge 2$，令$\Sigma \subseteq \mathbb{P}^n \times \mathbb{P}^N$为满足$F$及其所有导数在$p$处消失的数对$(p, F)$的集合。该集合是闭合的。考虑过$p = [1 : 0 : \dots : 0]$的纤维。在$p$处的值是$F$中$x_0^d$项的系数，而在$i \ge 1$处，$\partial F/\partial x_i$的值是$x_0^{d - 1}x_i$项的系数。$\partial F/\partial x_0$的值是$d$乘以第一个数。因此，纤维由$n + 1$个系数的消失给出。它是一个维度为$N - n - 1 \ge 0$的线性空间，在任意特征下皆成立。坐标的一个线性变换可将每个点映射到另一个点，并保持该条件不变。因此，所有纤维都是不可约且具有此维度的。由@thm:vdim-irreducible可知，$\Sigma$是不可约的，且$\dim \Sigma = n + N - n - 1 = N - 1$。

奇形集合$D \subseteq \mathbb{P}^N$是$\Sigma$的像。因此它是闭合且不可约的，且$\dim D \le N - 1$。故对每一个$n \ge 1$和$d \ge 1$都存在光滑形式。

*$D$的维数。* 我们寻找一个恰好有一个奇点的形式。设$G$是变量$x_1, \dots, x_n$中次数为$d$的光滑形式，并将$F = G$视为$x_0, \dots, x_n$中的一个形式。对于$n = 1$，我们取$G = x_1^d$。若$F$在$[v_0 : v_1 : \dots : v_n]$处奇点，则$G$及其导数在$(v_1, \dots, v_n)$处消失。因此该向量是$0$，该点是$[1 : 0 : \dots : 0]$。故$\Sigma \to D$在$F$处的纤维是一个点。由@thm:vdim-fibres的第一部分可知，其维数至少为$\dim \Sigma - \dim D$。所以$\dim D = N - 1$。由@exr:vdim-codimension-one可知，闭集$D$是$\mathbb{P}^N$上一个形式的零点集。
:::

对于$n = 1$和$d = 2$，其形式为$ax^2 + bxy + cy^2$。它恰好是平方的情形时为奇点，且$D$的方程为$b^2 - 4ac = 0$。在特征$2$下，它是$b^2 = 0$，因此$D$是$b = 0$在$\mathbb{P}^2$中的直线，维度仍为$N - 1 = 1$。一般地，$D$的多项式称为*判别式*。程序可以寻找坐标在有限域中的奇点。

::: algorithm alg:tspc-singular (有限域上的奇点)
*输入：*由各项给出的、定义在$\mathbb{F}_p$上的$n + 1$个变量的型$F$。*输出：*该型在$\mathbb{F}_p$中的奇点坐标。

1. 遍历$\mathbb{P}^n(\mathbb{F}_p)$中的点，每个点的首个非零坐标取$1$。
2. 若$F$及其所有偏导数在该点都为零，则保留该点。
:::

`Points(n, p)`列出这些点，`Partial(f, i)`是对$x_i$求偏导数。

```go file=examples/G7/tangent/tangent.go region=singular
var sing [][]int
for _, a := range Points(n, p) {
    ok := Eval(f, a, p) == 0
    for i := range a {
        ok = ok && Eval(Partial(f, i), a, p) == 0
    }
    if ok {
        sing = append(sing, a)
    }
}
return sing
```

对于费马三次曲面，程序在$\mathbb{F}_2$、$\mathbb{F}_5$和$\mathbb{F}_7$上都没有找到奇点，并找到了$x + y + z + w = 0$在$\mathbb{F}_3$上全部$13$个点。输出为空并不能证明光滑。奇点的坐标可能在更大的域中，如@exr:tspc-cubic-count所示。

::: check chk:tspc-bertini
1. 设$X = V(xz - y^2) \subseteq \mathbb{P}^2$。在特征$\ne 2$下，求$\mathbb{T}_pX$在$p = [1 : 1 : 1]$处的值，并求出所有使得$X \cap H$恰为一点的直线$H$。
2. 对于哪些$d$以及哪些特征，$x^d + y^d + z^d$是一个光滑形式？
3. 设$X \subseteq \mathbb{P}^3$为二次锥面$xz = y^2$。证明一般平面截面是光滑的，尽管$X$是奇异的。为什么@thm:tspc-bertini的证明不适用？
:::
