---
title: 答案与解法
---

## 自我检测

::: answer chk:salg-algebras
1. 第一个族是代数：它是由$\{1\}$和$\{2, 3, 4\}$这两个单元的所有并组成的族。第二个不是，因为缺少$\{1\}$的补集$\{2, 3, 4\}$。
2. 对于$E_1, E_2, \dots \in \mathcal{A}$，集合$A_n = E_1 \cup \dots \cup E_n$处于$\mathcal{A}$中且不断增大，其并集与$E_n$相同。
3. 这是一个代数：取补集会把有限集与余有限集互换；两个有限集的并仍是有限集；与余有限集的并仍是余有限集。它不是σ-代数：偶数集是集合$\{2n\}$的并，而偶数集既不是有限集，也不是余有限集。
:::

::: answer chk:salg-generated
1. 原子是$\{1\}$、$\{2\}$、$\{3\}$和$\{4, 5\}$，所以$\sigma(\{A, B\})$有$2^4 = 16$个成员。
2. 单点集属于由可数集和余可数集构成的σ-代数$\mathcal{C}$，因此$\sigma(\text{points}) \subseteq \mathcal{C}$。每个可数集都是若干单点集的可数并，每个余可数集都是某个可数集的补集，因此$\mathcal{C} \subseteq \sigma(\text{points})$。区间$[0, 1]$是博雷尔集，但不在$\mathcal{C}$中。
3. 半直线$(x, \infty)$是开集，因此是博雷尔集。它们的补集是半直线$(-\infty, x]$，其中$x$取有理数，由@prop:salg-borel-generators可知，这些集合生成$\mathcal{B}(\mathbb{R})$。
:::

::: answer chk:salg-measures
1. $\mu(\{a, b, c\}) = 0.55$，$\mu(\{c, d, e\}) = 0.60$以及它们的并集是$X$，测度为$1$。交集是$\{c\}$，测度为$0.15$，且$1 + 0.15 = 0.55 + 0.60$。
2. $\mu([0, 1]) = 5$，$\mu((0, 1)) = 0$和$\mu(\{1, 2, 3\}) = 3$。
3. $\mu(A_n) = n$增加到$\infty = \mu(\mathbb{N})$。
:::

::: answer chk:salg-complete
1. 零测集是不包含$0$的博雷尔集。命题$x^2 > 0$只在$0$处不成立，而$\{0\}$不是零测集，因此它不$\mu$-几乎处处成立。命题$x^2 \ge 0$处处成立，因此它$\mu$-几乎处处成立。
2. 零测集是$\{1, 2\}$，所以$\overline{\mathcal{A}}$有$8$个集合：$\emptyset$、$\{1\}$、$\{2\}$、$\{1, 2\}$、$\{3, 4\}$、$\{1, 3, 4\}$、$\{2, 3, 4\}$和$X$。
3. 如果空间是完备的，每个包含在零测集中的$N$都属于$\mathcal{A}$，因此$A \cup N \in \mathcal{A}$。反过来，如果$\overline{\mathcal{A}} = \mathcal{A}$，那么零测集的子集$N$是$\emptyset \cup N \in \mathcal{A}$。
:::

::: answer chk:salg-pi-lambda
1. 否：两个不相交的区间在$\emptyset$处相交，而这不是一个满足$a \le b$的区间$[a, b]$。加上$\emptyset$后，这个族是π系统。
2. $\{\emptyset, X, \{1, 2\}, \{3, 4\}, \{1, 3\}, \{2, 4\}\}$。它不是σ-代数，因为缺少$\{1, 2\} \cap \{1, 3\} = \{1\}$。
3. 由德摩根定律，$E \cap F = (E^c \cup F^c)^c$，所以它是π系统，于是@lem:salg-pi-dynkin适用。
:::

