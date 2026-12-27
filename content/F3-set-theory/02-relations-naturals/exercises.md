---
title: 练习
---

::: exercise exr:zrel-pairs-small {level=1}
设$0 = \emptyset$，$1 = \{0\}$，$2 = \{0, 1\}$。把每一对写成用花括号表示的集合，用$0$、$1$、$2$表示各元素，并给出元素个数。

1. $(0, 0)$，$(0, 1)$和$(1, 0)$。
2. $(1, 2)$ 和 $(2, 1)$。
3. $(\{0\}, 0)$. 它是否等于第1部分或第2部分中的某一对？
:::

::: exercise exr:zrel-three-four {level=1}
写出自然数$3$和$4$，仅使用$\emptyset$和括号。然后计算$\bigcup 4$、$3 \cap 4$和$4 \setminus 3$，并说明$3 \in 4$、$3 \subseteq 4$和$4 \subseteq 3$。
:::

::: exercise exr:zrel-which-transitive {level=1}
哪些集合是传递的（@def:zrel-transitive）？对每个不传递的集合，给出它的一个元素，使这个元素的某个元素不属于该集合。

1. $\{\{\emptyset\}\}$.
2. $\{\emptyset, \{\emptyset\}, \{\{\emptyset\}\}\}$.
3. $\{\emptyset, \{\{\emptyset\}\}\}$.
4. $\{0, 2\}$，使用冯·诺依曼自然数。
5. $\mathcal{P}(2)$.
:::

::: exercise exr:zrel-small-relation {level=1}
设$A = \{0, 1, 2\}$，$R = \{(0, 1), (1, 2), (2, 2)\}$。计算$\operatorname{dom} R$，$\operatorname{ran} R$，$R^{-1}$，$R \circ R$，$R[\{0, 1\}]$，$R \restriction \{0\}$。$R$是从$A$到$A$的函数吗？$R^{-1}$呢？
:::

::: exercise exr:zrel-pair-coordinates {level=2}
用坐标给出@thm:zrel-pair的另一种证明。设$p = (a, b)$，证明下列事实。

1. $\bigcap p = \{a\}$，所以$a$是$\bigcap p$的唯一元素。
2. 如果$\bigcup p$有一个元素，那么$b = a$。如果$\bigcup p$有两个元素，那么$b$是$\bigcup p$中不在$\bigcap p$中的那个元素。

然后解释：当$(a, b) = (c, d)$时，为什么第1部分和第2部分给出$a = c$和$b = d$。
:::

::: exercise exr:zrel-other-pair {level=2}
设 $\langle a, b \rangle = \{a, \{a, b\}\}$。利用基础公理证明 $\langle a, b \rangle = \langle c, d \rangle$蕴含 $a = c$ 和 $b = d$。（提示：若 $a \ne c$，则 $a = \{c, d\}$ 且 $c = \{a, b\}$。使用 @thm:zfc-no-self-member。）
:::

::: exercise exr:zrel-union-pair {level=2}
设 $p = (a, b)$。

1. 计算 $\bigcup p$、$\bigcup \bigcup p$ 和 $\bigcap \bigcap p$。
2. 证明 $a = \bigcup \bigcap p$。以相同风格，找出 $b$ 的公式，包含 $\bigcup$、$\bigcap$ 和 $\setminus$，当 $a \ne b$ 成立时。
3. 设$R$为一个关系。证明$\operatorname{dom} R \cup \operatorname{ran} R = \bigcup \bigcup R$。
:::

::: exercise exr:zrel-transitive-union {level=2}
证明集合 $x$ 上这三个条件等价：$x$ 是传递的；$\bigcup x \subseteq x$；$x \subseteq \mathcal{P}(x)$。然后证明如果 $x$ 是传递的，则 $S(x)$ 和 $\mathcal{P}(x)$ 也是传递的。利用这一点，通过归纳法证明每个自然数都是传递的。
:::

::: exercise exr:zrel-no-self-member-nat {level=2}
不要使用基础公理来完成这个练习。对$n$进行归纳，证明$n \notin n$对每个$n \in \omega$成立。（提示：如果$S(n) \in S(n)$，则$S(n) \in n$或$S(n) = n$。利用$n$是传递的，这一点在证明@prop:zrel-nat-transitive时无需基础公理即可得出。）
:::

::: exercise exr:zrel-codes {level=2 compute=true}
使用@sec:zfc-hereditarily-finite、@alg:zrel-nat和@alg:zrel-pair中的阿克曼码。

