---
title: 答案与解法
---

## 自我检测

::: answer chk:nart-opening
1. $(360) \subsetneq (180) \subsetneq (90) \subsetneq (45) \subsetneq (15) \subsetneq (5) \subsetneq (1)$。每一步严格包含都把生成元除以一个大于$1$的整数，因此至少消去$360 = 2^3 \cdot 3^2 \cdot 5$的六个素因子中的一个。
2. $\mathbb{Q}$是一个域，有两个理想$0$和$\mathbb{Q}$，因此是阿廷环。$\mathbb{Z}_{(p)}$不是，因为存在链$(p) \supsetneq (p^2) \supsetneq \cdots$。
3. 令$x_1, \dots, x_n$等于$0$，就消去了$(x_1, \dots, x_n)$并固定$x_{n + 1}$，因此$x_{n + 1} \notin (x_1, \dots, x_n)$。并且$x_1^n \notin (x_1^{n + 1})$，因为$(x_1^{n + 1})$中每个非零元素的次数至少为$n + 1$。
:::

::: answer chk:nart-noetherian
1. 它是$\mathbb{Z}[x, y]$在$x \mapsto \sqrt{2}$、$y \mapsto \tfrac13$下的像，因此是一个有限生成的$\mathbb{Z}$-代数，根据@prop:nart-stability的第3部分，它是诺特环。
2. $72 = 2^3 \cdot 3^2$，且$\operatorname{rad}(72) = (6)$。于是$(6)^N \subseteq (72)$当且仅当$2^3 \mid 6^N$与$3^2 \mid 6^N$同时成立，因此最小的$N$是$3$。
3. 理想$(x_1^2, x_2^2, \dots)$在$k$上由能被某个$x_i^2$整除的单项式张成。单项式$x_1 x_2 \cdots x_n$不在其中。
:::

::: answer chk:nart-cohen
1. 若 $x \in P$，则 $xa \in P$，因为 $P$是理想。
2. 设$f_1, \dots, f_m$生成$J_1$，令$N$限定这些生成元中变量的下标上界。把$x_1, \dots, x_N$映为$0$、并保持其他变量不变的映射会消去每个没有常数项的$f_j$。该映射固定$x_{2N}$，因此$x_{2N} \notin (f_1, \dots, f_m)$。
3. 理想$(2, x)$是素理想，因为$\mathbb{Z}[x]/(2, x) \cong \mathbb{F}_2$。生成元$f$会整除$2$和$x$，所以$f = \pm 1$，而$(2, x)$是真理想。
:::

::: answer chk:nart-artinian
1. 极大理想是$(2)$、$(3)$、$(5)$，根零理想（nilradical）是它们的交集$(30)$。于是$(30)^N = 0$当且仅当$360 \mid 30^N$，因此最小的$N$是$3$。
2. $\mathbb{Z}$中的理想$(0)$是素理想，但不是极大理想。
3. 在$\mathbb{F}_2$上有$x^4 - 1 = (x + 1)^4$，所以谱是单点$(x + 1)$。
:::

::: answer chk:nart-akizuki
1. $\mathbb{Z}/360 \supseteq (2) \supseteq (4) \supseteq (8) \supseteq (24) \supseteq (72) \supseteq 0$，其中理想$(2), (2), (2), (3), (3), (5)$依次为商。各因子为$\mathbb{Z}/2$、$\mathbb{Z}/2$、$\mathbb{Z}/2$、$\mathbb{Z}/3$、$\mathbb{Z}/3$、$\mathbb{Z}/5$。
2. 是的：$\mathbb{Z}_{(p)}/(p^n) \cong \mathbb{Z}/p^n$，长度为$n$。
3. 这个环不是诺特环，所以@prop:nart-radical-power不适用。事实上，它的根零理想（nilradical）不是幂零的。
:::

