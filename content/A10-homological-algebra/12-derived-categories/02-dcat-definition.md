---
title: 导出范畴
---

## 对零调复形取商

设$\mathcal{A}$为一个阿贝尔范畴，设$\mathcal{N}$为$\mathsf{K}(\mathcal{A})$中零调复形的满子范畴。它在移位和同构下封闭。对一个区分三角形，上同调的长正合序列表明，若其中两个复形零调，则第三个也零调。它还在直和项下封闭。因此，$\mathcal{N}$是一个厚子范畴。维德里商所倒转的态射是那些具有零调锥的态射，这些就是准同构（@cor:lexh-cone-qis）。

::: definition def:dcat-derived-category (导出范畴)
**导出范畴** of $\mathcal{A}$是Verdier商范畴
$$ \mathsf{D}(\mathcal{A}) = \mathsf{K}(\mathcal{A})/\mathcal{N} , \qquad Q\colon \mathsf{K}(\mathcal{A}) \to \mathsf{D}(\mathcal{A}) . $$ {#eq:dcat-quotient}
满子范畴$\mathsf{D}^+(\mathcal{A})$、$\mathsf{D}^-(\mathcal{A})$和$\mathsf{D}^b(\mathcal{A})$分别由上同调有下界、有上界和有界的复形组成。对于环$R$，我们记$\mathsf{D}(R)$为$\mathsf{D}(\mathsf{Mod}_R)$，其中取左模。
:::

::: lean def:dcat-derived-category
:::

一对$A \xleftarrow{s} W \xrightarrow{f} B$带有准同构$s$称为从$A$到$B$的**屋顶**，表示态射$Q(f)Q(s)^{-1}$。要组合两个屋顶，需将中间部分补成一个矩形，如@fig:dcat-roof所示。

::: figure fig:dcat-roof {fig=a10-dcat-roof width=0.95}
两个屋顶的复合。彩色箭头是准同构。上方方块存在，因为同伦范畴中的准同构具有分数演算，而且它在同伦意义下交换。
:::

::: proposition prop:dcat-roofs (导出范畴的态射)
1. $\mathsf{D}(\mathcal{A})$中的每个态射$A \to B$都是左屋顶$A \leftarrow W \to B$，也是右屋顶$A \to W' \leftarrow B$，其中指回的箭头是准同构。
2. 对$\mathsf{K}(\mathcal{A})$中的$f\colon A \to B$，下列条件等价：$Q(f) = 0$；存在准同构$s$使$fs = 0$成立；存在准同构$t$使$tf = 0$成立；$f$经过一个零调复形分解。
3. 函子$H^i$定义在$\mathsf{D}(\mathcal{A})$上。一个态射是同构，当且仅当它的所有$H^i$都是同构；而$Q(X) = 0$当且仅当$X$是零调的。
:::

::: proof
*第一部分。* 前半部分用@thm:tria-fractions。后半部分用$\mathcal{A}^{\mathrm{op}}$。我们有$\mathsf{K}(\mathcal{A})^{\mathrm{op}} \cong \mathsf{K}(\mathcal{A}^{\mathrm{op}})$，其中$X$映到在度数$i$处有$X^{-i}$的复形，且零调复形对应于零调复形。所以$\mathsf{K}(\mathcal{A})$的准同构也满足@def:tria-calculus的条件，只是所有箭头都反向。两种构造都给出对相同态射的局部化。

*第二部分。* 前三个由@thm:tria-fractions应用于$\mathcal{A}$和$\mathcal{A}^{\mathrm{op}}$而等价。若$fs = 0$，把$s$放入区分三角形$W \xrightarrow{s} A \to N \to W[1]$。于是$N$零调，且由@prop:tria-long-exact，$f$经过$N$分解。若$f$经过零调的$N$分解，则$Q(f)$经过$Q(N) = 0$分解。

*第三部分。* $H^i$把准同构映为同构，所以它经过$Q$分解。如果所有$H^i(Q(f)Q(s)^{-1})$都是同构，那么所有$H^i(f)$都是同构，所以$Q(f)$是同构。最后一个命题是对厚子范畴$\mathcal{N}$（@prop:tria-verdier-kernel）。
:::

::: lean prop:dcat-roofs
:::

第三部分需要一个态射。两个上同调同构的复形未必同构，因为可能不存在诱导这些同构的态射。

## 三角

::: theorem thm:dcat-triangulated (导出范畴是三角范畴)
$\mathsf{D}(\mathcal{A})$是三角范畴，且$Q$是三角函子。设$0 \to A \xrightarrow{f} B \xrightarrow{g} C \to 0$是复形的短正合序列，且$\varphi\colon \operatorname{cone}(f) \to C$和$\pi\colon \operatorname{cone}(f) \to A[1]$是分别由$(a, b) \mapsto gb$和$(a, b) \mapsto a$给出的态射。则
$$ A \xrightarrow{f} B \xrightarrow{g} C \xrightarrow{h} A[1], \qquad h = Q(\pi)Q(\varphi)^{-1} , $$ {#eq:dcat-triangle}
是区分三角形，且对该序列自然。在上同调上，$H^i(h) = -\delta$。
:::

::: proof
第一句话是@thm:tria-verdier-quotient，具有关于@thm:tria-homotopy-category的三角范畴$\mathsf{K}(\mathcal{A})$。

三角形$A \xrightarrow{f} B \xrightarrow{\iota} \operatorname{cone}(f) \xrightarrow{\pi} A[1]$在$\mathsf{K}(\mathcal{A})$中是特殊的，因此它的像也是特殊的。由@prop:lexh-ses-cone知，$\varphi$是拟同构，且$\varphi\iota = g$。因此$(1, 1, Q(\varphi))$是从这个像到@eq:dcat-triangle的同构。短正合序列的态射给出锥之间的态射，它与$\varphi$和$\pi$可交换，因此$h$是自然的。由@eq:lexh-sign，$H^i(h) = H^i(\pi)H^i(\varphi)^{-1} = -\delta$。
:::

::: lean thm:dcat-triangulated
:::

在$\mathsf{K}(\mathcal{A})$中，若一个短正合序列在每一度上都分裂，则给出一个三角形；但一般并非如此。现在每一个短正合序列都行了。对一个复形$X$，@prop:chcx-truncation给出*截断三角形*。
$$ \tau^{\le n}X \to X \to \tau^{\ge n+1}X \to (\tau^{\le n}X)[1] . $$ {#eq:dcat-truncation}
截断把拟同构变为拟同构，因此它们是$\mathsf{D}(\mathcal{A})$上的函子，且@eq:dcat-truncation是自然的。特别地，$\mathsf{D}^+(\mathcal{A})$中每个对象都同构于一个下有界复形，即同构于$\tau^{\ge n}X$，其中$n$是一个小的数。对$\mathsf{D}^-(\mathcal{A})$和$\mathsf{D}^b(\mathcal{A})$也有同样的结论。

对于模，我们还需要无穷和。

::: lemma lem:dcat-coproducts (直和) {lean="none: the proof is long and is left to a later pass"}
一族$R$-模复形的直和是$\mathsf{D}(R)$中的余积，复形的积是该范畴中的积。
:::

::: proof
设$X = \bigoplus X_j$，包含映射为$u_j$，又设$f_j\colon X_j \to Y$为屋顶$X_j \xleftarrow{s_j} W_j \xrightarrow{g_j} Y$。模的直和是正合的，因此$\bigoplus s_j$是拟同构。屋顶$X \leftarrow \bigoplus W_j \to Y$对每个$j$限制为$f_j$。现设$f\colon X \to Y$满足：对所有$j$都有$fu_j = 0$。把它写成右屋顶$X \xrightarrow{g} Y' \leftarrow Y$。则$Q(gu_j) = 0$，并且存在拟同构$t_j\colon V_j \to X_j$满足$gu_jt_j = 0$。因此$g \circ \bigoplus t_j = 0$，且$Q(g) = 0$。积的证明相同，只需把所有箭头反向，因为模的积也是正合的。
:::

## 这些态射是否构成一个集合？

从$A$到$B$的屋顶用到了所有拟同构$W \to A$，而它们不构成集合。因此构造中没有说明$\mathsf{D}(\mathcal{A})$的态射$A \to B$构成集合。对一般的$\mathcal{A}$，我们像在@def:tria-calculus中那样假设它成立。在本卷的情形中这是对的。接下来两节证明：若$B$在$\mathsf{D}^+(\mathcal{A})$中，且$\mathcal{A}$有足够多的单射，则$\operatorname{Hom}(A, B)$是一个集合。对模的所有复形，@sec:dcat-unbounded也给出同样的结论。所用的工具始终是下面的命题。

::: proposition prop:dcat-hom (当不需要屋顶时)
设$P$是一个复形，对所有无环复形$N$都有$\operatorname{Hom}_{\mathsf{K}(\mathcal{A})}(P, N) = 0$。则对每个复形$X$
$$ Q\colon \operatorname{Hom}_{\mathsf{K}(\mathcal{A})}(P, X) \to \operatorname{Hom}_{\mathsf{D}(\mathcal{A})}(P, X) $$ {#eq:dcat-hom}
是双射。同样，若对所有无环复形$N$都有$\operatorname{Hom}_{\mathsf{K}(\mathcal{A})}(N, I) = 0$，则$\operatorname{Hom}_{\mathsf{K}(\mathcal{A})}(X, I) \to \operatorname{Hom}_{\mathsf{D}(\mathcal{A})}(X, I)$是双射。
:::

::: proof
设$s\colon W \to P$是拟同构，其锥为$N$。映射$P \to N$是$0$，因此$1_P$可提升为$u\colon P \to W$，使得$su = 1$在$\mathsf{K}(\mathcal{A})$中成立（@prop:tria-long-exact）。于是从$P$到$X$的屋顶$(s, f)$是$Q(f)Q(s)^{-1} = Q(f)Q(u) = Q(fu)$，所以$Q$是满射。若$Q(f) = 0$，则存在这样的$s$使$fs = 0$，且$f = fsu = 0$。第二句话是$\mathcal{A}^{\mathrm{op}}$情形的第一句话。
:::

::: lean prop:dcat-hom
:::

::: check chk:dcat-definition
1. 设$f\colon A \to B$是复形之间的单态射。在$Q(f)$中的三角形里，第三个对象是哪一个？
2. 在$X$的截断三角形中，第三个态射何时在上同调上等于$0$？
3. 设$\mathcal{A}$是域上的向量空间范畴。证明$\mathsf{K}(\mathcal{A}) \to \mathsf{D}(\mathcal{A})$是等价。
:::
