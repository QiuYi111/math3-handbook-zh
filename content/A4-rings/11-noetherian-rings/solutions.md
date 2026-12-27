---
title: 答案与解法
---

## 自我检测

::: answer chk:noeth-acc
1. $(90) \subsetneq (45) \subsetneq (15) \subsetneq (5) \subsetneq (1)$。在$\mathbb{Z}$中，一步严格包含$(a) \subsetneq (b)$意味着$b$是$a$的真因子，因此这一步至少消去一个素因子。$90 = 2 \cdot 3^2 \cdot 5$有四个素因子（按重数计）。
2. $\mathbb{Q}$是域，$\mathbb{Z}/12$是有限环，$\mathbb{R}[x]$是主理想整环，所以这三个都是诺特环。$\mathbb{Z}[x_1, x_2, \dots]$不是诺特环，理由见@ex:noeth-infinitely-many。
3. $(n) \subseteq (m)$，当且仅当$m \mid n$。所以，$(n)$是$\mathcal{S}$中的极大元，当且仅当$n$除了$n$以外没有别的因子$m \geq 2$。极大元是理想$(p)$，其中$p$是素数。
:::

::: answer chk:noeth-modules
1. 它由两个元素$(1, 0)$和$(0, 1)$生成，且$\mathbb{Z}$是诺特环，因此由@prop:noeth-fg-module可知，它也是诺特模。
2. 这个模不是诺特模：$\mathbb{Z} \subsetneq \tfrac12 \mathbb{Z} \subsetneq \tfrac14 \mathbb{Z} \subsetneq \cdots$永远不会停止。这个环是诺特环。如果$a/2^k \in J$，那么$a = 2^k \cdot a/2^k \in J \cap \mathbb{Z}$。所以$J$由$J \cap \mathbb{Z} = (n)$生成，并且$J = (n)$。每个理想都是主理想。
3. 作为$R$-模，它由$1, x, x^2$生成，因此由@prop:noeth-fg-module可知，它是诺特$R$-模。它的理想是$R$-子模，所以每个理想升链都会终止。
:::

::: answer chk:noeth-hilbert
1. $I$的每一个元素都是$2x g + x^2 h$，是$x$的倍数，因此$L_0(I) = (0)$。一个次数为$1$的元素是$2 g(0) x$，因为其他项的次数至少为$2$或相互抵消。所以$L_1(I) = (2)$。生成元$x^2$给出$L_2(I) = (1)$。
2. 它是 $\mathbb{Z}[x, y]$ 的一个商，而根据 @cor:noeth-polynomials，它是诺特环，并且诺特环的商环是诺特环。
3. 要消去次数为$e < N$的多项式的首项，需要次数不超过$e$的多项式。$f_{N,j}$的倍数的次数至少为$N$。在@ex:noeth-leading中，生成元$2x + 2$不在由$4$和$x^2 + 3$生成的理想中。
:::

::: answer chk:noeth-dickson
1. 在$x^3 y^2 - x y^5$中，项$x^3 y^2$是$x^2 y$的倍数，且$x y^5$是$y^4$的倍数，因此该多项式属于理想。在$x^3 y^2 - x y^3$中，没有任何生成元能整除$x y^3$，所以由@lem:noeth-monomial-membership可知该多项式不在理想中。
2. $x^3 y^2$是$x^2 y$的倍数，$x y^3$是$y^3$的倍数。最小生成元是$x^4$、$x^2 y$和$y^3$。标准单项式是$1, x, x^2, x^3, y, xy, y^2, x y^2$，共八个。
3. $x^2 > x y^4 > x y > y^3$.
:::