::: answer chk:salg-uniqueness
1. 半直线$[x, \infty)$构成π系统，因为$[x, \infty) \cap [y, \infty) = [\max(x, y), \infty)$。它们的补集$(-\infty, x)$给出$(-\infty, x] = \bigcap_n (-\infty, x + \frac1n)$，所以它们由@prop:salg-borel-generators生成$\mathcal{B}(\mathbb{R})$。由于$\mu(\mathbb{R}) = \nu(\mathbb{R}) = 1$，由@thm:salg-uniqueness可得$\mu = \nu$。
2. 计数测度与两倍计数测度：当$a < b$时，两者都给每个开区间$(a, b)$赋予$\infty$，而给$\emptyset$赋予$0$。
3. 集合$(a - \frac1n, a]$递减到$\{a\}$，且测度有限，因此$\mu(\{a\}) = \lim_n \left(F(a) - F(a - \frac1n)\right) = F(a) - F(a^-)$，即$F$在$a$处的跳跃。
:::

## 练习题

::: solution exr:salg-two-sets
原子是$\{1, 2\} = A \setminus B$、$\{3\} = A \cap B$、$\{4\} = B \setminus A$和$\{5\}$。$16$个并是$\emptyset$、$\{1, 2\}$、$\{3\}$、$\{4\}$、$\{5\}$、$\{1, 2, 3\}$、$\{1, 2, 4\}$、$\{1, 2, 5\}$、$\{3, 4\}$、$\{3, 5\}$、$\{4, 5\}$、$\{1, 2, 3, 4\}$、$\{1, 2, 3, 5\}$、$\{1, 2, 4, 5\}$、$\{3, 4, 5\}$和$X$。集合$\{1\}$不是其中的成员，而$\{1, 2, 5\}$是。
:::

::: solution exr:salg-which-families
1. 它是π系统，因为$\{1\} \cap \{2\} = \emptyset$。它不是 Dynkin 系统，也不是代数，因为缺少$X$。
2. 不是 π-系统：缺少 $\{2, 3, 4\} \cap \{1, 2\} = \{2\}$。不是 Dynkin 系统：$\{1\}$ 和 $\{3, 4\}$ 互不相交，且它们的并集 $\{1, 3, 4\}$ 缺失。因此不是代数。
3. 这是 Dynkin 系统：它包含$X$及补集，唯一互不相交的两两组合是一个集合与它的补集，以及涉及$\emptyset$的组合。它不是π系统，因为缺少$\{1, 2\} \cap \{1, 3\} = \{1\}$，所以也不是代数。
4. 这些是单元$\{1\}$、$\{2\}$和$\{3, 4\}$的$8$个并，所以这个族是σ-代数，并且三个单元都在其中。
:::

::: solution exr:salg-three-sets
1. $\mu(C) = 0.9 - 0.2 - 0.3 = 0.4$ 和 $\mu(A \cup C) = 0.6$。
2. 由@prop:salg-subadditive的第2部分，$\mu(A \cup B \cup C) = \mu(A \cup B) + \mu(C) - \mu((A \cap C) \cup (B \cap C))$。对$\mu(A \cup B)$和$\mu((A \cap C) \cup (B \cap C))$应用同一规则，它们的交项是$\mu(A \cap B \cap C)$，然后合并各项。
:::

::: solution exr:salg-generators
1. 紧集是闭集，因此是博雷尔集。每个$[a, b]$都是紧集，且$(a, b) = \bigcup_n [a + \frac1n, b - \frac1n]$，所以开区间属于由紧集生成的σ-代数。应用@prop:salg-borel-generators的第1部分。
2. 每一个$[a, b) = \bigcap_n (a - \frac1n, b)$都是一个博雷尔集。对于有理数$a < b$、$(a, b) = \bigcup_n [a + \frac1n, b)$，当$n$足够大时，它是若干个端点为有理数的区间可数并。对端点为有理数的@prop:salg-borel-generators应用。

