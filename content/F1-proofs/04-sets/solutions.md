---
title: 答案与解法
---

## 自我检测

::: answer chk:sets-elements
1. $\{-2, -1, 0, 1, 2\}$，以及$\{0, 1, 4\}$：这五个数的平方是$4, 1, 0, 1, 4$，集合中每个数只列一次。
2. 二、一和二。集合$\{\{1, 2\}\}$有一个元素，即集合$\{1, 2\}$。集合$\{\varnothing, \{\varnothing\}\}$有两个不同的元素$\varnothing$和$\{\varnothing\}$。
3. 不是：$\{1\}$和$2$是元素，数字 1 不是其中任何一个。是：$\{1\}$是元素。
:::

::: answer chk:sets-subsets
1. 真，假，假，真，假。集合$\{2\}$不是集合$\{1, \{2\}\}$的子集，因为$2$不是它的元素。区间$[0, 1]$包含0和$0 \notin (0, 2)$。
2. 设 $n = 4k$ 与 $k \in \mathbb{Z}$。则 $n = 2(2k)$ 与 $2k \in \mathbb{Z}$，所以 $n$ 是偶数。包含关系是严格的：$2$ 是偶数，但 $4k = 2$ 没有整数解 $k$。
3. $\varnothing$，$\{a\}$，$\{b\}$和$\{a, b\}$。
:::

::: answer chk:sets-operations
1. $A \cup B = \{1, 2, 3, 4, 5, 6, 8, 10\}$，$A \cap B = \{2, 4\}$，$A \setminus B = \{1, 3, 5\}$，$B \setminus A = \{6, 8, 10\}$和$A^{c} = \{6, 7, 8, 9, 10\}$。
2. $(0, 5) \cap [3, 8) = [3, 5)$ 和 $(0, 5) \setminus [3, 8) = (0, 3)$。
3. $A \setminus (B \cup C)$是区域1。$(A \cup B) \cap C$包含区域5、6和7。
:::

::: answer chk:sets-laws
1. $B \cap C$由区域6和7组成，所以左边由区域1、4、5、6、7组成。$A \cup B$由区域1、2、4、5、6、7组成，$A \cup C$由区域1、3、4、5、6、7组成。它们共有的区域是1、4、5、6、7。两边相等。
2. 对于$x \in U$：$x \in A \setminus B \iff (x \in A \text{ and } x \notin B) \iff (x \in A \text{ and } x \in B^{c}) \iff x \in A \cap B^{c}$。
3. 不对。根据$A = B = C = \{1\}$，左边是$\{1\} \setminus \varnothing = \{1\}$，右边是$\varnothing \setminus \{1\} = \varnothing$。
:::

::: answer chk:sets-families
1. 并集是$\mathbb{N}$，因为每个$n$都在$A_n$中。$A_3 \cap A_4 = \{3, 4\} \cap \{4, 5\} = \{4\}$。
2. $\bigcup_{n=1}^{\infty} [0, n] = [0, \infty)$，因为每个$x \geq 0$都不超过某个整数$n$。$\bigcap_{n=1}^{\infty} [0, \tfrac1n] = \{0\}$：数0在每个区间里，而每个$x > 0$都会在某个$\tfrac1n < x$时离开这些区间。
3. 区间$[0, \tfrac1n]$是闭区间，因此都包含 0。区间$(0, \tfrac1n)$不包含 0，每个正数都在某个$n$处离开它们。
:::

::: answer chk:sets-power-products
1. $\{a, b\}$、$\{a, c\}$和$\{b, c\}$。$\mathcal{P}(\{1\})$有2个元素，所以$\mathcal{P}(\mathcal{P}(\{1\}))$有$2^2 = 4$。
2. $\{(0, 0), (0, 1), (1, 0), (1, 1)\}$。$\{0, 1\}^3$有$2^3 = 8$个元素。
3. 是的：$1 \in \{1, 2\}$和$\{2\} \in \mathcal{P}(\{2\})$。
:::

