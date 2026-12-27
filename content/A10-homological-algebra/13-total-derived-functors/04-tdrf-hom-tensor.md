---
title: RHom 与导出张量积
---

## 导出 Hom

设$R$是一个环。用$\mathsf{K}(R)$和$\mathsf{D}(R)$表示左$R$-模复形的范畴。对复形$A$，函子$\operatorname{Hom}^\bullet_R(A, -)$保持移位和锥且不带符号，所以它是三角函子$\mathsf{K}(R) \to \mathsf{D}(\mathbb{Z})$。

::: definition def:tdrf-rhom (导出 Hom) {lean="none: Mathlib has no the derived Hom of complexes of modules"}
**导出 Hom** $\mathbf{R}\operatorname{Hom}_R(A, B)$是右变量上$\operatorname{Hom}^\bullet_R(A, -)$的总导出函子在$B$处的值。所以它是$\operatorname{Hom}^\bullet_R(A, I)$，其中$B \to I$是到 K-内射复形的拟同构。
:::

::: proposition prop:tdrf-rhom (两种计算方法) {lean="none: the statement uses the derived Hom of complexes of modules, which Mathlib does not have"}
1. $H^n(\mathbf{R}\operatorname{Hom}_R(A, B)) \cong \operatorname{Hom}_{\mathsf{D}(R)}(A, B[n])$。对模，这就是$\operatorname{Ext}^n_R(A, B)$。
2. 设$P \to A$是拟同构，且$P$是 K-投射的。则$\mathbf{R}\operatorname{Hom}_R(A, B) \cong \operatorname{Hom}^\bullet_R(P, B)$。所以$\mathbf{R}\operatorname{Hom}_R$是$\mathsf{D}(R)$上关于两个变量的函子。
:::

::: proof
1. 由@thm:chcx-hom-cohomology，左边是$\operatorname{Hom}_{\mathsf{K}(R)}(A, I[n])$。这等于$\operatorname{Hom}_{\mathsf{D}(R)}(A, I[n])$，因为$I$是 K-内射的。对模使用@thm:dcat-ext。
2. 映射$\operatorname{Hom}^\bullet_R(P, B) \to \operatorname{Hom}^\bullet_R(P, I) \leftarrow \operatorname{Hom}^\bullet_R(A, I)$是拟同构。它们的锥在移位后分别是$\operatorname{Hom}^\bullet_R(P, X)$和$\operatorname{Hom}^\bullet_R(Y, I)$，带有无环复形$X$和$Y$。
:::

## 导出张量积

设$A$是右$R$-模复形，$B$是左$R$-模复形。

::: lemma lem:tdrf-flat (K-投射复形是平坦的) {lean="none: the statement uses the tensor product of complexes, which Mathlib does not have"}
设$P$是 K-投射的右$R$-模复形，且$X$是左$R$-模的无环复形。则$P \otimes_R X$是无环的。左右互换时结论同样成立。
:::

::: proof
对阿贝尔群复形$C$，令$C^+ = \operatorname{Hom}^\bullet_{\mathbb{Z}}(C, \mathbb{Q}/\mathbb{Z})$。由于$\mathbb{Q}/\mathbb{Z}$是内射的，$H^n(C^+) \cong \operatorname{Hom}(H^{-n}(C), \mathbb{Q}/\mathbb{Z})$。只有当$H^{-n}(C) = 0$时，这才等于$0$。所以$C$无环当且仅当$C^+$无环。由@thm:chcx-adjunction的第1部分
$$ (P \otimes_R X)^+ \cong \operatorname{Hom}^\bullet_R(P, X^+) . $$
这里$X^+$是右$R$-模的无环复形，且$P$是 K-投射的，所以右边是无环的。对左$R$-模复形$P$，使用第2部分。
:::

::: definition def:tdrf-tensor (导出张量积) {lean="none: Mathlib has no the derived tensor product of complexes of modules"}
**导出张量积** $A \otimes^{\mathbf{L}}_R B$是$P \otimes_R B$，其中$P \to A$是从右$R$-模的 K-投射复形出发的拟同构。它是$- \otimes_R B$关于左变量的总导出函子在$A$处的值。
:::

