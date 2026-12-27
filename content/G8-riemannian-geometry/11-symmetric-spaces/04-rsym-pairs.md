---
title: 对称对
---

如果$M$是对称的，且$o \in M$，则对称变换$s_o$按$\varphi \mapsto s_o \varphi s_o$作用于等距变换。这是群的一个对合。现在我们反过来，从带对合的群出发，去构造空间。

::: definition def:rsym-pair (对称对)
设$G$是连通李群，$\sigma \colon G \to G$是光滑同态，满足$\sigma \circ \sigma = \mathrm{id}$和$\sigma \ne \mathrm{id}$，且$G^\sigma = \{g \in G : \sigma(g) = g\}$，其中$(G^\sigma)_0$是$e$的分量。设$K \subseteq G$是紧致子群，且是嵌入子流形，满足
$$ (G^\sigma)_0 \subseteq K \subseteq G^\sigma . $$
则$(G, K)$连同$\sigma$是一个**对称对**。
:::

设$\mathfrak{g}$是$G$的李代数，$\theta = d\sigma_e$。则$\theta^2 = 1$，且$\theta$保持括号运算（@thm:lgp-homomorphism）。令
$$ \mathfrak{k} = \{X \in \mathfrak{g} : \theta X = X\} , \qquad \mathfrak{p} = \{X \in \mathfrak{g} : \theta X = -X\} , \qquad \mathfrak{g} = \mathfrak{k} \oplus \mathfrak{p} . $$
对于$X \in \mathfrak{k}$，我们有$\sigma(\exp tX) = \exp(t\theta X) = \exp tX$，所以$\exp tX \in (G^\sigma)_0 \subseteq K$。在$K$上，我们有$\sigma = \mathrm{id}$，所以$\mathfrak{k}$是$K$的整个李代数。$\theta$的符号给出@fig:rsym-pairs的表格：
$$ [\mathfrak{k}, \mathfrak{k}] \subseteq \mathfrak{k} , \qquad [\mathfrak{k}, \mathfrak{p}] \subseteq \mathfrak{p} , \qquad [\mathfrak{p}, \mathfrak{p}] \subseteq \mathfrak{k} . $$ {#eq:rsym-brackets}
设 $\mathrm{Ad}(g) = d(x \mapsto gxg^{-1})_e$。对于 $k \in K$，我们有 $\sigma(kgk^{-1}) = k\sigma(g)k^{-1}$，所以 $\mathrm{Ad}(k)$与 $\theta$可交换，并将 $\mathfrak{p}$映射到自身。

::: figure fig:rsym-pairs {fig=g8-rsym-pairs width=0.95}
(a) 括号的表@eq:rsym-brackets。(b) 取配对$(\mathrm{SL}(3, \mathbb{R}), \mathrm{SO}(3))$的$\mathfrak{p}$与$\mathfrak{k}$中的元素：一个对称矩阵和一个反对称矩阵，见$3 \times 3$。两个对称矩阵的括号是反对称的。
:::

## 商作为流形

在G4中，一个群作用于一个给定的流形上。这里，该流形需要被构造出来。

::: lemma lem:rsym-quotient (按紧子群作商)
设$K$是李群$G$的紧致子群，且是嵌入子流形，并设$\mathfrak{g} = \mathfrak{k} \oplus \mathfrak{p}$，其中$\mathfrak{p}$是子空间。设$\pi \colon G \to G/K$是投影，$o = \pi(e)$。在$G/K$上存在唯一的光滑流形结构，使得$\pi$是淹没。在此结构下，$G$在$G/K$上光滑作用，且$Y \mapsto \pi(\exp Y)$是从$\mathfrak{p}$中$0$的一个邻域到$o$的一个邻域的微分同胚。
:::

::: proof
*切片。* 设$F \colon \mathfrak{p} \times K \to G$，$F(Y, k) = \exp(Y)k$。它在$(0, e)$处的导数是$(Y, X) \mapsto Y + X$，是一个双射。由于$F(Y, kk') = F(Y, k)k'$，只要$Y$充分小，它对所有$k \in K$在$(Y, k)$处的导数都是双射。并且，对充分小的开集$V \ni 0$，$F$在$V \times K$上是单射。否则，存在$\mathfrak{p}$中的$Y_i, Y_i' \to 0$和$h_i \in K$，满足$\exp(Y_i) h_i = \exp(Y_i')$且$(Y_i, h_i) \ne (Y_i', e)$。于是$h_i \to e$，且$F(Y_i, h_i) = F(Y_i', e)$。当$i$充分大时这是不可能的，因为$F$在$(0, e)$附近是单射。因此$F$是从$V \times K$到$G$的开集上的微分同胚。

*拓扑。* 给$G/K$赋予商拓扑。映射$\pi$是开的，因为对开集$U$，$\pi^{-1}(\pi(U)) = UK$是开的。所以$G/K$有可数基。集合$\{(a, b) : a^{-1}b \notin K\}$在$G \times G$中是开的，因为$K$是闭的。它在开映射$\pi \times \pi$下的像是补集的对角线。所以$G/K$是豪斯多夫空间。

*坐标卡。* 对$g \in G$，设$\psi_g \colon V \to G/K$，$\psi_g(Y) = g\exp(Y)K$。它是单射、连续且开的。若$g\exp(Y)K = h\exp(Y')K$，则$Y'$是$F^{-1}(h^{-1}g\exp(Y))$的第一个分量，是$Y$的光滑函数。所以$\psi_g$的逆映射构成一个图册。在$gF(V \times K)$上，映射$\pi$在坐标卡中是$gF(Y, k) \mapsto Y$，是一个淹没。

*作用与唯一性。* 映射$(a, g) \mapsto \pi(ag)$是光滑的，并且通过淹没$\mathrm{id} \times \pi$分解。所以由@cor:sie-characteristic，作用是光滑的。对于两个结构，同一推论表明$G/K$上的恒等映射是微分同胚。
:::

## 由对称对得到的对称空间

::: theorem thm:rsym-pair (对称对给出对称空间)
设$(G, K)$为对称对，$M = G/K$，并将$\mathfrak{p}$与$T_oM$通过$d\pi_e$等同。

1. 能使$G$以等距变换作用的$M$的度量，对应于$\mathfrak{p}$上被$\mathrm{Ad}(K)$保持的内积。至少存在一个这样的内积。
2. 对每一个这样的度量，$M$都是对称空间，且$s_o(gK) = \sigma(g)K$。
:::

::: proof
*第一部分。* 对$k \in K$和$Y \in \mathfrak{p}$，我们有$k\exp(tY)K = \exp(t \, \mathrm{Ad}(k)Y)K$。所以$x \mapsto kx$在$o$处的导数在$\mathfrak{p}$上是$\mathrm{Ad}(k)$。如果$G$以等距变换作用，则$\mathrm{Ad}(K)$保持$o$处的内积。反之，设$\mathrm{Ad}(K)$保持$\mathfrak{p} = T_oM$的一个内积。用$g$把它移到$gK$上。元素$gk$给出同一个内积，所以它是良定义的，且$G$保持它。在$o$附近，我们可以取$g = \exp Y$，取在$\pi(\exp Y)$处。由@lem:rsym-quotient，它光滑地依赖于点，所以度量是光滑的。

一个保持存在的内积$\mathrm{Ad}(K)$。取任意内积$\langle \, , \rangle'$，作用于$\mathfrak{p}$与$\langle \mathrm{Ad}(k)X, \mathrm{Ad}(k)Y \rangle'$在$k \in K$上的平均值，结合紧群$K$的不变体积，如同@prop:rmet-biinvariant的证明所示。

*第二部分。* 流形$M$是连通的，因为$G$是连通的。由于$\sigma$在$K$上是恒等映射，映射$s(gK) = \sigma(g)K$是良定义的，并且由@cor:sie-characteristic可知它是光滑的。它满足$s \circ s = \mathrm{id}$和$s(\exp(Y)K) = \exp(-Y)K$，对所有$Y \in \mathfrak{p}$成立，所以$ds_o = -1$。对$a \in G$，我们有$s(ax) = \sigma(a)s(x)$。所以$s$在$ao$处的导数是$a^{-1}$的导数、$s$在$o$处的导数以及$\sigma(a)$的导数的乘积，而这些导数都是等距的。因此$s$是等距变换，是$o$处的对称变换。$ao$处的对称变换是$a \circ s \circ a^{-1}$。
:::

::: example ex:rsym-sphere-pair (球面与射影空间)
设$G = \mathrm{SO}(n + 1)$，其中$n \ge 2$，$D = \operatorname{diag}(1, -1, \dots, -1)$，$\sigma(g) = DgD$。满足$\sigma(g) = g$的矩阵有两个块：一个数$\pm 1$，以及一个$\mathrm{O}(n)$中的元素，它们的行列式相同。对$K = (G^\sigma)_0 \cong \mathrm{SO}(n)$得到$G/K = S^n$，对$K = G^\sigma$得到$\mathbb{R}P^n$。所以一个$\sigma$可以给出两个空间。这里$\mathfrak{p}$由非零元素只在第一行和第一列的反对称矩阵组成。
:::

::: example ex:rsym-group-pair (群作为商空间)
设$U = \mathrm{SU}(2)$，$G = U \times U$，$\sigma(a, b) = (b, a)$。则$K = G^\sigma$是对角线，且$(a, b)K \mapsto ab^{-1}$是从$G/K$到$U$的双射。它把$(a, b)$的作用变成$x \mapsto axb^{-1}$。所以$G/K$的度量就是$U$的双不变度量。我们有$\mathfrak{p} = \{(X, -X)\}$，且$(\exp X, \exp(-X))$映到$\exp(2X)$。对每个紧连通李群$U$都成立。对$\mathrm{SU}(2) = S^3$，$1$处的对称变换是$q \mapsto q^{-1} = \bar{q}$。
:::

## 每个对称空间都来自一个对称对

::: proposition prop:rsym-converse (从空间到对称对)
设$M$是对称空间，$\dim M \ge 1$，$o \in M$。设$G$是$\mathrm{id}$在$\operatorname{Iso}(M)$中的连通分支，$K = \{g \in G : go = o\}$，$\sigma(g) = s_o g s_o$。则$(G, K)$是对称对，且$gK \mapsto go$是从$G/K$到$M$的等距变换，这里用的是把$M$的度量搬到$G/K$上所得的度量。
:::

证明用到本书第6.8节中未加证明陈述的一个事实：$\operatorname{Iso}(M)$是作用于$M$的李群[@myerssteenrod1939]。这对紧开拓扑成立。

::: proof
移动变换$\tau_t$属于$G$，因为$t \mapsto \tau_t$是从$\mathrm{id}$出发的连续路径。由@thm:rsym-homogeneous，每个点都是某个移动变换的$\tau_t(o)$，所以$G$是传递的。由@thm:lgp-homogeneous，$K$是闭的李子群，且$g \mapsto go$是纤维为$gK$的淹没映射。所以由@cor:sie-characteristic（两个方向）可知，$G/K \to M$是微分同胚。

*$K$是紧致的。* 设$k_i \in K$。$T_oM$上的线性等距变换$d(k_i)_o$的一个子列收敛到某个$I$。则$k_i(\exp_o v) = \exp_o(d(k_i)_o v) \to \exp_o(Iv)$，对$v$在界内一致成立。所以$k_i$在界内一致地收敛到保持距离的映射$k$。逆映射也一样，所以由@thm:hori-myers-steenrod，$k$是双射且是等距变换。它属于闭群$K$。

*固定群。* 对于$k \in K$，@eq:rsym-conjugate给出$k s_o k^{-1} = s_o$，所以$K \subseteq G^\sigma$。若$g \in G^\sigma$，则$s_o(go) = go$。点$o$在$s_o$的固定点中是孤立的。所以$\{g \in (G^\sigma)_0 : go = o\}$在$(G^\sigma)_0$中既是开集又是闭集，并且包含$e$。因此$(G^\sigma)_0 \subseteq K$。最后$\sigma \ne \mathrm{id}$，因为$\sigma(\tau_t) = \tau_{-t}$对沿过$o$的测地线的推移成立。
:::

::: check chk:rsym-pairs
1. 对于一般的子群$K$和补子群$\mathfrak{p}$，@eq:rsym-brackets的哪一部分不成立？
2. 证明@lem:rsym-quotient时，哪里用到了$K$是紧致的或闭的这一性质？
3. 在@ex:rsym-group-pair中，$K$作用于$T_1U$是什么？
:::
