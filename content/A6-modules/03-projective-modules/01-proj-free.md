---
title: 再次讨论自由模
---

## 从自由模出发的映射

设$R$为一个环。一个左$R$-模$F$若具有基$(b_j)_{j \in J}$，则称为自由模，一个同态$F \to M$可将基映射到$M$中的任意一族元素$(m_j)$。存在唯一一个同态满足$b_j \mapsto m_j$，即$\sum r_j b_j \mapsto \sum r_j m_j$（@thm:modh-free-universal）。第一章指出，命题A4的证明从未以相反顺序乘两个标量，因此该结论对任意环都成立。在交换环上，我们将$R^n$的元素写成列向量，并让矩阵从左侧作用，如A4所示。在其他环上，则使用行向量及从右侧作用的矩阵，如第一章所述。

泛性质直接给出自由模的提升性质。

::: lemma lem:proj-free-lift (从自由模出发的映射可以提升)
设$F$是自由左$R$-模，设$p: M \to N$是满同态，设$f: F \to N$是同态。则存在同态$g: F \to M$，使得$pg = f$。
:::

::: proof
设$(b_j)$是$F$的一个基。由于$p$是满射，对每个$j$，选取$m_j \in M$使得$p(m_j) = f(b_j)$成立。设$g: F \to M$是满足$g(b_j) = m_j$的同态。则$pg$与$f$在基上一致，因此由@thm:modh-free-universal中的唯一性得$pg = f$。
:::

::: lean lem:proj-free-lift
:::

提升$g$不唯一：陪集$m_j + \ker p$中的任意元素都可以。@fig:proj-lifting展示了一种情形。

::: figure fig:proj-lifting {fig=a6-proj-lifting width=0.95}
自由模$F = \mathbb{Z}^2$通过满射$p: \mathbb{Z}^3 \to \mathbb{Z}^2$、$p(a, b, c) = (a + c, b + c)$的提升，对应矩阵为$\begin{pmatrix} 2 & 1 \\ 1 & 1 \end{pmatrix}$的映射$f$。只要把每个基向量$e_i$送到$f(e_i)$的一个原像即可。这里$g(e_1) = (1, 0, 1)$，$g(e_2) = (0, 0, 1)$。加上$(1, 1, -1)$的倍数——它张成$\ker p$——就得到另一个提升。
:::

## 每一个模都是一个自由模的商。

设$M$为左$R$-模，并设$(m_j)_{j \in J}$是它的一个生成族，例如$M$中的所有元素。以$(b_j)$为基的自由模$R^{(J)}$通过$b_j \mapsto m_j$（@prop:modh-quotient-of-free）满射到$M$上。若$M$由$n$个元素生成，则$M$是$R^n$的商模。同样，A4 的证明对任意环都适用。

把这方法用两次。$R^{(J)} \to M$的核$K$也是一个模，因此它是某个自由模$R^{(I)}$的商模。复合映射$R^{(I)} \to K \to R^{(J)}$给出正合列
$$ R^{(I)} \xrightarrow{\ a\ } R^{(J)} \to M \to 0 . $$ {#eq:proj-presentation}
这样的序列是$M$的一个呈现：$R^{(J)}$的基给出$M$的生成元，$R^{(I)}$的基的像给出这些生成元之间的关系。当$M$有一个$I$和$J$都有限的呈现时，称它为有限展示的。在交换环上，一个有限呈现就是一个$n \times m$矩阵$A$，而$M \cong R^n / AR^m$是$A$的余核。

::: example ex:proj-presentations (三种呈现)
1. 在$\mathbb{Z}$上，矩阵$A = \begin{pmatrix} 2 & 4 \\ 6 & 8 \end{pmatrix}$呈现$\mathbb{Z}^2 / A\mathbb{Z}^2$。它的史密斯标准形是$\operatorname{diag}(2, 4)$，因为矩阵元素的最大公约数是$2$，且$|\det A| = 8$。因此该模是$\mathbb{Z}/2 \oplus \mathbb{Z}/4$（@thm:snf-smith）。
2. 令$N = \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix}$使$k^2$成为$k[x]$-模，其中$x$的作用为$N$。A4 在$k[x]$上用矩阵$xI - N$呈现了这个模：它是$k[x]^2 \to k[x]^2$的余核。其史密斯标准形为$\operatorname{diag}(1, x^2)$，因此该模是$k[x]/(x^2)$。
3. 设$S = M_2(k)$，设$V = k^2$是由列向量组成的左$S$-模。映射$S \to V$，$a \mapsto ae_1$，把矩阵映到它的第一列，并且是满射。它的核是第一列为$0$的全体矩阵，也就是$Se_{22}$，其中$e_{22}$是矩阵单位。因此$S \xrightarrow{\ \cdot e_{22}\ } S \to V \to 0$是一个呈现，它的第一个映射是右乘以$e_{22}$。
:::

第三个呈现具有前两个所没有的性质。$Se_{22}$的核$S \to V$是$S$的直和因子，其补为$Se_{11}$。因此序列$0 \to Se_{22} \to S \to V \to 0$分裂。在$\mathbb{Z}$上，序列$0 \to 2\mathbb{Z} \to \mathbb{Z} \to \mathbb{Z}/2 \to 0$不分裂，因为$\mathbb{Z}$中没有阶为$2$的元素。下一节将这一差异转化为一个定义。

::: check chk:proj-free
1. 在$\mathbb{Z}$上，将映射$f: \mathbb{Z} \to \mathbb{Z}/6$、$f(1) = 5$通过约化$\mathbb{Z} \to \mathbb{Z}/6$提升。找出所有提升。
2. 写出$\mathbb{Z}/4 \oplus \mathbb{Z}$作为$\mathbb{Z}$上的模的一个呈现，包含两个生成元和一个关系。
3. 在$S = M_2(k)$上，证明$a \mapsto ae_2$同样满射到$k^2$上，并求它的核。
:::
