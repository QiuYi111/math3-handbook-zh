---
title: 答案与解法
---

## 自我检测

::: answer chk:kpit-opening
1. 取$(x, y, z, w) = (s^3, s^2 t, s t^2, t^3)$，则$xz - y^2 = s^4 t^2 - s^4 t^2 = 0$、$xw - yz = s^3 t^3 - s^3 t^3 = 0$和$yw - z^2 = s^2 t^4 - s^2 t^4 = 0$都成立。
2. 在$y = z = 0$上，$xz - y^2$和$yw - z^2$都为零。第三个二次曲面变成$xw = 0$，所以这条直线与它交于$(1 : 0 : 0 : 0)$和$(0 : 0 : 0 : 1)$。
:::

::: answer chk:kpit-avoidance
1. 取$x + y^2$。它不在$(x)$中，也不在$(y)$中，$y^2$和$x$两项说明了这一点。模$x + y$时，可以令$y = -x$，于是在$k[x]$中有$x + x^2 \neq 0$。
2. 包含$x^2$的素理想包含$x$，而$(x)$是包含$(x^2, xy)$的素理想。因此$(x)$是该理想上的唯一极小素理想，高度为$\operatorname{ht}((x)) = 1$。
:::

::: answer chk:kpit-principal
1. 素理想$(2)$和$(3)$的高度都是$1$，可由链$(0) \subsetneq (p)$看出。
2. 幂零元属于每个素理想。因此在$(x)$上取极小的素理想就是$A$的极小素理想，它们的高度为$0$。
:::

::: answer chk:kpit-height
1. 由@thm:kpit-height可知，高度至多为$2$。该环是整环，所以高度为$0$意味着$\mathfrak{p} = (0)$，而这仅在$f = g = 0$时成立。另外两个值也都可能出现：$(x_1)$在$(x_1, x_1)$上取极小，而$(x_1, x_2)$在其自身上取极小。
2. 如果所有$x_i$都在$\mathfrak{q}$中，那么$\mathfrak{q}$就是一个素数（素理想），满足$I \subseteq \mathfrak{q} \subsetneq \mathfrak{p}$，于是$\mathfrak{p}$不是$I$上的极小素理想。
:::

::: answer chk:kpit-converse
1. 是的。唯一在$(x)$上取极小的素理想是$(x)$，其高度为$1$，属于$x + y^2 \notin (x)$。因此$(x, x + y^2) = (x, y^2)$的根是$(x, y)$。
2. 不能。该证明选取$x_2$，它不在$(x_1)$的极小素理想中，也不在$x^2 \in (x)$中。事实上，$(x, x^2) = (x)$，而它的极小素理想$(x)$的高度为$1$，不是$2$。
:::

::: answer chk:kpit-consequences
1. 主理想整环是诺特环，它的所有理想都是主理想，其中高度为$1$的就是素理想。因此它是唯一分解整环。
2. 在$\mathbb{Z}[x]$中，链$(0) \subsetneq (2)$给出$(0) \subsetneq (2) \subsetneq (2, x)$。同样地，转到$\mathbb{Z}[x][y]$可得$(0) \subsetneq (2) \subsetneq (2, x) \subsetneq (2, x, y)$。
:::

::: answer chk:kpit-examples
1. 把$y^2$换成$xz$，$x y^2 w$就变成$x^2 z w$，属于$x^i z w^j$的形式，其中$i = 2$，$j = 1$。两者的像都是$s^3 \cdot s^4 t^2 \cdot t^3 = s^6 \cdot s t^2 \cdot t^3 = s^7 t^5$。
2. 链$(0) \subsetneq (x_4) \subsetneq (x_4, x_5) \subsetneq (x_4, x_5, x_6) = \mathfrak{p}_3$由$A$中位于$\mathfrak{p}_3$内的素理想组成，所以它们都不含在$S$中。由@thm:lclz-prime-correspondence可知，它们扩张到$S^{-1}A$后构成一条长度为$3$的素理想链。
:::