开圆盘是开集。设$U \subseteq \mathbb{R}^2$是开集，$x \in U$，$B(x, r) \subseteq U$。取一个坐标为有理数的点$q$，且$|x - q| < \frac r3$，再取有理数$s$，使$\frac r3 < s < \frac{2r}3$。那么$x \in B(q, s)$，并且对$y \in B(q, s)$有$|y - x| < s + \frac r3 < r$，所以$B(q, s) \subseteq U$。因此$U$是中心为有理数且半径为有理数的全体圆盘之并，这些圆盘都在$U$内；这样的圆盘可数多个。
:::

::: solution exr:salg-finite-or-uncountable
1. 如果 $\mathcal{A}$ 中有无穷多个成员包含在 $E$ 中，就称 $E \in \mathcal{A}$ 为“大集”。显然，$X$ 是大集。设 $E$ 是大集。取 $G \in \mathcal{A}$，满足 $G \subseteq E$、$G \ne \emptyset$ 和 $G \ne E$。每个满足 $F \subseteq E$ 的成员都可以写成 $(F \cap G) \cup (F \cap (E \setminus G))$。因此，假如 $G$ 和 $E \setminus G$ 各自只包含有限多个成员，$E$ 也只能包含有限多个成员。可见两者中至少有一个大集。把它记为 $E_1$，另一个记为 $A_1$，后者非空。用 $E_1$ 代替 $X$ 重复这一步，就得到 $A_2 \subseteq E_1$ 和大集 $E_2 \subseteq E_1$。如此继续下去。每个 $A_{n+1}$ 都包含在 $E_n$ 中，而这个集合与 $A_1, \dots, A_n$ 都不相交。
2. 对于每个集合$S \subseteq \mathbb{N}$，并集$\bigcup_{n \in S} A_n$属于$\mathcal{A}$，且不同的集合$S$给出不同的并集，因为$A_n$互不相交且非空。所以$\mathcal{A}$的元素个数至少与$\mathcal{P}(\mathbb{N})$是不可数的（@cor:card-power-nat-uncountable).
:::

::: solution exr:salg-finitely-additive
1. 如果$E$和$F$互不相交且都有限，则它们的并集有限，且为$0 = 0 + 0$。如果其中一个无限，则并集无限，且为$\infty = \infty$。但$\mathbb{N}$是集合$\{n\}$与$\mu(\mathbb{N}) = \infty \ne 0 = \sum_n \mu(\{n\})$的不相交并。
2. 两个余有限集相交，因为它们的交集仍是余有限集。因此，在两个不相交的集合中，至多有一个是余有限的，且$\nu(E \cup F) = \nu(E) + \nu(F)$在每种情况下成立。但$\nu(\mathbb{N}) = 1$和$\sum_n \nu(\{n\}) = 0$，尽管$\mathbb{N}$和所有$\{n\}$都是代数的成员。
:::

::: solution exr:salg-countable-measure
空集是可数的，所以 $\mu(\emptyset) = 0$。设 $E_n$为互不相交的成员。两个共可数集有交集，因为 $\mathbb{R}$是不可数的，所以至多一个 $E_n$是共可数的。若都不是，则并集是可数的，两边都是 $0$。若 $E_m$是共可数的，则并集是共可数的，两边都是 $1$。该测度是完备的：零集是可数集，其子集也是可数的，因此属于测度空间。
:::

::: solution exr:salg-dirac-completion
空集是不包含 $0$ 的贝劳集。设 $S$ 是一个非贝劳集，则 $S \setminus \{0\}$ 也不是贝劳集，否则 $S$ 将是两个贝劳集的并集。它包含在空集 $\mathbb{R} \setminus \{0\}$ 中，因此 $\mu$ 不是完备的。在完备化后，每个 $E$ 与 $0 \notin E$ 是 $\emptyset \cup E$ 与 $E \subseteq \mathbb{R} \setminus \{0\}$，测度为 $0$，每个 $E$ 与 $0 \in E$ 是 $\{0\} \cup (E \setminus \{0\})$，测度为 $\delta_0(\{0\}) = 1$。因此 $\overline{\mathcal{A}} = \mathcal{P}(\mathbb{R})$ 和 $\bar\mu = \delta_0$。
:::

