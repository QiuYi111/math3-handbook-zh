---
title: 结构定理，不变因子形式
---

我们现在将各部分整合起来。有限生成模是$R^n$的商模，而堆叠基使这个商模成为循环模的直和。

::: theorem thm:snf-structure (主理想整环上的有限生成模)
设$R$是一个主理想整环，$M$是有限生成的$R$-模。则
$$ M \cong R^s \oplus R/(d_1) \oplus R/(d_2) \oplus \dots \oplus R/(d_t) $$
其中整数$s \geq 0$，$R$中非零且非单位的元素$d_1, \dots, d_t$，满足$d_1 \mid d_2 \mid \dots \mid d_t$。
:::

::: proof
设$M$由$n$个元素张成，并令$\pi: R^n \to M$把标准基映到这些元素。它是满射，所以由第一同构定理，有$M \cong R^n / K$，其中$K = \ker \pi$。由@prop:snf-stacked，$K \subseteq R^n$有堆叠基$e_1, \dots, e_n$和$d_1, \dots, d_r$。由@cor:snf-quotient-of-stacked，
$$ M \cong R/(d_1) \oplus \dots \oplus R/(d_r) \oplus R^{n - r} . $$
如果$d_i$是单位，则$(d_i) = R$和$R/(d_i) = 0$，因此我们省略这些项。由于$d_1 \mid d_2 \mid \dots$，单位排在前面：如果$d_i$是单位且$j < i$，则$d_j$整除一个单位，故为1。剩下的元素都是非零的，不是单位，且仍能依次整除彼此。设$s = n - r$，并重新编号为$d_1, \dots, d_t$。
:::

@thm:snf-structure是主理想整环上**有限生成模的结构定理**。当能在$R$中做计算时，这个证明是构造性的：选取生成元，找表示矩阵，再把它化为Smith标准形。@sec:snf-uniqueness证明：$s$与$d_i$在相差单位的意义下只依赖于$M$。

::: definition def:snf-invariant-factors (模的不变因子)
在@thm:snf-structure中，元素$d_1, \dots, d_t$（各自在相差一个单位的意义下）是模$M$的**不变因子**，整数$s$是$M$的*秩*。
:::

::: lean def:snf-invariant-factors
:::

在$\mathbb{Z}$上，取$d_i$为正，这些是A3（@def:fab-invariant-factors）中阿贝尔群的不变因子。在$F[x]$上，取它们为首一多项式。对于矩阵$V_A$的模，它们是A2（@def:rcf-invariant-factors）中不等于$1$的不变因子，如第10章所示。若$M$是自由模，则$M$的秩与自由模的秩一致（@def:modh-rank），因为此时由@thm:snf-uniqueness得$t = 0$。

::: example ex:snf-structure (不变因子形式的模)
1. $\mathbb{Z}/4 \oplus \mathbb{Z}/6$由$\operatorname{diag}(4, 6)$给出。它的子式给出$\Delta_1 = 2$和$\Delta_2 = 24$，因此Smith标准形为$\operatorname{diag}(2, 12)$，且$\mathbb{Z}/4 \oplus \mathbb{Z}/6 \cong \mathbb{Z}/2 \oplus \mathbb{Z}/12$。不变因子是$2, 12$，秩为$0$。
2. 矩阵$\begin{pmatrix} 1 & 2 & 3 \\ 4 & 5 & 6 \\ 7 & 8 & 9 \end{pmatrix}$有$\Delta_1 = 1$、$\Delta_2 = 3$，行列式为$0$。因此它的Smith标准形是$\operatorname{diag}(1, 3, 0)$，它给出的群是$\mathbb{Z} \oplus \mathbb{Z}/3$，秩为$1$，唯一不变因子为$3$。
3. 对于$A = \begin{pmatrix} 2 & 1 \\ 0 & 2 \end{pmatrix}$，$\mathbb{Q}[x]$上的模$V_A$是$\mathbb{Q}[x]/((x - 2)^2)$，由@ex:snf-two-reductions得出。它的秩为$0$，唯一不变因子是$(x - 2)^2$。
4. $R^n$的秩为$n$，且没有不变因子。零模的秩为$0$，且没有不变因子。
:::

下一个例子用图来说明这个同构。

::: example ex:snf-lattice-quotient (平面格点的商)
设$N \subseteq \mathbb{Z}^2$由$(2, 4)$和$(6, 2)$张成，即由矩阵$A = \begin{pmatrix} 2 & 6 \\ 4 & 2 \end{pmatrix}$的列向量构成。@alg:snf-smith给出$\operatorname{diag}(2, 10)$，其中
$$ P = \begin{pmatrix} 1 & 0 \\ 2 & -1 \end{pmatrix}, \qquad Q = \begin{pmatrix} 1 & -3 \\ 0 & 1 \end{pmatrix}, \qquad PAQ = \begin{pmatrix} 2 & 0 \\ 0 & 10 \end{pmatrix} . $$
映射$v \mapsto Pv$把$N$映满到$2\mathbb{Z} \oplus 10\mathbb{Z}$上。因此
$$ (a, b) \mapsto (a \bmod 2, \ (2a - b) \bmod 10) $$
是同构$\mathbb{Z}^2 / N \to \mathbb{Z}/2 \oplus \mathbb{Z}/10$。该群有$20 = |\det A|$个元素。$(1, 2)$所在的类阶为$2$，$(0, 1)$所在的类阶为$10$。在@fig:snf-lattice-quotient中，$N$的一个平行四边形里，每个点都标出了它的像。
:::

::: figure fig:snf-lattice-quotient {fig=a4-snf-lattice-quotient width=0.85}
对于由$(2, 4)$和$(6, 2)$张成的$N$，其商为$\mathbb{Z}^2 / N$。圈出的点是$N$中的点。$\mathbb{Z}^2$中被阴影平行四边形包含的二十个点（含其中两条边上的点）分别落在二十个不同的类中。每个点都标有其所在类在$\mathbb{Z}/2 \oplus \mathbb{Z}/10$中对应的数对$(a \bmod 2, (2a - b) \bmod 10)$。
:::

对于秩为$0$的模，最后一个不变因子具有其独特的意义。

::: proposition prop:snf-annihilator (最后一个不变因子)
设$M$是秩为$0$的有限生成$R$-模，不变因子为$d_1 \mid \dots \mid d_t$。则$\operatorname{Ann}(M) = (d_t)$，且$M$中某个元素的零化子为$(d_t)$。
:::

::: proof
记$M = R/(d_1) \oplus \dots \oplus R/(d_t)$。由于$d_i \mid d_t$，$d_t$消去每一项，因此$(d_t) \subseteq \operatorname{Ann}(M)$。元素$m = (0, \dots, 0, 1)$满足$\operatorname{Ann}(m) = (d_t)$，所以$\operatorname{Ann}(M) \subseteq \operatorname{Ann}(m) = (d_t)$。
:::

对于$R = \mathbb{Z}$，这说明有限阿贝尔群中有一个元素，其阶等于该群的指数，如A3中的@prop:fab-exponent-element。对于$V_A$，它说明最后一个不变因子是$A$的最小多项式。

::: check chk:snf-invariant
1. 求$\mathbb{Z}/6 \oplus \mathbb{Z}/10 \oplus \mathbb{Z}/15$的不变因子。
2. $\mathbb{Q}[x]$-模$M$由$\operatorname{diag}(x, x(x - 1))$给出。求它的不变因子和$\operatorname{Ann}(M)$。
3. 求$\mathbb{Z}/4 \oplus \mathbb{Z}/6$的消去子，以及该消去子中一个其消去子相同的元素。
:::
