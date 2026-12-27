---
title: 答案与解法
---

## 自我检测

::: answer chk:dfn-definable
1. 公式$\exists y \, (y < x \wedge \forall z \, (z < x \to z = y))$是说恰好有一个元素小于$x$。它定义了$\{1\}$。
2. 集合$\{0\}$由$x + x = x$定义。集合$\{1\}$在没有参数的情况下不可定义：自同构$x \mapsto -x$将$1$映到$-1$，所以由@thm:dfn-automorphism，包含$1$的可定义集合也包含$-1$。
3. 语言是可数的，因此公式有可数多个（@lem:henk-formulas-countable）。每个可定义元素$a$都由某个公式$\varphi(x)$定义，且一个公式最多只能以这种方式定义一个元素。因此可定义元素至多有可数个，而不可数集合$A$中存在一个不可定义的元素。
:::

::: answer chk:dfn-theories
1. 不对。句子$\forall x \, (x = x)$在每个结构中都是真的，所以$\emptyset \models \forall x \, (x = x)$，但它不属于$\emptyset$。集合$\operatorname{Cn}(\emptyset)$是$\mathcal{L}$中在所有$\mathcal{L}$-结构里都为真的句子组成的集合。
2. 由@prop:dfn-th-complete可知，$\operatorname{Th}(\mathbb{Z}, <)$是完备的。线性序理论则不是完备的：它既不判定$\exists x \, \forall y \, (x = y \vee x < y)$，也不判定它的否定。
3. 由$T \subseteq T'$得$\operatorname{Cn}(T) \subseteq \operatorname{Cn}(T')$。设$T' \models \sigma$。若$T \not\models \sigma$，则由完备性得$T \models \neg \sigma$，所以$T' \models \neg \sigma$，从而$T'$没有模型。因此$T \models \sigma$。
:::

::: answer chk:dfn-categoricity
1. 没有元素严格介于$0$和$1$之间。密度公理$\forall x \, \forall y \, (x < y \to \exists z \, (x < z \wedge z < y))$不成立。
2. 是的，由@thm:dfn-cantor可知。两者都是$\mathrm{DLO}$的可数模型。
3. 结构就是一个非空集合，两个集合之间的任何双射都是同构。所以，大小相同的无限模型都同构。句子$\forall x \, \forall y \, (x = y)$在单元素集合中为真，在双元素集合中为假，所以$T$既不判定它，也不判定它的否定。不成立的假设是：$T$没有有限模型。
:::

::: answer chk:dfn-ef-games
1. 秩是 $1 + \max(1, 2) = 3$。
2. 揭穿者获胜。在第$1$轮，他选$L_3$的中点$2$。如果模仿者在$L_2$中回答$1$，揭穿者就选$L_3$中位于$2$下方的$1$，而$1$下方没有$L_2$。如果模仿者回答$2$，揭穿者就选$L_3$中的$3$，而$2$上方没有$L_2$。
3. 一轮之后，映射$\{(a, b)\}$只有一个点。条件$a = a$、$b = b$成立，而$a < a$和$b < b$都不成立，所以它是部分同构。
:::

::: answer chk:dfn-qe
1. 一个$\mathrm{DLO}$的模型没有最小元素，在$x$和$z$中较小的那个元素之下存在一个元素。因此该公式等价于$\neg \bot$。算法也得出相同结论：$y$没有上界，所以没有条件剩余。
2. 不对。该公式在$(0, 1)$处为假，在$(0, 2)$处为真。形如$x, y$的原子公式是$x < y$、$y < x$、$x = y$、$x < x$、$y < y$、$x = x$、$y = y$之一，每一个在$(0, 1)$和$(0, 2)$处具有相同的真值。因此，每个不含量词的公式也如此。
3. 偶数由$\exists y \, (y + y = x)$定义。$2$的幂组成的集合从任何位置起都不是周期的，因为$2^k$与$2^{k + 1}$之间的间隔越来越大。由@prop:dfn-presburger-periodic可知，它不可定义。
:::

