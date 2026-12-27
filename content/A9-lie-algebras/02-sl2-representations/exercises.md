---
title: 练习
---

所有模都是在$\mathfrak{sl}_2(\mathbb{C})$上的，且维数有限，除非题目另有说明。

::: exercise exr:sltw-v3-matrices {level=1}
写出$e$、$h$和$f$在$V(3)$中的标准基下的矩阵。用它们验证$[e, f] = h$。
:::

::: exercise exr:sltw-weights-of-tensor {level=1}
求 $V(2) \otimes V(1)$ 的权重及其重数。其中包含哪些不可约模？
:::

::: exercise exr:sltw-adjoint {level=1}
从共轭模块$\mathfrak{sl}_2$的原始向量$v_0 = e$出发。如同@thm:sltw-classification中所述，计算$v_1$和$v_2$，并给出从$V(2)$到共轭模块的同构映射。
:::

::: exercise exr:sltw-read-multiplicities {level=1}
一个模在$\lambda \ge 5$时，重数依次为$n_0 = 3$、$n_1 = 2$、$n_2 = 2$、$n_3 = 2$、$n_4 = 1$和$n_\lambda = 0$。求它的不可约分量和维数。
:::

::: exercise exr:sltw-commutation {level=2}
本题与@lem:sltw-commutation类似。

1. 证明$[h, e^k] = 2ke^k$和$[f, e^k] = -ke^{k-1}(h + k - 1)$对$k \ge 1$在每个模上都成立：把$f$一次移过一个因子$e$。
2. 设$v$为权值为$\lambda$的原始向量。求标量$s$，满足$e^kf^kv = sv$。
:::

::: exercise exr:sltw-c-scalar {level=2}
不用舒尔引理证明@prop:sltw-c-scalar：对@eq:sltw-action中每个标准基向量计算$cv_i$。然后求$c$在$V(m)$上的迹。
:::

::: exercise exr:sltw-count {level=2}
设$V$为一个模。给出另一种证明@cor:sltw-count的方法，该方法通过计数原始向量来完成。

1. 证明$V$的不可约分量个数为$\dim \ker e$。
2. 证明对于每一个整数$\lambda \ge -1$，$e : V_\lambda \to V_{\lambda+2}$是满射的。
3. 推导出 $\dim \ker e = \dim V_0 + \dim V_1$。
:::

::: exercise exr:sltw-square-of-v2 {level=2}
1. 证明 $S^2V(2) \cong V(4) \oplus V(0)$ 和 $\Lambda^2V(2) \cong V(2)$。
2. 求$S^2V(2)$中权值为$0$的原始向量。如果把$v_0, v_1, v_2$看作二次多项式的系数，你在哪里见过这个表达式？
:::

::: exercise exr:sltw-sl3 {level=2}
再次证明@prop:sltw-sl3-restrictions，不借助第2.7节。

1. 设$u_1, \dots, u_r$是模$V$中线性无关的原始向量。证明它们生成的子模之和是直和。
2. 在$\mathfrak{sl}_3$中找出两组三元组的线性无关的原始向量，并求出它们的维数之和。
:::

::: exercise exr:sltw-dual {level=2}
设$\varphi_0, \dots, \varphi_m$是$V(m)$的标准基的对偶基。计算$e$、$h$和$f$在$\varphi_i$上的作用（$V(m)^*$）。然后找到一个同构$V(m) \to V(m)^*$。
:::

::: exercise exr:sltw-triple-product {level=2 compute=true}
用@alg:sltw-decompose把$V(4) \otimes V(3) \otimes V(2)$分解为不可约模。检查维数，并用@cor:sltw-count检查个数。
:::

::: exercise exr:sltw-lean {level=2 lean=true}
在 Mathlib 中，`IsSl2Triple h e f`是一个 sl₂-三元组，而`t.HasPrimitiveVectorWith v μ`说明$v$是权为$\mu$的原始向量。证明$\mu$是自然数。

```lean
import Mathlib.Algebra.Lie.Sl2

example (K L V : Type*) [Field K] [CharZero K] [LieRing L] [LieAlgebra K L]
    [AddCommGroup V] [Module K V] [LieRingModule L V] [LieModule K L V]
    [FiniteDimensional K V] {h e f : L} (t : IsSl2Triple h e f) (v : V) (μ : K)
    (P : t.HasPrimitiveVectorWith v μ) : ∃ n : ℕ, μ = n := by
  sorry
```
:::