::: answer chk:kpit-fibres
1. 这里$\mathfrak{m}B = t^2 B$和$B/\mathfrak{m}B \cong k[t]/(t^2)$，维度为$0$。则@eq:kpit-fibre可写成$1 \le 1 + 0$，且成立等式。
2. 一个$B$中在$\mathfrak{m}$上的素理想包含$\mathfrak{m}B = (x)$。$k[x, u]$中位于$(x, u)$内且包含$x$的素理想是$(x)$，以及对应于一个不可约元$g \in k[u]$的$(x, g)$，其中$g(0) = 0$，即$g = u$相差一个单位。因此，这些素理想是$(x)$和$(x, u)$。
:::

## 练习题

::: solution exr:kpit-heights-xyz
这两个理想都是素理想，商环为$k[y, z]$和$k[z]$。链$(0) \subsetneq (x) \subsetneq (x, y)$给出高度至少为$1$和$2$，而@thm:kpit-height给出至多为$1$和$2$。因此$\operatorname{ht}((x)) = 1$和$\operatorname{ht}((x, y)) = 2$。商环的维数为$2$和$1$，由@cor:nlst-polynomial-dimension可知。在两种情况下，@eq:kpit-height-dim成立且取等号，$1 + 2 = 2 + 1 = 3$。
:::

::: solution exr:kpit-heights-z
$(6)$的极小素理想是$(2)$和$(3)$，每个高度为$1$，即$\operatorname{ht}((6)) = 1$。理想$(2, x)$是$\mathbb{Z}[x]$中的极大理想，因为$\mathbb{Z}[x]/(2, x) \cong \mathbb{F}_2$。链$(0) \subsetneq (2) \subsetneq (2, x)$给出高度至少为$2$，而@thm:kpit-height给出高度至多为$2$。因此，$\operatorname{ht}((2, x)) = 2$。
:::

::: solution exr:kpit-principal-prime
设$\mathfrak{p}$在$(x)$上是极小的。由@thm:kpit-principal知，$\operatorname{ht}(\mathfrak{p}) \le 1$。由于$A$是整环，$(0)$是素理想，且$(0) \subsetneq \mathfrak{p}$因为$x \neq 0$属于$\mathfrak{p}$。因此，$\operatorname{ht}(\mathfrak{p}) = 1$。若$\mathfrak{p} = (x)$是非零主素理想，则$x$是非单位，且$\mathfrak{p}$在$(x)$上是极小的，故其高度为$1$。
:::

::: solution exr:kpit-avoidance
数学归纳法应用于$n$。对于$n = 1$，无需证明。设$n \ge 2$。若$I$位于$n - 1$个理想之并中，则归纳假设适用于这些理想。否则，对每个$j$，选取$a_j \in I$，使其不在每一个$I_i$中且满足$i \neq j$。则$a_j \in I_j$。

对于$n = 2$代入$a = a_1 + a_2 \in I$。如果$a \in I_1$，则$a_2 = a - a_1 \in I_1$，这是错误的。同样地，$a \notin I_2$。

对于$n \ge 3$，理想$I_n$是素的理想。设$a = a_n + a_1 a_2 \cdots a_{n - 1} \in I$。若$a \in I_n$，则$a_1 \cdots a_{n - 1} \in I_n$，所以存在$a_i$满足$i < n$，它位于素理想$I_n$中，这与事实不符。若$a \in I_j$且$j < n$，则$a_1 \cdots a_{n - 1} \in I_j$因为$a_j \in I_j$，所以$a_n \in I_j$，这与事实不符。

在两种情况下，$a \in I$都不在$I_j$中。这与$I \subseteq I_1 \cup \dots \cup I_n$相矛盾。
:::

::: solution exr:kpit-avoidance-fails
环$A$以$1, x, y$为$\mathbb{F}_2$上的基，具有$x^2 = xy = y^2 = 0$。因此$\mathfrak{m} = \{0, x, y, x + y\}$。$x$的一个倍数是$(a + bx + cy)x = ax$，具有$a \in \mathbb{F}_2$，所以$(x) = \{0, x\}$。同样地，$(y) = \{0, y\}$和$(x + y) = \{0, x + y\}$也是如此。它们的并集是$\mathfrak{m}$，包含四个元素，且不在其中任何一个理想中。这些理想都不是素理想：$y \cdot y = 0$包含于$(x)$，而$y$不包含，其他情形亦然。因此这三个理想均不是素理想，而更强形式的@exr:kpit-avoidance最多允许两个非素理想。
:::