::: solution exr:salg-restriction
1. $\mu_E(\emptyset) = 0$，且如果$A_n$互不相交，那么$A_n \cap E$也互不相交，其并集为$\left(\bigcup_n A_n\right) \cap E$。
2. $E = X \cap E$；$A \cap E$在$E$中的补集是$A^c \cap E$；且$\bigcup_n (A_n \cap E) = \left(\bigcup_n A_n\right) \cap E$。每一个$A \cap E$都在$\mathcal{A}$中，一个成员$B \subseteq E$是$B \cap E$。
3. 若$X = \bigcup_n X_n$与$\mu(X_n) < \infty$，则$Y_n = X_1 \cup \dots \cup X_n$增至$X$，且$\mu(Y_n) \le \sum_{k \le n} \mu(X_k) < \infty$。其逆命题由@def:salg-measure成立，因为增大集是特例。
:::

::: solution exr:salg-compute
一次包含$10\,000$次试验的试验得到这些平均值：

| $m$ | 原子的平均数量 | $2^m (1 - (1 - 2^{-m})^{10})$ | 与 $10$ 个原子共享 |
| --- | --- | --- | --- |
| $1$ | $1.998$ | $1.998$ | $0$ |
| $2$ | $3.766$ | $3.775$ | $0$ |
| $3$ | $5.897$ | $5.895$ | $0$ |
| $4$ | $7.590$ | $7.609$ | $0.026$ |
| $5$ | $8.701$ | $8.705$ | $0.203$ |
| $6$ | $9.328$ | $9.325$ | $0.481$ |

每个点得到一个由$m$个答案组成的随机词，它是$2^m$个词之一，每个词的可能性相同。原子就是某些点得到的词。某个给定的词没有被全部$10$个点得到的概率是$(1 - 2^{-m})^{10}$，对全部$2^m$个词求和，就得到期望的原子数。当这$10$个点得到$10$个不同的词时，σ-代数就是整个幂集；对于$m = 6$，这种情况的概率是$\frac{64 \cdot 63 \cdots 55}{64^{10}} \approx 0.477$。当$m \le 3$时，至多有$8$个词，所以原子的个数永远不会是$10$。
:::

::: solution exr:salg-lean
第一部分是`Measure.dirac_apply_of_mem`，无需可测性。第二部分中，`Measure.dirac_apply'`将$\delta_a(s)$表示为$s$在$a$处的指示函数，当$s$可测时成立。第三部分是`tendsto_measure_iUnion_atTop`；Mathlib 对所有集合都证明了它，不仅限于可测集，因为它基于外测度进行推导。代码经 Lean 4.36.0 和 Mathlib 验证。

```lean
import Mathlib

open MeasureTheory Set Filter Topology

theorem dirac_of_mem {α : Type*} [MeasurableSpace α] {a : α} {s : Set α} (h : a ∈ s) :
    Measure.dirac a s = 1 :=
  Measure.dirac_apply_of_mem h

theorem dirac_of_not_mem {α : Type*} [MeasurableSpace α] {a : α} {s : Set α}
    (hs : MeasurableSet s) (h : a ∉ s) : Measure.dirac a s = 0 := by
  rw [Measure.dirac_apply' a hs, Set.indicator_of_notMem h]

theorem from_below {α : Type*} [MeasurableSpace α] (μ : Measure α) (A : ℕ → Set α)
    (hA : Monotone A) : Tendsto (fun n => μ (A n)) atTop (𝓝 (μ (⋃ n, A n))) :=
  tendsto_measure_iUnion_atTop hA
```
:::

