---
title: 练习
---

::: exercise exr:hadj-z6-z4 {level=1}
1. 求$\operatorname{Hom}_{\mathbb{Z}}(\mathbb{Z}/6, \mathbb{Z}/4)$，并列出它的映射。
2. 求$\operatorname{Hom}_{\mathbb{Z}}(\mathbb{Z}/12, \mathbb{Z}/18)$的阶，并找出一个生成它的映射。
3. 给出$\operatorname{Hom}_{\mathbb{Z}}(\mathbb{Z}/6, \mathbb{Q}/\mathbb{Z})$的一个生成元。
:::

::: exercise exr:hadj-q-q {level=1}
1. 证明每一个加法映射$f: \mathbb{Q} \to \mathbb{Q}$都是$x \mapsto qx$，具有$q = f(1)$，因此$\operatorname{End}_{\mathbb{Z}}(\mathbb{Q}) \cong \mathbb{Q}$作为环。
2. 证明 $\operatorname{Hom}_{\mathbb{Z}}(\mathbb{Z}/n, \mathbb{Q}) = 0$ 对于 $n \geq 1$，但 $\operatorname{Hom}_{\mathbb{Z}}(\mathbb{Q}, \mathbb{Q}/\mathbb{Z}) \neq 0$。
:::

::: exercise exr:hadj-dual-z3 {level=1}
设 $A = \mathbb{Z}^2 \oplus \mathbb{Z}/3$。

1. 给出$A^*$的一个基，并求$\operatorname{Hom}_{\mathbb{Z}}(A, \mathbb{Q}/\mathbb{Z})$。这两个群中，哪一个能看到直和项$\mathbb{Z}/3$？
2. 求$\operatorname{Hom}_{\mathbb{Z}}(A, \mathbb{Z}/3)$和$\operatorname{Hom}_{\mathbb{Z}}(A, \mathbb{Z}/2)$的阶。
:::

::: exercise exr:hadj-end-zn {level=2}
1. 证明$\operatorname{End}_{\mathbb{Z}}(\mathbb{Z}/n \oplus \mathbb{Z}/n) \cong M_2(\mathbb{Z}/n)$作为环同构。
2. 求$\mathbb{Z}/2 \oplus \mathbb{Z}/2$和$\mathbb{Z}/4 \oplus \mathbb{Z}/4$的自同构个数。
:::

::: exercise exr:hadj-diag-112 {level=2}
设$A = \operatorname{diag}(1, 1, 2)$是域$k$上的矩阵。

1. 求$A$的不变因子，并用@eq:hadj-commutant求与$A$交换的矩阵空间的维数。
2. 直接描述这些矩阵，并验证维数。
3. 哪些是关于$A$的多项式？
:::

::: exercise exr:hadj-nilpotent {level=2}
设$A$是幂零的，其若尔当块的大小为$p_1 \geq \dots \geq p_s$。

1. 证明与$A$可交换的矩阵构成一个维数为$\sum_{i, j} \min(p_i, p_j)$的空间。
2. 设$q_l$为具有$p_i \geq l$的$i$的数量。证明该维数为$\sum_l q_l^2$。
3. 用两种方法求若尔当块为$(3, 2, 1)$时的维数。
:::

::: exercise exr:hadj-compute {level=2 compute=true}
使用`examples/A6/hom`中的`EliminationDim`和`GcdDim`，或自己编写一个按@alg:hadj-commutant-dimension计算的程序。

1. 证明：特征多项式有$6$个不同根的$6 \times 6$矩阵，其交换子空间的维数为$6$。用随机整数矩阵验证此结论。
2. 设 $J = J_2(1) \oplus J_1(1) \oplus J_2(2) \oplus J_1(2)$，并设 $A = PJP^{-1}$，其中$P$是你自行选择的、行列式为$1$的整数矩阵。用两种方法求$A$的交换子空间的维数。
3. 对第2部分中的$A$以及$B = \operatorname{diag}(1, 1, 1, 2, 2, 2)$，用两种方法求$\dim \{X : XA = BX\}$。
:::

::: exercise exr:hadj-lean {level=2 lean=true}
在 Mathlib 中，对环同态`σ`而言，`TensorProduct.lift.equiv σ M N P`是双线性映射`M →ₗ[R] N →ₗ[R] P`与线性映射`M ⊗[R] N →ₗ[R] P`之间的同构。它在`m ⊗ₜ n`处的值由`TensorProduct.lift.equiv_apply`给出。证明：从$M \otimes_R N$出发的线性映射就是双线性映射，并且由$f$给出的映射把$m \otimes n$映到$f(m)(n)$。