::: answer chk:sets-russell
1. 是的，第$s_2$行第$s_2$列的元素是1。所以$s_2$不具备性质$x \notin x$，且$s_2$不在$R$中：$R$在第$s_2$行的元素是0。
2. $\varnothing \notin \varnothing$和$\{\varnothing\} \notin \{\varnothing\}$，所以这个集合是$\{\varnothing, \{\varnothing\}\} = A$。它不是$A$的元素：它有两个元素，而$\varnothing$没有元素，$\{\varnothing\}$只有一个元素。
3. 这条规则只谈到男人，所以对她本人（女理发师）没有任何说法。她可以给自己刮胡子，也可以不刮，而任何一条陈述都不会导致它自身的否定。
:::

## 练习题

::: solution exr:sets-list-elements
1. $\{-2, -1, 0, 1, 2\}$.
2. $x^2 = 2x$表示$x(x - 2) = 0$，因此这个集合是$\{0, 2\}$。
3. $\{1, 4, 7, 10\}$.
4. 30的因数是1、2、3、5、6、10、15、30，其中的奇数组成$\{1, 3, 5, 15\}$。
5. $x + 5 = 2$给出$x = -3$，它不在$\mathbb{N}$中。这个集合是$\varnothing$。
:::

::: solution exr:sets-member-or-subset
1. 对。
2. 两者都为真：$\{1\}$是$A$的元素，且它的唯一元素 1 在$A$中。
3. 错误：2 是元素 $\{2, 3\}$的元素，而不是 $A$的元素。
4. 错误，因为$2 \notin A$。（但$\{2, 3\} \in A$是正确的。）
5. $\varnothing \in A$是假的。$\varnothing \subseteq A$是真的，对所有集合都成立。
6. 正确：元素是$1$、$\{1\}$和$\{2, 3\}$。
:::

::: solution exr:sets-operations-compute
这里$A = \{2, 4, 6, 8, 10, 12\}$、$B = \{1, 2, 3, 4, 6, 12\}$和$C = \{8, 9, 10, 11, 12\}$。然后$A \cap B = \{2, 4, 6, 12\}$、$A \cup C = \{2, 4, 6, 8, 9, 10, 11, 12\}$、$B \setminus A = \{1, 3\}$、$C^{c} = \{1, 2, \dots, 7\}$、$(A \cup B)^{c} = \{5, 7, 9, 11\}$和$A \cap B \cap C = \{12\}$。
:::

::: solution exr:sets-intervals
1. $(2, 4)$.
2. $[-1, 6]$.
3. $[-1, 2]$：从$-1$到 2 的数都保留，2 也保留，因为区间$(2, 6]$不包含它。
4. $\{x \in \mathbb{R} \mid x \leq 0\} \cup (1, \infty)$，我们也可写作$(-\infty, 0] \cup (1, \infty)$。
5. $x^2 > 4$成立当且仅当$x > 2$或$x < -2$，因此该集合是$(-\infty, -2) \cup (2, \infty)$。
:::

::: solution exr:sets-power-set-compute
1. $\varnothing$, $\{a\}$, $\{b\}$, $\{c\}$, $\{a, b\}$, $\{a, c\}$, $\{b, c\}$, $\{a, b, c\}$.
2. $\mathcal{P}(\varnothing) = \{\varnothing\}$ 和 $\mathcal{P}(\mathcal{P}(\varnothing)) = \mathcal{P}(\{\varnothing\}) = \{\varnothing, \{\varnothing\}\}$。
3. $2^5 = 32$。集合$\mathcal{P}(\{1, 2\})$有 4 个元素，所以它的幂集有$2^4 = 16$个元素。
:::

::: solution exr:sets-product-compute
1. $A \times B = \{(1, x), (1, y), (1, z), (2, x), (2, y), (2, z)\}$ 和
   $$ B \times A = \{(x, 1), (y, 1), (z, 1), (x, 2), (y, 2), (z, 2)\} . $$
2. $A \times A = \{(1, 1), (1, 2), (2, 1), (2, 2)\}$，以及$\lvert A \times B \times A \rvert = 2 \cdot 3 \cdot 2 = 12$。
3. 每对元素在两个集合中第一个成分都位于$A$和$B$。由于$A \cap B = \varnothing$，不存在这样的元素对，因此交集是$\varnothing$。
:::

::: solution exr:sets-union-subset
假设$A \subseteq B$。由@prop:sets-basic-laws第 5 部分，得$B \subseteq A \cup B$。反过来，设$x \in A \cup B$。则$x \in A$或$x \in B$。第一种情况，因$A \subseteq B$得$x \in B$；第二种情况，直接得$x \in B$。所以$A \cup B \subseteq B$，即$A \cup B = B$。

