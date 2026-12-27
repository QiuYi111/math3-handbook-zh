---
title: 答案与解法
---

## 自我检测

::: answer chk:omeas-outer
1. 该集合包含$[2, 5]$，因此由@thm:omeas-interval可知，它的外测度至少为$3$。$1/n$这些点构成可数集，由@prop:omeas-countable-null可知它的外测度为$0$，所以由次可加性可知，外测度至多为$0 + 3$。
2. 这串区间的第一个区间包含$a$，接着取一个包含前一个区间右端点的区间，依此类推。只用$N$个区间时，每一步都要用一个新区间，所以至多经过$N$步就越过$b$。如果用无穷多个区间，右端点可以递增趋近于某个点$c < b$，这串区间就永远到不了$b$。
3. 不对。它单调，且$\mu^*(\emptyset) = 0$，但$\mathbb{N}$是集合$\{n\}$的并，所以可数次可加性会推出$1 \le 0$。
:::

::: answer chk:omeas-caratheodory
1. 每个集合都可以。如果$E = \emptyset$，检验条件是$0 = 0$。如果$E \ne \emptyset$，那么$\mu^*(E) = \infty$，并且不等式@eq:omeas-caratheodory-half成立。
2. 设$E$为测试集。因为$E \cap B \subseteq (E \cap A) \cup (A \triangle B)$且$E \setminus B \subseteq (E \setminus A) \cup (A \triangle B)$，由次可加性可得$\mu^*(E \cap B) + \mu^*(E \setminus B) \le \mu^*(E \cap A) + \mu^*(E \setminus A) = \mu^*(E)$。
3. 在恒等式$(E \cap B_n) \setminus A_n = E \cap B_{n-1}$中，需要条件$A_n \cap B_{n-1} = \emptyset$。另一个恒等式$(E \cap B_n) \cap A_n = E \cap A_n$对任意集合都成立。
:::

::: answer chk:omeas-lebesgue
1. 这些区间至多在端点处相交，有限个区间的测度为$0$。因此，如同不相交区间的测度$(n, n + \frac1{n^2}]$，该测度为$\sum_n 1/n^2 = \pi^2/6$。
2. 它是不可数的：$0$和$9$的数字序列对应不同的数，而这样的序列和二进制序列一样多。在第$k$阶段，该集合位于$2^k$个长度为$10^{-k}$的区间内，这些区间的总长度为$0.2^k$。因此它的测度是$0$。
3. 这些片段$I_k \cap (-\infty, a]$是半开区间$(c, a]$。要用它们的长度之和来界定其并集的外测度，我们需要$m^*(I) = \ell(I)$对此类区间成立。
:::

::: answer chk:omeas-regularity
1. $U = (-0.004, 1.004)$和$K = [0.004, 0.996]$。这两个差集的测度都是$0.008$。
2. 把$[0, 1]$中的有理数列为$q_1, q_2, \dots$，令$U$为区间$(q_j - 0.001 \cdot 2^{-j}, q_j + 0.001 \cdot 2^{-j})$的并集。那么$m(U) \le 0.002$，且$F = [0, 1] \setminus U$是闭集，不含任何有理数，并具有$m(F) \ge 0.998$。
3. 在步骤$m(U \setminus E) = m(U) - m(E)$中，若$m(E) = \infty$，右边为$\infty - \infty$，所以证明把$E$分成有限测度的若干部分。
:::

::: answer chk:omeas-extension
1. 不对。$(0, 1)$的补集是$(-\infty, 0] \cup [1, \infty)$，它不是有限个开区间的并，因为它是闭集。
2. $A_k$可能重叠，也可能超出$A$。预测度只已知在位于$\mathcal{A}$内的不相交并上可加。集合$B_k$两两不相交，位于$\mathcal{A}$内，并集为$A$，因此定义适用于它们。
3. $X$子集上的测度$\nu$延拓$\mu_0$当且仅当存在$t \in [0, 2]$，使得$\nu(\{1\}) = 1$、$\nu(\{2\}) = t$和$\nu(\{3\}) = 2 - t$同时成立。诱导出的外测度满足$\mu^*(\{2\}) = \mu^*(\{3\}) = 2$，所以$\{2\}$不能通过$E = \{2, 3\}$的检验。于是$\mathcal{M}_{\mu^*} = \mathcal{A} = \sigma(\mathcal{A})$，且$\mu = \mu_0$。唯一性在$\sigma(\mathcal{A})$上成立，并非在所有子集上成立。
:::