::: answer chk:nart-structure
1. $\mathbb{Z}/72 \cong \mathbb{Z}/8 \times \mathbb{Z}/9$。幂等元是$0$、$1$、$9$（模$8$为$1$，模$9$为$0$）和$64$（模$8$为$0$，模$9$为$1$）。
2. 在$\mathbb{R}$上，$x^2 + 1$不可约，因此$\mathbb{R}[x]/(x^2 + 1)^2$是局部环。在$\mathbb{C}$上，它是$\mathbb{C}[x]/(x - i)^2 \times \mathbb{C}[x]/(x + i)^2$，这不是局部环。
3. 这里$m = (x^4 - 1)/(x - 1) = x^3 + x^2 + x + 1$和$m(1) = 4$，其中$4^{-1} = 4$在$\mathbb{F}_5$中。所以$e = 4x^3 + 4x^2 + 4x + 4$。
:::

::: answer chk:nart-local
1. $\mathfrak{m}/\mathfrak{m}^2$具有基$x, y$，$\mathfrak{m}^2/\mathfrak{m}^3$具有基$xy$，且$\mathfrak{m}^3 = 0$。所以$\ell(A) = 1 + 2 + 1 = 4$。
2. 共有六个：$A$，以及$\mathfrak{m}$的子空间$0$、$(x)$、$(y)$、$(x + y)$、$\mathfrak{m}$（见@exr:nart-square-zero）。
3. 在@eq:nart-finite-algebra中，该理想中的项的次数至少为$3$，所以它是唯一的项，其长度为$1$。于是$\mathfrak{m} = 0$，该环是域$\mathbb{Q}(\sqrt[3]{2})$。
:::

## 练习题

::: solution exr:nart-zn-length
有限环是阿廷环（A4，@prop:noeth-artinian-examples）。把$n = p_1 p_2 \cdots p_s$写成素数$p_j$的乘积，必要时重复使用。在链$\mathbb{Z}/n \supseteq (p_1) \supseteq (p_1 p_2) \supseteq \dots \supseteq (p_1 \cdots p_s) = 0$中，第$j$个因子有$p_j$个元素。阶为素数的模是单模，所以这是合成列，且$\ell(\mathbb{Z}/n) = s$。对于$360 = 2^3 \cdot 3^2 \cdot 5$，其长度为$6$。
:::

::: solution exr:nart-cubic
$x^3 - x = x(x - 1)(x + 1)$，且中国剩余定理给出$f \mapsto (f(0), f(1), f(-1))$。各因子的幂等元为$e_0 = 1 - x^2$、$e_1 = \tfrac12 x(x + 1)$和$e_{-1} = \tfrac12 x(x - 1)$。每个幂等元在其对应的根处取值$1$，在另外两个根处取值$0$，且$e_0 + e_1 + e_{-1} = 1$。
:::

::: solution exr:nart-chain
$k[x]/(x^n)$ 的理想对应于 $k[x]$ 中包含 $x^n$ 的理想 $(g)$，因此 $g \mid x^n$，并且我们可以取带有 $0 \le i \le n$ 的 $g = x^i$。这些构成链 $0 = (x^n) \subseteq \dots \subseteq (x) \subseteq (1)$。每个因子 $(x^i)/(x^{i + 1})$ 都是 $k$ 的一个副本，而它是单的，因此长度为 $n$。
:::

::: solution exr:nart-radical-power
理想$\operatorname{rad}(I)$是有限生成的，设由$a_1, \dots, a_m$生成，其中$a_i^{n_i} \in I$对适当的$n_i$成立。则$\operatorname{rad}(I)^N$由乘积$a_1^{j_1} \cdots a_m^{j_m}$生成，其中$j_1 + \dots + j_m = N$。取$N = n_1 + \dots + n_m - m + 1$，则某个$j_i \ge n_i$，所以每个乘积都在$I$中。若$I = 0$，则$\operatorname{rad}(0) = \operatorname{nil}(A)$，所以$\operatorname{nil}(A)^N = 0$。
:::

::: solution exr:nart-primes-maximal
令$B = A/\mathfrak{p}$，$x \neq 0$在$B$中。链$(x) \supseteq (x^2) \supseteq \cdots$终止，所以对某个$n$有$(x^n) = (x^{n + 1})$，且对某个$y$有$x^n = x^{n + 1} y$。于是$x^n (1 - xy) = 0$。由于$B$是整环且$x^n \neq 0$，故$xy = 1$。所以$B$是域，$\mathfrak{p}$是极大理想。
:::