反过来，假设$A \cup B = B$，再设$x \in A$。则$x \in A \cup B$，从而$A \cup B = B$，所以$x \in B$。因此$A \subseteq B$。
:::

::: solution exr:sets-difference-laws
1. 对于每一个$x$：$x \in A \setminus (B \cup C)$表示$x \in A$且非（$x \in B$或$x \in C$）。根据德摩根定律，这等价于$x \in A$且$x \notin B$且$x \notin C$。这与（$x \in A$且$x \notin B$）且（$x \in A$且$x \notin C$）相同，即$x \in (A \setminus B) \cap (A \setminus C)$。
2. 同样地：$x \in A$ 且 非（$x \in B$ 且 $x \in C$）意味着 $x \in A$ 且（$x \notin B$ 或 $x \notin C$）。由分配律可知，这等于（$x \in A$ 且 $x \notin B$）或（$x \in A$ 且 $x \notin C$），即 $x \in (A \setminus B) \cup (A \setminus C)$。
3. $x \in A \setminus (A \setminus B)$表示$x \in A$且非（$x \in A$和$x \notin B$），即$x \in A$且（$x \notin A$或$x \in B$）。若$x \in A$，则情形$x \notin A$不可能，因此这说明$x \in A$且$x \in B$，即$x \in A \cap B$。
:::

::: solution exr:sets-false-laws
1. $A = \varnothing$和$B = \{1\}$：左边是$\{1\}$，右边是$\varnothing$。一般地$(A \setminus B) \cup B = A \cup B$。
2. $A = \{1\}$和$B = C = \varnothing$：左边是$\{1\}$，右边是$\varnothing$。左边包含全部的$A$；右边仅包含$A$中在$C$内部的部分。
3. $A = B = C = \{1\}$：左边是$\{1\}$，右边是$\varnothing$。左边保留了$A$在$B \cap C$里面的部分，右边没有保留。
4. $A = \{1\}$, $B = \varnothing$, $C = \{1\}$: 两者之并集均为 $\{1\}$，但 $A \neq B$。并集无法看到 $A$ 内部位于 $C$ 的部分。
:::

::: solution exr:sets-power-set-laws
1. 假设$A \subseteq B$，并设$S \in \mathcal{P}(A)$。则$S \subseteq A$且$A \subseteq B$，所以由@prop:sets-subset-basics得$S \subseteq B$，从而$S \in \mathcal{P}(B)$。反过来，假设$\mathcal{P}(A) \subseteq \mathcal{P}(B)$。因为$A \in \mathcal{P}(A)$，所以也有$A \in \mathcal{P}(B)$，即$A \subseteq B$。
2. 设 $S \in \mathcal{P}(A \cap B)$。由于 $A \cap B \subseteq A$ 和 $A \cap B \subseteq B$，得 $S \subseteq A$ 和 $S \subseteq B$，因此 $S \in \mathcal{P}(A) \cap \mathcal{P}(B)$。反之，设 $S \subseteq A$ 和 $S \subseteq B$。每个 $x \in S$ 都在 $A$ 和 $B$ 中，所以 $S \subseteq A \cap B$。
3. 若$S \subseteq A$，则$S \subseteq A \cup B$，且对$S \subseteq B$同样成立。对于$A = \{1\}$和$B = \{2\}$，集合$\{1, 2\}$在$\mathcal{P}(A \cup B)$中但不在$\mathcal{P}(A) \cup \mathcal{P}(B)$中。
:::

::: solution exr:sets-product-laws
每条边的元素都是有序对。对于一对$(x, y)$：
$$ (x, y) \in A \times (B \cup C) \iff x \in A \text{ and } (y \in B \text{ or } y \in C) \iff (x \in A \text{ and } y \in B) \text{ or } (x \in A \text{ and } y \in C), $$
最后一条陈述是$(x, y) \in (A \times B) \cup (A \times C)$。中间步骤是“和”对“或”的分配律。第二条定律中将“或”替换为“和”后，证明方法相同。在网格中，$A \times (B \cup C)$是$B \cup C$中元素行的集合，它是$B$的行与$C$的行的并集。
:::