::: solution exr:kpit-local-finite
1. 每一个素理想都位于$\mathfrak{m}$中，因此每一个素理想的链都可以延伸至以$\mathfrak{m}$结束，并且以$\dim A = \operatorname{ht}(\mathfrak{m})$结束。理想$\mathfrak{m}$是有限生成的，因为$A$是诺特环。所以$\mathfrak{m}/\mathfrak{m}^2$对$k$的维数是有限的$d$，而$\mathfrak{m}$有一个由$d$个元素构成的生成集，根据A6，@prop:jrad-minimal-generators。由于$\mathfrak{m}$自身是最小的素理想覆盖，@thm:kpit-height推出$\operatorname{ht}(\mathfrak{m}) \le d$。
2. 设$\mathfrak{p}$是素理想，由有限多个元素生成，记为$n$，且它自身是它上面的极小素理想。因此由@thm:kpit-height得$\operatorname{ht}(\mathfrak{p}) \le n$。
:::

::: solution exr:kpit-height-dim
1. $A$的极小素理想是$(x)$和$(y, z)$，如@ex:kpit-two-components所示，因此$\operatorname{ht}(I) = 0$。环$A/I$是$k[x]$在$(x)$处的局部化，维数为$1$。环$A/(x)$是$k[y, z]$在$(y, z)$处的局部化，维数为$2$。每一个素理想链都可以向下延伸，使其从一个极小素理想开始，且$\dim A/(y, z) = 1$，所以$\dim A = 2$。现在$0 + 1 < 2$。
2. 一个非零素数$\mathfrak{p}$满足$(0) \subsetneq \mathfrak{p} \subseteq \mathfrak{m}$。若$\mathfrak{p} \neq \mathfrak{m}$，则该链的长度为$2$。因此，$A$的素数为$(0)$和$\mathfrak{m}$。对于$I = 0$，等式@eq:kpit-height-dim的两边都等于$1$。对于一个真$I \neq 0$，$I$上的唯一素数是$\mathfrak{m}$，所以$\operatorname{ht}(I) = 1$且$\dim A/I = 0$。再次，两边都等于$1$。
:::

::: solution exr:kpit-xy-zw
将$f = xy - zw$视为关于$x$的次数为$1$的多项式，系数在$R = k[y, z, w]$中，分别为$y$和$-zw$。若$f = gh$成立，则$x$中的次数之和为$1$，因此其中一个因子，比如$h$，属于$R$。于是$h$整除$y$和$zw$，而它们在唯一分解域$R$中的公共因数仅为单位元。所以$f$是不可约的。环$k[x, y, z, w]$由A4，@thm:pring-ufd可知是唯一分解域，因此$f$是素元（由A4，@prop:ufd-ufd-irreducible-prime）。由@prop:kpit-principal-prime知，$(f)$的高为$1$。
:::

::: solution exr:kpit-nonzerodivisor
1. 由@thm:lclz-prime-correspondence，$A_{\mathfrak{p}}$的素理想与$A$中位于$\mathfrak{p}$内的素理想一一对应，且$\mathfrak{p}$是其中唯一的。因此$\mathfrak{p}A_{\mathfrak{p}}$是$A_{\mathfrak{p}}$唯一的素理想，因而是它的幂零根。设$\mathfrak{p}$中$a \neq 0$。则$a/1$是幂零元，所以存在$s a^n = 0$，其中$s \notin \mathfrak{p}$且$n \ge 1$。取满足此条件的最小$n$，对应的元为$s$。令$b = s a^{n - 1}$。则$b \neq 0$：当$n = 1$时，它就是$s \neq 0$；当$n \ge 2$时，由$n$的选择可得。由于$ab = 0$，元素$a$是零因子。
2. 设$\mathfrak{p}$在$(x)$上是极小的。由@thm:kpit-principal得$\operatorname{ht}(\mathfrak{p}) \le 1$。若$\operatorname{ht}(\mathfrak{p}) = 0$，则$\mathfrak{p}$是$A$的极小素理想且包含$x$，所以$x$是零因子，由第1部分知。但$0$不是零因子，矛盾。因此每个在$(x)$上是极小的素理想，其高度都为$1$。由@prop:prsp-minimal-exist知这样的素理想存在，因为$(x) \neq A$。因此$\operatorname{ht}((x)) = 1$。
:::

