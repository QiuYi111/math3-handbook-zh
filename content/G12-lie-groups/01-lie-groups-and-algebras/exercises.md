---
title: 练习
---

::: exercise exr:gliea-dims {level=1}
求$U(2)$、$SU(4)$、$Sp(3)$和$SO(7)$的维数。其中两个维数相同。这两组能否同构？
:::

::: exercise exr:gliea-plane-motions {level=1}
证明平面所有等距变换构成的群$E(2)$有两个连通分支，并描述这两个分支。
:::

::: exercise exr:gliea-affine {level=1}
在由具有$a > 0$的映射$x \mapsto ax + b$构成的群中，计算$\exp(xv_1 + yv_2)$。然后在基$v_1, v_2$下验证$\operatorname{Ad}(\exp X) = e^{\operatorname{ad} X}$。
:::

::: exercise exr:gliea-centers {level=1}
求$U(n)$和$SO(4)$的中心。关于$SU(n)$请参见@ex:gliea-center-sun。
:::

::: exercise exr:gliea-gl-components {level=2}
1. 证明$GL(n, \mathbb{C})$是连通的。提示：对于$A \in GL(n, \mathbb{C})$，$z \mapsto \det(I + z(A - I))$有多少个零点？
2. 证明$GL(n, \mathbb{R})$有两个连通分支。
:::

::: exercise exr:gliea-un-quotient {level=2}
设 $F \colon SU(n) \times U(1) \to U(n)$, $F(A, z) = zA$。

1. 证明$F$是一个满同态，其核是阶为$n$的循环群。
2. 证明流形$SU(n) \times U(1)$和$U(n)$是微分同胚的。
3. 证明当$n \ge 2$时，这两个群不同构。
:::

::: exercise exr:gliea-o2-normal {level=2}
找出$O(2)$的无穷多个不在中心的离散正规子群。
:::

::: exercise exr:gliea-sp-intersection {level=2}
将$M(n, \mathbb{H})$视为$M(2n, \mathbb{C})$的子集，如@prop:gliea-quaternionic所示。证明$Sp(n) = U(2n) \cap Sp(2n, \mathbb{C})$。
:::

::: exercise exr:gliea-heisenberg {level=2}
由@eq:gliea-heisenberg计算$\mathrm{Heis}$的中心及其伴随表示。验证@eq:gliea-ad，并验证$\ker \operatorname{Ad}$是中心。
:::

::: exercise exr:gliea-ker-ad {level=2}
证明 $\ker \operatorname{Ad} = SO(2)$ 对于 $G = O(2)$，且中心是 $\{I, -I\}$。在 @cor:gliea-center 的证明中哪一步失败了？
:::

::: exercise exr:gliea-dim-two {level=2}
由@prop:lalg-dim-two可知，在同构意义下，2维实李代数有两个。为每个实李代数各找一个连通李群。对其中一个，找出两个不同构的连通李群。
:::

::: exercise exr:gliea-aut-heisenberg {level=3}
设$x, y, z$是$\mathrm{Heis}$的李代数$\mathfrak{n}_3$的一组基，且$[x, y] = z$。求它的所有自同构，用矩阵表示。证明这些自同构构成一个6维李群，它有两个连通分支。
:::

::: exercise exr:gliea-momentum {level=3}
设 $G = \mathbb{R}^{1,3} \rtimes O(1, 3)$ 的李代数为 $\mathfrak{g}$，设 $\ell$ 是定义在 $\mathfrak{g}$ 上的线性函数。该群作用由 $g \cdot \ell = \ell \circ \operatorname{Ad}(g^{-1})$ 实现。令 $p_i = \ell(P_i)$。证明 $p_0^2 - p_1^2 - p_2^2 - p_3^2$ 对 $\ell$ 和 $g \cdot \ell$ 相同。
:::

::: exercise exr:gliea-sl2-real-forms {level=3}
设$\mathfrak{g}$是$\mathfrak{sl}(2, \mathbb{C})$的一个实形式。证明$\mathfrak{g}$同构于$\mathfrak{sl}(2, \mathbb{R})$或$\mathfrak{su}(2)$。提示：若$\kappa(X, X) > 0$对某个$X \in \mathfrak{g}$成立，求$\operatorname{ad} X$的特征值。
:::

::: exercise exr:gliea-schur-commuting {level=4 source=schur1905b}
设$\mathcal{A}$是彼此可交换的复$n \times n$矩阵的空间。证明$\dim \mathcal{A} \le \lfloor n^2/4 \rfloor + 1$，并找出一个具有该维数的代数。提示：将所有矩阵化为上三角矩阵。然后对去掉第一行和第一列的块，以及去掉最后一行和最后一列的块使用归纳法。
:::

::: exercise exr:gliea-bianchi {level=4 source=bianchi1898}
设$\mathfrak{g}$是 3 维实李代数，其导代数（交换子代数）为$\mathfrak{g}' = [\mathfrak{g}, \mathfrak{g}]$。按$\mathfrak{g}'$的维数对$\mathfrak{g}$作同构分类。证明维数为 2 时，该代数由一个可逆实$2 \times 2$矩阵给出，相差共轭和因子$c \ne 0$。证明维数为 3 时有两个代数。
:::

::: exercise exr:gliea-cubic {level=2 compute=true}
$\mathbb{R}^3$上的三次型$f$有群$\{ A \in GL(3, \mathbb{R}) : f(Av) = f(v) \text{ for all } v \}$。编写一个程序，通过求零空间来计算其李代数的维数。试一下$xyz$、$x^3 + y^3 + z^3$，以及系数为随机整数的三次型。
:::

::: exercise exr:gliea-lean {level=2 lean=true}
在 Lean 中证明：用可逆矩阵作共轭，会保持矩阵的交换子不变。

```lean
import Mathlib.LinearAlgebra.Matrix.NonsingularInverse
import Mathlib.Algebra.Lie.OfAssociative
import Mathlib.Basic.Real.Basic

example {n : Type*} [Fintype n] [DecidableEq n] (g : (Matrix n n ℝ)ˣ)
    (X Y : Matrix n n ℝ) :
    (g : Matrix n n ℝ) * ⁅X, Y⁆ * (↑g⁻¹ : Matrix n n ℝ) =
      ⁅(g : Matrix n n ℝ) * X * (↑g⁻¹ : Matrix n n ℝ),
        (g : Matrix n n ℝ) * Y * (↑g⁻¹ : Matrix n n ℝ)⁆ := by
  sorry
```
:::

::: lean exr:gliea-lean
:::
