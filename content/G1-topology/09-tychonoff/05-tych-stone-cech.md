---
title: 斯通-切赫紧化
---

@def:tcpt-one-point的单点紧化向局部紧豪斯多夫空间添加尽可能少的点。本节添加尽可能多的点。由@thm:ury-cube-embedding知，完全正则空间$X$嵌入立方体$[0, 1]^J$中。由@thm:tych-tychonoff知该立方体是紧的，所以$X$在其中的闭包是紧致豪斯多夫空间，它把$X$作为稠密子空间包含在内。这个闭包具有泛性质。

::: definition def:tych-stone-cech (斯通-切赫紧化)
设$X$是完全正则空间。$X$的一个**斯通-切赫紧化**是一个紧致豪斯多夫空间$\beta X$，带有一个像稠密的嵌入$\iota \colon X \to \beta X$，并具有以下延拓性质。对每个到紧致豪斯多夫空间$K$的连续映射$f \colon X \to K$，存在唯一的连续映射$\bar{f} \colon \beta X \to K$满足$\bar{f} \circ \iota = f$。
:::

::: lean def:tych-stone-cech
:::

::: theorem thm:tych-stone-cech (存在性与唯一性) {lean="none: this library has only the existence, not the uniqueness"}
每个完全正则空间$X$都有斯通-切赫紧化。若$(\beta X, \iota)$和$(\beta' X, \iota')$是两个这样的紧化，则存在同胚$h \colon \beta X \to \beta' X$满足$h \circ \iota = \iota'$。
:::

::: proof
首先说明映射的唯一性。设$g_1, g_2 \colon Z \to K$连续，$K$为豪斯多夫空间。若$g_1(z) \ne g_2(z)$，则分别包含$g_1(z)$和$g_2(z)$的不相交开集可以给出一个包含$z$的开集，在这个开集上$g_1 \ne g_2$。所以满足$g_1 = g_2$的集合是闭集。若它是稠密的，则$g_1 = g_2$。

存在性。令$J$为连续映射$X \to [0, 1]$的集合，令$e \colon X \to [0, 1]^J$为嵌入$e(x) = (u(x))_{u \in J}$（其中@thm:ury-cube-embedding）。令$\beta X$为$e(X)$的闭包，并令$\iota = e$。由@thm:tych-tychonoff知该立方体是紧的，由@prop:tych-hausdorff-product知它是豪斯多夫空间。所以由@thm:tcpt-closed-subset知$\beta X$是紧致豪斯多夫空间，且$e(X)$在其中稠密。

设$f \colon X \to K$连续，$K$为紧致豪斯多夫空间。由@thm:sax-compact-normal知空间$K$是正规的，因此它是完全正则的。令$I$为连续映射$K \to [0, 1]$的集合，令$e_K \colon K \to [0, 1]^I$为其嵌入。对于$g \in I$，映射$g \circ f$属于$J$。用$\varphi(t)_g = t_{g \circ f}$定义$\varphi \colon [0, 1]^J \to [0, 1]^I$。$\varphi$的每个坐标都是投影，所以由@thm:spq-product-universal知$\varphi$是连续的。对于$x \in X$，有$\varphi(e(x)) = (g(f(x)))_{g \in I} = e_K(f(x))$。

由@thm:tcpt-image知集合$e_K(K)$是紧的，所以由@thm:tcpt-compact-closed知它在立方体中是闭集。它包含$\varphi(e(X))$，且$\varphi$是连续的，所以它包含$\varphi(\beta X)$。把$\bar{f} = e_K^{-1} \circ \varphi$定义在$\beta X$上。它是连续的，因为$e_K$是嵌入，且$\bar{f}(e(x)) = f(x)$。根据前面的注记，$\bar{f}$是唯一的。

唯一性。把$\beta X$的性质用于$\iota'$，把$\beta' X$的性质用于$\iota$。这给出连续映射$h \colon \beta X \to \beta' X$和$k \colon \beta' X \to \beta X$，满足$h \circ \iota = \iota'$和$k \circ \iota' = \iota$。于是$k \circ h$与恒等映射在稠密集$\iota(X)$上一致，所以由前面的注记知$k \circ h$是恒等映射。同样地，$h \circ k$是恒等映射，因此$h$是同胚。
:::

E. 切赫在1937年用这种方法构造了$\beta X$，作为立方体中的闭包[@cech1937]。同年，M. H. 斯通通过另一种方法发现了它，这种方法处理闭集与布尔代数[@stone1937]。

## 自然数上超滤子构成的空间

对于离散空间，斯通-切赫紧化有具体的形式。我们对$\mathbb{N}$来做。令$\beta \mathbb{N}$为$\mathbb{N}$上所有超滤子的集合。对$A \subseteq \mathbb{N}$，令$\hat{A} = \{ \mathcal{U} \in \beta \mathbb{N} : A \in \mathcal{U} \}$。对$n \in \mathbb{N}$，令$\iota(n)$为所有包含$n$的集合构成的主超滤子。

::: theorem thm:tych-beta-n (自然数上的超滤子)
1. $\hat{A}$构成$\beta \mathbb{N}$上一个拓扑的基础，每个$\hat{A}$都是开集也是闭集。
2. 在此拓扑下，$\beta \mathbb{N}$是一个紧致豪斯多夫空间，且$\iota$是离散空间$\mathbb{N}$的嵌入，其像集稠密。
3. 设$f \colon \mathbb{N} \to K$是到紧豪斯多夫空间$K$的一个映射。对$\mathcal{U} \in \beta \mathbb{N}$，令$\bar{f}(\mathcal{U})$为像超滤子$f(\mathcal{U})$的极限。那么$\bar{f}$是连续的，且$\bar{f} \circ \iota = f$。