::: solution exr:kpit-height-quotient
1. 记$x = x_1$，$\bar A = A/(x)$和$\bar{\mathfrak{p}} = \mathfrak{p}/(x)$，并令$h = \operatorname{ht}(\bar{\mathfrak{p}})$。由@cor:kpit-local-finite，它是有限的。由@thm:kpit-converse，在诺特环$\bar A$中，存在$y_1, \dots, y_h \in \mathfrak{p}$，使得它们的类以$\bar{\mathfrak{p}}$为极小素理想。设$\mathfrak{q}$是满足$(x, y_1, \dots, y_h) \subseteq \mathfrak{q} \subseteq \mathfrak{p}$的素理想。则$\mathfrak{q}/(x)$是$\bar A$的素理想，它包含$y_i$的类，且包含于$\bar{\mathfrak{p}}$，所以$\mathfrak{q} = \mathfrak{p}$。因此$\mathfrak{p}$在$h + 1$个元素上是极小的，且由@thm:kpit-height得$\operatorname{ht}(\mathfrak{p}) \le h + 1$。
2. $n = 1$的情形就是第1部分。当$n \ge 2$时，第1部分给出$\operatorname{ht}(\mathfrak{p}) \le \operatorname{ht}(\mathfrak{p}/(x_1)) + 1$。在诺特环$A/(x_1)$中，素理想$\mathfrak{p}/(x_1)$包含$x_2, \dots, x_n$的类。把$A/(x_1)$对它们作商得到$A/I$，而$\mathfrak{p}$在其中的像是$\mathfrak{p}/I$。由归纳法得$\operatorname{ht}(\mathfrak{p}/(x_1)) \le \operatorname{ht}(\mathfrak{p}/I) + n - 1$。相加即得结论。当$\mathfrak{p}$在$I$上是极小的时，右边等于$n$，从而得到@thm:kpit-height。
:::

::: solution exr:kpit-converse-ideals
令$J_i = (x_1, \dots, x_i)$，其中$J_0 = (0)$。我们依次选取$x_1, x_2, \dots$，使每个在$J_i$上是极小的素理想，其高度恰好为$i$。当$i = 0$时，这些就是$A$的极小素理想，其高度为$0$。

设$i < n$，并假设$J_i$已经选好。由@thm:prsp-components知，在$J_i$上是极小的素理想$\mathfrak{q}_1, \dots, \mathfrak{q}_r$只有有限多个，每个高度为$i < n$。若$I \subseteq \mathfrak{q}_j$，则$\operatorname{ht}(I) \le \operatorname{ht}(\mathfrak{q}_j) = i$，矛盾。由@prop:kpit-avoidance知，存在$x_{i + 1} \in I$，不在任何$\mathfrak{q}_j$中。设$\mathfrak{Q}$是在$J_{i + 1}$上是极小的素理想。由@prop:prsp-minimal-exist知它包含某个$\mathfrak{q}_j$，且$x_{i + 1} \in \mathfrak{Q}$，所以包含是严格的。在$\mathfrak{q}_j$下方长度为$i$的链可以加上$\mathfrak{Q}$来延长，因此$\operatorname{ht}(\mathfrak{Q}) \ge i + 1$。由@thm:kpit-height得$\operatorname{ht}(\mathfrak{Q}) \le i + 1$。

由于$J_i \subseteq I \neq A$，存在在$J_i$上是极小的素理想，因此对每个$i \le n$都有$\operatorname{ht}(J_i) = i$。
:::

::: solution exr:kpit-ufd
*由唯一分解定理。* 设$\mathfrak{p}$是高度为$1$的素理想，且$a \neq 0$属于$\mathfrak{p}$。则$a$是非单位元，可写成不可约元的乘积，而这些不可约元由A4，@prop:ufd-ufd-irreducible-prime，都是素元。其中有一个，比如$\pi$，属于$\mathfrak{p}$。所以$(0) \subsetneq (\pi) \subseteq \mathfrak{p}$，其中$(\pi)$是素理想，而$\operatorname{ht}(\mathfrak{p}) = 1$推出$\mathfrak{p} = (\pi)$。