::: answer chk:dfn-interpretations
1. 满足$a - b = -2$的数对$(a, b)$，即$(0, 2), (1, 3), (2, 4)$等。
2. 每个复数都可唯一地写成$a + i b$，其中$(a, b)$是实数对，所以映射$h$在$\mathbb{R}^2$上是单射。
3. 取$\delta$为$x_1 = x_1$，并使用@ex:dfn-z-in-n中的序公式时，翻译为
$$
\forall y_1 \, \forall y_2 \, \big( y_1 = y_1 \to \exists z_1 \, \exists z_2 \, ( z_1 = z_1 \wedge \exists w \, (\neg (w = w + w) \wedge y_1 + z_2 + w = y_2 + z_1) ) \big) .
$$
:::

::: answer chk:dfn-ax-grothendieck
1. 若$a < b$，则$a^3 < b^3$，所以映射是单射。假设$(p / q)^3 = 2$，其中$p, q$是没有公因数（素因数）的整数。则$p^3 = 2 q^3$，所以$p$是偶数，$8$整除$2 q^3$，从而$q$是偶数，矛盾。所以$2$不在像中。域$\mathbb{Q}$不是代数闭的，所以它不是$\mathrm{ACF}_0$的模型，从$\mathrm{ACF}_0$到域的这一步不成立。
2. 次数不超过$2$的单项式在一项变量中是$1, x, x^2$，所以
$$
\forall c_1 \, \forall c_2 \, \forall c_3 \, \big( \forall x \, \forall y \, (c_1 + c_2 x + c_3 x x = c_1 + c_2 y + c_3 y y \to x = y) \to \forall z \, \exists x \, (c_1 + c_2 x + c_3 x x = z) \big) .
$$
3. 在@lem:dfn-lefschetz的证明中，从（2）到（3）的步骤是通过@cor:lsk-compactness-consequence实现的。从（4）到（2）的步骤又通过从（2）到（3）这一步再次用到它。
:::

## 练习题

::: solution exr:dfn-small-definable
1. 元素$0$由$\forall y \, \neg (y < x)$定义，每个元素由$\delta_k$的@ex:dfn-n-order定义。集合$\{a_1, \dots, a_r\}$由$\delta_{a_1}(x) \vee \dots \vee \delta_{a_r}(x)$定义，$\emptyset$由$\neg (x = x)$定义。
2. 模$4$的旋转$i \mapsto i + 1$是$C_4$的自同构。由@thm:dfn-automorphism，可定义集合$X$被映到自身。如果$X$含有一个顶点，它就含有全部四个顶点。
3. 固定$0$的自同构是恒等映射以及交换$1$与$3$的映射。因此，带有参数$0$的可定义集是集合$\{0\}$、$\{2\}$和$\{1, 3\}$的并集。每个这样的并集都是可定义的：$\{0\}$由$x = c$定义，$\{1, 3\}$由$E(x, c)$定义，$\{2\}$由$\neg (x = c) \wedge \neg E(x, c)$定义，而并集由析取定义。因此，共有$8$个这样的集合。
:::

::: solution exr:dfn-which-complete
1. 完备，由@prop:dfn-th-complete可得。
2. 在$(\mathbb{N}, <)$中存在最小元，在$(\mathbb{Z}, <)$中不存在最小元。
3. 它完备：它的模型都是单元素集合，任意两个这样的模型都同构，因而初等等价，所以@prop:dfn-complete-iff-equivalent适用。
4. 不完备，由@chk:dfn-categoricity可得。
5. 完备，由@prop:dfn-acf-complete可得。
6. 不完备：$\exists x \, (x \cdot x = 1 + 1)$在$\mathbb{R}$中为真，在$\mathbb{Q}$中为假。
:::

::: solution exr:dfn-two-rounds
1. 在第$1$轮，模仿者可回答任意一点。在第$2$轮，如果揭穿者选之前选过的那一点，模仿者就回答它的配对点。如果揭穿者选它下方的点，模仿者就回答配对点下方的任意一点；选上方的点也同理。两个序都没有端点，所以这样的回答总存在，并且这两对点构成部分同构。
2. Spoiler 先在 $\mathbb{Z}$ 中下 $0$，再下 $1$。后手 Duplicator 必须用有理数 $q < q'$ 回应，否则她就输了。在第 $3$ 轮，Spoiler 在 $\mathbb{Q}$ 中下 $(q + q') / 2$。后手需要一个严格位于 $0$ 和 $1$ 之间的整数，但这样的整数不存在。
3. 密度句 $\forall x \, \forall y \, (x < y \to \exists z \, (x < z \wedge z < y))$ 的秩为 $3$。它在 $\mathbb{Q}$ 中为真，在 $\mathbb{Z}$ 中为假。Spoiler 的前两步分别取 $x$ 和 $y$ 的值，使它在 $\mathbb{Z}$ 中为假；他的第三步取 $z$ 在 $\mathbb{Q}$ 中的一个值，这个值没有配对点。
:::

