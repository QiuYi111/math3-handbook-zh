---
title: 无界复形
---

## 正确的定义

对无界复形，单有投射项不够。我们需要@prop:dcat-hom的假设，所以把它作为一个定义[@spaltenstein1988]。

::: definition def:dcat-k-injective (K-单射与K-投射)
一个复形$I$是**K-单射复形**，如果对每个无环复形$N$，$\operatorname{Hom}^\bullet(N, I)$都是无环的。一个复形$P$是**K-投射复形**，如果对每个无环复形$N$，$\operatorname{Hom}^\bullet(P, N)$都是无环的。
:::

::: lean def:dcat-k-injective
:::

由@thm:chcx-hom-cohomology可知，每个态射$N \to I$或$P \to N$都与$0$同伦。我们有两类例子。下有界的单射对象复形是 K-单射的（@lem:resl-acyclic-maps），上有界的投射对象复形是 K-投射的（@cor:resl-complex-projective）。

::: example ex:dcat-not-k-projective (自由项，但不是 K-投射的)
设$C$是$\mathbb{Z}/4$上的复形，其中对所有$i \in \mathbb{Z}$有$C^i = \mathbb{Z}/4$且$d^i = 2$。它的各项都是自由的。由@prop:chcx-not-contractible可知它是无环的，并且$1_C$不与$0$同伦。所以$C$既不是 K-投射的，也不是 K-单射的。在$\mathsf{D}(\mathbb{Z}/4)$中它是零对象，但$C \otimes \mathbb{Z}/2$在每个次数上都有上同调。因此不能用$C$来计算导函子。
:::

::: lemma lem:dcat-k-closure (封闭性) {lean="none: the proof is long and is left to a later pass"}
$R$-模的 K-投射复形对移位、直和和直和项封闭。如果$\mathsf{K}(R)$中一个区分三角形的两个对象是 K-投射的，那么第三个也是。K-投射复形之间的准同构是同伦等价。把直和换成积，对 K-单射复形同样成立。
:::

::: proof
设$N$是无环的。函子$\operatorname{Hom}_{\mathsf{K}(R)}(-, N)$把直和变成积，把区分三角形变成长正合列。这给出了前两句。对于第三句，设$s\colon P \to P'$是 K-投射复形之间的准同构。由@prop:dcat-hom可知，$Q$在$P$与$P'$之间的态射上是双射，两个方向都成立。所以$Q(s)$的逆来自$s$的同伦逆。K-单射复形的情形的证明是对偶的。
:::

## 每个模复形都有分解。

::: theorem thm:dcat-unbounded (无界的分解) {lean="none: the proof needs K-injective resolutions of unbounded complexes, which Mathlib does not have"}
设$X$是任意的$R$-模复形。

1. 存在一个准同构$P \to X$，它来自一个各项都是投射模的 K-投射复形。
2. 存在一个准同构$X \to I$，它到…（原句到此为止）一个各项都是单射模的 K-单射复形。
:::

第一部分的思路见@fig:dcat-telescope。复形$X$是截断$\tau^{\le n}X$的并。这些截断上有界，并且有分解$P_n$。它们之间的方块只差一个同伦才交换，所以不能取$P_n$的并。可以构造第 11 章中的望远镜。

::: figure fig:dcat-telescope {fig=a10-dcat-telescope width=0.95}
复形的截断和它们的分解。下方，每条横条覆盖$\tau^{\le n}X$可能出现项的次数，并且这些横条递增到$X$。上方，是分解$P_n$和态射$j_n$。上面一行的望远镜是$P$。
:::

::: proof
*第一部分.* 对$n \geq 0$，令$X_n = \tau^{\le n}X$，并带有包含映射$i_n\colon X_n \to X_{n+1}$。由@cor:resl-complex-projective可知，存在准同构$\varepsilon_n\colon P_n \to X_n$，定义域是上有界的投射模复形，并且存在$j_n\colon P_n \to P_{n+1}$，使得$\varepsilon_{n+1}j_n$和$i_n\varepsilon_n$同伦。令$1 - j$是$\bigoplus P_n$的自同态，它把$x \in P_n$映到$x - j_n(x)$，并用同样的方式在$\bigoplus X_n$上定义$1 - i$。令$P$是$1 - j$的锥。它的各项都是投射模，并且由@lem:dcat-k-closure可知它是 K-投射的。

