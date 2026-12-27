---
title: 正合序列与正合函子
---

本节定义阿贝尔范畴中的正合序列，以及保持它们的函子。函子可以保持左正合、右正合或两边都正合。Hom函子是左正合的，但不一定右正合。右伴随函子是左正合的，左伴随函子是右正合的。

## 正合序列

设$\mathcal{A}$是阿贝尔范畴，且$f \colon A \to B$和$g \colon B \to C$满足$g f = 0$。由@thm:abc-coimage-image，$f = i e$，其中$i \colon \operatorname{im} f \to B$是像，且$e = \bar f q$是满态射。于是$g i e = 0$，从而$g i = 0$，且$i$通过核$j \colon \ker g \to B$分解为$i = j w$。序列$A \to B \to C$在$B$处正合，当且仅当$w$是同构，即当且仅当$i$是$g$的核。由多个态射组成的序列正合，是指它在每个中间对象处都正合。在$\mathsf{Mod}_R$中，这表示$f(A) = \ker g$；对向量空间来说，这就是A2中的正合序列（@def:quo-exact-sequence）。

短正合序列是指正合序列$0 \to A \xrightarrow{f} B \xrightarrow{g} C \to 0$。在$A$处正合说明$f$是单态射，在$C$处正合说明$g$是满态射，于是$B$处的正合说明$f$是$g$的核。由@def:abc-abelian的条件3，$g$也是$f$的余核。同样地，$0 \to A \to B \to C$正合当且仅当$A \to B$是$B \to C$的核，而$A \to B \to C \to 0$正合当且仅当$B \to C$是$A \to B$的余核。下面给出三个例子。

1. *有限阿贝尔群。* @fig:abc-exact显示了$0 \to \mathbb{Z}/4 \to \mathbb{Z}/12 \to \mathbb{Z}/3 \to 0$以及两个外群为$\mathbb{Z}/2$的序列。在有限群的短正合序列$|B| = |A| \, |C|$中，因为$C \cong B / f(A)$。
2. *向量空间。* 在$\mathsf{Vect}_K$中，每一个短正合序列都分裂：$B \cong A \oplus C$（@prop:quo-split）。
3. *分裂序列。* 对于模$A$和$C$，序列$0 \to A \xrightarrow{i_1} A \oplus C \xrightarrow{p_2} C \to 0$正合。A4（@def:modh-split）中的分裂正合序列就是与它同构的序列（@thm:modh-split）。序列$0 \to \mathbb{Z}/2 \to \mathbb{Z}/4 \to \mathbb{Z}/2 \to 0$不分裂，因为$\mathbb{Z}/4 \not\cong \mathbb{Z}/2 \oplus \mathbb{Z}/2$。

这个程序包通过列出核与像来检验有限阿贝尔群之间映射序列的正合性。

::: algorithm alg:abc-exact (有限阿贝尔群序列的正合性)
1. 对每一对相邻映射$f_k \colon A_k \to A_{k + 1}$、$f_{k + 1} \colon A_{k + 1} \to A_{k + 2}$
2. | 设 $I = \{f_k(x) : x \in A_k\}$ 和 $N = \{y \in A_{k + 1} : f_{k + 1}(y) = 0\}$
3. | 若 $I \ne N$，返回 false
4. 返回 true
:::

::: lean alg:abc-exact
:::

第二步对$A_k$的$|A_k|$个元素应用$f_k$，对$A_{k + 1}$的$|A_{k + 1}|$个元素应用$f_{k + 1}$。所以代价是$O(|A_1| + \dots + |A_m|)$次矩阵求值。短正合序列还需要$f_1$是单态射、$f_m$是满态射，这由方法`IsMono`和`IsEpi`检验。下面是循环。

```go file=examples/F6/abelian/abelian.go region=exact
for k := 0; k+1 < len(fs); k++ {
    f, g := fs[k], fs[k+1]
    if !equalSets(f.Image(), g.Kernel()) { // im f = ker g in A_{k+1}
        return false
    }
}
```

## 正合函子

加法函子把零态射送为零态射，所以它把满足$g f = 0$的序列送为满足$F(g) F(f) = 0$的序列。但它不一定保持正合性。

