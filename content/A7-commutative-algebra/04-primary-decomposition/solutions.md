---
title: 答案与解法
---

## 自我检测

::: answer chk:pdec-opening
1. $x^2 y^5 = x \cdot x y^5 \in (x)$，以及$x^2 y^5 \in (x^2) \subseteq (x^2, y)$。在$(x^2, xy)$中是$y^5 \cdot x^2$。
2. 放入$y = -3x$。$(x^2, y + 3x)$的每一个元素都变成$x^2$的倍数，而$x$保持$x$。
3. 不对。单项式$xy$属于$(x^2, xy)$，但$x^2$和$y^2$都不能整除它，所以$xy \notin (x^2, y^2)$。
:::

::: answer chk:pdec-primary
1. 是的，它的根式$(x, y)$是极大的，因此@prop:pdec-maximal-radical适用。
2. $((x^2, y) : x)$包含$x$和$y$，不包含$1$，因为$x \notin (x^2, y)$。由于$(x, y)$是极大的，商为$(x, y)$。接下来，$y + 1 \notin (x, y)$，所以由@lem:pdec-colon-primary的第3部分得$((x^2, y) : y + 1) = (x^2, y)$。
3. 不对。理想$(4, 2x)$由所有$f$组成，其中$4 \mid f(0)$，其余系数都是偶数。因此$2 \cdot x \in (4, 2x)$，且$2 \notin (4, 2x)$，但没有一个$x^n$属于该理想。
:::

::: answer chk:pdec-first-uniqueness
1. 不对。理想$(6)$不是准素理想，因为$2 \cdot 3 \in (6)$，而$2 \notin (6)$，且$3$的任意次幂都不属于$(6)$。一个准素分解是$(12) = (4) \cap (3)$。
2. 由@eq:pdec-monomial-colon，$((x^3, y) : x^2) = (x, y)$。它是最大的，因此其根等于自身。
3. $(x^2, y)$和$(x^2, y + x)$都包含$x^2$，并且由$xy = x(y + x) - x^2$和$y^2 = (y + x)(y - x) + x^2$，它们都包含$(x, y)^2$。模$(x, y)^2$后，它们是$x$和$y$平面上分别由$y$和$y + x$张成的两条直线，交于$0$。所以它们的交是$(x, y)^2$，极小形式是$(x) \cap (x, y)^2$。
:::

::: answer chk:pdec-associated
1. $\operatorname{Ass} \mathbb{Z}/8 = \{(2)\}$，因为$4$的类是$(2)$的零化子，而$(8)$是$(2)$-准素的。对于$\mathbb{Z} \oplus \mathbb{Z}/6$，把@prop:pdec-ass-exact的第1部分用于$0 \to \mathbb{Z} \to \mathbb{Z} \oplus \mathbb{Z}/6 \to \mathbb{Z}/6 \to 0$，就得到集合的上界$\{(0), (2), (3)\}$。元素$(1, 0)$、$(0, 3)$和$(0, 2)$分别有这些零化子，所以$\operatorname{Ass} = \{(0), (2), (3)\}$。
2. $1$、$x$和$y^b$的类（$b \ge 1$）构成$k[x, y]/(x^2, xy)$的一组基。设$f = c + c' x + g(y)$，其中$g(0) = 0$。则$xf \equiv cx$和$yf \equiv cy + y g(y)$，所以$(x, y) f \subseteq I$推出$c = 0$和$g = 0$。这些类正是满足$c' \neq 0$的$c' x$。
3. 不对。由@thm:pdec-zero-divisors和@ex:pdec-ass-xy可知，零因子是$(x) \cup (x, y) = (x, y)$中元素的类，以及$1 + x \notin (x, y)$。
:::

::: answer chk:pdec-embedded
1. 对于$(x^2, xy)$，素数$(x)$是孤立的，而$(x, y)$是嵌入的。对于$(xy) = (x) \cap (y)$，$(x)$和$(y)$都是孤立的，因为二者互不包含。
2. 这里$y \notin (x)$，且$y \cdot x^2 \in I$，所以$x^2$属于该分支。反之，若$sa \in I \subseteq (x^2)$且$x \nmid s$，则$x^2 \mid a$，因为$x$是素理想。所以该分支是$(x^2)$，并且确实有$(x^3, x^2 y) = (x^2) \cap (x^3, y)$。
3. $(12) = (4) \cap (3)$的根是$(2)$和$(3)$。它们是极大且互不相同的，所以一个不包含另一个。
:::

