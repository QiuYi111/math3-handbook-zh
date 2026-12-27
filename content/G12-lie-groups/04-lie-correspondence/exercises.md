---
title: 练习
---

::: exercise exr:lcor-so3-groups {level=1}
求出所有李代数同构于 $\mathfrak{so}(3)$ 的连通李群，在同构意义下。
:::

::: exercise exr:lcor-spin4-kernel {level=1}
在 @thm:lcor-low-rank 的第 2 部分中，找出所有使映射为 $x \mapsto -x$ 的数对 $(p, q)$，以及所有使映射为 $x \mapsto \bar pxp$ 的数对，其中 $p$ 固定。哪些数对固定四元数 $1$？
:::

::: exercise exr:lcor-abelian-groups {level=1}
找出李代数为 $\mathbb{R}^n$ 的单连通李群。然后找出所有维数为 $n$ 的连通交换李群，在同构意义下，并要求满足 @cor:lcor-equivalence 和 @lem:gexp-discrete。
:::

::: exercise exr:lcor-not-product {level=1}
找出 $SU(2) \times SU(2)$ 的一个连通闭李子群 $K$，它不是 $H_1 \times H_2$ 的形式，其中 $H_1, H_2$ 是 $SU(2)$ 的子群。求它的李代数。
:::

::: exercise exr:lcor-so3-su2 {level=2}
证明每个李群同态 $SO(3) \to SU(2)$ 都是平凡的。
:::

::: exercise exr:lcor-heisenberg-groups {level=2}
求出所有以海森堡群的李代数为李代数的连通李群，在同构意义下。
:::

::: exercise exr:lcor-derivation {level=2}
设 $x, y, z$ 是 $\mathrm{Heis}$ 的李代数 $\mathfrak{n}_3$ 的基，满足 $[x, y] = z$。设 $D$ 是满足 $Dx = x$、$Dy = -y$、$Dz = 0$ 的导子。在 @eq:gliea-heisenberg 的坐标中，求 $\mathrm{Heis}$ 的满足 $d(\alpha_t)_e = e^{tD}$ 的自同构 $\alpha_t$。然后求 $\mathrm{Heis} \rtimes \mathbb{R}$ 的中心。
:::

::: exercise exr:lcor-light-cone {level=2}
让 $SL(2, \mathbb{C})$ 作用在 @eq:lcor-hermitian 的矩阵上。

1. 证明：满足 $\det X = 0$ 和 $\operatorname{tr} X > 0$ 的矩阵正是满足 $v \in \mathbb{C}^2$、$v \ne 0$ 的矩阵 $vv^*$。何时有 $vv^* = ww^*$？
2. 用数 $\zeta = v_1/v_2 \in \mathbb{C} \cup \{\infty\}$ 来描述 $A$ 在满足 $\det X = 0$、$X \ne 0$ 的光线 $\mathbb{R}X$ 上的作用。
3. 再次证明 $SL(2, \mathbb{C}) \to SO(1, 3)_0$ 的核是 $\{I, -I\}$。
:::

::: exercise exr:lcor-wedge {level=2}
在 $\Lambda^2\mathbb{C}^4$ 上令 $\omega \wedge \eta = B(\omega, \eta) \, e_1 \wedge e_2 \wedge e_3 \wedge e_4$。

1. 证明 $B$ 是对称且非退化的，且 $SL(4, \mathbb{C})$ 保持它不变。
2. 证明 $SL(4, \mathbb{R})$ 有到 $SO(3, 3)_0$ 上的满同态，其核为 $\{I, -I\}$。
:::

::: exercise exr:lcor-un-characters {level=2}
设 $n \ge 1$。求所有李代数同态 $\mathfrak{u}(n) \to \mathfrak{u}(1) = i\mathbb{R}$。不用万有覆叠群，证明这样的映射能积分为 $U(n) \to U(1)$，当且仅当它在环路 $t \mapsto \operatorname{diag}(e^{2\pi it}, 1, \dots, 1)$ 上能积分。你能得到哪些同态？
:::

::: exercise exr:lcor-su2-gl2r {level=2}
证明每个连续同态 $SU(2) \to GL(2, \mathbb{R})$ 都是平凡的。
:::

::: exercise exr:lcor-center-sl2 {level=3}
设 $p \colon \widetilde G \to SL(2, \mathbb{R})$ 为万有覆叠。证明 $\widetilde G$ 的中心是无限循环群，并且包含 $\ker p$，指数为 $2$。
:::

::: exercise exr:lcor-automorphisms {level=3}
设 $G$ 是单连通李群。证明 $\operatorname{Aut}(G)$ 具有李群结构，其李代数为 $\operatorname{Der}(\mathfrak{g})$，且使 $(f, g) \mapsto f(g)$ 光滑。
:::

::: exercise exr:lcor-ideal-closed {level=3}
设 $G$ 是单连通李群，$\mathfrak{n}$ 是 $\mathfrak{g}$ 的理想。证明：李代数为 $\mathfrak{n}$ 的连通李子群是闭的且正规的。举例说明：若 $G$ 只是连通的，这一结论可能不成立。
:::

::: exercise exr:lcor-heisenberg-not-matrix {level=4 source=birkhoff1936}
设 $\Gamma$ 是 $\mathrm{Heis}$ 的中心的一个非平凡离散子群。证明：对任意 $n$，$\mathrm{Heis}/\Gamma$ 都不同构于 $GL(n, \mathbb{C})$ 的子群，尽管 $\mathrm{Heis}$ 是一个矩阵群。
:::

::: exercise exr:lcor-solvable-subgroups {level=4 source=witte2001}
设 $G$ 是单连通李群，其李代数可解。证明 $G$ 的每个连通李子群都是闭的且单连通的。
:::

::: exercise exr:lcor-ten-paths {level=2 compute=true}
设 $D = \operatorname{diag}(3, \frac13)$，并设 $\gamma_j(t) = R(2\pi jt) \, D R(-2\pi j^2t)D^{-1}$，其中 $0 \le t \le 1$。计算 $\gamma_1, \dots, \gamma_{10}$ 关于 @alg:lcor-winding 的绕数。解释结果。取 $100$ 个等步长时，算法对 $\gamma_{10}$ 给出什么结果？为什么？
:::

::: exercise exr:lcor-lean-kernel {level=2 lean=true}
在 Lean 中证明：满足 $qx\bar q = x$ 的单位四元数 $q$，对所有四元数 $x$ 都成立，它就是 $1$ 或 $-1$。

```lean
import Mathlib.Algebra.Quaternion
import Mathlib.Basic.Real.Basic

open Quaternion

theorem kernel_conj (q : ℍ[ℝ]) (hq : normSq q = 1)
    (h : ∀ x : ℍ[ℝ], q * x * star q = x) : q = 1 ∨ q = -1 := by
  sorry
```
:::

::: lean exr:lcor-lean-kernel
:::
