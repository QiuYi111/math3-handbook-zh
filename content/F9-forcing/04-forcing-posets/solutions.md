---
title: 答案与解法
---

## 自我检查

::: answer chk:fpos-opening
1. 不对。片段$p_3$说明0属于$b$，而1和2不属于。这对$a_5$也都成立。延拓$p_3 \cup \{(3, 1)\}$满足要求，因为$3 \notin a_5$。另一个是$p_3 \cup \{(5, 0)\}$。
2. 第一个不是要求：一个带有$5 \in b$的数列，没有满足它的延伸。第二个是要求，因为每个数列都会留下一些5的倍数。第三个也是要求。给定一个数列，取一个大的$m$，并决定所有小于$m$的自由数，偶数对应$b$，奇数对应$b$。如果$m$足够大，偶数就会获胜。
3. 设 $n \in \omega$，设 $D$为满足 $p(q) = 1$的片段 $p$的集合，其中 $q \ge n$为素数。每个片段仅决定有限个数，因此存在一个自由素数 $q \ge n$，且 $D$为一个需求。它属于 $M$，因为 $M$可以定义它。所以 $b$包含一个素数 $q \ge n$。这对每个 $n$都成立。
:::

::: answer chk:fpos-posets
1. $p$和$q$相容，它们的最小公共延拓是$\{(0, 1), (3, 0), (5, 1)\}$。$p$和$r$相容，公共延拓是$\{(0, 1), (3, 0), (5, 0)\}$。$q$和$r$不相容，因为在位置5上冲突。
2. 它不是稠密的，因为含四个元素的条件在其中没有延拓。它是预稠密的：至多含三个元素的条件都能延拓到恰含三个元素的条件，更大的条件则延拓了某个含三个元素的条件。其向下闭包是$\{p : |p| \ge 3\}$。
3. 设 $m < n$。序列 $0^m 1$ 和 $0^n 1$ 在第 $m$ 位不同，因此它们不相容。设 $s$ 为任意一个序列。若 $s = 0^n$，则 $s$ 是 $0^n 1$ 的前缀。若不然，令 $k$ 为 $s$ 中第一个 1 之前的零的个数。则 $0^k 1$ 是 $s$ 的前缀。所以 $s$ 与该集合中的某个元素相容。
4. 设$b$为无穷的。若$b \cap X$为无穷，则它是$b$在集合中的一个扩展。否则，$b \setminus X$为无穷，且它在集合中。因此该集合是稠密的。它是开集，因为$a$的任意子集保持$a$的性质。
:::

::: answer chk:fpos-generic
1. 有9个滤子。此处一个滤子$G$是有限的，因此它包含所有成员的一个公共扩张$p$，以及$G = \{q : p \le q\}$。这九个条件中的每一个都给出一个不同的滤子。具有两个值的四个条件构成一个稠密集。因此，一个通用滤子包含其中之一，且这些四个滤子满足所有的稠密集。存在4个通用滤子。
2. 两个问题都回答是。集合$\{p : |p| \ge 1000\}$在$M$中是稠密的，因此存在一个$q \in G$，其元素个数至少为1000。集合$q$的一个恰好包含1000个元素的子集比$q$弱，因此它属于$G$。在$M$中，连续1000个位置值为1的条件也构成一个稠密集。
3. 假设$G \cap D$是有限的。那么存在一个$r \in G$，对所有$d \in G \cap D$都有$r \le d$。令$D' = \{d \in D : r \not\le d\}$。这个集合属于$M$且在$G \cap D' = \emptyset$中。我们证明$D'$是稠密的，这导致矛盾。令$p \in \mathbb{P}$，设$q_1, q_2$是$p$的不可兼容扩展，取$d_1, d_2 \in D$满足$d_1 \le q_1$和$d_2 \le q_2$。若$r \le d_1$且$r \le d_2$，则$r$是$q_1$和$q_2$的公共扩展。这是不可能的，因此$d_1$或$d_2$属于$D'$。
:::

