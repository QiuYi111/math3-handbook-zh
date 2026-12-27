---
title: 练习
---

::: exercise exr:msk-swap-average {level=1}
让$C_2 = \{1, s\}$通过交换$s(x, y) = (y, x)$作用在$\mathbb{R}^2$上，设$W$是由$(1, 1)$生成的直线。

1. 求沿$(1, 2)$所定方向到$W$上的投影$\pi$。
2. 计算$\bar{\pi} = \frac{1}{2}(\pi + s\pi s)$，并验证它的核是由$(1, -1)$生成的直线。
:::

::: exercise exr:msk-nilpotent-f3 {level=1}
在$\mathbb{F}_3[C_3]$中，设$C_3 = \{1, g, g^2\}$，令$N = 1 + g + g^2$。证明$N^2 = 0$且$gN = N$。由此推出：在正则表示中，由$N$生成的直线没有不变补空间。
:::

::: exercise exr:msk-regular-invariants {level=1}
让$G$通过左乘作用在$k[G]$上。证明不变向量都是$N = \sum_g g$的倍数，不论特征如何。当$\operatorname{char} k \nmid |G|$时，求$\rho(e)$作用在$1$上的结果。
:::

::: exercise exr:msk-square-vertices {level=1}
让 $D_4$ 作用于正方形的 $4$ 顶点。计算每个 $8$ 元素的不动顶点数。利用这些结果求出顶点上的轨道数以及顶点有序对上的轨道数。推断出 $\mathbb{C}^4$ 是三个不等价不可约表示的和。
:::

::: exercise exr:msk-converse-augmentation {level=2}
让$\operatorname{char} k = p$除以$|G|$。扩张理想$I = \ker\varepsilon$是$\varepsilon(\sum_g a_g g) = \sum_g a_g$的核。通过证明$I$在$k[G]$中没有不变补空间来给出@prop:msk-converse的第二个证明。提示：补空间是一条上，其中每一个$g \in G$都作用为恒等变换。
:::

::: exercise exr:msk-invariants-dim {level=2}
在@prop:msk-invariants-dim周围补上两步。

1. 设$P$是有限维空间的一个投影。证明$V = \operatorname{im} P \oplus \ker P$，且$\operatorname{tr} P = \operatorname{rank} P$在$k$中成立。
2. 使用@eq:msk-hom-dim和@prop:msk-diagonalizable证明$\dim\operatorname{Hom}_G(V, W) = \dim\operatorname{Hom}_G(W, V)$在$\mathbb{C}$上成立。
:::

::: exercise exr:msk-diagonalizable {level=2}
给出@prop:msk-diagonalizable的第二个证明：把$\rho$化为酉形式，并使用 A2 第九章正规算子的谱定理。然后证明该结论在$\mathbb{F}_2$上的剪切变换和$\mathbb{R}$上旋转$120^\circ$的情形下不成立。
:::

::: exercise exr:msk-unitary-subgroup {level=2}
设$G$是$GL_n(\mathbb{C})$的一个有限子群。证明存在一个可逆的$P$，使得$PGP^{-1} \subseteq U(n)$为酉矩阵群。陈述并证明对于$GL_n(\mathbb{R})$的有限子群及正交群$O(n)$的相同事实。
:::

::: exercise exr:msk-integers {level=2}
设$\mathbb{Z}$通过$\rho(n) = \begin{pmatrix} 1 & n \\ 0 & 1 \end{pmatrix}$作用在$\mathbb{C}^2$上。

1. 验证$\rho$是一个表示，并找出所有不变直线。
2. 证明$\rho$不可完全约化，且不存在不变内积。
3. 证明@thm:msk-maschke中的哪一步失败了？
:::

::: exercise exr:msk-c2-reps {level=2}
设$\operatorname{char} k \neq 2$且$C_2 = \{1, g\}$。令$e_{\pm} = \frac{1}{2}(1 \pm g)$。

1. 证明 $e_+ + e_- = 1$、$e_+e_- = 0$ 和 $e_{\pm}^2 = e_{\pm}$。
2. 证明每一个表示 $V$ 都是 $V_+ \oplus V_-$，其中 $g$ 在 $V_{\pm}$ 上的作用为 $\pm 1$。
3. 证明$k[C_2] \cong k \times k$作为代数同构。
:::

