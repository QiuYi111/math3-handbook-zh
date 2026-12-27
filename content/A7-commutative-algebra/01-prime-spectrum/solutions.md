---
title: 答案与解法
---

## 自查

::: answer chk:prsp-opening
1. 由于$60 = 2^2 \cdot 3 \cdot 5$，它在$(2)$、$(3)$和$(5)$处为零。它在$(7)$处的值是$60 \bmod 7 = 4 \in \mathbb{F}_7$。
2. 模 $13$，$x^2 + 1$ 的根为 $5$ 和 $8$，因为 $25 = 26 - 1$ 和 $64 = 65 - 1$。这些点是 $(13, x - 5)$ 和 $(13, x - 8)$。
3. 是的。$\mathbb{R}[x]/(x^2 + 1) \cong \mathbb{C}$是一个域，因此$(x^2 + 1)$是一个闭点，其剩余域为$\mathbb{C}$。在$\mathbb{C}[x]$中，$x^2 + 1 = (x - i)(x + i)$，所以该理想既不是素理想，也不对应一个点。
:::

::: answer chk:prsp-radical
1. 由于$100 = 2^2 \cdot 5^2$，素理想是$(2)$和$(5)$，根零理想是$(10)$。元素$10$非零，且$10^2 = 0$。
2. $\mathbb{R}[x]/(x^2 + 1) \cong \mathbb{C}$是一个域，因此$(x^2 + 1)$是素理想，从而是根式理想。理想$(x^2 - 2x + 1) = ((x - 1)^2)$不是根式理想：它包含$(x - 1)^2$，但不包含$x - 1$。它的根理想是$(x - 1)$。
3. 如果$f^n = 0$，则$f^n \in \mathfrak{p}$，所以$f \in \mathfrak{p}$，因为$\mathfrak{p}$是素理想。
:::

::: answer chk:prsp-zariski
1. $V(x^2 - 1) = \{(x - 1), (x + 1)\}$，而$D(x^2 - 1)$是$\operatorname{Spec}\mathbb{C}[x]$去掉这两个点。
2. 都不对。非空开集是无限集，所以$\{(0)\}$不是开集。非零素数的补集是$\{(0)\}$，它不是闭集。
3. 一个素数包含$f^2$当且仅当它包含$f$。
4. $(5, x - 2) \cap \mathbb{Z} = (5)$ 和 $(x^2 + 1) \cap \mathbb{Z} = (0)$。
:::

::: answer chk:prsp-correspondence
1. 由@thm:prsp-correspondence可知，闭包是$V(x - y)$，即包含$x - y$的所有素数的集合。它包含$(x - 1, y - 1)$，因为$x - y = (x - 1) - (y - 1)$。
2. 理想 $I(\{(2), (5)\}) = (2) \cap (5) = (10)$。
3. 由于$30 = 2 \cdot 3 \cdot 5$，这个环是$\mathbb{F}_2 \times \mathbb{F}_3 \times \mathbb{F}_5$，有$2^3 = 8$个幂等元：$0, 1, 6, 10, 15, 16, 21, 25$。谱有三个闭点，且是离散的，因此所有$8$个子集都是开集兼闭集。
:::

::: answer chk:prsp-irreducible
1. 不对。它是闭点$\{(2)\}$和$\{(3)\}$的并集，这些是它的连通分量。
2. $(x^2 y, x y^3)$的根理想是$(xy)$，因此极小素理想是$(x)$和$(y)$。
3. 一般点是$(y - x^2)$，它是素理想，因为$\mathbb{C}[x, y]/(y - x^2) \cong \mathbb{C}[x]$。其上的闭点是$(x - 1, y - 1)$。
:::