由@prop:tdrf-classes，K-投射复形构成适配类。由@lem:tdrf-flat，若$P' \to B$是拟同构且$P'$是 K-投射的，则得到拟同构
$$ P \otimes_R B \leftarrow P \otimes_R P' \to A \otimes_R P' . $$ {#eq:tdrf-balance}
所以两边都可以分解，对模有$H^{-n}(A \otimes^{\mathbf{L}}_R B) = \operatorname{Tor}_n^R(A, B)$。这用一行由@thm:exto-tor-balance得出。

::: example ex:tdrf-four-six (两个循环群)
设 $A = \mathbb{Z}/4$ 和 $B = \mathbb{Z}/6$。在 $P = (\mathbb{Z} \xrightarrow{4} \mathbb{Z})$ 的度数 $-1$ 和 $0$ 处，导出张量积为 $\mathbb{Z}/6 \xrightarrow{4} \mathbb{Z}/6$。核为 $\{0, 3\}$，余核为 $\mathbb{Z}/2$。由 @thm:dcat-hereditary
$$ \mathbb{Z}/4 \otimes^{\mathbf{L}}_{\mathbb{Z}} \mathbb{Z}/6 \cong \mathbb{Z}/2 \oplus \mathbb{Z}/2[1] . $$
张量积$\mathbb{Z}/4 \otimes \mathbb{Z}/6 = \mathbb{Z}/2$只是它在次数$0$的上同调。
:::

::: example ex:tdrf-koszul (平面的原点)
设 $R = k[x, y]$，且 $x$ 和 $y$ 在 $k$ 上作用为 $0$。Koszul 复合物是 $k$ 的自由解析。经过 $k \otimes_R -$ 后，其所有边界映射均为 $0$。因此，它是一个向量空间复形。
$$ k \otimes^{\mathbf{L}}_R k \cong k \oplus k^2[1] \oplus k[2] . $$
普通的张量积只看到第一个分量（@cor:exto-koszul-tor）。
:::

::: algorithm alg:tdrf-tensor (整数上的导出张量积和导出 Hom)
有界复形 $A$ 和 $B$ 的有限生成自由群。输出：$A \otimes^{\mathbf{L}} B$ 和 $\mathbf{R}\operatorname{Hom}(A, B)$ 的上同调。

1. 用@alg:chcx-total形成$A \otimes B$和$\operatorname{Hom}^\bullet(A, B)$的矩阵。
2. 求@alg:chcx-cohomology的上同调。

要将一个可由有限生成群输入，取其具有两项的自由解析。
:::

## 伴随

::: theorem thm:tdrf-adjunction (导出伴随) {lean="none: the statement uses the derived tensor product of complexes of modules, which Mathlib does not have"}
设$R$和$S$为环，$M$为$(S, R)$-双模复流形，$N$为左$R$-模复流形，$P$为左$S$-模复流形。在$\mathsf{D}(\mathbb{Z})$中存在一个自然同构。
$$ \mathbf{R}\operatorname{Hom}_S(M \otimes^{\mathbf{L}}_R N, P) \cong \mathbf{R}\operatorname{Hom}_R(N, \mathbf{R}\operatorname{Hom}_S(M, P)) . $$ {#eq:tdrf-adjunction}
所以$M \otimes^{\mathbf{L}}_R -\colon \mathsf{D}(R) \to \mathsf{D}(S)$是$\mathbf{R}\operatorname{Hom}_S(M, -)$的左伴随。
:::

::: proof
选择一个同构 $N' \to N$ 与 $N'$ 具有 K-投射性质，$P \to I$ 与 $I$ 具有 K-单射性质。由 @eq:tdrf-balance 知，左 $S$-模的复形 $M \otimes_R N'$ 是 $M \otimes^{\mathbf{L}}_R N$。因此左边是 $\operatorname{Hom}^\bullet_S(M \otimes_R N', I)$。左 $R$-模的复形 $\operatorname{Hom}^\bullet_S(M, I)$，具有 $(rf)(m) = f(mr)$，是 $\mathbf{R}\operatorname{Hom}_S(M, P)$。由于 $N'$ 是 K-投射的，右边是 $\operatorname{Hom}^\bullet_R(N', \operatorname{Hom}^\bullet_S(M, I))$。两个复形通过该映射同构。
$$ \Phi(f)(y)(m) = (-1)^{|m||y|}f(m \otimes y) $$ {#eq:tdrf-adjunction-sign}
的@thm:chcx-adjunction。在$N'$和$I$中是自然的。度数为$0$的上同调由@prop:tdrf-rhom的第一部分给出相邻对。
:::

@fig:tdrf-adjunction展示了三个复合物的作用。

::: figure fig:tdrf-adjunction {fig=a10-tdrf-adjunction width=0.95}
伴随。双模$M$位于两个环之间。从$M \otimes^{\mathbf{L}}_R N$出发的态射等同于从$N$到复流形$\mathbf{R}\operatorname{Hom}_S(M, P)$的态射。仅$N$和$P$被解析，从未解析$M$。
:::

同样的论证适用于所有伴随对。

::: proposition prop:tdrf-adjoint-pair (导出伴随对) {lean="none: Mathlib has the adjunction of absolute derived functors, but not derived functors on the bounded above and bounded below derived categories of this form"}
设$F\colon \mathcal{A} \to \mathcal{B}$是$G$的左伴随。设$\mathcal{A}$有足够项目对象，且$\mathcal{B}$有足够射影对象。对$A$∈$\mathsf{D}^-(\mathcal{A})$及$B$∈$\mathsf{D}^+(\mathcal{B})$，存在自然同构。
$$ \operatorname{Hom}_{\mathsf{D}(\mathcal{B})}(\mathbf{L}F(A), B) \cong \operatorname{Hom}_{\mathsf{D}(\mathcal{A})}(A, \mathbf{R}G(B)) . $$ {#eq:tdrf-adjoint-pair}
:::

::: proof
取一个有上界的投射复流形$P \to A$和一个有下界的单射复流形$B \to J$。每一度的伴随是自然且可加的，因此保持微分和同伦。由此得到$\operatorname{Hom}_{\mathsf{K}(\mathcal{B})}(F(P), J) \cong \operatorname{Hom}_{\mathsf{K}(\mathcal{A})}(P, G(J))$。由@thm:dcat-injectives可知左边是$\mathsf{D}(\mathcal{B})$中的态射群。由@prop:dcat-hom结合@cor:resl-complex-projective可知右边是$\mathsf{D}(\mathcal{A})$中的态射群。
:::

::: check chk:tdrf-hom-tensor
1. 计算 $\mathbf{R}\operatorname{Hom}(\mathbb{Z}/4, \mathbb{Z}/6)$。
2. 设$C$是阿贝尔群的复。将$\mathbb{Z}/n \otimes^{\mathbf{L}}_{\mathbb{Z}} C$描述为一个锥。
3. 哪个符号在@eq:tdrf-adjunction-sign中包含$\Phi$，如果$M$是度数为$0$的双模？
:::
