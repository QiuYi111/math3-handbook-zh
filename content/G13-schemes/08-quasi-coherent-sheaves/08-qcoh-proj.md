---
title: 射影空间上的层
---

## 一个分次模的层

在$\operatorname{Spec} A$上，一个模给出一个层。在射影空间上，一个分次模也如此。设$A$为任意环，$n \ge 0$，以及$S = A[x_0, \dots, x_n]$，按次数分次。我们记作$\mathbb{P} = \mathbb{P}^n_A$。由@def:schm-projective-space可知，它由仿射方案$U_i = \operatorname{Spec} A_i$粘合而成，其中$A_i = A[x_0/x_i, \dots, x_n/x_i]$是$S_{x_i}$中次数为$0$的元素构成的环。

在A7中，分次模有次数$n \ge 0$（@def:hsam-graded-module）。这里我们允许负次数。一个*分次$S$-模*是一个$S$-模，带有分解$M = \bigoplus_{d \in \mathbb{Z}} M_d$，使得$S_e M_d \subseteq M_{d + e}$。A7中的模满足$M_d = 0$，对$d < 0$成立。对$e \in \mathbb{Z}$，*移位模*$M(e)$是$M$，其新次数为$M(e)_d = M_{d + e}$。

对于次数为$e \geq 1$的齐次元素$f \in S$，模$M_f$在$S_f$上是分次的：分数$m/f^r$带有$m \in M_d$，其次数为$d - re$。我们记$M_{(f)}$为其次数为$0$的部分。因此$S_{(x_i)} = A_i$，且$M_{(x_i)}$是$A_i$上的一个模。

::: lemma lem:qcoh-graded-pieces (重叠) {lean="none: the proof is long and is left to a later pass"}
设$M$是一个分次$S$-模。模$M_{(x_ix_j)}$是$A_i$-模$M_{(x_i)}$在$A_i$中元素$x_j/x_i$处的局部化。
:::

::: proof
在$S_{x_i}$中，元素$x_j$和$x_j/x_i$相差一个单位。因此$M_{x_ix_j}$是$M_{x_i}$在$x_j/x_i$处的局部化。这个元素的次数为$0$。所以可以在每个次数上做局部化，在次数$0$处就是该命题。
:::

在重叠部分$U_i \cap U_j$上，即$U_i$中的开集$D(x_j/x_i)$，$M_{(x_i)}$的层就是$M_{(x_ix_j)}$的层。$M_{(x_j)}$的层限制到同一个层。因此这些层在$U_i$上粘合起来，粘合映射是$M_{(x_ix_j)}$上的恒等映射。三重交$U_i \cap U_j \cap U_l$上的余循环条件成立，因为那里所有映射都是$M_{(x_ix_jx_l)}$上的恒等映射。由@thm:lrs-glue-sheaves得到一个层。

::: definition def:qcoh-graded (分次模的层) {lean="none: the definition is left to a later pass, with the results that use it"}
*分次模的层*$M$是$\mathbb{P}^n_A$上的准相干层$\widetilde{M}$，满足$\Gamma(U_i, \widetilde{M}) = M_{(x_i)}$，并带有上述粘合。**扭转层**是$\mathcal{O}(1) = \widetilde{S(1)}$，对每个$d \in \mathbb{Z}$我们记$\mathcal{O}(d) = \widetilde{S(d)}$。对$\mathcal{O}_{\mathbb{P}}$-模$\mathcal{F}$我们记$\mathcal{F}(d) = \mathcal{F} \otimes \mathcal{O}(d)$。
:::

函子$M \mapsto \widetilde{M}$是正合的，因为在每个$U_i$上它是局部化，并且只取次数为$0$的部分。它与直和相容。