::: answer chk:omeas-stieltjes
1. $\mu_F(\{1\}) = 0.3$，这是一个跳跃。$\mu_F([1, 2)) = F(2-) - F(1-) = 0.25 + 0.3 = 0.55$。$\mu_F((2, \infty)) = 1 - F(2) = 1 - 0.875 = 0.125$。
2. 区间$(a, b + \frac1n]$递减到$(a, b]$。由上方连续性得$F(b + \frac1n) \to F(b)$，这就是在$b$处的右连续性。
3. 当$x < 0$时$F(x) = 0$，当$0 \le x < 1$时$F(x) = 1 + x$，当$x \ge 1$时$F(x) = 3$。它在$0$和$1$处跳跃，跳幅为$1$，在两者之间斜率为$1$。
:::

::: answer chk:omeas-rn
1. 三条边的面积（容度）都是零：$n$个边长为$\frac1n$的正方形覆盖斜边，总面积为$\frac1n$。因此三角形是若尔当可测的，且由@prop:omeas-jordan得$m_2 = \frac12$，即其面积。同样的覆盖也表明斜边的测度为$0$。
2. $[-1, 1]^2$中每个边长为$\frac12$的正方形，都有一个顶点到中心的距离不超过$\sqrt{0.5^2 + 0.5^2} \approx 0.71 < 1$。
3. 平移不改变测度，@eq:omeas-dilation给出因子$|-2|^3 = 8$。因此测度为$40$。
:::

::: answer chk:omeas-link-p1
1. 两者都是$0$：第一个集合是可数的，而由@prop:omeas-cantor知康托尔集的测度为$0$。
2. $G(u) = -\ln(1 - u)$。在$u = \frac12$处，$G(\frac12) = \ln 2$，并且$\ln 2 \le x$成立当且仅当$1 - e^{-x} \ge \frac12$。
3. 由@eq:omeas-switch知，$G(u) > 1$表示$u > F(1) = \frac34$，$G(u) < 2$表示存在$x < 2$使$u \le F(x)$，即$u \le \frac34$。因此该集合为空集，其测度为$0 = \mu_F((1, 2))$：$F$在$[1, 2)$上是常数。
:::

::: solution exr:omeas-rationals-cover
1. 用一个以$q_j$为中心、长度为$0.01 \cdot 2^{-j}$的区间覆盖$q_j$。前十个区间的总长度为$0.01 (1 - 2^{-10})$，所有区间的总长度为$0.01$。
2. $[0, 1]$由它的有理数部分和由$I$标出的无理数部分并成。所以$1 \le 0 + m^*(I)$，且$m^*(I) \le m^*([0, 1]) = 1$。
:::

::: solution exr:omeas-floor
$\mu_F((0, \frac52]) = F(\frac52) - F(0) = 2$。区间$(n - \frac1k, n]$递减到$\{n\}$，所以$\mu_F(\{n\}) = n - (n - 1) = 1$。区间$(n, n + 1 - \frac1k]$递增到$(n, n + 1)$，测度为$0$，所以$\mu_F((n, n+1)) = 0$。因此$\mu_F([0, 1)) = 1$，且$\mu_F(\{3\}) = 1$。$\mathbb{Z}$的补集是可数个测度为$0$的集合的并，所以$\mu_F(B) = \mu_F(B \cap \mathbb{Z}) = \sum_{n \in B \cap \mathbb{Z}} 1$。
:::

::: solution exr:omeas-simple-outer
三者都是单调的，且都具有$\mu^*(\emptyset) = 0$。对性质1：如果并集非空，则其中一个集合非空，所以和不小于$1$。对性质2：如果并集是$X$，则其中一个集合是$X$，或至少两个集合非空，所以和不小于$2$。在性质3中，$\mu^*$是所有子集上位于$1$处的狄拉克测度。

1. 只有$\emptyset$和$X$。对其余任何$A$，用$E = X$检验：$1 + 1 > 1$。
2. 只有$\emptyset$和$X$。若$A$只有一个点，例如$A = \{1\}$，用$E = \{1, 2\}$检验：$\mu^*(\{1\}) + \mu^*(\{2\}) = 2 > 1$。两点集合的补集只有一个点，而检验对$A$及其补集是对称的。
3. 全部八个子集。在$E \cap A$和$E \setminus A$中，至多有一个包含$1$，且恰有一个包含它当且仅当$1 \in E$。
:::

