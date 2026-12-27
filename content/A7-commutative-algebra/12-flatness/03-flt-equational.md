---
title: 方程判据
---

在@sec:flt-opening中，一个新关系$x \cdot u + xu \cdot (-1) = 0$说明了吹胀不是平坦的。方程判据表明，这是平坦性失效的唯一方式。

::: definition def:flt-trivial-relation (平凡关系)
设$M$是$A$-模，$a_1, \dots, a_n \in A$，$x_1, \dots, x_n \in M$，且$\sum_i a_i x_i = 0$。若存在$y_1, \dots, y_q \in M$和$b_{ij} \in A$满足下面条件，则称此关系为**平凡关系**：
$$ x_i = \sum_{j = 1}^{q} b_{ij} y_j \ \text{ for all } i, \qquad \sum_{i = 1}^{n} a_i b_{ij} = 0 \ \text{ for all } j . $$ {#eq:flt-trivial}
:::

::: lean def:flt-trivial-relation
:::

第二组方程在$A$中成立，与$M$无关。它迫使$\sum_i a_i x_i = \sum_j \bigl(\sum_i a_i b_{ij}\bigr) y_j = 0$成立。用矩阵形式表示，行是$a = (a_i)$，列是$x = (x_i)$，$y = (y_j)$，则关系$ax = 0$是平凡的，当且仅当存在$x = By$使$aB = 0$（@fig:flt-equational）。在$M = A$中，每个关系都是平凡的，可取$q = 1$、$y_1 = 1$和$b_{i1} = x_i$。而在$M = \mathbb{Z}/2$上，关系$2 \cdot \bar 1 = 0$在$\mathbb{Z}$上不是平凡的。这需要$b_{1j} \in \mathbb{Z}$满足$2 b_{1j} = 0$和$\bar 1 = \sum_j b_{1j} y_j$，于是所有$b_{1j} = 0$，从而$\bar 1 = 0$。

::: figure fig:flt-equational {fig=a7-flt-equational width=0.9}
一个关系$ax = 0$在$M$中给出，及其因式分解$x = By$由$aB = 0$给出。$a$和$B$的元素属于$A$，而$x$和$y$的元素属于$M$。这些数字显示了$6x_1 - 4x_2 = 0$在$M = \mathbb{Z}$中、以及$x = (4, 6)$、$B = (2, 3)$和$y = 2$的情况。
:::

::: theorem thm:flt-equational (等式判据)
对于一个$A$-模$M$，下列条件等价。

1. $M$是平的。
2. $M$中的每一个关系都是平凡的。
3. 有限多个关系可以同时是平凡的：若$P$是$A$上的$m \times n$矩阵，且$x \in M^n$是满足$Px = 0$的列，则对$A$上的某个$n \times q$矩阵$B$（满足$PB = 0$）及某个$y \in M^q$，有$x = By$。
:::

::: proof
*1 蕴含 3。* 设 $K$为 $P : A^n \to A^m$的核。序列 $0 \to K \to A^n \to A^m$是精确的，因此张量乘以 $M$后得到一个精确序列。
$$ 0 \longrightarrow K \otimes_A M \longrightarrow M^n \xrightarrow{\ P\ } M^m . $$ {#eq:flt-kernel}
由$Px = 0$，元素$x$是某个$\sum_{j = 1}^q b_j \otimes y_j$在$b_j \in K$和$y_j \in M$下的像。设$B$是以$b_1, \dots, b_q$为列的矩阵。则$PB = 0$且$x = \sum_j b_j y_j = By$。

*3 推出 2。这种情况是 $m = 1$。

*2 推出 1。* 由@thm:flt-ideal-criterion，只需证明对每个理想$I$，$\mu_I$都是单射。设$z = \sum_i a_i \otimes x_i \in I \otimes_A M$满足$\sum_i a_i x_i = 0$。由@eq:flt-trivial，
$$ z = \sum_i a_i \otimes \sum_j b_{ij} y_j = \sum_j \Bigl(\sum_i a_i b_{ij}\Bigr) \otimes y_j = 0 , $$
因为$b_{ij}$位于$A$中，并且可以越过张量符号。
:::

::: lean thm:flt-equational
:::

这就是**平坦性的等式判据**。它把平坦性转化为有限线性方程组的性质：$M$中的每个解都是$A$中解的线性组合。第3部分也可以不借助张量积，直接从第2部分手工推出（@exr:flt-equational）。

## 构造平模

平模的直和及其直和项都是平模（A6，@prop:injf-projective-flat）。该判据还包含直接极限。设$(M_i)$是按一个有向集索引的一族模，其中任意两个索引都存在第三个在它们之上，带有映射$M_i \to M_j$，对$i \le j$，这些映射满足适当的组合性质。其直接极限$M$是一个模，带有映射$M_i \to M$，这些映射与映射$M_i \to M_j$一致。$M$中的每一个元素都是某个$M_i$中元素的像；而$M_i$中的一个元素在$M$中映射到$0$，当且仅当它在某个$M_j$中已映射到$0$。一个例子是子模族的并，其中任意两个子模都包含于第三个。

::: proposition prop:flt-limits (由构造可知的平模)
1. 一个平坦 $A$-模的直接极限是平坦的。
2. 如果$M$是平坦的$A$-模，且$S \subseteq A$是乘法集，则$S^{-1}M$是平坦的$A$-模。
:::

::: proof
1. 让 $\sum_i a_i x_i = 0$ 在直接极限 $M$ 中，且仅有有限多个 $x_i$。它们来自某个 $M_j$ 中的元素 $x_i'$。元素 $\sum_i a_i x_i'$ 映射到 $0$ 在 $M$ 中，因此在取更大的索引后，它变为 $0$ 在 $M_j$ 中。这种关系是平凡的，因为 $M_j$ 是平坦的。具有相同 $b_{ij}$ 的 @eq:flt-trivial 中的元素 $y$ 在 $M$ 中的像表明 $\sum_i a_i x_i = 0$ 是平凡的。
2. 将$\sum_i a_i (x_i/s) = 0$代入$S^{-1}M$，通分得。则$\sum_i a_i (u x_i) = 0$在$M$中成立，对某个$u \in S$。此关系是显然的，故$u x_i = \sum_j b_{ij} y_j$与$\sum_i a_i b_{ij} = 0$。因此$x_i/s = \sum_j b_{ij}\, y_j/(us)$，且$S^{-1}M$中的关系是显然的。
:::

::: lean prop:flt-limits
:::

例如，$\mathbb{Q}$是自由群$\frac{1}{n!}\mathbb{Z}$的并，因此它是$\mathbb{Z}$上的平坦模，尽管它不是投射模（A6，@prop:injf-q-not-projective）。Lazard 证明了第1部分的逆命题：每一个平坦模都是有限生成自由模的直接极限@lazard1969。我们不使用这一结果。

::: check chk:flt-equational
1. 把$M = \mathbb{Z}$中的关系$4 \cdot 3 - 6 \cdot 2 = 0$写成一个平凡关系。
2. 证明在$k[x]$-模$k = k[x]/(x)$中关系$x \cdot \bar 1 = 0$不是平凡的。
3. $k[x, y]$的理想$(x, y)$在其生成元之间有平凡关系$y \cdot x - x \cdot y = 0$。它是平凡的吗？
:::