::: answer chk:fpos-what-it-does
1. 对每个$N$，满足对某个$n \ge N$有$p(n) = p(n + 1) = p(n + 2)$的条件$p$所构成的集合属于$M$。它是稠密的：取$n \ge N$大于$\operatorname{dom}(p)$中的所有元素，并添上三个相等的值。因此，对每个$N$，都存在这样的$n \ge N$。
2. 设$\alpha < \lambda$。则$\alpha + 1 < \lambda$。满足对某个$n$有$p(n) = \alpha$和$p(n + 1) = \alpha + 1$的$p$所构成的集合属于$M$，它是稠密的，因为我们可以取$n$大于$\operatorname{dom}(p)$中的所有元素。
3. 设 $N \in \omega$。具有 $p(\alpha, n) = p(\beta, n)$ 的 $p$ 组成的集合对于某个 $n \ge N$ 是在 $M$ 中。它是稠密的：取一个 $n \ge N$ 的列，使 $p$ 不决定任何东西，然后加入两个相等的值。
4. 不。由@prop:fpos-equivalent第3部分可知，$G$与$M$中的每个预稠遍集相交。
:::

::: answer chk:fpos-baire
1. $U_D$是所有至少有一个值为1的$x$的集合。这是$2^\omega$去掉常数序列为0的部分。它稠密，因为$D$是预稠密的。（集合$D$也是稠密的：我们可以在一个自由位置添加值1。）
2. 设$D = \{p : p(k) \ne a(k) \text{ for some } k \in \operatorname{dom}(p)\}$。若$x \ne a$，则$x$的一小段属于$D$。而$a$不属于任何满足$p \in D$的$N_p$。
3. 是的，函数$p = \{(0, 1), (1, 5), (2, 6)\}$是严格递增的，因此@thm:fpos-back-and-forth的第3部分结合$A = B = \mathbb{Q}$可得同构。第二个映射不存在：$0 < 1$，但取值为1和0。
:::

::: answer chk:fpos-completion
1. 第一个集合是正则开集，因为它的闭包是$[0, 1] \cup [2, 3]$。集合$\mathbb{R} \setminus \{0\}$的闭包是$\mathbb{R}$，所以$\neg \neg U = \mathbb{R}$。第三个集合$\neg \neg U = (0, 2) \cup (3, 4)$。
2. 正则开集是 $\emptyset$、$\{a\}$、$\{b\}$ 和 $\mathbb{P}$。该代数有 4 个元素，其原子为 $e(a) = \{a\}$ 和 $e(b) = \{b\}$。
3. 设 $b = \bigvee \{e(d) : d \in D\}$。则 $b \ne 1$当且仅当 $\neg b \ne 0$，即当且仅当 $e(p) \le \neg b$对某个 $p$成立。这说明了 $e(p) \wedge b = 0$。由无限并的法则可知，它等价于 $e(p) \wedge e(d) = 0$对所有 $d \in D$成立，即 $p \perp d$对所有 $d \in D$成立。存在这样的 $p$当且仅当 $D$不是预稠的。
4. 由@thm:fpos-completion的第2部分可知，$e(a) \le e(b)$说明对每个无限的$c \subseteq a$，$c \cap b$都是无穷的。若$a \setminus b$是有限的，则此结论成立。若$a \setminus b$是无限的，则对$c = a \setminus b$不成立。
:::

::: answer chk:fpos-embeddings
1. 一个是$q \restriction E = \{(0, 1), (4, 0)\}$，另一个是$\{(0, 1), (2, 0), (4, 0)\}$。每一个约简的扩展都是一个约简。
2. $j(0, 0, 2) = 11001$. 由$0101 = 0^1\, 1\, 0^1\, 1$得到$s = (1, 1)$。函数$\omega \to \omega$给出一个含有无穷多个 1 的数列。因此，只有有限个 1 的数列缺失了。
3. 设$q \in \mathbb{Q}$，取满足$i(p) \le q$的$p \in \mathbb{P}$。设$r$和$r'$是$p$的不相容扩张。则$i(r)$和$i(r')$不相容，且都低于$i(p) \le q$。
:::

::: answer chk:fpos-homogeneous
1. 公共位置是1和4。在位置1，自同构交换值1和0。在位置4，两个值都是0，因此那里没有变化。我们得到$i(p) = \{(0, 1), (1, 0), (4, 0)\}$和$i(q) = \{(1, 1), (4, 0), (5, 1)\}$。现在$i(p) \cup q$是一个条件。
2. 是的，唯一的不相容对是 $a, b$。将 $a$ 和 $b$ 互换的映射是一个自同构，它将 $a$ 映到 $b$。
3. 第一个是不变量。恰好$2^{|p|}$个条件弱于$p$或等于$p$，且自同构保持这个数量。第二个不是不变量：交换位置0和1是一个自同构，它将$\{(0, 0)\}$映射为$\{(1, 0)\}$。
:::