::: solution exr:omeas-stieltjes-points
1. 集合$(a - \frac1n, a]$具有有限测度，并递减到$\{a\}$，所以$\mu_F(\{a\}) = \lim_n (F(a) - F(a - \frac1n)) = F(a) - F(a-)$。集合$(a, b - \frac1n]$递增到$(a, b)$，所以$\mu_F((a, b)) = F(b-) - F(a)$。最后$[a, b] = \{a\} \cup (a, b]$。
2. $F$是右连续的，所以它在$a$处连续当且仅当$F(a-) = F(a)$，即当且仅当$\mu_F(\{a\}) = 0$。
3. 对于原子$a < a'$，有$F(a) \le F(a'-)$，因此区间$(F(a-), F(a))$两两不相交。每个区间都包含一个有理数，所以这样的区间至多可数。
:::

::: solution exr:omeas-left-continuous
1. $(0, 1] = \bigcup_{n \ge 1} (\frac1{n+1}, \frac1n]$。每一部分的$\mu_0 = 1 - 1 = 0$，但$\mu_0((0, 1]) = F(1) - F(0) = 1$。
2. 当$x \ge 0$时$\tilde F(x) = 1$，当$x < 0$时$0$，所以$\mu_{\tilde F} = \delta_0$，且$\mu_{\tilde F}((0, 1]) = 0$。$\mu_0$赋给$(0, 1]$的质量落在$0$处，而$(0, 1]$不含这个点。
:::

::: solution exr:omeas-finite-union
由@thm:omeas-regularity知，存在开集$U \supseteq E$满足$m(U \setminus E) < \varepsilon / 2$。把$U$写成两两不相交的开区间$I_1, I_2, \dots$的并。于是$\sum_j m(I_j) = m(U) < \infty$，所以存在$N$满足$\sum_{j > N} m(I_j) < \varepsilon / 2$。令$J = I_1 \cup \dots \cup I_N$。则$E \triangle J \subseteq (U \setminus E) \cup (U \setminus J)$，其测度小于$\varepsilon$。
:::

::: solution exr:omeas-quantile-examples
1. 当$\frac{k-1}{6} < u \le \frac k6$时$G(u) = k$，即$G(u) = \lceil 6u \rceil$。对$B = \{k\}$，有$m(G^{-1}(B)) = \frac16 = \mu_F(\{k\})$。
2. $c = \frac12$在$[\frac13, \frac23]$上，而在其左侧$c < \frac12$，所以$G(\frac12) = \frac13$。同理$G(\frac14) = \frac19$。由于$c$连续，对$x < G(u)$有$c(G(u)) = u$和$c(x) < u$。若$G(u)$落在某个被去掉的开区间内，则$c$在某个$G(u)$附近为常数，所以对某个$x < G(u)$有$c(x) = u$。因此$G(u) \in C$。取$B = C$，由@eq:omeas-quantile得到$\mu_c(C) = m((0, 1)) = 1$，如@prop:omeas-cantor-measure所述。
:::

::: solution exr:omeas-dyadic-counts
1. 第$k$代的正方形只在边上相接，而这些边的面积为$0$，所以$A_k(K)$是它们并集的测度。该并集包含$K$，且位于$K_\delta = \{ x : d(x, K) \le \delta \}$内，其中$\delta = \sqrt2 \cdot 2^{-k}$。集合$K_\delta$是紧集，递减到$K$，因为$K$是闭集。由上方连续性得$m(K) \le A_k(K) \le m(K_\delta) \to m(K)$。不需要内部计数。
2. 该程序给出在$k = 9$处（$3.149094 - 3.133484 \approx 0.0156$）和在$k = 10$处（$3.145397 - 3.137589 \approx 0.0078$）的间隙。所以$k = 10$。
3. 在$k = 4, 6, 8, 10$处的外侧面积为$0.8750$、$0.7188$、$0.6172$、$0.5605$，误差分别为$0.375$、$0.219$、$0.117$、$0.061$。当$k$增加$2$时，误差约减半，所以它按$2^{-k/2}$的速度下降。对圆盘，当$k$增加$1$时，间隙减半。$j$阶的$S$的间隙长度为$4^{-j}$，所以边长为$2^{-k}$的正方形只有在$j \le k/2$时才放得进去。
:::

::: solution exr:omeas-lean
第一和第三部分使用区间长度的公式，第二部分利用勒贝格测度没有原子的性质。对并集，两个区间互不相交，且第二个区间可测。

