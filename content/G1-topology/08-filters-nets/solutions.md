---
title: 答案与解法
---

## 自我检测

::: answer chk:fil-sequences
1. 是的，直到第一个无限序数$\omega$。点$\omega$的一个邻域包含一个区间$(\beta, \omega]$，其中$\beta$有限，而且该邻域包含所有满足$n > \beta$的点。
2. 是的。由@exr:sax-well-ordered-1c它第一可数，由@prop:fil-first-countable-sequential它是序列空间。
3. 在$X$中，每个序列都收敛到每一点，因为$X$是唯一的非空开集。所以，含有某个点$a$的序列闭集还含有常数序列$a$的每个极限，也就是每一点。序列闭集是$\emptyset$和$X$，它们正是闭集，所以$X$是序列空间。
:::

::: answer chk:fil-nets
1. 是的：点$0$的两个开区间相交于一个含点$0$的开区间，这个开区间就是一个上界。它不是全序的，因为$(-1, 2)$和$(-2, 1)$互不包含。
2. 是的。对$n_0 \ge 1$，每个$t \ge n_0$都满足$\lfloor t \rfloor \ge n_0$。该子网不收敛，因为$y_t = \lfloor t \rfloor$无界。
3. 点 $x_{d_0}$ 在 $X$ 内，$X$ 是 $x$ 的邻域。
:::

::: answer chk:fil-filters
1. 是的：$[x, x + \varepsilon) \cap [x, x + \delta) = [x, x + \min(\varepsilon, \delta))$。在 Sorgenfrey 直线上，这些集合构成点$x$的邻域基，所以它们生成点$x$在$\mathbb{R}_{\ell}$中的邻域滤子。
2. 两个答案都是否定的。对点$x$，邻域$(x - 1, x + 1)$不含$\mathcal{F}$中的成员$(x + 1, \infty)$。所以$x$不是聚点，也就不是极限。
3. 区间$[0, \delta)$，其中$\delta > 0$。每个这样的区间都在$f(\mathcal{N}(0))$中，因为$f^{-1}([0, \delta)) = (-\sqrt{\delta}, \sqrt{\delta})$。若$B$是其中的成员，则存在$\varepsilon$，使得$f^{-1}(B) \supseteq (-\varepsilon, \varepsilon)$，所以$B \supseteq [0, \varepsilon^2)$。
:::

::: answer chk:fil-nets-filters
1. 尾部是集合$[\beta, \omega_1)$，其中$\beta < \omega_1$。所以尾部滤子是由所有包含某个$[\beta, \omega_1)$的集合$A \subseteq [0, \omega_1]$组成的族。它收敛到$\omega_1$，因为$\omega_1$的每个邻域都包含区间$(\gamma, \omega_1] \supseteq [\gamma + 1, \omega_1)$。
2. 从该索引起的尾部分别是$\{ a \}$，每个尾部包含$a$。因此，滤子中各尾部所构成的滤子是$a$处的主超滤子，即由包含$a$的集合组成的族。
3. 例如$(0, (-1, 1))$，因为$(-1, 1)$是$0$的邻域，且包含在$(-2, 2)$中。
:::

::: answer chk:fil-ultrafilters
1. 不对。把$\mathcal{U}$看作由满足$B \cap \mathbb{N} \in \mathcal{U}$的集合$B \subseteq \mathbb{R}$构成的滤子，即$\mathcal{U}$在包含映射下的像。每个点$x$都有一个邻域$N$，其中$N \cap \mathbb{N}$是有限的，而非主超滤子不包含任何有限集。因此$N \notin \mathcal{U}$。命题 3 不成立，这是必然的，因为$\mathbb{R}$不是紧的。
2. 主超滤子是这样一些超滤子：在离散空间中，$\{ x \}$是$x$的邻域，因此$\mathcal{U} \to x$当且仅当$\{ x \} \in \mathcal{U}$，即当且仅当$\mathcal{U}$是$x$处的主超滤子。
3. 点$x$属于所选正方形$Q$的闭包，该闭包的直径为$\sqrt{2} \cdot 2^{-k}$。因此，$Q$中的每一点到$x$的距离都不超过$\sqrt{2} \cdot 2^{-k} < r$。
:::