::: answer chk:pdec-modules
1. 商分别是$\mathbb{Z}^2/(2\mathbb{Z} \oplus \mathbb{Z}) \cong \mathbb{Z}/2$和$\mathbb{Z}^2/(\mathbb{Z} \oplus 3\mathbb{Z}) \cong \mathbb{Z}/3$。在$\mathbb{Z}/p$中，每个零因子都属于$(p)$，并把模中的每个元素化为零，所以两部分分别是$(2)$-准素的和$(3)$-准素的。二者互不包含，且由@cor:pdec-modules得$\operatorname{Ass}(\mathbb{Z}^2/(2\mathbb{Z} \oplus 3\mathbb{Z})) = \{(2), (3)\}$。
2. $\mathbb{Z}/4$的子模是$0 \subseteq (2) \subseteq \mathbb{Z}/4$，构成一条链，所以任意两个非零子模的交至少是$(2)$，从而$0$不可约。在$\mathbb{Z}/6$中，$0 = (2) \cap (3)$，所以$0$不可约。
3. 在$M/\mathbb{Z}(a, 1)$中，有$(0, 1) \equiv -a (1, 0)$，所以$(1, 0)$的类生成该模，其阶为$2a$。因此$M/\mathbb{Z}(a, 1) \cong \mathbb{Z}/2a$，而该部分是准素的，当且仅当$2a$是素数幂，即当且仅当$a$是$2$的幂。对每个$a$，交都是$0$，因为$n(a, 1) = (na, \bar n)$只在$n = 0$时有$na = 0$。两部分互不包含。所以答案是$a = 2^j$，其中$j \ge 0$。
:::

::: answer chk:pdec-computing
1. 将 $x^2 y$ 与 $u = x^2$ 和 $v = y$ 分开。叶子是 $(x^2 y, y^2, x^2) = (x^2, y^2)$ 和 $(x^2 y, y^2, y) = (y)$，所以 $(x^2 y, y^2) = (y) \cap (x^2, y^2)$。
2. 根分别是$(y)$和$(x, y)$，所以$\operatorname{Ass} = \{(y), (x, y)\}$，而$(x, y)$是嵌入素理想。
3. 对于$I = 0$，左边是$(x^2)$，右边是$(x) \cap (x) = (x)$。证明需要$u$和$v$不含有共同变量，以便$u \mid w$和$v \mid w$得出$uv \mid w$。
:::

## 练习题

::: solution exr:pdec-integers
在$\mathbb{Z}$中，$(12) = (4) \cap (3)$。理想$(4)$是$(2)$-准素的，$(3)$是素理想，二者的根不同，且两个理想互不包含。在$k[x]$中，$x^3 - x^2 = x^2 (x - 1)$。理想$(x^2)$与$(x - 1)$互素，因为$1 = x^2 - (x + 1)(x - 1)$，所以它们的交等于它们的积$(x^3 - x^2)$。由@prop:pdec-maximal-radical可知，理想$(x^2)$是$(x)$-准素的，且$(x - 1)$是素理想。在两个环中，根都是不同的极大理想，因此没有嵌入素理想。
:::

::: solution exr:pdec-ass-z12
$a$的类对应的零化子是$(12 / \gcd(12, a))$。当$a = 0$时，这给出$\mathbb{Z}$；当$a = 1, 5, 7, 11$时，给出$(12)$；当$a = 2, 10$时，给出$(6)$；当$a = 3, 9$时，给出$(4)$；当$a = 4, 8$时，给出$(3)$；当$a = 6$时，给出$(2)$。所出现的素理想是$(2)$和$(3)$。一般地，$a$的类对应的零化子是$(n / \gcd(n, a))$。它是素理想$(p)$当且仅当$n/\gcd(n, a) = p$，这迫使$p \mid n$；而当$p \mid n$时，$n/p$的类符合要求。
:::