::: answer chk:fpos-computing
1. $19 = 2 \cdot 9 + 0 \cdot 3 + 1$. 所以，0 处的值为 0，1 处不受限制，2 处的值为 1。条件为$\{(0, 0), (2, 1)\}$。条件$\{(0, 1), (2, 0)\}$的数值是$2 \cdot 1 + 1 \cdot 9 = 11$。
2. $n(\mathbb{1}) = \emptyset$、$n(a) = \{b\}$和$n(b) = \{a\}$。交集是$\mathbb{P}$（零个集合的交集）、$\emptyset$、$\{b\}$和$\{a\}$。这些是四个正则开集。
3. 若$p_{k - 1}$的任何扩展都不在$D_k$中，则步骤2的搜索将经过无限多个条件而一无所获。
:::

## 练习题

::: solution exr:fpos-fn32-size
每个位置有三种情况：无值、值为0或值为1。因此共有$3^3 = 27$种情形。在$\operatorname{Fn}(n, k)$中，每个$n$位置有$k + 1$种情况，共$(k + 1)^n$种情形。
:::

::: solution exr:fpos-no-meet
设$\mathbb{P} = \{\mathbb{1}, a, b, c, d\}$，其中$c$和$d$均在$a$之下且在$b$之下，且除与$\mathbb{1}$可比较外，其余元素均不可比较。$a$和$b$的公共扩张是$c$和$d$。二者互不位于对方之下，因此不存在最大元。
:::

::: solution exr:fpos-even-size
设$p$为一个条件。若$|p|$为偶数，则$p$属于该集合。若$|p|$为奇数，则在自由位置添加一个值，得到一个元素个数为偶数的扩张。因此，该集合是稠密的。它不是开集：$\emptyset$属于该集合，而它的扩张$\{(0, 0)\}$不属于。
:::

::: solution exr:fpos-minimal-conditions
设$D$是稠密的，$m$是极小的。有某个$d \in D$扩张了$m$，因此$d = m$，并且$m \in D$。

设$p \in \mathbb{P}$。若$p$不是极小的，则取一个扩张$p_1 \ne p$。若$p_1$不是极小的，则取一个扩张$p_2 \ne p_1$，依此类推。没有任何条件会重复出现：若$p_i = p_j$且$i < j$，则$p_j \le p_{i + 1} \le p_i = p_j$，从而$p_{i + 1} = p_i$，这与选择相矛盾。由于$\mathbb{P}$是有限的，我们最终会得到一个位于$p$之下的极小条件。
:::

::: solution exr:fpos-minimal
*第一部分.* 集合$G = \{q : p \le q\}$包含$\mathbb{1}$，且向上封闭。任意两个元素有公共扩展$p \in G$。若$D$是稠密的，则某个$d \in D$扩展$p$。因此$d = p$，且$p \in G \cap D$。

*第二部分.* 设$G$为所有与$p$相容的$q$的集合。该集合包含$\mathbb{1}$，且是向上闭的。设$q, q' \in G$。取$p$与$q$的一个公共扩张$r$，以及$p$与$q'$的一个公共扩张$r'$。$r$和$r'$都扩展了$p$，因此由假设可知，它们有一个公共扩张$s$。则$s \le p$，所以$s \in G$，且$s$扩展了$q$和$q'$。若$D$是稠密的，则存在某个$d \in D$扩展了$p$，且$d \in G$。
:::

::: solution exr:fpos-no-full-generic
设$G$为一个滤子。它的成员两两相容，因此$g = \bigcup G$是一个函数。若$g$在某些$n$处无定义，则$G$遗漏了稠密集$\{p : n \in \operatorname{dom}(p)\}$。若$g$在每个$n$处都有定义，令$D$为那些与$g$在某处不同的条件的集合。它由@ex:fpos-dense可知是稠密的，而$G$遗漏了它，因为$G$的每个成员都是$g$的一部分。
:::

