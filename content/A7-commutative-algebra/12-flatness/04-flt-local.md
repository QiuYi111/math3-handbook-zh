---
title: 平坦且局部自由
---

秩为$r$的自由模在$\operatorname{Spec} A$的每一点处都给出一个$r$维向量空间，即$A^r \otimes_A k(\mathfrak{p}) = k(\mathfrak{p})^r$（@fig:flt-local）。我们证明，有限呈现的平坦模在每一点附近都像这样。

::: figure fig:flt-local {fig=a7-flt-local width=0.9}
左：关于 $A = \mathbb{Z}$ 的自由模 $A^2$，每一点素理想处的纤维维数为 $2$。右：模 $\mathbb{Z} \oplus \mathbb{Z}/3$，其纤维维数为 $1$，除了在 $(3)$ 处，其维数为 $2$。该模不是平坦的。
:::

::: proposition prop:flt-local (平坦性是局部的)
对于一个$A$-模$M$，下列条件等价。

1. $M$对$A$是平坦的。
2. 对每个素理想$\mathfrak{p}$，$M_{\mathfrak{p}}$都是$A_{\mathfrak{p}}$上的平坦模。
3. 对每个极大理想$\mathfrak{m}$，$M_{\mathfrak{m}}$都是$A_{\mathfrak{m}}$上的平坦模。
:::

::: lean prop:flt-local
:::

证明见@exr:flt-local。它基于两个事实：一个$A_{\mathfrak{p}}$-模$N$满足$N \otimes_{A_{\mathfrak{p}}} M_{\mathfrak{p}} \cong N \otimes_A M$，并且映射只要在每个极大理想处都是单射，它就是单射（@prop:lclz-exact-local）。

## 局部环上的平坦模

::: theorem thm:flt-local-free (有限生成的平坦模在局部环上是自由的)
设$(A, \mathfrak{m})$是局部环，$M$是有限生成的平坦$A$-模。则$M$是自由的，并且$M$的每个极小生成集都是基。特别地，局部环上每个有限呈现的平坦模都是自由的。
:::

::: proof
设$x_1, \dots, x_n$是极小生成集。由A6，@prop:jrad-minimal-generators，它的像是$M/\mathfrak{m}M$作为$A/\mathfrak{m}$上向量空间的一组基。设$\sum_i a_i x_i = 0$。由@thm:flt-equational，这个关系是平凡的，所以写成矩阵形式有$x = By$，其中$aB = 0$。这些$x_i$生成$M$，所以对某个$A$上的矩阵$C$有$y = Cx$，且$x = BCx$。模$\mathfrak{m}$，$x$的元素线性无关，所以$BC$化为单位矩阵。因此$\det(BC) \equiv 1 \pmod{\mathfrak{m}}$是单位，且$BC$可逆。由$a(BC) = (aB)C = 0$得$a = 0$。所以这些$x_i$线性无关，构成一组基。
:::

::: lean thm:flt-local-free
:::

该模必须是有限生成的。$\mathbb{Z}_{(p)}$-模$\mathbb{Q}$是平坦的，但不是自由模：其中任意两个元素都是线性相关的，且它不能由一个元素生成。

## 有限呈现的平模

模$M$称为有限呈现的，如果存在精确序列$A^m \to A^n \to M \to 0$，其中$m$和$n$都是有限的。在 Noether 环上，每个有限生成模都是有限呈现的。

::: definition def:flt-locally-free (局部自由模)
若对每个素理想$\mathfrak{p}$，$M_{\mathfrak{p}}$都是自由$A_{\mathfrak{p}}$-模，则$A$-模$M$称为**局部自由模**。若对每个素理想$\mathfrak{p}$都有$M_{\mathfrak{p}} \cong A_{\mathfrak{p}}^r$，则称它的秩为$r$。
:::

::: lean def:flt-locally-free
:::

知道$M_{\mathfrak{m}}$在最大理想$\mathfrak{m}$上是自由的就足够了，因为当$\mathfrak{p} \subseteq \mathfrak{m}$成立时，$M_{\mathfrak{p}}$是$M_{\mathfrak{m}}$的局部化。

::: proposition prop:flt-projective (平坦的、投射的和局部自由的)
对于有限呈现的$A$-模$M$，下列条件等价。

1. $M$是平的。
2. $M$是射影的。
3. $M$是局部自由的。

设$r \ge 0$，并令$\operatorname{Fitt}_{-1}(M) = 0$。有限生成的$A$-模$M$是秩为$r$的局部自由模，当且仅当$\operatorname{Fitt}_r(M) = A$且$\operatorname{Fitt}_{r - 1}(M) = 0$。
:::