## 练习题

::: solution exr:fil-directed-which
1. 是的，因为每个全序集都满足这个条件。
2. 不对。$\{ 1, 2 \}$和$\{ 3 \}$的每个上界都必然至少有三个元素，所以不存在至多含两个元素的上界。
3. 不对。任何同时包含在$(0, 1)$和$(2, 3)$中的开集都只能是空集。
4. 是的。该关系是自反的、传递的，并且$x$或$y$中绝对值较大的那个是两者的上界。它不满足反对称性，因为$1 \le -1$且$-1 \le 1$。
:::

::: solution exr:fil-tails
1. 由所有包含某个$\{ 1/m : m \ge n \}$（其中$n$）的集合构成的族。它收敛于$0$。
2. 由所有包含$5$的集合构成的主滤子$\langle \{ 5 \} \rangle$。它收敛于$5$。
3. 每条尾部都是 $\{ 0, 1 \}$，因此滤子是 $\langle \{ 0, 1 \} \rangle$。它不收敛：$0$的邻域 $(-\tfrac12, \tfrac12)$不包含 $\{ 0, 1 \}$，而 $1$对 $(\tfrac12, \tfrac32)$也是如此，其他点的邻域也都会遗漏两者。点 $0$ 和 $1$ 是它的聚点。
:::

::: solution exr:fil-finite-nbhd
包含$a$的最小开集是$\{ a \}$，包含$b$的最小开集是$\{ a, b \}$，包含$c$的最小开集是$X$。因此$\mathcal{N}(a) = \langle \{ a \} \rangle$、$\mathcal{N}(b) = \langle \{ a, b \} \rangle$且$\mathcal{N}(c) = \langle X \rangle = \{ X \}$。$a$处的主超滤子是$\langle \{ a \} \rangle$。它包含这三个滤子，因此收敛于$a$、$b$以及$c$。这与@thm:fil-closure-filters一致，因为$X$不是豪斯多夫空间。
:::

::: solution exr:fil-open-nets
设$U$是开集且$x_d \to x \in U$。则$U$是$x$的邻域，所以该网最终落在$U$中。反之，设$U$不是开集。则存在$x \in U$，它不含任何包含于$U$的邻域，所以对每个$N \in \mathcal{N}(x)$，都有点$x_N \notin U$。如同@thm:fil-closure-nets中那样，$x_N \to x$，所以该网从不落在$U$中。

设$f \colon X \to Y$保持网的极限，且设$V$是$Y$中的开集。若$x_d \to x \in f^{-1}(V)$，则$f(x_d) \to f(x) \in V$，所以$f(x_d)$最终落在$V$中，且$x_d$最终落在$f^{-1}(V)$中。因此$f^{-1}(V)$是开集，且$f$连续。
:::

::: solution exr:fil-unique-limit
设$x_d \to x$且$x_d \to y$，其中$x \ne y$，且所在空间为豪斯多夫空间。取不相交的开集$U \ni x$和$V \ni y$。该网最终落在$U$中，又最终落在$V$中，因此最终落在$U \cap V = \emptyset$中，这是不可能的。

在$\mathbb{R}_c$中，$0$的邻域$N$和$1$的邻域$M$各包含一个补集可数的开集，所以$N \cap M$非空。选取$z_{(N, M)} \in N \cap M$。如同@thm:fil-hausdorff-nets的证明那样，这个以$\mathcal{N}(0) \times \mathcal{N}(1)$为索引的网同时收敛于$0$和$1$。
:::

::: solution exr:fil-image-ultra
像$f(\mathcal{U})$按@eq:fil-image-filter是一个滤子。设$B \subseteq Y$。由于$\mathcal{U}$是超滤子，它包含$f^{-1}(B)$或$X \setminus f^{-1}(B) = f^{-1}(Y \setminus B)$。因此$f(\mathcal{U})$包含$B$或$Y \setminus B$。若$\mathcal{U}$是$a$处的主超滤子，则$B \in f(\mathcal{U})$当且仅当$a \in f^{-1}(B)$，也就是当且仅当$f(a) \in B$。
:::