::: solution exr:fpos-values-on-set
这个集合是 $J$。对于 $j \in J$，设 $D_j = \{p : p(n) = j \text{ for some } n \in A \cap \operatorname{dom}(p)\}$。它属于 $M$，因为 $A \in M$。它是稠密的：$A$是无限的，而 $p$是有限的，因此存在某个 $n \in A$是自由的。所以 $G$与 $D_j$相交，且 $g$在 $A$上取值为 $j$。

对于$A \notin M$可能失效。修正$j_0 \in J$，并让$A = \{n : g(n) = j_0\}$成立。这个集合是无限的：对每个$N$，集合$\omega \setminus N \in M$的第一部分给出一个$n \ge N$，其具有$g(n) = j_0$。但$\{g(n) : n \in A\} = \{j_0\} \ne J$。根据第一部分，这个$A$不在$M$中。
:::

::: solution exr:fpos-infinitely-often
设 $k, N \in \omega$。对于某个 $n \ge N$，满足条件 $p$且 $p(n) = k$成立的，构成集合 $M$中的一个稠密集合，因为存在一个自由的 $n \ge N$。因此，对某个 $n \ge N$，有 $g(n) = k$。由于 $N$是任意数，$g$无限次取到值 $k$。

设 $f \in M$。对某个 $n \ge N$，满足 $p(n) > f(n)$的 $p$构成 $M$中的集合，因为 $f \in M$。它是稠密的：取一个自由的 $n \ge N$，并加上值 $f(n) + 1$。因此对每个 $N$，都存在一个 $n \ge N$，使得 $g(n) > f(n)$。
:::

::: solution exr:fpos-regular-union
$(0, 1)$和$(1, 2)$都是正则开集。它们的并集不是，正如@fig:fpos-regular-open的例子所示。它们的并是 $\neg \neg \bigl( (0, 1) \cup (1, 2) \bigr) = (0, 2)$。

如果$U$是稠密开集，则$\operatorname{int} \overline{U} = \operatorname{int} \mathbb{R} = \mathbb{R}$。因此$\mathbb{R}$是唯一的正则开集且稠密的开集。
:::

::: solution exr:fpos-separative-quotient
*第一部分.* $p$的每个扩展都与$p$相容，因此 $p \preceq p$。设 $p \preceq q \preceq q'$和 $r \le p$。则 $r$和$q$有公共扩展$t$。由于 $t \le q$，条件$t$和$q'$有公共扩展$u$。现在 $u \le t \le r$，所以$r$与$q'$相容。若 $p \le q$，则$p$的每个扩展都是$q$的扩展，因此与$q$相容。

*第二部分.* 由第一部分，$\approx$是等价关系。我们记 $[p]$为$p$的等价类。关系$[p] \le [q] \iff p \preceq q$不依赖于从其等价类中所选的$p$和$q$，因为$\preceq$是传递的。该关系是自反且传递的，且$[\mathbb{1}]$是最大的等价类。

我们断言：$[p] \perp [q]$当且仅当$p \perp q$。如果$r$是$p$和$q$的公共扩展，那么$[r]$是$[p]$和$[q]$的公共扩展。现在设$s \preceq p$和$s \preceq q$。由于$s$自身是其扩展，$s$和$p$有公共扩展$t$。由于$t \le s$，条件$t$和$q$有公共扩展$u$。因此$u \le p$且$u \le q$。

设 $[p] \not\le [q]$。则存在某个$r \le p$与$q$不相容。所以$[r] \le [p]$，且由该断言得$[r] \perp [q]$。这表明商是分离的。

*第三部分.* 由第一部分，这个映射保持序；由该断言，它保持不相容性。每个等价类都是一个值，因此对每个$[q]$，都存在一个$r$满足$[r] \le [q]$，例如$r = q$。
:::

::: solution exr:fpos-same-completion
设 $\mathbb{P}$为这两个偏序集之一。它是可数的且无原子的。由@thm:fpos-countable-atomless存在稠密嵌入$j: \omega^{<\omega} \to \mathbb{P}$。设$e: \mathbb{P} \to \operatorname{RO}(\mathbb{P})^+$为@thm:fpos-completion的映射。我们验证$f = e \circ j$的三个性质。