::: proof
*1 推出 2。* 设$x = (x_i)$是由生成元组成的列，并设$m \times n$矩阵$P$的各行生成这些生成元之间的所有关系，所以$Px = 0$。由@thm:flt-equational的第3部分，有$x = By$，其中$PB = 0$且$y \in M^q$。定义$s : M \to A^q$，把$x_i$映到$B$的第$i$行。这是良定义的，因为$PB = 0$说明$B$的各行满足所有关系。定义$\pi : A^q \to M$为$e_j \mapsto y_j$。则$\pi s(x_i) = \sum_j b_{ij} y_j = x_i$，所以$\pi s = 1_M$。因此$M$是$A^q$的直和项，并且是投射模（A6，@thm:proj-equivalent）。

*2 推出 3。* 如果$M \oplus N$是自由的，那么$M_{\mathfrak{p}} \oplus N_{\mathfrak{p}}$作为$A_{\mathfrak{p}}$上的模也是自由的。因此$M_{\mathfrak{p}}$是有限生成且投射的，由A6，@prop:jrad-local-free知它是自由的。

*3 推出 1。* 自由模是平坦的，所以由@prop:flt-local知$M$是平坦的。

*Fitting 理想。* 它们不依赖于生成元（A6，@thm:talg-fitting-invariant），并且$\operatorname{Fitt}_j(M_{\mathfrak{p}}) = \operatorname{Fitt}_j(M)A_{\mathfrak{p}}$，因为局部化保持关系（@sec:lclz-nakayama）。如果对所有$\mathfrak{p}$都有$M_{\mathfrak{p}} \cong A_{\mathfrak{p}}^r$，则一组基上没有任何关系，所以对每个$\mathfrak{p}$都有$\operatorname{Fitt}_{r - 1}(M)A_{\mathfrak{p}} = 0$和$\operatorname{Fitt}_r(M)A_{\mathfrak{p}} = A_{\mathfrak{p}}$。由@prop:lclz-exact-local得$\operatorname{Fitt}_{r - 1}(M) = 0$。理想$\operatorname{Fitt}_r(M)$不在任何素理想中，所以它等于$A$。

反过来，设$\operatorname{Fitt}_r(M) = A$和$\operatorname{Fitt}_{r - 1}(M) = 0$。由@prop:lclz-fitting-generators，$M_{\mathfrak{p}}$由$r$个元素生成。当$r = 0$时，它是零。当$r \ge 1$时，理想$\operatorname{Fitt}_{r - 1}(M_{\mathfrak{p}}) = 0$由这些$r$个元素之间所有关系的系数生成。因此只有零关系，所以$M_{\mathfrak{p}} \cong A_{\mathfrak{p}}^r$。
:::

::: lean prop:flt-projective
:::

设$M$是有限呈示且平坦的。则$M$不但在每个素理想$\mathfrak{p}$处有一组基，而且在其附近也有一组基。设$x_1, \dots, x_r \in M$给出$M_{\mathfrak{p}}$的一组基。$C$是$A^r \to M$的余核，$e_i \mapsto x_i$，它是有限生成的，且$C_{\mathfrak{p}} = 0$成立。因此存在某个$f \notin \mathfrak{p}$消去$C$，且$A_f^r \to M_f$是满射。模$M_f$是投射模，因此该映射分裂。于是其核$K$是有限生成的，且$K_{\mathfrak{p}} = 0$成立。所以存在某个$g \notin \mathfrak{p}$消去$K$，且$M_{fg} \cong A_{fg}^r$成立。许多书把局部自由定义为：在每个点附近的开集$D(h)$上有一组基。对有限呈示模，这两种定义一致。

未必有全局基。$\mathbb{Z}[\sqrt{-5}]$的理想$(2, 1 + \sqrt{-5})$是投射的，且局部自由、秩为$1$，但不是自由的（@sec:lclz-local）。对于$M = \mathbb{Z}/2 \oplus \mathbb{Z}/10$的@ex:lclz-fitting，有$\operatorname{Fitt}_0(M) = (20)$、$\operatorname{Fitt}_1(M) = (2)$和$\operatorname{Fitt}_2(M) = \mathbb{Z}$，因此$M$没有恒定秩。在整环上，有限呈示平坦模有恒定秩，因为每个自由模$M_{\mathfrak{p}}$进一步局部化为$M_{(0)}$。所以$M$不是平坦的。

第2部分对仅有限生成的模不成立。设$A = \prod_{n \ge 1} \mathbb{F}_2$，并设$I$为由有限个1的序列构成的理想。则$A/I$是平坦的，且由一个元素生成，但它不是投射模（@exr:flt-not-projective）。由@thm:flt-local-free可知，它在@def:flt-locally-free的意义下甚至是局部自由的。但它在每个点附近都没有基。在$\operatorname{Spec} A$的每个点附近有限呈示的模是有限呈示的，所以$A/I$会是投射模。

::: check chk:flt-local
1. $\mathbb{Z}/2$是$\mathbb{Z}/6$上的平坦模吗？它是投射模吗？是自由模吗？
2. 求$\mathbb{Z}$-模$\mathbb{Z}^2/(1, 2)\mathbb{Z}$的 Fitting 理想，并判断它是否平坦。
3. $\mathfrak{m} = (x, y) \subseteq k[x, y]$是否是局部自由的？
:::