::: solution exr:pdec-not-power
$(x^2, y)$的根包含$x$和$y$，也包含$(x^2, y) \subseteq (x, y)$，因此这个根就是极大理想$(x, y)$。所以由@prop:pdec-maximal-radical可知，$(x^2, y)$是准素理想。若$(x^2, y) = \mathfrak{p}^n$且$\mathfrak{p}$是素理想，则$\mathfrak{p} = \operatorname{rad}(\mathfrak{p}^n) = (x, y)$。对$n = 1$这不成立，因为$x \notin (x^2, y)$。对$n \ge 2$也不成立，因为$y \notin (x, y)^2$，其中每一项的次数都至少为$2$。
:::

::: solution exr:pdec-maximal-radical
1. 设$B$恰有一个素理想$\mathfrak{n}$。由@cor:prsp-radical-primes可知，它就是幂零根，也是唯一的极大理想。$\mathfrak{n}$外的元素不属于任何极大理想，因此是单位。
2. $A/\mathfrak{q}$的素理想是$\mathfrak{p}/\mathfrak{q}$中满足$\mathfrak{p} \supseteq \mathfrak{q}$的那些理想。每个这样的$\mathfrak{p}$都包含$\operatorname{rad}(\mathfrak{q}) = \mathfrak{m}$，因此等于$\mathfrak{m}$。由第1部分可知，$A/\mathfrak{q}$中的零因子不是单位，因此是幂零元。在$\mathbb{Z}[x]$中，$\mathbb{Z}[x]/(p, x) \cong \mathbb{F}_p$，所以$(p, x)$是极大理想。它包含$(p^n, x)$，而它的生成元的幂属于$(p^n, x)$，因此它就是根理想。
3. 设$ab \in (x^2)$，且$a \notin (x^2)$。若$x \nmid b$，则$x^2 \mid a$，因为$x$在唯一分解整环$k[x, y]$中是素元。所以$x \mid b$且$b^2 \in (x^2)$。根$(x)$是素理想，且严格包含于$(x, y)$。
:::

::: solution exr:pdec-power-not-primary
1. 关系$z^2 = xy$把每个单项式化为某个$x^a y^b$或$x^a y^b z$，因此这些类张成$A$。$(xy - z^2) G$的非零倍式在$z$中的次数至少为$2$，所以$z$中次数不超过$1$的非零组合都不属于$(xy - z^2)$。该关系是齐次的，因此$A$按次数分次，次数为$1$的部分以$x, y, z$为基。理想$\mathfrak{p}^2 = (x^2, xz, z^2)$由次数为$2$的元素生成，因此它包含在次数至少为$2$的各部分中，所以$x \notin \mathfrak{p}^2$。
2. $A/\mathfrak{p} = k[x, y, z]/(x, z, xy - z^2) = k[x, y, z]/(x, z) \cong k[y]$，和 $A/(x) = k[x, y, z]/(x, z^2) \cong k[y, z]/(z^2)$。
3. 如证明中所说，若元素$f + zg$满足$f \neq 0$，则它不是零因子。所以每个零因子都属于$(z)$，且是幂零元，因为$z^2 = 0$。因此$(x)$是准素理想，它的根是$(z)$的原像$(x, z) = \mathfrak{p}$。
:::

::: solution exr:pdec-staircase
1. 一个单项式属于$(x^2, y) \cap (x, y^3)$当且仅当每个生成元都整除它，也就是它们的最小公倍数整除它。各对生成元的最小公倍数分别是$x^2$、$x^2 y^3$、$xy$和$y^3$，因此交集是$(x^2, xy, y^3) = I$。接下来，设$J$是使$A/J$的理想构成链的理想。若$J = J_1 \cap J_2$，则$J_1 / J$和$J_2 / J$可比较，因此$J$是$J_1$和$J_2$中较小的一个。现在$A/(x^2, y) \cong k[x]/(x^2)$和$A/(x, y^3) \cong k[y]/(y^3)$，由@exr:nart-chain可知它们的理想构成链。
2. 令$K = (x + y^2, y^3)$。则$A/K \cong k[y]/(y^3)$，其中$x \mapsto -y^2$，因此由第1部分可知$K$不可约。模$K$，有$x^2 \equiv y^4 \equiv 0$和$xy \equiv -y^3 \equiv 0$，所以$I \subseteq J \cap K$，且$J = (x^2, y)$。要证明相等，比较它们在$k$上的维数。给出精确序列$0 \to A/(J \cap K) \to A/J \oplus A/K \to A/(J + K) \to 0$，其中$J + K = (x, y)$，便可得到$\dim_k A/(J \cap K) = 2 + 3 - 1 = 4$。而$A/I$以$1, x, y, y^2$为基。因此$I = J \cap K$。
3. 理想$I$是$(x, y)$-准素的，因此它的最小准素分解只有一个部分，即$I$本身，而且这个分解唯一。不可约分解不唯一：$x \in (x, y^3)$，而$x \notin K$，因为$x \mapsto -y^2 \neq 0$在$A/K$中。不变的是每个不可约部分的根$(x, y)$。当没有多余部分时，部分个数也不变，这里是两个。诺特在一般情形下证明了这一点，这里不证明。
:::

