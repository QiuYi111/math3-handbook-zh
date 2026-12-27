---
title: 可逆层
---

## 具有逆的层

::: definition def:lbd-invertible (可逆层) {lean="none: the definition is left to a later pass, with the results that use it"}
概形$X$上的**可逆层**是一个$\mathcal{O}_X$-模，它在局部是秩为$1$的自由模（@def:qcoh-locally-free）。我们也把它叫作线丛。
:::

这个名字有其原因。对于一个$\mathcal{O}_X$-模$\mathcal{L}$，我们记其对偶为$\mathcal{L}^\vee = \mathcal{H}om(\mathcal{L}, \mathcal{O}_X)$。

::: proposition prop:lbd-inverse (可逆意味着局部秩为一) {lean="none: the statement uses invertible sheaves, which this library has not stated yet"}
设$X$为一个方案。

1. 如果$\mathcal{L}$是秩为$1$的局部自由模，那么$\mathcal{L}^\vee$也是，且映射$\mathcal{L}^\vee \otimes \mathcal{L} \to \mathcal{O}_X$，$\lambda \otimes s \mapsto \lambda(s)$，是同构。
2. 若$\mathcal{F}$和$\mathcal{G}$是$\mathcal{O}_X$-模且满足$\mathcal{F} \otimes \mathcal{G} \cong \mathcal{O}_X$，则$\mathcal{F}$是秩为$1$的局部自由模。
:::

::: proof
1. 这个断言是局部的，所以设$\mathcal{L} = \mathcal{O}_X e$。这时$\mathcal{L}^\vee = \mathcal{O}_X\lambda$，且$\lambda(e) = 1$，还有$\lambda \otimes e \mapsto 1$。
2. 设$\varphi : \mathcal{F} \otimes \mathcal{G} \to \mathcal{O}_X$为同构，$x \in X$。在$x$的一个仿射开邻域$U$上，有$1 = \varphi(\sum_{i = 1}^r f_i \otimes g_i)$，其中$f_i$是$\mathcal{F}$的截面，$g_i$是$\mathcal{G}$的截面。考虑$\alpha : \mathcal{F}|_U \to \mathcal{O}_U^r$，$f \mapsto (\varphi(f \otimes g_i))_i$，以及$\beta : \mathcal{O}_U^r \to \mathcal{F}|_U$，$(a_i) \mapsto \sum a_if_i$。复合映射$\beta\alpha$把$f$映到$\sum_i \varphi(f \otimes g_i)f_i$。它是下面两个同构的复合：
$$ \mathcal{F} \to \mathcal{F} \otimes \mathcal{G} \otimes \mathcal{F}, \qquad f \mapsto \textstyle\sum_i f \otimes g_i \otimes f_i , $$
与同构$\varphi \otimes 1$的复合。第一个映射是同构，因为$1 \mapsto \sum g_i \otimes f_i$是$\mathcal{G} \otimes \mathcal{F} \to \mathcal{O}_X$的逆，$g \otimes f \mapsto \varphi(f \otimes g)$。所以$\beta\alpha$是$\mathcal{F}|_U$的自同构，并且$\mathcal{F}|_U$与$\mathcal{O}_U^r$的一个直和项同构。因此它是拟相干的，并且来自$\mathcal{O}_X(U)$上的一个有限生成投射模。这个模有有限表示，并且在每个素理想处的局部化都是自由的（@thm:flt-local-free）。所以由@prop:qcoh-free-modules知$\mathcal{F}|_U$是局部自由的。$\mathcal{G}$也一样。秩的乘积是$1$，所以$\mathcal{F}$的秩是$1$。
:::

两个可逆层的张量积是可逆的。它在同构意义下是结合且交换的，且$\mathcal{O}_X$是单位元。因此我们得到一个群。