```lean
import Mathlib

open MeasureTheory Set

theorem vol_Icc_one_three : volume (Icc (1 : ℝ) 3) = 2 := by
  rw [Real.volume_Icc]; norm_num

theorem vol_singleton (a : ℝ) : volume ({a} : Set ℝ) = 0 :=
  measure_singleton a

theorem vol_union : volume (Ioc (0 : ℝ) 1 ∪ Ioc 2 4) = 3 := by
  have hd : Disjoint (Ioc (0 : ℝ) 1) (Ioc 2 4) := by
    rw [Set.disjoint_left]
    intro x hx hx'
    linarith [hx.2, hx'.1]
  rw [measure_union hd measurableSet_Ioc, Real.volume_Ioc, Real.volume_Ioc,
    ← ENNReal.ofReal_add (by norm_num) (by norm_num)]
  norm_num
```

该代码已用 Lean 4.36.0 和 Mathlib 检查过。
:::

::: solution exr:omeas-lebesgue-original
若$A$可测，用$E = [a, b]$检验。反之，假设@eq:omeas-lebesgue-original。由@lem:omeas-outer-regular知，存在开集$U_k \supseteq A$满足$m(U_k) < m^*(A) + \frac1k$。那么$G = [a, b] \cap \bigcap_k U_k$是博雷尔集，且$A \subseteq G \subseteq [a, b]$、$m(G) = m^*(A)$。同样地，取$H$对应$[a, b] \setminus A$。则$G \cup H = [a, b]$，所以
$$ m(G \cap H) = m(G) + m(H) - (b - a) = 0. $$
$G$中不在$A$里的点都在$[a, b] \setminus A \subseteq H$中，所以$G \setminus A \subseteq G \cap H$的外测度为$0$。由@prop:omeas-null-measurable知它可测，$A = G \setminus (G \setminus A)$也可测。
:::

::: solution exr:omeas-completion
1. 由@eq:omeas-induced-outer知，对每个$k$，存在$A_{k, j} \in \mathcal{A}$覆盖$E$，且$\sum_j \mu_0(A_{k,j}) < \mu(E) + \frac1k$。令$B_k = \bigcup_j A_{k, j}$和$B = \bigcap_k B_k$。则由子可加性及@thm:omeas-extension的第1部分，有$B \in \sigma(\mathcal{A})$、$E \subseteq B$和$\mu(B) \le \mu(B_k) < \mu(E) + \frac1k$。所以$\mu(B) = \mu(E)$，且由于$\mu(E)$有限，有$\mu(B \setminus E) = \mu(B) - \mu(E) = 0$。
2. 设 $X = \bigcup_n X_n$，其中 $X_n \in \mathcal{A}$，且 $\mu_0(X_n) < \infty$。由第一部分，在 $\sigma(\mathcal{A})$ 中存在 $B_n \supseteq E \cap X_n$，且满足 $\mu(B_n \setminus (E \cap X_n)) = 0$。设 $B = \bigcup_n B_n$，并设 $N = B \setminus E$。于是 $N \subseteq \bigcup_n (B_n \setminus (E \cap X_n))$，因此 $\mu(N) = 0$；对 $N$ 应用第一部分，得到 $Z \supseteq N$ 在 $\sigma(\mathcal{A})$ 中，且满足 $\mu(Z) = 0$。最后 $E = B \setminus N$。
3. 每个勒贝格可测集都是一个博雷尔集减去一个博雷尔零测集的子集。这又是@cor:omeas-borel-modulo-null，现在对任意$\sigma$-有限预测度都成立。换言之：$\mathcal{M}_{\mu^*}$是$\sigma(\mathcal{A})$的完备化。
:::

::: solution exr:omeas-non-borel
1. $c$ 是连续且递增的，$x$ 是严格递增的，因此 $\varphi$ 是连续且严格递增的，具有 $\varphi(0) = 0$ 和 $\varphi(1) = 2$。根据介值定理，$[0, 2]$ 上是满射的。补集 $[0, 1] \setminus C$ 是若干不相交的开区间的不交并，其总长度为 $1$，且 $c$ 在每个区间上为常数，因此 $\varphi$ 将每个区间映射到一个长度相同的区间。这些像互不相交，故 $m(\varphi([0, 1] \setminus C)) = 1$ 且 $m(\varphi(C)) = 2 - 1 = 1$。
2. 集合 $V + q$（其中 $q \in \mathbb{Q}$）覆盖 $\mathbb{R}$，所以对某个 $q$ 有 $m^*(P \cap (V + q)) > 0$。设 $M \subseteq V + q$ 为可测集。对有理数 $r \in [-1, 1]$，集合 $M - q + r$ 两两不相交、可测，测度为 $m(M)$，且包含于 $[-1, 2)$。无穷多个测度相同、总和不超过 $3$ 的数必为 $0$。所以 $m(M) = 0$，而具有正外测度的 $P \cap (V + q)$ 不可测。
3. $A \subseteq C$ 的外测度为 $0$，所以 $A \in \mathcal{L}$。逆映射 $\psi = \varphi^{-1}$ 是连续的。满足 $\psi^{-1}(B)$ 的集合 $B$ 构成一个 $\sigma$-代数，它包含开集，所以包含博雷尔集。若 $A$ 是博雷尔集，则 $W = \varphi(A) = \psi^{-1}(A)$ 也是博雷尔集，因而可测，但事实并非如此。
:::