- 如果$s \le t$，那么$j(s) \le j(t)$和$f(s) \le f(t)$。
- 如果$s \perp t$，那么$j(s) \perp j(t)$和$f(s) \wedge f(t) = 0$。
- 对于$b \ne 0$，存在一个$p$满足$e(p) \le b$；并且存在一个$s$满足$j(s) \le p$。所以$f(s) \le b$。

由@thm:fpos-completion的第3部分，$\operatorname{RO}(\omega^{<\omega})$与$\operatorname{RO}(\mathbb{P})$同构。因此这两个偏序集都有一个与$\operatorname{RO}(\omega^{<\omega})$同构的完备化。这个证明对每个可数无原子偏序集都成立。
:::

::: solution exr:fpos-tree-branch
$G$中任意两个成员都相容，所以一个是另一个的初始段。因此$x = \bigcup G$是一个序列。

*它是无限的。* 设$s \in T$。在$s$的两个不相容的扩展中，至少有一个不同于$s$，因此更长。若重复这一步，就能得到任意长度的扩展。所以集合$\{s \in T : s \text{ has length at least } n\}$是稠密的。它属于$M$，且对每个$n$，$G$都与它相交。这也表明$x \restriction n$是$T$中某个成员的初始段，因此$x \restriction n \in T$。

*它是新的。* 假设$x \in M$。则$D$由所有不是$x$初始段的$s \in T$构成，属于$M$。它是稠密的，因为一个序列的两个不相容扩展不可能都是$x$的初始段。所以$G$有一个成员在$D$中。但$G$的每个成员都是$x$的初始段。
:::

::: solution exr:fpos-almost-disjoint
从$\omega$到$2^{<\omega}$的双射将无限集映为无限集，所以我们可以研究$2^{<\omega}$的无限子集。对$x \in 2^\omega$，令$A_x = \{x \restriction n : n \in \omega\}$。这是分支$x$上的节点集合，且它是无限的。令$x \ne y$，并令$m$为第一个满足$x(m) \ne y(m)$的位置。$A_x \cap A_y$中的序列长度至多为$m$。所以$A_x \cap A_y$是有限的，且$A_x \perp A_y$。集合$\{A_x : x \in 2^\omega\}$是一个反链，有$2^{\aleph_0} = \mathfrak{c}$个元素。
:::

::: solution exr:fpos-countable-dense-subset
设 $B = \operatorname{RO}(\mathbb{P})$。对于 $b \in B^+$，存在一个 $r \in \mathbb{P}$满足 $e(r) \le b$，且存在一个 $d \in D$满足 $d \le r$。因此 $e(d) \le b$。

*原子。* 设$S$为$B$的原子组成的集合。对原子$b$，有$b = e(d)$，其中$d \in D$。所以$S$是可数的。设$c = \bigvee S$。对$u \in B^+$，令$B_u = \{b \in B : b \le u\}$。这是以$u$为最大元、以$u \wedge \neg b$为补元的完备布尔代数。若$c \ne 0$且$\neg c \ne 0$，则映射$b \mapsto (b \wedge c, b \wedge \neg c)$是从$B$到$B_c \times B_{\neg c}$的同构，其逆映射为$(x, y) \mapsto x \vee y$。若$\neg c = 0$，则$B = B_c$。若$c = 0$，则$B = B_{\neg c}$。

*$c$以下的部分。* 设$c \ne 0$。我们把$b \le c$映到$\{s \in S : s \le b\}$，把$T \subseteq S$映到$\bigvee T$。两个映射都保持序。由无限并的法则，$b = b \wedge c = \bigvee \{b \wedge s : s \in S\}$，且$b \wedge s$是$s$或$0$，因为$s$是原子。所以$b = \bigvee \{s \in S : s \le b\}$。若$s \in S$不在$T$中，则对所有$t \in T$都有$s \wedge t = 0$，所以$s \wedge \bigvee T = 0$且$s \not\le \bigvee T$。因此两个映射互为逆映射，且$B_c \cong \mathcal{P}(S)$。

*$\neg c$以下的部分。* 设$\neg c \ne 0$。设$\mathbb{Q}$为满足$e(d) \le \neg c$的$d \in D$所构成的集合，其序为$\mathbb{P}$的序，并加入一个新的最大元$\mathbb{1}$。它是可数的。设$f(d) = e(d)$和$f(\mathbb{1}) = \neg c$。这个映射$f: \mathbb{Q} \to B_{\neg c}^+$具有@thm:fpos-completion的三个性质：

