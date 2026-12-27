---
title: 答案与解法
---

## 自我检测

::: answer chk:zrel-pairs
1. $(1, 1) = \{\{1\}\} = \{\{\{\emptyset\}\}\}$，和 $(0, \{1\}) = \{\{0\}, \{0, \{1\}\}\} = \{\{\emptyset\}, \{\emptyset, \{\{\emptyset\}\}\}\}$。
2. 如果$a = b$，则两个集合都是$\{\{a\}\}$。反之，设$\{\{b\}, \{a, b\}\} = \{\{a\}, \{a, b\}\}$。那么$\{b\}$是$\{a\}$或$\{a, b\}$。在第一种情况下$b = a$。在第二种情况下$a \in \{b\}$，所以$a = b$。
3. 不对。对于一对$p = (a, b)$，集合$\bigcap p = \{a\}$非空。这里$\bigcap \{\{0\}, \{1\}\} = \{0\} \cap \{1\} = \emptyset$。
:::

::: answer chk:zrel-relations
1. $\{0, 1\} \times \{1\} = \{(0, 1), (1, 1)\} = \{\{\{0\}, \{0, 1\}\}, \{\{1\}\}\}$.
2. $R = \{\{\{0\}, \{0, 1\}\}, \{\{1\}\}\}$，所以$\bigcup R = \{\{0\}, \{0, 1\}, \{1\}\}$和$\bigcup \bigcup R = \{0, 1\}$。也$\operatorname{dom} R = \{0, 1\}$和$R^{-1} = \{(1, 0), (1, 1)\}$。
3. 在$\operatorname{dom} R \times \operatorname{ran} R$中。这个集合由@prop:zrel-product-set存在，因为$\operatorname{dom} R$和$\operatorname{ran} R$是从$\bigcup \bigcup R$中用分离法切出来的。
:::

::: answer chk:zrel-functions
1. 第一个集合不是函数，因为$0$有两个值$1$和$0$。第二个集合是从$\{0, 1\}$到任何包含$1$的集合的函数。它是取值为$1$的常值函数。
2. 有$3^2 = 9$个函数。其中两个是$\{(0, 0), (1, 0)\}$和$\{(0, 2), (1, 1)\}$。
3. 积是满足$f(0) = 0$和$f(1) \in \{0, 1\}$的、在$\{0, 1\}$上的函数$f$组成的集合。它就是$\{\{(0, 0), (1, 0)\}, \{(0, 0), (1, 1)\}\}$。
:::

::: answer chk:zrel-von-neumann
1. $3 = \{\emptyset, \{\emptyset\}, \{\emptyset, \{\emptyset\}\}\}$。三个元素互不相同，因为它们分别有$0$、$1$和$2$个元素。
2. 它是传递的。元素$\{\emptyset\}$包含元素$\emptyset$，并且$\{\{\emptyset\}\}$包含元素$\{\emptyset\}$，而这两者都在该集合中。它不是自然数。它的元素$\{\{\emptyset\}\} = \{1\}$不是$0$，而且它不包含$0$。由@chk:zrel-recursion的第一个问题可知，$\{1\}$不是自然数。但每个自然数的元素都是自然数（@exr:zrel-transitive-subsets）。
3. $\bigcup S(n) = \bigcup (n \cup \{n\}) = \bigcup n \cup n$因为$n$是传递的，所以$\bigcup n \subseteq n$，因此$\bigcup S(n) = n$。
:::

::: answer chk:zrel-recursion
1. 设$A = \{n \in \omega : n = 0 \text{ or } 0 \in n\}$。则$0 \in A$。设$n \in A$。若$n = 0$，则$0 \in \{n\} \subseteq S(n)$。若$0 \in n$，则$0 \in n \subseteq S(n)$。所以$S(n) \in A$，由@thm:zrel-omega-induction得$A = \omega$。
2. 这些值是$f(0) = 0$、$f(1) = 2$和$f(2) = 4$。所以是$f_0 = \{(0, 0)\}$、$f_1 = \{(0, 0), (1, 2)\}$和$f_2 = \{(0, 0), (1, 2), (2, 4)\}$。
3. 在证明$s$是单射时，由$m \in n$和$n \in m$得到$m \in m$：由于$m$是传递的，$n \in m$推出$n \subseteq m$，因此得到$m \in n \subseteq m$。
:::

