---
title: 练习
---

::: exercise exr:geon-covolume {level=1}
求以$(4, 1)$、$(1, 3)$为基的格的共体积。$(5, 4)$、$(-3, 2)$也是它的基吗？
:::

::: exercise exr:geon-rotated-square {level=1}
边长为$3$的正方形，其中心位于$0$。证明：正方形无论怎样旋转，都包含$\mathbb{Z}^2$中一个不同于$0$的点。
:::

::: exercise exr:geon-163 {level=1}
计算$K = \mathbb{Q}(\sqrt{-163})$的$M_K$。每个理想$\mathfrak{a}$都包含一个$\alpha \neq 0$，满足$\operatorname{N}(\alpha) = k\operatorname{N}\mathfrak{a}$，其中$k$是较小的整数。由@thm:geon-small-element得到$k$的什么界？由@prop:idfn-class-bound的证明又得到什么界？
:::

::: exercise exr:geon-congruence {level=1}
证明满足$x \equiv 3y \pmod 7$的点$(x, y) \in \mathbb{Z}^2$构成一个指数为$7$的子格，并找出它的一个基。
:::

::: exercise exr:geon-bases {level=2}
证明 @prop:geon-bases。
:::

::: exercise exr:geon-index {level=2}
证明@prop:geon-index。使用@prop:fab-index-det。
:::

::: exercise exr:geon-compact {level=2}
由@thm:geon-minkowski证明@cor:geon-compact，不使用@lem:geon-blichfeldt的第2部分。
:::

::: exercise exr:geon-x2-2y2 {level=2}
设$p$为质数，且$p \equiv 1$或$3 \pmod 8$。用椭圆证明$p = x^2 + 2y^2$有整数解。
:::

::: exercise exr:geon-real-quadratic {level=2}
设$K$为一个实二次域。由@thm:geon-ramified-prime和@thm:nrmd-stickelberger推导出$d_K \geq 5$。
:::

::: exercise exr:geon-short-plane {level=2}
证明：每个格$\Lambda$（位于$\mathbb{R}^2$中）都包含一个向量$v \neq 0$，满足$\lvert v \rvert \leq \sqrt{4\operatorname{covol}(\Lambda)/\pi}$。将这个常数与 A7 中的@lem:dede-short-vector中的常数进行比较。
:::

::: exercise exr:geon-linear-forms {level=3}
证明 @prop:geon-linear-forms。
:::

::: exercise exr:geon-volume {level=3}
完成@lem:geon-volume第一部分的证明。计算体积$B_{1,0}(t)$和$B_{0,1}(t)$，然后计算归纳法中的两个积分。
:::

::: exercise exr:geon-circle {level=3}
设$\Lambda$为$\mathbb{R}^2$中的格，$N(R)$为它在圆盘$\lvert x \rvert \leq R$中的点数。证明存在常数$c$，使得对所有$R \geq 1$都有$\lvert N(R) - \pi R^2/\operatorname{covol}(\Lambda) \rvert \leq cR$。
:::

::: exercise exr:geon-growth {level=3}
设$c$是一个数，满足$1 < c < \frac{e\sqrt\pi}{2} = 2.40\ldots$。证明：对所有次数为$n$的数域$K$，若$n$足够大，则有$\sqrt{\lvert d_K \rvert} > c^n$。在全实数域中，哪些数$c$可能出现？
:::

::: exercise exr:geon-good-basis {level=3}
证明：$\mathbb{R}^2$中的每个格$\Lambda$都有基$v, w$，满足$\lvert v \rvert\lvert w \rvert \leq \frac{2}{\sqrt3}\operatorname{covol}(\Lambda)$。
:::

::: exercise exr:geon-dense {level=4 source=gauss1831a}
格中所有非零向量的长度至少为$1$。$\mathbb{R}^2$中可能的最小共体积是多少？$\mathbb{R}^3$中呢？对于$\mathbb{R}^3$，选取由短向量组成的基$a, b, c$，并把它们内积的行列式与$\lvert a \rvert^2\lvert b \rvert^2\lvert c \rvert^2$比较。
:::

::: exercise exr:geon-thousand {level=2 compute=true}
$\mathbb{Z}[\sqrt{-5}]$中有$1000$个范数至多为$720$的理想。用@alg:geon-short求出每个理想的最小商$\operatorname{N}(\alpha)/\operatorname{N}\mathfrak{a}$。每个值出现多少次，这说明了什么？
:::

::: exercise exr:geon-lean {level=2 lean=true}
用Lean证明：在平面上，一个凸对称集合若面积大于$4$，则包含一个不同于$0$的点$\mathbb{Z}^2$。使用Mathlib中的闵可夫斯基定理形式`exists_ne_zero_mem_lattice_of_measure_mul_two_pow_lt_measure`。

```lean
import Mathlib.MeasureTheory.Group.GeometryOfNumbers
import Mathlib.MeasureTheory.Measure.Lebesgue.EqHaar
import Mathlib.Algebra.Module.ZLattice.Basic

open MeasureTheory in
example (C : Set (Fin 2 → ℝ))
    (hsym : ∀ x ∈ C, -x ∈ C) (hconv : Convex ℝ C)
    (hvol : 4 < volume C) :
    ∃ a : Fin 2 → ℤ, a ≠ 0 ∧ (fun i => (a i : ℝ)) ∈ C := by
  sorry
```
:::