*因式分解存在。* 假设某个非零非常数元素不是不可约元素的乘积。由于$A$是诺特环，对于这样的$a$，在所有理想$(a)$中存在一个极大理想。这个$a$不是不可约的，因此可写成$a = bc$与非单位元素$b$和$c$的乘积。若$(a) = (b)$，则$b = ad$对某个$d$成立，而$a = adc$推出$dc = 1$，这与事实矛盾。所以$(a) \subsetneq (b)$，同样地$(a) \subsetneq (c)$也成立。由极大性可知$b$和$c$都是不可约元素的乘积，因而$a$也是不可约元素的乘积，矛盾。

不可约元素是素元。设$a$为不可约元素。由@prop:prsp-minimal-exist可知，存在一个关于$(a)$的素元$\mathfrak{p}$，且其高度为$1$（由@prop:kpit-principal-prime得）。根据假设$\mathfrak{p} = (\pi)$。则$a = \pi c$成立，且$c$是单位，因为$a$不可约而$\pi$不是单位。因此$(a) = (\pi)$是素元。

由A4可知，@prop:ufd-prime-criterion，$A$是一个唯一分解整域。
:::

::: solution exr:kpit-polynomial-bound
1. 由@thm:lclz-fibre可知，$A[x]$关于$A$的一个素理想$\mathfrak{p}$的素理想在包含关系下与$A[x] \otimes_A k(\mathfrak{p}) \cong k(\mathfrak{p})[x]$的素理想相匹配。这是一个主理想整环，其素理想的链最多包含两个素理想。
2. @thm:kpit-polynomial的证明下界对每个环都成立。若$\dim A = r$是有限的，则$m + 1$素理想链收缩为至多$r + 1$个不同的$A$素理想，因为这些理想构成一个链。由第1部分可知，每个理想都是$A[x]$中至多两个素理想的收缩。因此$m + 1 \le 2(r + 1)$，且$m \le 2r + 1$。若$\dim A = \infty$，则无需证明。
3. 只有上界用到它。它需要@cor:kpit-local-finite来得到$d$的有限高度，还需要在诺特局部环$A_{\mathfrak{p}}$中用到@thm:kpit-converse。它还需要@thm:kpit-height，而$A_{\mathfrak{p}}[x]$由A4，@thm:noeth-hilbert-basis，是诺特的。
:::

::: solution exr:kpit-nagata
写出$V_i$对应$i$个变量块，因此$\mathfrak{p}_i = (V_i)$。一个多项式属于$\mathfrak{p}_i$当且仅当其每一项都包含$V_i$中的一个变量。因此，一个非零$f$属于$\mathfrak{p}_i$，仅当其在$i$中满足$V_i$且涉及$f$的变量。