所以$(\beta \mathbb{N}, \iota)$是$\mathbb{N}$的Stone-Čech紧化。
:::

::: proof
1. 一个超滤子包含$A \cap B$当且仅当它包含$A$和$B$，所以$\hat{A} \cap \hat{B} = \widehat{A \cap B}$。又有$\hat{\mathbb{N}} = \beta \mathbb{N}$。所以集合$\hat{A}$构成一个基。每个超滤子恰好包含$A$和$\mathbb{N} \setminus A$中的一个，所以$\hat{A}$的补集是开集$\widehat{\mathbb{N} \setminus A}$。

2. 如果$\mathcal{U} \ne \mathcal{V}$，那么有某个$A$在$\mathcal{U}$中而不在$\mathcal{V}$中，所以$\mathbb{N} \setminus A \in \mathcal{V}$。不相交的开集$\hat{A}$和$\widehat{\mathbb{N} \setminus A}$把$\mathcal{U}$和$\mathcal{V}$分开。为证明紧致性，把$\mathcal{U}$映到它在康托尔立方体$\{ 0, 1 \}^{\mathcal{P}(\mathbb{N})}$中的指示函数$\chi_{\mathcal{U}}$。这个映射是单射。函数$\chi$是$\mathcal{P}(\mathbb{N})$上的指示函数，当且仅当$\chi(\varnothing) = 0$，并且对所有$A$和$B$，有$\chi(A \cap B) = \min(\chi(A), \chi(B))$和$\chi(A) + \chi(\mathbb{N} \setminus A) = 1$。每个条件只涉及有限多个坐标，所以它在闭集上成立。因此$\beta \mathbb{N}$的像是闭集，并且由@thm:tych-cantor-cube和@thm:tcpt-closed-subset可知它是紧的。立方体的子基本开集$\chi(A) = 1$和$\chi(A) = 0$与像的交集分别是$\hat{A}$和$\widehat{\mathbb{N} \setminus A}$的像。所以这个映射是其像上的同胚，且$\beta \mathbb{N}$是紧的。接下来，$\widehat{\{ n \}} = \{ \iota(n) \}$，所以点$\iota(n)$是孤立的，且$\iota$是离散空间$\mathbb{N}$的嵌入。非空的$\hat{A}$满足$A \ne \varnothing$，且对每个$a \in A$，它包含$\iota(a)$。所以$\iota(\mathbb{N})$是稠密的。

3. 由@prop:fil-image-ultrafilter可知，像$f(\mathcal{U})$是$K$上的超滤子。由@thm:fil-compact-ultrafilters可知它收敛，且其极限是唯一的，因为$K$是豪斯多夫空间。所以$\bar{f}$是良定义的。$\iota(n)$的像是点$f(n)$处的主超滤子，它收敛到$f(n)$。$\bar{f}$的连续性由@exr:tych-beta-n-extension给出。

从离散空间$\mathbb{N}$出发的每个映射都是连续的，所以第2和第3部分给出了@def:tych-stone-cech的性质。$\bar{f}$的唯一性由@thm:tych-stone-cech的证明中的注记得出。
:::

@fig:tych-beta-n展示了偶数的基本开集$\hat{A}$。主超滤子很少：只有可数多个。$\beta \mathbb{N}$中其他每个点都是自由超滤子，其存在需要超滤子引理，即@thm:club-ultrafilter-exists。这样的超滤子有很多。

::: proposition prop:tych-beta-n-size ($\beta \mathbb{N}$的大小)
$\beta \mathbb{N}$的空间有$2^{\mathfrak{c}}$个点，其中$\mathfrak{c}$是$\mathbb{R}$的基数。
:::

上界很容易，因为超滤子是$\mathcal{P}(\mathbb{N})$的一个子集，而$\mathcal{P}(\mathcal{P}(\mathbb{N}))$有$2^{\mathfrak{c}}$个元素。我们不证明下界；Engelking 在 [@engelking1989] 中给出了证明。

::: figure fig:tych-beta-n {fig=g1-tych-beta-n width=0.9}
$\beta \mathbb{N}$的空间。点$\iota(0), \iota(1), \dots$位于一条直线上且是孤立的；自由超滤子构成右侧的闭集。偶数集合$\hat{A}$$A$被涂色。它包含点$\iota(n)$中$n$为偶数的点以及包含$A$的自由超滤子。其补集，即奇数集合，也是开集。
:::

一个有界实数序列$(x_n)$是从$\mathbb{N}$到一个紧区间的一个映射。由第3部分可知，它可延拓至$\beta \mathbb{N}$。在自由超滤子$\mathcal{U}$处的延拓值是沿$\mathcal{U}$的序列$(x_n)$的极限，且对每个有界序列都存在。这样的极限为每个有界序列提供了一种赋值方式，该方式在收敛序列上与通常的极限一致。

::: check chk:tych-stone-cech
1. 紧Hausdorff空间$X$的Stone-Čech紧化是什么？
2. 对有限集$A = \{ 0, 1, 2 \}$，集合$\hat{A}$是有限的吗？
3. 设 $x_n = (-1)^n$，且设 $\mathcal{U}$是一个包含偶数的自由超滤子。$\bar{x}(\mathcal{U})$是什么？
:::
