---
title: 严格变换与切锥
---

## 吹胀上的曲线

设$p$是曲面$S$上的一个光滑点，设$\sigma : \widetilde{S} \to S$是在$p$处的吹胀。经过$p$的曲线$C$在$\widetilde{S}$上给出两个集合。

::: definition def:blw-transforms (总变换与严格变换)
设$C \subseteq S$为一个纯维数为$1$的闭集。$C$的**总变换**是$\sigma^{-1}(C)$。$C$的**严格变换**$\widetilde{C}$是$\sigma^{-1}(C \setminus \{ p \})$在$\widetilde{S}$中的闭包。
:::

::: lean def:blw-transforms
:::

若$p \in C$，则总变换为$\widetilde{C} \cup E$。严格变换也是代数簇$C$在$p$处的吹胀，因为两者都是同一个图像的闭包。

对于平面上的曲线，我们用除法求它的严格变换。设$f \in k[x, y]$在原点处的重数为$m$，$f = f_m + f_{m + 1} + \cdots$，其中$f_j$是次数为$j$的齐次形式。齐次形式满足$f_j(x, xy_1) = x^jf_j(1, y_1)$，所以
$$ f(x, xy_1) = x^mf_1(x, y_1) , \qquad f_1 = f_m(1, y_1) + xf_{m + 1}(1, y_1) + x^2f_{m + 2}(1, y_1) + \cdots . $$ {#eq:blw-strict}
我们称多项式$f_1$是$f$在第一个坐标图中的严格变换。在第二个坐标图中，我们同样用$y^m$除$f(x_1y, y)$。

::: proposition prop:blw-strict (严格变换的方程）) and the irreducibility of f_1, which Mathlib does not give as a short proof"}
设$f \in k[x, y]$在原点处非零，重数为$m$，最低次齐次部分为$f_m$。

1. 若$f$不可约且不能被$x$整除，则$f_1$不可约。对任意非零的$g$，都有$(fg)_1 = f_1g_1$。若$f$无重因式，则$f_1$也无重因式。
2. 在第一个坐标图中，$V(f_1)$是曲线$V(f)$的严格变换。
3. 严格变换在原点处$f$的切线方向上与$E$相交。设$q$为$E$上的$y_1 = c$点。则$m_q(f_1)$至多等于切线$y = cx$的重数$r$。若$m_q(f_1) = r$，则$E$不与$f_1$在$q$处相切。若$r = 1$，则$q$是$f_1$的光滑点。
:::

::: proof
*第一部分.* 多项式 $f_m(1, y_1)$ 不是 $0$，所以 $x$ 不能整除 $f_1$。重数相加，由此得到乘积法则。设 $f$ 是不可约的，且不被 $x$ 整除。则 $f$ 在 $k[x, 1/x, y] = k[x, 1/x, y_1]$ 中也是不可约的。有 $f_1 = x^{-m}f$ 与 $f$ 差一个单位。$f_1$ 在 $k[x, y_1]$ 中的因式分解中，存在一个因子，在将 $x$ 取倒数后变为单位。这个因子是某个常数乘以 $x$ 的幂，因此它是常数。故 $f_1$ 是不可约的。我们从 $f_1$ 和 $m$ 得到 $f$，至多相差一个 $x$ 的幂。因此，$f$ 的不同不可约因子具有不同的变换。因子 $x$ 的变换是 $1$。

*第二部分.* 对 $x \ne 0$，方程 $f_1 = 0$ 与 $f(x, xy_1) = 0$ 等价。若 $f_1$ 不是常数，则 $V(f_1)$ 具有纯维数 $1$。它与直线 $x = 0$ 的交点仅为 $f_m(1, y_1)$ 的零点，而这些零点有限。因此 $V(f_1)$ 的任何分支都不包含于 $E$ 中，并且 $V(f_1)$ 是其位于 $E$ 之外部分的闭包。

*第三部分.* 方程 $f_1(0, y_1) = f_m(1, y_1)$ 给出第一个结论。$f_m(1, y_1)$ 在 $c$ 处的零点阶数为 $r$。现在按 $x$ 和 $v$ 的次数整理 $f_1(x, c + v)$，并令 $x = 0$。结果 $f_1(0, c + v)$ 中所有项的次数至少为 $m_q(f_1)$，因此 $r \ge m_q(f_1)$。若等号成立，则 $f_1$ 在 $q$ 处的最低部分不能被 $x$ 整除。
:::

::: example ex:blw-node-cusp (结点与尖点)
设 $\operatorname{char} k \ne 2$。对结点 $f = y^2 - x^2 - x^3$，得到 $f_1 = y_1^2 - 1 - x$。它与 $E$ 交于两点 $y_1 = \pm 1$，每条切线各对应一点。

对尖点 $f = y^2 - x^3$，得到 $f_1 = y_1^2 - x$。这条曲线光滑。它与 $E$ 交于一点，交点关于尖点切线 $y = 0$ 的重数为 $2$，并且在此处与 $E$ 相切（@fig:blw-cusp）。
:::

::: figure fig:blw-cusp {fig=g7-blw-cusp width=0.95}
尖点 $y^2 = x^3$ 及其严格变换 $x = y_1^2$。尖点处变为光滑点，严格变换在该点与 $E$ 相切。
:::

## 切向锥

$\mathbb{A}^n$ 中的代数簇有许多方程，我们使用它们的最低次部分。对多项式 $f \ne 0$，令 $f_*$ 为 $f$ 在原点处的最低次部分。

::: definition def:blw-tangent-cone (切锥)
设 $X \subseteq \mathbb{A}^n$ 是闭集，且 $0 \in X$。**代数簇在 $0$ 处的切锥** 是指集合 $X$。
$$ C_0X = \{ v \in \mathbb{A}^n : f_*(v) = 0 \text{ for all } f \in I(X), \ f \ne 0 \} . $$
对另一点 $p \in X$，把 $p$ 平移到原点。
:::

::: lean def:blw-tangent-cone
:::

集合 $C_0X$ 包含 $0$，并且对 $v$ 包含它的所有倍数 $v$。它位于切空间 $T_0X$ 中，因为若 $d_0f \ne 0$，则 $f_* = d_0f$。对 $f$ 为无重因子的平面曲线，$I(X)$ 中每个元素都是乘积 $gf$，且 $(gf)_* = g_*f_*$ 成立。因此 $C_0X$ 是 $f$ 在原点处各切线的并集。

::: theorem thm:blw-tangent-cone (例外集合是切锥) {lean="none: Mathlib has no blow-up of a variety with its exceptional set, so its comparison with the tangent cone has no statement there"}
设 $X \subseteq \mathbb{A}^n$ 为闭集，且 $0 \in X$。设 $E \subseteq \{ 0 \} \times \mathbb{P}^{n - 1}$ 为 $X$ 在 $0$ 处吹胀的例外集合。

1. $E = \{ (0, [v]) : v \in C_0X, \ v \ne 0 \}$.
2. 若 $X$ 不可约且维数为 $r \ge 1$，则 $E$ 的每个分支维数都是 $r - 1$，且 $C_0X$ 的每个分支维数都是 $r$。
3. 若 $X$ 不可约，则 $0$ 是 $X$ 的光滑点当且仅当 $C_0X = T_0X$ 成立。
:::

::: proof
我们使用 $\mathbb{P}^{n - 1}$ 的坐标图 $v_1 = 1$。其他坐标图类似。在图像及其闭包 $x_j = x_1v_j$ 上。因此，就这个坐标图而言，$\widetilde{X}$ 是坐标图 $\widetilde{X}_1$ 中的闭子集，位于以 $x_1, v_2, \dots, v_n$ 为坐标的仿射空间中；而 $E$ 是子集 $x_1 = 0$。图像在该坐标图中的点是满足 $x_1 \ne 0$ 的点。我们记作 $v = (1, v_2, \dots, v_n)$。

*第一部分，$\subseteq$.* 设 $f = f_m + f_{m + 1} + \cdots \in I(X)$，且 $f_m = f_*$ 成立。在图像上
$$ 0 = f(x_1v) = x_1^m \bigl( f_m(v) + x_1f_{m + 1}(v) + \cdots \bigr) . $$
因此括号在图像上为零，进而在其闭包 $\widetilde{X}_1$ 上也为零。在 $x_1 = 0$ 成立的点处，这意味着 $f_*(v) = 0$。

*第一部分，$\supseteq$.* 设 $b = (1, b_2, \dots, b_n)$，并假设 $(0, [b]) \notin \widetilde{X}$。则存在多项式 $g(x_1, v_2, \dots, v_n)$ $\widetilde{X}_1$ 上恒为零，且 $g(0, b_2, \dots, b_n) \ne 0$。设 $N$ 至少为 $g$ 在 $v_2, \dots, v_n$ 中的次数。则
$$ h = x_1^Ng \Bigl( x_1, \frac{x_2}{x_1}, \dots, \frac{x_n}{x_1} \Bigr) $$
是多项式。它在 $X$ 中所有 $x_1 \ne 0$ 的点上为零，因此 $x_1h \in I(X)$ 成立。$g$ 中的项 $x_1^iv^\alpha$ 在 $h$ 中产生次数为 $N + i$ 的项。因此 $x_1h$ 的最低部分是 $x_1^{N + 1}g(0, x_2/x_1, \dots, x_n/x_1)$。它在 $b$ 处的值为 $g(0, b_2, \dots, b_n) \ne 0$，所以 $b \notin C_0X$ 成立。

*第二部分.* 这里 $\widetilde{X}$ 不可约，维数为 $r$。若 $\widetilde{X}_1$ 非空，则其不可约且维数为 $r$，且在图像上 $x_1 \ne 0$ 成立。因此其子集 $x_1 = 0$ 的各分支维数为 $r - 1$（@thm:vdim-hypersurface）。集合 $E$ 非空：$\sigma(\widetilde{X})$ 是 $X$ 中的闭集，因为 $\mathbb{P}^{n - 1}$ 是完备的（@thm:mrat-complete），且它包含稠密集 $X \setminus \{ 0 \}$。$C_0X$ 的各分支是 $E$ 各分支所张的仿射锥，这些锥的维数为 $r$（@lem:vdim-cone）。

*第三部分.* 若 $X = \{ 0 \}$，两个论断都成立。设 $r \ge 1$。点 $0$ 光滑当且仅当 $\dim T_0X = r$ 成立。此时 $C_0X$ 是 $r$ 维线性空间中维数为 $r$ 的闭子集，因此 $C_0X = T_0X$ 成立。反之，若二者相等，则由第 2 部分可得 $\dim T_0X = r$。
:::

::: example ex:blw-cone (二次锥面)
设 $X = V(xz - y^2) \subseteq \mathbb{A}^3$。方程是一次齐次的，所以 $C_0X = X$。我们在 $0$ 处吹胀 $X$。在满足 $y = xy_1$ 和 $z = xz_1$ 的坐标图中，方程变为 $x^2z_1 = x^2y_1^2$。所以 $\widetilde{X}$ 在该坐标图中是曲面 $z_1 = y_1^2$，同构于坐标为 $x, y_1$ 的 $\mathbb{A}^2$。属于 $z$ 的坐标图类似。在第三个坐标图中 $x_1z_1 = 1$，所以其中的点也属于另外两个坐标图。因此 $\widetilde{X}$ 光滑。曲线 $E$ 是 $\mathbb{P}^2$ 中的二次曲线 $xz = y^2$，锥面的每条直线对应一个点（@fig:blw-cone）。在 @exr:blw-cone-resolved 中，对光滑平面曲线所张的锥面，也给出了同样的图示。
:::

::: figure fig:blw-cone {fig=g7-blw-cone width=0.95}
锥面 $xz = y^2$ 及其在顶点处的吹胀，在 $\mathbb{R}$ 上。锥面的所有直线都经过顶点。吹胀后这些直线互不相交，且每条直线与曲线 $E$ 交于一点。
:::

::: pitfall pit:blw-generators (生成元的最低次部分不够)
设 $\operatorname{char} k \ne 2$ 和 $X = V(x + y^2, \ x + z^2) \subseteq \mathbb{A}^3$。两个生成元的最低次部分都是 $x$，它定义了一个平面。但 $X$ 是一条曲线，其切锥的维数为 $1$。差 $y^2 - z^2$ 也在 $I(X)$ 中。所以 $C_0X$ 包含于两条直线 $x = 0$ 和 $y = \pm z$ 的并集；它就是这两条直线的并集，因为 $X$ 由两条切线分别沿这两条直线的光滑曲线组成。
:::

::: check chk:blw-strict
1. 设 $f$ 在原点的重数为 $m$，且 $x = 0$ 不是 $f$ 在原点的切线。为什么第一个坐标图包含严格变换在原点上的所有点？
2. 一条曲线在原点处的最低部分为 $x^2y$。它的严格变换与 $E$ 交于多少点？其中哪些点一定是光滑的？
3. 计算 $V(z^2 - x^2y)$ 在原点及点 $(0, 1, 0)$ 处的切锥。
:::