::: solution exr:nart-finite-algebra
映射@eq:nart-structure是$k$-线性的，因此$\dim_k A = \sum_i \dim_k A_{\mathfrak{m}_i}$。设$(B, \mathfrak{n})$是其中一个局部环，其剩余域为$K = B/\mathfrak{n}$，由第二章可知$A/\mathfrak{m}_i$。单$B$-模$S$对任意$s \neq 0$都同构于$Bs$，因此$S \cong B/\operatorname{Ann}(s)$，且$\operatorname{Ann}(s)$是极大理想，故$\mathfrak{n}$。所以$S \cong K$。$B$的合成列有$\ell(B)$个因子，每个因子在$k$上的维数为$[K : k]$，且维数沿合成列相加。所以$\dim_k B = \ell(B) [K : k]$。和式中的每一项至少为$1$，因此$r \le \dim_k A$。
:::

::: solution exr:nart-idempotents
由@thm:nart-structure可知，$A$是$r$个局部环的乘积。局部环只有$0$和$1$这两个幂等元，如@sec:nart-structure所示。乘积中的元素是幂等元，当且仅当每个分量都是幂等元，所以共有$2^r$个。$\mathbb{Z}/n$的极大理想是$(p)$（$p \mid n$），所以$r$就是这些素数的个数。取这些素数的一个子集$S$，它给出一个幂等元：在满足$p \in S$的因子$\mathbb{Z}/p^e$中取值为$1$，在其他因子中取值为$0$。每个幂等元都恰好由唯一一个$S$给出。
:::

::: solution exr:nart-embedded
$A$是$k[x, y]$的商环，因此是诺特环。$k[x, y]$中若一个素理想包含$x^2$，则也包含$x$，所以$A$的素理想与$k[x, y]/(x) \cong k[y]$的素理想对应，且$\dim A = \dim k[y] = 1$。链$(y) \supseteq (y^2) \supseteq \cdots$是严格的：$y^n \notin (x^2, xy, y^{n + 1})$，因为这三个单项式都不整除$y^n$。由@thm:nart-akizuki，$A$无论如何都不是阿廷环。
:::

::: solution exr:nart-square-zero
$A$的每个元素都形如$c + u$，其中$c \in k$、$u \in \mathfrak{m}$，且$\mathfrak{m}^2 = 0$。除$A$以外的理想不含单位，因此包含于$\mathfrak{m}$，并且是$k$-子空间。反之，若$V \subseteq \mathfrak{m}$是子空间且$v \in V$，则$(c + u)v = cv \in V$。对于$k = \mathbb{F}_2$，空间$\mathfrak{m}$有五个子空间：$0$、$(x)$、$(y)$、$(x + y)$和$\mathfrak{m}$本身。再加上$A$本身，共得六个理想。一个合成列是$0 \subseteq (x) \subseteq \mathfrak{m} \subseteq A$，其长度为$3$。
:::

::: solution exr:nart-product-primes
设$P(I)$表示：$I = A$，或$I$包含一个由包含$I$的素理想构成的乘积。则$P(A)$成立。设$I \neq A$，并假设对每个大于$I$的理想，$P$成立。若$I$是素理想，就取乘积$I$本身。否则存在$a, b \notin I$，使$ab \in I$。若$I + (a) = A$，则$1 = u + ra$，其中$u \in I$，于是$b = ub + rab \in I$，矛盾。所以$I + (a)$是真理想，$I + (b)$也是真理想。二者都大于$I$，因此各自包含一个由包含它的素理想构成的乘积。这两个乘积的乘积包含于$(I + (a))(I + (b)) \subseteq I$，其中每个素理想都包含$I$。由@prop:nart-noetherian-induction，$P$对每个理想成立。

如果$\mathfrak{q}$是包含$I$且满足$\mathfrak{p}_1 \cdots \mathfrak{p}_n \subseteq I \subseteq \mathfrak{q}$的极小素理想，那么对某个$i$有$\mathfrak{p}_i \subseteq \mathfrak{q}$。由于$I \subseteq \mathfrak{p}_i$，极小性给出$\mathfrak{q} = \mathfrak{p}_i$。因此，$I$的极小素理想在$\mathfrak{p}_1, \dots, \mathfrak{p}_n$之中。
:::

