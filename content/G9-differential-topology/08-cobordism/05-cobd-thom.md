---
title: 托姆构造
---

有框子流形给出到球面的映射。没有标架时仍有法丛，我们需要一个能容纳每个法空间、不论其方向如何的目标。托姆找到了这个目标。它把闭流形的配边分类转化为同伦论问题。

## Thom空间

::: definition def:cobd-thom-space (托姆空间) {lean="none: Mathlib has the one-point compactification and vector bundles, but no Thom space"}
设$E \to B$是紧空间上的向量丛，纤维上有长度$|v|$。设$D(E)$和$S(E)$分别是满足$|v| \leq 1$和$|v| = 1$的部分。$E$的**托姆空间**是$\mathrm{Th}(E) = D(E)/S(E)$。来自$S(E)$的点记为$\infty$。秩为$0$时，集合$S(E)$为空，而$\mathrm{Th}(E)$是$B$再加一个孤立点$\infty$。
:::

映射$v \mapsto v/(1 - |v|^2)$是从开圆盘丛到$E$的同胚。所以$\mathrm{Th}(E)$也是单点紧化$E \cup \{\infty\}$，我们以这种形式使用它。零截面$B \subset E$位于$\mathrm{Th}(E)$中。在$\infty$之外，光滑丛的托姆空间是流形。

如果$B$是一个点，则$\mathrm{Th}(\mathbb{R}^k) = S^k$。更一般地，$\mathrm{Th}(B \times \mathbb{R}^k)$是把$B \times \{\infty\}$缩为一点后的$B \times S^k$。如果$E$是$\mathbb{R}P^n$上的典范丛$\gamma^1_n$，则$D(E)$是$\mathbb{R}P^{n+1}$中$\mathbb{R}P^n$的管状邻域。这个管状邻域的补集是一个球，所以$\mathrm{Th}(\gamma^1_n) = \mathbb{R}P^{n+1}$。