1. 当$J = 0$时情形显然。设$f \neq 0$属于$J$，令$F$为满足$f \in \mathfrak{p}_i$的$i$的有限集。假设对每个$i \in F$都有$J \not\subseteq \mathfrak{p}_i$，并选取$h_i \in J \setminus \mathfrak{p}_i$。令$A'$为出现在$f$和$h_i$中的有限多个变量构成的多项式环，$J'$为$A'$中由这些元素生成的理想。每个$g \in J'$都属于$J$，因此属于某个$\mathfrak{p}_i$，进而属于素理想$\mathfrak{p}_i \cap A'$。对于与$A'$的变量相交的有限多个块$V_i$，这个素理想是真且非零的。对其余的块，$\mathfrak{p}_i \cap A' = 0$属于其他部分。于是$J'$属于$A'$的有限个素理想之并，由@prop:kpit-avoidance可知它属于其中一个，即$\mathfrak{p}_i \cap A'$。于是$f \in \mathfrak{p}_i$，故$i \in F$，且$h_i \in \mathfrak{p}_i$，矛盾。
2. 由@thm:lclz-prime-correspondence可知，$B = S^{-1}A$的素理想来自$A$中不与$S$相交的素理想，即位于$\bigcup_i \mathfrak{p}_i$中的素理想。由第1部分，这些正是某个$\mathfrak{p}_i$内部的素理想。不同的块给出不可比较的$\mathfrak{p}_i$，因此$B$的极大理想就是$\mathfrak{p}_i B$。非零的$f/s$属于$\mathfrak{p}_i B$当且仅当$f \in \mathfrak{p}_i$，因此只在有限多个中出现。
3. 在$\mathfrak{p}_i B$处对$B$作局部化会使$A \setminus \mathfrak{p}_i$变为可逆元，因此$B_{\mathfrak{p}_i B} \cong A_{\mathfrak{p}_i}$。不含$V_i$中变量的非零多项式位于$\mathfrak{p}_i$之外。先对它们取逆，得到$L[V_i]$，其中$L$是这些变量构成的多项式环的分式域。因此$A_{\mathfrak{p}_i}$是$L[V_i]$在素理想$(V_i)$处的局部化。由A4、@thm:noeth-hilbert-basis和@prop:lclz-noetherian，它是诺特环。由@prop:lclz-height，它的维数等于$(V_i)$在$L[V_i]$中的高度。这个高度为$i$。由$V_i$的前$j$个变量生成的理想构成的链长度为$i$，而@thm:kpit-height给出至多为$i$。
4. 设$I_1 \subseteq I_2 \subseteq \dots$为$R$的理想。若它们都为$0$，则无需证明。否则选取$f \neq 0$属于某个$I_N$，并令$\mathfrak{m}_1, \dots, \mathfrak{m}_r$为包含$f$的极大理想。对每个$j$，链$(I_n)_{\mathfrak{m}_j}$在诺特环$R_{\mathfrak{m}_j}$中从$n_j$起稳定。在任意其他极大理想$\mathfrak{m}$处，$f$的像为单位元，因此对$n \ge N$，$(I_n)_{\mathfrak{m}} = R_{\mathfrak{m}}$成立。令$n_0$为$N, n_1, \dots, n_r$中最大的。对$n \ge n_0$，模$I_n/I_{n_0}$在每个极大理想处为零，故由@prop:lclz-exact-local得$0$。所以链稳定，$R$是诺特环。由第2、3部分，$B$满足这些条件，故它是诺特环。由@prop:lclz-height和第3部分，其极大理想$\mathfrak{p}_i B$的高度为$i$，于是$\dim B = \infty$。
:::

::: solution exr:kpit-not-noetherian
1. 映射$A \to D$，$f \mapsto f(0)$，是满射，因为$D \subseteq A$为常数。它的核是$\mathfrak{q} = sK[s]$，因为每个没有常数项的多项式都属于$A$。由于$D$是整环，$\mathfrak{q}$是素理想。理想$\mathfrak{m}$是到$D/tD \cong k$的满射的核，因此是极大理想。
2. 元素$t$属于$\mathfrak{m}$。若$f \in \mathfrak{m}$，则$f/t \in K[s]$的常数项是$f(0)/t \in D$，因此$f/t \in A$且$f \in tA$。所以$\mathfrak{m} = tA$是$(t)$上的极小素理想。而且$0 \neq s \in \mathfrak{q}$，并且由于$t \notin \mathfrak{q}$，$\mathfrak{q} \subsetneq \mathfrak{m}$。因此$(0) \subsetneq \mathfrak{q} \subsetneq \mathfrak{m}$，且$\operatorname{ht}(\mathfrak{m}) \ge 2$。
3. 环$A$不是诺特环。每个$s/t^n$都属于$A$且$s/t^n = t \cdot s/t^{n + 1}$，因此$(s/t^n) \subseteq (s/t^{n + 1})$。若$s/t^{n + 1} = g \cdot s/t^n$且$g \in A$，则在整环$K[s]$中$g = 1/t$，但$g(0) = 1/t \notin D$。所以链$(s) \subsetneq (s/t) \subsetneq (s/t^2) \subsetneq \dots$永不终止。
:::

