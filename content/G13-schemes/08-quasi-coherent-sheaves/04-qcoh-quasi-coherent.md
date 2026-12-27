---
title: 准相干层
---

## 每个点附近的生成元与关系

每个$A$-模都有生成元与关系。换句话说，它是自由模之间映射$A^{(J)} \to A^{(I)}$的余核。在每个点附近，我们以此作为好的模层的定义。

::: definition def:qcoh-quasi-coherent (准相干层)
设$X$是一个方案。在$X$上的**准相干层**是一个$\mathcal{O}_X$-模$\mathcal{F}$，满足如下性质：每个点都有一个开邻域$U$，使得存在正合列
$$ \mathcal{O}_U^{(J)} \longrightarrow \mathcal{O}_U^{(I)} \longrightarrow \mathcal{F}|_U \longrightarrow 0 $$ {#eq:qcoh-presentation}
其中$I$和$J$是集合，可以是有限的，也可以是无限的。
:::

::: lean def:qcoh-quasi-coherent
:::

局部自由层是准相干的，取$J = \varnothing$即可。在$\operatorname{Spec} A$上，层$\widetilde{M}$是准相干的：对$M$的生成元和关系应用@prop:qcoh-tilde-rules。

仿射方案上还有其他内容吗？首先是一个在整个空间上给出表示的情况。

::: lemma lem:qcoh-presented (全局表示) {lean="none: the proof is long and is left to a later pass"}
设 $X = \operatorname{Spec} A$，且设 $\mathcal{O}_X^{(J)} \to \mathcal{O}_X^{(I)} \to \mathcal{F} \to 0$为精确的。则 $\mathcal{F} \cong \widetilde{M}$对一个 $A$-模 $M$成立。
:::

::: proof
层$\mathcal{O}_X^{(I)}$对应模$A^{(I)}$。因此由@prop:qcoh-tilde-functor，第一个映射来自一个线性映射$u : A^{(J)} \to A^{(I)}$。设$M$是$u$的余核。由@prop:qcoh-tilde-rules的第1部分，层$\widetilde{M}$是第一个映射的余核。
:::

该定义仅在每个点附近给出这样的表示。下一个引理将其推广到整个空间。

::: lemma lem:qcoh-affine-extension (基本开集上的截面) {lean="none: the proof is long and is left to a later pass"}
设$X = \operatorname{Spec} A$，设$\mathcal{F}$是定义在$X$上的准相干层，且$f \in A$。

1. 设$s \in \Gamma(X, \mathcal{F})$，且$s|_{D(f)} = 0$。则$f^n s = 0$对某个$n \ge 0$成立。
2. 设$t \in \Gamma(D(f), \mathcal{F})$。则对某个$n \ge 0$，截面$f^n t$是$\mathcal{F}$在$X$上某截面的限制。
:::

::: proof
每个点都有一个邻域$D(g)$，包含在满足@eq:qcoh-presentation的集合$U$中。因为$X$是拟紧的，其中有限个，即$D(g_1), \dots, D(g_r)$，就覆盖$X$。对环$A_{g_i}$应用@lem:qcoh-presented，存在一个$A_{g_i}$-模$M_i$，使得$\mathcal{F}|_{D(g_i)}$是$M_i$的层。于是$\Gamma(D(g_i), \mathcal{F}) = M_i$和$\Gamma(D(fg_i), \mathcal{F}) = (M_i)_f$。

1. $s$的限制$s_i \in M_i$在$(M_i)_f$中变成$0$。所以$f^{n_i} s_i = 0$对某个$n_i$成立。令$n$为这$r$个数$n_i$中的最大者。则$f^n s$在所有$D(g_i)$上都是$0$，所以它是$0$。
2. $t$在$D(fg_i)$上的限制是$(M_i)_f$中的一个分式。因此存在一个公共的$n$，以及$m_i \in M_i$，满足$m_i|_{D(fg_i)} = f^n t|_{D(fg_i)}$。截面$m_i$和$m_j$在$D(g_i g_j)$上可能不同，但它们的差在$D(f g_i g_j)$上是$0$。对仿射方案$D(g_ig_j)$用第1部分，得到数$r_{ij}$，它在$D(g_ig_j)$上满足$f^{r_{ij}}(m_i - m_j) = 0$。令$r$为$r_{ij}$中的最大者。则截面$f^r m_i$可以粘合成$X$上的一个截面。它在$D(f)$上的限制是$f^{n + r} t$。
:::

::: theorem thm:qcoh-affine (仿射方案上的准相干层)
1. 设 $X = \operatorname{Spec} A$，且 $\mathcal{F}$ 在 $X$ 上是准相干的。在 $M = \Gamma(X, \mathcal{F})$ 下，典范态射 $\widetilde{M} \to \mathcal{F}$ 是同构。
2. 函子$M \mapsto \widetilde{M}$将$A$-模与$\operatorname{Spec} A$上的准相干层之间建立等价。函子$\mathcal{F} \mapsto \Gamma(X, \mathcal{F})$是它的逆。
3. 一个$\mathcal{O}_X$-模$\mathcal{F}$在方案$X$上是准相干的，当且仅当对每个仿射开集$U$和每个$f \in \mathcal{O}_X(U)$，对应的自然映射$\Gamma(U, \mathcal{F})_f \to \Gamma(U_f, \mathcal{F})$是双射。
:::

::: proof
1. 典范态射对应$M$在@eq:qcoh-tilde-hom中的恒等映射。在$D(f)$上，它是映射$M_f \to \Gamma(D(f), \mathcal{F})$，即$m/f^n \mapsto f^{-n}m|_{D(f)}$。由@lem:qcoh-affine-extension可知，它既单射又满射。集合$D(f)$构成一组基，因此该态射是同构。
2. 由@prop:qcoh-tilde-functor，该函子是全忠实的。由第1部分，每个准相干层都同构于一个层$\widetilde{M}$，且$M = \Gamma(X, \mathcal{F})$。
3. 如果$\mathcal{F}$是准相干的，则$\mathcal{F}|_U$也是准相干的，且第1部分给出了该条件。反之，该条件说明$\widetilde{M} \to \mathcal{F}|_U$在$M = \Gamma(U, \mathcal{F})$处对所有$D(f)$都是双射。因此，$\mathcal{F}|_U \cong \widetilde{M}$对每个仿射$U$都准相干。
:::

::: lean thm:qcoh-affine
:::

我们已知对于模而言的一个性质，也适用于仿射方案上的准相干层。其第一个应用是：全局截面在此处是精确的。

::: corollary cor:qcoh-sections-exact (定义在仿射开集上的截面) {lean="none: the proof is long and is left to a later pass"}
设$0 \to \mathcal{F}' \to \mathcal{F} \to \mathcal{F}'' \to 0$是定义在方案$X$上的准相干层的精确序列，且$U$是仿射开集。则
$$ 0 \to \Gamma(U, \mathcal{F}') \to \Gamma(U, \mathcal{F}) \to \Gamma(U, \mathcal{F}'') \to 0 $$ {#eq:qcoh-sections-exact}
是精确的。
:::

::: proof
在$U$上，该序列对应截面模构成的序列。由@prop:qcoh-tilde-rules的第1部分，两者同时正合或同时不正合。
:::

在非仿射的开集上，最后一个映射不必是满射。这一点可以在@sec:qcoh-proj中关于$\mathbb{P}^1$的问题里看到。

## 一个不是准相干的层

::: example ex:qcoh-dvr (两个点上的模)
设$A$是离散赋值环，分式域为$K$，一致化子为$\pi$。则$X = \operatorname{Spec} A$的开集为$\varnothing$、$\{\eta\} = D(\pi)$和$X$。因此，一个$\mathcal{O}_X$-模由一个$A$-模$M = \mathcal{F}(X)$、一个$K$上的向量空间$V = \mathcal{F}(\{\eta\})$，以及一个$A$-线性映射$\rho : M \to V$组成。每个这样的三元组都是一个层，因为$X$的覆盖都包含$X$本身。由@thm:qcoh-affine的第3部分，它准相干当且仅当$\rho$给出同构$M_\pi = M \otimes_A K \to V$。

所以$(A, K)$连同包含映射就是结构层，而$(K, K)$是$\widetilde{K}$。三元组$(A, 0)$不是准相干的，$(0, K)$也不是。这是@lem:qcoh-affine-extension中不成立的两种方式。在$(A, 0)$中，截面$1$在$D(\pi)$上为零，但没有任何$\pi^n \cdot 1$是$0$。在$(0, K)$中，没有$\pi^n \cdot 1$能从$D(\pi)$延拓到$X$。
:::

::: check chk:qcoh-quasi-coherent
1. 设 $A$ 是离散赋值环。把 @ex:qcoh-dvr 中态射 $(0, K) \to (A, K)$ 的核与余核描述为三元组。哪些层是拟凝聚的？
2. 设$X$是$\operatorname{Spec} A$与$\operatorname{Spec} B$的不相交并。什么是$X$上的准相干层？与$A \times B$上的模比较。
3. 常数层 $\underline{\mathbb{Z}}$ 在 $\operatorname{Spec}\mathbb{Z}$ 上是否是 $\mathcal{O}$-模？$\underline{\mathbb{Q}}$ 是否是准相干层？
4. @lem:qcoh-affine-extension的证明在何处用到有限多个集合$D(g_i)$覆盖$X$？
:::