::: answer chk:zrel-arithmetic
1. 首先$0 + 2 = 0 + S(1) = S(0 + 1) = S(S(0 + 0)) = S(S(0)) = 2$。然后
$$ 2 \cdot 2 = 2 \cdot S(1) = 2 \cdot 1 + 2 = 2 \cdot S(0) + 2 = (2 \cdot 0 + 2) + 2 = (0 + 2) + 2 = 2 + 2 = 4 , $$
由@ex:zrel-two-plus-two得$2 + 2 = 4$。
2. $2 < 4$，所以 $2 \in 4$。由于 $4 < 2$为假，因此 $4 \notin 2$。
3. 基础公理给出一个元素$y \in X$，满足$y \cap X = \emptyset$。这里$2 \cap X = \emptyset$，而$3 \cap X = \{2\}$和$5 \cap X = \{2, 3\}$。因此$y = 2$是$X$的最小元素。
:::

::: answer chk:zrel-number-sets
1. 整数$0$是等价类$[(0, 0)] = \{(a, a) : a \in \omega\}$。它的三个元素是$(0, 0)$、$(1, 1)$和$(2, 2)$。
2. 对$\mathcal{P}(\mathbb{Q})$用幂集公理，对其中德德金割用分离公理。
3. 设 $C = \{q \in \mathbb{Q} : q < 1\}$。则 $0 \in C$ 和 $1 \notin C$，所以 $C \ne \emptyset$ 和 $C \ne \mathbb{Q}$。若 $q < 1$ 和 $r < q$，则 $r < 1$。若 $q \in C$，则 $q < \frac{q + 1}{2} < 1$，所以 $C$ 没有最大元素。
:::

::: answer chk:zrel-lean
1. `example (A B a b : ZFSet) : ZFSet.pair a b ∈ ZFSet.prod A B ↔ a ∈ A ∧ b ∈ B := ZFSet.pair_mem_prod`.
2. 分离公理。`ZFSet.sep`从$\mathcal{P}(A \times B)$中分离出函数。
3. `Ordinal.toZFSet 2`是`{∅, {∅}}`，集合$2 = \{0, 1\}$。
:::

## 练习

::: solution exr:zrel-pairs-small
1. $(0, 0) = \{\{0\}\} = \{1\}$，有一个元素。$(0, 1) = \{\{0\}, \{0, 1\}\} = \{1, 2\}$，有两个元素。$(1, 0) = \{\{1\}, \{1, 0\}\} = \{\{1\}, 2\}$，有两个元素。
2. $(1, 2) = \{\{1\}, \{1, 2\}\}$和$(2, 1) = \{\{2\}, \{1, 2\}\}$。每一个都有两个元素。
3. 由于$\{0\} = 1$，数对$(\{0\}, 0)$是$(1, 0) = \{\{1\}, 2\}$。
:::

::: solution exr:zrel-three-four
$3 = \{\emptyset, \{\emptyset\}, \{\emptyset, \{\emptyset\}\}\}$ 和 $4 = \{\emptyset, \{\emptyset\}, \{\emptyset, \{\emptyset\}\}, \{\emptyset, \{\emptyset\}, \{\emptyset, \{\emptyset\}\}\}\}$。

$\bigcup 4 = 0 \cup 1 \cup 2 \cup 3 = 3$、$3 \cap 4 = 3$和$4 \setminus 3 = \{3\}$。还有$3 \in 4$和$3 \subseteq 4$。但$4 \not\subseteq 3$不成立，因为$3 \in 4$且$3 \notin 3$。
:::

::: solution exr:zrel-which-transitive
1. 不具有传递性：$\emptyset \in \{\emptyset\}$，且$\{\emptyset\}$是元素，但$\emptyset$不是。
2. 传递的，如同@chk:zrel-von-neumann。
3. 不具有传递性：$\{\emptyset\} \in \{\{\emptyset\}\}$，但$\{\emptyset\}$不是元素。
4. 不具有传递性：$1 \in 2$，但$1 \notin \{0, 2\}$。
5. $\mathcal{P}(2) = \{0, 1, \{1\}, 2\}$。它的各个元素的元素是$0$和$1$，两者都在$\mathcal{P}(2)$中。因此它是传递的。@exr:zrel-transitive-union给出了这一结论的一般情形。
:::

::: solution exr:zrel-small-relation
$\operatorname{dom} R = \{0, 1, 2\}$，$\operatorname{ran} R = \{1, 2\}$和$R^{-1} = \{(1, 0), (2, 1), (2, 2)\}$。

对于$R \circ R$，沿着$R$走两步：$0 \to 1 \to 2$、$1 \to 2 \to 2$和$2 \to 2 \to 2$。所以$R \circ R = \{(0, 2), (1, 2), (2, 2)\}$。另外$R[\{0, 1\}] = \{1, 2\}$和$R \restriction \{0\} = \{(0, 1)\}$。

