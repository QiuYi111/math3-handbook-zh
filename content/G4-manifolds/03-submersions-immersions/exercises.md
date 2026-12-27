---
title: 练习
---

::: exercise exr:sie-rank-square {level=1}
设$F \colon \mathbb{C} \to \mathbb{C}$，$F(z) = z^2$，视为$\mathbb{R}^2$上的映射。求$F$在$z = x + iy$处的雅可比矩阵，以及$F$在每一点处的秩。证明$F$是$\mathbb{C} \setminus \{0\}$上的局部微分同胚，且$0$是它唯一的临界值。每个水平集$F^{-1}(w)$有多少个点？
:::

::: exercise exr:sie-torus-critical {level=1}
设$h$为@ex:sie-torus-height中直立环面的高度函数。在角的范围内求解$(2 + \cos v)\sin u = c$，证明$h^{-1}(0)$是两个圆的并，且$h^{-1}(2)$是一个圆。哪些值$c$的水平集不是嵌入子流形？
:::

::: exercise exr:sie-sl2 {level=1}
把$2 \times 2$矩阵写成$(a, b, c, d) \in \mathbb{R}^4$。通过计算$ad - bc$的梯度，证明$SL(2, \mathbb{R}) = \{ ad - bc = 1 \}$是$\mathbb{R}^4$中维数为$3$的闭嵌入子流形。求它在$I$和$\begin{pmatrix} 2 & 0 \\ 0 & 1/2 \end{pmatrix}$处的切空间。$SL(2, \mathbb{R})$是紧的吗？
:::

::: exercise exr:sie-curve-immersion {level=1}
设 $c(t) = (t^3 - t, t^2)$。判断并说明，在每个区间 $\mathbb{R}$、$(-1, \infty)$ 和 $(-1, 1)$ 上，$c$ 是否为浸入、单射浸入或光滑嵌入；在区间 $\mathbb{R}$ 上，对 $t \mapsto (t^3, t^2)$ 做同样的判断。
:::

::: exercise exr:sie-eight-not-submanifold {level=2}
证明 @prop:sie-figure-eight 中的8字形曲线 $E$ 不是 $\mathbb{R}^2$ 中任何维数的嵌入子流形。使用 @sec:sie-immersed 和 @prop:sie-tangent-subspace 的曲线 $\beta$ 和 $\tilde\beta$，如同 @sec:sie-level-sets 中关于圆锥的证明那样。证明 $E \setminus \{(0, 0)\}$ 是嵌入子流形。
:::

::: exercise exr:sie-tangent-on {level=2}
设 $A \in O(n)$。证明$T_A O(n) = \{ AB : B^{\mathsf{T}} = -B \}$，有两种方法：从$dF_A$在@prop:sie-orthogonal-group中的核出发，以及从曲线$t \mapsto A\,\gamma(t)$出发，其中$\gamma$是$O(n)$中经过$I$的曲线。求反射$A = \operatorname{diag}(1, -1)$的$T_A O(2)$。
:::

::: exercise exr:sie-graph-saddle {level=2}
设 $S = \{ (x, y, z) : z = xy \}$。给出覆盖整个$S$的$S$的切片坐标图。也证明$S$是$F(x, y, z) = z - xy$的正则水平集。在$p = (1, 2, 2)$处分别用@prop:sie-tangent-subspace和@eq:sie-kernel两种方法求$T_pS$，并验证结果一致。
:::

::: exercise exr:sie-cone {level=2}
设 $C = \{ x^2 + y^2 = z^2 \}$ 和 $C_+ = C \cap \{ z \ge 0 \}$。

1. 证明$C \setminus \{\mathbf{0}\}$是$\mathbb{R}^3$的一个嵌入子流形，维度为$2$。
2. 证明投影 $(x, y, z) \mapsto (x, y)$是 $C_+$到 $\mathbb{R}^2$的同胚，因此 $C_+$是一个拓扑流形。
3. 证明$C_+$不是嵌入子流形。假设它是，取其在$\mathbf{0}$处的切平面$P$，并将$C_+$投影到一个坐标平面上，使得$P$的投影是一对一的。
:::

::: exercise exr:sie-hopf-fibre {level=2}
证明 $H(1/\sqrt{2}, 1/\sqrt{2}) = (1, 0, 0)$。求霍普夫映射在 $(1, 0, 0)$处的纤维，并求其在立体投影 $(x_1, x_2, x_3, x_4) \mapsto (x_1, x_2, x_3)/(1 - x_4)$下的像。证明该像位于平面 $x_1 = x_3$内，且与轴 $x_3$无交点。
:::

::: exercise exr:sie-rank-normal-form {level=3}
设 $F(x, y) = \big( x + y, (x + y)^2 \big)$在$\mathbb{R}^2$上。证明$F$的秩为常数$1$。仿照@thm:sie-rank-theorem的证明，找出$\mathbb{R}^2$的显式坐标图$\varphi$和$\psi$，它们均定义在整个$\mathbb{R}^2$上，且满足$\psi \circ F \circ \varphi^{-1}(u, v) = (u, 0)$。描述$F$的像及其水平集。
:::

::: exercise exr:sie-level-set-chart {level=3}
设 $f(x, y, z) = x^2 + y^2 + z^2$。证明 $\varphi(x, y, z) = (x, y, f(x, y, z) - 1)$是从半空间 $\{ z > 0 \}$到 $\mathbb{R}^3$中一个开集的微分同胚；重新排列坐标后，它是 $S^2$的一个切片坐标图。求 $\varphi^{-1}$。它给出 $S^2$的哪个坐标图？与 @prop:sie-graph的图形坐标图相比如何？
:::