- 它保持了顺序。
- 设$d$和$d'$在$\mathbb{P}$中有公共扩展$r$，并取$d'' \in D$满足$d'' \le r$。则$e(d'') \le e(d) \le \neg c$，所以$d'' \in \mathbb{Q}$。因此，在$\mathbb{Q}$中不相容的条件在$\mathbb{P}$中也不相容，且它们的值之交为 0。
- 每个非零的$b \le \neg c$下方都有某个$e(d)$满足$d \in D$，且这个$d$属于$\mathbb{Q}$。

所以$B_{\neg c} \cong \operatorname{RO}(\mathbb{Q})$。我们证明$\mathbb{Q}$无原子。设$q \in \mathbb{Q}$。没有原子位于$\neg c$之下，所以存在$x$满足$0 < x < f(q)$。取$d_1, d_2 \in \mathbb{Q}$满足$e(d_1) \le x$和$e(d_2) \le f(q) \wedge \neg x$。它们不相容。它们位于$q$之下，因为$\mathbb{P}$是分离的，所以由$e(d_i) \le e(q)$得$d_i \le q$。由@exr:fpos-same-completion的解答，$\operatorname{RO}(\mathbb{Q}) \cong \operatorname{RO}(\operatorname{Fn}(\omega, 2))$。

*例子。* 偏序集$\{\mathbb{1}, a, b\}$在$a \perp b$下给出有两个原子的$\mathcal{P}(S)$。偏序集$\operatorname{Fn}(\omega, 2)$给出第二种情形。第三种情形：取最大元$\mathbb{1}$、一个条件$a$，以及$\operatorname{Fn}(\omega, 2)$的一个副本，其中每个条件都与$a$不相容。这里$S = \{e(a)\}$。
:::

::: solution exr:fpos-two-colors
设$\mathbb{P}$为所有有限严格递增函数$p$的集合，其定义域是$A$的一部分，值域为$B$，且对每个$a \in \operatorname{dom}(p)$，$a$与$p(a)$同色。序为$\supseteq$。

集合$D_a = \{p : a \in \operatorname{dom}(p)\}$是稠密的。设$p = \{(a_1, b_1), \dots, (a_n, b_n)\}$，其中$a_1 < \dots < a_n$，并设$a \notin \operatorname{dom}(p)$。若$a_i < a < a_{i + 1}$，则在$b_i$与$b_{i + 1}$之间有一个元素$b$，颜色为$a$。若$a < a_1$，则取$b' < b_1$，它存在是因为$B$没有端点。$b'$与$b_1$之间有一个元素$b$，颜色为$a$。情形$a > a_n$类似。若$n = 0$，则任取一个元素$b \in B$，颜色为$a$。所有情形都有$p \cup \{(a, b)\} \in D_a$。把$A$与$B$互换，集合$E_b = \{p : b \in \operatorname{ran}(p)\}$也是稠密的。

这些是可数多个稠密集。因此存在一个滤子$G$与它们全都相交，并且如同@thm:fpos-back-and-forth的证明中那样，函数$\bigcup G$是从$A$到$B$的同构。它保持颜色，因为它的每一对都在某个$p \in G$中。
:::