::: solution exr:nart-cohen
若$A$是诺特环，则每个理想都是有限生成的（A4，@thm:noeth-equivalent）。关于链的并集，请参见正文中的证明。对于@eq:nart-cohen，右边属于$P$，因为$p_i \in P$和$a (P : a) \subseteq P$。反之，设$x \in P \subseteq P + (a)$，则$x = \sum r_i p_i + sa$。于是$sa = x - \sum r_i p_i \in P$，故$s \in (P : a)$，且$x$位于右边。

每个 $P + (a)$ 的生成元都具有 $p + ra$ 的形式，伴随 $p \in P$，因此出现的元素 $p$ 与 $a$ 一起生成 $P + (a)$，从而得到 $p_1, \dots, p_n$。理想 $(P : a)$ 包含 $b \notin P$，因此比 $P$ 更大，其生成元为 $c_1, \dots, c_m$。于是 $P = (p_1, \dots, p_n, a c_1, \dots, a c_m)$ 是有限生成的。
:::

::: solution exr:nart-structure-unique
设 $B = B_1 \times \dots \times B_s$，其局部环为 $(B_j, \mathfrak{n}_j)$。如同@prop:nart-stability的第4部分，$B$的每一个理想都是一个乘积 $I_1 \times \dots \times I_s$。它恰好是素理想的条件是其中一个因子 $I_j$ 是素理想，其余因子均为整个环，因为 $B/(I_1 \times \dots \times I_s) \cong \prod_j B_j/I_j$ 必须是整环。因此，极大理想是形如 $M_j$ 的那些，其中 $\mathfrak{n}_j$ 代入位置 $j$，以及 $s = r$。设 $e_j$ 为幂等元，其中 $1$ 代入位置 $j$。它位于 $M_j$ 之外，所以在 $B_{M_j}$ 中成为单位。由于 $e_j(1 - e_j) = 0$，元素 $1 - e_j$ 变为 $0$，且 $B_{M_j} \cong (B/(1 - e_j))_{M_j} \cong (B_j)_{\mathfrak{n}_j} = B_j$。最后一步成立，因为 $B_j$ 中所有不在 $\mathfrak{n}_j$ 内的元素都是单位。
:::

::: solution exr:nart-powers
$A/\mathfrak{m}^n$的素理想来自$A$中包含$\mathfrak{m}^n$的素理想，因此只有$\mathfrak{m}$。所以$\mathfrak{m}/\mathfrak{m}^n$是唯一的素理想，且是极大理想。由@prop:nart-stability，该环是诺特环，故由@thm:nart-akizuki知它是阿廷局部环。由@prop:nart-local-length，其长度为$\sum_{i < n} \dim_k \mathfrak{m}^i/\mathfrak{m}^{i + 1}$，其中$k = A/\mathfrak{m}$。对于多项式环，$\mathfrak{m}^i/\mathfrak{m}^{i + 1}$以次数为$i$的单项式为一组基，这样的单项式有$\binom{i + d - 1}{d - 1}$个。对$i < n$求和得$\binom{n + d - 1}{d}$，依据规则$\binom{j}{d - 1} + \binom{j}{d} = \binom{j + 1}{d}$及对$n$的归纳。
:::

::: solution exr:nart-finite-residue
由@thm:nart-structure可知，$A$是有限个Artinian局部环$(B, \mathfrak{n})$的直积，且每个环都有有限长度。如同@exr:nart-finite-algebra所述，$B$的合成列的每一因子都同构于$B/\mathfrak{n}$，即$A$的剩余域，因而为有限域。一个具有有限滤链、且各因子均为有限的模也是有限的，因此$|B| = |B/\mathfrak{n}|^{\ell(B)}$成立。于是$A$是有限的。
:::