$R$是从$A$到$A$的一个函数，因为$0$、$1$、$2$都是恰好对应一个有序对的首个坐标。$R^{-1}$不是：$0$不在它的定义域中，且$2$有两个值$1$和$2$。
:::

::: solution exr:zrel-pair-coordinates
1. 如果$a = b$，那么$p = \{\{a\}\}$和$\bigcap p = \{a\}$。如果$a \ne b$，那么$\bigcap p = \{a\} \cap \{a, b\} = \{a\}$。
2. $\bigcup p = \{a\} \cup \{a, b\} = \{a, b\}$。当且仅当$a = b$时，它恰有一个元素。如果它有两个元素，则$\bigcup p \setminus \bigcap p = \{a, b\} \setminus \{a\} = \{b\}$。

现在设 $p = (a, b) = (c, d)$。由第1部分可知，$\{a\} = \bigcap p = \{c\}$，因此 $a = c$。如果 $\bigcup p$只有一个元素，则由第2部分得 $b = a$和 $d = c$，所以 $b = d$。如果它有两个元素，则 $b$和 $d$都是 $\bigcup p \setminus \bigcap p$的元素，因此 $b = d$。
:::

::: solution exr:zrel-other-pair
设 $\{a, \{a, b\}\} = \{c, \{c, d\}\}$。

首先我们证明$a = c$。如果$a \ne c$，那么$a \in \{c, \{c, d\}\}$得出$a = \{c, d\}$，且$c \in \{a, \{a, b\}\}$得出$c = \{a, b\}$。接着是$c \in a$和$a \in c$。这个循环被@thm:zfc-no-self-member所禁止。

所以$a = c$，并且$\{a, \{a, b\}\} = \{a, \{a, d\}\}$。左边的元素$\{a, b\}$是$a$或$\{a, d\}$。如果$\{a, b\} = a$，则$a \in a$，这是不允许的。所以$\{a, b\} = \{a, d\}$。如果$b = a$，则$\{a\} = \{a, d\}$和$d = a = b$。如果$b \ne a$，则$b \in \{a, d\}$给出$b = d$。
:::

::: solution exr:zrel-union-pair
1. $\bigcup p = \{a, b\}$和$\bigcup \bigcup p = a \cup b$。由@exr:zrel-pair-coordinates、$\bigcap p = \{a\}$，所以$\bigcap \bigcap p = a$。
2. $\bigcup \bigcap p = \bigcup \{a\} = a$. 若 $a \ne b$，则 $\bigcup p \setminus \bigcap p = \{b\}$，因此 $b = \bigcup (\bigcup p \setminus \bigcap p)$。
3. 设$(x, y) \in R$。则$\{x, y\} \in (x, y) \in R$，所以$\{x, y\} \in \bigcup R$，且$x, y \in \bigcup \bigcup R$。反过来，设$z \in w \in p \in R$。则存在某个$x$和$y$，使得$p = (x, y)$，并且$w$是$\{x\}$或$\{x, y\}$。所以$z = x \in \operatorname{dom} R$或$z = y \in \operatorname{ran} R$。
:::

::: solution exr:zrel-transitive-union
集合$x$是传递的，当$z \in y \in x$蕴含$z \in x$时。这说明$\bigcup x$的每个元素都在$x$中，因此这是条件$\bigcup x \subseteq x$。它还说明$y \in x$的每个元素都是$x$的子集，因此这是条件$x \subseteq \mathcal{P}(x)$。

设$x$是传递的。$S(x) = x \cup \{x\}$的元素$y$在$x$中，或等于$x$。第一种情形下$y \subseteq x \subseteq S(x)$，第二种情形下$y = x \subseteq S(x)$。因此$S(x)$是传递的。接着设$y \in \mathcal{P}(x)$和$z \in y$。则$z \in x$，所以由传递性$x$得$z \subseteq x$，且$z \in \mathcal{P}(x)$。因此$\mathcal{P}(x)$是传递的。

集合$T = \{n \in \omega : n \text{ is transitive}\}$包含$0 = \emptyset$，并且当它包含$n$时，也包含$S(n)$。因此由@thm:zrel-omega-induction得$T = \omega$。
:::

::: solution exr:zrel-no-self-member-nat
设 $A = \{n \in \omega : n \notin n\}$。则 $0 \in A$，因为 $0 = \emptyset$ 为空集。设 $n \in A$，且假设 $S(n) \in S(n) = n \cup \{n\}$。则 $S(n) = n$ 或 $S(n) \in n$。若 $S(n) = n$，则 $n \in S(n) = n$。若 $S(n) \in n$，则 $S(n) \subseteq n$，因为 $n$ 是传递的，且 $n \in S(n)$ 推出 $n \in n$。两种情形均与 $n \in A$ 矛盾。所以 $S(n) \in A$，且 $A = \omega$。