边长分别为$1 - j$、$1 - i$和$\bigoplus \varepsilon_n$两倍的方块在$\mathsf{K}(R)$中交换。所以存在一个从$P$到$1 - i$的锥的态射，它补全了一个三角形的态射。由上同调上的五引理，它是准同构。序列
$$ 0 \to \bigoplus\nolimits_n X_n \xrightarrow{1 - i} \bigoplus\nolimits_n X_n \to X \to 0 $$ {#eq:dcat-telescope}
正合，因为$X$的每个元素都属于某个$X_n$。所以由@prop:lexh-ses-cone可知，$1 - i$的锥与$X$准同构。复合映射$P \to X$是准同构。

*第二部分.* 设$X_n = \tau^{\ge -n}X$，并带有商映射$q_n\colon X_{n+1} \to X_n$。在每个次数上$q_n$都是满射，并且当$n$很大时它是恒等映射。所以该塔的极限是$X$，由@thm:drvf-lim可知，序列
$$ 0 \to X \to \prod\nolimits_n X_n \xrightarrow{1 - q} \prod\nolimits_n X_n \to 0 $$ {#eq:dcat-cotelescope}
正合。设$X_n \to I_n$是到下有界的单射模复形的准同构。由@prop:resl-qis-hom可知，在差一个同伦的意义下，存在在$q_n$上的态射$p_n\colon I_{n+1} \to I_n$。令$I$是$1 - p$在$\prod I_n$上的锥，再移位$-1$。它的各项都是单射模，并且由@lem:dcat-k-closure可知它是 K-单射的。

模的积是正合的，所以$\prod X_n \to \prod I_n$是准同构。与第一部分一样，它给出从$\operatorname{cone}(1 - q)[-1]$到$I$的准同构。从$X$到$\operatorname{cone}(1 - q)[-1]$的态射$x \mapsto ((x_n)_n, 0)$也是准同构。这是@prop:lexh-ses-cone对@eq:dcat-cotelescope的对偶。复合映射$X \to I$正是我们需要的。
:::

所以，$\mathsf{D}(R)$中每个态射群都不用加屋顶（不用分别取 K-投射分解和 K-单射分解）就能计算。对于所有$R$-模复形$X$和$Y$，其中$P \to X$和$Y \to I$如定理中所述，
$$ \operatorname{Hom}_{\mathsf{D}(R)}(X, Y[n]) \cong H^n\operatorname{Hom}^\bullet(P, Y) \cong H^n\operatorname{Hom}^\bullet(X, I) . $$ {#eq:dcat-hom-unbounded}
特别地，它是一个集合。K-投射复形构成$\mathsf{K}(R)$的一个满三角子范畴，它与$\mathsf{D}(R)$等价；K-单射复形也一样。

第二部分利用了模的乘积是精确的性质。对于层来说，这一性质不成立，因此该证明在此不适用。但该命题仍为真，只是需要其他证明方法。

::: theorem thm:dcat-spaltenstein (层与格罗滕迪克范畴) {lean="none: the proof needs K-injective resolutions of unbounded complexes, which Mathlib does not have"}
1. 设$\mathcal{O}$是空间上的环层。每个$\mathcal{O}$-模层复形都存在到某个 K-单射复形的准同构。
2. 在格罗滕迪克范畴中的每一个复形都具有同样的性质。
:::

第一部分是斯帕尔滕斯坦@spaltenstein1988的一个定理，第二部分在@alonsojeremiassouto2000中得到证明。我们不给出证明。由此可知，对于每个格罗滕迪克范畴$\mathcal{A}$，$\operatorname{Hom}(X, Y)$是$\mathsf{D}(\mathcal{A})$中的一个集合。

::: check chk:dcat-unbounded
1. 域上向量空间的每个复形都是 K-投射的吗？
2. 在第1部分的证明中，为什么映射$1 - i$是@eq:dcat-telescope的单射？
3. 设$P$是 K-投射的且无环的。证明$P$是可缩的。
:::
