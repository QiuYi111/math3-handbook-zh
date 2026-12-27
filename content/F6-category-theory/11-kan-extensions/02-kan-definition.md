---
title: 左Kan扩张和右Kan扩张
---

本节用泛性质定义Kan扩张。本节说明：Kan扩张是限制函子的伴随，余极限、极限以及$G$-集@sec:kan-induced都是Kan扩张。

## 定义

设$K \colon \mathcal{C} \to \mathcal{D}$和$F \colon \mathcal{C} \to \mathcal{E}$是函子。沿$K$的限制把函子$S \colon \mathcal{D} \to \mathcal{E}$映到$K^\ast S = S \circ K$，把自然变换$\beta \colon S \Rightarrow S'$映到@def:fnt-horizontal与$K^\ast \beta = \beta K$的横向复合，其分量为$\beta_{K(c)}$。我们找一个函子$L \colon \mathcal{D} \to \mathcal{E}$，使$L \circ K$接近$F$。

::: definition def:kan-left (左科恩扩展)
$F$沿$K$的一个**左Kan扩张**是一个函子$L \colon \mathcal{D} \to \mathcal{E}$，带一个自然变换$\eta \colon F \Rightarrow L \circ K$，并具有如下性质。对每个函子$S \colon \mathcal{D} \to \mathcal{E}$和每个$\alpha \colon F \Rightarrow S \circ K$，都恰好有一个$\beta \colon L \Rightarrow S$满足
$$ \alpha = \beta K \circ \eta . $$ {#eq:kan-left}
我们写$\operatorname{Lan}_K F$表示$L$，并称$\eta$为单位。
:::

::: lean def:kan-left
:::

::: definition def:kan-right (右科努扩展)
$F$沿$K$的一个**右Kan扩张**是一个函子$R \colon \mathcal{D} \to \mathcal{E}$，带一个自然变换$\varepsilon \colon R \circ K \Rightarrow F$，使得对每个函子$S \colon \mathcal{D} \to \mathcal{E}$和每个$\alpha \colon S \circ K \Rightarrow F$，都恰好有一个$\beta \colon S \Rightarrow R$满足$\alpha = \varepsilon \circ \beta K$。我们把$R$记作$\operatorname{Ran}_K F$，把$\varepsilon$称为余单位。
:::

::: lean def:kan-right
:::

@fig:kan-left画出左Kan扩张的三角形；还画出一个例子，其中$\mathcal{D}$是范畴$\mathsf{2}$，它只有一个不是恒等态的态射$0 \to 1$。

::: figure fig:kan-left {fig=f6-kan-left width=0.95}
$F$沿$K$的左Kan扩张；右图是$\mathcal{C} = \mathsf{1}$与$\mathcal{D} = \mathsf{2}$的例子。左图：函子$F \colon \mathcal{C} \to \mathcal{E}$沿$K \colon \mathcal{C} \to \mathcal{D}$扩张为$\operatorname{Lan}_K F \colon \mathcal{D} \to \mathcal{E}$，带有变换$\eta \colon F \Rightarrow (\operatorname{Lan}_K F) K$，并且每个$\alpha \colon F \Rightarrow S K$都恰好是某个$\beta$的$(\beta K) \eta$。右图：若$K \colon \mathsf{1} \to \mathsf{2}$取对象$0$，$F$取值$A = \{a_1, a_2, a_3\}$，则左Kan扩张在态射$0 \to 1$上是$A$上的恒等映射。程序对所有$60$个函子$S \colon \mathsf{2} \to \mathsf{Set}$检验泛性质，这些函子的取值集合最多有$3$个元素。每种情形下，两边都有$|S(0)|^3$个变换。
:::

对$(L, \eta)$是从$F$到函子$K^\ast$的泛箭头（@def:adj-universal-arrow）。所以，$F$沿$K$的两个左Kan扩张$(L, \eta)$和$(L', \eta')$由恰好一个同构$\beta \colon L \Rightarrow L'$联系，且满足$\beta K \circ \eta = \eta'$；右Kan扩张也一样。单位$\eta$不一定是同构，所以$L$只是最好的近似扩张。@sec:kan-pointwise表明，当$K$全忠实且扩张是逐点计算时，$\eta$是同构。

在@fig:kan-right的例子中，右Kan扩张在$1$处是单点集。同一个函子的左Kan扩张和右Kan扩张可以不同，即使沿全忠实的$K$也是如此。

::: figure fig:kan-right {fig=f6-kan-right width=0.95}
$F$沿$K$的右Kan扩张；右图是$\mathcal{C} = \mathsf{1}$与$\mathcal{D} = \mathsf{2}$的同一例子。左图：函子$\operatorname{Ran}_K F \colon \mathcal{D} \to \mathcal{E}$带有变换$\varepsilon \colon (\operatorname{Ran}_K F) K \Rightarrow F$，并且每个$\alpha \colon S K \Rightarrow F$都恰好是某个$\beta$的$\varepsilon (\beta K)$。右图：若$K \colon \mathsf{1} \to \mathsf{2}$取对象$0$，$F$取值$A = \{a_1, a_2, a_3\}$，则右Kan扩张是从$A$到单元素集合的映射。程序对同样的$60$个函子$S$检验泛性质；每种情形下，两边都有$3^{|S(0)|}$个变换。
:::

## Kan扩张作为伴随

当沿$K$的左Kan扩张都存在时，它们构成一个函子。

::: theorem thm:kan-adjoint (Kan扩张是限制的伴随。)
设$K \colon \mathcal{C} \to \mathcal{D}$是小范畴之间的函子，设$\mathcal{E}$是范畴，使得每个$F \colon \mathcal{C} \to \mathcal{E}$都有沿$K$的左Kan扩张$(\operatorname{Lan}_K F, \eta_F)$。那么，只有一种方式使$F \mapsto \operatorname{Lan}_K F$成为函子$\operatorname{Lan}_K \colon [\mathcal{C}, \mathcal{E}] \to [\mathcal{D}, \mathcal{E}]$，使$\eta$对$F$自然。对这个函子，有
$$ \operatorname{Lan}_K \dashv K^\ast , $$ {#eq:kan-adjoint}
其中的单位是$\eta$。对偶地，若每个$F$沿$K$有右Kan扩张，则$K^\ast \dashv \operatorname{Ran}_K$，其中的余单位是$\varepsilon$。
:::

::: proof
对变换$\alpha \colon F \Rightarrow K^\ast S$，满足$K^\ast \beta \circ \eta_F = \alpha$的变换$\beta \colon \operatorname{Lan}_K F \Rightarrow S$恰好是@eq:kan-left的$\beta$。所以$(\operatorname{Lan}_K F, \eta_F)$是从$F$到$K^\ast$的泛箭头（@def:adj-universal-arrow），而@thm:adj-universal-arrows给出该函子和伴随。关于右Kan扩张的陈述是对偶陈述。
:::

::: lean thm:kan-adjoint
:::

反过来，伴随的单位是泛箭头。所以如果$K^\ast$有左伴随$L$，单位为$\eta$，那么每个$(L(F), \eta_F)$都是$F$沿$K$的左Kan扩张。

对于包含$i \colon \mathsf{B}H \to \mathsf{B}G$，@thm:kan-induced给出了$i^\ast$的两个伴随。因此$\operatorname{Lan}_i X = G \times_H X$的单位是$x \mapsto [e, x]$，而$\operatorname{Ran}_i X = \operatorname{Hom}_H(G, X)$的余单位是$\varphi \mapsto \varphi(e)$。

## 余极限与极限

设 $\mathsf{1}$ 是只有一个对象和一个态射的范畴，设 $! \colon \mathcal{C} \to \mathsf{1}$ 是唯一的函子。一个函子 $\mathsf{1} \to \mathcal{E}$ 是 $\mathcal{E}$ 中的对象 $T$，其限制 $!^\ast T$ 是值为 $T$ 的常值函子 $\Delta T$。

::: proposition prop:kan-limits (余极限和极限作为Kan扩张)
设$F \colon \mathcal{C} \to \mathcal{E}$是函子。由对象$T$和变换$\eta \colon F \Rightarrow \Delta T$组成的对$(T, \eta)$是$F$沿$! \colon \mathcal{C} \to \mathsf{1}$的左Kan扩张，当且仅当态射$\eta_c \colon F(c) \to T$构成$F$的余极限。对偶地，$F$沿$!$的右Kan扩张是$F$的极限。
:::

::: proof
变换$\alpha \colon F \Rightarrow \Delta S$是以$S$为顶点的余锥（@def:lim-cone）。函子$\mathsf{1} \to \mathcal{E}$之间的变换$T \Rightarrow S$就是一个态射$\beta \colon T \to S$，而$\beta ! \circ \eta$的分量是$\beta \circ \eta_c$。所以@eq:kan-left说明每个余锥都恰好经由一个$\beta$通过$\eta$分解，这正是余极限的定义（@def:lim-limit）。对偶的论证给出极限。
:::

::: lean prop:kan-limits
:::

由@thm:kan-adjoint可知，该命题说明：当所有形状为$\mathcal{C}$的余极限和极限存在时，$\operatorname{colim} \dashv \Delta \dashv \lim$成立。这是坎在@exr:lim-kan中对极限的描述。三种形状对应三种情形。

1. *两个对象。* 对有两个对象的离散范畴，$\operatorname{Lan}_! F$是余积$F(0) \sqcup F(1)$，$\operatorname{Ran}_! F$是积$F(0) \times F(1)$。
2. *平行态射对。* 对具有两个态射$u, v \colon 0 \to 1$的范畴，$\operatorname{Lan}_! F$是$F(u)$与$F(v)$的余等化子，$\operatorname{Ran}_! F$是等化子。
3. *没有对象。* 对空范畴，$\operatorname{Lan}_! F$是$\mathcal{E}$的初始对象，$\operatorname{Ran}_! F$是终对象。

::: check chk:kan-definition
1. 设$K \colon \mathcal{C} \to \mathcal{D}$为范畴间的同构。证明$F \circ K^{-1}$，伴随恒等变换，是$F$沿$K$的左Kan扩张和右Kan扩张。
2. 设$\mathcal{C}$为空范畴，设$\mathcal{E}$有初始对象$0$。证明取值$0$的常函子是空函子沿每个$K \colon \mathcal{C} \to \mathcal{D}$的左Kan扩张。
3. 把链$0 < 1 < 2$看成范畴，作为$\mathcal{E}$。设$K \colon \mathsf{1} \to \mathsf{2}$取对象$0$。求取值$1$的函子$F$的$\operatorname{Ran}_K F$。
:::