设$\mathrm{Gr} = \mathrm{Gr}(k, \mathbb{R}^N)$为格拉斯曼流形，$\gamma$为其典范丛。$\gamma$中的点是一对$(P, v)$，即一个$k$维平面$P \subseteq \mathbb{R}^N$和一个向量$v \in P$。我们写
$$ T_{k,N} = \mathrm{Th}(\gamma) = \gamma \cup \{\infty\} . $$ {#eq:cobd-universal}

*从流形到映射。* 设$M \subset \mathbb{R}^{n+k} \subset S^{n+k}$是闭的$n$维流形，并设$N \geq n + k$。在每点$x \in M$处，法空间$\nu_x$是$\mathbb{R}^{n+k} \subseteq \mathbb{R}^N$中的一个$k$维平面。设$e$是$M$的管状邻域，经缩放后，它把满足$|v| < 1$的向量微分同胚到邻域上，把满足$|v| \leq 1$的向量映射到紧集上。设
$$ c_M \colon S^{n+k} \to T_{k,N} , \qquad c_M(e(x, v)) = \Bigl( \nu_x , \ \frac{v}{1 - |v|^2} \Bigr) , \qquad c_M = \infty \ \text{ outside the tube} . $$ {#eq:cobd-thom-map}
这个映射是$M$的**庞特里亚金-托姆构造**。它连续，且$M$是零截面的原像。值的基点$\nu_x$说明$M$在$x$处如何定向，见@fig:cobd-collapse。如果法丛有标架，我们就可以用标架把$\nu_x$送到$\mathbb{R}^k$上。这再次得到@eq:cobd-collapse-map，其目标是$S^k = \mathrm{Th}(\mathbb{R}^k)$。

::: figure fig:cobd-collapse {fig=g9-cobd-collapse width=0.95}
球面$S^2$中圆周$M$的构造。$M$的管状邻域映到Thom空间，每条法向线段映到一条直线$\nu_x$。管状邻域外的所有点都映到$\infty$。图中右侧只画出$M$的像上方的直线，单点$\infty$画了两次。流形作为零截面$\mathrm{Gr}$的原像重新出现。
:::

## 定理

我们称从紧流形出发的映射$F \colon X \to T_{k,N}$为*好*的，如果它在$F^{-1}(\mathrm{Gr})$附近光滑，并且在那里$F$和$\partial F$都与零截面$\mathrm{Gr}$横截。那么$F^{-1}(\mathrm{Gr})$是一个紧子流形$W$，余维为$k$，且$\partial W = W \cap \partial X$。点$\infty$有一个不是流形的邻域。下一个引理说明它不妨碍。

::: lemma lem:cobd-good (好映射) {lean="none: Mathlib has no Thom space and no transversality"}
设$X$是紧流形，$C \subseteq X$是闭集，$F \colon X \to T_{k,N}$连续，并在$C$的一个邻域上是好的。那么$F$可由一个在$C$附近保持不变的同伦同伦于好映射。
:::

::: proof
设$C'$是$C$的闭邻域，$F$在此是好的。由于$C'$紧，存在数$r > 0$，使得$F$在$C'$中满足$|F| < r$的点处光滑且与$\mathrm{Gr}$横截。集合$X' = \{ |F| < r \}$在$X$中是开的，而$F$把它映入流形$\gamma$。由@thm:trnv-whitney-approximation和@thm:trnv-extension，存在同伦$H_t \colon X' \to \gamma$，$0 \leq t \leq 1$，它从$F$出发，在$C \cap X'$附近保持不变，始终与$F$任意接近，并终于一个与$\mathrm{Gr}$横截的光滑映射。取它足够接近，使得$|H_t(x)| \geq r/8$，其中$r/4 \leq |F(x)| \leq r/2$。设$\mu \colon X \to [0, 1]$连续，在$|F| \leq r/4$处$\mu = 1$，在$|F| \geq r/2$处$\mu = 0$。同伦$(x, s) \mapsto H_{s\mu(x)}(x)$在$X'$上，其余部分用$F(x)$延拓，是连续的。当$|F| \leq r/4$时，在$H_1$处结果是$s = 1$。在其他地方其长度至少为$r/8$，所以它不在$\mathrm{Gr}$上。因此它是好的。
:::

::: theorem thm:cobd-thom (托姆定理) {lean="none: Mathlib has no cobordism groups and no Thom space"}
设$n \geq 0$，$k \geq n + 2$，$N \geq n + k + 1$。对连续映射$S^{n+k} \to T_{k,N}$，在其同伦类中选取一个好映射$f$。类$[f^{-1}(\mathrm{Gr})] \in \mathfrak{N}_n$与选择无关，这给出了$S^{n+k} \to T_{k,N}$的同伦类与$\mathfrak{N}_n$之间的双射。
:::

证明有@thm:cobd-pontryagin的三个步骤。对$k$和$N$的条件是维数计数：$k \geq n + 2$为$W$的嵌入留出空间，$N \geq n + k + 1$为其法空间留出空间。

::: proof (第1步和第2步。良定义和满射)
设$f_0$和$f_1$是好映射且同伦。取一个在$t = 0$和$t = 1$附近关于$t$保持不变的伦。它在那里是好的。由@lem:cobd-good，我们可以把它变为$[0, 1] \times S^{n+k}$上的好映射$F$，而端部不变。那么$F^{-1}(\mathrm{Gr})$是紧流形，边界为$f_0^{-1}(\mathrm{Gr}) \sqcup f_1^{-1}(\mathrm{Gr})$，所以这两个类相等。

设$M$为一个闭的$n$维流形。由于$n + k \geq 2n + 2$，由@thm:msrd-whitney可知，它可以嵌入到$\mathbb{R}^{n+k}$中。映射$c_M$是良定义的，并给出类$[M]$。
:::

::: lemma lem:cobd-same-normal (纤维及其法向映射决定了这个映射) {lean="none: Mathlib has no Thom space"}
设$f, g \colon X \to T_{k,N}$是闭流形上的良映射，且满足$f^{-1}(\mathrm{Gr}) = g^{-1}(\mathrm{Gr}) = M$。假设$f = g$在$M$上成立，且$df$与$dg$在每个$x \in M$处诱导出从法空间$T_xX/T_xM$到平面$P_x = f(x)$的相同同构。则$f$与$g$是同伦的。
:::

::: proof
对$s > 0$，设$\theta_s \colon T_{k,N} \to T_{k,N}$为把所有向量乘以$s$的映射，其中$\theta_s(\infty) = \infty$。把这个共同的同构记为$\ell_x \colon \nu_x \to P_x$，并设$e$为$M$的一个管状邻域。如同@eq:cobd-blow-up中那样，对满足$|v| \leq \varepsilon$的$v \in \nu_x$，点
$$ f_t(e(v)) = \theta_{1/t} \, f(e(tv)) \quad (0 < t \leq 1) , \qquad f_0(e(v)) = (P_x, \ell_x(v)) $$
连续地依赖于$t$和$v$，且这些点仅在$v = 0$时位于$\mathrm{Gr}$上。如同@lem:cobd-same-frame的证明中那样，我们通过在管内作同伦，把$f$改为映射$f'$，它在$|v| \leq \varepsilon/2$上取值为$(P_x, \ell_x(v))$，且满足$f'^{-1}(\mathrm{Gr}) = M$。对$g$也作同样处理。现在$f' = g'$在$|v| \leq \varepsilon/2$上成立。

在$\mathrm{Gr}$之外，所有向量都可以拉伸到$\infty$。对$z \in T_{k,N} \setminus \mathrm{Gr}$，令$\kappa_r(z) = \theta_{1/(1-r)}(z)$（$0 \leq r < 1$），并令$\kappa_1(z) = \infty$。这对$(r, z)$是连续的。设$\mu \colon X \to [0, 1]$连续，在$M$附近取值为$0$，在管状邻域$|v| < \varepsilon/2$之外取值为$1$。映射$x \mapsto \kappa_{r\mu(x)}(f'(x))$（$0 \leq r \leq 1$），在$M$附近取值为$f'(x)$，构成一个从$f'$开始的同伦。对$r = 1$，结果为$\infty$，其中$\mu = 1$，其余部分只依赖于$f' = g'$。所以$f'$和$g'$同伦于同一个映射。
:::

::: proof (第3步：单射)
设$f_0$和$f_1$是良映射，并设$W$是从$M_0 = f_0^{-1}(\mathrm{Gr})$到$M_1 = f_1^{-1}(\mathrm{Gr})$的配边。我们寻找从$f_0$到$f_1$的同伦。

*放置$W$。* 存在映射$W \to [0, 1] \times S^{n+k}$，它在边界带$[0, \varepsilon) \times M_0$和$(1 - \varepsilon, 1] \times M_1$上取$(t, x)$。事实上，$M_0 \cup M_1$避开球面上的一点，因此可延拓为到$\mathbb{R}^{n+k}$的映射。到$[0, 1]$的函数可以在远离$\partial W$处取$(0, 1)$中的值。维数为$n + k + 1 \geq 2(n + 1) + 1$。因此，由@prop:trnv-discs可得，该命题的证明在此条件下对任意维数的紧流形都成立，我们可使该映射成为嵌入，且在两端附近不变。如同@lem:cobd-one-circle的证明中那样，我们把它用于去掉了两个细边界带的$W$，从而得到无边界流形$(0, 1) \times S^{n+k}$。

*放置其法空间。* 设$\nu$为$W$的法丛，其纤维维数为$k$。在两个边界带$df_0$和$df_1$上给出线性映射$\nu_x \to P_x \subset \mathbb{R}^N$，且它们是单射。我们需要对所有$x \in W$给出线性映射$L_x \colon \nu_x \to \mathbb{R}^N$，它们是单射，关于$x$光滑变化，并在两端附近与给定的映射一致。利用单位分解，我们得到映射$L_x$，但它们在中间可能不是单射。设$\iota_x \colon \nu_x \to \mathbb{R}^q$是线性的、单射的，且关于$x$光滑；再设$\beta \colon W \to [0, 1]$光滑，在两端附近取$0$，并在$L_x$不是单射的地方为正。考虑$N \times q$阶矩阵$A$
$$ (x, u) \mapsto L_x(u) + \beta(x) A \iota_x(u) \in \mathbb{R}^N , \qquad |u| = 1 , \ \beta(x) > 0 . $$ {#eq:cobd-general-planes}
关于$A$的导数是满射的，因为$\iota_x(u) \neq 0$。由@thm:trnv-parametric可知，对几乎所有的$A$，该映射与$0$横截。所有配对$(x, u)$构成一个维数为$(n + 1) + (k - 1) = n + k < N$的流形。因此该映射没有零点。对这样的$A$，映射$L_x + \beta(x) A \iota_x$对所有$x$都是单射。我们仍将它们记为$L_x$。

*坍缩。* 如同@thm:cobd-pontryagin的证明第3步那样，把两端的乘积加到$W$上，并使$L_x$在$t$上为常量。结果$W^+ \subset \mathbb{R} \times S^{n+k}$是一个无边界的闭集。设$e$是$W^+$的管状邻域，满足@thm:tubn-tubular中的两个性质。由性质2，它把$\{ |v| \leq 1 \}$映成闭集。因此，以下映射$G$是连续的：在$\mathbb{R} \times S^{n+k}$上，当$|v| < 1$时取$G(e(x, v)) = \bigl( L_x(\nu_x), \ L_x(v)/(1 - |v|^2) \bigr)$，其余地方取$G = \infty$。对$0 \leq t \leq 1$，它是从$G_0$到$G_1$的同伦。由性质1，$G_0$在$x \in M_0$处的法向映射为$L_x$。所以$f_0$和$G_0$有相同的原像$M_0$（对应$\mathrm{Gr}$），并有相同的法向映射。由@lem:cobd-same-normal得$f_0 \simeq G_0$。同理$f_1 \simeq G_1$，所以$f_0 \simeq f_1$。
:::

这个双射保持和。在$S^{n+k}$的两个不交球中取两个流形，得到和$[M] + [M']$，而在G10中这样的并是同伦群$\pi_{n+k}(T_{k,N})$中的和。那里基点不起作用，因为$T_{k,N}$单连通。事实上，好的环路和好的点一样，都避开余维数为$k \geq 2$的$\mathrm{Gr}$，而映射$\kappa_r$把它移到$\infty$。用有向$k$-平面代替$k$-平面，同样的证明描述了$\Omega_n$。若目标是$\mathrm{Th}(\mathbb{R}^k) = S^k$，就回到球面的庞特里亚金定理。

## 托姆发现了什么

由定理$\mathfrak{N}_n$可知，$\Omega_n$是一些具体空间的同伦群。同伦群很难计算，对球面来说，没有人知道全部的同伦群。对这些托姆空间，计算可以成功，但需要用到格拉斯曼流形的上同调以及斯廷罗德运算。我们只陈述这一结果，不予证明。

::: theorem thm:cobd-ring (配边环：Thom，不给出证明) {lean="none: Mathlib has no cobordism ring"}
1. $\mathfrak{N}_*$是多项式环$\mathbb{F}_2[x_2, x_4, x_5, x_6, x_8, \dots]$，对每个不是$2^j - 1$形式的$i \geq 1$，都有一个生成元$x_i \in \mathfrak{N}_i$。当$i$为偶数时，可以取$x_i = [\mathbb{R}P^i]$。
2. 群$\Omega_n$是有限生成的，并且当$4$不整除$n$时是有限群。环$\Omega_* \otimes \mathbb{Q}$是$\mathbb{Q}$上的多项式环，其生成元是$\mathbb{C}P^2, \mathbb{C}P^4, \mathbb{C}P^6, \dots$的元素类。
3. $\Omega_3 = 0$，以及$\Omega_4 \cong \mathbb{Z}$，其生成元为$[\mathbb{C}P^2]$。
:::

三部分均见于@thom1954。方程$\Omega_3 = 0$更早，源自罗克林@rohlin1951，而@milnorstasheff1974第17和18节给出了第二部分的证明。因此，每个闭的三维流形都可被一个边界所界定，若该流形有定向，则其边界也具有定向。对于连通的定向三维流形，其对应的四维流形甚至可以是一个带索引为$2$的柄的球体，依据@thm:hndl-lickorish-wallace。第一个奇数$n$满足$\mathfrak{N}_n \neq 0$的是$5$。多尔为每个奇数$i$在列表@dold1956中提供了$x_i$的流形。

::: example ex:cobd-dim-four (4维)
由第1部分，$\mathfrak{N}_4$有基$x_4 = [\mathbb{R}P^4]$和$x_2^2 = [\mathbb{R}P^2 \times \mathbb{R}P^2]$。因此它有4个元素。由第3部分，每个闭定向4维流形都定向配边于若干个$\mathbb{C}P^2$或若干个$-\mathbb{C}P^2$的不相交并。
:::

::: check chk:cobd-thom
1. 圆周上平凡线丛的汤姆空间是什么？莫比乌斯线丛的呢？
2. 在@eq:cobd-thom-map中，流形是一个球面$S^n \subset \mathbb{R}^{n+1} \subset \mathbb{R}^{n+k}$。如果$k \geq n + 2$，$c_M$是否同伦于常值映射？
3. @thm:cobd-thom的证明中，在哪里用到了$k \geq n + 2$，又在哪里用到了$N \geq n + k + 1$？
:::