::: answer chk:prsp-noetherian
1. 由于$x^2 y - y = y(x - 1)(x + 1)$，不可约分支是$V(y)$、$V(x - 1)$和$V(x + 1)$。在特征$2$下，$x - 1 = x + 1$，只剩两个。
2. 由于$360 = 2^3 \cdot 3^2 \cdot 5$，极小素理想是$(2)$、$(3)$和$(5)$。它们的交集是$(30)$，且$30^3 = 0$在$\mathbb{Z}/360$中，因此它是根零理想。
3. 是的。有限空间只有有限多个闭集，因此任意一个闭集的递减链都会终止。
:::

::: answer chk:prsp-dimension
1. $\mathbb{Z}/n$的每个素理想都是极大理想，因此$\dim\mathbb{Z}/n = 0$。$\mathbb{Z} \times \mathbb{Z}$的谱是两个并排放置的$\operatorname{Spec}\mathbb{Z}$，因此$\dim(\mathbb{Z} \times \mathbb{Z}) = 1$。
2. 链 $(0) \subsetneq (3) \subsetneq (3, x^2 + 1)$ 此处结束，因此高度至少为 $2$。由 @prop:prsp-dim-zx 可知，它最多为 $2$，所以它是 $2$。
3. $(0) \subsetneq (xy - z) \subsetneq (x, z) \subsetneq (x, y, z)$。这里$(xy - z)$是素理想，因为商环是$k[x, y]$，且$xy - z \in (x, z)$。
:::

::: solution exr:prsp-primes-zn
$\mathbb{Z}/12$的素理想是$(2)$和$(3)$，$\mathbb{Z}/30$的素理想是$(2)$、$(3)$和$(5)$，依据@alg:prsp-primes-zn。每个商环都是一个域，因此它们都是极大理想。在$\mathbb{Z}/12$中，元素$7$的值为$1 \in \mathbb{F}_2$和$1 \in \mathbb{F}_3$。在$\mathbb{Z}/30$中，它的值为$1 \in \mathbb{F}_2$、$1 \in \mathbb{F}_3$和$2 \in \mathbb{F}_5$。
:::

::: solution exr:prsp-nilradical-examples
由于$72 = 2^3 \cdot 3^2$，$\mathbb{Z}/72$的根零理想是$(6)$，包含$12$个元素$0, 6, 12, \dots, 66$。确实，$6^3 = 216 = 3 \cdot 72$。

在$k[x]$中，$x^3 - x^2 = x^2(x - 1)$。包含它的$k[x]$的素理想是$(x)$和$(x - 1)$，因此商环有两个素理想$(\bar{x})$和$(\bar{x} - 1)$。根零理想是它们的交集，即$(x^2 - x)$的像。确实，$(x^2 - x)^2$是$x^2(x - 1)$的倍数。
:::

::: solution exr:prsp-field-product
域中唯一的素理想是$(0)$，所以$\operatorname{Spec} k$是一个点，它是闭点。由@eq:prsp-spec-product可知，$k \times k$的素理想是$k \times 0$和$0 \times k$。两者都是极大理想，因此这两个点都是闭点。每个点的补集是另一个点，因此每个点也是开点，该拓扑是离散的。
:::

::: solution exr:prsp-spec-z-topology
$\operatorname{Spec}\mathbb{Z}$的闭集是$V(0)$、整个空间，以及$n \neq 0$的素因子的有限集合$V(n)$。

1. $(0) \in V(I)$ 当且仅当 $I = 0$。因此，每一个非空开集都包含 $(0)$，且其中两个集在此处相交。
2. 如果$V(n)$包含无穷多个素数，则$n$有无穷多个素因子，因此$n = 0$。所以包含给定集合的唯一闭集是整个空间。
3. 该子集的闭集是它的有限子集和它本身，即余有限拓扑。该子集满足拟紧性：在它的任一开覆盖中，存在一个非空成员，它只遗漏有限个点；再由有限多个其余成员覆盖这些点。在无限集合中，两个非空开集都是余有限的，因此它们必相交，且任意两点不存在互不相交的邻域。
:::

