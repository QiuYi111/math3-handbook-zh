---
title: 乘积与极限
---

## 上积

设$A$和$B$是$G$-模。本节中，$A \otimes B$是$\mathbb{Z}$上的张量积，作用为$g(a \otimes b) = ga \otimes gb$。$A$的不变元与$B$的不变元的乘积是$A \otimes B$的不变元。**群上同调中的上积**把这一乘积推广到所有次数。

::: definition def:grco-cup (上积) {lean="none: Mathlib has no the cup product on group cohomology"}
设$x \in C^p(G, A)$和$y \in C^q(G, B)$。它们的*上积*$x \cup y \in C^{p+q}(G, A \otimes B)$是
$$ (x \cup y)(g_1, \dots, g_{p+q}) = x(g_1, \dots, g_p) \otimes g_1 \cdots g_p \, y(g_{p+1}, \dots, g_{p+q}) . $$ {#eq:grco-cup}
:::

该公式在@eq:grco-bar-homogeneous的元组上更便于使用。设$X\colon F_p \to A$是$G$-模的同态，满足$X([g_1 | \cdots | g_p]) = x(g_1, \dots, g_p)$，并设$Y\colon F_q \to B$属于$y$。则$x \cup y$属于
$$ (X \cup Y)(g_0, \dots, g_{p+q}) = X(g_0, \dots, g_p) \otimes Y(g_p, \dots, g_{p+q}) . $$ {#eq:grco-cup-homogeneous}
因此路径在其拐角$g_p$处被切开。第一段送入$X$，第二段送入$Y$。

::: proposition prop:grco-cup-rules (杯积的规则) {lean="none: the statement uses the cup product on group cohomology, which Mathlib does not have"}
1. $d(x \cup y) = dx \cup y + (-1)^p x \cup dy$。因此有双线性乘积$H^p(G, A) \times H^q(G, B) \to H^{p+q}(G, A \otimes B)$。
2. 乘积是结合的，且$1 \in H^0(G, \mathbb{Z})$是它的单位元。
3. 设$0 \to A' \to A \to A'' \to 0$是精确的，且在经过$\otimes B$后仍保持精确。则$\delta(x \cup y) = \delta(x) \cup y$对$x \in H^p(G, A'')$成立。若序列在经过$B \otimes$后仍保持精确，则$\delta(y \cup x) = (-1)^q y \cup \delta(x)$对$y \in H^q(G, B)$成立。
4. 设$t\colon B \otimes A \to A \otimes B$交换两个因子。则$t(y \cup x) = (-1)^{pq} x \cup y$。
5. 对于$G$的子群$H$，$\operatorname{res}(x \cup y) = \operatorname{res}(x) \cup \operatorname{res}(y)$。若指数有限，则对$z \in H^p(H, A)$，$\operatorname{cor}(z \cup \operatorname{res}(y)) = \operatorname{cor}(z) \cup y$。
:::

::: proof
*第一部分.* 每次去掉@eq:grco-cup-homogeneous中的一个项。在$dX \cup Y$中，代入$(g_0, \dots, g_{p+q+1})$时，去掉了$g_0, \dots, g_{p+1}$这些项。含有$i \leq p$的项出现在$d(X \cup Y)$中。项$i = p+1$是$(-1)^{p+1} X(g_0, \dots, g_p) \otimes Y(g_{p+1}, \dots)$。在$(-1)^pX \cup dY$中，去掉了$g_p, \dots, g_{p+q+1}$这些项。第一项是$(-1)^pX(g_0, \dots, g_p) \otimes Y(g_{p+1}, \dots)$，其余各项以相同的符号出现在$d(X \cup Y)$中。两个多出来的项相互抵消。因此，余循环的乘积仍是余循环，余循环与余上边缘的乘积是余上边缘。

*第二部分.* 由@eq:grco-cup-homogeneous可知：三个因式在两处转角处截断一条路径。

*第三部分.* 把余循环$X$提升为取值于$A$的上链$\tilde X$。由第一章中关于$\delta$的规则，$d\tilde X$是$\delta(x)$的一个余循环。上链$\tilde X \cup Y$提升了$X \cup Y$，并且由第1部分可知$d(\tilde X \cup Y) = d\tilde X \cup Y$。按另一种顺序，有$d(Y \cup \tilde X) = (-1)^qY \cup d\tilde X$。

*第4部分。* 设 $F$ 为杠分解。$\mathbb{Z}$ 上的复形 $F \otimes F$，带有 $G$ 的对角作用，由自由 $G$-模组成：$G$ 自由作用在集合 $G^{p+1} \times G^{q+1}$ 上，它是 $F_p \otimes F_q$ 的一组基。态射 $F \to \mathbb{Z}$ 是阿贝尔群复形的同伦等价，$F \otimes F \to \mathbb{Z} \otimes \mathbb{Z} = \mathbb{Z}$ 也是如此。因此 $F \otimes F$ 是 $\mathbb{Z}$ 的自由分解。映射
$$ \Delta(g_0, \dots, g_n) = \sum_{p=0}^{n} (g_0, \dots, g_p) \otimes (g_p, \dots, g_n) $$
是复形的态射$F \to F \otimes F$，这可从第1部分的计算得出。交换映射$\tau(a \otimes b) = (-1)^{pq} b \otimes a$也是同态，其中$a \in F_p$和$b \in F_q$。态射$\Delta$和$\tau\Delta$提升$\mathbb{Z}$的恒等映射，所以它们同伦（@thm:resl-comparison）。设$X$和$Y$为余循环。那么$Y \otimes X$在$F_q \otimes F_p$之外为$0$，它是$F \otimes F$上的余循环，并且$Y \cup X = (Y \otimes X)\Delta$。因此$t(Y \cup X)$与它属于同一个类
$$ t(Y \otimes X)\tau\Delta = (-1)^{pq}(X \otimes Y)\Delta = (-1)^{pq} X \cup Y . $$

*第五部分.* 第一条规则对有上链成立。对于第二条规则，设$Z$关于$H$线性，$Y$关于$G$线性。那么对$\Delta(c)$中含有$c \in F_{p+q}$的每一项$c' \otimes c''$，都有$g(Z \otimes Y)(g^{-1}c' \otimes g^{-1}c'') = gZ(g^{-1}c') \otimes Y(c'')$。对$g$求和得到$\operatorname{Tr}(Z \cup Y) = \operatorname{Tr}(Z) \cup Y$。
:::

设$R$是一个交换环，$G$通过环的自同构作用于它。那么乘法$R \otimes R \to R$使$H^\ast(G, R) = \bigoplus_n H^n(G, R)$成为一个分次环，并且其中$yx = (-1)^{pq}xy$。

::: proposition prop:grco-cyclic-ring (循环群的上同调环) {lean="none: the statement uses the cup product on group cohomology, which Mathlib does not have"}
$H^\ast(C_n, \mathbb{Z}) = \mathbb{Z}[t]/(nt)$，其中生成元$t$的次数为$2$。对每个$C_n$-模$A$和$i \geq 1$，$x \mapsto t \cup x$都是同构$H^i(C_n, A) \to H^{i+2}(C_n, A)$。
:::

::: proof
设$G = C_n$。来自@thm:grco-cyclic的正合序列$0 \to \mathbb{Z} \xrightarrow{N} \mathbb{Z}[G] \xrightarrow{s-1} \mathbb{Z}[G] \xrightarrow{\varepsilon} \mathbb{Z} \to 0$由自由阿贝尔群组成。它由两个短正合序列拼接而成，中间项为$\mathbb{Z}[G]$，并且在$\otimes A$后仍保持正合。映射$g \otimes a \mapsto g \otimes g^{-1}a$是从$\mathbb{Z}[G] \otimes A$到同一个群（仅在前一个因子上有作用）的同构。由于$G$有限，这个模是$\operatorname{Coind}_1^GA$，它的上同调在正次数上为$0$。因此，这两个连接映射
$$ H^i(G, A) \xrightarrow{\ \delta\ } H^{i+1}(G, I_G \otimes A) \xrightarrow{\ \delta\ } H^{i+2}(G, A) $$
对$i \geq 1$是同构，对$i = 0$是满射。设$t = \delta\delta(1) \in H^2(G, \mathbb{Z})$。由@prop:grco-cup-rules的第3部分，$\delta\delta(x) = \delta\delta(1 \cup x) = t \cup x$。当$A = \mathbb{Z}$时，映射$\mathbb{Z} = H^0 \to H^2 \cong \mathbb{Z}/n$是满射，所以$t$生成$H^2$。于是对所有$i \geq 1$，$t^i$生成$H^{2i} \cong \mathbb{Z}/n$，而奇数次为$0$。
:::

## 紧有限群

一个*紧有限群*是有限群$G = \varprojlim G_i$的极限。它的拓扑中，映射$G \to G_i$的核以及它们的有限交构成$1$的邻域基。因此开正规子群$U$构成这样的邻域基，并且每个$G/U$都有限。该群是紧致的，因为它是有限集乘积中的闭子集。并且$G = \varprojlim G/U$：从$G$到这个极限的映射是单射，因为所有$U$的交是$1$；它是满射，因为它的像是紧致且稠密的。两个例子是$\widehat{\mathbb{Z}} = \varprojlim \mathbb{Z}/n$（@fig:grco-profinite）和无限伽罗瓦扩张的伽罗瓦群。

::: definition def:grco-discrete (离散模) {lean="none: the definition is left to a later pass, with the results that use it"}
设$G$是一个紧有限群。一个**离散$G$-模**是$G$-模$A$，其中每个元素的稳定子群都是开的。设$C^n_c(G, A)$是*连续*函数$G^n \to A$构成的群，其中$A$带有离散拓扑。复形$C^\bullet_c(G, A)$带有微分@eq:grco-cochain，它的上同调是$H^n(G, A)$。作用$G \times A \to A$是连续的，因为稳定子群是开的。因此，连续函数的微分也是连续的。
:::

一个模是离散的，当且仅当$A = \bigcup_U A^U$在开正规$U$上成立。对于紧有限群，符号$H^n(G, A)$总是这个意思。如果$G$有限，它就是旧的含义。

::: theorem thm:grco-profinite (紧有限群的上同调) {lean="none: the statement uses the cohomology of profinite groups with discrete modules, which Mathlib does not have"}
设$G$是投射有限群，$A$是离散$G$-模。

1. $H^n(G, A) = \varinjlim_U H^n(G/U, A^U)$是$U$在开正规子群上的直接极限，映射把余链与$G/V \to G/U$组合，其中$V \subseteq U$。
2. 函子$A \mapsto H^n(G, A)$是$A \mapsto A^G$在离散$G$-模范畴上的导出函子。
:::

::: proof
*第一部分.* 一个取值于$A^U$的$G/U$型余链给出$G^n$上的连续函数。我们证明每个连续$f\colon G^n \to A$都这样产生。在每个点$x \in G^n$附近，存在开正规子群$V$，使$f$在$xV^n$上为常数。由紧致性，有限多个$x_iV_i^n$覆盖$G^n$，故$f$只取有限多个值。取开正规子群$U$，它含于所有$V_i$中，也含于这些值的稳定子中。若$x \in x_iV_i^n$，则$xU^n \subseteq x_iV_i^n$，于是$f$在$xU^n$上为常数，其值属于$A^U$。因此$C^n_c(G, A)$是各$C^n(G/U, A^U)$的并集，且是有向余极限。上同调与有向余极限可交换（@prop:lexh-filtered）。

*第二部分.* 设$0 \to A \to B \to C \to 0$是离散模的正合序列。序列$0 \to C^n_c(G, A) \to C^n_c(G, B) \to C^n_c(G, C) \to 0$正合：把取值于$C$的连续函数与任意选原像的集合映射$C \to B$复合。因此$H^n(G, -)$构成δ函子，且$H^0(G, A) = A^G$。

设$C(G, A)$为满足$(g\varphi)(x) = \varphi(xg)$的连续函数$\varphi\colon G \to A$构成的模。由第1部分，对$n = 1$，每个$\varphi$在某个开正规子群$U$的陪集上为常数，故$U$固定它，该模是离散的。映射$a \mapsto (x \mapsto xa)$把$A$嵌入$C(G, A)$。对$f \in C^n_c(G, C(G, A))$，若$n \geq 1$，令
$$ (\sigma f)(g_1, \dots, g_{n-1})(x) = f(x, g_1, \dots, g_{n-1})(1) . $$
由第1部分，存在开正规子群$U$，使$f$在$U^n$的陪集上为常数。因此$\sigma f$是取值于$C(G, A)$的连续函数。在$\sigma(df)(g_1, \dots, g_n)(x) = (df)(x, g_1, \dots, g_n)(1)$中，第一项是$(xf(g_1, \dots, g_n))(1) = f(g_1, \dots, g_n)(x)$，其余项是$-d(\sigma f)(g_1, \dots, g_n)(x)$的项。因此当$n \geq 1$时$d\sigma + \sigma d = 1$成立，且$H^n(G, C(G, A)) = 0$成立。所以该δ函子在正次数上可消去。

若$I$是内射$G$-模，则$\bigcup_U I^U$在离散模范畴中是内射的，因为$I \mapsto \bigcup_U I^U$是包含函子的右伴随（@prop:resl-adjoint）。因此该范畴有足够多的内射对象，再由@cor:drvf-universal得证。
:::

::: figure fig:grco-profinite {fig=a10-grco-profinite width=0.95}
$\widehat{\mathbb{Z}}$的有限商：群$\mathbb{Z}/2$、$\mathbb{Z}/4$、$\mathbb{Z}/8$，看作分别有$2$、$4$、$8$个点的环。极限上的连续函数只依赖于某个环。彩色点显示了这样的函数在$\mathbb{Z}/4$上以及它在$\mathbb{Z}/8$中的拉回。
:::

由@cor:grco-annihilate，当$n \geq 1$时群$H^n(G, A)$的元素都是有限阶元。因此对平凡模$\mathbb{Q}$有$H^n(G, \mathbb{Q}) = 0$，而$0 \to \mathbb{Z} \to \mathbb{Q} \to \mathbb{Q}/\mathbb{Z} \to 0$给出
$$ H^2(G, \mathbb{Z}) \cong H^1(G, \mathbb{Q}/\mathbb{Z}) = \operatorname{Hom}_c(G, \mathbb{Q}/\mathbb{Z}) , $$ {#eq:grco-characters}
连续同态构成的群。对$G = \widehat{\mathbb{Z}}$，它就是$\mathbb{Q}/\mathbb{Z}$，因为这样的同态由其在$1$处的值决定。无穷群$\mathbb{Z}$满足$H^2(\mathbb{Z}, \mathbb{Z}) = 0$。因此$\widehat{\mathbb{Z}}$和它的稠密子群$\mathbb{Z}$的上同调不同。

::: check chk:grco-cup
1. 设$x \in H^1(G, \mathbb{Z})$。为什么$2(x \cup x) = 0$？
2. $x \mapsto t \cup x$也是同构$H^0(C_n, A) \to H^2(C_n, A)$吗？
3. 求$H^1(\widehat{\mathbb{Z}}, \mathbb{Z}/n)$在平凡作用下的值。
:::