::: exercise exr:msk-s4-complement {level=2 compute=true}
编写程序，构造$S_4$在$\mathbb{Q}^4$上的$24$个排列矩阵。令$\pi(x) = x_4(1, 1, 1, 1)$，即沿$e_1, e_2, e_3$张成的空间到$(1, 1, 1, 1)$所在直线的投影。对$\pi$在$S_4$上按@alg:msk-complement取平均，输出$\bar{\pi}$，并验证它的核是向量和为$0$的$V_0$空间。
:::

::: exercise exr:msk-lean {level=2 lean=true}
若模 `V` 是群代数 `MonoidAlgebra k G` 上的模，Mathlib 就给出了 Maschke 定理。假设条件 `NeZero (Nat.card G : k)` 表示 $|G| \neq 0$ 在 $k$ 中成立。用 `MonoidAlgebra.Submodule.exists_isCompl` 证明该命题。

```lean
import Mathlib

example {k G V : Type*} [Field k] [Group G] [Finite G] [NeZero (Nat.card G : k)]
    [AddCommGroup V] [Module (MonoidAlgebra k G) V] (p : Submodule (MonoidAlgebra k G) V) :
    ∃ q : Submodule (MonoidAlgebra k G) V, IsCompl p q := by
  sorry
```
:::

::: lean exr:msk-lean
:::

::: exercise exr:msk-regular-wedderburn {level=3}
给出 A6@thm:artw-sum-of-squares 中 @thm:msk-regular 的第二种证明。证明$M_n(\mathbb{C})$作为其自身的左模，是$n$个列空间$\mathbb{C}^n$的和。证明这$r$个因子的列空间不可约、两两不等价，并且每个不可约表示都是其中之一。
:::

::: exercise exr:msk-maschke-hom {level=3}
按 A6@exr:ssm-maschke1899的路线，用@sec:msk-averaging的语言证明 Maschke 定理。设$W \subseteq V$，并设$q : V \to W$线性，且$q|_W = \mathrm{id}_W$。

1. 证明限制映射$\operatorname{Hom}(V, W) \to \operatorname{End}(W)$是满射交错映射。
2. 将$\operatorname{Hom}(V, W)$的平均算子作用于$q$。证明结果是交错映射，在$W$上是恒等映射，并等于@eq:msk-average-projection中的$\bar{\pi}$。
:::

::: exercise exr:msk-multiplicity {level=3}
设$V$和$V'$是定义在$\mathbb{C}$上的表示，其不可约表示$W_i$的重数分别为$m_i$和$m'_i$。

1. 证明$\dim\operatorname{Hom}_G(V, V') = \sum_i m_im'_i$恒成立。
2. 证明 $V \cong V'$ 当且仅当 对所有 $i$ 成立 $\dim\operatorname{Hom}_G(W_i, V) = \dim\operatorname{Hom}_G(W_i, V')$。
3. 用次数表示$\dim\operatorname{End}_G(\mathbb{C}[G])$。
:::

::: exercise exr:msk-quadrics {level=3}
设$S_3$在次数为$2$的齐次多项式构成的$6$维空间中置换$x_1, x_2, x_3$。求迹、平凡表示、符号表示和平面表示的重数，以及每个同型分量的基。
:::

::: exercise exr:msk-maschke1899 {level=4 source=maschke1899}
Maschke 针对具有零系数块的矩阵陈述了他的定理。设$\rho(g) = \begin{pmatrix} A(g) & B(g) \\ 0 & D(g) \end{pmatrix}$是$\mathbb{C}$上的矩阵表示。

1. 证明$A$和$D$是表示，并且$B(gh) = A(g)B(h) + B(g)D(h)$。
2. 令$X = \frac{1}{|G|}\sum_h B(h)D(h)^{-1}$。证明$A(g)X - XD(g) = -B(g)$。
3. 由此推出$P = \begin{pmatrix} I & -X \\ 0 & I \end{pmatrix}$使每个$P\rho(g)P^{-1}$成为块对角。
:::

::: exercise exr:msk-weyl-compact {level=4 source=weyl1925}
设$T$为绝对值为$1$的复数圆群，设$\rho : T \to GL_n(\mathbb{C})$为连续函数。对于定义在$T$上的连续函数$f$，定义$\int f = \frac{1}{2\pi}\int_0^{2\pi} f(e^{i\theta})\,d\theta$。

1. 证明对每个$w \in T$，$\int f(zw)\,dz = \int f(z)\,dz$成立。
2. 用$\int$对内积取平均，可推得$\rho$是完全可约的。
3. 证明$T$的每个不可约连续表示次数都是$1$。
4. 解释为什么同样方法在@exr:msk-integers中不适用于$\mathbb{Z}$。
:::
