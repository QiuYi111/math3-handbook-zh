---
title: 全纯线丛
---

在紧致曲面上，函数没有极点就不能有零点。线丛的截面却可以有。这一节将除子转化为线丛，使$L(D)$中的函数成为无极点截面。

## 线丛与截面

G4 定义了具有光滑转移函数的实向量丛。这里纤维是复直线，转移函数是全纯的。

::: definition def:divl-line-bundle (全纯线丛)
黎曼面$X$上的**全纯线丛**是一个集合$L$，配有映射$\pi \colon L \to X$，使得每个纤维$L_p = \pi^{-1}(p)$都是$1$维复向量空间，并配有$X$的开覆盖$(U_i)$和双射$\Phi_i \colon \pi^{-1}(U_i) \to U_i \times \mathbb{C}$。每个$\Phi_i$将$L_p$线性地映射到$\{ p \} \times \mathbb{C}$，且
$$ \Phi_i \circ \Phi_j^{-1}(p, v) = (p, g_{ij}(p) \, v) , \qquad p \in U_i \cap U_j , $$ {#eq:divl-transition}
其中$g_{ij} \colon U_i \cap U_j \to \mathbb{C} \setminus \{ 0 \}$是全纯函数，称为转移函数。
:::

::: lean def:divl-line-bundle
:::

这是@def:vbd-transition的约定：$g_{ij}$从$U_j$上的坐标变到$U_i$上的坐标（@fig:divl-transition）。转移函数满足
$$ g_{ii} = 1 , \qquad g_{ij} \, g_{jk} = g_{ik} \quad \text{on } U_i \cap U_j \cap U_k . $$ {#eq:divl-cocycle}
反之，无零点且满足@eq:divl-cocycle的全纯函数$g_{ij}$定义一个线丛：像@thm:vbd-cocycle的证明中那样粘合集合$U_i \times \mathbb{C}$。取$\mathbb{C} = \mathbb{R}^2$时，全纯线丛也是秩为$2$的光滑实向量丛。

::: figure fig:divl-transition {fig=g6-divl-transition width=0.85}
覆盖中的两个集合$U_i$和$U_j$及其乘积$U_i \times \mathbb{C}$和$U_j \times \mathbb{C}$，画成条带。在交叠中的一点$p$上方，$L_p$中的同一元素在右条带中的坐标为$s_j$，在左条带中的坐标为$s_i = g_{ij}(p) \, s_j$。
:::

$L$在$X$上的截面$s$为每个$p$选取一个元素$s(p) \in L_p$。在坐标中，它是一族$U_i$上的函数$s_i$，满足
$$ s_i = g_{ij} \, s_j \quad \text{on } U_i \cap U_j . $$ {#eq:divl-section}
若所有$s_i$都是全纯的，则称该截面为全纯截面。亚纯截面是一族满足@eq:divl-section的亚纯函数$s_i$。由于$g_{ij}$既无零点也无极点，$\operatorname{ord}_p s = \operatorname{ord}_p s_i$与$i$无关。若$X$紧致且$s$不等于$0$，则@prop:rsurf-identity表明，与函数的情形一样，$s$只有有限多个零点和极点。因此它有除子$\operatorname{div} s = \sum_p (\operatorname{ord}_p s) \, p$，且$s$全纯当且仅当$\operatorname{div} s \geq 0$。

若两个线丛之间存在一个在每条纤维上都是线性的双射，且该双射在坐标中由无零点的全纯函数给出，则称这两个线丛同构。取共同的更细覆盖后，这表示存在全纯函数$\lambda_i \colon U_i \to \mathbb{C} \setminus \{ 0 \}$，满足
$$ g_{ij}' = \lambda_i \, g_{ij} \, \lambda_j^{-1} . $$ {#eq:divl-isomorphic}
于是$s_i' = \lambda_i s_i$将截面映为具有相同阶的截面。张量积$L \otimes M$的转移函数是两个丛的转移函数$g_{ij} h_{ij}$的乘积，对偶丛$L^{-1}$的转移函数为$1/g_{ij}$。平凡丛$X \times \mathbb{C}$有$g_{ij} = 1$，其截面就是函数。对于$\otimes$，同构类构成一个阿贝尔群。

## 除子的线丛

设$D$是紧致曲面$X$上的除子。开集$U$上$D$的局部方程是$U$上的亚纯函数$f_U \neq 0$，且对每个$p \in U$满足$\operatorname{ord}_p f_U = D(p)$。在以$p$为中心、不含其他满足$D \neq 0$的点的坐标圆盘上，$z^{D(p)}$就是一个局部方程。所以$X$有一个开集覆盖$U_i$，其上各有局部方程$f_i$。

::: definition def:divl-bundle-of-divisor (线丛 O(D)) {lean="none: Mathlib has no line bundle of a divisor on a Riemann surface"}
**除子的线丛**$D$是转移函数为的线丛$O(D)$
$$ g_{ij} = \frac{f_i}{f_j} $$ {#eq:divl-bundle-of-divisor}
其中$f_i$是$D$在覆盖的集合$U_i$上的局部方程。
:::

商$f_i/f_j$在$U_i \cap U_j$上处处阶为$0$，所以它是无零点的全纯函数，且@eq:divl-cocycle成立。同一覆盖上的其他局部方程为$f_i' = \lambda_i f_i$，其中全纯函数$\lambda_i$无零点，且@eq:divl-isomorphic表明该丛在同构意义下相同。两个覆盖有共同的更细覆盖。所以$O(D)$的类只依赖于$D$。除子相加时局部方程相乘，故$O(D) \otimes O(E) \cong O(D + E)$，且$O(D)^{-1} \cong O(-D)$。

::: theorem thm:divl-bundle-divisor (除子及其线丛) {lean="none: the statement uses the line bundle of a divisor, which Mathlib does not have"}
设$D$和$E$是紧黎曼曲面$X$上的除子。

1. 将亚纯函数$f$映到截面$s_i = f f_i$的映射，是$X$上亚纯函数到$O(D)$的亚纯截面的线性同构。对于$f \neq 0$，该截面的除子为$\operatorname{div} f + D$。所以$O(D)$的全纯截面对应于$L(D)$。
2. 若一个全纯线丛$L$在$X$上具有一个非零亚纯截面$s$，则$L \cong O(\operatorname{div} s)$。
3. $O(D) \cong O(E)$当且仅当$D \sim E$。
:::

::: proof
1. 我们有$f f_i = (f_i/f_j) \, f f_j$，所以$s_i$构成截面。反之，设$(s_i)$是亚纯截面。则$U_i \cap U_j$上$s_i/f_i = s_j/f_j$，所以这些商构成$X$上的一个亚纯函数$f$。在$p \in U_i$处，$s_i$的阶为$\operatorname{ord}_p f + D(p)$。所以$s$全纯当且仅当$\operatorname{div} f + D \geq 0$或$f = 0$。
2. 设$s$的坐标为$s_i$。由定义，$s_i$是$\operatorname{div} s$在$U_i$上的局部方程，且由@eq:divl-section得$g_{ij} = s_i/s_j$。这些是$O(\operatorname{div} s)$的转移函数。
3. 同构的线丛，其亚纯截面的除子相同。由第1部分，这些除子是$O(D)$上的$\operatorname{div} f + D$，也就是与$D$等价的除子。所以$O(D) \cong O(E)$推出$D \sim E$。反过来，设$D \sim E$。那么$E$是$O(D)$的某个截面的除子，而由第2部分有$O(D) \cong O(E)$。
:::

函数$f = 1$给出坐标$f_i$和除子$D$对应的截面。因此，每一个除子都是某个截面的除子，每一个主除子都是平凡丛的截面的除子。$X$上的每一个解析线丛都以这种方式出现：

::: theorem thm:divl-meromorphic-section (存在亚纯截面) {lean="none: Mathlib has no theorem that each holomorphic line bundle on a compact surface has a meromorphic section"}
每一个紧黎曼面上的全纯线丛都有一个亚纯截面，它不是$0$。
:::

我们不证明这个定理。它的证明需要的分析知识超出了本书到这一步为止建立的内容，Forster 在 Section 29 中给出了证明 [@forster1981]。结合@thm:divl-bundle-divisor的第2部分，它表明$D \mapsto O(D)$是从$\operatorname{Cl}(X)$到$X$上线丛（不计同构）的群，配备运算$\otimes$，的同构。该群就是 Picard 群。我们在少数需要该定理的地方做了标记。第6至8章只用到除子和线丛$O(D)$，所以不依赖它。

## 典范线丛

设$(U_i, z_i)$为$X$的一个图集的坐标图。类型为$(1, 0)$的微分$\omega$在$U_i$上为$s_i \, dz_i$，在重叠区域上为$s_i = (dz_j/dz_i) \, s_j$。**典范丛**$K_X$是以这些过渡函数为过渡函数的线丛。
$$ g_{ij} = \frac{dz_j}{dz_i} . $$ {#eq:divl-canonical-bundle}
它们是无零点的全纯函数，且链式法则即为@eq:divl-cocycle。$K_X$在$p$处的纤维是$p$处类型为$(1, 0)$的余向量空间。

::: proposition prop:divl-canonical-bundle (典范丛的截面) {lean="none: the statement uses the line bundle of a divisor, which Mathlib does not have"}
$K_X$的全纯截面是$X$上的全纯微分，而亚纯截面是亚纯微分。若$X$是紧致的且$K = \operatorname{div} \omega$对于一个非零的亚纯微分$\omega$成立，则$K_X \cong O(K)$且$\dim \Omega(X) = l(K)$。
:::

::: proof
第一句话给出了全纯或亚纯微分的定义，写作@eq:divl-section。截面$\omega$的除子是$\operatorname{div} \omega = K$，所以$K_X \cong O(K)$，由@thm:divl-bundle-divisor的第2部分得出。由第1部分可知，全纯截面的维数是$l(K)$。直接地，$f \mapsto f \omega$是$L(K) \to \Omega(X)$的同构。
:::

在$y^2 = x^5 - 1$上我们可以取$K = 2 \infty$，且$L(2 \infty)$有基$1, x$。结合$\omega = dx/y$，这再次给出$\Omega(X)$的基$dx/y$、$x \, dx/y$。

## 球面上的丛

在$\mathbb{P}^1$上，设$U_0 = \mathbb{C}$带坐标图$z$，$U_1 = \mathbb{P}^1 \setminus \{ 0 \}$带坐标图$w = 1/z$。我们以$O(n)$记$O(n \infty)$。由@prop:divl-sphere-classes，$\mathbb{P}^1$上的每个$O(D)$都同构于$O(n)$，其中$n = \deg D$。$n \infty$的局部方程$f_0 = 1$和$f_1 = w^n$给出过渡函数
$$ g_{10} = \frac{f_1}{f_0} = z^{-n} , \qquad s_1 = z^{-n} s_0 . $$ {#eq:divl-on}
对于$n \geq 0$，全纯截面是次数不超过$n$的多项式$s_0(z)$，因为$s_1 = w^n s_0(1/w)$必须在$w = 0$处全纯。对于$n < 0$，唯一的截面是$0$。

::: example ex:divl-tautological (重言丛是 O(-1))
$\mathbb{P}^1$的点是$\mathbb{C}^2$中过$0$的直线，其中$(t : 1)$是数$t$。重言丛在点$p$处的纤维就是直线$\ell_p \subset \mathbb{C}^2$本身。它是@def:vbd-tautological的复形式。在$U_0$上，向量$e_0(z) = (z, 1)$张成纤维；在$U_1$上，向量$e_1 = (1, w)$张成纤维。由$e_0 = z \, e_1$，元素$s_0 e_0 = s_1 e_1$的坐标为$s_1 = z \, s_0$。由@eq:divl-on及$n = -1$，该丛是$O(-1)$。截面$s_0 = 1$，即$z \mapsto (z, 1)$，在$\mathbb{C}$上无零点。在另一标架中它是$s_1 = z = 1/w$，在$\infty$处有单极点（@fig:divl-tautological）。全纯截面将是全纯映射$\mathbb{P}^1 \to \mathbb{C}^2$，因而是常值，且只有向量$0$位于所有直线上。

$\mathbb{C}^2$的坐标$X$和$Y$在每条直线$\ell_p$上都是线性的，因此它们是$O(1)$的对偶丛的截面。在$e_0$上，它们取值$z$和$1$，这些是$L(\infty)$中次数不超过$1$的多项式。
:::

::: figure fig:divl-tautological {fig=g6-divl-tautological width=0.62}
重言丛的实图像：平面中过$0$的直线，每条直线是其上点$(X, Y)$的比值$X/Y$处的纤维。截面$z \mapsto (z, 1)$标出直线与虚线$Y = 1$的交点。它没有零点。当直线转到水平线，即$\infty$处的纤维时，该点趋于无穷，这就是极点。
:::

::: example ex:divl-canonical-sphere (球面的典范丛是 O(-2))
由@eq:sdf-sphere-dz，微分$dz = - dw/w^2$在$\infty$处有二阶极点，且没有其他零点或极点。所以$K_{\mathbb{P}^1} \cong O(-2 \infty) = O(-2)$。在坐标中，$g_{10} = dz/dw = - z^2$，由@eq:divl-on并取$n = -2$，相差一个符号。将@eq:divl-isomorphic中的常数$\lambda_0 = 1$、$\lambda_1 = -1$取定，就消除了符号。
:::

::: check chk:divl-bundles
1. 写出$O([1])$在$\mathbb{P}^1$上的局部方程以及覆盖$U_0 = \mathbb{C}$、$U_1 = \mathbb{P}^1 \setminus \{ 1 \}$的过渡函数。$L([1])$中的哪个函数给出仅在$\infty$处消失的截面？
2. 证明：$\mathbb{C}/\Lambda$的典范丛是平凡的。
3. 设$L$是紧致曲面上的一个线丛，具有两个非零的全纯截面$s$和$t$。证明$\operatorname{div} s \sim \operatorname{div} t$。
:::
