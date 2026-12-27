---
title: 哈塞不变量
---

在$\mathbb{Q}_2$上，秩和判别式不能决定一个形式的类。形式$\langle 1, 1, 1 \rangle$和$\langle 1, -1, -1 \rangle$的秩都是$3$，判别式都是$1$。第二个是各向同性的，第一个不是。我们还需要一个不变量，希尔伯特符号给出了它。

从现在开始，$K$是一个特征不为$2$的局部域。

::: theorem thm:lqfm-hasse-invariant (符号的乘积) {lean="none: the proof needs the chain lemma, which this library has not stated yet"}
设$\langle a_1, \dots, a_n \rangle$和$\langle b_1, \dots, b_n \rangle$是特征不为$2$的局部域$K$上的等价形式。则
$$ \prod_{i < j}(a_i, a_j) = \prod_{i < j}(b_i, b_j) . $$ {#eq:lqfm-hasse}
:::

::: definition def:lqfm-hasse (哈斯不变量)
设$Q \cong \langle a_1, \dots, a_n \rangle$是特征不为$2$的局部域$K$上的非退化二次型。$Q$的**哈塞不变量**是符号
$$ \varepsilon(Q) = \prod_{i < j}(a_i, a_j) . $$ {#eq:lqfm-epsilon}
对于$n = 1$而言，乘积是空的，且$\varepsilon(Q) = 1$。
:::

::: proof of=thm:lqfm-hasse-invariant
由@lem:lqfm-chain，只需比较链中相差一步的两个形式。交换两个项时，@eq:lqfm-hasse中的乘积不变，因为符号是对称的。所以可以把发生变化的项放在前几个位置。

若一个项只相差一个平方因子，则所有符号都不变。现在设$\langle a_1, a_2 \rangle \cong \langle b_1, b_2 \rangle$，且其他项在两种形式中都是$c_3, \dots, c_n$。取$c = c_3 \cdots c_n$。由@thm:lqfm-symbol，
$$ \prod_{i < j}(a_i, a_j) = (a_1, a_2) \cdot (a_1a_2, c) \cdot \prod_{3 \leq i < j}(c_i, c_j) , $$
另一种形式也一样。两个乘积的最后一个因子相同。中间的因子也相同，因为$a_1a_2$和$b_1b_2$都是秩为$2$的形式的判别式。第一个因子是$1$当且仅当$\langle a_1, a_2 \rangle$表示$1$。这只依赖于形式的类。所以$(a_1, a_2) = (b_1, b_2)$。
:::

::: lean def:lqfm-hasse
:::

中间的因子需要双乘法规则。对@pit:lqfm-any-field在$\mathbb{Q}$上的符号，该证明在那里不成立。

::: example ex:lqfm-hasse-values (某些哈塞不变量)
1. $\varepsilon(H) = (1, -1) = 1$，这对每个$K$都成立。
2. 对$\langle 1, 1, 1 \rangle$，所有符号都是$1$。对$\langle 1, -1, -1 \rangle$，唯一可能取$-1$的符号是$(-1, -1)$。在$\mathbb{Q}_2$上它是$-1$。所以本节开头的两个形式有不同的不变量。
3. 在$p$为奇数的$\mathbb{Q}_p$上，每个单位形式都有$\varepsilon = 1$，因为两个单位的符号是$1$。
4. 看@fig:lqfm-chain在$\mathbb{Q}_2$上的链式结构。第一种形式有$\varepsilon = 1$。对于$\langle 2, 3, 6 \rangle$，符号是$(2, 3) = -1$、$(2, 6) = -1$和$(3, 6) = 1$，其乘积为$1$。对于$\langle 5, 30, 6 \rangle$，符号是$(5, 30) = -1$、$(5, 6) = -1$和$(30, 6) = 1$。各个符号单独发生变化，而乘积不变。
:::

## 计算规则

正交和的不变量不是各不变量之积。需要从判别式来修正。

::: proposition prop:lqfm-hasse-rules (和与倍数) {lean="none: the proof needs the invariance of the Hasse invariant, which this library has not stated yet"}
设$Q$和$Q'$是定义在$K$上的非退化形式，设$Q$的秩为$n$，且$c \in K^\times$。则
$$ \varepsilon(Q \perp Q') = \varepsilon(Q)\,\varepsilon(Q')\,\bigl( d(Q), d(Q') \bigr) , $$ {#eq:lqfm-hasse-sum}
$$ d(cQ) = c^n d(Q) , \qquad \varepsilon(cQ) = \varepsilon(Q) \cdot (c, -1)^{\frac{n(n - 1)}2} \cdot \bigl( c, d(Q) \bigr)^{n - 1} . $$ {#eq:lqfm-hasse-scale}
:::

::: proof
设$Q = \langle a_1, \dots, a_n \rangle$和$Q' = \langle b_1, \dots, b_m \rangle$。$Q \perp Q'$的各对项，由$Q$中的各配对、$Q'$中的各配对以及混合对组成。混合符号$(a_i, b_j)$的乘积为$(a_1 \cdots a_n, b_1 \cdots b_m)$。这是第一条规则。

对于$cQ = \langle ca_1, \dots, ca_n \rangle$我们有$(ca_i, ca_j) = (c, c)(c, a_ia_j)(a_i, a_j)$，其中包含$(c, c) = (c, -1)$。共有$\frac{n(n - 1)}2$对。在所有$a_ia_j$的乘积中，每个$a_i$出现$n - 1$次。
:::

::: example ex:lqfm-remove-one (分离一个变量)
设 $Q \cong \langle a \rangle \perp Q'$。则 $d(Q') = a\,d(Q)$，且由第一条规则
$$ \varepsilon(Q') = \varepsilon(Q) \cdot \bigl( a, a\,d(Q) \bigr) . $$ {#eq:lqfm-remove-one}
$Q'$的不变量仅取决于$a$和$Q$的不变量。同样，我们可以去掉一个$H$的副本。由$Q \cong H \perp Q'$可得$d(Q') = -d(Q)$和$\varepsilon(Q') = \varepsilon(Q) \cdot \bigl( -1, -d(Q) \bigr)$。
:::

::: example ex:lqfm-multiple (一个形式及其倍数)
形式$Q = \langle 1, 1, 3 \rangle$在$\mathbb{Q}_2$上有$d = 3$和$\varepsilon = 1$。对于$3Q \cong \langle 3, 3, 1 \rangle$，该规则给出$d(3Q) = 3^3 \cdot 3 = 1$和$\varepsilon(3Q) = 1 \cdot (3, -1)^3 \cdot (3, 3)^2 = -1$。这与直接算出的值$(3, 3) = (3, -1) = -1$一致。所以$3Q$不等价于$Q$。它也不等价于$\langle 1, 1, 1 \rangle$，因为这种形式具有$d = 1$和$\varepsilon = 1$。
:::

::: pitfall pit:lqfm-conventions (两种约定)
有些书籍对所有$i \leq j$取积，符号为$(a_i, a_i)$。我们记$\tilde\varepsilon(Q)$为它。两个不变量相差因子$(-1, d(Q))$。我们遵循塞雷的做法，采用$i < j$[@serre1973，第四章]。在使用书籍中的公式之前，请查看$\langle -1 \rangle$关于$\mathbb{Q}_2$的内容。当使用$i < j$时，其不变量是$1$；当使用$i \leq j$时，其不变量是$-1$。@exr:lqfm-other-convention采用另一种约定来表述本章的结果。
:::

::: check chk:lqfm-hasse
1. 计算$\langle 1, 3, 5, 7 \rangle$在$\mathbb{Q}_2$、$\mathbb{Q}_3$和$\mathbb{Q}_5$上的$d$和$\varepsilon$。
2. 求$m = 1, 2, 3, 4$在$\mathbb{Q}_2$上的$\varepsilon(H^m)$。
3. 设$n$为奇数。证明在$K^\times/K^{\times 2}$中恰好有一个类$c$满足$d(cQ) = 1$。
:::