::: solution exr:dfn-real-order
$\{0\}$由$x + x = x$定义，$\{1\}$由$x \cdot x = x \wedge \neg (x + x = x)$定义。由于一个实数是$\geq 0$当且仅当它是平方数，$a \leq b$成立当且仅当$\exists z \, (b = a + z \cdot z)$在$(a, b)$处成立。由@thm:dfn-automorphism与$n = 2$，一个自同构$\pi$满足$a \leq b$当且仅当$\pi(a) \leq \pi(b)$成立。
:::

::: solution exr:dfn-evens-z
映射 $x \mapsto x + 1$ 是 $(\mathbb{Z}, <)$ 的一个自同构。它把偶数映射到奇数，因此由 @thm:dfn-automorphism，偶数集合在没有参数时不可定义。在 $(\mathbb{Z}, +)$ 中，公式 $\exists y \, (y + y = x)$ 定义了它。自同构 $x \mapsto x + c$ 表明，$\emptyset$ 和 $\mathbb{Z}$ 是 $\mathbb{Z}$ 中仅有的可在 $(\mathbb{Z}, <)$ 中无参数定义的子集。
:::

::: solution exr:dfn-infinite-sets
$T$ 的模型是一个无限集。两个大小相同的集合之间存在双射，而在空语言中，双射就是同构。因此，$T$ 在每个无限大小上都是范畴的。它有一个模型 $\mathbb{N}$，并且没有有限模型。该语言是可数的，所以由 @thm:dfn-vaught，$T$ 是完备的。由 @prop:dfn-complete-iff-equivalent，$\operatorname{Th}(\mathbb{N}) = \operatorname{Cn}(T) = T$。
:::

::: solution exr:dfn-z-plus-z
设 $d(u, v)$ 为 $\mathbb{Z}$ 中的距离，而在 $\mathbb{Z} + \mathbb{Z}$ 中，当 $u$ 和 $v$ 位于同一副本时，$d(u, v)$ 为该距离，否则为 $\infty$。在第 $i$ 轮之后，复制者保持 @prop:dfn-linear-orders-rank 证明中的性质：所选点的顺序与其对应点相同，且距离一致或均不小于 $2^{n - i}$。无需使用哨兵点。如果先手在最近的两个所选点 $u < v$ 之间选择 $x$，则复制者按该证明中的方式回应。如果 $x$ 位于所有所选点之下，则当 $x$ 比 $e = 2^{n - i - 1}$ 更靠近它时，复制者以相同距离位于其最邻近的对应点之下，否则以距离 $e$ 位于其之下。两个序列均无端点，因此这些点存在。$\mathbb{Z} + \mathbb{Z}$ 中副本之间的距离为 $\infty$，该距离不小于任一界限，因此情况分析成立。在第 $n$ 轮之后，所选点构成一个部分同构。根据 @thm:dfn-ef、$(\mathbb{Z}, <) \equiv_n \mathbb{Z} + \mathbb{Z}$，对每个 $n$，每个句子都有某个秩 $n$。因此，$(\mathbb{Z}, <) \equiv \mathbb{Z} + \mathbb{Z}$。
:::

