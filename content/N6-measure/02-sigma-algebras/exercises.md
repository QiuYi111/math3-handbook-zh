---
title: 练习
---

::: exercise exr:salg-two-sets {level=1}
设 $X = \{1, 2, 3, 4, 5\}$，$A = \{1, 2, 3\}$ 和 $B = \{3, 4\}$。求 $\{A, B\}$ 的原子，并列出 $\sigma(\{A, B\})$ 的所有成员。$\{1\}$ 是成员吗？$\{1, 2, 5\}$ 是成员吗？
:::

::: exercise exr:salg-which-families {level=1}
设 $X = \{1, 2, 3, 4\}$。对每一类，说明它是否是 π-系统、Dynkin 系统或代数。

1. $\{\emptyset, \{1\}, \{2\}, \{1, 2\}\}$.
2. $\{\emptyset, X, \{1\}, \{2, 3, 4\}, \{1, 2\}, \{3, 4\}\}$.
3. $\{\emptyset, X, \{1, 2\}, \{3, 4\}, \{1, 3\}, \{2, 4\}\}$.
4. $\{\emptyset, X, \{1\}, \{2\}, \{1, 2\}, \{3, 4\}, \{2, 3, 4\}, \{1, 3, 4\}\}$.
:::

::: exercise exr:salg-three-sets {level=1}
设$\mu$为一个测度，$A$、$B$、$C$为可测集。

1. 如果$A$、$B$、$C$互不相交，且$\mu(A) = 0.2$、$\mu(B) = 0.3$、$\mu(A \cup B \cup C) = 0.9$，求$\mu(C)$和$\mu(A \cup C)$。
2. 若所有值均为有限值，则$\mu(A \cup B \cup C) = \mu(A) + \mu(B) + \mu(C) - \mu(A \cap B) - \mu(A \cap C) - \mu(B \cap C) + \mu(A \cap B \cap C)$。
:::

::: exercise exr:salg-generators {level=2}
证明每一族都生成$\mathcal{B}(\mathbb{R})$：

1. 紧集；
2. 区间$[a, b)$，其中$a < b$。

证明开圆盘生成$\mathcal{B}(\mathbb{R}^2)$。
:::

::: exercise exr:salg-finite-or-uncountable {level=2}
设$\mathcal{A}$是定义在$X$上的无穷σ-代数。

1. 证明在$\mathcal{A}$中存在非空且互不相交的集合序列$A_1, A_2, \dots$。（如果某个$E \in \mathcal{A}$满足$\{F \in \mathcal{A} : F \subseteq E\}$是无限的，就把$E$分成两个非空部分，其中一部分仍有无穷多个元素。）
2. 推出$\mathcal{A}$是不可数的。因此，σ-代数要么是有限的，要么是不可数的，不存在恰好有$\aleph_0$个成员的σ-代数。
:::

::: exercise exr:salg-finitely-additive {level=2}
1. 在$\mathcal{P}(\mathbb{N})$上，对有限$E$定义$\mu(E) = 0$，对无限$E$定义$\mu(E) = \infty$。证明$\mu$是有限可加的，但不是测度。
2. 在由$\mathbb{N}$的有限集及其补集构成的代数上，若$E$是有限集，令$\nu(E) = 0$；若$E$是余有限集，令$\nu(E) = 1$。证明$\nu$是有限可加的，但不是可数可加的。
:::

::: exercise exr:salg-countable-measure {level=2}
设$\mathcal{A}$为$\mathbb{R}$（@ex:salg-examples）中可数集与余可数集构成的σ-代数。若$E$可数，则定义$\mu(E) = 0$；若$E^c$可数，则定义$\mu(E) = 1$。证明$\mu$是一个测度。它是否完备？
:::

::: exercise exr:salg-dirac-completion {level=2}
设$\mu = \delta_0$定义在$\mathcal{B}(\mathbb{R})$上。描述$\mu$的零测集，证明$\mu$不完备，并证明其完备化是$\mathbb{R}$所有子集上的$\delta_0$。可假设$\mathbb{R}$有一个子集不是博雷尔集。
:::

::: exercise exr:salg-restriction {level=2}
设$(X, \mathcal{A}, \mu)$为一个测度空间，$E \in \mathcal{A}$。

1. 证明 $\mu_E(A) = \mu(A \cap E)$ 是 $\mathcal{A}$ 上的一个测度。
2. 证明$\mathcal{A}_E = \{A \cap E : A \in \mathcal{A}\}$是$E$上的σ-代数，并且它由$\mathcal{A}$中位于$E$内的元素组成。
3. 证明$\mu$是σ-有限的，当且仅当$X$是可数多个递增集合$X_n \in \mathcal{A}$的并，且每个$\mu(X_n) < \infty$。
:::

::: exercise exr:salg-compute {level=2 compute=true}
使用`examples/N6/sigma`包中的@alg:salg-generate，或编写自己的程序。随机选择$m$个$X = \{0, \dots, 9\}$的子集，每个点被放入每个集合的概率为$\frac12$。

1. 对于$m = 1, \dots, 6$，求$10\,000$次试验中的原子数的平均值。
2. 证明原子的期望数量为$2^m \left(1 - (1 - 2^{-m})^{10}\right)$，并进行比较。
3. 对于$m = 6$，在随机生成的家族中，有多少比例是$\sigma$等于整个幂集？
:::

