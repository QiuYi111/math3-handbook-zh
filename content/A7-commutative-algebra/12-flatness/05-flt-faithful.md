---
title: 忠实平坦性
---

映射$\mathbb{Z} \to \mathbb{Q}$是平坦的，但与$\mathbb{Q}$张量后会丢失很多信息：对每个$n \ge 1$都有$\mathbb{Z}/n \otimes \mathbb{Q} = 0$。在谱上，$\operatorname{Spec} \mathbb{Q}$是一个点，它映到$(0)$，而$\operatorname{Spec} \mathbb{Z}$的每个闭点都不在像中（@fig:flt-faithful）。本节说明这两种丢失是同一回事。

::: figure fig:flt-faithful {fig=a7-flt-faithful width=0.9}
映射$\operatorname{Spec}\mathbb{Q} \to \operatorname{Spec}\mathbb{Z}$。点$(0)$映到一般点$(0)$，用实心点表示。闭点$(2), (3), (5), \dots$用空心点表示，不在像中。
:::

## 改变环

设$\varphi : A \to B$是一个环同态，$X$是$B$-模，$M$是$A$-模。则
$$ X \otimes_B (B \otimes_A M) \cong X \otimes_A M, \qquad x \otimes (b \otimes m) \mapsto xb \otimes m , $$ {#eq:flt-cancel}
具有逆映射$x \otimes m \mapsto x \otimes (1 \otimes m)$。同样地，对于一个$A$-模$N$，也有$(N \otimes_A B) \otimes_B X \cong N \otimes_A X$。这两个同构都与$X$、$M$和$N$的映射相容。局部环的同态$\varphi : A \to B$在满足$\varphi(\mathfrak{m}_A) \subseteq \mathfrak{m}_B$时称为局部的，如@sec:kpit-fibres所示。

::: proposition prop:flt-base-change (平坦性与环的变换)
设$\varphi : A \to B$是一个环同态。

1. 如果$M$是平坦的$A$-模，那么$B \otimes_A M$是平坦的$B$-模。所以如果$A \to C$是平坦环态射，那么$B \to B \otimes_A C$是平坦的。
2. 如果$\varphi$是平坦的，且$X$是平坦的$B$-模，则$X$是平坦的$A$-模。因此，平坦环态射的复合仍是平坦的。
3. 若$\varphi$是平坦的，$\mathfrak{q}$是$B$和$\mathfrak{p} = \varphi^{-1}(\mathfrak{q})$的素理想，则局部同态$A_{\mathfrak{p}} \to B_{\mathfrak{q}}$是平坦的。
:::

::: proof
1. 设$X' \to X$是$B$-模上的单射映射。由@eq:flt-cancel，将其在$B$上与$B \otimes_A M$张量化得到$X' \otimes_A M \to X \otimes_A M$，其为单射。
2. 设 $N' \to N$ 是 $A$ 模上的单射映射。则 $N' \otimes_A B \to N \otimes_A B$ 是 $B$ 模上的单射映射，且在 $X$ 关于 $B$ 上张量后得到单射映射 $N' \otimes_A X \to N \otimes_A X$。
3. 局部化$B \to B_{\mathfrak{q}}$是平坦的，因此由第 2 部分，$B_{\mathfrak{q}}$是平坦的$A$-模。由第 1 部分，$A_{\mathfrak{p}} \otimes_A B_{\mathfrak{q}}$在$A_{\mathfrak{p}}$上平坦。它是$B_{\mathfrak{q}}$在$A \setminus \mathfrak{p}$的像处的局部化，而该像的元素已经是$B_{\mathfrak{q}}$的单位，因此它是$B_{\mathfrak{q}}$。
:::

::: lean prop:flt-base-change
:::

## 忠实平坦模

::: definition def:flt-faithfully-flat (忠实平坦模)
一个$A$-模$M$被称为**忠实平坦模**，当它既是平坦模，且对每一个$A$-模$N \ne 0$都满足$N \otimes_A M \neq 0$。一个环同态$A \to B$被称为忠实平坦的，当$B$是忠实平坦的$A$-模。
:::

::: lean def:flt-faithfully-flat
:::

一个自由模 $A^{(J)}$ 伴随 $J \ne \emptyset$ 是忠实平坦的，因为 $N \otimes_A A^{(J)} \cong N^{(J)}$。所以 $A \to A[x]$ 是忠实平坦的。零模对每个环都是平坦的，且仅在零环上是忠实平坦的。

::: proposition prop:flt-faithful-module (忠实平坦性的检验)
对于平坦的$A$-模$M$，下列条件等价。

1. $M$是忠实平坦的。
2. 对$A$的每个极大理想$\mathfrak{m}$，都有$\mathfrak{m}M \neq M$。
3. 一个$N' \xrightarrow{f} N \xrightarrow{g} N''$的$A$-模序列在$N$处精确，当且仅当$N' \otimes_A M \to N \otimes_A M \to N'' \otimes_A M$是精确的。
:::

::: proof
1 推出 2。$M/\mathfrak{m}M \cong A/\mathfrak{m} \otimes_A M \ne 0$

2 推出 1。设$n \neq 0$是$N$中的一个元素，设$I \neq A$为所有满足$an = 0$的$a$构成的理想。则$A/I \cong An \subseteq N$。取一个极大理想$\mathfrak{m} \supseteq I$。则$IM \subseteq \mathfrak{m}M \ne M$，所以$An \otimes_A M \cong M/IM \neq 0$。由于$M$是平坦的，该模嵌入到$N \otimes_A M$中。

1 推出 3。由于$M$是平坦的，与$M$张量保持核、像和商。像$H$为$gf$的像，具有$H \otimes_A M \cong \operatorname{im}(gf \otimes 1) = 0$，因此$H = 0$和$\operatorname{im} f \subseteq \ker g$。于是$(\ker g/\operatorname{im} f) \otimes_A M \cong \ker(g \otimes 1)/\operatorname{im}(f \otimes 1) = 0$，所以$\ker g = \operatorname{im} f$。

3 推出 1。如果$N \otimes_A M = 0$，那么$0 \to N \to 0$与$M$张量后变为正合序列。因此它是正合的，且$N = 0$。
:::

::: lean prop:flt-faithful-module
:::

对于环映射，忠实平坦性是谱映射的性质。

::: theorem thm:flt-faithful (忠实平坦环同态)
对于平坦环同态$\varphi : A \to B$，下列条件等价。

1. $\varphi$是忠实平坦的。
2. 对$A$的每个极大理想$\mathfrak{m}$，都有$\mathfrak{m}B \ne B$。
3. $\varphi^* : \operatorname{Spec} B \to \operatorname{Spec} A$是满射的。
:::

::: proof
第1部分和第2部分由@prop:flt-faithful-module等价。

1 推出 3。设$\mathfrak{p}$是$A$的一个素理想。由于$k(\mathfrak{p}) \neq 0$，环$B \otimes_A k(\mathfrak{p})$不是零环，因此它有一个素理想。由@thm:lclz-fibre可知，这给出$B$中位于$\mathfrak{p}$上方的一个素理想。

3 推出 2。设$\mathfrak{q}$是$B$中位于$\mathfrak{m}$上方的一个素理想。则$\mathfrak{m}B \subseteq \mathfrak{q} \neq B$。
:::

::: lean thm:flt-faithful
:::

::: corollary cor:flt-local-faithful (平坦局部同态)
局部环之间的平坦局部同态$A \to B$是忠实平坦的，因此$\operatorname{Spec} B \to \operatorname{Spec} A$是满射。
:::

::: proof
设$\mathfrak{m}$和$\mathfrak{n}$为极大理想。则$\mathfrak{m}B \subseteq \mathfrak{n} \neq B$，且$\mathfrak{m}$是$A$的唯一极大理想。因此@thm:flt-faithful的第2部分成立。
:::

::: lean cor:flt-local-faithful
:::

该推论将给出“向下”性质。其逆命题见@exr:flt-local-faithful。

::: example ex:flt-faithful (从整数出发的映射)
1. $\mathbb{Z} \to \mathbb{Q}$是平坦的，且对每个素数$p$都有$p\mathbb{Q} = \mathbb{Q}$。因此它不是忠实平坦的，如@fig:flt-faithful所示。
2. $\mathbb{Z} \to \mathbb{Z}[\frac12] \times \mathbb{Z}[\frac13]$是平坦的。谱的像为$D(2) \cup D(3) = \operatorname{Spec}\mathbb{Z}$，因此它是忠实平坦的。因子$\mathbb{Z}[\frac12]$和$\mathbb{Z}[\frac13]$都不是。
3. $\mathbb{Z} \to \mathbb{Z}[i]$是忠实平坦的，因为$\mathbb{Z}[i]$是秩为$2$的自由模。所以每一个素理想$p$都有一个$\mathbb{Z}[i]$的素理想覆盖它，且在这种情况下该素理想覆盖（@thm:intx-lying-over）。
4. $\mathbb{Z} \to \mathbb{Z} \times \mathbb{Z}/2$在谱上是满射且不忠实平坦，因为它不平坦。该定理仅涉及平坦映射。
:::

一个忠实平坦的映射不会丢失任何信息。如果$\varphi : A \to B$是忠实平坦的，且$N$是$A$-模，那么$N \to N \otimes_A B$、$n \mapsto n \otimes 1$是单射的。由@prop:flt-faithful-module可知，只需在与$B$张量后验证即可。映射$n \otimes b \mapsto n \otimes 1 \otimes b$有左逆映射$n \otimes c \otimes b \mapsto n \otimes cb$，因此它是单射的。对于$N = A/I$来说，这表示
$$ \varphi^{-1}(IB) = I \quad \text{for every ideal } I \text{ of } A . $$ {#eq:flt-contract}
特别地，$\varphi$是单射的。此外，一个在$A$上的线性方程组$Px = c$，若在$B$中有解，则在$A$中也有解。对于一个$m \times n$矩阵$P$，取$N = A^m/PA^n$。$c$的类在$N \otimes_A B = B^m/PB^n$中变为$0$，因此在$N$中是$0$的。

::: check chk:flt-faithful
1. $\mathbb{Z} \to \mathbb{Z}_{(2)}$是否忠实平坦？它遗漏了哪些素数？
2. 设$f \in A$。何时$A \to A_f$是忠实平坦的？
3. 映射$\mathbb{Z} \to \mathbb{Q}$是平坦且单射的。证明@eq:flt-contract对它不成立。
:::