::: solution exr:dfn-finite-structure
设$A = \{a_1, \dots, a_m\}$且$a_i$互异。设$\Delta(x_1, \dots, x_m)$是以下公式在$\mathfrak{A}$中于$a_1, \dots, a_m$处成立的合取式。这些公式为：对每个关系符号$R$，是$R(x_{i_1}, \dots, x_{i_r})$或其否定；对每个函数符号$f$，是$f(x_{i_1}, \dots, x_{i_r}) = x_j$；对每个常量$c$，是$c = x_j$。由于$\mathcal{L}$和$m$是有限的，这样的公式有有限多个。设
$$
\sigma = \exists x_1 \cdots \exists x_m \, \Big( \textstyle\bigwedge_{i < j} \neg (x_i = x_j) \wedge \forall y \, \textstyle\bigvee_{i} y = x_i \wedge \Delta \Big) .
$$
$\mathfrak{A} \models \sigma$与$x_i = a_i$。若$\mathfrak{B} \models \sigma$有见证者$b_1, \dots, b_m$，则$a_i \mapsto b_i$是双射，且$\Delta$说明它保持关系、函数和常量。所以$\mathfrak{B} \cong \mathfrak{A}$。每个$\operatorname{Th}(\mathfrak{A})$的模型都满足$\sigma$，因此它与$\mathfrak{A}$同构。若$\mathfrak{B} \equiv \mathfrak{A}$是有限的，则$\mathfrak{B} \models \sigma$且$\mathfrak{B} \cong \mathfrak{A}$。
:::

::: solution exr:dfn-z-not-categorical
由 @exr:dfn-z-plus-z，$\mathbb{Z} + \mathbb{Z}$ 是 $\operatorname{Th}(\mathbb{Z}, <)$ 的一个模型，而且它是可数的。在 $\mathbb{Z}$ 中，任意两个元素之间只有有限多个元素。在 $\mathbb{Z} + \mathbb{Z}$ 中，$(0, 0)$ 与 $(1, 0)$ 之间有无穷多个元素。同构保持这一性质，所以这两个序不同构。这并不矛盾：@thm:dfn-vaught 说的是范畴性推出完备性，而不是反过来。
:::

::: solution exr:dfn-compute
程序打印出一张表，列出后手最多能赢多少轮，对角线上的项为 $4$。非对角线上的项：当 $\min(m, k) \leq 2$ 时为 $1$，当 $3 \leq \min(m, k) \leq 6$ 时为 $2$，当 $\min(m, k) \geq 7$ 时为 $3$。因此，对于 $m \neq k$，该项是满足 $\min(m, k) \geq 2^n - 1$ 的最大 $n$，即 $\lfloor \log_2 (\min(m, k) + 1) \rfloor$。上界是 @exr:dfn-linear-orders-sharp，下界是 @prop:dfn-linear-orders-rank。在顶点数为 $4$、图为 $C_4$ 的路径中，后手能赢 $2$ 轮：在两个图中，每个顶点都有一个邻点和一个与它不同的非邻点。Spoiler 利用路径的端点能赢 $3$ 轮，端点只有一个邻点；秩为 $3$ 的句子 $\exists x \, \exists y \, (E(x, y) \wedge \forall z \, (E(x, z) \to z = y))$ 说明了这一点。examples/F2/efgame 中的测试检验了这两个结果。
:::

::: solution exr:dfn-embed-q
把 $A$ 列为 $a_0, a_1, a_2, \dots$。对 $k$ 递归定义 $h(a_k)$。映射 $\{(a_i, h(a_i)) : i < k\}$ 保持顺序。$\mathbb{Q}$ 是稠密的，并且没有端点，所以存在一个有理数 $q$，它相对于 $h(a_0), \dots, h(a_{k - 1})$ 的位置，与 $a_k$ 相对于 $a_0, \dots, a_{k - 1}$ 的位置相同。这是 @lem:dfn-extension 证明的前半（forth）部分，只用到右侧序的这些性质。令 $h(a_k) = q$。那么 $h$ 保持顺序；由于序是严格的，$h$ 是单射。
:::

