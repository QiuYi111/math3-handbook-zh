---
title: 上同调
---

本节把第9.1节的余链放到空间的奇异链上。第6章和第7章的每个工具都通过$\operatorname{Hom}(\cdot, G)$得到对偶形式。

## 余链复形

::: definition def:coh-cochain (余链复形)
阿贝尔群的**余链复形**$C$是一族阿贝尔群$C^n$，对每个$n \in \mathbb{Z}$有一个，并带有同态$\delta^n \colon C^n \to C^{n+1}$，使得对每个$n$都有$\delta^{n+1} \circ \delta^n = 0$。$Z^n(C) = \ker \delta^n$中的元素是$n$-余循环，$B^n(C) = \operatorname{im} \delta^{n-1}$中的元素是$n$-余边界。次数为$n$的**上同调群**是商群
$$ H^n(C) = Z^n(C) / B^n(C) . $$ {#eq:coh-cohomology}
:::

这是把次数升高的链复形（@def:shom-chain-complex），所以第6章和第7章的代数仍然适用。*余链映射*$f \colon C \to C'$是一族映射$f^n \colon C^n \to C'^n$，满足$\delta f = f \delta$，并诱导映射$f^* \colon H^n(C) \to H^n(C')$。两个余链映射$f$和$g$之间的*余链同伦*是一族映射$s \colon C^n \to C'^{n-1}$，满足$\delta s + s \delta = f - g$。与链的情形一样（@prop:shom-chain-homotopy），同伦的余链映射在上同调上诱导相同的映射。余链复形的短正合序列$0 \to A \to B \to C \to 0$给出长正合序列
$$ \cdots \to H^n(A) \to H^n(B) \to H^n(C) \xrightarrow{\delta} H^{n+1}(A) \to H^{n+1}(B) \to \cdots $$ {#eq:coh-long-exact}
由@thm:exc-long-exact可知，这是自然的。连接映射将上合因子$c \in C^n$的类映射到$A^{n+1}$中那个映射到$\delta b$的元素的类，其中$b \in B^n$映射到$c$。

余链复形的主要来源是链复形的对偶。设$C$是链复形，$G$是阿贝尔群。定义
$$ \operatorname{Hom}(C, G)^n = \operatorname{Hom}(C_n, G) , \qquad \delta \varphi = \varphi \circ \partial_{n+1} . $$ {#eq:coh-dual}
然后 $\delta \delta \varphi = \varphi \circ \partial \circ \partial = 0$，因此这是一个余链复形。我们用 $H^n(C; G)$ 表示它的上同调。一个链映射 $f \colon C \to C'$ 给出一个余链映射 $f^\sharp \colon \operatorname{Hom}(C', G) \to \operatorname{Hom}(C, G)$，满足 $f^\sharp \varphi = \varphi \circ f$。

::: lemma lem:coh-dual (链映射和链序列的对偶) {lean="none: this library has not stated it yet"}
设$G$是一个阿贝尔群。

1. 如果$s$是链映射$f, g \colon C \to C'$之间的链同伦，则$s^\sharp$（其中$s^\sharp \varphi = \varphi \circ s$）是$f^\sharp$与$g^\sharp$之间的余链同伦。因此，链同伦等价$f$诱导出同构$f^* \colon H^n(C'; G) \to H^n(C; G)$。
2. 设$0 \to A \xrightarrow{i} B \xrightarrow{j} C \to 0$是链复形的短正合序列，且每个$C_n$都是自由的。则$0 \to \operatorname{Hom}(C, G) \xrightarrow{j^\sharp} \operatorname{Hom}(B, G) \xrightarrow{i^\sharp} \operatorname{Hom}(A, G) \to 0$是余链复形的短正合序列。
:::

::: proof
1. 由$\partial s + s \partial = f - g$可得，对于$\varphi \in \operatorname{Hom}(C'_n, G)$，
$$ (\delta s^\sharp + s^\sharp \delta) \varphi = \varphi \circ s \circ \partial + \varphi \circ \partial \circ s = \varphi \circ (f - g) = f^\sharp \varphi - g^\sharp \varphi . $$
如果$g f$和$f g$同伦于恒等映射，则$f^\sharp g^\sharp$和$g^\sharp f^\sharp$余链同伦于恒等映射。所以$f^*$和$g^*$是互逆的同构。
2. 由于$C_n$是自由的，序列$0 \to A_n \to B_n \to C_n \to 0$分裂（@prop:modh-free-splits）。所以$B_n \cong A_n \oplus C_n$，其中$i$和$j$分别是包含映射和投影映射。在$\operatorname{Hom}(A_n \oplus C_n, G) \cong \operatorname{Hom}(A_n, G) \oplus \operatorname{Hom}(C_n, G)$下，映射$j^\sharp$和$i^\sharp$分别是包含映射和投影映射，因此对偶序列是精确的。映射$j^\sharp$和$i^\sharp$与$\delta$相容，因为$i$和$j$与$\partial$相容。
:::

## 奇异上同调

::: definition def:coh-cohomology (奇异上同调) {lean="none: Mathlib has singular homology, but not singular cohomology"}
设$X$是空间，$A \subseteq X$是子空间，$G$是阿贝尔群。奇异$n$-余链群是$C^n(X; G) = \operatorname{Hom}(C_n(X), G)$，即从$X$的奇异$n$-单形到$G$的函数群。以$G$为系数的$X$的**奇异上同调**是
$$ H^n(X; G) = H^n(\operatorname{Hom}(C_\bullet(X), G)) . $$
当$C^n(X, A; G) = \operatorname{Hom}(C_n(X, A), G)$时，相对群是$H^n(X, A; G)$。我们记作$H^n(X) = H^n(X; \mathbb{Z})$。
:::

一个$C^n(X, A; G)$是作用在$X$上的余链，它在$A$的单纯形上为零，因为$C_n(X, A)$由不在$A$中的$X$的单纯形自由生成。映射$f \colon X \to Y$给出余链映射$f^\sharp \varphi = \varphi \circ f_\sharp$以及映射$f^* \colon H^n(Y; G) \to H^n(X; G)$。这里$(g f)^* = f^* g^*$。在度数$0$时，余链是从$X$的点到$G$的函数，而$H^0(X; G)$是從$X$的路径连通分支集合到$G$的函数群（@exr:coh-h0）。

::: theorem thm:coh-cohomology-axioms (奇异上同调的性质) {lean="none: the statement uses singular cohomology, which Mathlib does not have"}
设$G$是一个阿贝尔群。

1. *同伦。* 如果$f, g \colon X \to Y$同伦，则$f^* = g^* \colon H^n(Y; G) \to H^n(X; G)$。
2. *对。* 对于$A \subseteq X$及其包含映射$i \colon A \to X$和$j \colon (X, \emptyset) \to (X, A)$，存在长正合序列，它关于对映射是自然的，
$$ \cdots \to H^n(X, A; G) \xrightarrow{j^*} H^n(X; G) \xrightarrow{i^*} H^n(A; G) \xrightarrow{\delta} H^{n+1}(X, A; G) \to \cdots . $$
3. *切除。* 如果$Z \subseteq A \subseteq X$且$Z$的闭包在$A$的内部，则包含映射诱导出同构$H^n(X, A; G) \to H^n(X \setminus Z, A \setminus Z; G)$。
4. *Mayer-Vietoris。* 如果$A, B \subseteq X$且它们的内部覆盖$X$，则存在长正合序列
$$ \cdots \to H^n(X; G) \to H^n(A; G) \oplus H^n(B; G) \to H^n(A \cap B; G) \xrightarrow{\delta} H^{n+1}(X; G) \to \cdots . $$
5. *点。* 对单点空间$P$，$H^0(P; G) \cong G$，且对所有$n \ne 0$都有$H^n(P; G) = 0$。
:::

::: proof
1. 从$f$到$g$的同伦，由@prop:shom-prism给出从$f_\sharp$到$g_\sharp$的链同伦$P$。由@lem:coh-dual的第1部分，$f^\sharp$与$g^\sharp$余链同伦，所以$f^* = g^*$。
2. 序列$0 \to C_\bullet(A) \to C_\bullet(X) \to C_\bullet(X, A) \to 0$正合，且$C_n(X, A)$自由。由@lem:coh-dual的第2部分，其对偶是余链复形的短正合序列。它的长正合序列@eq:coh-long-exact就是该对的序列。自然性来自@thm:exc-long-exact中的自然性。
3. 设$B = X \setminus Z$和$\mathcal{U} = \{ A, B \}$。$A$和$B$的内部覆盖$X$。设$C^{\mathcal{U}}_\bullet(X)$是由$A$中或$B$中的单形之和组成的链。@prop:exc-small-chains的映射把$A$的链映到$A$的链，所以它们过渡到按$A$的链取商得到的商上。因此$\iota \colon C^{\mathcal{U}}_\bullet(X) / C_\bullet(A) \to C_\bullet(X, A)$是链同伦等价。又$C^{\mathcal{U}}_n(X) / C_n(A) \cong C_n(B) / C_n(A \cap B)$，因为二者都自由生成于不在$A$中的$B$的单形。这个同构与$\partial$可交换。所以包含映射$C_\bullet(B, A \cap B) \to C_\bullet(X, A)$是链同伦等价。由@lem:coh-dual的第1部分，它在$H^n(\cdot; G)$上诱导同构。
4. 证明@thm:exc-mayer-vietoris的序列$0 \to C_\bullet(A \cap B) \to C_\bullet(A) \oplus C_\bullet(B) \to C^{\mathcal{U}}_\bullet(X) \to 0$正合，其中$x \mapsto (x, -x)$和$(y, z) \mapsto y + z$由相应映射给出。群$C^{\mathcal{U}}_n(X)$以$A$或$B$中的单形为自由基。由@lem:coh-dual的第2部分，对偶序列正合，@eq:coh-long-exact给出长正合序列。其前几项为$H^n(\operatorname{Hom}(C^{\mathcal{U}}_\bullet(X), G))$。由@prop:exc-small-chains，包含映射$\iota$是链同伦等价，因此@lem:coh-dual的第1部分把这些群与$H^n(X; G)$等同起来。
5. 在@thm:shom-point、$C_n(P) = \mathbb{Z} \sigma_n$和$\partial \sigma_n$的证明中，$\sigma_{n-1}$对偶数$n \ge 2$成立，$0$对奇数$n$成立。当$\operatorname{Hom}(\mathbb{Z} \sigma_n, G) = G$时，对偶复形为$G \xrightarrow{0} G \xrightarrow{1} G \xrightarrow{0} G \xrightarrow{1} \cdots$，上同调在度$0$处为$G$，在其他度数处为$0$。
:::

同伦等价诱导上同调的同构，可缩空间的上同调同于一点的上同调。对于球面，取@thm:exc-spheres的归纳的双对偶，得到
$$ H^n(S^k; G) \cong G \quad \text{for } n = 0, k , \qquad H^n(S^k; G) = 0 \quad \text{otherwise} , $$ {#eq:coh-spheres}
对于$k \ge 1$。

## 单纯上同调与细胞上同调

对于Delta复形$X$，单纯链$C^\Delta_\bullet(X)$以$X$的单形为自由基。其对偶给出单纯上同调$H^n_\Delta(X; G)$。对于有限复形，$\delta^n$的矩阵是$\partial_{n+1}$的矩阵的转置（@alg:coh-coboundary）。

对于CW复形$X$，第八章构造细胞链复形$C^{\mathrm{CW}}_\bullet(X)$（@def:cell-cellular-complex）。它以$n$维胞腔为自由基，其对偶给出细胞上同调$H^n_{\mathrm{CW}}(X; G)$。

::: proposition prop:coh-cellular (单纯上同调与细胞上同调) {lean="none: the statement uses singular cohomology, which Mathlib does not have"}
设$G$是一个阿贝尔群。

1. 对于Delta复形$X$，@thm:shom-simplicial-singular中的映射$\theta$诱导同构$\theta^* \colon H^n(|X|; G) \to H^n_\Delta(X; G)$。
2. 对于CW复形$X$，对每个$n$，$H^n_{\mathrm{CW}}(X; G) \cong H^n(X; G)$。这里构造出的这个同构不是自然的，因为它来自一个不自然的分裂。
:::

::: proof
1. 映射$\theta \colon C^\Delta_\bullet(X) \to C_\bullet(|X|)$是自由链复形之间的链映射，由@thm:shom-simplicial-singular，它在同调上诱导同构。由第9.5节的@cor:coh-quasi-iso，它在系数为$G$的上同调上也诱导同构。该证明只用到代数。
2. 由@thm:cell-cellular-singular，对每个$n$，$H_n(C^{\mathrm{CW}}_\bullet(X)) \cong H_n(X)$。$C^{\mathrm{CW}}_\bullet(X)$和$C_\bullet(X)$都是自由的。由@thm:coh-uct，自由链复形的同调群在同构意义下决定其同调群。因此这两个上同调群一致。
:::

## 射影平面

取$\mathbb{R}P^2$的Delta复形，其边界为@eq:coh-rp2-boundary。记$v^*, w^*, a^*, \ldots$为对偶基：$a^*$在$a$上取$1$，在其余边上取$0$。$\partial \sigma = b - a + c$和$\partial \tau = a - b + c$的对偶给出
$$ \delta a^* = - \sigma^* + \tau^* , \qquad \delta b^* = \sigma^* - \tau^* , \qquad \delta c^* = \sigma^* + \tau^* , $$ {#eq:coh-rp2-delta}
和 $\delta v^* = - a^* - b^*$，$\delta w^* = a^* + b^*$。

* *次数 $0$。* 余循环是$v^* + w^*$的倍数，即常值函数。所以$H^0(\mathbb{R}P^2) \cong \mathbb{Z}$。
* *次数 $1$。* 上链$x a^* + y b^* + z c^*$的余边界为$(-x + y + z) \sigma^* + (x - y + z) \tau^*$。当$z = x - y$且$z = y - x$时，它是余循环，即当$z = 0$且$x = y$时。余循环是$a^* + b^* = \delta w^*$的倍数，所以$H^1(\mathbb{R}P^2) = 0$。
* *次数 $2$。* 余边界由$\tau^* - \sigma^*$和$\sigma^* + \tau^*$张成。它们包含$2 \sigma^*$，以这两行为行的矩阵的行列式为$-2$。因此$H^2(\mathbb{R}P^2) \cong \mathbb{Z}/2$，由$\sigma^*$的类生成。

模$2$时，三条边的余边界都是$\sigma^* + \tau^*$，且$\delta v^* = \delta w^* = a^* + b^*$。因此$a^* + c^*$是余循环但不是余边界，且对$n = 0, 1, 2$，$H^n(\mathbb{R}P^2; \mathbb{Z}/2) \cong \mathbb{Z}/2$。

整数上同调群为$\mathbb{Z}, 0, \mathbb{Z}/2$（@fig:coh-rp2-cells），而同调群为$\mathbb{Z}, \mathbb{Z}/2, 0$（@prop:shom-rp2）。以$\mathbb{Z}/2$为系数时，这些群与@prop:coh-rp2的同调群一致。第9.5节解释了这两个事实。

::: figure fig:coh-rp2-cells {fig=g5-coh-rp2-cells width=0.9}
$\mathbb{R}P^2$的Delta复形：一个正方形，边为$a$、$b$、$c$，三角形为$\sigma$和$\tau$。（a）整数系数：$c^*$的余边界为$\sigma^* + \tau^*$，各边的余边界给出$2 \sigma^*$，因此$\sigma^*$在$H^2$中的阶为$2$。（b）以$\mathbb{Z}/2$为系数：余循环$a^* + c^*$不是余边界，它生成$H^1$。
:::

::: check chk:coh-cohomology
1. 用只有一个顶点和一条边的Delta复形计算$H^n(S^1)$。
2. 设$X$是有两个道路分支的空间。$H^0(X; \mathbb{Z}/3)$是什么？
3. 在@eq:coh-rp2-delta中，$a^* + c^*$是整数系数的余循环吗？它是系数在$\mathbb{Z}/2$中的余循环吗？
:::
