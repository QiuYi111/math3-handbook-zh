---
title: 模块的链条件
---

本章中$R$是一个环，不一定交换，模是指左$R$-模。A4研究了交换环的理想链条件。这里我们把它们用于任意环上的模的子模。

## 两个链条件

模$M$是诺特的，当且仅当每个子模升链$N_1 \subseteq N_2 \subseteq \cdots$都终止。由@thm:noeth-equivalent，这等价于：每个非空子模集都有极大元，且每个子模都是有限生成的。该定理的证明不使用$R$的交换性，因此对任意环上的左模都成立。

::: definition def:flen-artinian-module (阿廷模)
模$M$是**阿廷模**，当且仅当每个子模降链
$$ N_1 \supseteq N_2 \supseteq N_3 \supseteq \cdots $$
终止：存在$n$，使得对所有$m \geq n$都有$N_m = N_n$。
:::

::: lean def:flen-artinian-module
:::

与升链类似，$M$是阿廷模，当且仅当每个非空子模集$S$都有极小元。若$S$没有极小元，则取$N_1 \in S$，再取$N_2 \in S$，使$N_2 \subsetneq N_1$，如此继续。这样就得到一条不终止的链。若每个非空集$S$都有极小元，那么一条链中$N_i$的集合有极小元$N_n$，链在$N_n$处终止。

## 四个例子

1. 有限模既是诺特模又是阿廷模，因为子模链只能增长或缩小$|M|$次。
2. 域$k$上的有限维向量空间$V$既是诺特模，又是阿廷模，因为子空间的严格链在每一步都会改变维数。
3. $\mathbb{Z}$-模$\mathbb{Z}$是诺特模，因为每个子群$n\mathbb{Z}$都由一个元素生成。它不是阿廷模：那条链
$$ \mathbb{Z} \supset 2\mathbb{Z} \supset 4\mathbb{Z} \supset 8\mathbb{Z} \supset \cdots $$
没有尽头。
4. @def:injf-prufer-group的 Prüfer 群$\mathbb{Z}(p^\infty)$的情形正好相反。

::: proposition prop:flen-prufer (Prüfer 群) {lean="none: the proof needs the chain of subgroups of the Prüfer group, which is not in Lean yet"}
设$p$为素数。$\mathbb{Z}$-模$\mathbb{Z}(p^\infty)$是阿廷模，但不是诺特模。
:::

::: proof
由@prop:injf-prufer可知，除$\mathbb{Z}(p^\infty)$外的子模是$H_k \cong \mathbb{Z}/p^k$和$H_0 \subset H_1 \subset H_2 \subset \cdots$。这条链没有尽头，因此$\mathbb{Z}(p^\infty)$不是诺特模。设$N_1 \supseteq N_2 \supseteq \cdots$为一个降链。若所有$N_i$都是$\mathbb{Z}(p^\infty)$，则链终止。否则某个$N_i$是$H_k$。那么之后的每个$N_j$都是$H_0, \dots, H_k$这些$k + 1$群之一，因此该链最多还能再下降$k$次。
:::

@fig:flen-chains展示了两条链。在$\mathbb{Z}$中可以无限向下延伸，在$\mathbb{Z}(2^\infty)$中可以无限向上延伸。每个$H_k$都是循环模，但$\mathbb{Z}(p^\infty)$不是有限生成的（@exr:flen-prufer-fg）。

::: figure fig:flen-chains {fig=a6-flen-chains width=0.9}
左：在$\mathbb{Z}$中的降链$\mathbb{Z} \supset 2\mathbb{Z} \supset 4\mathbb{Z} \supset \cdots$，它没有尽头。右：在$\mathbb{Z}(2^\infty)$中的升链$H_0 \subset H_1 \subset H_2 \subset \cdots$，其中$H_k$是$1/2^k$的倍数模$1$，画成$k$次圆周上的$2^k$个点，这个圆周代表$\mathbb{Q}/\mathbb{Z}$。$H_k$中新增的点用强调色标出。
:::

## 子模、商模与扩张

链条件既传给子模，也传给商模；在扩张中，它们又能由两端得到。证明基于一个关于子模的引理。

::: lemma lem:flen-modular (两个子模在$N$上一致)
设$N$、$A$、$B$是$M$的子模，且$A \subseteq B$。若$A \cap N = B \cap N$和$A + N = B + N$，则$A = B$。
:::

::: proof
设$b \in B$。由于$b \in B + N = A + N$，所以有$b = a + n$，其中$a \in A$、$n \in N$。于是$n = b - a$属于$B$，因为$A \subseteq B$，从而$n \in B \cap N = A \cap N$。所以$b = a + n \in A$。
:::

::: lean lem:flen-modular
:::

::: proposition prop:flen-extension (子模、商模与扩张)
设$N$是$M$的一个子模。则$M$是阿artinian 模当且仅当$N$和$M/N$都是阿artinian 模。同样的结论也适用于诺特环。
:::

::: proof
$N$中的链也是$M$中的链。由@thm:modh-isomorphism-theorems，$M/N$中的链是$M$中包含$N$的子模链的像。因此，若$M$是阿廷模，则$N$和$M/N$也是阿廷模。

现在设$N$和$M/N$是阿廷模，设$L_1 \supseteq L_2 \supseteq \cdots$是$M$中的一个链。$N$中的链$L_i \cap N$和$M/N$中的链$(L_i + N)/N$都终止，因此存在$n$，使得对所有$m \geq n$都有$L_m \cap N = L_n \cap N$和$L_m + N = L_n + N$。由@lem:flen-modular，取$A = L_m$和$B = L_n$，得到$L_m = L_n$。对于诺特模，改用升链，并取$A = L_n$、$B = L_m$。
:::

::: lean prop:flen-extension
:::

由于$(M \oplus M')/M \cong M'$，两个阿廷模的直和是阿廷模。由归纳法，对阿廷模$M$，$M^n$也是阿廷模。

::: corollary cor:flen-finitely-generated (有限生成模)
设$R$作为其自身的左模是阿廷模。那么每个有限生成的左$R$-模都是阿廷模。诺特模也一样。
:::

::: proof
若 $M$ 由 $m_1, \dots, m_n$ 生成，则 $(r_1, \dots, r_n) \mapsto \sum r_i m_i$ 将 $R^n$ 映满 $M$。因此，$M$ 是 $R^n$ 的一个商，而由 @prop:flen-extension 可知，该商是 Artin 的。
:::

::: lean cor:flen-finitely-generated
:::

有限生成的条件是必要的。域$k$是阿廷环，但有限序列构成的$k$-模$k^{(\mathbb{N})}$不是阿廷模。那些前$k$位都为$0$的序列构成的子空间$W_k$形成永远下降的链。

::: check chk:flen-chains
1. $\mathbb{Z}$-模$\mathbb{Z} \oplus \mathbb{Z}/4$是诺特模吗？是阿廷模吗？
2. 在$\mathbb{Z}(3^\infty) \oplus \mathbb{Z}$中找出一个没有尽头的降链，以及一个没有尽头的升链。
3. 设$V$是$k$上的无限维向量空间。给出一个上升的子空间链和一个下降的子空间链，它们都不终止。
:::
