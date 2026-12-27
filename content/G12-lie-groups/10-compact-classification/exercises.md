---
title: 练习
---

::: exercise exr:ccls-su6 {level=1}
列出具有李代数 $\mathfrak{su}(6)$的连通李群，及其中心和基本群。
:::

::: exercise exr:ccls-so3-u1 {level=1}
画出 $X_*(T)$ 及 $SO(3) \times U(1)$ 的余根，并求出 $\pi_1$。
:::

::: exercise exr:ccls-spin-centers {level=1}
求$\mathrm{Spin}(5)$、$\mathrm{Spin}(6)$和$\mathrm{Spin}(7)$的中心。
:::

::: exercise exr:ccls-octonion-product {level=1}
利用 @fig:ccls-fano 计算 $(1 + e_1)(e_2 + e_4)$，并检验范数。
:::

::: exercise exr:ccls-u3-dual {level=2}
写出 $U(3)$ 的根数据，并证明它与自己的对偶同构。验证它满足 @prop:ccls-dual-invariants。
:::

::: exercise exr:ccls-psu3-dual {level=2}
证明$SU(3)$与$PSU(3) = SU(3)/Z(SU(3))$的根数据互为对偶。
:::

::: exercise exr:ccls-small {level=2}
求出维数不超过 $6$ 的所有紧致连通李群，以及维数不超过 $8$ 的所有单李群。
:::

::: exercise exr:ccls-su2-cubed {level=2}
求出 $SU(2)^3$ 除以由一个中心元素生成的子群所得的所有商群（同构意义下）。
:::

::: exercise exr:ccls-outer-sun {level=2}
设 $n \ge 3$。证明 $\operatorname{Aut}(SU(n))/\operatorname{Inn}(SU(n))$ 的阶为 $2$，且复共轭不是内自同构。对于 $n = 2$ 呢？
:::

::: exercise exr:ccls-not-a-group {level=2}
证明单位八元数在乘法下封闭且具有逆元，但不构成群。证明不存在李群与$S^7$同胚。
:::

::: exercise exr:ccls-spin7-s7 {level=2}
对 $u \in S^6$，设 $L_u$ 为 $\mathbb{O}$ 上的映射 $x \mapsto ux$。设 $H$ 为由乘积 $L_uL_v$ 生成的群。证明：

1. $L_uL_wL_u^{-1} = -L_{r_uw}$，其中 $r_u$ 是 $\mathbb{R}^7$ 中满足 $r_uu = -u$ 的反射。在 $O(8)$ 中与所有 $L_w$ 都可交换的映射是 $\pm1$。
2. $H \cong \mathrm{Spin}(7)$，且固定$1$的$H$的子群是$G_2$。因此$\mathrm{Spin}(7)/G_2$与$S^7$微分同胚。
:::

::: exercise exr:ccls-trivial-center {level=2}
证明中心为 $\{e\}$ 的紧致连通李群是若干单紧致李群的乘积。
:::

::: exercise exr:ccls-weights {level=3}
设$G$是紧致的、连通的且半单的。证明$G$是单连通的，当且仅当$P$中的每一个主导权都是$G$的一个不可约表示的最高权。
:::

::: exercise exr:ccls-aut-group {level=3}
设 $G$ 紧致、连通且半单。证明 $\operatorname{Aut}(G)$ 是只有有限个连通分支的紧致李群，且其单位分支为 $G/Z(G)$。这对环面成立吗？
:::

::: exercise exr:ccls-commuting {level=4 source=borel1961}
设 $G$ 紧致且单连通，且 $x, y \in G$ 可交换。证明 $Z_G(x)$ 是连通的，且存在包含 $x$ 和 $y$ 的极大环面。这在 $SO(3)$ 中成立吗？
:::

::: exercise exr:ccls-triality {level=4 source=baez2002}
证明$\mathrm{Spin}(8)$存在一个阶为$3$的自同构，其不动点构成一个与$G_2$同构的群。
:::

::: exercise exr:ccls-lattices {level=2 compute=true}
计算 $\pi_1$ 以及 $\mathbb{Z}\Phi$ 与 $P$ 之间每个格的生成元的中心，类型为 $A_5$、$D_4$ 和 $D_5$。
:::

::: exercise exr:ccls-lean {level=2 lean=true}
证明四元数的范数是乘性的。由此可得，两个整数的四个平方之和的乘积仍是四个平方之和。在 Lean 中证明第一个命题。

```lean
import Mathlib.Algebra.Quaternion
import Mathlib.Basic.Real.Basic

open Quaternion

example (a b : ℍ[ℝ]) : normSq (a * b) = normSq a * normSq b := by
  sorry
```
:::

::: lean exr:ccls-lean
:::