::: solution exr:pdec-ass-axes
在$k[x, y]$中，$(xy) = (x) \cap (y)$，因为$x$和$y$是唯一分解整环中两个不同的素元。这是一个最小准素分解，因此由@prop:pdec-ass-decomposition可知$\operatorname{Ass} = \{(x), (y)\}$。$y$的类的零化子是$((xy) : y) = (x)$，$x$的类的零化子是$(y)$。由@thm:pdec-zero-divisors可知，$k[x, y]/(xy)$的零因子是满足$x \mid f$或$y \mid f$的$f$的类，其中$0$也属于这些类。对于$(x^2, xy)$，由@eq:pdec-opening得到$\operatorname{Ass} = \{(x), (x, y)\}$，依据@ex:pdec-colon-xy，其见证是$y$的类和$x$的类。零因子是$(x) \cup (x, y) = (x, y)$中的那些元素对应的类，即满足$f(0, 0) = 0$的$f$的类。
:::

::: solution exr:pdec-symbolic-square
$y$在$A/\mathfrak{p} \cong k[y]$中的类不是$0$，所以$y \notin \mathfrak{p}$，且$yx = z^2 \in \mathfrak{p}^2$。因此$x \in \mathfrak{p}^{(2)}$。由@exr:pdec-power-not-primary的第1部分可知，$x \notin \mathfrak{p}^2$。由@prop:pdec-power-not-primary的第3部分可知，$(x)$是$\mathfrak{p}$-准素的，并且包含$\mathfrak{p}^2$，所以由@prop:pdec-symbolic得$\mathfrak{p}^{(2)} \subseteq (x)$。结合$x \in \mathfrak{p}^{(2)}$，可得$\mathfrak{p}^{(2)} = (x)$。最后，在$A/(x) \cong k[y, z]/(z^2)$中有$z \neq 0$，因此$z \notin \mathfrak{p}^{(2)}$。
:::

::: solution exr:pdec-variables
一个素理想包含$\mathfrak{p}^m$当且仅当它包含$\mathfrak{p}$，所以$\operatorname{rad}(\mathfrak{p}^m) = \mathfrak{p}$。令$B = k[x_{r + 1}, \dots, x_n]$。理想$\mathfrak{p}^m$在$B$上由$x_1, \dots, x_r$中次数至少为$m$的单项式张成。因此$A/\mathfrak{p}^m$是自由$B$-模，以$x_1, \dots, x_r$中次数小于$m$的单项式为基。将$f = f_0 + f_1$写成$f_0 \in B$与$f_1 \in \mathfrak{p}$之和，所以$f_1^m \in \mathfrak{p}^m$。设$f \notin \mathfrak{p}$，$fg \in \mathfrak{p}^m$。则$f_0 \neq 0$，$f_0^m g \equiv (-f_1)^m g \equiv 0$。在整环$B$上的自由模中，乘以$f_0^m \neq 0$是单射，所以$g \in \mathfrak{p}^m$。因此$\mathfrak{p}^m$是$\mathfrak{p}$-准素的，而由@prop:pdec-symbolic可知$\mathfrak{p}^{(m)} = \mathfrak{p}^m$。
:::

