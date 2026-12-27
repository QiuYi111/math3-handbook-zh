---
title: Künneth公式
---

本节从$X$和$Y$的上同调环求出乘积$X \times Y$的上同调环。所用工具是交叉积，即从两个因子拉回的类的杯积。当$Y$的上同调是自由模时，交叉积给出环的同构。主要应用是环面$T^n$的上同调环。

## 交叉积

设$p_1 \colon X \times Y \to X$和$p_2 \colon X \times Y \to Y$为投影。

::: definition def:cup-cross (交叉积) {lean="none: the definition uses singular cohomology, which Mathlib does not have"}
对于$a \in H^p(X; R)$和$b \in H^q(Y; R)$，**上同调中的交叉积**是
$$ a \times b = p_1^* a \smile p_2^* b \in H^{p+q}(X \times Y; R) . $$
:::

交叉积关于$R$是双线性的，因此它给出一个$R$-模同态
$$ \mu \colon H^*(X; R) \otimes_R H^*(Y; R) \to H^*(X \times Y; R) , \qquad a \otimes b \mapsto a \times b . $$ {#eq:cup-cross}
两个分次交换环$A$和$B$的张量积是分次环，其分次为$(A \otimes B)^n = \bigoplus_{p+q=n} A^p \otimes B^q$，乘积为
$$ (a \otimes b)(c \otimes d) = (-1)^{|b| |c|} \, a c \otimes b d . $$
这个符号就是@thm:cup-commutative中把$b$移过$c$时附带的符号。

::: proposition prop:cup-cross-ring (交叉积是环同态) {lean="none: the statement uses singular cohomology, which Mathlib does not have"}
由@eq:cup-cross给出的映射$\mu$是分次环同态。对于$a$、$c$∈$X$和$b$、$d$∈$Y$的类，有$(a \times b) \smile (c \times d) = (-1)^{|b| |c|} (a \smile c) \times (b \smile d)$。
:::

::: proof
由结合律和@thm:cup-commutative，
$$ p_1^* a \, p_2^* b \, p_1^* c \, p_2^* d = (-1)^{|b| |c|} \, p_1^* a \, p_1^* c \, p_2^* b \, p_2^* d , $$
再由自然性，右边变为$(-1)^{|b| |c|} p_1^*(a c) \, p_2^*(b d)$。单位元映到$1 \times 1 = 1$。
:::

## 公式

::: theorem thm:cup-kunneth (Künneth公式) {lean="none: the statement uses singular cohomology, which Mathlib does not have"}
设$X$和$Y$是有限CW复形，$R$是交换环，使得每个$H^k(Y; R)$都是有限秩自由$R$-模。则交叉积@eq:cup-cross是分次环的同构。
$$ H^*(X; R) \otimes_R H^*(Y; R) \cong H^*(X \times Y; R) . $$ {#eq:cup-kunneth}
:::

**Künneth公式**这个名称既指这个定理，也指它在$\mathbb{Z}$上带有挠项的各种形式。关于$Y$的假设在$R$为域时成立；在$\mathbb{Z}$上，若$Y$的同调是自由模，则由@prop:coh-free-case可知假设成立。证明把$Y$的余链分解为具有上同调的部分和没有上同调的部分。这需要一个关于$R$-模余链复形的引理，其张量积为$(A \otimes_R B)^n = \bigoplus_{p+q=n} A^p \otimes_R B^q$，其中
$$ \delta (a \otimes b) = \delta a \otimes b + (-1)^{|a|} \, a \otimes \delta b . $$ {#eq:cup-tensor-delta}

::: lemma lem:cup-split (分离出上同调) {lean="none: this library has not stated it yet"}
设$A$和$B$是由有限生成自由$R$-模组成的余链复形，且当$k < 0$时$B^k = 0$，当$k > N$时亦然。若每个$H^k(B)$都是自由模，则$[a] \otimes [b] \mapsto [a \otimes b]$是同构$H(A) \otimes_R H(B) \to H(A \otimes_R B)$。
:::

::: proof
设$Z^k \subseteq B^k$是余循环，$I^k = \delta B^{k-1}$是余边界。称一个模为良模，如果它是某个有限生成自由模的直和因子。到良模的满射有截面，因此序列分裂。我们对$k$作递减归纳，证明$I^k$是良模。首先有$I^{N+1} = 0$。若$I^{k+1}$是良模，则$0 \to Z^k \to B^k \xrightarrow{\delta} I^{k+1} \to 0$分裂，所以$Z^k$是良模。由于$H^k(B)$是自由模，$0 \to I^k \to Z^k \to H^k(B) \to 0$分裂，所以$I^k$是良模。

这些分裂给出$B^k = H'^k \oplus I^k \oplus J^k$，其中$H'^k \cong H^k(B)$属于$Z^k$，且$\delta$把$J^k$满射到$I^{k+1}$上，核为零。所以$B$是复形$H'$（其中$\delta = 0$）与复形$E_k = (J^k \xrightarrow{\delta} I^{k+1})$的直和。于是$A \otimes B$是$A \otimes H'$与$A \otimes E_k$的直和。

每个$A \otimes E_k$都没有上同调。对$\delta x \in I^{k+1}$记$x'$，其中$x \in J^k$，并设$h(a \otimes x') = (-1)^{|a|} a \otimes x$和$h(a \otimes x) = 0$。用@eq:cup-tensor-delta验证可得$\delta h + h \delta = 1$，所以每个余循环$z$都是$\delta (h z)$。模$H'^k$是自由模，且在其上$\delta = 0$，所以$A \otimes H'$是$A$的若干移位副本的直和。因此$H(A \otimes H') = H(A) \otimes H'$。包含映射$H' \to B$诱导出$H' \cong H(B)$，引理得证。
:::

::: proof (@thm:cup-kunneth的证明)
证明分为三个步骤。

1. *胞腔。* 乘积$X \times Y$是CW复形，其胞腔为$e \times f$，其中$e$是$X$的胞腔，$f$是$Y$的胞腔[@hatcher2002，定理A.6]。取适当的定向时，其胞腔边界为$d(e \times f) = d e \times f + (-1)^{|e|} e \times d f$[@hatcher2002，第3.B节]。因此$e \times f \mapsto e \otimes f$是链复形同构$C^{\mathrm{CW}}_\bullet(X \times Y) \cong C^{\mathrm{CW}}_\bullet(X) \otimes C^{\mathrm{CW}}_\bullet(Y)$。
2. *对偶。* 这些群是有限秩自由群，所以张量积的对偶是对偶的张量积。对偶基元素$(e \times f)^*$映到$e^* \otimes f^*$，且余边界与@eq:cup-tensor-delta相符。由此得到$C^\bullet_{\mathrm{CW}}(X \times Y; R) \cong A \otimes_R B$，其中$A = C^\bullet_{\mathrm{CW}}(X; R)$、$B = C^\bullet_{\mathrm{CW}}(Y; R)$。
3. *上同调。* 由@prop:coh-cellular的第2部分，$H(A) \cong H^*(X; R)$和$H(B) \cong H^*(Y; R)$，它们都是自由模。由@lem:cup-split知，$[a] \otimes [b] \mapsto [a \otimes b]$是同构$H(A) \otimes_R H(B) \to H^*(X \times Y; R)$。

@prop:coh-cellular第二部分的同构不是自然的，因此这些步骤给出了群的同构，但并未表明它是$\mu$。$\mu$本身是双射这一点见[@hatcher2002，定理3.15]。其证明将两边都视为$X$中的上同调理论，其中$\mu$是它们之间的自然映射，并通过细胞的归纳法进行。由@prop:cup-cross-ring知，$\mu$保持乘积。
:::

在$\mathbb{Z}$上，对$Y$不作任何假设时，存在一个对$X$和$Y$自然的正合序列，
$$ 0 \to \bigoplus_{i+j=n} H^i(X) \otimes H^j(Y) \xrightarrow{\mu} H^n(X \times Y) \to \bigoplus_{i+j=n+1} \operatorname{Tor}(H^i(X), H^j(Y)) \to 0 $$ {#eq:cup-kunneth-tor}
其中$X$和$Y$是有限CW复形[@hatcher2002，第3.B节]。这个序列分裂，但分裂不是自然的。含$\operatorname{Tor}$的@def:coh-tor项所起的作用和它在万有系数定理中相同。当$X = Y = \mathbb{R}P^2$时，它给出$H^3(X \times Y) \cong \operatorname{Tor}(\mathbb{Z}/2, \mathbb{Z}/2) \cong \mathbb{Z}/2$，这是一个不是交叉积的类。

## n维环面

设$T^n = S^1 \times \cdots \times S^1$，其投影为$p_i \colon T^n \to S^1$。设$u \in H^1(S^1)$是圆圈环路的对偶生成元，且设$\alpha_i = p_i^* u$。对于$\{ 1, \ldots, n \}$的子集$S = \{ i_1 < \cdots < i_k \}$，记作$\alpha_S = \alpha_{i_1} \cdots \alpha_{i_k}$，其中$\alpha_\emptyset = 1$。

::: proposition prop:cup-tn (环面的上同调环) {lean="none: the statement uses singular cohomology, which Mathlib does not have"}
满足$|S| = k$的类$\alpha_S$构成$H^k(T^n)$的一组基，且
$$ \alpha_i \alpha_j = - \alpha_j \alpha_i , \qquad \alpha_i^2 = 0 . $$
所以$H^*(T^n)$是外代数$\Lambda_{\mathbb{Z}}[\alpha_1, \ldots, \alpha_n]$，且$H^k(T^n) \cong \mathbb{Z}^{\binom{n}{k}}$。
:::

::: proof
这些关系在任意带度的交换环中对度为$1$的元素成立，除了$\alpha_i^2 = 0$，它之所以是$p_i^*(u^2) = 0$，是因为$H^2(S^1) = 0$。对于基，我们对$n$进行归纳；$n = 1$的情况是圆。写出$T^n = T^{n-1} \times S^1$，并令$q \colon T^n \to T^{n-1}$为投影。环$H^*(S^1)$是自由的，其基为$1$，$u$。由@thm:cup-kunneth可知，$T^n$中的每一类都可唯一地表示为$x \times 1 + y \times u$与$x, y \in H^*(T^{n-1})$。现在$x \times 1 = q^* x$且$1 \times u = \alpha_n$。类$q^* \alpha_S$是$\alpha_S$的$S \subseteq \{ 1, \ldots, n - 1 \}$，因为$p_i \circ q$是第$i$个投影。因此基是$\alpha_S$和$\alpha_S \alpha_n = \alpha_{S \cup \{ n \}}$，即所有$\alpha_S$。
:::

当$n = 2$时，这又是@prop:cup-torus，其中$\alpha_1 \alpha_2$是$H^2(T^2)$的生成元。该环是@def:wedge-exterior-algebra的外代数，以$\mathbb{Z}$代替域来构造：其中$e_S$是$\Lambda V$的基，第4部分@prop:wedge-product-rules中的符号则与$\alpha_S$一致。把系数取在环$R$中，同样的证明可得到$H^*(T^n; R) = \Lambda_R[\alpha_1, \ldots, \alpha_n]$。

::: check chk:cup-kunneth
1. 利用@thm:cup-kunneth，求出$H^*(S^2 \times S^4)$及其乘积，并与$H^*(S^6)$比较。
2. 在$H^*(T^3)$中计算$(\alpha_1 + \alpha_2)(\alpha_2 + \alpha_3)(\alpha_1 + \alpha_3)$。
3. 求$H^*(\mathbb{R}P^2 \times \mathbb{R}P^2; \mathbb{Z}/2)$在每个阶上作为向量空间。
:::