::: exercise exr:sie-dense-not-embedded {level=3}
设$L = \gamma(\mathbb{R})$为@prop:sie-dense-line的稠密直线。证明$L$不是$T^2$中任何维度的嵌入子流形。首先证明嵌入子流形是局部闭的：每个点都有一个邻域$U$，使得$U \cap S$在$U$中是闭集。然后证明稠密的局部闭集是开集，且$T^2 \setminus L$是稠密的。
:::

::: exercise exr:sie-hopf-cpn {level=3}
复射影空间 $\mathbb{C}P^n$是 $\mathbb{C}^{n+1}$中过原点 $0$的所有复直线组成的集合，其坐标图 $[z] \mapsto (z_0/z_j, \dots, \widehat{z_j/z_j}, \dots, z_n/z_j)$定义在 $\{ z_j \ne 0 \}$上，与第一章中的 $\mathbb{R}P^n$类似。证明 $\pi \colon S^{2n+1} \to \mathbb{C}P^n$（$\pi(z) = [z]$）是满射淹没映射，其纤维是圆 $\{ \lambda z : |\lambda| = 1 \}$。当 $n = 1$ 时，利用 @eq:sie-hopf-chart 将 $\pi$ 与霍普夫映射联系起来。
:::

::: exercise exr:sie-compact-no-submersion {level=3}
设$M$非空且紧致，$N$连通，满足$\dim M = \dim N$，且$F \colon M \to N$为浸入映射。证明$F$是满射，$N$是紧致的，且每一纤维$F^{-1}(q)$都是有限的。由此可知，不存在$S^2$到$\mathbb{R}^2$的浸入，也不存在$T^2$到$S^1 \times \mathbb{R}$的浸入。
:::

::: exercise exr:sie-hopf {level=4 source=hopf1931}
霍普夫证明了$H$中任意两条纤维都是相联的。在@fig:sie-hopf的立体投影图中讨论。设$D$为平面$x_3 = 0$中的开单位圆盘，其边界是过$N$的纤维。

1. 证明南极上方的纤维与 $D$ 恰好相交于一点，即原点。
2. 设$q$既不是$N$也不是南点，且设$\varphi_N(q) = a$。过$q$的纤维是$t \mapsto e^{it}(a, 1)/\sqrt{1 + |a|^2}$。证明它与平面$x_3 = 0$相交于$t = \pm\pi/2$，且这两个交点中恰好有一个位于$D$。
3. $\mathbb{R}^3$中两个不相交圆的链接数，带符号地计算其中一个圆穿过以另一个圆为边界的曲面的交点数。证明第2部分中的交叉是横截的，并由此得出：过$q$的纤维与过$N$的纤维的链接数为$\pm 1$。
:::

::: exercise exr:sie-whitney {level=4 source=whitney1944b}
惠特尼伞面是 $W(x, y) = (x^2, xy, y)$ 从 $\mathbb{R}^2$ 到 $\mathbb{R}^3$ 的映射。

1. 证明 $W$ 在除原点外的每一点都是浸入。
2. 证明$W$的像为集合$\{ (X, Y, Z) : Y^2 = XZ^2, X \ge 0 \}$。
3. 证明当 $p \ne p'$ 仅对 $p = (x, 0)$ 和 $p' = (-x, 0)$ 成立时，有 $W(p) = W(p')$。因此其像沿半轴 $X > 0$ 自交。
4. 惠特尼证明了：曲面到 $\mathbb{R}^3$ 的映射经过微小改变后，在每个非浸入点的附近，都可以在适当的坐标图中写成这种形式。为什么微小改变无法消除这样的点？考虑其附近的自交点个数。
:::

::: exercise exr:sie-compute {level=2 compute=true}
使用包 `examples/G4/rank`。

1. 使用 `RankAt` 在角度正方形中的 $1000$ 个随机点上计算 @eq:sie-upright-torus 的参数化 $X$，取 $h = 10^{-5}$ 和 $\tau = 10^{-6}$。手工证明 $dX$ 的奇异值是 $2 + \cos v$ 和 $1$，并与 `SingularValues` 比较。
2. 运行 `Critical` 在 `TorusHeight` 上，网格点每边分别为 $n = 20$、$50$ 和 $200$ 个。临界点的列表是否依赖于 $n$？
3. 将项$0.3\cos u$加到高度$\hat{h}(u, v) = (2 + \cos v)\sin u + 0.3\cos u$上。`Critical`找到了多少个临界点？临界值是什么？
:::

::: exercise exr:sie-lean {level=2 lean=true}
Mathlib 证明了：维数为 $n + 1$ 的实内积空间 $E$ 的单位球面是一个维数为 $n$ 的光滑流形，带有立体投影坐标图。证明该球面到 $E$ 的包含映射是光滑的。

```lean
open Metric Module in
open scoped Manifold ContDiff in
example {E : Type*} [NormedAddCommGroup E] [InnerProductSpace ℝ E] {n : ℕ}
    [Fact (finrank ℝ E = n + 1)] :
    ContMDiff (𝓡 n) 𝓘(ℝ, E) ∞ ((↑) : sphere (0 : E) 1 → E) := by
  sorry
```
:::

::: lean exr:sie-lean
:::
