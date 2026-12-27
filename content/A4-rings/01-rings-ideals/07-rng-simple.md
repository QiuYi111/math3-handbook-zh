---
title: 理想与域
---

域的理想是环所能有的最少的。这个简短的观察是环的理想与它的算术之间的第一个联系，后续章节都以此为基础。

## 域有两个理想

::: theorem thm:rng-field-ideals (用理想刻画域)
设$R$是满足$1 \neq 0$的交换环。则$R$是域，当且仅当它仅有的理想是$0$和$R$。
:::

::: proof
设$R$为一个域，设$I$为一个非零理想。则$I$包含某个$a \neq 0$，它是一个单位，因此$I = R$由@prop:rng-ideal-test得出。

反过来，假设$0$和$R$是唯一的理想，且设$a \neq 0$。主理想$(a)$包含$a$，所以它不是$0$，因而$(a) = R$。因此$1 \in (a)$，即$1 = ba$对于某个$b$。由于$R$是交换环，$a$是单位。所以每个非零元素都是单位，且$R$是一个域。
:::

::: lean thm:rng-field-ideals
:::

对于$\mathbb{Z}/n$且$n \geq 2$，定理与@sec:rng-ideals一致。$\mathbb{Z}/n$的理想正好对应$n$的因数，因此当$n$为素数时，恰好有两个理想。所以$\mathbb{Z}/n$是域当且仅当$n$为素数，这也正是@prop:rng-zn-unit-or-zero-divisor所给出的结论。

同样的证明适用于非交换的除环$D$：非零左理想、右理想或双边理想都包含一个单位，因此它等于$D$。逆命题需要交换性，如下文关于矩阵环的小节所示。

## 从一个域出发的同态

::: proposition prop:rng-hom-from-field (从一个域的同态)
设$F$为一个域，设$S$为一个满足$1 \neq 0$的环。每个环同态$\varphi : F \to S$都是单射。
:::

::: proof
由@thm:rng-kernel-ideal，$\varphi$的核是$F$的理想，因此由@thm:rng-field-ideals可知它是$0$或$F$。它不是$F$，因为$\varphi(1) = 1 \neq 0$在$S$中。所以核是$0$，并由@prop:hom-injective-kernel知$\varphi$是单射。
:::

::: lean prop:rng-hom-from-field
:::

所以，从域出发的同态把该域的一个副本放进目标环中。例如，环同态$\mathbb{Q} \to S$的像是$\mathbb{Q}$的一个副本。由此可知，对$n \geq 2$，不存在从$\mathbb{Q}$到$\mathbb{Z}/n$的环同态：它的像会有无穷多个元素。直接证明也很简短：$n \cdot 1 = 0$在$\mathbb{Z}/n$中，而$n \cdot 1$是$\mathbb{Q}$的单位，同态把单位映到单位，但$0$不是单位。这一命题正是A5中的域论讨论扩张$F \subseteq K$而不讨论映射$F \to K$的原因。

## 矩阵环有两个双边理想

对$n \geq 2$，环$M_n(F)$不是域，因为它有零因子。但它除了两个显然的理想外，没有其他双边理想。

::: proposition prop:rng-matrix-ideals (矩阵环的理想)
设$F$为一个域，且设$n \geq 1$。代数$M_n(F)$的仅有的双边理想是$0$和$M_n(F)$。
:::

证明的思路是利用矩阵$E_{ij}$（见@eq:rng-matrix-units）把一个非零元素移到想要的位置。我们只给出$n = 2$的情形，一般情形见@exr:rng-matrix-ideals。

::: proof
取$n = 2$。设$I$是$M_2(F)$的一个非零理想，设$A \in I$有一个非零元素$A_{kl} = c$。由@eq:rng-matrix-units，对所有的$i$和$j$都有$E_{ik} A E_{lj} = A_{kl} E_{ij} = cE_{ij}$。这个乘积属于$I$，因为$I$对左右乘法都封闭。再乘上标量矩阵$c^{-1}I_2$（它属于$M_2(F)$），得到$E_{ij} \in I$。于是$I_2 = E_{11} + E_{22} \in I$，所以由@prop:rng-ideal-test得$I = M_2(F)$。
:::

::: lean prop:rng-matrix-ideals
:::

证明同时用到了两侧：左因子$E_{ik}$把第$k$行移到第$i$行，右因子$E_{lj}$把第$l$列移到第$j$列。左理想只能使用左因子，而$M_2(F)$确实有@sec:rng-ideals的左理想$L$，其中矩阵的第二列都是$0$。所以对非交换环，@thm:rng-field-ideals不成立：$M_2(F)$只有两个双边理想，但它不是除环。恰有两个双边理想的环称为单环。

::: example ex:rng-ideals-compared (三个环及其理想)
环$\mathbb{Z}$、$\mathbb{Z}/12$和$\mathbb{Q}$展示了本章内容的范围。环$\mathbb{Z}$有无穷多个理想$n\mathbb{Z}$，对每个$n \geq 0$各有一个，但只有两个单位。环$\mathbb{Z}/12$有六个理想，对$12$的每个因数各有一个，有四个单位和七个零因子。域$\mathbb{Q}$有两个理想，它的所有非零元素都是单位。理想越少，单位越多。
:::

::: check chk:rng-simple
1. 环$\mathbb{Z}/7$、$\mathbb{Z}/8$、$\mathbb{Z}[i]$、$\mathbb{R}$中，哪些恰好有两个理想？
2. 是否存在环同态 $\mathbb{R} \to \mathbb{Z}$？是否存在一个 $\mathbb{Z}/5 \to \mathbb{Z}/10$？
3. 在$M_2(\mathbb{R})$中，证明由$E_{11}$生成的双边理想（即所有有限和$\sum A_i E_{11} B_i$的集合）包含$I_2$。
:::
