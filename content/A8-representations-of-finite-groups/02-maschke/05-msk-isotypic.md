---
title: 同型分量
---

由马斯克定理，$\mathbb{C}$上的表示$V$是不可约表示的直和。这些直和项不唯一，但它们的分组方式是唯一的。我们在A6中回顾这一点。

对于不可约表示$W$，同型分量$V_W$是$V$中所有与$W$等价的子表示的和（A6，@def:ssm-isotypic）。若$V = \bigoplus_i W_i$，其中$W_i$不可约，则$V_W$是所有与$W$等价的$W_i$的和，且$V$是其各个同型分量的直和（A6，@prop:ssm-isotypic）。与$W$等价的$W_i$的个数$m_W(V)$不依赖分解方式（A6，@prop:ssm-multiplicity）。它是$W$在$V$中的重数。

::: proposition prop:msk-multiplicity-hom (通过交错映射计算重数) {lean="none: the proof needs the decomposition of a representation into isotypic components, which is long and left to a later pass"}
设$V$是$G$在$\mathbb{C}$上的表示，且$W$是一个不可约表示。则
$$ m_W(V) = \dim \operatorname{Hom}_G(W, V) = \dim \operatorname{Hom}_G(V, W) . $$
:::

::: proof
写出$V = W_1 \oplus \dots \oplus W_s$，其中$W_i$不可约。则$\operatorname{Hom}_G(W, V) = \bigoplus_i \operatorname{Hom}_G(W, W_i)$和$\operatorname{Hom}_G(V, W) = \bigoplus_i \operatorname{Hom}_G(W_i, W)$。由舒尔引理（A6，@thm:ssm-schur），当$W_i \not\cong W$时，一个直和项是$0$。当$W_i \cong W$时，它是$\operatorname{End}_G(W) = \mathbb{C}$的一个副本，由A6，@prop:ssm-schur-closed。所以两个维数都等于满足$W_i \cong W$的$i$的个数。
:::

由@eq:msk-hom-dim，重数是迹的平均值。若$W_1, \dots, W_r$是$V$的互不相同不可约直和项，重数为$m_1, \dots, m_r$，则A6，@thm:ssm-end-isotypic给出
$$ \operatorname{End}_G(V) \cong M_{m_1}(\mathbb{C}) \times \dots \times M_{m_r}(\mathbb{C}), \qquad \dim \operatorname{End}_G(V) = m_1^2 + \dots + m_r^2 . $$
所以$V$不可约当且仅当$\dim \operatorname{End}_G(V) = 1$。

对于置换表示$\mathbb{C}^X$，$g$在$\operatorname{End}(\mathbb{C}^X)$上的迹是$|X^g|^2$，即$X \times X$中$g$的不动点数。所以由@eq:msk-hom-dim和Burnside引理，$\dim \operatorname{End}_G(\mathbb{C}^X)$是$G$在$X \times X$上的轨道数。

::: example ex:msk-edges (四面体的棱)
让$S_4$作用在四面体的$6$条边构成的集合$E$上。边的配对分为$3$个轨道：相等的边、共顶点的边，以及对边。因此$\dim \operatorname{End}_G(\mathbb{C}^E) = 3$，且将$3$表示为平方和的唯一方式是$1 + 1 + 1$。于是$\mathbb{C}^E$是三个不等价不可约表示的直和，每个出现一次。映射$\varphi(e_{ij}) = e_i + e_j$到$\mathbb{C}^4$是一个满射 intertwining 映射，所以$\mathbb{C}^4 = \mathbb{C} \oplus V_0$给出了其中两个分量。第三个是$\ker\varphi$，维度为$2$，由$e_{12} + e_{34} - e_{13} - e_{24}$及其像张成。双换位作用在此表示上为恒等变换，因此它是从$S_3$（@exr:rgal-lift-s4）平面提升而来的$S_4$的表示。
:::

$V$在$V_W$上的投影是交织映射，它沿其他等型分量投影，且不依赖任何选择。第3.6节用迹的公式给出它，形式与$\rho(e)$相同。

最大的例子是$S_4$在@fig:msk-isotypic中的正则表示：每个不可约表示$W$对应一个块，其中含$\dim W$个$W$。@sec:msk-group-algebra证明这一模式对每个群都成立。

::: figure fig:msk-isotypic {fig=a8-msk-isotypic width=0.95}
$S_4$的正则表示作为$24 \times 24$块对角矩阵。同型分量的维数为$1, 1, 4, 9, 9$：平凡表示和符号表示各一次，度为$2$的$W$表示出现两次，$V_0$和$V_0 \otimes \operatorname{sgn}$各出现三次。
:::

::: check chk:msk-isotypic
1. 设$V$不可约。$\dim \operatorname{End}_G(V \oplus V)$是什么？
2. $S_3$在$\{1, 2, 3\}^2$上有$2$个轨道。这说明$\mathbb{C}^3$的什么情况？
3. 若$\dim \operatorname{End}_G(V) = 2$，如何分裂$V$？
:::