::: solution exr:fil-riemann
1. 设$m_i$为$[t_{i-1}, t_i]$和$\Delta_i = t_i - t_{i-1}$的中点。则$\sum_i m_i \Delta_i = \sum_i \tfrac12 (t_i^2 - t_{i-1}^2) = \tfrac12$。因此$|S(P) - \tfrac12| \le \sum_i |s_i - m_i| \Delta_i \le \sum_i \tfrac12 \Delta_i^2 \le \tfrac12 \max_i \Delta_i \sum_i \Delta_i = \tfrac12 \max_i \Delta_i$。
2. 设$\varepsilon > 0$，并设$P_0$的所有区间都短于$2 \varepsilon$。分割$Q \ge P_0$包含$P_0$的所有点，所以它的区间也都更短，由第 1 部分可得$|S(Q) - \tfrac12| < \varepsilon$。
3. 每个区间都含有有理数和无理数。因此，在任一分划$P$之后，都存在两个包含$P$中所有点的分划，一个取有理数标记且和为$1$，另一个取无理数标记且和为$0$。若该网有极限$L$，则从某个$P_1$起所有和都与$L$相差在$\tfrac12$以内，而在$P_1$之后的两个分划会给出$|1 - 0| < 1$。
:::

::: solution exr:fil-cocountable-net
族$D$非空，因为$\emptyset \in D$；又因为两个可数集的并是可数的，所以$D$是有向的。点$x_C$存在，因为$[0, 1]$不是可数的。设$y \in \mathbb{R}$，并设$U$是包含$y$的开集。则$C_0 = \mathbb{R} \setminus U$是可数的。对于$C \supseteq C_0$，点$x_C$不在$C$中，因此也不在$C_0$中，且$x_C \in U$。所以$x_C \to y$。由$y = 2$，该网是$[0, 1]$中的一个网，且收敛于$2$，于是由@thm:fil-closure-nets得$2 \in \overline{[0, 1]}$。
:::

::: solution exr:fil-universal-sequence
设$(x_n)$是普遍的。若该序列对无穷多个$n$取值$a$，则该序列最终不落在$X \setminus \{ a \}$中，因而最终落在$\{ a \}$中，并且从某个下标起为常数。否则，每个值都只出现有限次，于是可以选取下标$n_1 < n_2 < \dots$，使其对应的值全都不同。设$A = \{ x_{n_1}, x_{n_3}, x_{n_5}, \dots \}$。该序列在每个$n_{2k+1}$处属于$A$，所以最终不落在$X \setminus A$中；而在每个$n_{2k}$处它都不在$A$中，因为各值互不相同，所以最终不落在$A$中。这与普遍性矛盾。
:::

::: solution exr:fil-lean
在 Mathlib 中，序列的极限是`Tendsto u atTop (𝓝 a)`，而`f ≤ 𝓟 s`表示$s \in \mathcal{U}$。

```lean
import Mathlib

open Filter Topology

example {X : Type*} [TopologicalSpace X] [T2Space X] (u : ℕ → X) (a b : X)
    (ha : Tendsto u atTop (𝓝 a)) (hb : Tendsto u atTop (𝓝 b)) : a = b :=
  tendsto_nhds_unique ha hb

example {X : Type*} [TopologicalSpace X] (s : Set X)
    (h : ∀ f : Ultrafilter X, (f : Filter X) ≤ 𝓟 s → ∃ x ∈ s, (f : Filter X) ≤ 𝓝 x) :
    IsCompact s :=
  isCompact_iff_ultrafilter_le_nhds.mpr h
```
:::

::: solution exr:fil-nets-filters-proof
1. 设$(x_{\varphi(e)})_{e \in E}$是$(x_d)_{d \in D}$的子网，并设$T_d$是该网的一个尾部。存在$e_0$，使得当$e \ge e_0$时$\varphi(e) \ge d$，所以子网在$e_0$处的尾部包含在$T_d$中。因此，每个包含原网某个尾部的集合，也包含该子网的某个尾部。

2. 该网的每个尾部$T_d$都属于$\mathcal{G}$。设$(d_1, A_1)$和$(d_2, A_2)$属于$E$，并设$d_3$是$d_1$和$d_2$的上界。集合$A_1 \cap A_2 \cap T_{d_3}$属于$\mathcal{G}$，因此非空，并给出一个满足$x_d \in A_1 \cap A_2$的$d \ge d_3$。于是$(d, A_1 \cap A_2)$是$E$中的上界。对于$d_0 \in D$，二元组$(d_0, X)$属于$E$，而它之后的每个二元组的第一个分量都在$d_0$之后。所以$y$是一个子网。