::: solution exr:prsp-closed-sets
1. 每个素理想都包含$0$，且没有素理想包含$1$。
2. 一个素理想$\mathfrak{p}$包含$\sum_j I_j$当且仅当它包含每一个$I_j$，因为该和是包含所有这些元素的最小理想。
3. 由于$II' \subseteq I \cap I' \subseteq I$，且$I'$同样成立，规则4得$V(I) \cup V(I') \subseteq V(I \cap I') \subseteq V(II')$。反向推理见于@prop:prsp-closed-sets之后。
4. 如果 $I \subseteq I' \subseteq \mathfrak{p}$，那么 $I \subseteq \mathfrak{p}$。
:::

::: solution exr:prsp-idempotents
由于$e(1 - e) = 0$，每个素数恰好包含$e$或$1 - e$之一，因此$V(1 - e) = D(e)$是开集也是闭集。

1. 元素$u = e(1 - e')$满足$u^2 = e^2(1 - e')^2 = u$。设$\mathfrak{p}$为素理想。若$\mathfrak{p} \in D(e) = D(e')$，则$e' \notin \mathfrak{p}$，因此$1 - e' \in \mathfrak{p}$且$u \in \mathfrak{p}$。否则$e \in \mathfrak{p}$，同样有$u \in \mathfrak{p}$。由@thm:prsp-nilradical可知$u$是幂零元，且$u = u^n = 0$。所以$e = ee'$。由对称性得$e' = e'e$，因此$e = e'$。
2. 设$W = V(J)$是开且闭的，其补集为$V(I)$。则$V(I + J) = V(I) \cap V(J) = \emptyset$，因此$I + J$不在任何极大理想中，且$I + J = A$（A4，@prop:rquo-maximal-exists）。又$V(IJ) = V(I) \cup V(J)$是整个空间，所以$IJ$包含于每一个素理想，且$IJ \subseteq \operatorname{nil}(A)$。
3. 由于$ab \in IJ$，它是幂零元。如果一个素理想包含$a^n$和$b^n$，它就包含$a$和$b$，从而包含$a + b = 1$。所以$(a^n) + (b^n) = A$。它们的乘积是$((ab)^n) = 0$，根据中国剩余定理（A4，@thm:rcrt-crt），映射$A \to A/(a^n) \times A/(b^n)$是同构。设$e$映射到$(0, 1)$。则有$e^2 = e$、$e \in (a^n) \subseteq I$和$1 - e \in (b^n) \subseteq J$。若$\mathfrak{p} \in V(J)$，则$1 - e \in J \subseteq \mathfrak{p}$。若$1 - e \in \mathfrak{p}$，则$e \notin \mathfrak{p}$，因此$I \not\subseteq \mathfrak{p}$和$\mathfrak{p} \in V(J)$。所以$V(1 - e) = W$。

第1步和第3步给出了单射性和满射性。集合$\emptyset$和$\operatorname{Spec} A$分别来自$e = 0$和$e = 1$，当$A \neq 0$时二者不同。因此，这些是仅有的开闭集，当且仅当$0$和$1$是仅有的幂等元。
:::

::: solution exr:prsp-dual-numbers
$k[x]$中包含$x^2$的素理想也包含$x$，所以$\operatorname{Spec} k[x]/(x^2)$是单点空间$(\bar{x})$。$\operatorname{Spec} k$也是如此，具有一个点的两个空间同胚。两个环不同，因为只有一个环有非零幂零元。

对于环$A$，@prop:prsp-functorial将$\operatorname{Spec} A/\operatorname{nil}(A)$同胚映射到$V(\operatorname{nil}(A))$上。由@thm:prsp-nilradical可知，每个素理想都包含$\operatorname{nil}(A)$，因此这个闭集就是$\operatorname{Spec} A$全体。
:::

::: solution exr:prsp-real-line
1. 若$z$是实数，则$\operatorname{ev}_z$的像为$\mathbb{R}$；否则为$\mathbb{C}$，因为$1$和$z$张成$\mathbb{C}$。无论哪种情况，它都是一个域，因此核是极大理想。对于实数$z$，核为$(x - z)$。对于$z \notin \mathbb{R}$，多项式$(x - z)(x - \bar{z}) = x^2 - 2\operatorname{Re}(z)\,x + \lvert z \rvert^2$具有实系数，且位于核中。它没有实根，因此不可约，并生成一个极大理想，该极大理想就是核。
2. 闭点是极大理想$(p)$，且$p$不可约，因为$\mathbb{R}[x]$是主理想整环。由代数基本定理，$p$有根$z \in \mathbb{C}$。则$(p) \subseteq \ker\operatorname{ev}_z$，且核是真理想，所以二者相等。
3. 对于$f \in \mathbb{R}[x]$，$f(\bar{z}) = \overline{f(z)}$，因此$\operatorname{ev}_z$和$\operatorname{ev}_{\bar{z}}$的核相同。反之，如果核相同，则第1部分中的生成元在$w$处为零。它只有两个根：$z$和$\bar{z}$。
:::

::: solution exr:prsp-nil-polynomial
$A[x]$的根零理想是一个理想，且每一项$a_i x^i$都是幂零元，因为$a_i$是幂零元。因此，每个系数都是幂零元的多项式都是幂零元。

反过来，设$f \in A[x]$是幂零元，设$\mathfrak{p}$是$A$的素理想。$f$在$(A/\mathfrak{p})[x]$中的像是幂零元。这个环是整环，因此这个像是$0$，且$f$的每个系数都在$\mathfrak{p}$中。这对每个$\mathfrak{p}$都成立，因此由@thm:prsp-nilradical可知，每个系数都是幂零元。
:::

::: solution exr:prsp-basic-open
1. $D(f) \subseteq D(g)$当且仅当$V(g) \subseteq V(f)$，也就是每当包含$g$的素理想也包含$f$。根据@cor:prsp-radical-primes，这就是说$f \in \operatorname{rad}((g))$。
2. 基本开集构成一个基，因此只需考虑由基本开集构成的覆盖$D(f) \subseteq \bigcup_j D(g_j)$。设$J$是由$g_j$生成的理想。则$V(J) \subseteq V(f)$，所以由@cor:prsp-radical-primes得$f \in \operatorname{rad}(J)$。因此对有限集$F$有$f^n = \sum_{j \in F} a_j g_j$。如同第1部分，$D(f) \subseteq \bigcup_{j \in F} D(g_j)$。
:::

::: solution exr:prsp-correspondence
第2部分。集合$V(I(Y))$是闭集。它包含$Y$，因为每个$\mathfrak{p} \in Y$都包含$I(Y)$。设$V(J)$是包含$Y$的闭集。则对每个$\mathfrak{p} \in Y$有$J \subseteq \mathfrak{p}$，所以$J \subseteq I(Y)$且$V(I(Y)) \subseteq V(J)$。因此$V(I(Y))$是包含$Y$的最小闭集。

第3部分。理想$I(Y)$是根理想，由@eq:prsp-ideal-of-set后的注记可知。对根理想$I$，第1部分给出$I(V(I)) = \operatorname{rad}(I) = I$。对闭集$Y$，第2部分给出$V(I(Y)) = \overline{Y} = Y$。因此这两个映射互为逆映射。二者都反包含，由@prop:prsp-closed-sets的规则4和@eq:prsp-ideal-of-set后的注记可知。
:::

::: solution exr:prsp-dim-zx
1. $P$中每个非零元素都有正的次数，因为$P \cap \mathbb{Z} = 0$。设$f \in P$是$d \ge 1$的非零元素，次数最小。写$f = c f_0$，其中$c$是容度，$f_0$是本原的（A4，@def:pring-primitive）。由于$c \notin P$，有$f_0 \in P$，所以可以取$f$是本原的。若$f = gh$，则一个因子在$P$中，记作$g$。于是$\deg g \ge d$，所以$h$是整除容度$1$的常数，且$h = \pm 1$。因此$f$不可约。现在设$g \in P$。在$\mathbb{Q}[x]$中做除法：$g = qf + r$，其中$\deg r < d$。对每个满足$mq, mr \in \mathbb{Z}[x]$的非零整数$m$，$mr = mg - (mq)f \in P$的次数小于$d$，所以$r = 0$。写$q = (a/b)q_0$，其中$q_0$是本原的，$b > 0$，$\gcd(a, b) = 1$。则$bg = a q_0 f$。由高斯引理（A4，@thm:pring-gauss-lemma），$q_0 f$是本原的。右边容度为$\lvert a \rvert$，且$b$整除它，所以$b = 1$且$P = (f)$。
2. 设$P' \supsetneq (f)$是素理想，取$g \in P'$，满足$g \notin (f)$。第1部分的论证表明，在$\mathbb{Q}[x]$中$f$不整除$g$。由于$f$在$\mathbb{Q}[x]$中不可约（A4，@prop:pring-irreducible-over-fraction-field），$f$和$g$在那里没有公因式。所以对某些$u, v \in \mathbb{Q}[x]$有$uf + vg = 1$。乘以一个非零整数$d$，消去$u$和$v$的分母。则$d \in P'$，所以$P' \cap \mathbb{Z}$是非零素理想$(p)$。
3. 包含$p$的素理想恰好是$\mathbb{Z}[x]/(p) \cong \mathbb{F}_p[x]$的素理想对应的素理想。这些素理想是$(0)$，以及$(\bar{g})$型理想，其中$\bar{g}$首一且不可约。它们的前像是$(p)$，以及对应某个首一提升$g$的$(p, g)$。
4. 对素理想$P$，$P \cap \mathbb{Z}$是$0$或$(p)$。第1部分和第3部分给出四种情形。结合第1部分和第2部分，@prop:prsp-dim-zx的证明表明$\dim\mathbb{Z}[x] = 2$。
:::

::: solution exr:prsp-reduced-dim-zero
1. 集合$S = \{s f^n : s \notin \mathfrak{p}, n \ge 0\}$在乘积运算下封闭，并包含$1$。假设$0 \notin S$。命题@thm:prsp-nilradical的证明，将$S$代入$f$的幂次，得到一个素数$\mathfrak{q}$，满足$\mathfrak{q} \cap S = \emptyset$。由于$A \setminus \mathfrak{p} \subseteq S$，$\mathfrak{q} \subseteq \mathfrak{p}$，和$f \in \mathfrak{p} \setminus \mathfrak{q}$。这条长度为$1$的链与$\dim A = 0$矛盾。因此，$s f^n = 0$对某个$s \notin \mathfrak{p}$成立，且$n \ge 1$因为$s \neq 0$。于是，$(sf)^n = s^{n - 1} \cdot s f^n = 0$。由于$A$是约化的，故有$sf = 0$。
2. 设$\mathfrak{p} \in V(f)$，并像第1部分那样取$s$。则$\mathfrak{p} \in D(s)$。对每个$\mathfrak{q} \in D(s)$，有$sf = 0 \in \mathfrak{q}$且$s \notin \mathfrak{q}$，所以$f \in \mathfrak{q}$。因此$D(s) \subseteq V(f)$，且$V(f)$是开集。所以$D(f)$是闭集。
3. 由@prop:prsp-idempotents，对幂等元$e$有$D(f) = V(1 - e) = D(e)$。由@exr:prsp-basic-open，对某个$n$有$e = e^n \in (f)$，且对某个$m$和$a$有$f^m = ae$。则$(f(1 - e))^m = ae(1 - e)^m = 0$，所以$f(1 - e) = 0$且$f = fe \in (e)$。因此$(f) = (e)$。
:::

::: solution exr:prsp-localization-image
1. 设$Q$是$\mathbb{Z}_{(p)}$中的素理想。每个分母$b$都是单位，所以只要$a \in Q$就有$a/b \in Q$。于是$Q$由$Q \cap \mathbb{Z}$生成，它是$\mathbb{Z}$的一个素理想。素数$q \neq p$在$\mathbb{Z}_{(p)}$中是单位，所以$Q \cap \mathbb{Z}$是$0$或$(p)$，$Q$是$(0)$或$p\mathbb{Z}_{(p)}$。两者都是素理想，因为$\mathbb{Z}_{(p)} \subseteq \mathbb{Q}$是整环，且$p\mathbb{Z}_{(p)}$以外的每个元素都是单位。
2. 这个映射将$Q$映射到$Q \cap \mathbb{Z}$。所以$(0) \mapsto (0)$，且$p\mathbb{Z}_{(p)} \mapsto (p)$，因为$p \mid ab$和$p \nmid b$得到$p \mid a$。
3. 该集合包含$(0)$，其闭包是整个空间，因此它不是闭集。它的补集是无限的，并且遗漏了$(0)$，因此也不是闭集，该集合也不是开集。
:::

::: solution exr:prsp-hochster
由@prop:prsp-quasi-compact知，该空间是准紧的；由第1.8节知，它是$T_0$的。

由@exr:prsp-basic-open知，每个$D(f)$都是准紧的，并且这些集合构成一个基。准紧开集是基本开集的并，所以它是有限并$D(f_1) \cup \dots \cup D(f_m)$。对两个这样的集合，由@eq:prsp-basic-meet，
$$ \Bigl(\bigcup_i D(f_i)\Bigr) \cap \Bigl(\bigcup_j D(g_j)\Bigr) = \bigcup_{i, j} D(f_i g_j) , $$
这是准紧集的有限并，因此是准紧的。由@thm:prsp-irreducible知，泛点存在且唯一。
:::

::: solution exr:prsp-krull-transfinite
把$A$良序为$(a_\alpha)_{\alpha < \kappa}$，其中$\kappa$是序数。令$I_0 = I$。若这个理想是真理想，令$I_{\alpha + 1} = I_\alpha + (a_\alpha)$；否则令$I_{\alpha + 1} = I_\alpha$。对极限序数$\lambda$，令$I_\lambda = \bigcup_{\alpha < \lambda} I_\alpha$。由归纳法，每个$I_\alpha$都是真理想。在极限处，它是不含$1$的理想链的并。因此$M = I_\kappa$是包含$I$的真理想。

设$a \notin M$，记为$a = a_\alpha$。则$a_\alpha \notin I_{\alpha + 1}$，所以由构造知$I_\alpha + (a_\alpha) = A$。由于$I_\alpha \subseteq M$，$M + (a) = A$。因此没有真理想严格大于$M$，且$M$是极大理想。
:::

::: solution exr:prsp-compute-65
包含$65$的素理想$P$在$\mathbb{Z}$中交成$(5)$或$(13)$。所以$P$位于$5$或$13$上的纤维里，并包含$x^2 + 1$。程序调用`PrimesZn(65)`，然后对每个素数对$x^2 + 1$运行`FibreZx`（@alg:prsp-fibre-zx），就像测试`TestCompute65`所做的那样。它打印$p = 5$的因子$x + 2$和$x + 3$，以及$p = 13$的因子$x + 5$和$x + 8$。因此这些点是$(5, x + 2)$、$(5, x + 3)$、$(13, x + 5)$和$(13, x + 8)$。每个商同构于$\mathbb{F}_5$或$\mathbb{F}_{13}$，所以四个都是极大理想。由中国剩余定理，$\mathbb{Z}[x]/(65, x^2 + 1) \cong \mathbb{F}_5 \times \mathbb{F}_5 \times \mathbb{F}_{13} \times \mathbb{F}_{13}$。
:::

::: solution exr:prsp-lean
```lean
import Mathlib

example (R : Type*) [CommRing R] :
    nilradical R = sInf {J : Ideal R | J.IsPrime} := by
  exact nilradical_eq_sInf R
```

在 Mathlib 中，这一项叫@thm:prsp-nilradical，对应`nilradical_eq_sInf R`。
:::