::: solution exr:dfn-dlo-completions
1. 设$M$是一个可数模型，设$M'$是$M$去掉其端点。若$a < b$在$M$中，则两者之间存在一个元素，且该元素不是端点，因此$M' \neq \emptyset$。$M'$是稠密的。它没有最小元素：在$m \in M'$之下存在$M$的最小元素（如果存在），而稠密性给出$M'$中的一个介于两者之间的元素。若$M$没有最小元素，则在$m$之下存在$M'$中的一个元素。同样地，$M'$没有最大元素。由@thm:dfn-cantor知$M' \cong \mathbb{Q} \cap (0, 1)$。将同构关系扩展，当它们存在时，将$M$的最小元素映射到$0$，将最大元素映射到$1$。
2. 设 $\lambda$ 表示存在最小元素，$\gamma$ 表示存在最大元素。设 $T_{\pm \pm}$ 为四种符号选择下的 $\operatorname{Cn}(T_0 \cup \{\pm \lambda, \pm \gamma\})$。由第 1 部分，每个理论都有模型，都没有有限模型，并且都是在可数意义下范畴的。由 @thm:dfn-vaught，每个理论都是完备的。它们互不相同，因为它们在 $\lambda$ 或 $\gamma$ 上的取值不同。$T_0$ 的一个完备扩张 $T'$ 会判定 $\lambda$ 和 $\gamma$，所以它包含某个 $T_{\pm \pm}$，由 @chk:dfn-theories 它等于该理论。所以恰好有四个。
:::

::: solution exr:dfn-linear-orders-sharp
我们证明提示中的论断。区间内的游戏意味着端点被配对，而 Spoiler 在区间外下的点从来不需要考虑。如果后手在某个区间内回应了一个落在对应区间之外或落在端点上的点，她就立即输了。

对于 $n = 0$ 无需证明，因为 $g, g' \geq 1$。假设该论断对 $n$ 成立，并设 $g < g'$ 且 $g < 2^{n + 1}$。若 $g < 2^n$，则由对 $n$ 的论断，Spoiler 在 $n$ 轮内获胜。否则 $2^n \leq g < g'$，Spoiler 在较长区间的点 $u' + 2^n$ 处下子。由于 $g' > 2^n$，该点在区间内部。后手在 $u + s$ 处用 $1 \leq s \leq g - 1$ 回应。

- 若 $s < 2^n$，则左部分的长度分别为 $s \neq 2^n$，且 $\min = s < 2^n$。
- 若$s \geq 2^n$，右边部分的长度为$g - s$和$g' - 2^n$。此处$g - s \leq g - 2^n < g' - 2^n$和$g - s \leq 2^{n + 1} - 1 - 2^n < 2^n$。

在两种情况下，由对 $n$ 的论断，应用于这些部分，Spoiler 在剩余的 $n$ 轮中获胜。

对于该练习，把 $0$ 和 $m + 1$ 加到 $L_m$ 上，把 $0$ 和 $k + 1$ 加到 $L_k$ 上。长度 $m + 1 \neq k + 1$ 满足 $m + 1 < 2^n$，所以 Spoiler 赢 $n$ 轮。
:::

::: solution exr:dfn-infinite-sets-qe
由 @lem:dfn-qe-one，只需处理 $\exists y \, \psi$ 且 $\psi$ 为文字的合取式的情形。不含 $y$ 的文字可移到 $\exists y$ 的作用范围之外。文字 $y = y$ 可以删去，而 $\neg (y = y)$ 使 $\psi$ 等价于 $\bot$。如果某个合取项是 $y = x_i$，那么 $\exists y \, \psi$ 等价于把 $x_i$ 代入 $y$ 所得的公式 $\psi$。否则，$\psi$ 是若干形如 $\neg (y = x_i)$ 的公式的合取，而在无限集中这样的 $y$ 总是存在，所以 $\exists y \, \psi$ 等价于 $\neg \bot$。因此 $T$ 具有量词消去。在 $x$ 中不带量词、带有参数 $c_1, \dots, c_k$ 的公式由 $x = c_i$、$c_i = c_j$ 和真值构成。所以它定义的是集合 $\{c_i\}$ 的布尔组合，这些集合是有限集或其余集有限。反过来，$\{c_1, \dots, c_k\}$ 由 $x = c_1 \vee \dots \vee x = c_k$ 定义，它的补集由相应的否定定义。
:::

::: solution exr:dfn-ax-frobenius
1. 句子 $1 + 1 = 0$。
2. 在特征 $p$ 下，当 $0 < i < p$ 时，二项式系数 $\binom{p}{i}$ 为 $0$，所以 $(a - b)^p = a^p - b^p$。若 $a^p = b^p$，则 $(a - b)^p = 0$；而域中不存在幂等于 $0$ 的非零元素，所以 $a = b$。这个映射是一元变量上次数为 $p$ 的多项式映射。由 @lem:dfn-ax-closure，它是满射，所以 $K_p$ 中的每个元素都是 $p$ 次幂。
3. 单射性如第2部分所述。设 $t = (g / h)^p$，其中多项式为 $g$ 和 $h \neq 0$，则 $t \cdot h^p = g^p$。左边的次数是 $1 + p \deg h$，除以 $p$ 时余式为 $1$；右边的次数是 $p \deg g$，余式为 $0$。这产生矛盾。
:::