::: definition def:lbd-picard (皮卡群) {lean="none: Mathlib has no the Picard group of a scheme"}
**概形$X$的皮卡群**是由$X$上可逆层的同构类在张量积下构成的群$\operatorname{Pic}(X)$。$\mathcal{L}$的类的逆元是$\mathcal{L}^\vee$的类。
:::

当$n \geq 1$时我们记$\mathcal{L}^{-n} = (\mathcal{L}^\vee)^n$，并且记$\mathcal{L}^0 = \mathcal{O}_X$。沿态射$f : X \to Y$的拉回保持张量积和局部自由性（@prop:qcoh-pullback-rules）。所以它给出同态$f^\ast : \operatorname{Pic}(Y) \to \operatorname{Pic}(X)$。对光滑射影曲线来说，这就是七面体 G7 的皮卡群。

## 重叠部分上的单位

设$\mathcal{L}$在$X$上可逆，$X = \bigcup_i U_i$是开覆盖，其中$e_i$是$\mathcal{L}|_{U_i}$的基。在$U_i \cap U_j$上恰有一个单位$g_{ij}$，满足$e_j = g_{ij}e_i$。这些叫作*过渡函数*。一个截面$s = s_ie_i$满足$s_i = g_{ij}s_j$，并且
$$ g_{ij}g_{jl} = g_{il} \quad \text{on } U_i \cap U_j \cap U_l . $$ {#eq:lbd-cocycle}

::: proposition prop:lbd-transition (从单位构造线丛) {lean="none: the statement uses invertible sheaves, which this library has not stated yet"}
设$X = \bigcup_i U_i$为开覆盖。

1. 一族单位$g_{ij} \in \mathcal{O}_X(U_i \cap U_j)^\times$满足@eq:lbd-cocycle时，它们是一个可逆层的过渡函数；这个可逆层在每个$U_i$上是自由的。
2. 两族$(g_{ij})$和$(g_{ij}')$给出同构的层，当且仅当存在$u_i \in \mathcal{O}_X(U_i)^\times$使得$g_{ij}' = g_{ij}u_j/u_i$。
3. $g_{ij}g_{ij}'$是张量积的过渡函数，而$g_{ij}^{-1}$是对偶的过渡函数。
:::

::: proof
1. 将层 $\mathcal{O}_{U_i}e_i$ 与 $e_j \mapsto g_{ij}e_i$（@thm:lrs-glue-sheaves）粘合。其中的条件是 @eq:lbd-cocycle。这些映射是线性的，因此粘合后的层是一个 $\mathcal{O}_X$-模。
2. 同构把基$e_i'$映到第一个层的基$u_ie_i$，于是$u_je_j = g_{ij}'u_ie_i$。反过来，这样的$u_i$在每个$U_i$上给出同构，而且这些同构在重叠部分上一致。
3. 我们有$e_j \otimes e_j' = g_{ij}g_{ij}'\,e_i \otimes e_i'$。对于对偶基，有$e_j^\vee = g_{ij}^{-1}e_i^\vee$。
:::

::: example ex:lbd-p1 (域上的射影直线)
设$k$为域，$\mathcal{L}$在$\mathbb{P}^1_k = U_0 \cup U_1$上可逆。在主理想整环$k[x_1/x_0]$上，秩为$1$的局部自由模是自由模，见下面的@prop:lbd-dedekind。所以$\mathcal{L}$在$U_0$和$U_1$上都是自由模，并且由一个单位$g_{01}$（属于$k[t, t^{-1}]$）给出，满足$t = x_1/x_0$。这些单位是$ct^d$，其中$c \in k^\times$和$d \in \mathbb{Z}$。$U_0$上和$U_1$上的单位是常数。所以$\operatorname{Pic}(\mathbb{P}^1_k) \cong \mathbb{Z}$，而$d$属于$\mathcal{O}(d)$，它的基是$x_0^d$和$x_1^d$。
:::

如果两条线用$u = t$粘合，而不用$u = t^{-1}$粘合，同样的计算得到：双原点直线的对应群是$\mathbb{Z}$（@exr:lbd-two-origins）。

## 理想类

::: proposition prop:lbd-dedekind (分式理想与皮卡群)
设$A$为整环，分式域为$K$。规则$I \mapsto \widetilde{I}$把可逆分式理想群模去主理想群后，同构地映到$\operatorname{Pic}(\operatorname{Spec} A)$上。对戴德金整环$A$，它是一个同构
$$ \operatorname{Cl}(A) \cong \operatorname{Pic}(\operatorname{Spec} A) $$ {#eq:lbd-dedekind}
从 A7 的类群出发（@def:dede-class-group）。
:::

::: proof
*层是可逆的。* 设$I$为可逆分式理想。由@lem:dede-invertible，它是有限生成投射模。所以它有有限表示，并且对每个素理想$\mathfrak{p}$，$I_{\mathfrak{p}}$是自由的（@thm:flt-local-free）。它的秩是$1$，因为$I \otimes_A K = K$。由@prop:qcoh-free-modules知层$\widetilde{I}$可逆。

*它是同态。* 映射$I \otimes_A J \to IJ$是满射。在素理想$\mathfrak{p}$处，有$I_{\mathfrak{p}} = aA_{\mathfrak{p}}$，且$a \neq 0$，映射变为$a \otimes b \mapsto ab$，它是单射。所以它是同构，并且$\widetilde{I} \otimes \widetilde{J} \cong \widetilde{IJ}$。

*核。* 层$\widetilde{I}$是自由的，当且仅当存在模的同构$A \to I$。这意味着$I = \alpha A$，其中$\alpha$是$1$的像。

*它是满射。* 设$\mathcal{L}$可逆，$\mathcal{L} = \widetilde{M}$。模$M$是有限生成的（@prop:qcoh-finite-type）。满射映射$A^n \to M$的核局部是$A^n$的直和项，所以按同样理由也是有限生成的。所以$M$是有限表示的，并且局部自由，因此是投射的（@prop:flt-projective）。它没有挠，因为这一点在每个素理想处都成立。所以$M$是$M \otimes_A K \cong K$的子模，并且因此是有限生成的非零分式理想。投射分式理想是可逆的，正如我们在A7中@lem:dede-invertible之后所见到的。

如果$A$是戴德金环，则每个非零分式理想都是可逆的（@thm:dede-invertible）。
:::

::: lean prop:lbd-dedekind
:::

在主理想整环中，这两个群都是 $0$。对于 $A = \mathbb{Z}[\sqrt{-5}]$，类群有两个元素（@prop:dede-class-z-sqrt-5）。因此，直到同构为止，$\operatorname{Spec}\mathbb{Z}[\sqrt{-5}]$上有两种线丛：结构层和 $\widetilde{P}$。

在局部环的谱中，每个可逆层都是自由的，因为包含闭点的唯一开集是整个空间。所以 $\operatorname{Pic}$可以看到局部部分如何拼合在一起，而不会看到其他内容。

::: check chk:lbd-picard
1. 设$\mathcal{L}$在$X$上可逆，且$s \in \Gamma(X, \mathcal{L})$是生成每一茎的截面。证明$\mathcal{L} \cong \mathcal{O}_X$。
2. 她aves $\mathcal{L}$ 在 $\mathbb{P}^1_{\mathbb{Q}}$ 上的过渡函数为 $g_{01} = -t^2$。哪一个 $\mathcal{O}(d)$ 是它？求它的截面。
3. 计算 $\operatorname{Pic}$ 的 $\operatorname{Spec}\mathbb{Z}/12$ 和 $\operatorname{Spec} k[\varepsilon]/(\varepsilon^2)$。
4. 设$f : \mathbb{P}^1_k \to \mathbb{P}^1_k$为$(x_0 : x_1) \mapsto (x_0^3 : x_1^3)$。描述$f^\ast$在$\operatorname{Pic}(\mathbb{P}^1_k) = \mathbb{Z}$上的情况。
:::
