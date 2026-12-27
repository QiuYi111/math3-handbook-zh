---
title: 泛性质
---

## 导出范畴上的最佳函子

设$\mathcal{A}$是阿贝尔范畴，设$\mathcal{K}$是$\mathsf{K}(\mathcal{A})$、$\mathsf{K}^+(\mathcal{A})$或$\mathsf{K}^-(\mathcal{A})$。设$Q\colon \mathcal{K} \to \mathcal{D}$是商去无环复形所得的范畴，于是$\mathcal{D}$是$\mathsf{D}(\mathcal{A})$、$\mathsf{D}^+(\mathcal{A})$或$\mathsf{D}^-(\mathcal{A})$。设$F\colon \mathcal{K} \to \mathcal{T}$是三角函子。如果$F$不把无环复形映到$0$，那么没有函子$G$满足$GQ = F$。我们找在单侧（@fig:tdrf-universal）最接近$F$的函子。

::: definition def:tdrf-right (全导出函子)
$F$在右边的**全导出函子**，是函子$\mathbf{R}F\colon \mathcal{D} \to \mathcal{T}$连同如下形式的自然变换$\eta\colon F \to \mathbf{R}F \circ Q$。对每个函子$G\colon \mathcal{D} \to \mathcal{T}$和每个自然的$\theta\colon F \to G \circ Q$，恰有一个自然的$\bar\theta\colon \mathbf{R}F \to G$满足
$$ \theta_A = \bar\theta_A \circ \eta_A \quad \text{for all } A . $$ {#eq:tdrf-universal}
左边的全导出函子是函子$\mathbf{L}F$连同$\varepsilon\colon \mathbf{L}F \circ Q \to F$，使得每个$G \circ Q \to F$都以唯一的方式经由$\varepsilon$分解。
:::

::: lean def:tdrf-right
:::

::: figure fig:tdrf-universal {fig=a10-tdrf-universal width=0.9}
泛性质。这个三角形不交换，但$\eta$从$F$指向绕道$\mathcal{D}$的路径。其他任何绕道$G$连同变换$\theta$，都经由$\mathbf{R}F$得到它。
:::

所以$\mathbf{R}F$在唯一同构意义下唯一。用F6的语言说，它是$F$沿$Q$的左Kan扩张（@def:kan-left），而$\mathbf{L}F$是右Kan扩张。对加法函子$F\colon \mathcal{A} \to \mathcal{B}$，记$\mathbf{R}F\colon \mathsf{D}^+(\mathcal{A}) \to \mathsf{D}(\mathcal{B})$为$\mathsf{K}^+(\mathcal{A}) \to \mathsf{K}(\mathcal{B}) \to \mathsf{D}(\mathcal{B})$的导出函子。同样地，$\mathbf{L}F$从$\mathsf{D}^-(\mathcal{A})$出发。

## 存在性

::: definition def:tdrf-adapted (适配类) {lean="none: Mathlib has no adapted classes for a triangulated functor"}
设$\mathcal{L}$是$\mathcal{K}$的对象类，它对同构、平移和三角形的第三个对象封闭。如果下面两条成立，它就是函子$F$在右边的**适配类**：

1. 对$\mathcal{K}$的每个对象$A$，存在准同构$A \to L$，且$L \in \mathcal{L}$；
2. 对每个无环的 $L \in \mathcal{L}$，对应一个 $F(L) = 0$。

在左边，准同构是$L \to A$。
:::

::: theorem thm:tdrf-existence (导出函子的存在) {lean="none: this library has the statement only for injective objects, not for an adapted class"}
设$\mathcal{L}$是$F$在右边的适配类。

1. 若$\mathbf{R}F$存在，则它是三角函子，且$\eta_L$在$L \in \mathcal{L}$上是同构。
2. 如果$s\colon A \to L$是到$L \in \mathcal{L}$的准同构，那么$\mathbf{R}F(A) \cong F(L)$，且$\eta_A$化为$F(s)$。

左边对形如$L \to A$的准同构也一样。
:::

::: proof
我们用两个注记。(a) 如果$Q(g) = 0$对$g\colon A \to B$成立，就存在准同构$r\colon B \to N$，使得$N \in \mathcal{L}$且$rg = 0$在$\mathcal{K}$中。由@thm:tria-fractions，对任何准同构$t$都有$gt = 0$。所以$g$以$A \to C \xrightarrow{h} B$的形式经由$t$的第三个对象$C$分解。由于$C$无环，从$B$到$h$的第三个对象的态射是准同构，它与$g$的复合是$0$。现在再处理$\mathcal{L}$的一个对象。(b) 对$\mathcal{L}$中对象之间的每个准同构$s$，$F(s)$都是同构，因为$s$的第三个对象无环且属于$\mathcal{L}$。

*$\mathcal{L}$的商范畴。* 设$\mathcal{L}_0$是$\mathcal{L}$中无环对象的类。由@thm:tria-verdier-quotient，$F$限制到$\mathcal{L}$上是$\bar{F}Q_{\mathcal{L}}$，连同三角函子$\bar{F}\colon \mathcal{L}/\mathcal{L}_0 \to \mathcal{T}$。包含映射给出三角函子$J\colon \mathcal{L}/\mathcal{L}_0 \to \mathcal{D}$。

*$J$是等价。* 由条件1，$\mathcal{D}$的每个对象都同构于某个$L$。$\mathcal{D}$中的态射$L \to M$是带有准同构$t$的屋顶$L \xrightarrow{g} Y \xleftarrow{t} M$（@prop:dcat-roofs）。取准同构$r\colon Y \to N$，使$N \in \mathcal{L}$成立。则$L \xrightarrow{rg} N \xleftarrow{rt} M$是同一个态射，且它来自$\mathcal{L}/\mathcal{L}_0$。所以$J$是满的。$\mathcal{L}/\mathcal{L}_0$的态射是准同构的逆乘以$g$。如果它在$\mathcal{D}$中是$0$，那么$Q(g) = 0$，并且如(a)中那样$rg = 0$。由于$r$在$\mathcal{L}/\mathcal{L}_0$中可逆，$g = 0$在那里也成立，所以$J$是忠实的。

*函子。* 对每个$A$，选取准同构$s_A\colon A \to L_A$，使$L_A \in \mathcal{L}$成立，并对$L \in \mathcal{L}$令$s_L = 1$。恰有一个函子$P\colon \mathcal{D} \to \mathcal{L}/\mathcal{L}_0$，满足$P(A) = L_A$，且使$Q(s_A)$成为自然同构$1 \to JP$。它是$J$的伴随，所以由@thm:tria-adjoint知它是三角函子。令
$$ \mathbf{R}F = \bar{F}P, \qquad \eta_A = F(s_A)\colon F(A) \to F(L_A) . $$ {#eq:tdrf-formula}

*$\eta$是自然的。* 设$f\colon A \to B$是$\mathcal{K}$的态射。把$P(f)$写成$\mathcal{L}$中的屋顶$L_A \xrightarrow{g} M \xleftarrow{t} L_B$。于是$gs_A$和$ts_Bf$在$\mathcal{D}$中相等。由(a)，在扩大$M$后它们也在$\mathcal{K}$中相等。所以$F(g)F(s_A) = F(t)F(s_B)F(f)$，且由(b)，$F(t)$可逆。这说明$\mathbf{R}F(f)\eta_A = \eta_BF(f)$。

*泛性质。* 设$\theta\colon F \to GQ$是自然的。在$\mathcal{L}$上必须取$\bar\theta_L = \theta_L$，因为$\eta_L = 1$。于是同构$Q(s_A)$确定了$\bar\theta_A$，因为$P(s_A) = 1$：
$$ \bar\theta_A = G(s_A)^{-1} \circ \theta_{L_A} . $$ {#eq:tdrf-theta}
所以至多有一个$\bar\theta$。在$\mathcal{L}$上，变换$\theta$对$\mathcal{L}$的态射和准同构的逆都是自然的，所以它是自然变换$\bar{F} \to GJ$。于是@eq:tdrf-theta是自然复合$\bar{F}P \to GJP \cong G$。最后$\bar\theta_A\eta_A = G(s_A)^{-1}\theta_{L_A}F(s_A) = \theta_A$。

第2部分成立，因为可以取$s_A = s$。左边是对$\mathcal{A}^{\mathrm{op}}$的同一陈述。
:::

@fig:tdrf-recipe是计算的规则。

::: figure fig:tdrf-recipe {fig=a10-tdrf-recipe width=0.95}
计算法则。把$A$换成适配类中的对象$L$，再作用$F$。如果选了另一个对象$L'$，适配类内有两个准同构$L \to N \leftarrow L'$把它与$L$连接起来，而$F$使它们成为同构。
:::

我们需要的例子如下。

::: proposition prop:tdrf-classes (四个适配类) {lean="none: the statement uses adapted classes for a triangulated functor, which Mathlib does not have"}
设$F\colon \mathcal{A} \to \mathcal{B}$是加法函子。

1. 如果$\mathcal{A}$有足够的内射对象，则有下界的单射对象复形是$F$在$\mathsf{K}^+(\mathcal{A})$上的适配类。
2. 如果$F$还是左正合的，则有下界的$F$-无环对象复形也构成一个适配类。
3. 模的K-内射复形是$\mathsf{K}(R)$上每个三角函子的适配类。
4. 在左边，模的K-投射复形构成适配类。如果$\mathcal{A}$有足够的投射对象，则有上界的投射对象复形也是适配类；如果$F$右正合，则有上界的$F$-无环对象复形也是适配类。

在第1、2部分中，$\mathcal{A}$的对象$A$对应的对象$\mathbf{R}F(A)$的上同调是$H^i(\mathbf{R}F(A)) = R^iF(A)$。对复形来说，这些是@def:grss-hyperderived的超导出函子。
:::

::: proof
这些类（在$\mathcal{K}$中至同构）对平移和锥封闭。由@thm:resl-complex-injective和@thm:dcat-unbounded，分解存在。第1或第3部分中的无环复形$L$有$\operatorname{Hom}_{\mathcal{K}}(L, L) = 0$，所以$L \cong 0$且$F(L) \cong 0$。第2部分用@lem:drvf-acyclic-complex。第4部分是对偶的。最后一个结论是公式$\mathbf{R}F(A) = F(I)$。
:::

函子$\mathbf{R}F$保留的不只是群$R^iF(A)$。短正合序列给出一个三角形，$\mathbf{R}F$把它映成三角形，它的上同调序列就是@thm:drvf-long-exact的。如果$F$正合，则所有复形是适配类，且$\mathbf{R}F = F$（@exr:tdrf-exact）。

::: example ex:tdrf-hom-two (一个不是无环的对象)
设$F = \operatorname{Hom}(\mathbb{Z}/2, -)$作用在阿贝尔群上。则$F(\mathbb{Z}) = 0$。内射分解$\mathbb{Q} \to \mathbb{Q}/\mathbb{Z}$给出$F(\mathbb{Q}) = 0$，以及次数$1$中的$F(\mathbb{Q}/\mathbb{Z}) = \mathbb{Z}/2$。所以$\mathbf{R}F(\mathbb{Z}) = \mathbb{Z}/2[-1]$，而$\eta_{\mathbb{Z}} = 0$远非同构。
:::

::: check chk:tdrf-universal
1. 设$F\colon \mathcal{K} \to \mathcal{T}$把所有无环复形映到$0$。由定义求$\mathbf{R}F$和$\eta$。
2. 计算$\mathbf{R}F(\mathbb{Z}/4)$从$F = \operatorname{Hom}(\mathbb{Z}/2, -)$的一个单射分解中得出。
3. 为什么@def:tdrf-adapted的条件2对所有阿贝尔群组成的复形范畴和$F = \operatorname{Hom}(\mathbb{Z}/2, -)$不成立？
:::