::: solution exr:pdec-first-uniqueness
1. $ax \in I$当且仅当对每个$i$都有$ax \in \mathfrak{q}_i$。若$a^n \in J$且$a^m \in K$，则$a^{n + m} \in J \cap K$；另一方向的包含成立，因为$J \cap K$既属于$J$又属于$K$。归纳可得有限个交集的情形。
2. 设$\mathfrak{p} \supseteq J_1 \cap \dots \cap J_t$，并假设对每个$i$都有$a_i \in J_i \setminus \mathfrak{p}$。那么$a_1 \cdots a_t$属于每一个$J_i$，因此属于$\mathfrak{p}$，于是$\mathfrak{p}$不是素理想。在定理中，这适用于$\mathfrak{p} = \operatorname{rad}(I : x) = \bigcap_{i \in T} \mathfrak{p}_i$。
3. $(x) \subseteq (x, y)$，所以$(x) \cap (x, y) = (x)$。由于$(x)$是素理想，$((x) : a)$当$a \notin (x)$时等于$(x)$，当$a \in (x)$时等于$A$。因此这些根是$(x)$和$A$，永远不会是$(x, y)$。条件1成立，而条件2不成立：部分$(x, y)$包含其余部分的交$(x)$。
:::

::: solution exr:pdec-zero-divisors
1. 设$M \neq 0$。满足$x \neq 0$的$\operatorname{Ann}(x)$组成的集合非空，并且有极大元，因为$A$是诺特环。由@prop:pdec-ass-nonempty可知这些极大元是素理想，所以$\operatorname{Ass} M \neq \emptyset$。若$ax = 0$且$x \neq 0$，则$a \in \operatorname{Ann}(x)$，它属于某个极大理想$\operatorname{Ann}(x')$，而这是相伴素理想。另一方向的包含成立，因为$\operatorname{Ann}(x)$中的每个元素都零化$x$。
2. 理想$(x_1^2, x_2^2, \dots)$由某个指数至少为$2$的单项式张成。因此无平方因子的单项式构成$A$的一组基。每个$x_i$都是幂零元，所以每个素理想都包含$\mathfrak{m}$；又因为$A/\mathfrak{m} \cong k$，$\mathfrak{m}$是极大理想。现在设$f \neq 0$只涉及$x_1, \dots, x_{N - 1}$。把它们各自的无平方因子单项式乘以$x_N$，得到互不相同的无平方因子单项式，所以$x_N f \neq 0$，且$\operatorname{Ann}(f) \neq \mathfrak{m}$。另外，$\operatorname{Ann}(0) = A$。
3. 唯一的素理想是$\mathfrak{m}$，它不是零化子，因此虽然$A \neq 0$，却有$\operatorname{Ass}_A A = \emptyset$。而$x_1 \neq 0$是零因子，因为$x_1 \cdot x_1 = 0$，但它不属于任何相伴素理想。这个环不是诺特环，因此第1部分不适用。
:::

::: solution exr:pdec-second-uniqueness
1. 我们对素理想的个数$t$作归纳；$t = 1$成立。设$J \subseteq \mathfrak{p}_1 \cup \dots \cup \mathfrak{p}_t$，其中$t \ge 2$，并假设$J$不在任何$\mathfrak{p}_i$中。由归纳假设，$J$不在其中$t - 1$个素理想的并中。于是对每个$i$，存在一个$a_i \in J$，它不属于任何满足$j \neq i$的$\mathfrak{p}_j$，从而$a_i \in \mathfrak{p}_i$。令$a = \sum_i \prod_{l \neq i} a_l \in J$。对每个$j$，凡$i \neq j$的项都含有$a_j$，因此属于$\mathfrak{p}_j$。而$i = j$的项不然，因为$\mathfrak{p}_j$是素元。所以$a$不在任何$\mathfrak{p}_j$中，矛盾。
2. 元素$1$不属于任何素理想；若$s, t \notin \mathfrak{p}_i$，则$st \notin \mathfrak{p}_i$。因此$S$是乘性集。接着，$\mathfrak{p}_j \cap S = \emptyset$是指$\mathfrak{p}_j \subseteq \bigcup_{\mathfrak{p}_i \in \Sigma} \mathfrak{p}_i$。由第1部分，这成立当且仅当存在某个$\mathfrak{p}_i \in \Sigma$，使$\mathfrak{p}_j \subseteq \mathfrak{p}_i$成立，即当且仅当$\mathfrak{p}_j \in \Sigma$。
3. 对$\mathfrak{p}_j \notin \Sigma$，选取$s_j \in \mathfrak{p}_j \cap S$和$n_j$，使$s_j^{n_j} \in \mathfrak{q}_j$。令$a \in \bigcap_{\mathfrak{p}_i \in \Sigma} \mathfrak{q}_i$，并令$s = \prod_{\mathfrak{p}_j \notin \Sigma} s_j^{n_j} \in S$。则$sa$属于每个$\mathfrak{q}_j$，从而属于$I$。反之，设$sa \in I$满足$s \in S$，并取$\mathfrak{p}_i \in \Sigma$。则$sa \in \mathfrak{q}_i$，且$s$的任何次幂都不在$\mathfrak{q}_i$中，故$a \in \mathfrak{q}_i$。对于孤立素理想$\mathfrak{p}_i$，集合$\{\mathfrak{p}_i\}$是孤立的，而它正是@thm:pdec-second-uniqueness。对于$(x^2, xy)$，孤立集合是$\emptyset$、$\{(x)\}$和$\{(x), (x, y)\}$，它们的交集分别是$A$、$(x)$和$I$。
:::

::: solution exr:pdec-monomial
1. 在@prop:pdec-monomial的证明中，每个变量在$uv$中的指数，等于它在$u$中的指数或它在$v$中的指数，因此由$u \mid w$和$v \mid w$可得$uv \mid w$。对于$I = 0$和$u = v = x$，左端$(x^2)$与$(x) \cap (x) = (x)$不同。
2. 将$xy$按$u = x$、$v = y$分解成$(x, yz)$和$(y, xz)$。接着分解$yz$和$xz$：得到$(x, yz) = (x, y) \cap (x, z)$和$(y, xz) = (x, y) \cap (y, z)$。验证时，$(x, y) \cap (x, z)$由最小公倍数$x, xz, xy, yz$生成，因此它等于$(x, yz)$。于是$(x, yz) \cap (y, z)$由$xy$、$xz$、$yz$和$yz$生成，这就得到@eq:pdec-three-lines。
3. 这三个素理想互不相同。又$(x, z) \cap (y, z) = (xy, z)$不在$(x, y)$中，因为$z \notin (x, y)$；由对称性，另外两部分也一样。因此该分解是极小的。每个素理想都缺少一个其余素理想所含的变量，因此没有素理想包含另一个，三者都是孤立的。
:::

::: solution exr:pdec-monomial-witness
1. @alg:pdec-monomial给出了由单项式理想构成的最小分解$I = \mathfrak{q}_1 \cap \dots \cap \mathfrak{q}_r$，其根理想$\mathfrak{p}_i$由变量生成，由@lem:pdec-monomial-pieces得到。在@prop:pdec-ass-decomposition的证明中，$\bigcap_{j \neq i} \mathfrak{q}_j$是不在$\mathfrak{q}_i$内的一个单项式理想。因此，可以将该证明中称为$x_i$的元素取为它的一个位于$\mathfrak{q}_i$外的单项式$w$。设$N$为该证明中称为$n$的指数。则$\mathfrak{p}_i^{N - 1} w$是不在$I$内的一个单项式理想，因此可以将该证明中的元素$y$取为一个单项式。该证明给出$(I : y) = \mathfrak{p}_i$，且每一个相伴素理想都是某个$\mathfrak{p}_i$。
2. 由@eq:pdec-monomial-colon知，$(I : m)$只依赖于每个生成元$g$的指数$\max(g_i - m_i, 0)$。由于$g_i \le L_i$，当我们把$m_i \ge L_i$换成$L_i$时，这些指数不变。因此$(I : m) = (I : m')$，且$m'$整除$L$。
3. 由第1和第2部分，每个相伴素理想都是某个$(I : m)$，其中$m \mid L$。反之，素理想$(I : m)$是$m$的陪集类的零化子，因此它是相伴的。整除$L$的单项式只有有限个。
:::

::: solution exr:pdec-lasker
1. 由希尔伯特基定理，$k[x_1, \dots, x_n]$和$\mathbb{Z}[x_1, \dots, x_n]$是诺特环，因为$k$和$\mathbb{Z}$是诺特环。因此 A4、@thm:noeth-lasker-noether适用，再由@prop:pdec-minimal-exists可知该分解是极小的。
2. 假设较早的条件成立，并令$ab \in \mathfrak{q}$满足$a \notin \mathfrak{q}$。取$J = (a)$和$K = (b)$。则$b \in \operatorname{rad}(\mathfrak{q})$。反之，设$JK \subseteq \mathfrak{q}$和$a \in J \setminus \mathfrak{q}$。对$b \in K$，有$ab \in \mathfrak{q}$，故对某个$b^n \in \mathfrak{q}$有$K \subseteq \operatorname{rad}(\mathfrak{q})$。
3. 令$f = 2g$。则$f \in (4, x)$当且仅当$4 \mid f(0)$，即$2 \mid g(0)$，即$g \in (2, x)$。因此$(2) \cap (4, x) = 2 (2, x) = (4, 2x)$。理想$(2)$是素理想，因为$\mathbb{Z}[x]/(2) \cong \mathbb{F}_2[x]$。由@exr:pdec-maximal-radical的第2部分，$(4, x)$是$(2, x)$-准素的。两部分互不包含，因为$2 \notin (4, x)$且$x \notin (2)$。素理想$(2, x)$包含$(2)$，因此它是嵌入的。
:::

::: solution exr:pdec-macaulay
1. @eq:pdec-opening的根理想$(x) \subsetneq (x, y)$使$(x, y)$成为嵌入素理想。
2. 环$k[x_1, \dots, x_n]$是唯一分解整环，因此每个$f_i$生成一个素理想。令$ab \in (f_i^{e_i})$满足$a \notin (f_i^{e_i})$。若$f_i \nmid b$，则$f_i^{e_i} \mid a$，这不成立。故$f_i \mid b$，$b^{e_i} \in (f_i^{e_i})$，且$(f_i^{e_i})$是$(f_i)$-准素的。由唯一分解，一个多项式属于每个$(f_i^{e_i})$当且仅当它被$f$整除。各$f_j^{e_j}$（$j \neq i$）的乘积属于其他部分，但不在$(f_i^{e_i})$中，因此该分解是极小的。若$(f_i) \subseteq (f_j)$，则$f_j \mid f_i$，故$i = j$，没有素理想是嵌入的。
3. 令$g = xh \in (y, z)$。取$y = z = 0$得$x h(x, 0, 0) = 0$，因此$h \in (y, z)$，所以$(x) \cap (y, z) = x (y, z) = (xy, xz)$。素理想$(x)$和$(y, z)$不可比较，因此都不是嵌入的。但由链$0 \subsetneq (y) \subsetneq (y, z)$，$A/(x) \cong k[y, z]$的维数至少为$2$。而$A/(y, z) \cong k[x]$的维数是$1$，因为它的非零素理想都是极大理想。所以各分支具有不同的维数：平面$x = 0$和$x$轴。
:::

::: solution exr:pdec-compute
极小生成元是$x^3, x^2 y, x y^2 z, z^2$。将$x^2 y$分解为$(x^2, xy^2 z, z^2)$和叶$(x^3, y, z^2)$。将$x y^2 z$中的第一项分解为叶$(x, z^2)$和$(x^2, y^2 z, z^2)$。将$y^2 z$分解为叶$(x^2, y^2, z^2)$和$(x^2, z)$。没有叶包含另一个叶。含变量$x, z$的叶相交于$(x, z^2) \cap (x^2, z) = (x^2, xz, z^2) = (x, z)^2$。含变量$x, y, z$的叶相交于$(x^3, y, z^2) \cap (x^2, y^2, z^2) = (x^3, x^2 y, y^2, z^2)$。因此$I = (x, z)^2 \cap (x^3, x^2 y, y^2, z^2)$，且$\operatorname{Ass}(A/I) = \{(x, z), (x, y, z)\}$，其中$(x, y, z) \supseteq (x, z)$为嵌入素理想。对于$m = x^2 z \notin I$，由@eq:pdec-monomial-colon得$(I : m) = (x, y, y^2, z) = (x, y, z)$。
:::

::: solution exr:pdec-lean
程序库将该命题证明为`Ideal.isPrime_radical`。

```lean
import Mathlib

example (R : Type*) [CommRing R] {I : Ideal R} (hI : I.IsPrimary) :
    I.radical.IsPrime := by
  exact Ideal.isPrime_radical hI
```
:::