::: solution exr:fpos-stone
1. 设$a \ne 0$。集合$\{b : a \le b\}$是包含$a$的真滤子。非空链的真滤子之并仍是真滤子，因为$0$不在其中任何一个里。由佐恩引理，存在包含$a$的极大真滤子，而这就是超滤子。同样，每个真滤子都包含在某个超滤子中。所以@thm:bool-stone适用：$s$是单射，$s(a \wedge b) = s(a) \cap s(b)$、$s(a \vee b) = s(a) \cup s(b)$且$s(\neg a) = X \setminus s(a)$。
2. 我们有$s(1) = X$，并且有$s(a) \cap s(b) = s(a \wedge b)$。因此，集合$s(a)$构成一个拓扑的一个基。集合$s(a)$是开集。它的补集$s(\neg a)$也是开集，所以$s(a)$是闭集。
3. 一个集合$s(a)$是开集也是闭集，所以$\operatorname{int} \overline{s(a)} = s(a)$，且它是正则开集。对于$a \ne 0$，它不为空，由第1部分可知。如果$a \le b$，则$s(a) \subseteq s(b)$。如果$a$和$b$在$B^+$中相互矛盾，则$a \wedge b = 0$且$s(a) \cap s(b) = \emptyset$。一个非空的正则开集包含一个非空基集，因此它包含某个$s(a)$，且满足$a \ne 0$。
4. 考虑偏序集$\mathbb{P} = B^+$及其映射$e$到$\operatorname{RO}(\mathbb{P})$。恒等映射$f: B^+ \to B^+$具有性质@thm:fpos-completion的三个特征，且$B$是完备的。因此存在一个同构$h: \operatorname{RO}(\mathbb{P}) \to B$到$h(e(a)) = a$。由第3部分可知，映射$s: B^+ \to \operatorname{RO}(X)^+$也具有这些性质。因此存在一个同构$h': \operatorname{RO}(\mathbb{P}) \to \operatorname{RO}(X)$到$h'(e(a)) = s(a)$。现在$h' \circ h^{-1}$是从$B$到$\operatorname{RO}(X)$的同构，它将每个$a$映射为$s(a)$。我们在定理中取$C = B$时，使用了$B$是完备的事实。如果$B$不完整，则不存在这样的同构，因为$\operatorname{RO}(X)$总是完备的。
5. 设$W = \bigcup \{s(a) : a \in S\}$。由第4部分可知，$s$是从$B$到$\operatorname{RO}(X)$的一个同构，因此它保持上确界，并且有$s(\bigvee S) = \neg \neg W = \operatorname{int} \overline{W}$。所以$s(\bigvee S) \subseteq \overline{W}$。集合$s(\bigvee S)$包含$W$并且是闭的，因此它也包含$\overline{W}$。
:::

::: solution exr:fpos-maximal-antichains
第4.9节的程序列出了所有反链，并说明哪些是极大反链。取$\mathbb{P} = \operatorname{Fn}(3, 2)$，数一数各个反链的大小。

```go file=examples/F9/posets/posets.go region=sizes
_, sizes := P.CountAntichains()
count := map[int]int{}
for _, n := range sizes {
    count[n]++
}
```

有154个极大反链：

| 尺寸 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|---|
| 数字 | 1 | 3 | 12 | 33 | 50 | 42 | 12 | 1 |

最大的一组有8个元素。它由从3到2的函数组成，其中每个函数在三个位置上都取一个值。没有更大的反链：每个条件都至少属于这8个函数中的一个，且两个不相容的条件永远不会同时属于同一个函数。
:::

::: solution exr:fpos-lean
```lean
import Mathlib.Order.Ideal

open Order OrderDual

example {P : Type*} [Preorder P] (p : P) (D : ℕ → Set P)
    (dense : ∀ n q, ∃ d ∈ D n, d ≤ q) :
    ∃ G : Set P, p ∈ G ∧ (∀ q ∈ G, ∀ r, q ≤ r → r ∈ G) ∧
      (∀ q ∈ G, ∀ r ∈ G, ∃ s ∈ G, s ≤ q ∧ s ≤ r) ∧ ∀ n, ∃ d ∈ D n, d ∈ G := by
  let C (n : ℕ) : Cofinal Pᵒᵈ :=
    ⟨ofDual ⁻¹' D n, fun q => dense n (ofDual q)⟩
  let I := idealOfCofinals (toDual p) C
  refine ⟨toDual ⁻¹' I, mem_idealOfCofinals _ C, ?_, ?_, ?_⟩
  · exact fun q hq r hqr => I.lower (toDual_le_toDual.2 hqr) hq
  · exact fun q hq r hr => I.directed (toDual q) hq (toDual r) hr
  · exact fun n => cofinal_meets_idealOfCofinals _ C n
```

类型`Pᵒᵈ`是带反序的`P`。`P`的一个稠密集是其中的余终集，其中的一个理想则是`P`上的滤子。集合`C n`是稠密集`D n`，在`Pᵒᵈ`中来看，而`I`是 Mathlib 由`p`和这些集合构造出的理想。目标的四个部分都是关于这个理想的事实：它包含`p`，它在某一方向上封闭，任意两个成员在其中有上界，并且它与每个`C n`相交。不需要该偏序集的最大元：因为`G`向上封闭且包含`p`，所以它包含每个高于`p`的条件。
:::