证明每个自然数都是传递的，这一步是一个归纳步骤@exr:zrel-transitive-union。它不用基础公理。
:::

::: solution exr:zrel-codes
1. 从$0$到$4$的编码是$0$、$1$、$3$、$11$和$2059$。$5$的编码是$2059 + 2^{2059}$。由于$2059 \log_{10} 2 \approx 619.8$，它有$620$个十进制数字。
2. 如果$a \ne b$，则$(a, b)$的编码是$2^{2^{c(a)}} + 2^{2^{c(a)} + 2^{c(b)}}$，$(a, a)$的编码是$2^{2^{c(a)}}$。因此编码为：$(0, 0)$：$2^1 = 2$；$(0, 1)$：$2^1 + 2^3 = 10$；$(1, 0)$：$2^2 + 2^3 = 12$；$(1, 1)$：$2^2 = 4$；$(0, 2)$：$2^1 + 2^9 = 514$。
3. $c(2) = 3$和$c(3) = 11$。所以$\{2\}$的编码是$2^3 = 8$，$\{2, 3\}$的编码是$2^3 + 2^{11} = 2056$。这对的编码是$2^8 + 2^{2056}$。由于$2056 \log_{10} 2 \approx 618.9$，它有$619$个十进制数字。
:::

::: solution exr:zrel-recursion-proof
1. 对于$k = 0$，定义域是$S(0) = \{0\}$，唯一的近似是$f_0 = \{(0, a)\}$。现在设$f_k$是定义域为$S(k)$的唯一近似，并设$h = f_k \cup \{(S(k), g(f_k(k)))\}$。由于$S(k) \notin S(k)$，$h$是定义域为$S(S(k))$的函数。它在$j \in k$处满足规则，并与$f_k$一致；在$j = k$处则由定义满足规则。因此$h$是一个近似。如果$h'$是另一个定义域为$S(S(k))$的近似，则$h' \restriction S(k)$是定义域为$S(k)$的近似。所以$h' \restriction S(k) = f_k$，且$h'(S(k)) = g(h'(k)) = g(f_k(k))$。因此$h' = h$。
2. 设$h$和$h'$的定义域分别为$S(j)$和$S(k)$，且$j \le k$。由@prop:zrel-order-membership得$S(j) \subseteq S(k)$。限制$h' \restriction S(j)$是定义域为$S(j)$的近似，所以由第1部分可知它是$h$。因此$h \subseteq h'$。
3. 每一个近似都是$\omega \times X$的子集，因此由分离公理得$H = \{h \in \mathcal{P}(\omega \times X) : h \text{ is an approximation}\}$。设$f = \bigcup H$。若$(n, y)$和$(n, y')$在$f$中，则它们分别来自两个近似，且由第2部分可知，它们在$n$处取相同的值。所以$f$是一个函数。它的定义域是$\omega$，因为$n$在$f_n$的定义域中。规则成立：$f(0) = f_0(0) = a$，以及$f(S(n)) = f_{S(n)}(S(n)) = g(f_{S(n)}(n)) = g(f(n))$。若$f'$也满足这两条规则，则集合$\{n \in \omega : f(n) = f'(n)\}$是归纳集，因此$f' = f$。
:::

::: solution exr:zrel-subset-member
设 $m \subsetneq n$。序是全序，所以 $m < n$、$m = n$ 或 $n < m$。情形 $m = n$ 已被排除。若 $n < m$，则由 @prop:zrel-order-membership 得 $n \in m$，因此 $n \in m \subseteq n$ 和 $n \in n$ 都成立。这与 @thm:zfc-no-self-member 矛盾。所以 $m < n$，且由 @prop:zrel-order-membership 得 $m \in n$。
:::

::: solution exr:zrel-transitive-subsets
1. 设 $m \in n \in \omega$。由于 $\omega$是传递的（@prop:zrel-nat-transitive），故 $m \in \omega$。
2. 设 $X \ne \omega$。则 $\omega \setminus X$非空，由 @prop:zrel-omega-well-ordered 可知它有最小元 $n$。若 $m \in n$，则 $m < n$，所以由 $n$ 的选取得 $m \in X$。因此 $n \subseteq X$。现在设 $m \in X$。则 $m \ne n$，因为 $n \notin X$。若 $n < m$，则 $n \in m \subseteq X$，因为 $X$ 是传递的，而 $n \in X$ 不成立。所以 $m < n$ 且 $m \in n$。因此 $X \subseteq n$，且 $X = n$。
3. 每个自然数$n$都是传递的，且$n \subseteq \omega$，因为$\omega$是传递的。又有$n \ne \omega$，因为$n \in \omega$和$n \notin n$。反过来，第2部分表明，满足$x \ne \omega$的传递集$x \subseteq \omega$属于$\omega$。
:::

::: solution exr:zrel-finite-sequences
1. 设 $f \colon n \to \omega$ 且 $n \in \omega$。则 $n \subseteq \omega$，因此 $f \subseteq n \times \omega \subseteq \omega \times \omega$。“$f$ 是从某个 $n \in \omega$ 到 $\omega$ 的函数”是一个含参数 $\omega$ 的公式。所以由分离公理得 $\omega^{<\omega} = \{f \in \mathcal{P}(\omega \times \omega) : \exists n \in \omega \; f \text{ is a function from } n \text{ to } \omega\}$。
2. 对每个 $n \in \omega$，恰有一个集合 $y = \omega^n$，依据@prop:zrel-functions-set。替换公理给出集合 $\{\omega^n : n \in \omega\}$，并集给出$\omega^{<\omega} = \bigcup \{\omega^n : n \in \omega\}$。
3. 定义域$n$是$2$的子集，所以$n$是$0$、$1$或$2$，其值在$2$中。共有七组序列：$\emptyset$；$\{(0, 0)\}$和$\{(0, 1)\}$；以及$\{(0, i), (1, j)\}$，对应$i, j \in 2$的四种选择。
:::

::: solution exr:zrel-kuratowski-order
1. 没有成员满足：包含$x$却不包含$x$。所以$x < x$是假的。不同的$x$和$y$可由（b）比较。为证传递性，设$x < y$是成员$Y$，满足$y \in Y$和$x \notin Y$；又设$y < z$是成员$Z$，满足$z \in Z$和$y \notin Z$。由（a），有$Y \subseteq Z$或$Z \subseteq Y$。第一种情形不可能，因为$y \in Y \setminus Z$。所以$Z \subseteq Y$。于是$x \notin Z$和$z \in Z$，因此$x < z$。
2. 设 $F_x = \{y \in M : x \le y\}$。若 $x \le x'$，则 $F_{x'} \subseteq F_x$，因此任意两个终段可比较，这就是（a）。若 $x < y$，则 $F_y$ 包含 $y$ 而不包含 $x$，由此得（b），并说明 $x < y$ 在新序中成立。反之，设 $F_z$ 包含 $y$ 而不包含 $x$。则 $z \le y$，且 $z \le x$ 不成立，所以由全序得 $x < z$。因此 $x < z \le y$。
3. $\{\{a, b\}, \{a\}\} = \{\{a\}, \{a, b\}\} = (a, b)$. 取$a < b$时，初始段是$\{y : y \le a\} = \{a\}$和$\{y : y \le b\} = \{a, b\}$。
:::

::: solution exr:zrel-dedekind-chains
1. 映射$s$是单射，且由@thm:zrel-omega-peano得$0 \notin s[\omega]$。包含$0$的链是满足$0 \in K$和$s[K] \subseteq K$的集合$K \subseteq \omega$，是$\omega$的归纳子集。由@def:zrel-omega知每个归纳集都含$\omega$，所以$K = \omega$。因此$\{0\}$的链是$\omega$。$\omega$的定义取所有归纳集的交集，而戴德金对给定集合内的链取交集。
2. 设$\varphi \colon S \to S$是单射，并设$e \in S \setminus \varphi[S]$。设$N$是$\{e\}$在$S$中的链。链的交集仍是链，所以$\varphi[N] \subseteq N$，且$\varphi$限制在$N$上仍是单射，并满足$e \notin \varphi[N]$。满足$e \in K$的链$K \subseteq N$是$S$中的链，所以$N \subseteq K$。因此$N$也是$\{e\}$在$N$中的链，且$N$是戴德金系统。反之，设$N \subseteq S$是戴德金系统，具有$\varphi$和$e$。设$\psi$在$N$上等于$\varphi$，在$S \setminus N$上是恒等映射。则$\psi$是单射，且$e \notin \psi[S]$。所以$S$是戴德金无穷的。
3. 在 ZF 中不存在所有集合的集合（@thm:zfc-no-universal-set），而且“可以成为思维的对象”不是 $\in$ 和 $=$ 中的公式。无穷公理取而代之。它断言存在归纳集。
:::
