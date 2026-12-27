---
title: 外测度
---

端点为 $a \le b$ 的区间，长度为 $\ell = b - a$，不论它是开区间、闭区间还是半开区间。其他集合的大小由覆盖得到，见 @fig:omeas-opening。第 3.1 至 3.6 节在 $\mathbb{R}$ 中进行，@sec:omeas-rn 转到 $\mathbb{R}^n$。

## 区间覆盖

集合 $E \subseteq \mathbb{R}$ 的开区间覆盖，是一列开区间 $I_1, I_2, \dots$，满足 $E \subseteq \bigcup_k I_k$。允许长度为 $0$ 的空区间 $(a, a)$，所以有限个开区间也构成覆盖。

::: definition def:omeas-lebesgue-outer (勒贝格外测度)
集合 $E \subseteq \mathbb{R}$ 的**勒贝格外测度**是
$$ m^*(E) = \inf \Big\{ \sum_{k=1}^{\infty} \ell(I_k) : I_1, I_2, \dots \text{ open intervals with } E \subseteq \bigcup_{k=1}^{\infty} I_k \Big\}. $$ {#eq:omeas-outer}
它是一个位于$[0, \infty]$中的数，并且对$\mathbb{R}$的每一个子集都有定义。
:::

::: example ex:omeas-opening-set
取集合 $E$：包含 @fig:omeas-opening 的区间 $[0.2, 0.5]$，以及点 $p_n = 0.9 - 0.3 \cdot 2^{-n}$（$n \ge 0$）和它们的极限点 $0.9$。固定 $\delta > 0$。用 $(0.2 - \delta, 0.5 + \delta)$ 覆盖 $[0.2, 0.5]$，用长度为 $\delta 2^{-n}$ 的开区间覆盖点 $p_n$，再用长度为 $\delta$ 的开区间覆盖点 $0.9$。总长度为
$$ 0.3 + 2\delta + \sum_{n=0}^{\infty} \delta 2^{-n} + \delta = 0.3 + 5\delta. $$
所以对每个 $\delta > 0$，$m^*(E) \le 0.3 + 5\delta$，且 $m^*(E) \le 0.3$。下文的 @thm:omeas-interval 表明 $m^*([0.2, 0.5]) = 0.3$；又因为每个 $E$ 的覆盖也覆盖 $[0.2, 0.5]$，所以得到 $m^*(E) = 0.3$。这些点没有贡献。
:::

同样的技巧适用于任意一列点。@fig:omeas-rationals 按分母列出 $[0, 1]$ 中的有理数，和第一章一样，并在第 $n$ 个有理数周围放一个长度为 $\varepsilon 2^{-n}$ 的区间。

::: figure fig:omeas-rationals {fig=n6-omeas-rationals width=0.85}
围绕 $[0, 1]$ 中前八个有理数的开区间。第 $n$ 行是以 $r_n$ 为中心、长度为 $\varepsilon/2^n$ 的区间，按 $\varepsilon = 1$ 画出。每行长度减半，所以不管有多少个有理数，所有区间总长度为 $\varepsilon$。
:::

::: proposition prop:omeas-countable-null
每个可数集 $E \subseteq \mathbb{R}$ 都满足 $m^*(E) = 0$。集合 $E$ 按 N3 的意义（@def:leb-measure-zero）测度为零，当且仅当 $m^*(E) = 0$。
:::

::: proof
把 $E$ 列为 $x_1, x_2, \dots$（若 $E$ 有限，则列表有限）。对每个 $\varepsilon > 0$，令 $I_n = (x_n - \varepsilon 2^{-n-1}, x_n + \varepsilon 2^{-n-1})$。这些区间覆盖 $E$，长度之和为 $\sum_n \varepsilon 2^{-n} = \varepsilon$。所以对每个 $\varepsilon > 0$，$m^*(E) \le \varepsilon$，从而 $m^*(E) = 0$。

N3 表示，如果对于每一个 $\varepsilon > 0$，$E$都可以被一系列开区间覆盖，且这些区间的总长度小于 $\varepsilon$，那么 $E$的测度为零。这恰好说明 @eq:omeas-outer中的下确界是 $0$。
:::

所以 $m^*(\mathbb{Q}) = 0$，尽管 $\mathbb{Q}$在 $\mathbb{R}$中是稠密的。外测度无法察觉稠密性。

## 三个性质

::: proposition prop:omeas-outer-properties
勒贝格外测度具有这些性质。

1. $m^*(\varnothing) = 0$.
2. 如果 $A \subseteq B$，那么 $m^*(A) \le m^*(B)$。
3. 对于每一个集合序列 $E_1, E_2, \dots$，
$$ m^*\Big(\bigcup_{j=1}^{\infty} E_j\Big) \le \sum_{j=1}^{\infty} m^*(E_j). $$ {#eq:omeas-subadditive}
:::

::: proof
1. 空区间覆盖$\varnothing$。
2. 每个 $B$ 的覆盖都是 $A$ 的覆盖，所以 $A$ 的下确界是在更大的区间族上取的。
3. 若某个 $m^*(E_j) = \infty$，则无需证明。否则固定 $\varepsilon > 0$。对每个 $j$，选取 $E_j$ 的一个覆盖 $I_{j,1}, I_{j,2}, \dots$，满足 $\sum_k \ell(I_{j,k}) \le m^*(E_j) + \varepsilon 2^{-j}$。所有区间 $I_{j,k}$ 合起来构成覆盖 $\bigcup_j E_j$ 的可数族。把它们排成一列。非负项之和不依赖顺序，所以
$$ m^*\Big(\bigcup_j E_j\Big) \le \sum_j \sum_k \ell(I_{j,k}) \le \sum_j \big(m^*(E_j) + \varepsilon 2^{-j}\big) = \sum_j m^*(E_j) + \varepsilon. $$
设 $\varepsilon \to 0$。
:::

性质 3 是可数次可加性。证明把误差 $\varepsilon$ 分成若干份 $\varepsilon 2^{-j}$，每份对应一个集合；这种模式以后还会反复出现。

覆盖随集合一起移动。若 $I_k$ 覆盖 $E$，则 $I_k + x$ 覆盖 $E + x = \{e + x : e \in E\}$，长度不变；而 $r I_k$ 覆盖 $r E$，对每个 $r \ne 0$ 成立，长度乘以 $|r|$。两个变换都可逆，所以
$$ m^*(E + x) = m^*(E), \qquad m^*(rE) = |r| \, m^*(E). $$ {#eq:omeas-translate}

## 区间的外测度

还要验证外测度给区间的长度。关键的下界说明：无论用多少个区间覆盖，都比不过一个区间；这要用到紧性。

::: theorem thm:omeas-interval (区间的外测度是它的长度)
对于每一个端点为 $a \le b$ 的区间 $I$（无论开、闭或半开），都有 $m^*(I) = b - a$。每一个无界区间都有外测度 $\infty$。
:::

::: proof
先设 $I = [a, b]$。用覆盖 $(a - \varepsilon, b + \varepsilon)$ 可得：对每个 $\varepsilon > 0$，$m^*([a, b]) \le b - a + 2\varepsilon$。

对于另一个上界，设$I_1, I_2, \dots$为覆盖$[a, b]$的开区间。我们证明$\sum_k \ell(I_k) \ge b - a$。区间$[a, b]$是紧致的，因此根据海涅-博雷尔定理（@thm:heine-borel），其中有限多个$I_k$已经覆盖它。只需证明这些有限多个区间的总长度至少为$b - a$。

从中选取一个区间$(a_1, b_1)$，使其包含$a$。若$b_1 > b$，则停止。否则$b_1 \in [a, b]$，因此有限族中的某个区间$(a_2, b_2)$包含$b_1$。然后$a_2 < b_1 < b_2$。若$b_2 > b$，则停止；否则选取$(a_3, b_3)$，使其包含$b_2$，依此类推。右端点递增，$b_1 < b_2 < \cdots$，因此没有区间被选取两次，该过程最多进行与族中区间数量相等的步数，最终在某个$(a_N, b_N)$处停止，且具有$b_N > b$。由于$a_{i+1} < b_i$对每个$i$成立，
$$ \sum_{i=1}^{N} (b_i - a_i) = b_N - a_1 + \sum_{i=1}^{N-1} (b_i - a_{i+1}) > b_N - a_1 > b - a. $$
选取的区间是某些$I_k$，所以$\sum_k \ell(I_k) \ge b - a$。这得到$m^*([a, b]) \ge b - a$。

若 $I$ 是任意有界区间，端点为 $a < b$，则当 $\varepsilon > 0$ 很小时，$[a + \varepsilon, b - \varepsilon] \subseteq I \subseteq [a, b]$；由单调性得 $b - a - 2\varepsilon \le m^*(I) \le b - a$。无界区间对每个 $n$ 都包含区间 $[c, c + n]$，所以其外测度对每个 $n$ 都至少为 $n$。
:::

N3 证明了与@thm:leb-interval-not-null相同的界。结合@eq:omeas-subadditive可知，$[0, 1]$中的无理数具有外测度$1$，尽管它们不包含任何区间（@exr:omeas-rationals-cover）。

## 外测度不具有可加性

第一章构建了一个维塔利集 $V \subseteq [0, 1)$，其关于有理数 $q \in [-1, 1]$ 的平移集合 $V + q$ 两两不相交，且位于 $[0, 1)$ 与 $[-1, 2)$ 之间。如果 $m^*$ 在这些集合上是可数可加的，那么由 @eq:omeas-translate
$$ 1 \le \sum_{q} m^*(V + q) = \sum_q m^*(V) \le 3, $$
这是不可能的：可数多个同一数值的和是$0$或$\infty$。下一节找出一个大的集合族，在这些集合上$m^*$是可加的。

## 一般外测度

下一节只用到 @prop:omeas-outer-properties 中的三个性质，所以我们给它们起个名字。

::: definition def:omeas-outer-measure (外测度)
集合 $X$ 上的**外测度**是函数 $\mu^*$，从 $X$ 的所有子集到 $[0, \infty]$，满足 $\mu^*(\varnothing) = 0$；当 $A \subseteq B$ 时 $\mu^*(A) \le \mu^*(B)$；并且对每个子集序列 $E_j$，$\mu^*(\bigcup_j E_j) \le \sum_j \mu^*(E_j)$。
:::

::: example ex:omeas-outer-examples
1. 勒贝格外测度$m^*$是定义在$\mathbb{R}$上的一个外测度。
2. 计数函数$\mu^*(E)$，即$E$（或$\infty$）的点的个数，是任意集合上的外测度。
3. 在一个至少有两个点的集合 $X$ 上，令 $\mu^*(\varnothing) = 0$，并对每个非空 $E$，令 $\mu^*(E) = 1$。这是一个外测度：若干集合的并集为空，当且仅当它们全都为空。
4. 在 $\mathbb{R}$ 上，若 $E$ 可数，令 $\mu^*(E) = 0$；否则令 $\mu^*(E) = 1$。可数个可数集的并仍是可数集，所以满足次可加性。
:::

$m^*$的构造适用于任意一族覆盖集。设$\mathcal{C}$是$X$的一个子集族，且包含$\varnothing$，并设$\rho : \mathcal{C} \to [0, \infty]$，其中$\rho(\varnothing) = 0$。假设每个集合$E \subseteq X$都被$\mathcal{C}$中的某个序列覆盖。定义
$$ \mu^*(E) = \inf \Big\{ \sum_{k} \rho(C_k) : C_k \in \mathcal{C}, \ E \subseteq \bigcup_k C_k \Big\}. $$ {#eq:omeas-outer-from-cover}

::: proposition prop:omeas-outer-from-cover
$\mu^*$是由@eq:omeas-outer-from-cover得到的$X$上的外测度，且对每个$C \in \mathcal{C}$都有$\mu^*(C) \le \rho(C)$。
:::

::: proof
@prop:omeas-outer-properties的证明只用到两点：覆盖可以拼合，每个集合都有覆盖；把$\ell$换成$\rho$。集合$C$覆盖自身，所以$\mu^*(C) \le \rho(C)$。
:::

这个不等式可以是严格的，因为用更小的集合来覆盖可能更好。对长度而言，@thm:omeas-interval给出等号；@sec:omeas-extension给出了关于$\rho$的一个条件，使等号在一般情况下也成立。

::: check chk:omeas-outer
1. 用覆盖来说明 $m^*(\{1/n : n \ge 1\} \cup [2, 5]) = 3$。
2. 为什么@thm:omeas-interval的证明需要有限子覆盖？如果换成无限族，区间链会在哪里断开？
3. 设$\mu^*(E) = 0$对有限$E \subseteq \mathbb{N}$成立，且$\mu^*(E) = 1$对无限$E$成立。$\mu^*$是否是$\mathbb{N}$上的外测度？
:::
