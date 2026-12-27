---
title: 布劳尔群
---

## 由余循环构造代数 {#sec:grco-link-brauer link=A5}

*回顾自 A5 和 A6。* 设$L/k$为次数为$n$的有限伽罗瓦扩张，群为$G$。中心单$k$-代数的类构成布劳尔群$\operatorname{Br}(k)$，其乘法为$[A][B] = [A \otimes_k B]$（@thm:csa-brauer-group）。域$L$分裂$A$，是指$A \otimes_k L$是$L$上的矩阵代数。$L$能分裂的类构成子群$\operatorname{Br}(L/k)$。

*同调代数补充的内容。*它对这些类进行计数。在开头部分，一个方格$u^2$描述了核上的群。同样的想法，把核换成$L^\times$，就描述了域上的代数。哈密顿四元数是$\mathbb{C} \oplus \mathbb{C}j$，其中$jx = \bar xj$且$j^2 = -1$；方格$-1$是$H^2(C_2, \mathbb{C}^\times)$中的一个类。

::: definition def:grco-crossed-product (交叉积代数) {lean="none: Mathlib has no crossed product algebras"}
设$f\colon G \times G \to L^\times$为归一化余循环，用乘法写出。**交叉积代数**$A_f$是$L$-向量空间$\bigoplus_{\sigma \in G} L u_\sigma$，其乘法为
$$ (xu_\sigma)(yu_\tau) = x \, \sigma(y) \, f(\sigma, \tau) \, u_{\sigma\tau} , \qquad x, y \in L . $$ {#eq:grco-crossed-product}
:::

所以$u_\sigma x = \sigma(x)u_\sigma$，且$u_\sigma u_\tau = f(\sigma, \tau)u_{\sigma\tau}$。如同@thm:grco-extensions的证明，乘积满足结合律，因为$f$是余循环；又因$f$是归一化的，所以$u_1 = 1$。每个$u_\sigma$都是可逆元。$A_f$在$k$上的维数是$n^2$。当$f = 1$且$n = 3$时，@fig:grco-brauer把$A_f$表示为矩阵代数。

::: proposition prop:grco-crossed-product (交叉积是中心单的) {lean="none: the statement uses crossed product algebras, which Mathlib does not have"}
$A_f$是一个中心单$k$-代数，次数为$n$，且$L$将其分裂。
:::

::: proof
设$J \neq 0$为双边理想，设$z = \sum_{\sigma \in S} x_\sigma u_\sigma$是$J$中项数$x_\sigma \neq 0$最少的非零元素。我们可以从右乘以某个$u_\sigma^{-1}$，所以设$1 \in S$。对$y \in L$，元素$yz - zy = \sum_{\sigma \in S} x_\sigma(y - \sigma(y))u_\sigma$属于$J$，且没有$\sigma = 1$这一项。所以它是$0$。因此每个$\sigma \in S$固定所有$y \in L$，从而$S = \{1\}$。于是$z \in L^\times$是可逆元，且$J = A_f$。

设$z = \sum x_\sigma u_\sigma$位于中心。则对所有$y \in L$有$yz = zy$，且同样的公式表明$z = x_1 \in L$。由$u_\sigma z = zu_\sigma$得对所有$\sigma$有$\sigma(z) = z$，因此$z \in k$成立。所以$A_f$是中心单的。它包含域$L$，其度为$n$，故@prop:csa-subfield-splits分裂了$L$。
:::

::: figure fig:grco-brauer {fig=a10-grco-brauer width=0.95}
平凡余循环与$G = C_3 = \{1, \sigma, \sigma^2\}$的交叉积，即$L$上的矩阵。元素$x \in L$是其三个共轭构成的对角矩阵，而$u_\sigma$是循环置换。乘积$xu_\sigma$占据一条断对角线，三条断对角线填满矩阵。
:::

## 代数的类即余循环的类

::: lemma lem:grco-splitting (一个包含分裂域的代数) {lean="none: the proof is long and is left to a later pass"}
设$B$是中心单$k$-代数，且$L$分裂它。则$B$的类中包含一个次数为$n = [L : k]$的代数$A$，且$L \subseteq A$。
:::

::: proof
设$m$为$B$的次数。反代数也被分裂，所以对维数为$m$的$L$-向量空间$V$，有$B^{\mathrm{op}} \otimes_k L \cong \operatorname{End}_L(V)$。因此$V$是维数为$mn$的$k$-向量空间，且$B^{\mathrm{op}}$是$\operatorname{End}_k(V)$的子代数，因为它是单的。设$A$为它的中心化子。根据@thm:csa-double-centralizer，$A$是中心单的，$B^{\mathrm{op}} \otimes_k A \cong \operatorname{End}_k(V)$且$\dim_k A = (mn)^2/m^2 = n^2$。因此$[A] = [B^{\mathrm{op}}]^{-1} = [B]$。$B^{\mathrm{op}}$的元素通过$L$-线性映射作用于$V$。因此，由$L$中元素进行的乘法属于$A$。
:::

::: theorem thm:grco-brauer (布劳尔群作为上同调群) {lean="none: Mathlib has no the Brauer group as a cohomology group"}
设$L/k$为有限的伽罗瓦扩张，其群为$G$。映射$f \mapsto [A_f]$诱导出同构$H^2(G, L^\times) \cong \operatorname{Br}(L/k)$。
:::

::: proof
*定义明确。* 每个类包含一个正规余循环。设$f$和$f'$为正规的，且满足$f' = f \cdot db$。则$1 = b(1)$，且元素$b(\sigma)u_\sigma \in A_f$满足$A_{f'}$的规则，见@thm:grco-extensions中另一节的计算。因此$A_{f'} \cong A_f$。

*满射。* 由@lem:grco-splitting知，类$\operatorname{Br}(L/k)$中包含一个次数为$n$的代数$A$，且$L \subseteq A$。设$\sigma \in G$。根据斯科伦-诺特定理（@thm:csa-skolem-noether），对两个同态$1, \sigma\colon L \to A$，存在一个单位$u_\sigma \in A$，使得对所有$x \in L$有$u_\sigma xu_\sigma^{-1} = \sigma(x)$。取$u_1 = 1$。元素$f(\sigma, \tau) = u_\sigma u_\tau u_{\sigma\tau}^{-1}$与$L$可交换。$L$在$A$中的中心化子是$L$（@prop:csa-maximal-subfield），因此$f(\sigma, \tau) \in L^\times$。由于$A$是结合的，$f$是一个上循环。

$u_\sigma$在$L$上线性无关。若不然，设$\sum x_\sigma u_\sigma = 0$为项数最少的非零关系式。它至少有两项，因为$\sigma \neq \tau$。选取$y \in L$满足$\sigma(y) \neq \tau(y)$。将关系式右乘$y$，再减去$\tau(y)$倍的关系式。结果是一个更短的关系式，且不为$0$。矛盾。所以$\bigoplus Lu_\sigma \subseteq A$的维数为$n^2$，且$A \cong A_f$。

*单射。* 设$[A_f] = [A_{g}]$。两个代数的次数均为$n$，因此存在同构$\theta\colon A_f \to A_g$。由斯科伦-诺特定理，我们可以将$\theta$与一个内自同构复合，使得$\theta$在$L$上恒等。设$v_\sigma$为$A_g$的一组基。则$b(\sigma) = \theta(u_\sigma)v_\sigma^{-1}$与$L$可交换，所以$b(\sigma) \in L^\times$。因此$f = g \cdot db$。

*乘积。* 设$u_\sigma$、$v_\sigma$、$w_\sigma$分别为$A_f$、$A_g$和$A_{fg}$的基。设$V = A_f \otimes_L A_g$，其中对所有$x \in L$有$xa \otimes b = a \otimes xb$。代数$A_f \otimes_k A_g$从右作用于$V$。令$A_{fg}$从左作用，方式为
$$ (xw_\sigma)(a \otimes b) = xu_\sigma a \otimes v_\sigma b . $$
这是良定义的：$u_\sigma xa \otimes v_\sigma b$和$u_\sigma a \otimes v_\sigma xb$都是$\sigma(x)(u_\sigma a \otimes v_\sigma b)$。这是一个作用，因为$w_\sigma w_\tau$的作用是$u_\sigma u_\tau \otimes v_\sigma v_\tau = f(\sigma, \tau)g(\sigma, \tau)(u_{\sigma\tau} \otimes v_{\sigma\tau})$。这两个作用可交换。因此，$(A_f \otimes_k A_g)^{\mathrm{op}}$映射到$A_{fg}$在$\operatorname{End}_k(V)$中的中心化子$C$。这个映射是单射，因为代数是单的。现在$\dim_LV = n^2$，所以$\dim_kV = n^3$，且$\dim_kC = n^6/n^2 = n^4$。因此，这个映射是同构。由@thm:csa-double-centralizer，得$[A_{fg}][C] = 1$，所以$[A_{fg}] = [A_f][A_g]$。
:::

::: corollary cor:grco-cyclic-algebra (循环代数) {lean="none: the statement uses the Brauer group as a cohomology group, which Mathlib does not have"}
设$L/k$为次数为$n$的循环伽罗瓦扩张，其群生成元为$\sigma$，并设$b \in k^\times$。循环代数
$$ (L/k, \sigma, b) = \bigoplus_{i=0}^{n-1} Lu^i , \qquad ux = \sigma(x)u , \quad u^n = b , $$
是中心单的。映射$b \mapsto [(L/k, \sigma, b)]$诱导同构$k^\times/N(L^\times) \cong \operatorname{Br}(L/k)$，其中$N$是范数。因此$b$的循环代数是矩阵代数，当且仅当$b$是$L$中的范数。
:::

::: proof
这是关于@prop:grco-cyclic-extensions的$c_b$上循环的上积，且$(L^\times)^G/N(L^\times)$是$k^\times/N(L^\times)$。
:::

::: example ex:grco-quaternions (实数与有限域)
1. 从$\mathbb{C}$导出的范数是$N(z) = \lvert z \rvert^2$，因此$\operatorname{Br}(\mathbb{C}/\mathbb{R}) = \mathbb{R}^\times/\mathbb{R}_{>0}$有两个元素。$1$的循环代数是$M_2(\mathbb{R})$，$-1$的循环代数是哈密顿代数$\mathbb{H}$。由于$\mathbb{C}$是代数闭域，它能分裂每一个代数（@prop:csa-dimension-square）。所以$\operatorname{Br}(\mathbb{R})$有两个元素，且$\mathbb{H} \otimes \mathbb{H} \cong M_4(\mathbb{R})$。
2. 设$L/\mathbb{F}_q$的次数为$n$。生成元是$x \mapsto x^q$，因此$N(x) = x^{(q^n-1)/(q-1)}$。在阶为$q^n - 1$的循环群$L^\times$上，这个映射的核有$(q^n-1)/(q-1)$个元素。所以它的像有$q - 1$个元素，且等于$\mathbb{F}_q^\times$。因此$\operatorname{Br}(L/\mathbb{F}_q) = 0$。
:::

## 所有分裂域同时出现

设$k$为完美域，其代数闭包为$\bar k$。每个$k$上的中心单代数$A$都可被某个有限伽罗瓦扩张分裂。事实上，$A \otimes_k \bar k$是矩阵代数，其矩阵单位位于$A \otimes_k L$中，其中$L$是$k$的某个有限扩张。我们可以把$L$扩大为一个伽罗瓦扩张。因此，$\operatorname{Br}(k)$是群$\operatorname{Br}(L/k)$的并。

设$L \subseteq M$是$k$的两个包含关系的有限伽罗瓦扩张，设$f$是$L$的上循环，且设$f_M(\sigma, \tau) = f(\sigma|_L, \tau|_L)$，其中$\sigma, \tau \in \operatorname{Gal}(M/k)$。则$[A_{f_M}] = [A_f]$。为说明这一点，让$A_{f_M}$按$(xw_\sigma)(y \otimes a) = x\sigma(y) \otimes u_{\sigma|_L}a$作用于$V = M \otimes_L A_f$。乘积的论证仍然成立：取$n = [L : k]$和$m = [M : L]$，我们有$\dim_kV = mn^2$，且$A_{f_M}$的中心化子的维数为$(mn^2)^2/(mn)^2 = n^2$。因此它是$A_f^{\mathrm{op}}$。由@thm:grco-profinite可得
$$ \operatorname{Br}(k) \cong H^2(G_k, \bar k^\times) . $$ {#eq:grco-brauer-full}
特别地，$\operatorname{Br}(k)$中的每个元素都有有限阶，因为$[L : k]$消去$H^2(\operatorname{Gal}(L/k), L^\times)$。这一点从代数中很难看出。由上一例的第2部分，$\operatorname{Br}(\mathbb{F}_q) = 0$。这就是韦德伯恩定理：每个有限除环都是域，这是另一条路径（@thm:csa-little-wedderburn）。

同构对每个域都成立，其中用$k_s$代替$\bar k$。这需要每个代数都有可分离分裂域，我们不加证明地陈述这一点。我们还陈述两个数论结果，不予证明。对于$p$进数域$\mathbb{Q}_p$，$\operatorname{Br}(\mathbb{Q}_p) \cong \mathbb{Q}/\mathbb{Z}$。对于有理数，有一个正合列
$$ 0 \to \operatorname{Br}(\mathbb{Q}) \to \operatorname{Br}(\mathbb{R}) \oplus \bigoplus_p \operatorname{Br}(\mathbb{Q}_p) \to \mathbb{Q}/\mathbb{Z} \to 0 . $$ {#eq:grco-brauer-q}
因此，一个$\mathbb{Q}$上的中心单代数，只要它在$\mathbb{R}$上以及每个$\mathbb{Q}_p$上都是矩阵代数，它就是矩阵代数。这是布劳尔、哈塞和诺特[@brauerhassenoether1932]的结果。一本计划出版的数论卷将证明这两点。

::: check chk:grco-brauer
1. $A_f$中的哪一个元素是$u_\sigma$的逆元？
2. 设$p$为奇素数。循环代数$(\mathbb{Q}(i)/\mathbb{Q}, \sigma, p)$在$p = 5$时是矩阵代数吗？在$p = 3$时呢？
3. 设$[A] \in \operatorname{Br}(L/k)$，其中$[L : k] = 6$。这允许$[A]$取哪些阶？
:::