::: answer chk:noeth-varieties
1. $V(xy, x + y - 2)$是两个点$(2, 0)$和$(0, 2)$。$V(x^2 - y^2)$是两条直线$y = x$和$y = -x$。
2. 由@prop:noeth-variety-operations可知，$V(x^2 - y^2) = V(x - y) \cup V(x + y)$，而且每条直线都不可约。
3. $f = x^2 + y^2$在$\mathbb{C}^2$中不存在这样的$f$。一个常数$f$给出$\emptyset$或$\mathbb{C}^2$。如果$f$包含$y$且次数为$d \geq 1$，则将其$y^d$的系数写成$c(x)$。对于每一个具有$c(x_0) \neq 0$的无穷多个$x_0$，多项式$f(x_0, y)$在$\mathbb{C}$中有一个根。如果$f$仅包含$x$，那么$V(f)$包含一条完整的直线$x = x_0$。在每种情况下，$V(f)$都是无穷的。
:::

::: answer chk:noeth-factorization
1. 不是。这个环不是整环，因为对$x$的类$\varepsilon$有$\varepsilon^2 = 0$，而命题只适用于整环。
2. @prop:noeth-factorization-exists的证明只用到主理想。在唯一分解整环$F[x_1, x_2, \dots]$中，主理想的链会终止。题目中的链由非主理想组成。
3. $(2, x)$，因为$\mathbb{Z}[x]/(2, x) \cong \mathbb{F}_2$是一个域。理想$(3, x)$也适用。
:::

::: answer chk:noeth-primary
1. 由@prop:noeth-primary-z可知，$(12)$不是准素理想：$12$有两个素因子$2$和$3$。$(49) = (7^2)$是准素理想。
2. $(72) = (8) \cap (9)$.
3. 根是$(x, y)$。这个理想是准素理想。商环的基是$1, x, x^2, y, xy, x^2 y$。每个次数为$4$的单项式都是$x^3$或$y^2$的倍数，因此商环中理想$(x, y)$的每个元素$n$都满足$n^4 = 0$。若元素$c + n$中的$c \in F$不为零，则它是单位，逆元为$c^{-1}(1 - n/c + n^2/c^2 - n^3/c^3)$。所以零因子都满足$c = 0$，并且都是幂零元。
:::

::: answer chk:noeth-artinian
1. $\mathbb{Z}/12 \supsetneq (2) \supsetneq (4) \supsetneq (0)$，分别有$12$、$6$、$3$和$1$个元素。每经过一步真包含，元素个数就除以一个大于$1$的数，因此会消耗$12 = 2 \cdot 2 \cdot 3$的一个素因子。任何链都不超过三步。
2. $\mathbb{Q}$、$\mathbb{Z}/8 \times \mathbb{Z}/9$和$\mathbb{Q}[x]/(x^3)$是阿廷环。$\mathbb{Z}[x]$不是：$(2) \supsetneq (4) \supsetneq \cdots$永远不会停止。
3. 素理想对应于包含$x^2 (x - 1)$的$\mathbb{Q}[x]$的素理想，即$(x)$和$(x - 1)$。两个商环都是$\mathbb{Q}$，是一个域，因此两个素理想都是极大理想。
:::

## 练习题

::: solution exr:noeth-generators-monomial
1. $x^2 y^3$是$x^2 y^2$的倍数。最小生成元是$x^5$、$x^3 y$、$x^2 y^2$和$x y^4$。
2. $x^4 y$是$x^3 y$的倍数，$x y^5$是$x y^4$的倍数，因此$x^4 y + x y^5 \in I$。没有生成元能整除$x^4$，所以由@lem:noeth-monomial-membership可知$x^4 + x y^5 \notin I$。
3. 不是：每个生成元都是$x$的倍数。单项式$1, y, y^2, \dots$是标准单项式，因此由@prop:noeth-standard-basis可知，$F[x, y]/I$的维数是无限的。
:::