::: solution exr:omeas-steinhaus
由内正则性，存在紧集 $K \subseteq E$ 满足 $0 < m(K) < \infty$；由 @lem:omeas-outer-regular，存在开集 $U \supseteq K$ 满足 $m(U) < 2 m(K)$。于是 $U \ne \mathbb{R}$，且紧集 $K$ 到闭集 $\mathbb{R} \setminus U$ 的距离 $\delta$ 为正。令 $|t| < \delta$。则 $K + t \subseteq U$。若 $K$ 与 $K + t$ 不交，则 $m(U) \ge m(K) + m(K + t) = 2 m(K)$。所以存在某个 $x \in K$，使 $x = y + t$ 与 $y \in K$ 相交，且 $t = x - y \in E - E$。
:::

::: solution exr:omeas-metric-outer
设 $F$ 为闭集，$E$ 为测试集且 $\mu^*(E) < \infty$。令 $E_k = \{ x \in E : d(x, F) \ge \frac1k \}$。它到 $E \cap F$ 的距离至少为 $\frac1k$，所以
$$ \mu^*(E \cap F) + \mu^*(E_k) = \mu^*((E \cap F) \cup E_k) \le \mu^*(E). $$
由于 $F$ 是闭集，$d(x, F) > 0$ 与 $F$ 保持正距离，所以 $E \setminus F = E_k \cup \bigcup_{j \ge k} R_j$。若 $j \ge i + 2$，$x \in R_i$ 且 $y \in R_j$，则 $d(x, y) \ge d(x, F) - d(y, F) \ge \frac1{i+1} - \frac1{i+2} > 0$。由归纳法得 $\sum_{i \le N} \mu^*(R_{2i}) = \mu^*(\bigcup_{i \le N} R_{2i}) \le \mu^*(E)$，奇数下标的情形相同。于是 $\sum_j \mu^*(R_j) \le 2 \mu^*(E) < \infty$，且
$$ \mu^*(E \cap F) + \mu^*(E \setminus F) \le \mu^*(E) + \sum_{j \ge k} \mu^*(R_j). $$
尾部趋于 $0$。所以 $F$ 可测。由 @thm:omeas-caratheodory，可测集构成一个 $\sigma$-代数，它包含开集，所以包含博雷尔集。
:::

::: solution exr:omeas-caratheodory-linear
1. 每个 $\Lambda_\delta$ 都是外测度，证明与 @prop:omeas-outer-properties 相同（用 $\operatorname{diam}$ 代替长度）。随着 $\delta$ 减小，可用的覆盖变少，所以 $\Lambda_\delta$ 增大，且 $\Lambda = \sup_\delta \Lambda_\delta$。于是 $\Lambda_\delta(\bigcup_j E_j) \le \sum_j \Lambda_\delta(E_j) \le \sum_j \Lambda(E_j)$，所以 $\Lambda$ 是可数次可加的。若 $d(A, B) > \delta$，则直径小于 $\delta$ 的集合至多与 $A$ 和 $B$ 之一相交，所以 $A \cup B$ 的覆盖可分成 $A$ 的覆盖与 $B$ 的覆盖，且 $\Lambda_\delta(A \cup B) \ge \Lambda_\delta(A) + \Lambda_\delta(B)$。令 $\delta \to 0$。
2. 若 $\frac1n < \delta$，线段可由 $n$ 条长度为 $\frac1n$ 的线段覆盖，所以 $\Lambda_\delta \le 1$。反过来，设 $p(x, y) = x$。$U$ 的像 $p(U)$ 包含在长度至多 $\operatorname{diam} U$ 的闭区间中。所以线段的覆盖给出 $[0, 1]$ 的覆盖，由区间组成，总长至多 $\sum_j \operatorname{diam} U_j$；由 @thm:omeas-interval，这个和至少为 $1$。
3. 正方形包含线段 $[0, 1] \times \{ \frac in \}$（其中 $i = 0, \dots, n$），它们彼此相距 $\frac1n$。由第 1 部分和第 2 部分，对每个 $n$，正方形的 $\Lambda$ 至少为 $n + 1$。
:::