```lean
open scoped TensorProduct

example (R M N P : Type*) [CommRing R] [AddCommGroup M] [AddCommGroup N] [AddCommGroup P]
    [Module R M] [Module R N] [Module R P] :
    (M →ₗ[R] N →ₗ[R] P) ≃ₗ[R] (M ⊗[R] N →ₗ[R] P) :=
  sorry

example (R M N P : Type*) [CommRing R] [AddCommGroup M] [AddCommGroup N] [AddCommGroup P]
    [Module R M] [Module R N] [Module R P] (f : M →ₗ[R] N →ₗ[R] P) (m : M) (n : N) :
    TensorProduct.lift.equiv (RingHom.id R) M N P f (m ⊗ₜ n) = f m n :=
  sorry
```
:::

::: exercise exr:hadj-finite-rank {level=3}
设$V$和$W$是域$k$上的向量空间，维数任意。

1. 证明@thm:hadj-dual-tensor中的$\theta: V^* \otimes W \to \operatorname{Hom}(V, W)$是一一映射，且它的像是所有有限秩映射构成的集合。
2. 证明$\theta$是满射，当且仅当$V$或$W$是有限维的。
:::

::: exercise exr:hadj-right-adjunction {level=3}
设$M$为右$R$-模，$N$为$(R, S)$-双模，$P$为右$S$-模（@def:lmod-right-module）。

1. 证明：$\operatorname{Hom}_S(N, P)$是右$R$-模，其作用是$(gr)(n) = g(rn)$。
2. 证明$\operatorname{Hom}_S(M \otimes_R N, P) \cong \operatorname{Hom}_R(M, \operatorname{Hom}_S(N, P))$是$f \mapsto \bigl(m \mapsto (n \mapsto f(m \otimes n))\bigr)$的同构。
3. 推导出 $- \otimes_R N$ 将右 $R$-模的精确序列 $M' \to M \to M'' \to 0$ 映射为精确序列，并保持直和。
:::

::: exercise exr:hadj-pontryagin {level=3}
对于有限阿贝尔群$A$，定义$\widehat{A} = \operatorname{Hom}_{\mathbb{Z}}(A, \mathbb{Q}/\mathbb{Z})$。

1. 证明 $\widehat{A} \cong A$。
2. 对$A$中的每一个$a \neq 0$，存在$\chi \in \widehat{A}$使得$\chi(a) \neq 0$成立。
3. 证明：$\mathrm{ev}: A \to \widehat{\widehat{A}}$、$\mathrm{ev}(a)(\chi) = \chi(a)$给出一个同构。对同态$f: A \to B$，令$\widehat{f}: \widehat{B} \to \widehat{A}$为$\chi \mapsto \chi f$。证明$\mathrm{ev}_B(f(a)) = \mathrm{ev}_A(a)\, \widehat{f}$，如同@prop:hadj-double-dual第1部分中的结论。
:::

::: exercise exr:hadj-frobenius1910 {level=4 source=frobenius1910}
弗罗贝尼乌斯计算了与给定矩阵可交换的矩阵@frobenius1910。设$A$是域$k$上的$n \times n$矩阵，其不变因子为$d_1 \mid \dots \mid d_s$。

1. 证明：$A$的交换子空间维数恰好为$n$当且仅当$s = 1$。
2. 设$k$是代数闭域，对每个特征值$\lambda$，设$A$的 Jordan 块大小为$p_1(\lambda), p_2(\lambda), \dots$。证明交换子空间的维数为$\sum_{\lambda} \sum_{i, j} \min\bigl(p_i(\lambda), p_j(\lambda)\bigr)$。
3. 设 $Y$ 与每一个与 $A$ 可交换的矩阵可交换。证明 $Y$ 是 $A$ 的多项式。
:::

::: exercise exr:hadj-kan1958 {level=4 source=kan1958}
坎证明了左伴随在同构意义下是唯一的[@kan1958]。本题证明@thm:hadj-adjunction中的伴随关系也具有这一性质。

1. 设$X$和$Y$是左$S$-模，设$\beta_P: \operatorname{Hom}_S(X, P) \to \operatorname{Hom}_S(Y, P)$为双射，每个左$S$-模$P$各有一个，且对每个$v: P \to P'$均有$\beta_{P'}(vf) = v\,\beta_P(f)$。证明：对$u = \beta_X(1_X)$有$\beta_P = u^*$，且$u: Y \to X$是同构。
2. 设$M$是$(S, R)$-双模，$N$是左$R$-模。设$T$是左$S$-模，且存在双射$\alpha_P: \operatorname{Hom}_S(T, P) \to \operatorname{Hom}_R(N, \operatorname{Hom}_S(M, P))$，使得$\alpha_{P'}(vf) = v_*\, \alpha_P(f)$。证明$T \cong M \otimes_R N$。
:::