::: exercise exr:salg-lean {level=2 lean=true}
在 Lean 中使用 Mathlib，`Measure.dirac a`是可测空间上的狄拉克测度$\delta_a$。证明：

1. `Measure.dirac a s = 1` 当且仅当 `a ∈ s`，对每个集合 `s`；
2. `Measure.dirac a s = 0` 在 `s` 可测且 `a ∉ s` 的情况下；
3. 证明@thm:salg-continuity的第 1 部分：对测度`μ`和递增集合序列`A : ℕ → Set α`，用`Filter.Tendsto`表述这一结论。
:::

::: exercise exr:salg-limits-of-sets {level=3}
设$(X, \mathcal{A}, \mu)$为一个测度空间，$E_1, E_2, \dots \in \mathcal{A}$。定义$\limsup E_n = \bigcap_n \bigcup_{k \ge n} E_k$和$\liminf E_n = \bigcup_n \bigcap_{k \ge n} E_k$。

1. 证明 $\mu(\liminf E_n) \le \liminf \mu(E_n)$。
2. 若$\mu(X) < \infty$，证明$\limsup \mu(E_n) \le \mu(\limsup E_n)$。举一个$\mu(X) = \infty$的反例，说明该结论不成立。
3. 若$\sum_n \mu(E_n) < \infty$，证明$\mu(\limsup E_n) = 0$：几乎每个点只属于有限多个$E_n$。
:::

::: exercise exr:salg-completion-sandwich {level=3}
设$(X, \mathcal{A}, \mu)$为一个测度空间，并设$(X, \overline{\mathcal{A}}, \bar\mu)$为其完备化。证明$E \in \overline{\mathcal{A}}$当且仅当存在$A, B \in \mathcal{A}$，使得$A \subseteq E \subseteq B$且$\mu(B \setminus A) = 0$，且此时$\bar\mu(E) = \mu(A) = \mu(B)$成立。
:::

::: exercise exr:salg-monotone-class {level=3}
集合$X$的一族子集$\mathcal{M}$称为单调类，如果它包含其中每个递增序列的并，也包含其中每个递减序列的交。设$\mathcal{A}_0$是$X$上的代数。

1. 证明：若单调类是代数，则它是 σ-代数。
2. 设$\mathcal{M}$是包含$\mathcal{A}_0$的最小单调类。用@thm:salg-pi-lambda的两步证明，说明$\mathcal{M}$是一个代数。
3. 得出 $\mathcal{M} = \sigma(\mathcal{A}_0)$。这是单调类定理。
:::

::: exercise exr:salg-four-points {level=3}
设 $X = \{1, 2, 3, 4\}$。

1. 找出$\mathcal{P}(X)$上两个不同的概率测度，它们在$\{1, 2\}$和$\{1, 3\}$上取值相同。这两个集合是否生成$\mathcal{P}(X)$？
2. 证明两个概率测度在$\{1, 2\}$、$\{1, 3\}$和$\{1\}$上一致时相等。
3. 设$\mu$和$\nu$分别是$\mathcal{P}(\mathbb{Q})$上的计数测度和计数测度的两倍。证明它们在由$(a, b] \cap \mathbb{Q}$（其中$a < b$）构成的π-系统上一致；该π-系统生成$\mathcal{P}(\mathbb{Q})$。@prop:salg-sigma-finite-uniqueness的哪个假设不成立？
:::

::: exercise exr:salg-translation {level=3}
设$\mu$是$\mathcal{B}(\mathbb{R})$上的测度，满足$\mu((0, 1]) = 1$，且具有平移不变性：对所有博雷尔集$B$和$x \in \mathbb{R}$，有$\mu(B + x) = \mu(B)$。

1. 证明对所有整数$q \ge 1$，都有$\mu((0, \frac1q]) = \frac1q$；并对有理数$a < b$，都有$\mu((a, b]) = b - a$。
2. 利用@thm:salg-continuity，证明对所有$a < b$都有$\mu((a, b]) = b - a$。
3. 可得这样的测度至多有一个。
:::

::: exercise exr:salg-borel-1898 {level=4 source=borel1898}
Borel 在 1898 年的讲座中说明了$[0, 1]$中哪些集合他要赋予测度。它们是区间，以及从区间出发经过两种运算得到的集合。第一种是可数多个两两不交集合的并，其测度为各集合测度之和。第二种是两个集合的差$E \setminus F$，其中$F \subseteq E$，其测度为两集合测度之差。阅读这段文字。用@thm:salg-pi-lambda证明：$[0, 1]$的包含区间且对这两种运算封闭的最小一族子集是$\mathcal{B}([0, 1])$。Borel 还必须证明什么，才能知道他的测度是良定义的？
:::

::: exercise exr:salg-dynkin-1961 {level=4 source=dynkin1961}
Dynkin 的《马尔可夫过程》一书使用的集合系统包含$X$，对真差集$B \setminus A$（其中$A \subseteq B$）封闭，并对递增序列的并封闭。证明这些正是@def:salg-dynkin的 Dynkin 系统。然后用他的术语陈述π-λ定理，并把@thm:salg-pi-lambda的证明改写为适用于这些系统的形式。
:::
