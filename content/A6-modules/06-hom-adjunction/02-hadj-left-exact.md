---
title: 左精确性
---

## 一个例子用两种方法

将$\operatorname{Hom}_{\mathbb{Z}}(\mathbb{Z}/2, -)$作用于@ex:exsq-two的正合序列$0 \to \mathbb{Z} \xrightarrow{2} \mathbb{Z} \xrightarrow{\pi} \mathbb{Z}/2 \to 0$。由@prop:hadj-cyclic-hom，$\operatorname{Hom}(\mathbb{Z}/2, \mathbb{Z}) = 0$且$\operatorname{Hom}(\mathbb{Z}/2, \mathbb{Z}/2) \cong \mathbb{Z}/2$。新的序列是
$$ 0 \to 0 \to 0 \to \mathbb{Z}/2 \to 0 , $$
这个序列除在$\mathbb{Z}/2$处外都正合：$\mathbb{Z}/2$的恒等映射不能穿过$\pi$分解。

现在应用$\operatorname{Hom}_{\mathbb{Z}}(-, \mathbb{Z})$。箭头方向反转，且$\operatorname{Hom}(\mathbb{Z}, \mathbb{Z}) \cong \mathbb{Z}$被$h \mapsto h(1)$除。映射$2^*$将$h$映射到$h \circ 2 = 2h$，因此新的序列是
$$ 0 \to \operatorname{Hom}(\mathbb{Z}/2, \mathbb{Z}) = 0 \to \mathbb{Z} \xrightarrow{2} \mathbb{Z} \to 0 , $$
这个序列除最后的$\mathbb{Z}$处外都正合。@fig:hadj-left-exact展示了两种结果。在每种情况下，前两处保持正合，第三处不正合。

::: figure fig:hadj-left-exact {fig=a6-hadj-left-exact width=0.95}
序列$0 \to \mathbb{Z} \xrightarrow{2} \mathbb{Z} \to \mathbb{Z}/2 \to 0$经过两次操作后的情况。上方：作用$\operatorname{Hom}(\mathbb{Z}/2, -)$后，群为$0$、$0$和$\mathbb{Z}/2$，最后一个映入$\mathbb{Z}/2$的映射不是满射。下方：作用$\operatorname{Hom}(-, \mathbb{Z})$后，箭头反向，群为$0$、$\mathbb{Z}$和$\mathbb{Z}$，乘以$2$不能得到奇数。正合性失效的位置已标出。
:::

::: theorem thm:hadj-left-exact (Hom是左正合的)
设$M$和$N$是左$R$-模。

1. 若$0 \to A \xrightarrow{f} B \xrightarrow{g} C$正合，则$0 \to \operatorname{Hom}_R(M, A) \xrightarrow{f_*} \operatorname{Hom}_R(M, B) \xrightarrow{g_*} \operatorname{Hom}_R(M, C)$正合。
2. 若$A \xrightarrow{f} B \xrightarrow{g} C \to 0$正合，则$0 \to \operatorname{Hom}_R(C, N) \xrightarrow{g^*} \operatorname{Hom}_R(B, N) \xrightarrow{f^*} \operatorname{Hom}_R(A, N)$正合。
:::

::: proof
1. 若$fh = 0$，则$h = 0$，因为$f$是单射。接下来，$g_* f_* = (gf)_* = 0$。设$h: M \to B$且$gh = 0$。则$h(M) \subseteq \ker g = f(A)$。由于$f$是从$A$到$f(A)$的双射，$h' = f^{-1}h$是$R$-线性映射$M \to A$，且$fh' = h$。

2. 若$hg = 0$，则$h = 0$，因为$g$是满射。接下来，$f^* g^* = (gf)^* = 0$。设$h: B \to N$且$hf = 0$。则$h$在$f(A) = \ker g$上是$0$。由@thm:modh-isomorphism-theorems，$g$诱导同构$\bar g: B/\ker g \to C$，且$h$诱导$\bar h: B/\ker g \to N$。因此$h = h'g$，其中$h' = \bar h \bar g^{-1}$。
:::

::: lean thm:hadj-left-exact
:::

换句话说，$\operatorname{Hom}(M, -)$保持核，而$\operatorname{Hom}(-, N)$把余核变成核。这个例子表明，$\operatorname{Hom}(M, -)$不必保持满射，$\operatorname{Hom}(-, N)$也不必把单射变成满射。

## 投射模

投射模的定义（@def:proj-projective）说：对每个满射$p: B \to C$，映射$p_*: \operatorname{Hom}(P, B) \to \operatorname{Hom}(P, C)$都是满射。结合@thm:hadj-left-exact，这就是关于正合序列的一个陈述。

::: theorem thm:hadj-projective (用Hom刻画射影性)
对于一个左 $R$-模 $P$，下列条件等价。

1. $P$是投射模。
2. 对每个满同态$p: B \to C$，映射$p_*: \operatorname{Hom}_R(P, B) \to \operatorname{Hom}_R(P, C)$是满射。
3. 对于每一个短正合序列$0 \to A \to B \to C \to 0$，序列$0 \to \operatorname{Hom}_R(P, A) \to \operatorname{Hom}_R(P, B) \to \operatorname{Hom}_R(P, C) \to 0$是正合的。
:::

::: proof
对$f \in \operatorname{Hom}(P, C)$，满足$pg = f$的映射$g$是$\operatorname{Hom}(P, B)$中满足$p_*(g) = f$的元素。所以2就是@def:proj-projective。由@thm:hadj-left-exact，2推出3。反过来，对满射$p: B \to C$，序列$0 \to \ker p \to B \to C \to 0$正合，而3使$p_*$为满射。
:::

::: lean thm:hadj-projective
:::

在@thm:hadj-projective中，第2项是@def:proj-projective的提升性质，第3项是新的。所以结合@thm:proj-equivalent的四种形式，现在共有五种投射性的形式。上面的例子再次表明，$\mathbb{Z}/2$不是$\mathbb{Z}$上的投射模。在$\mathbb{Z}/6$上，$\mathbb{Z}/2$是投射模（@prop:proj-crt-summands）。对满射$\mathbb{Z}/6 \to \mathbb{Z}/2$，@prop:hadj-cyclic-hom给出$\operatorname{Hom}_{\mathbb{Z}/6}(\mathbb{Z}/2, \mathbb{Z}/6) \cong \{0, 3\}$和$\operatorname{Hom}_{\mathbb{Z}/6}(\mathbb{Z}/2, \mathbb{Z}/2) \cong \mathbb{Z}/2$，该映射把$3$映到$1$，因此是满射。第七章研究使$\operatorname{Hom}(-, N)$保持正合序列的模$N$，即内射模。

::: check chk:hadj-left-exact
1. 将$\operatorname{Hom}_{\mathbb{Z}}(\mathbb{Z}/3, -)$作用于$0 \to \mathbb{Z} \xrightarrow{3} \mathbb{Z} \to \mathbb{Z}/3 \to 0$。正合性在哪里失效？
2. 将$\operatorname{Hom}_{\mathbb{Z}}(-, \mathbb{Q})$作用于$0 \to \mathbb{Z} \xrightarrow{2} \mathbb{Z} \to \mathbb{Z}/2 \to 0$。结果正合吗？
3. 设$p: \mathbb{Z} \to \mathbb{Z}/4$为约化映射。证明$p_*: \operatorname{Hom}(\mathbb{Z}/2, \mathbb{Z}) \to \operatorname{Hom}(\mathbb{Z}/2, \mathbb{Z}/4)$不是满射。
:::
