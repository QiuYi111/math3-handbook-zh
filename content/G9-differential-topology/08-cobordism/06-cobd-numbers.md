---
title: 用来检测的数
---

怎样证明一个流形不是边界？我们不能考察所有紧$W$。我们需要一个量：对每个边界，它都是$0$。本节给出两个这样的数，并给出完整证明：模$2$的欧拉示性数，以及符号差。

## 模 2 的欧拉示性数

::: proposition prop:cobd-euler (模 2 的欧拉示性数) {lean="none: Mathlib has no cobordism relation"}
若闭流形$M$是一个边界，则$\chi(M)$是偶数。因此$[M] \mapsto \chi(M) \bmod 2$是一个良定义的环同态$\mathfrak{N}_* \to \mathbb{Z}/2$。
:::

::: proof
设$M = \partial W$，其中$W$紧。若$\dim M$是奇数，则$\chi(M) = 0$（@prop:pdual-odd-euler）。若$\dim M$是偶数，则$\chi(M) = 2\chi(W)$，由@eq:hndl-euler-boundary。欧拉示性数对不相交并是可加的。若$M$与$M'$配边，则$M \sqcup M'$是边界，所以$\chi(M) + \chi(M')$是偶数。闭流形同伦等价于有限CW复形（@thm:mrse-cw）。因此，由@thm:cup-kunneth，对积有$\chi(M \times N) = \chi(M)\chi(N)$，系数在$\mathbb{R}$中。
:::

手术给出同样的结果：由@eq:cobd-surgery-euler，每次手术使$\chi$改变$0$或$\pm 2$。@exr:cobd-double用$W$的二倍给出第三个证明。

::: example ex:cobd-rp-even (不能作为边界的射影空间)
$\chi(\mathbb{R}P^{2k}) = 1$、$\chi(\mathbb{C}P^{2k}) = 2k + 1$，以及这样的空间的积，欧拉示性数也是奇数。所以它们都不是边界。特别地，对每个偶数$n$，$\mathfrak{N}_n \neq 0$。对$k = 1$，这是@prop:cobd-low的最后一步。
:::

这个数看不出一切。$\mathbb{R}P^4$和$\mathbb{R}P^2 \times \mathbb{R}P^2$都有$\chi = 1$，但它们不配边（@exr:cobd-rp4）。

## 符号差

设$M$为一个维数为$n = 4k$、带有$k \geq 0$的闭定向流形。该形式
$$ Q_M(x, y) = \langle x \smile y, [M] \rangle , \qquad x, y \in H^{2k}(M; \mathbb{R}) , $$ {#eq:cobd-form}
是对称的，因为$2k$是偶的，且由@thm:pdual-pairing可知它是非退化的。如果$M$不连通，则它是各个分量的型之正交和。**流形的签名**$M$就是该型的签名$\sigma(M) = n_+ - n_-$，即正平方项的个数减去负平方项的个数。在@def:form-signature中，这个词指的是配对$(n_+, n_-)$，而在这里它指的是差值。对于$n = 0$，它是各点符号之和。若$4$不能整除$n$，我们令$\sigma(M) = 0$，并且也令$\sigma(\emptyset) = 0$。

::: lemma lem:cobd-half (空间的一半是各向同性的) {lean="none: Mathlib has sigPos and sigNeg for a quadratic form, but no statement about an isotropic subspace of half the dimension; the statement for the dimensions of a positive and a negative definite part is the Lean exercise of this chapter"}
设$Q$是实向量空间$V$上的一个非退化的对称双线性型，其维数为$2r$。若存在一个维数为$r$的子空间$L$，使得对所有$x, y \in L$都有$Q(x, y) = 0$，则$Q$的符号为$0$。
:::

::: proof
设$V = P \oplus N$，其中$Q$在$P$上正定、在$N$上负定。$L \cap P$中的向量满足$Q(x, x) = 0$，所以它是$0$。因此$\dim L + \dim P \leq 2r$，从而$\dim P \leq r$。同样地，$\dim N \leq r$。两者之和为$2r$，所以$\dim P = \dim N = r$。
:::

::: theorem thm:cobd-signature (签名是配边不变量) {lean="none: Mathlib has no fundamental class and no signature of a manifold"}
设$M$、$M'$和$N$为闭定向流形。

1. $\sigma(M \sqcup M') = \sigma(M) + \sigma(M')$对$\dim M = \dim M'$成立，并且$\sigma(-M) = -\sigma(M)$。
2. 如果$M$是一个紧致定向流形的定向边界，则$\sigma(M) = 0$。
3. $\sigma(M \times N) = \sigma(M) \, \sigma(N)$.

所以$\sigma \colon \Omega_* \to \mathbb{Z}$是一个环同态。
:::

第一部分由定义得出，因为$[-M] = -[M]$。核心是第二部分。@fig:cobd-half展示了它的思想：可延拓到$W$上的类填满了中间上同调的一半。

::: figure fig:cobd-half {fig=g9-cobd-half width=0.9}
(a)$S^2 \times S^2$的型在$\mathbb{R}^2$上是$2xy$。它在阴影部分是正的。直线$L$来自$W = D^3 \times S^2$。它位于正的部分和负的部分之间，所以正方向和负方向的个数相同。(b)$\mathbb{C}P^2 \sqcup \mathbb{C}P^2$的型是$x^2 + y^2$。没有直线是各向同性的，所以不存在定向的$W$。
:::

::: proof (第二部分)
设$M = \partial W$，$\dim M = 4k$，并设$p = 2k$。当$k = 0$时，该命题是@eq:oint-sum-zero，所以设$k \geq 1$。所有上同调都取实系数。设$i \colon M \to W$为包含映射，并设
$$ L = i^* H^p(W) \subseteq H^p(M) . $$

*$L$是各向同性的。* 由德拉姆定理，我们用$W$上的闭形式$\omega$和$\omega'$表示$H^p(W)$中的两个类。由斯托克斯定理
$$ Q_M(i^*[\omega], i^*[\omega']) = \int_{\partial W} \omega \wedge \omega' = \int_W d(\omega \wedge \omega') = 0 . $$ {#eq:cobd-stokes}

*$L$的维数是一半。* 看配对$(W, M)$的长正合列。我们在$H^p(M)$处将它截断：
$$ 0 \to H^0(W, M) \to H^0(W) \to H^0(M) \to \dots \to H^p(W, M) \to H^p(W) \to L \to 0 , $$ {#eq:cobd-left}
$$ 0 \to H^p(M)/L \to H^{p+1}(W, M) \to H^{p+1}(W) \to \dots \to H^{4k+1}(W, M) \to H^{4k+1}(W) \to 0 . $$ {#eq:cobd-right}
两者都是正合的，因为$L$是$H^p(W)$的像，从而是下一个映射的核。由@thm:hndl-duality和@thm:coh-uct，实维数满足
$$ \dim H^j(W, M) = \dim H^{4k+1-j}(W) , \qquad \dim H^j(M) = \dim H^{4k-j}(M) . $$
所以第二个序列从右往左读时，维数与第一个序列相同：$H^{4k+1}(W)$对应$H^0(W, M)$，$H^{4k+1}(W, M)$对应$H^0(W)$，$H^{4k}(M)$对应$H^0(M)$，如此等等，直到$H^{p+1}(W, M)$对应$H^p(W)$。在正合列中，维数的交错和为$0$，所以最后一个维数由其余维数决定。因此$\dim L = \dim H^p(M)/L$，即$\dim H^p(M) = 2 \dim L$。现在@lem:cobd-half给出$\sigma(M) = 0$。
:::

::: proof (第三部分)
设$m = \dim M$和$n = \dim N$。若$4$不能整除$m + n$，则两边都是$0$。设$m + n = 4k$。由@thm:mrse-cw和@thm:cup-kunneth，取实系数，
$$ H^{2k}(M \times N) = \bigoplus_i A_i , \qquad A_i = H^i(M) \otimes H^{2k-i}(N) . $$
$a \otimes b \in A_i$与$a' \otimes b' \in A_j$的乘积是$\pm (a \smile a') \otimes (b \smile b')$。它在最高次为$0$，除非$i + j = m$。因此该形式是各部分的直和：$A_i \oplus A_{m-i}$（其中$i < m/2$），以及当$m$为偶数时的部分$A_{m/2}$。所有这些部分都非退化。在第一类中，$A_i$是迷向的，且由$M$和$N$上的对偶性得$\dim A_i = \dim A_{m-i}$。因此由@lem:cobd-half，这些部分的符号差为$0$。若$m$为奇数，则没有其他部分，且$\sigma(M)\sigma(N) = 0$也成立。

设$m$为偶数。那么$n$也为偶数，并且在$A_{m/2} = H^{m/2}(M) \otimes H^{n/2}(N)$上，该型是$\pm Q_M \otimes Q_N$，符号为$(-1)^{(m/2)(n/2)}$。假设$4$整除$m$，且$n$。符号为$+$。在使$Q_M$和$Q_N$对角化的基下，张量积是对角的，其对角元为各对角元的乘积。所以签名是乘积$\sigma(M)\sigma(N)$。在另一种情况下，$m \equiv n \equiv 2$模$4$。此时$Q_M$和$Q_N$都是交替的。由交替型的标准形（@thm:form-symplectic-basis），存在一个维数为其一半的各向同性$L' \subset H^{m/2}(M)$。所以$L' \otimes H^{n/2}(N)$的维数是一半且是各向同性的，签名为$0$，一如所愿。
:::

::: example ex:cobd-cp2 (复数域上的射影平面)
$H^2(\mathbb{C}P^2; \mathbb{R})$有基$a$，满足$\langle a \smile a, [\mathbb{C}P^2] \rangle = 1$，所以$\sigma(\mathbb{C}P^2) = 1$。同样地，对所有$k$都有$\sigma(\mathbb{C}P^{2k}) = 1$。所以$\mathbb{C}P^{2k}$在$\Omega_{4k}$中的阶是无限的。它的欧拉示性数是奇数，所以即使不计定向，它也不成为边界。对于$S^2 \times S^2$，该型的矩阵是$\begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$，签名为$0$，并且确实$S^2 \times S^2$是$D^3 \times S^2$的边界。
:::

本节的两个数是相关的。*对每个维数为$4k$的闭定向$M$，都有$\chi(M) \equiv \sigma(M)$模$2$。* 由对偶性，贝蒂数$b_i$与$b_{4k-i}$相等，所以$\chi(M) \equiv b_{2k}$。签名是两个数之差，而这两个数之和为$b_{2k}$。

在维数为 4 时，签名决定一切。由@thm:cobd-ring的第 3 部分，$\Omega_4$由$[\mathbb{C}P^2]$生成，且$\sigma(\mathbb{C}P^2) = 1$。所以$[M] = \sigma(M) [\mathbb{C}P^2]$，并且*一个闭定向 4 维流形是一个紧致定向 5 维流形的边界，当且仅当它的签名为$0$*。

## 特征数

在维数为 8 时，仅靠签名不够：$\mathbb{C}P^4$和$\mathbb{C}P^2 \times \mathbb{C}P^2$都有$\sigma = 1$，但由@thm:cobd-ring可知它们的类线性无关。那还有什么呢？托姆的构造告诉我们应该看哪里。闭流形$M^n \subset \mathbb{R}^{n+k}$有到格拉斯曼流形的映射$\nu \colon M \to \mathrm{Gr}(k, \mathbb{R}^N)$。每个类$c \in H^n(\mathrm{Gr}; \mathbb{Z}/2)$给出一个数$\langle \nu^* c, [M] \rangle \in \mathbb{Z}/2$。若$M = \partial W$，则如我们在@thm:cobd-thom的证明中所见，映射$\nu$延拓到$W$。所以$\nu^*c$是$W$的一个类的限制，因而这个数为$0$。这些就是$M$的*示性数*。

G11构造了所说的类。对每个向量丛$E \to B$，有*Stiefel-Whitney类*$w_i(E) \in H^i(B; \mathbb{Z}/2)$和*庞特里亚金类*$p_i(E) \in H^{4i}(B; \mathbb{Z})$。对于$E = TM$，记作$w_i(M)$和$p_i(M)$。类$w_1(M)$是定向特征：若环路把定向翻转，则它在该环路处的取值为$1$。总次数为$n = \dim M$的类$w_i(M)$的乘积在$[M]$上有取值，称为*Stiefel-Whitney数*。总次数为$n = 4k$的$p_i(M)$的乘积给出*庞特里亚金数*。例如，$w_n(M)$的取值为$\chi(M) \bmod 2$。

::: theorem thm:cobd-numbers (示性数决定一切：托姆和沃尔的定理，不加证明地陈述) {lean="none: Mathlib has no characteristic classes of vector bundles"}
1. 两个维数相同的闭流形配边，当且仅当它们具有相同的斯蒂费尔-惠特尼数。
2. 两个维数相同的闭定向流形定向配边，当且仅当它们具有相同的斯蒂费尔-惠特尼数和相同的庞特里亚金数。
:::

第 1 部分见@thom1954。第 2 部分是@wall1960b的主要结果。由@thm:cobd-signature，签名是同态$\Omega_{4k} \to \mathbb{Z}$，所以它必然是庞特里亚金数的有理线性组合。对于$k = 1$和$k = 2$，它分别是
$$ \sigma(M^4) = \tfrac{1}{3} \langle p_1, [M] \rangle , \qquad \sigma(M^8) = \tfrac{1}{45} \langle 7p_2 - p_1^2, [M] \rangle . $$ {#eq:cobd-l-genus}
这是希策布鲁克在低维情形下的签名定理[@milnorstasheff1974，第 19 节]。分母带来一个推论：一个闭光滑 8 维流形若满足$\sigma = 8$和$p_1 = 0$，就会有$7p_2 = 360$在$[M]$上成立，但$360$不是$7$的倍数。因此不存在这样的流形。但第 10 章从型$E_8$出发，构造出一个具有边界的 8 维流形，而这个矛盾导出一个维数为$7$的球面，它不与$S^7$微分同胚。

::: check chk:cobd-numbers
1. $M$是维数为$4k$的闭定向流形，并且有反转定向的微分同胚。$\sigma(M)$是什么？这说明关于$\mathbb{C}P^2$的什么？
2. 求$\mathbb{C}P^2 \mathbin{\#} \mathbb{C}P^2 \mathbin{\#} (-\mathbb{C}P^2)$的$\sigma$和$\chi$。这个流形（带定向或不带定向）是某个流形的边界吗？
3. @thm:cobd-signature的第 2 部分的证明中，哪里用到了$W$是定向的？
:::