::: definition def:abc-exact-functor (正合函子)
设$F \colon \mathcal{A} \to \mathcal{B}$是阿贝尔范畴之间的加法函子。如果对$\mathcal{A}$的每个短正合序列$0 \to A \to B \to C \to 0$，序列$0 \to F(A) \to F(B) \to F(C)$都正合，就称$F$是**左正合函子**。如果对每个这样的序列，$F(A) \to F(B) \to F(C) \to 0$都正合，就称它是**右正合函子**。如果它既是左正合又是右正合，即把短正合序列送为短正合序列，就称它是**正合函子**。
:::

::: lean def:abc-exact-functor
:::

左正合函子把每个正合序列$0 \to A \to B \to C$送为正合序列。事实上，$A \to B \to \operatorname{im}(B \to C) \to 0$是短正合序列，且$\operatorname{im}(B \to C) \to C$是单态射。左正合函子保持单态射，情形$0 \to A \to B \to B/A \to 0$说明了这一点。所以$F(\operatorname{im}) \to F(C)$是单态射，且$F(B) \to F(C)$的核是$F(A)$。因此，函子左正合当且仅当它保持核。对偶地，函子右正合当且仅当它保持余核。

::: theorem thm:abc-hom-left-exact (Hom-函子是左精确的)
设$\mathcal{A}$是阿贝尔范畴，$X$是它的一个对象。若$0 \to A \xrightarrow{f} B \xrightarrow{g} C$正合，则
$$ 0 \to \operatorname{Hom}(X, A) \xrightarrow{f_\ast} \operatorname{Hom}(X, B) \xrightarrow{g_\ast} \operatorname{Hom}(X, C) $$
是阿贝尔群的短正合序列，其中$f_\ast(h) = f h$。若$A \xrightarrow{f} B \xrightarrow{g} C \to 0$正合，则$0 \to \operatorname{Hom}(C, X) \xrightarrow{g^\ast} \operatorname{Hom}(B, X) \xrightarrow{f^\ast} \operatorname{Hom}(A, X)$正合，其中$g^\ast(h) = h g$。所以$\operatorname{Hom}(X, -) \colon \mathcal{A} \to \mathsf{Ab}$和$\operatorname{Hom}(-, X) \colon \mathcal{A}^{\mathrm{op}} \to \mathsf{Ab}$是左正合的。
:::

::: proof
映射 $f_\ast$ 和 $g_\ast$ 由双线性性是同态。由于 $f$ 是单射，$f h = f h'$ 给出 $h = h'$，因此 $f_\ast$ 是单射。由于 $g f = 0$ 和 $g_\ast f_\ast = 0$，所以 $f_\ast$ 的像包含在 $g_\ast$ 的核中。令 $h \colon X \to B$ 与 $g h = 0$。态射 $f$ 是 $g$ 的核，因此对某个 $u \colon X \to A$ 有 $h = f u$，且 $h = f_\ast(u)$。所以 $g_\ast$ 的核包含在 $f_\ast$ 的像中，序列是正合的。

第二个陈述是第一个陈述在阿贝尔范畴 $\mathcal{A}^{\mathrm{op}}$ 中的情形，其中 $C \to B \to A \to 0$ 变为 $0 \to C \to B \to A$，且 $\operatorname{Hom}_{\mathcal{A}^{\mathrm{op}}}(X, -) = \operatorname{Hom}_{\mathcal{A}}(-, X)$。这就是对偶原理（@thm:cat-duality）。
:::

::: lean thm:abc-hom-left-exact
:::

证明来自核的泛性质，作用于 $\operatorname{Hom}(X, B)$ 的元素。它也可由 @thm:lim-hom-preserves 推出，因为核是一个极限。函子 $\operatorname{Hom}(X, -)$ 不一定是右正合的。@fig:abc-left-exact 将 $\operatorname{Hom}(\mathbb{Z}/2, -)$ 应用于一个短正合序列，而 @exr:abc-hom-not-right-exact 检验细节。

::: figure fig:abc-left-exact {fig=f6-abc-left-exact width=0.9}
函子 $\operatorname{Hom}(\mathbb{Z}/2, -)$ 保持 $0 \to \mathbb{Z} \to \mathbb{Z} \to \mathbb{Z}/2 \to 0$ 左端的正合性，但不保持右端的正合性。左：$0 \to \mathbb{Z} \to \mathbb{Z} \to \mathbb{Z}/2 \to 0$ 是短正合序列，映射为 $2$ 和模 $2$ 的约化。右：它在 $\operatorname{Hom}(\mathbb{Z}/2, -)$ 下的像是 $0 \to 0 \to 0 \to \mathbb{Z}/2 \to 0$，因为映射 $\mathbb{Z}/2 \to A$ 是 $A$ 中的元素 $a$，且 $2a = 0$。序列 $0 \to 0 \to 0 \to \mathbb{Z}/2$ 是正合的，但映射 $0 \to \mathbb{Z}/2$ 不是满射。程序在从 $-50$ 到 $50$ 的整数中、在 $\mathbb{Z}$ 中以及 $\mathbb{Z}/2$ 中找出满足 $2a = 0$ 的元素 $a$，并验证最后一个映射的像有 $2$ 个元素中的 $1$ 个。
:::