::: solution exr:noeth-is-noetherian
1. 是的：它是$\mathbb{Z}[x, y]$（@cor:noeth-polynomials）的商。
2. 不，由@ex:noeth-infinitely-many。
3. 是的：它是$\mathbb{Z}[x, y]$在$x \mapsto \tfrac13$、$y \mapsto i$下的像，因此是$\mathbb{Z}[x, y]$的一个商。
4. 是的，它是有限的。它也是$\mathbb{F}_2[x]$的一个商。
5. 是的。设$J$是非零理想，设$k$是其元素（写成最简分数）的分子中$2$的最小幂次。元素$2^k u$若满足$u$是环中的单位，就属于$J$；而$J$的每个元素都是$2^k$的倍式。所以$J = (2^k)$，故该环是主理想整环。@exr:noeth-fractions给出了第二种证法。
:::

::: solution exr:noeth-small-varieties
1. $V(x^2 - y^2)$是两条直线 $y = \pm x$。$V(x^2 + y^2)$是原点。
2. $V(xy, x - 1) = \{ (1, 0) \}$。$V(xy, x^2 + y^2 - 4)$是四个点$(\pm 2, 0)$和$(0, \pm 2)$。
3. $V(y - x^2, y - 1) = \{ (1, 1), (-1, 1) \}$。$V((y - x^2)(y - 1))$是抛物线与直线$y = 1$的并集。
:::

::: solution exr:noeth-fractions
1. $R$是$S^{-1}R$的一个子环，因此$J \cap R$是$R$的一个理想。如果$a/s \in J$，则$a = s \cdot (a/s) \in J \cap R$。反之，如果$a \in J \cap R$且$s \in S$，则$a/s = (1/s) \cdot a \in J$。
2. $S^{-1}R$中的链$J_1 \subseteq J_2 \subseteq \cdots$给出$R$中的链$J_k \cap R$，后者会终止。由第1部分可知，$J_k$由$J_k \cap R$决定，所以第一条链也会终止。对$\mathbb{Z}_{(p)}$，取$S$为与$p$互素的整数；对$\mathbb{Z}[\tfrac1n]$，取$n$的幂。
:::

::: solution exr:noeth-minimal-generators
1. $x^2 y^2$是$x^2 y$的倍数。最小生成元是$y^4$、$x y^3$、$x^2 y$和$x^3$，即阶梯的四个角点。
2. 标准单项式是$1, x, x^2, y, xy, y^2, x y^2, y^3$。所以由@prop:noeth-standard-basis可知$\dim F[x, y]/I = 8$。
3. $(x, y)^3 = (x^3, x^2 y, x y^2, y^3)$，标准单项式为$1, x, y, x^2, xy, y^2$。
:::