$y$在$(d, A)$处的尾部包含在$A$中，因为存在更靠后的二元组$(d', A')$，满足$x_{d'} \in A' \subseteq A$。它包含$A \cap T_d$，因为对任意满足$x_{d'} \in A$的$d' \ge d$，二元组$(d', A)$属于$E$且排在$(d, A)$之后。对任意的$d$，每个$A \in \mathcal{G}$都与$T_d$相交，所以某个$(d, A)$属于$E$，且$A$包含$y$的一个尾部。$y$的每个尾部都包含$\mathcal{G}$中的一个集合$A \cap T_d$。因此，$y$的尾滤子是$\mathcal{G}$。
:::

::: solution exr:fil-compact-proof
设$\mathcal{C}$是由具有有限交性质的非空闭集族。其有限多个成员的交非空，且两个这样的交仍是第三个。因此它们构成一个滤子基。设$\mathcal{U}$是包含该滤子基所生成滤子的超滤子（@thm:club-ultrafilter-exists）。由命题 3，对某个$x$有$\mathcal{U} \to x$，所以$x$是$\mathcal{U}$的聚点。每个$C \in \mathcal{C}$都属于$\mathcal{U}$，所以$x \in \overline{C} = C$。因此$x \in \bigcap \mathcal{C}$，且由@thm:tcpt-fip知$X$是紧的。（空族的交是$X$，当且仅当$X = \emptyset$时它为空；空空间是紧的。）
:::

::: solution exr:fil-universal-subnet
设$\mathcal{F}$为一个网的尾滤子。由@thm:club-ultrafilter-exists，存在超滤子$\mathcal{U}$包含$\mathcal{F}$。由@exr:fil-nets-filters-proof的第 2 部分，该网有一个子网，其尾滤子为$\mathcal{U}$，且这个子网是普遍的。

设$X$是紧的。普遍网的尾滤子是超滤子，所以由@thm:fil-compact-ultrafilters它收敛，进而由@thm:fil-nets-filters的第 1 部分，该网也收敛。反之，设每个普遍网都收敛，并设$\mathcal{U}$是一个超滤子。与$\mathcal{U}$对应的网（其尾滤子为$\mathcal{U}$）是普遍的，因而收敛。由@thm:fil-nets-filters的第 3 部分，$\mathcal{U}$收敛，于是由@thm:fil-compact-ultrafilters知$X$是紧的。
:::

::: solution exr:fil-arens
1. 集合$\emptyset$和$X$都满足这两个条件。满足这两个条件的集合的并也满足它们，因为每个条件只涉及一个集合中的点。若$U$和$V$满足这两个条件且$a_n \in U \cap V$，则对于所有充分大的$m$，$U$和$V$都含$a_{n, m}$，因此$U \cap V$也如此。对于$\infty$和点$a_n$，同样成立。

2. 一个关于$\infty$的开集包含某些$a_n$，因此也包含某些$a_{n, m}$，以及$\infty \in \overline{A}$。设$(s_k)$是$A$中的一个序列。如果无穷多个项落在某一列$\{ a_{n, m} : m \ge 1 \}$中，则所有位于该列之外且不同于$a_n$的点构成的集合$U$是开集，包含$\infty$，且不包含这些项。否则，每一列仅包含有限个项，所有非项的点构成的集合$U$是开集，包含$\infty$。在两种情况下，该序列最终都不在$U$中。

3. 设$F$是序列闭的。每个$a_{n, m}$都是孤立点。若$a_n \notin F$，则$F$只对有限个$a_{n, m}$成立，否则这些点构成收敛于$a_n$的序列。因此，对足够大的$k$，$\{ a_n \} \cup \{ a_{n, m} : m \ge k \}$不包含$F$中的点，并且它是开集。若$\infty \notin F$，则$F$只对有限个$a_n$成立，因为由互异点组成的序列$a_n$收敛于$\infty$。取$n_0$大于所有这些下标。由以下点构成的集合是开集：点$\infty$，满足$n \ge n_0$的点$a_n$，以及满足$n \ge n_0$且不在$F$中的点$a_{n, m}$；该集合不包含$F$中的点。因此，$X \setminus F$是它每一点的邻域，从而$F$是闭集。

4. 若$X$是第一可数的，则由@thm:sax-sequence-lemma可知，存在由$A$中的点构成的序列收敛到$\infty$，这与第2部分矛盾。
:::

::: solution exr:fil-product-convergence
1. 每个$p_i$都连续，因此由$x_d \to x$通过@thm:fil-continuity-nets得到$p_i(x_d) \to p_i(x)$。反过来，$x$的任一邻域包含一个基本开集$\prod_i U_i$，使得对$i$在有限集$K$之外成立$U_i = X_i$。对每个$k \in K$，存在某个$d_k$，使得对$d \ge d_k$成立$p_k(x_d) \in U_k$。取有限多个$d_k$的一个公共上界$d_0$，则对$d \ge d_0$成立$x_d \in \prod_i U_i$。
2. 一个方向是@thm:fil-closure-filters的第2部分。反过来，对上述基本开集，每个$U_k$都在$\mathcal{N}(p_k(x)) \subseteq p_k(\mathcal{F})$中，因此$p_k^{-1}(U_k) \in \mathcal{F}$，且$\prod_i U_i = \bigcap_{k \in K} p_k^{-1}(U_k)$在$\mathcal{F}$中。$x$的每个邻域都包含这样的集合，所以$\mathcal{N}(x) \subseteq \mathcal{F}$。
:::

::: solution exr:fil-moore-smith
摩尔和史密斯取一个带传递关系的指标集，其中任意两个指标都有共同的后继。这就是去掉自反性的@def:fil-directed-set；极限理论用不到自反性。

对于柯西判别法，设 $x_d \to L$。对于 $\varepsilon > 0$，存在某个 $d_0$，使得 $|x_d - L| < \varepsilon / 2$对 $d \ge d_0$成立，且随后 $|x_d - x_e| < \varepsilon$对 $d, e \ge d_0$成立。反之，选择 $d_1 \le d_2 \le \dots$，使得 $|x_d - x_e| < 1/k$对 $d, e \ge d_k$成立；取 $d_{k+1}$作为 $d_k$的上界，并作为适用于 $1/(k + 1)$的序号。序列 $x_{d_k}$是柯西序列，因此它有极限 $L$，因为 $\mathbb{R}$是完备的。对于 $d \ge d_k$和 $j \ge k$，$d$和 $d_j$都在 $d_k$之后，所以 $|x_d - x_{d_j}| < 1/k$。设 $j \to \infty$：则 $|x_d - L| \le 1/k$对 $d \ge d_k$成立，且 $x_d \to L$。
:::

::: solution exr:fil-cartan
卡坦滤子是一族非空集合，它包含每个成员的所有超集，也包含任意两个成员的交集。这就是@def:club-filter。当$x$的每个邻域都属于滤子时，称该滤子收敛于$x$，如@def:fil-filter-limit所示。

设$X$紧致，$f \colon X \to Y$连续，且$Z = f(X)$。设$\mathcal{V}$是$Z$上的超滤子。满足$B \in \mathcal{V}$的集合$f^{-1}(B)$非空，因为$f$满射到$Z$，并且它们在交运算下封闭。因此它们构成$X$上的滤基，某个超滤子$\mathcal{U}$包含该滤基生成的滤子。由@thm:fil-compact-ultrafilters，对某个$x$有$\mathcal{U} \to x$。于是由@thm:fil-closure-filters的第2部分，把$f$看作映到$Z$的映射，得$f(\mathcal{U}) \to f(x)$。每个$B \in \mathcal{V}$都有$f^{-1}(B) \in \mathcal{U}$，所以$\mathcal{V} \subseteq f(\mathcal{U})$。两者都是超滤子（@prop:fil-image-ultrafilter），而超滤子是极大滤子，所以$\mathcal{V} = f(\mathcal{U})$收敛于$f(x)$。因此$Z$上的每个超滤子都收敛，从而$Z$紧致。
:::