::: solution exr:kpit-krull-argument
1. 环$A/(x)$的理想是$A$-子模，所以$A/(x)$是阿廷环。由@thm:nart-akizuki，它的素理想都是极大理想，所以$\mathfrak{m}$是$A$中唯一同时包含$x$和$x \notin \mathfrak{q}$的素理想。令$J_n = \mathfrak{q}^{(n)} + (x)$。这些理想递减，每个$A/J_n$都是$A/(x)$的商。由@thm:flen-length-additive，长度$\ell(A/J_n)$不再下降，且至多为$\ell(A/(x))$。所以从某个$N$起它们保持不变，再由@thm:flen-length-additive，此时$\ell(J_n/J_{n + 1}) = 0$。于是$J_n = J_{n + 1}$对$n \ge N$成立。
2. 设$a \in \mathfrak{q}^{(n)}$，写出$a = b + cx$，其中$b \in \mathfrak{q}^{(n + 1)}$。则$cx \in \mathfrak{q}^{(n)}$。由@prop:pdec-symbolic可知这个理想是$\mathfrak{q}$-准素的，这不需要链条件；又$x \notin \mathfrak{q}$，所以$c \in \mathfrak{q}^{(n)}$。因此$M = \mathfrak{q}^{(n)}/\mathfrak{q}^{(n + 1)}$满足$M = xM \subseteq \mathfrak{m}M$。它是有限生成的，故由中山引理（A6，@thm:jrad-nakayama）得$M = 0$。
3. 取这样的$n$，并令$\mathfrak{n} = \mathfrak{q}A_{\mathfrak{q}}$。由符号幂的定义及@lem:lclz-ideals，得$\mathfrak{q}^{(n)}A_{\mathfrak{q}} = \mathfrak{n}^n$，同理对$n + 1$也成立。因此$\mathfrak{n}^n$是有限生成的，且等于$\mathfrak{n}^{n + 1} = \mathfrak{n} \cdot \mathfrak{n}^n$。在局部环$A_{\mathfrak{q}}$中应用中山引理得到$\mathfrak{n}^n = 0$。因此$\mathfrak{n}$是$A_{\mathfrak{q}}$中唯一的素理想，且$\operatorname{ht}(\mathfrak{q}) = 0$。
4. 在诺特环中，如@thm:kpit-principal的证明那样，在$\mathfrak{p}$处作局部化。每个理想都是有限生成的，且如正文所述，$A/(x)$具有有限长度。因此，严格位于$\mathfrak{p}$下方的每个素理想的高度都是$0$，从而$\operatorname{ht}(\mathfrak{p}) \le 1$。在这个例子中，由@exr:kpit-not-noetherian的第2部分可知，$A_{\mathfrak{m}}/(t) \cong A/\mathfrak{m} = k$的长度为$1$。素理想$\mathfrak{q}A_{\mathfrak{m}}$严格位于$\mathfrak{m}A_{\mathfrak{m}}$内部，并且包含$s \neq 0$，因此在整环$A_{\mathfrak{m}}$中，它的高度至少为$1$。由第3部分，它的符号幂中只有有限多个是有限生成的。
:::

::: solution exr:kpit-compute
对于$(xy, xz)$，该程序列出集合$\{x\}$和$\{y, z\}$，所以极小素理想是$(x)$和$(y, z)$，高度为$1$。零点集是平面$x = 0$和$x$轴的并集。对于$(xy, yz, xz)$，它列出$\{x, y\}$、$\{x, z\}$和$\{y, z\}$，所以高度为$2$。零点集是三条坐标轴的并集。各行分别为$(x, y, z, w)$和$(y, z, w, v)$的矩阵有$\binom{4}{2} = 6$个余子式：
$$ xz - y^2 , \quad xw - yz , \quad xv - yw , \quad yw - z^2 , \quad yv - zw , \quad zv - w^2 . $$
这些余子式在四维射影空间中一条有理正规曲线$(s^4 : s^3 t : s^2 t^2 : s t^3 : t^4)$上的锥面处为零。它们恰好割出这个锥面；这一点这里不加证明地陈述。
:::

::: solution exr:kpit-lean
理想`Ideal.span {x}`是主理想，Mathlib 找到了这个实例。定理`Ideal.height_le_one_of_isPrincipal_of_mem_minimalPrimes`是@thm:kpit-principal。

```lean
import Mathlib

example (R : Type*) [CommRing R] [IsNoetherianRing R] (x : R) (p : Ideal R)
    (hp : p ∈ (Ideal.span {x}).minimalPrimes) : p.height ≤ 1 :=
  Ideal.height_le_one_of_isPrincipal_of_mem_minimalPrimes _ p hp
```
:::