::: solution exr:noeth-surjective-injective
1. 如果$\varphi^k(m) = 0$，那么$\varphi^{k+1}(m) = 0$。因为$M$是诺特环，所以该链会终止：存在某个$n$，使$\ker \varphi^n = \ker \varphi^{n+1}$。
2. $\varphi^n$是满射，所以存在某个$m'$，使$m = \varphi^n(m')$。于是$\varphi^{n+1}(m') = \varphi(m) = 0$，所以$m' \in \ker \varphi^{n+1} = \ker \varphi^n$，并且$m = \varphi^n(m') = 0$。
3. 乘以$2$。它是满射，因为$a/2^k$的类等于$2$乘$a/2^{k+1}$的类。$\tfrac12$的类在它的核中。这个模不是诺特模：$1/2^k$的倍数的类构成一个永不终止的链。
:::

::: solution exr:noeth-z-x-squared
1. $R$是$\mathbb{Z}[x]$的商，而它是诺特的。又，$R$由$1$和$\varepsilon$作为$\mathbb{Z}$-模生成，所以它是诺特$\mathbb{Z}$-模。它的理想是子模。
2. 假设$(2, \varepsilon) = (g)$，其中$g = a + b\varepsilon$。满足$\varepsilon \mapsto 0$的同态$R \to \mathbb{Z}$把$(2, \varepsilon)$映到$(2)$上，把$(g)$映到$(a)$上，因此$a = \pm 2$。写成$\varepsilon = g(c + d\varepsilon) = ac + (bc + ad)\varepsilon$。于是由$ac = 0$得$c = 0$，而$1 = ad = \pm 2d$不可能。
3. $R/(\varepsilon) \cong \mathbb{Z}$是整环，因此$(\varepsilon)$是素理想，也当然是准素理想。
:::

::: solution exr:noeth-ideal-of-points
1. 每一个$f$都可以通过按$x_i - a_i$的幂展开$f$，写成$f(a) + \sum (x_i - a_i) g_i$的形式。因此，$f(a) = 0$当且仅当$f \in (x_1 - a_1, \dots, x_n - a_n)$成立。在$a$处求值，会把$F[x_1, \dots, x_n]$映满域$F$，其核正是该理想；由@thm:rquo-first-isomorphism，该理想是极大理想。
2. 每一个点$\{a\} = V(x_1 - a_1, \dots, x_n - a_n)$都是一个代数簇。由@prop:noeth-variety-operations，有限多个代数簇的并仍是代数簇。@prop:noeth-varieties-stop的证明表明，对每个代数簇$X$，都有$V(I(X)) = X$。
3. 设有$f = xy$和$g = x^2 + y^2 - x - y$。若$x = 0$，则$y^2 - y = 0$；若$y = 0$，则$x^2 - x = 0$。
:::

::: solution exr:noeth-power-series
1. 若$f = a x^d + \cdots$和$g = b x^d + \cdots$属于$I$，则$f - g = (a - b) x^d + \cdots$和$rf = ra x^d + \cdots$也属于$I$。因此$L_d$是理想。由$xf = a x^{d+1} + \cdots$，得到$L_d \subseteq L_{d+1}$。这条链止于某个$N$。对每个$d \leq N$，在$I$中选取$f_{d,1}, \dots, f_{d,k_d}$，使其首项为最简项$c_{d,j} x^d$，其中$c_{d,j}$生成$L_d$。
2. 若$f$的首项为$a x^e$且$e < N$，则$a = \sum_j r_j c_{e,j}$；并且$f - \sum_j r_j f_{e,j}$的首项次数更高。经过至多$N$步，我们得到$g \in I$，其首项次数至少为$N$，或者$g = 0$。
3. 若$g$的首项为$a x^e$且$e \geq N$，则$a \in L_N$，从而$a = \sum_j r_{e,j} c_{N,j}$。减去$\sum_j r_{e,j} x^{e-N} f_{N,j}$，并对$e + 1, e + 2, \dots$重复此步骤。$e$这一步只改变次数至少为$e$的项的系数。因此幂级数$h_j = \sum_{e \geq N} r_{e,j} x^{e-N}$定义良好，且$g - \sum_j h_j f_{N,j}$的每个系数都是$0$。所以$f$属于由有限多个$f_{d,j}$生成的理想。
:::

::: solution exr:noeth-hilbert-contradiction
1. $f_{k+1}$属于$I \setminus (f_1, \dots, f_{k-1})$，其中$f_k$的次数最小。因此$\deg f_k \leq \deg f_{k+1}$。这样的选择是可行的，因为$I$不是有限生成的。
2. $R$中的理想链终止，因此对某个$k$，有$(a_1, \dots, a_k) = (a_1, \dots, a_{k+1})$。于是$a_{k+1} \in (a_1, \dots, a_k)$。
3. 记$d_j = \deg f_j$。多项式$g = f_{k+1} - \sum_{j \leq k} r_j x^{d_{k+1} - d_j} f_j$属于$I$，其$x^{d_{k+1}}$项的系数为$a_{k+1} - \sum r_j a_j = 0$。因此$\deg g < d_{k+1}$。若$g \in (f_1, \dots, f_k)$，则$f_{k+1}$也成立。于是$g \in I \setminus (f_1, \dots, f_k)$的次数小于$f_{k+1}$的次数，这与$f_{k+1}$的选取矛盾。
:::

::: solution exr:noeth-dickson-induction
1. 设$i_1$是使序列取得最小值的下标。设$i_2 > i_1$是在$i_1$之后的各项中取得最小值的下标，如此继续。每个最小值都存在，因为任何非空自然数集合都有最小元素。后一个最小值是在更少的项上取得的，因此不小于前一个最小值。
2. 当$n = 1$时，第1部分给出$i < j$，且$\alpha(i) \leq \alpha(j)$。当$n > 1$时，取一个首项不递减的子列。按对$n - 1$的假设，该子列中有两项$i < j$，其最后$n - 1$项有序。它们的首项也有序。
3. 若单项式$x^{\alpha(1)}, \dots, x^{\alpha(k)}$不能生成$I$，则$I$中有某个单项式不在它们生成的理想中，我们把它取作$x^{\alpha(k+1)}$。若这一过程永不停止，则由第2部分，存在$i < j$满足$\alpha(i) \leq \alpha(j)$，且$x^{\alpha(j)}$属于由前面的单项式生成的理想，矛盾。因此，$I$中有有限多个单项式生成它。把其中每个单项式替换为$M$中整除它的单项式。
:::

::: solution exr:noeth-subring-not-noetherian
1. 由生成元$x y^{k}$的$a \geq 1$个因子相乘得到的是$x^a y^b$，其中$b$为任意自然数。反过来，$S$的每个单项式都是生成元的乘积。因此，$S$的单项式是$1$以及满足$a \geq 1$的$x^a y^b$，$S$由它们张成。
2. $I_k$中的元素形如$\sum_{j \leq k} s_j x y^j$，其中$s_j \in S$。$s_j$中的单项式要么是$1$，要么其$x$次至少为$1$。因此，右边$x$次为$1$的单项式都在$x, xy, \dots, x y^k$之中，而$x y^{k+1}$不会出现。
3. $S$是Noether环$F[x, y]$的一个子环，而$S$不是Noether环。
:::

::: solution exr:noeth-two-decompositions
1. 若$m \in M$，则$m^k \in M^k$。若$a \notin M$，则$M + (a) = R$，因为$M$是极大理想。因此对某些$b \in R$和$m \in M$，有$ab = 1 - m$。于是$ab(1 + m + \dots + m^{k-1}) = 1 - m^k$，所以$a$是模$M^k$的单位。$R/M^k$的零因子不是单位，因此它是$M$中某个元素的类，并且是幂零的。又$M^k \neq R$。所以$M^k$是准素的，其根为$M$。
2. 由@lem:noeth-monomial-membership，两个单项式理想的交是单项式理想；一个单项式属于这个交，当且仅当每个理想各有一个生成元整除它。对于$(x)$和$(x^2, y)$，这些单项式是$x^2$或$xy$的倍数。对于$(x)$和$(x^2, xy, y^2)$，它们是$x^2$、$xy$或$x y^2$的倍数，因此也是$x^2$或$xy$的倍数。理想$(x)$是素理想，而由第1部分，$(x, y)^2$是准素理想，因为$(x, y)$是极大理想。
3. 设$F[x, y]$的自同构$\sigma$满足$x \mapsto x$和$y \mapsto y + cx$。它把$(x)$映到$(x)$，把$(x^2, y)$映到$(x^2, y + cx)$，把$I$映到$(x^2, xy + cx^2) = I$。它保持交和准素理想。不同的$c$对应的理想$(x^2, y + cx)$互不相同：元素$g x^2 + h (y + cx)$的$1$次项为$h(0, 0)(y + cx)$，因此满足$c' \neq c$的$x$和$y + c'x$都不属于该理想。
:::

::: solution exr:noeth-hilbert1890
1. 设$J$是由所有$F_k$生成的理想。由@cor:noeth-polynomials，它有有限个生成元，且每个生成元都是有限个$F_k$的组合。设$m$为出现的最大下标。则$J = (F_1, \dots, F_m)$，且每个$F_k$都属于它。
2. 设$J$由一组形式生成。若没有有限子集生成$J$，则先在该集合中取$F_1$，再取$F_{k+1}$使$F_{k+1} \notin (F_1, \dots, F_k)$。希尔伯特的结论给出$F_{m+1} \in (F_1, \dots, F_m)$，矛盾。现在设$J$由形式$f^h$生成，其中$f \in I$。则$J = (f_1^h, \dots, f_r^h)$，其中$f_i \in I$。对$f \in I$，写$f^h = \sum A_i f_i^h$并令$x_0 = 1$。由$f^h(1, x_1, \dots, x_n) = f$，得到$f = \sum A_i(1, x_1, \dots, x_n) f_i$。因此$I = (f_1, \dots, f_r)$。
3. 取$F_k = x_k$。把$x_1, \dots, x_m$映到$0$并固定其他变量的同态消去$(x_1, \dots, x_m)$，但不消去$x_{m+1}$。
:::

::: solution exr:noeth-noether1921
1. 设$P = K \cap L$，其中$K \neq P$，$L \neq P$。取$k \in K \setminus P$和$l \in L \setminus P$。则$kl \in K \cap L = P$，而$P$不是素理想。
2. 由$(a) \cap (b) = (\operatorname{lcm}(a, b))$，$(0) = (a) \cap (b)$推出$a = 0$或$b = 0$。包含$(p^k)$的理想是$(p^j)$，其中$j \leq k$，它们构成一条链，因此其中两个的交就是较小的那个。若$n > 1$有两个素因子，则$n = p^k m$，其中$p \nmid m$和$m > 1$，且$(n) = (p^k) \cap (m)$，这两个理想都严格大于$(n)$。
3. 如同@exr:noeth-two-decompositions，同时属于两个理想的单项式是$x^2$、$xy$或$y^2$的倍数。因此交为$(x, y)^2$，它是准素理想，但不是不可约的。
:::

::: solution exr:noeth-lasker1905
1. $(x) \cap (y)$中的单项式是$xy$的倍数。$(xy) \cap (x^2, y^2)$中的单项式是$x^2 y$或$x y^2$的倍数。理想$(x)$和$(y)$是素理想。在$F[x, y]/(x^2, y^2)$中，取基$1, x, y, xy$，理想$(x, y)$的每个元素$n$都满足$n^3 = 0$，且满足$c \neq 0$的元素$c + n$是单位。因此$(x^2, y^2)$是$(x, y)$-准素的。
2. $(x) \cap (y) = (xy)$ 包含 $xy$，而它不在 $I$ 中。$(x) \cap (x^2, y^2)$ 包含 $x^2$，并且 $(y) \cap (x^2, y^2)$ 包含 $y^2$。两者都不在 $I$ 中。
3. $V(x^2 y, x y^2)$是两条坐标轴的并。由$(x^2, y^2)$定义的代数簇是原点，它位于坐标轴上，因此这个代数簇看不出这个理想。
:::

::: solution exr:noeth-compute
1. 极小生成元是$x^4$、$y^3$、$z^2$、$x^2 y^2$、$xyz$和$x^3 z$。函数舍去$x^2 y^2 z$，它是$x^2 y^2$的倍数。
2. 维数为$15$。层$z^0$有$10$个单项式：$1, x, x^2, x^3, y, xy, x^2 y, x^3 y, y^2, x y^2$。层$z^1$有$5$个单项式：$z, xz, x^2 z, yz, y^2 z$。
3. 单项式$yz$和$y^2 z$被移去，剩下$13$个标准单项式。生成元$xyz$现在是$yz$的倍数，不再极小。
:::