::: solution exr:salg-limits-of-sets
1. 集合$B_n = \bigcap_{k \ge n} E_k$增加到$\liminf E_n$和$\mu(B_n) \le \inf_{k \ge n} \mu(E_k)$。由@thm:salg-continuity得$\mu(\liminf E_n) = \lim_n \mu(B_n) \le \lim_n \inf_{k \ge n} \mu(E_k) = \liminf \mu(E_n)$。
2. 集合$C_n = \bigcup_{k \ge n} E_k$递减至$\limsup E_n$，具有有限测度，且$\mu(C_n) \ge \sup_{k \ge n} \mu(E_k)$。@thm:salg-continuity的第二部分给出了该结论。对于定义在$\mathbb{N}$和$E_n = \{n\}$上的计数测度，每个点仅属于一个$E_n$，因此$\limsup E_n = \emptyset$，而$\mu(E_n) = 1$。
3. 对于每一个$n$，$\mu(\limsup E_n) \le \mu(C_n) \le \sum_{k \ge n} \mu(E_k)$，由@prop:salg-subadditive，且收敛级数的余项趋于$0$。
:::

::: solution exr:salg-completion-sandwich
若$E = A \cup N$与$N \subseteq Z$及$\mu(Z) = 0$，取$B = A \cup Z$；然后$A \subseteq E \subseteq B$与$B \setminus A \subseteq Z$。反之，若$A \subseteq E \subseteq B$与$\mu(B \setminus A) = 0$，则$E = A \cup (E \setminus A)$与$E \setminus A \subseteq B \setminus A$。在两种情况下，$\bar\mu(E) = \mu(A)$与$\mu(B) = \mu(A) + \mu(B \setminus A) = \mu(A)$。
:::

::: solution exr:salg-monotone-class
1. 对于单调类$\mathcal{M}$中的成员$E_1, E_2, \dots$，集合$E_1 \cup \dots \cup E_n$属于该类且单调递增，因此其并集$\bigcup_n E_n$也是成员。
2. 集合族 $A$ 与 $A^c \in \mathcal{M}$ 构成一个单调类，因为补集将递增序列变为递减序列，且该族包含 $\mathcal{A}_0$。因此它包含 $\mathcal{M}$，而 $\mathcal{M}$ 在补集下封闭。步骤1：对于 $B \in \mathcal{A}_0$，集合 $A$ 与 $A \cap B \in \mathcal{M}$ 构成一个单调类，因为 $\left(\bigcup_n A_n\right) \cap B = \bigcup_n (A_n \cap B)$，同样地，对于交集也成立。它包含 $\mathcal{A}_0$，因此也包含 $\mathcal{M}$。步骤2：对于 $A \in \mathcal{M}$，集合 $C$ 与 $C \cap A \in \mathcal{M}$ 构成一个单调类，由步骤1可知它包含 $\mathcal{A}_0$，因此也包含 $\mathcal{M}$。所以 $\mathcal{M}$ 在交集和补集下封闭，且包含 $X \in \mathcal{A}_0 \subseteq \mathcal{M}$，因此它是一个代数。
3. 由第1和第2部分可知，$\mathcal{M}$是一个包含$\mathcal{A}_0$的σ-代数，因此$\sigma(\mathcal{A}_0) \subseteq \mathcal{M}$。σ-代数是单调类，所以$\mathcal{M} \subseteq \sigma(\mathcal{A}_0)$。
:::