::: solution exr:sets-lean-laws
1. 在`ext x`之后，目标是`x ∈ A ∩ (B ∪ C) ↔ x ∈ A ∩ B ∪ A ∩ C`。策略`simp only [Set.mem_inter_iff, Set.mem_union]`将每个成员转化为陈述`x ∈ A`、`x ∈ B`和`x ∈ C`，并由`∧`和`∨`连接。此时目标成为一个逻辑定律，策略`tauto`证明了它。Mathlib 中该定律记为`Set.inter_union_distrib_left`。
2. 在`ext x`之后，战术`simp only [Set.mem_compl_iff, Set.mem_union, Set.mem_inter_iff]`得到目标`¬(x ∈ A ∨ x ∈ B) ↔ x ∉ A ∧ x ∉ B`，这是命题的德摩根定律，而`tauto`证明了它。Mathlib 中该定律记为`Set.compl_union`。
:::

::: hint exr:sets-symmetric-difference
1. $\{1, 2, 5\}$。第 2 部分：一个元素属于两个集合中的一个且仅属于一个，当且仅当它属于并集但不属于交集。第 3 部分：证明两边都是由属于$A$、$B$、$C$中奇数个集合的元素组成的集合，即只属于一个集合或属于全部三个集合。在@fig:venn-three中，两边都由区域 1、2、3 和 7 组成。第 4 部分：尝试$X = A \mathbin{\triangle} B$，并用第 2、3 部分证明每个解都等于它。
:::

::: hint exr:sets-interval-families
1. $(0, 2)$。当$n$很大时，每个满足$0 < x < 2$的$x$都满足$\tfrac1n \leq x \leq 2 - \tfrac1n$（由阿基米德性质）；0 和 2 不属于任何区间。
2. $\{0\}$，如@ex:sets-intersection-intervals所示。
3. $\varnothing$。对每个实数$x$，都能找到一个整数$n > x$，使这个实数不属于$[n, \infty)$。
4. $\mathbb{R}$ 和 $\{1\}$。
:::

::: hint exr:sets-kuratowski
若$a = b$，集合$\{\{a\}, \{a, b\}\}$是$\{\{a\}\}$，含一个元素。因此两个集合元素个数相同，且$a = b$当且仅当$c = d$。在情形$a \neq b$中，单元素集合$\{a\}$必须等于单元素集合$\{c\}$，然后$\{a, b\} = \{c, d\}$给出$b = d$。对于更简单的选择，尝试$a = \{1\}$、$b = 2$、$c = \{2\}$和$d = 1$。
:::

::: hint exr:sets-count-union
1. 这三个集合两两不相交，$\lvert A \rvert = \lvert A \setminus B \rvert + \lvert A \cap B \rvert$，对$B$也同理。
2. $\lvert A \cup B \cup C \rvert = \lvert A \rvert + \lvert B \rvert + \lvert C \rvert - \lvert A \cap B \rvert - \lvert A \cap C \rvert - \lvert B \cap C \rvert + \lvert A \cap B \cap C \rvert$。检查区域 1 到 7 中每个区域在右边被计算了几次。
3. $500 + 333 + 200 - 166 - 100 - 66 + 33 = 734$.
:::

::: hint exr:sets-power-set-induction
不含$a$的子集就是$A \setminus \{a\}$的子集。含$a$的子集$S$与$A \setminus \{a\}$的子集$S \setminus \{a\}$一一对应，把$a$加回去就还原了。所以$\mathcal{P}(A)$是两个不相交的组的并集，每组各有$\lvert \mathcal{P}(A \setminus \{a\}) \rvert$个子集。Mathlib 引理说：`s.powerset`的元素个数是`2 ^ s.card`。
:::

::: hint exr:sets-no-universal-set
1. 若$R_A \in A$，则对$x = R_A$，定义给出$R_A \in R_A$当且仅当$R_A \notin R_A$，如@thm:russell所示。
2. 如果集合$V$包含所有集合，那么$R_V$就是一个集合，且第1部分给出$R_V \notin V$。
3. 第 1 部分给出集合$R_A$。对于$A = \{\varnothing\}$，有$R_A = \{\varnothing\}$和$\{\varnothing\} \notin \{\varnothing\}$。
4. 如果$W$是所有集合的集合$\{x\}$，那么$W$中各个元素的并集将包含每一个集合$x$，与第2点相矛盾。
:::