::: solution exr:dfn-vaught
Vaught 的判据要求一个理论，它没有有限模型，但在某个至少等于语言规模的无穷大小下是范畴的。对于可数语言，这对应于 @thm:dfn-vaught。对于练习中的理论 $T$，取一个保持 $<$ 和 $P$ 的有限部分同构 $p$，以及一个新点 $a$。让 $a$ 位于域中的两个点之间。另一个模型的对应区间包含一个具有 $P$ 的点和一个没有 $P$ 的点。取一个与 $a$ 具有相同 $P$ 值的点。让 $a$ 位于域所有点之上。另一个模型没有端点，因此存在一个点位于最大点的像之上，两者之间存在具有和不具有 $P$ 的点。下方情况类似。因此，@lem:dfn-extension 的扩展步骤对 $T$ 成立，@thm:dfn-cantor 的证明表明 $T$ 是可数范畴的。$T$ 有一个模型：$\mathbb{Q}$，其中 $P$ 是分母为 $2$ 的幂的有理数集合。$T$ 的模型是无限的，因此 $T$ 由 @thm:dfn-vaught 得出是完备的。
:::

::: solution exr:dfn-ehrenfeucht
1. 设$\mathfrak{A}$和$\mathfrak{B}$是$\mathrm{DLO}$的模型。由@lem:dfn-extension可知，复制者可以将每个有限部分同构关系扩展到任一侧的任意点，因此她在每轮$n$的游戏中对每个$n$获胜。由@thm:dfn-ef知，$\mathfrak{A} \equiv_n \mathfrak{B}$对每个$n$成立，所以$\mathfrak{A} \equiv \mathfrak{B}$。
2. 采用@exr:dfn-z-plus-z的策略，并用一个哨兵：$\mathbb{N}$的最小元素$0$在游戏开始前与$\mathbb{N} + \mathbb{Z}$的最小元素配对。$\mathbb{N}$中的一点与$\mathbb{Z}$的副本中的一点之间的距离为$\infty$。两个序都没有最大元，所以在所有已选定点之上都有对应的回答；在最小选定点之下，哨兵像@prop:dfn-linear-orders-rank中那样界定了空隙。因此，对每个$n$，复制者都能赢得$n$轮，而@thm:dfn-ef给出$(\mathbb{N}, <) \equiv \mathbb{N} + \mathbb{Z}$。
:::

::: solution exr:dfn-langford
项是变量以及常数$b$和$e$。由@lem:dfn-qe-one及@alg:dfn-dlo-qe的标准形，只需从由公式$u < y$、$y < v$和$y = w$构成的合取式中去掉$\exists y$，其中$u, v, w$是除$y$以外的变量或常数。合取项$y < y$给出$\bot$。若某个合取项是$y = w$，则对$y$取$w$。否则，令$U$为下界$u$组成的集合，令$V$为上界$v$组成的集合。那么$\exists y \, \psi$在$T$中，等价于
$$
\textstyle\bigwedge_{u \in U, \, v \in V} u < v \ \wedge \ \textstyle\bigwedge_{u \in U} u < e \ \wedge \ \textstyle\bigwedge_{v \in V} b < v .
$$
若$U$和$V$都非空，由稠密性可知，在最大的$u$与最小的$v$之间有一个$y$。若$V$为空，则当每个$u < e$时$y = e$成立；当有某个$u$等于$e$时，不存在$y$。若$U$为空，用$b$同理可证。因此，$T$具有量词消去。

没有常量时，唯一变量为$x$的原子公式只有$x = x$或$x < x$，因此在$x$中，无量词公式定义的要么是$\emptyset$，要么是整个论域。公式$\forall y \, (x = y \vee x < y)$定义的集合只含最小元，而至少含两个元素的模型中都没有这样的元素。
:::