## 伴随与正合性

::: proposition prop:abc-adjoint-exact (伴随函子在单侧是正合的)
设 $F \colon \mathcal{A} \to \mathcal{B}$ 和 $G \colon \mathcal{B} \to \mathcal{A}$ 是阿贝尔范畴之间的加法函子，且 $F \dashv G$。则 $G$ 是左正合的，$F$ 是右正合的。
:::

::: proof
函子 $G$ 是右伴随函子，因此保持所有极限（@thm:adj-preserves-limits）。$g \colon B \to C$ 的核是 $g$ 与 $0$ 的等化子，且 $G(0) = 0$。所以 $G$ 将 $g$ 的核映为 $G(g)$ 的核。若 $0 \to A \to B \to C$ 是正合的，则 $A \to B$ 是 $B \to C$ 的核。因此 $G(A) \to G(B)$ 是 $G(B) \to G(C)$ 的核，且 $0 \to G(A) \to G(B) \to G(C)$ 是正合的。关于 $F$ 的陈述是对偶的，@exr:abc-prove-adjoint 将其写出。
:::

::: lean prop:abc-adjoint-exact
:::

下面给出三个实例。

1. *张量与 Hom。* 在 $\mathsf{Ab}$ 上，$- \otimes B \dashv \operatorname{Hom}(B, -)$（@exr:adj-kan）。因此 $- \otimes B$ 是右正合的，$\operatorname{Hom}(B, -)$ 是左正合的，正如 @thm:abc-hom-left-exact 也表明的那样。将函子 $- \otimes \mathbb{Z}/2$ 应用于 $0 \to \mathbb{Z} \xrightarrow{2} \mathbb{Z} \to \mathbb{Z}/2 \to 0$，得到 $\mathbb{Z}/2 \xrightarrow{0} \mathbb{Z}/2 \to \mathbb{Z}/2 \to 0$。这是正合的，但第一个映射不是单射，所以 $- \otimes \mathbb{Z}/2$ 不是左正合的。
2. *模 $2$ 的约化。* 从 $\mathsf{Ab}$ 到 $\mathsf{Vect}_{\mathbb{F}_2}$ 的函子 $A \mapsto A/2A$ 是包含函子的左伴随，因为从 $A$ 到满足 $2V = 0$ 的群 $V$ 的每个同态在 $2A$ 上为零。因此它是右正合的。它同构于 $- \otimes \mathbb{Z}/2$，而第一个实例表明它不是左正合的。
3. *遗忘标量。* 遗忘函子 $U \colon \mathsf{Mod}_R \to \mathsf{Ab}$ 有左伴随 $A \mapsto R \otimes A$ 和右伴随 $A \mapsto \operatorname{Hom}(R, A)$。因此 $U$ 既是左正合的又是右正合的，所以是正合的。这与直接验证一致：模的核和像是其群的核和像。

阿贝尔范畴之间的等价是正合的，因为它是左伴随也是右伴随。@prop:eqv-ab-zmod 的函子 $\mathsf{Ab} \to \mathsf{Mod}_{\mathbb{Z}}$ 是一个实例。@sec:abc-embedding 末尾的链接部分指出 $P$ 中满足 $\operatorname{Hom}(P, -)$ 为知正合的模。

::: check chk:abc-exact
1. $0 \to \mathbb{Z}/3 \xrightarrow{4} \mathbb{Z}/12 \xrightarrow{1} \mathbb{Z}/4 \to 0$ 是否正合？这里 $4$ 表示 $x \mapsto 4x$，而 $1$ 是模 $4$ 的约化。
2. 将 $\operatorname{Hom}(\mathbb{Z}/3, -)$ 应用于第 1 题中的序列。结果在右端是否正合？
3. $A \mapsto A \oplus A$ 在 $\mathsf{Ab}$ 上是精确的吗？
:::