1. 计算自然数$0$到$4$的阿克曼码，并求$5$的阿克曼码的十进制位数。
2. 计算数对$(0, 0)$，$(0, 1)$，$(1, 0)$，$(1, 1)$，$(0, 2)$的阿克曼码。
3. 证明$(2, 3)$的阿克曼码是$2^8 + 2^{2056}$，并求它的十进制位数。
:::

::: exercise exr:zrel-recursion-proof {level=3}
按@sec:zrel-recursion的三个步骤，写出@thm:zrel-recursion的另一种证明。称函数$h$为近似，如果它的定义域是某个$k \in \omega$的$S(k)$，其中$h(0) = a$，并且对每个$j \in k$，都有$h(S(j)) = g(h(j))$。

1. 对$k$作归纳，证明对每个$k$，恰有一个定义域为$S(k)$的近似。
2. 证明两个近似在它们定义域的交集上一致。
3. 设$H$为近似值的集合。证明$H$是一个集合，$f = \bigcup H$是从$\omega$到$X$的函数，它满足两条规则，并且是唯一满足这些条件的函数。
:::

::: exercise exr:zrel-subset-member {level=3}
证明对于$m, n \in \omega$，$m \subsetneq n$蕴含$m \in n$。（提示：$\omega$上的顺序是全序（@prop:nq-nat-order）。使用@prop:zrel-order-membership。）
:::

::: exercise exr:zrel-transitive-subsets {level=3}
1. 证明每个自然数的每个元素都是自然数。
2. 设$X \subseteq \omega$为一个传递集。证明$X = \omega$或$X \in \omega$。（提示：若$X \ne \omega$，令$n$为$\omega \setminus X$的最小元素，并证明$X = n$。）
3. 推导出自然数恰好是具有$x \subseteq \omega$和$x \ne \omega$的传递集。
:::

::: exercise exr:zrel-finite-sequences {level=3}
一个有限的自然数序列是一个函数 $f \colon n \to \omega$ 对于某个 $n \in \omega$。设 $\omega^{<\omega}$ 为所有有限自然数序列的集合。

1. 用分离法从$\mathcal{P}(\omega \times \omega)$中证明$\omega^{<\omega}$是一个集合。
2. 给出一个使用替换和并集从集合$\omega^n$出发的第二证明。
3. 写出有限序列$f$，以$f \subseteq 2 \times 2$作为有序对的集合。共有多少个？
:::

::: exercise exr:zrel-kuratowski-order {level=4 source=kuratowski1921}
Kuratowski 1921 年的论文 [@kuratowski1921] 用一个$M$的子集族$\mathcal{M}$来描述集合$M$上的一个序。他的条件包括：（a）$\mathcal{M}$中任意两个元素都可用$\subseteq$比较；（b）对不同的$x, y \in M$，$\mathcal{M}$中总有某个元素包含其中一个而不包含另一个。随后他规定：当$\mathcal{M}$中某个元素包含$y$而不包含$x$时，记作$x < y$。

1. 设$\mathcal{M}$满足（a）和（b）。证明$<$是$M$上的严格全序：它具有无自反性、传递性，且任意两个不同元素均可比较。
2. 设$<$是有限集$M$上的一个严格全序，设$\mathcal{M}$为$x \in M$的末段族$\{y \in M : x \le y\}$。证明$\mathcal{M}$满足（a）和（b），并恢复出顺序$<$。
3. 后来在论文中，Kuratowski 先把有序对的首元素取作$a$，再把它定义为集族$\{\{a, b\}, \{a\}\}$。证明它正是 Kuratowski 对$(a, b)$，且它是序$a < b$下初始段$\{y : y \le x\}$构成的族。
:::

::: exercise exr:zrel-dedekind-chains {level=4 source=dedekind1888}
戴德金 [@dedekind1888] 使用映射$\varphi \colon S \to S$。若$\varphi[K] \subseteq K$，则部分$K \subseteq S$是一个链；部分$A$的链$A_0$，是包含$A$的所有链的交集。若存在单射映射$\varphi \colon N \to N$和元素$e \in N \setminus \varphi[N]$，使得$N$是$\{e\}$的链，则称集合$N$为*戴德金系统*。戴德金的术语是 *einfach unendlich*。

1. 证明$\omega$是一个戴德金系统，带有映射$s$和$e = 0$。将$\{0\}$的链与@def:zrel-omega进行比较。
2. 若存在单射映射$\varphi \colon S \to S$且$\varphi[S] \ne S$，则称$S$为戴德金无限的。证明：$S$是戴德金无限的，当且仅当$S$有一个子集是戴德金系统。
3. 为了证明存在无限集，戴德金使用了他所能思考的一切事物的全体。为什么 ZF 不能使用这一论证？哪个公理取代了它？
:::