::: solution exr:nart-akizuki
1. 对于$K$中的$a \neq 0$，理想$(a)$非零，且包含于$K$，因此$(a) = K$。映射$A \to K$，$x \mapsto xa$，是满射，其核为$\operatorname{Ann}(a)$，所以$K \cong A/\operatorname{Ann}(a)$。$A/\operatorname{Ann}(a)$的理想对应于$K$的子模，这些子模是$0$和$K$。因此$\operatorname{Ann}(a)$是极大理想。
2. 链$J \supseteq J^2 \supseteq \cdots$停止，所以$I = J^N$满足$I^2 = I$。假设$I \neq 0$。满足$IK \neq 0$的理想$K$的集合包含$A$，所以它有极小元$K$。取$a \in K$，使$Ia \neq 0$成立。则$(a) \subseteq K$且$I(a) \neq 0$，所以$K = (a)$。接着，$I(Ia) = I^2 a = Ia \neq 0$，且$Ia \subseteq (a)$，所以由极小性得$Ia = (a)$。因此$a = ya$对某个$y \in I \subseteq J$成立。由于$1 - y$是单位（A6，@thm:jrad-characterizations），故$a = 0$，这与$Ia \neq 0$矛盾。所以$J^N = 0$，且@thm:nart-akizuki证明的前一半成立。
3. 它两次使用了$1$：$a \in (a)$需要$a = 1 \cdot a$，而$1 - y$必须是单位。没有$1$，由$a$生成的理想就是$\mathbb{Z}a + Aa$，证明便不成立。
:::

::: solution exr:nart-hopkins
1. 设$L_1$是由只在$(1, 1)$处有元素的矩阵构成的第一列，$L_2$由只在$(1, 2)$处有元素的矩阵构成。左乘上三角矩阵保持$L_1$、$L_2$和$L_1 + L_2$。因此$0 \subseteq L_1 \subseteq L_1 + L_2 \subseteq T$是左理想链，其各因子在$k$上的维数为$1$，故为单模。长度为$3$。
2. 严格上三角矩阵的集合$N$是双边理想，且$N^2 = 0$，所以它包含于雅各布森根。商环$T/N \cong k \times k$的根为零，所以$N$就是雅各布森根。
3. 链$R \supseteq J \supseteq \dots \supseteq J^n = 0$的因子$J^i/J^{i + 1}$是半单环$R/J$上的模，因此是单模的和。作为$R$的子商，它们是阿廷的，所以每个因子都是有限和。长度沿链可加，如@lem:nart-chain-length所述。
:::

::: solution exr:nart-compute
`SplitZn(360)`返回因子$8$、$9$、$5$及幂等元$225$、$280$、$216$，`Idempotents(360)`返回@ex:nart-z360的八个和。对于$\mathbb{Q}[x]/(x^4 - 1)$，在根处求值：$e_1$在$x = 1$处为$1$，在$-1$和$\pm i$处为$0$。同样，$e_{-1}$仅在$-1$处为$1$，$e_i$仅在$\pm i$处为$1$。三者之和为$1$，如$e_1 + e_{-1} = \tfrac12 (x^2 + 1)$。又有$e_1 + e_i = 1 - e_{-1}$和$e_{-1} + e_i = 1 - e_1$。结合$0$，这就是八个幂等元。

模$5$，$\tfrac14 = 4$且$\tfrac12 = 3$。因此$e_1 \equiv 4x^3 + 4x^2 + 4x + 4$，这是因子$x + 4 = x - 1$的输出，且$e_{-1} \equiv x^3 + 4x^2 + x + 4$。在$\mathbb{F}_5$上，$x^2 + 1 = (x - 2)(x - 3)$，所以$e_i \equiv 2x^2 + 3$分解为因子$x - 2$和$x - 3$的两个幂等元$3x^3 + x^2 + 2x + 4$和$2x^3 + x^2 + 3x + 4$。模$2$时，分数没有意义。程序找到唯一的因子$(x + 1)^4$，其幂等元为$1$，这个环是局部环。
:::

::: solution exr:nart-lean
```lean
import Mathlib

example (R : Type*) [CommRing R] :
    IsArtinianRing R ↔ IsNoetherianRing R ∧ Ring.KrullDimLE 0 R := by
  exact isArtinianRing_iff_isNoetherianRing_krullDimLE_zero
```

这里`Ring.KrullDimLE 0 R`说明`R`中的每一个素理想都是极大的，这是@thm:nart-akizuki的第二个条件。
:::