::: exercise exr:sltw-clebsch-gordan-vectors {level=3}
用原始向量重新证明@thm:sltw-clebsch-gordan，不借助第2.7节。设$m \ge n \ge 0$，令$v_i$和$w_j$为标准基。

1. 对于$0 \le s \le n$，找出所有$u_s = \sum_{i=0}^{s} c_i\, v_i \otimes w_{s-i}$满足$eu_s = 0$。
2. 证明$u_0, \dots, u_n$生成的子模之和是直和，并且等于$V(m) \otimes V(n)$。
3. 为$V(3) \otimes V(2)$写出$u_1$。
:::

::: exercise exr:sltw-second-proof {level=3}
用第5章的方法证明@prop:sltw-complete-reducibility。设$W$是$V$的子模。

1. 设$W$不可约，且$\dim V = \dim W + 1$。证明$W$有补空间。提示：如果$W \not\cong V(0)$，用$c$。
2. 对每个满足$\dim V = \dim W + 1$的子模$W$，证明同样的结论；对$\dim W$用归纳法。
3. 对任意$W \ne 0$，让$\mathfrak{sl}_2$按$(z\varphi)(v) = z\varphi(v) - \varphi(zv)$作用于线性映射$V \to W$。把第2部分用于在$W$上取标量值的映射，求$W$的补空间。
:::

::: exercise exr:sltw-char-three {level=3}
设$K$是特征为$3$的域，$V$是$x$和$y$在$\mathfrak{sl}_2(K)$上的三次多项式模。

1. 证明$T = \langle x^3, y^3 \rangle$不存在是子模的补。因此$V$不是半单的。
2. 求$V$的所有子模。
:::

::: exercise exr:sltw-verma {level=3}
设$M_\lambda$是$\lambda \in \mathbb{C}$的模@prop:sltw-infinite。

1. 证明$c$在$M_\lambda$上是标量$\lambda(\lambda + 2)/2$。
2. 设$m \ge 0$为整数。证明$N = \langle v_{m+1}, v_{m+2}, \dots \rangle$是$M_m$除$0$和$M_m$外唯一的子模，并且$N \cong M_{-m-2}$。
3. 证明当$\lambda \ne \mu$时，$M_\lambda$和$M_\mu$不同构。其中哪些具有相同的标量$c$？
:::

::: exercise exr:sltw-partitions-in-a-box {level=4 source=stanley1980}
让$f$按如下方式作用于乘积$v_\pi$（属于$S^aV(b)$）：$\pi$遍历至多有$a$个部分、每个部分至多为$b$的划分。设$P_s$为其中大小为$s$的那些构成的集合，$p(s)$为其元素个数。

1. 证明$fv_\pi$是$v_{\pi'}$在正整数系数下的和，求和范围为$\pi'$，其图示是$\pi$多一个单元格的图示。求出这些系数。
2. 设$2s < ab$。证明$f$在$v_\pi$（$\pi \in P_s$）的张成空间上是单射。因此$p(s) \le p(s + 1)$。
3. 由此推出：当$2s < ab$时，存在单射$P_s \to P_{s+1}$，它给每个划分加一个格子。
4. 证明盒中划分的反链至多有$p(\lfloor ab/2 \rfloor)$个元素。
:::

::: exercise exr:sltw-spin {level=4 source=hall2015}
设$\mathfrak{su}_2$为复$2 \times 2$矩阵$z$的实李代数，满足$z^* = -z$且迹为$0$，其基为$u_1, u_2, u_3$的@exr:lalg-su2。物理中使用$J_k = iu_k$。

1. 证明：一个带有复线性映射$\mathfrak{su}_2$作用的复向量空间，就是一个$\mathfrak{sl}_2(\mathbb{C})$上的模。由此推出：$\mathfrak{su}_2$在每个维数$2j + 1$（$j = 0, \tfrac12, 1, \tfrac32, \dots$）上都有一个不可约复模。数$j$称为自旋。
2. 证明$J_3 = \tfrac12 h$和$J_1^2 + J_2^2 + J_3^2 = \tfrac12 c$。求自旋$j$的本征值。
3. 两个自旋为$\tfrac12$的粒子，其态空间为$V(1) \otimes V(1)$。总自旋有哪些可能？
4. 证明$e^{2\pi u_3}$在$V(m)$上的作用为$(-1)^m$。转一整圈对自旋为$\tfrac12$的粒子有什么影响？
:::