$\mathcal{O}(d)$在$U_i$上是什么？$S_{x_i}$中次数为$d$的元素等于$x_i^d$乘以一个次数为$0$的元素。因此
$$ \Gamma(U_i, \mathcal{O}(d)) = x_i^d A_i , $$ {#eq:qcoh-twist-basis}
且$\mathcal{O}(d)$在$U_i$上是局部自由的，秩为$1$，基为$x_i^d$。

如果一个截面在$U_i$上为$s_i x_i^d$，在$U_j$上为$s_j x_j^d$，那么$s_i = (x_j/x_i)^d s_j$。在域上，这些是G7（@def:vspc-twist，@eq:vspc-section）中线丛$\mathcal{O}(d)$的过渡函数。

::: proposition prop:qcoh-twist (扭转) {lean="none: the statement uses the sheaf on Proj of a graded module, which this library has not stated yet"}
对于分次$S$-模$M$和$d \in \mathbb{Z}$，我们有$\widetilde{M} \otimes \mathcal{O}(d) \cong \widetilde{M(d)}$。特别地，$\mathcal{O}(d) \otimes \mathcal{O}(e) \cong \mathcal{O}(d + e)$；且对每个$\mathcal{O}_{\mathbb{P}}$-模$\mathcal{F}$，有$\mathcal{F}(d)(e) \cong \mathcal{F}(d + e)$。
:::

::: proof
在$U_i$上，映射$M_{(x_i)} \otimes_{A_i} x_i^d A_i \to M(d)_{(x_i)}$，$m \otimes x_i^d \mapsto x_i^d m$，是同构，因为$x_i$是$S_{x_i}$中的单位。它是$M_{x_i}$中的乘法，因此这些映射在重叠部分一致。第二个结论是$M = S(d)$的情形，用$e$代替$d$。第三个结论由第二个推出。
:::

## 截面是形式

::: theorem thm:qcoh-sections ($\mathcal{O}(d)$的截面) {lean="none: the statement uses the twisting sheaves on Proj, which this library has not stated yet"}
设$A$为一个环，$n \ge 1$和$d \in \mathbb{Z}$。映射
$$ S_d \to \Gamma(\mathbb{P}^n_A, \mathcal{O}(d)) , $$ {#eq:qcoh-sections}
把形式$F$映到在每个$U_i$上取值为$F \in x_i^d A_i$的截面的映射，是$A$-模的同构。对$d < 0$，两边都是$0$。
:::

::: proof
设$L = S_{x_0 \cdots x_n} = A[x_0^{\pm 1}, \dots, x_n^{\pm 1}]$。它以所有单项式$x^a = x_0^{a_0} \cdots x_n^{a_n}$为$A$-基，其中$a \in \mathbb{Z}^{n + 1}$。所有模$x_i^dA_i$以及重叠部分上的所有截面都是$L$的子模，限制映射是包含映射。因此$\mathbb{P}^n_A$上的一个截面就是$L$中的一个元素$s$，它属于每个$x_i^d A_i$。

模$x_i^d A_i$由单项式$x^a$张成，其中$a_0 + \dots + a_n = d$，且对所有$j \ne i$有$a_j \ge 0$。由于$n \ge 1$，存在两个不同的下标$i$。它们共同给出对所有$j$的$a_j \ge 0$。因此交是由$S$中次数为$d$的单项式张成的，也就是$S_d$。
:::

$n = 0$的情形不同。此时只有一块和一个条件，没有第二个下标来禁止$x_0$的负指数。因此对每个$d \in \mathbb{Z}$，也对负的$d$，有$\Gamma(\mathbb{P}^0_A, \mathcal{O}(d)) = A x_0^d$。该定理在$A \ne 0$和$d < 0$处不成立。

在域上该定理就是@prop:vspc-sections，现在它对$\mathbb{Z}$也成立，并且对每个环都成立。对$d = 0$，它是@prop:schm-projective-functions。

::: example ex:qcoh-quadrics (二次形式)
在$\mathbb{P}^2_A$上，$\mathcal{O}(2)$的截面是自由$A$-模，基为$x_0^2$、$x_0x_1$、$x_0x_2$、$x_1^2$、$x_1x_2$、$x_2^2$。秩为$6$。一般地，$S_d$在$d \ge 0$时是秩为$\binom{n + d}{n}$的自由模。@fig:qcoh-twist展示了$\mathbb{P}^1$上的基。
:::

::: figure fig:qcoh-twist {fig=g13-qcoh-twist width=0.95}
$\mathcal{O}(d)$在$\mathbb{P}^1$上的截面，针对$d$，从$-2$到$3$。在$d$的行中，第$a$列代表单项式$x_0^{d - a}x_1^a$。在$U_0$上，$x_1$的指数必须至少为$0$：即第一行右侧的标记。在$U_1$上，$x_0$的指数必须至少为$0$：即第二行左侧的标记。实心标记满足两个条件，浅色标记两个都不满足。
:::

::: example ex:qcoh-minus-one (没有截面，但扭转后足够)
设 $A \ne 0$。在 $\mathbb{P}^1_A$ 上，层 $\mathcal{O}(-1)$ 只有截面 $0$。它不是 $0$，因为它在每一块上都是秩为 $1$ 的自由层。因此全局截面无法察觉它。但 $\mathcal{O}(-1) \otimes \mathcal{O}(1) = \mathcal{O}$ 有截面 $1$，该截面生成它。这也说明预层 $U \mapsto \mathcal{F}(U) \otimes \mathcal{G}(U)$ 不必是层：在 $U = \mathbb{P}^1_A$ 处，其对 $\mathcal{O}(-1)$ 和 $\mathcal{O}(1)$ 的值是 $0$。
:::

## 从层到分次模

仅靠一个整体截面模不足以确定一个层。把所有扭转合在一起就足够了。对$\mathcal{O}_{\mathbb{P}}$-模$\mathcal{F}$，令
$$ \Gamma_\ast(\mathcal{F}) = \bigoplus_{d \in \mathbb{Z}} \Gamma(\mathbb{P}^n_A, \mathcal{F}(d)) . $$ {#eq:qcoh-gamma-star}
一个形式$F \in S_e$是$\mathcal{O}(e)$的截面，而$s \mapsto s \otimes F$把$\Gamma(\mathbb{P}, \mathcal{F}(d))$映到$\Gamma(\mathbb{P}, \mathcal{F}(d + e))$。因此$\Gamma_\ast(\mathcal{F})$是一个分次$S$-模。由@thm:qcoh-sections，对$n \ge 1$有$\Gamma_\ast(\mathcal{O}) = S$。

::: theorem thm:qcoh-gamma-star (每个准相干层都是分次的) {lean="none: the statement uses the sheaf on Proj of a graded module, which this library has not stated yet"}
设$\mathcal{F}$是$\mathbb{P}^n_A$上的准相干层，其中$A$为任意环，$n \ge 0$。分次模$\Gamma_\ast(\mathcal{F})$的层同构于$\mathcal{F}$。
:::

::: proof
设$M = \Gamma_\ast(\mathcal{F})$。在$U_i$上，截面$x_i$生成$\mathcal{O}(1)$。因此对$s \in \Gamma(\mathbb{P}, \mathcal{F}(d))$，存在唯一的$t \in \Gamma(U_i, \mathcal{F})$满足$s|_{U_i} = t \otimes x_i^d$。我们把$s/x_i^d \in M_{(x_i)}$映到$t$。这是有定义的，因为$s \otimes x_i$和$x_i^{d + 1}$给出相同的$t$。这些映射是线性的，并且在重叠部分一致。因此我们得到一个态射$\widetilde{M} \to \mathcal{F}$。

由@lem:qcoh-extend作用于$\mathcal{L} = \mathcal{O}(1)$和$f = x_i$，它在$U_i$上是双射。这里$\mathbb{P}_{x_i} = U_i$，且$\mathbb{P}$是拟紧且拟分离的。*单射*：若$t = 0$，则$s|_{U_i} = 0$，因此对某个$r$有$s \otimes x_i^r = 0$，且$s/x_i^d = 0$。*满射*：对每个$t$，某个$t \otimes x_i^r$可延拓到$s \in \Gamma(\mathbb{P}, \mathcal{F}(r))$，且$s/x_i^r$映到$t$。
:::

对于$\mathbb{P}^n_A$的闭子方案$Z$，其中$n \ge 1$，模$I = \Gamma_\ast(\mathcal{I}_Z)$是$S$的理想：它由在$Z$上为零的形式之和构成。该定理给出$\widetilde{I} = \mathcal{I}_Z$。因此$\mathbb{P}^n_A$的每个闭子方案由齐次方程给出。不同的齐次理想可以给出同一个子方案（@exr:qcoh-large-degrees）。

::: check chk:qcoh-proj
1. 求$\mathcal{O}(2)$在$\mathbb{P}^3_{\mathbb{Z}}$上的截面、它的秩，以及$x_0x_1$在$U_0$上的限制，并将该限制表示为基的倍数。
2. 设在$\mathbb{P}^1_k$上$M = S/(x_0)$。计算$M_{(x_0)}$和$M_{(x_1)}$。$\widetilde{M}$是哪一个层？
3. 点$Z = V(x_1)$在$\mathbb{P}^1_k$中具有$\mathcal{I}_Z \cong \mathcal{O}(-1)$。将序列@eq:qcoh-ideal-sequence与$\mathcal{O}(-1)$作张量积，并证明整体截面上的映射不是满射。
4. 找出一个分次模，使其在$\mathbb{P}^1_k$的点$(1 : 0)$处给出结构层，并且在所有负次上都是$0$。它的$\Gamma_\ast$是哪一个？
:::