::: solution exr:salg-four-points
1. 让$\mu$对应每一个点$\frac14$，并对应$\nu = \frac12 \delta_1 + \frac12 \delta_4$。两者都给出$\frac12$到$\{1, 2\}$和到$\{1, 3\}$，并给出$\mu(\{1\}) = \frac14 \ne \frac12 = \nu(\{1\})$。两个集合的原子是四个点，因此它们生成$\mathcal{P}(X)$。
2. 族$\{\{1, 2\}, \{1, 3\}, \{1\}\}$是一个π-系统，总质量都是$1$。应用@thm:salg-uniqueness。
3. 每一组$(a, b] \cap \mathbb{Q}$带$a < b$都是无限集，因此两种测度都赋予它$\infty$。两个这样的集合的交集要么是相同形式的集合，要么是$\emptyset$。每个点$\{q\} = \bigcap_n (q - \frac1n, q] \cap \mathbb{Q}$都在生成的σ-代数中，每个$\mathbb{Q}$的子集也都在其中，因为它是可数个点的并集。但$\mu(\{0\}) = 1 \ne 2 = \nu(\{0\})$。失败的假设是关于集合$X_n$的那个：没有一个π-系统中的集合具有有限测度。
:::

::: solution exr:salg-translation
1. 区间$(0, 1]$是$q$的平移$(0, \frac1q] + \frac jq$、$j = 0, \dots, q - 1$的不相交并，因此$1 = q \, \mu((0, \frac1q])$。对于有理数$a < b$，写成$b - a = \frac pq$；则$(a, b]$是$p$的平移$(0, \frac1q] + a + \frac jq$、$j = 0, \dots, p - 1$的不相交并。
2. 设$a < b$为实数，取有理数$a_m \downarrow a$和$b_n \downarrow b$。对固定的$n$，区间$(a_m, b_n]$递增至$(a, b_n]$，因此$\mu((a, b_n]) = \lim_m (b_n - a_m) = b_n - a$。区间$(a, b_n]$递减至$(a, b]$且测度有限，因此$\mu((a, b]) = \lim_n (b_n - a) = b - a$。
3. 两种这样的测度在所有$(a, b]$上值有限且一致，因此由@cor:salg-line可知它们相等。
:::

::: solution exr:salg-borel-1898
设$\mathcal{B}_0$为包含$[0, 1]$中区间且对两个运算封闭的最小家族。它包含$[0, 1]$，其补集$[0, 1] \setminus E$是允许类型的差，因此$\mathcal{B}_0$是定义在$[0, 1]$上的Dynkin系统。区间与$\emptyset$构成一个π-系统，生成$\mathcal{B}([0, 1])$，故$\mathcal{B}([0, 1]) \subseteq \mathcal{B}_0$由@thm:salg-pi-lambda得出。反之，$\mathcal{B}([0, 1])$包含区间且对两个运算封闭，因此$\mathcal{B}_0 \subseteq \mathcal{B}([0, 1])$。博雷尔仍需证明他的规则为每个集合赋予唯一值：一个集合可能通过多种途径到达，而该值必须与路径无关，且不能为负。讲座未给出这一结论的完整证明。由@thm:salg-uniqueness可知这样的值至多有一个，第三章在勒贝格工作的基础上表明，确实存在一个这样的值。
:::

::: solution exr:salg-dynkin-1961
设$\mathcal{L}$包含$X$，且对真差和递增并封闭。则$E^c = X \setminus E \in \mathcal{L}$。若$E$与$F$是互不相交的成员，则$E \subseteq F^c$，因此$F^c \setminus E \in \mathcal{L}$，其补集$E \cup F$属于$\mathcal{L}$。由归纳法，有限个互不相交成员之并属于该族，可数个互不相交成员之并则是其有限部分之并的递增并。所以$\mathcal{L}$是一个Dynkin系统。反之，Dynkin系统对真差封闭，如前@lem:salg-pi-dynkin所述；而递增并$\bigcup_n A_n$是$A_1$与真差$A_{n+1} \setminus A_n$的不相交并。用Dynkin的话说，该定理是：若π-系统$\mathcal{P}$包含在这样的系统$\mathcal{L}$中，则$\sigma(\mathcal{P}) \subseteq \mathcal{L}$。@thm:salg-pi-lambda的证明同样成立：在第一步中，$A^c \cap B = B \setminus (A \cap B)$是一个真差，而集合$A_n$的递增并给出集合$A_n \cap B$的递增并。
:::
