---
title: 答案与解法
---

## 自我检测

::: answer chk:cplt-recall
1. 否：序列 $1/n$ 是 $(0, \infty)$ 中没有极限的 Cauchy 序列。该空间是完全可度量化的，因为 $\log$ 是到 $\mathbb{R}$ 的同胚。
2. 是的。$\mathbb{R}$ 上的度量 $|\arctan x - \arctan y|$ 不完备，而 $\mathbb{R}$ 在通常度量下是完备的。
3. 若 $(x_k, f(x_k)) \to (x, y)$，则极限下有 $y \, x (1 - x) = 1$，因此得 $0 < x < 1$ 和 $y = f(x)$。函数 $1/x$ 在 $(0, 1)$ 上的图像不闭：点 $(x, 1/x)$ 当 $x \to 1$ 时趋于 $(1, 1)$，所以 $1$ 处的端点仍不完备。
:::

::: answer chk:cplt-gdelta
1. $[0, 1) = \bigcap_n (-1/n, 1)$.
2. 这里 $F = (-\infty, 0]$，且 $d(x, F) = x$，所以 $\rho(x, y) = |x - y| + |1/x - 1/y|$。
3. $[0, 1]$ 中的无理数是完备空间 $[0, 1]$ 中开集 $[0, 1] \setminus \{ q \}$ 的交集，因此由 @thm:cplt-alexandrov 可知它们是完全可度量化的。而 $[0, 1]$ 中的有理数不是：去掉一个有理数所得的集合构成可数个稠密开集，其交集为空，与 @cor:cplt-baire 矛盾。
:::

::: answer chk:cplt-polish
1. 第一个差值出现在索引 $2$ 处，所以 $d(x, y) = 2^{-2} = 1/4$。
2. 不是。点 $(2, 5, m, 0, 0, \dots)$（$m \in \mathbb{N}$）彼此距离为 $1/4$，因此没有子列收敛。
3. $1/x = (7 + \sqrt{2})/3 \approx 2.80$，所以 $a_1 = 2$。然后 $1/x - 2 = (1 + \sqrt{2})/3$，其逆为 $3/(1 + \sqrt{2}) = 3 (\sqrt{2} - 1) \approx 1.24$，所以 $a_2 = 1$。
:::

::: answer chk:cplt-baire
1. 是的。这是一个 Hausdorff 空间，每个点 $\alpha$ 都位于紧开集 $[0, \alpha]$ 中，因此它是局部紧的，且 @thm:cplt-baire-lch 适用。它不是可度量化的，所以 @cor:cplt-baire 不适用。
2. 在选择 $V_{n + 1}$ 时：集合 $V_n \cap U_{n + 1}$ 必须是开集，才能包含一个闭包在其内部的开集。
3. 在 $\mathbb{R}$ 中，集合 $\{ 0 \} \cup \{ 1/n : n \ge 1 \}$ 满足：每个点 $1/n$ 都是孤立点，而 $0$ 不是。
:::

::: answer chk:cplt-uniform
1. 它包含 $U_1$，因为 $|x - y| < 1$ 给出 $|x - y| < 1 + |x|$，而包含一个邻域的集合本身就是邻域。
2. $U_V = \{ (x, y) : |y - x| < 1 \}$，即度量 $|x - y|$ 下的集合 $U_1$。
3. 是的，当 $X$ 非空时。这个族是 $X \times X$ 上的滤子。每个成员都包含 $\Delta_X$，这种集合的逆也包含 $\Delta_X$，且 $V = \Delta_X$ 满足 $V \circ V = \Delta_X$。由于 $\Delta_X[x] = \{ x \}$，该拓扑是离散拓扑。
:::

## 练习题

::: solution exr:cplt-which-gdelta
1. $[0, 1) = \bigcap_n (-1/n, 1)$ 是一个 $G_\delta$ 集，因此由 @thm:cplt-alexandrov 可知它是完全可度量化的。
2. $\mathbb{Z}$是闭集，因此是一个$G_\delta$集，并且它是完备的。
3. 闭包 $K = \{ 0 \} \cup \{ 1/n \}$ 是闭集，该集合 $K \cap (\mathbb{R} \setminus \{ 0 \})$ 是 $G_\delta$ 集与开集的交。所以它是一个 $G_\delta$ 集。它的拓扑是离散的，离散度量是完备的。
4. 该集合可数，且没有孤立点。完备空间 $[0, 1]$ 中 @prop:baire-rationals 的证明表明它不是 $G_\delta$ 集，再由 @thm:cplt-gdelta-converse 可知它不是完全可度量化的。
:::

::: solution exr:cplt-sqrt2
我们有 $(\sqrt{2} - 1)(\sqrt{2} + 1) = 1$，所以 $1/(\sqrt{2} - 1) = 2 + (\sqrt{2} - 1)$。因此 $a_1 = 2$，算法继续使用同一个数。所有部分商都是 $2$，且 $x = (1, 1, 1, \dots)$ 时 $\Phi(x) = \sqrt{2} - 1$。
:::

::: solution exr:cplt-discrete-uniformity
滤子 $\mathcal{F}$ 是 Cauchy 滤子，当它包含集合 $A$ 满足 $A \times A \subseteq \Delta_X$，于是 $A = \{ x \}$。那么 $\mathcal{F}$ 是包含 $x$ 的所有集合构成的滤子。因拓扑离散，它收敛到 $x$。所以 $X$ 是完备的。
:::

::: solution exr:cplt-interval-metric
这里 $F = (-\infty, 0] \cup [1, \infty)$，且 $d(x, F) = \min(x, 1 - x)$，所以
$$ \rho(x, y) = |x - y| + \left| \frac{1}{\min(x, 1 - x)} - \frac{1}{\min(y, 1 - y)} \right| . $$
对 $n \ge 1$，两点都至多为 $1/2$，所以 $\rho(2^{-n}, 2^{-n - 1}) = 2^{-n - 1} + |2^n - 2^{n + 1}| = 2^{-n - 1} + 2^n$。这至少为 $2$，因此该序列对 $\rho$ 不是 Cauchy 序列。
:::

::: solution exr:cplt-closed-polish
完备度量空间的闭子集是完备的，开子集由 @thm:cplt-open-subset 可知是完全可度量化的。可分度量空间的子空间可分，因为该空间是第二可数的（@prop:metz-necessary）。设 $X = \{ x_1, x_2, \dots \}$ 为可数非空且没有孤立点的集合。集合 $X \setminus \{ x_n \}$ 是开稠集，其交集为空，与 @cor:cplt-baire 矛盾。
:::

::: solution exr:cplt-product-polish
设 $(x^{(m)})$ 是 $D$ 的 Cauchy 序列。由于 $D \ge 2^{-n} \min(d_n, 1)$，每个坐标序列 $(x^{(m)}_n)_m$ 是 $d_n$ 的 Cauchy 序列，收敛到某个 $x_n$。所以每个坐标上 $x^{(m)} \to x$，从而在乘积拓扑中收敛，再由 @thm:metz-countable-product 对 $D$ 收敛。关于可分性，取可数稠密集 $Q_n \subseteq X_n$ 和点 $a_n \in X_n$。满足对所有 $k$，当 $n \le k$ 时 $x_n \in Q_n$，当 $n > k$ 时 $x_n = a_n$ 的点构成可数集。它交到每个基本开集，因为基本开集只限制有限个坐标。
:::

::: solution exr:cplt-open-baire
设 $V$ 在 Baire 空间 $X$ 中是开集，且 $U_n$ 是 $V$ 的稠密开集。令 $W_n = U_n \cup (X \setminus \overline{V})$。每个 $W_n$ 是开集。它是稠密的：与 $V$ 相交的开集 $O$ 与 $U_n$ 相交，而不交 $V$ 的开集不交 $\overline{V}$，所以它属于 $W_n$。所以 $\bigcap_n W_n$ 在 $X$ 中稠密。非空开集 $O \subseteq V$ 与它相交，$W_n$ 中属于 $V$ 的点落在 $U_n$ 中。所以 $\bigcap_n U_n$ 在 $V$ 中稠密。

闭子空间未必是 Baire 空间。令 $X = (\mathbb{Q} \times \{ 0 \}) \cup (\mathbb{R} \times (0, 1))$。开集 $D = \mathbb{R} \times (0, 1)$ 完全可度量，且在 $X$ 中稠密。若 $U_n$ 是 $X$ 的稠密开集，则 $U_n \cap D$ 在 $D$ 中稠密且开，所以其交集在 $D$ 中稠密，从而在 $X$ 中也稠密。所以 $X$ 是 Baire 空间。它的闭子空间 $\mathbb{Q} \times \{ 0 \}$ 是 $\mathbb{Q}$ 的副本，而后者不是 Baire 空间。
:::

::: solution exr:cplt-lean
Mathlib 中有对每个 `BaireSpace` 的 Baire 定理，记为 `dense_iInter_of_isOpen`；也有关于 Polish 空间的 $G_\delta$ 子集的定理，记为 `IsGδ.polishSpace`。

```lean
import Mathlib

open Topology

theorem cplt_baire {X : Type*} [TopologicalSpace X] [BaireSpace X] (U : ℕ → Set X)
    (ho : ∀ n, IsOpen (U n)) (hd : ∀ n, Dense (U n)) : Dense (⋂ n, U n) :=
  dense_iInter_of_isOpen ho hd

theorem cplt_gdelta_polish {X : Type*} [TopologicalSpace X] [PolishSpace X] {s : Set X}
    (hs : IsGδ s) : PolishSpace s :=
  hs.polishSpace

#print axioms cplt_baire
#print axioms cplt_gdelta_polish
```

最后两行输出：

```text
'cplt_baire' depends on axioms: [propext, Classical.choice, Quot.sound]
'cplt_gdelta_polish' depends on axioms: [propext, Classical.choice, Quot.sound]
```

两个证明都使用了 `Classical.choice`。Baire 定理的证明在每一步选取一个开集，而 @thm:cplt-alexandrov 的证明选取交集为 $G$ 的开集 $U_n$，以及完备度量 $d$。
:::

::: solution exr:cplt-uniform-topology
1. 空集和 $X$ 是开集。开集的并是开集。若 $U_1[x] \subseteq O_1$ 且 $U_2[x] \subseteq O_2$，则 $(U_1 \cap U_2)[x] \subseteq O_1 \cap O_2$，且 $U_1 \cap U_2$ 是邻域。
2. 设 $O$ 是所有满足：对某个邻域 $W$ 有 $W[y] \subseteq U[x]$ 的点 $y$ 的集合。每个 $y \in O$ 属于 $U[x]$，因为 $y \in W[y]$。集合 $O$ 是开集：若 $W[y] \subseteq U[x]$ 且 $W' \circ W' \subseteq W$，则每个 $z \in W'[y]$ 满足 $W'[z] \subseteq W[y] \subseteq U[x]$，所以 $W'[y] \subseteq O$。最后，取 $W = U$ 使 $x \in O$。因此 $x$ 属于开集 $O \subseteq U[x]$。
3. 包含 $x$ 的开集包含某个 $U[x]$。反之，每个集合 $N \supseteq U[x]$ 包含第 2 部分中的开集 $O$，而后者包含 $x$。所以两种邻域一致。
:::

::: solution exr:cplt-nn-sigma-compact
1. 设 $K$ 是紧集。因为 $\mathcal{N}$ 是豪斯多夫空间，所以它是闭集。到第 $n$ 个坐标的投影是连续的，因此 $K$ 的像是离散空间 $\mathbb{N}$ 的紧子集，必为有限集。设 $b_n$ 是其中最大的元素。反过来，若 $K$ 是闭集，且有上界 $b$，那么 $K$ 就是 $\prod_n \{ 0, \dots, b_n \}$ 的闭子集。根据 @thm:tych-tychonoff，这个乘积空间是紧的，所以 $K$ 也是紧集。
2. 非空开集包含一个柱集 $N_s$，其中 $s$ 的长度为 $k$，而坐标 $k$ 在 $N_s$ 上无界。所以紧集的内部为空，又因它是闭集，所以是 nowhere dense 的。若 $\mathcal{N} = \bigcup_n K_n$ 且每个 $K_n$ 是紧的，则集合 $\mathcal{N} \setminus K_n$ 是稠密开集，其交集为空，与 @cor:cplt-baire 矛盾。
:::

::: solution exr:cplt-irrationals-nn
集合$\mathbb{P} \cap (k, k + 1)$（其中$k \in \mathbb{Z}$）在$\mathbb{P}$中是开的，并且覆盖了它。在每个集合上$\lfloor x \rfloor = k$都是常数，所以$x \mapsto (\lfloor x \rfloor, x - \lfloor x \rfloor)$是连续的。它的逆$(k, t) \mapsto k + t$是连续的。所以$\mathbb{P} \cong \mathbb{Z} \times (\mathbb{P} \cap (0, 1)) \cong \mathbb{Z} \times \mathcal{N}$，这由@thm:cplt-nn-irrationals得到。双射$\mathbb{Z} \to \mathbb{N}$是离散空间之间的同胚，并且$(k, x) \mapsto (k, x_0, x_1, \dots)$是同胚$\mathbb{N} \times \mathcal{N} \to \mathcal{N}$：它把基本集$\{ k \} \times N_s$映到柱集$N_{k s}$上。
:::

::: solution exr:cplt-cantor-nn
对每个 $N$，满足：对某个 $n \ge N$ 有 $y_n = 1$ 的 $y \in C$ 所构成的集合是柱集的并，因此是开集，而 $C_\infty$ 是这些集合的交。记该映射为 $\psi$。每个 $y \in C_\infty$ 唯一地分成块 $0^{k} 1$，所以 $\psi$ 是到 $C_\infty$ 的双射。$x$ 的前 $k + 1$ 项决定 $\psi(x)$ 的前 $x_0 + \dots + x_k + k + 1$ 项。所以 $\psi$ 连续。反之，$\psi^{-1}(y)$ 的前 $k + 1$ 项只依赖于 $y$ 到其第 $(k + 1)$ 项 $1$ 为止的部分。每个与此部分上 $y$ 一致的 $z \in C_\infty$ 具有相同的前 $k + 1$ 块。所以 $\psi^{-1}$ 连续。
:::

::: solution exr:cplt-alexandroff-paper
项表明，完备可分度量空间的$G_\delta$子集与某个完备度量空间同胚。用本章术语来说，波兰空间的$G_\delta$子集仍是波兰空间。@thm:cplt-alexandrov的证明不依赖可分性，其结论是豪斯多夫定理的一般形式。该结果对$F_\sigma$集不成立。集合$\mathbb{Q}$是可数个闭集$\{ q \}$的并，因此是$\mathbb{R}$中的$F_\sigma$集；由@prop:cplt-rationals，它不能被完全度量化。
:::

::: solution exr:cplt-weil-paper
设$F$在完备均匀空间$X$中是闭集；它的邻域是集合$U \cap (F \times F)$。设$\mathcal{G}$是$F$上的柯西滤子。包含$\mathcal{G}$中某元素的集合$A \subseteq X$构成$X$上的一个柯西滤子，且收敛于某个$x$。$x$的每个邻域都包含$\mathcal{G}$中的某元素，因此与$F$相交，且$x \in \overline{F} = F$。所以$\mathcal{G} \to x$属于$F$。

设$A$完备，且所在空间的拓扑是豪斯多夫的，并设$x \in \overline{A}$。对$x$的邻域$N$，集合$N \cap A$非空，并构成$A$上的滤子基。该滤子是一个柯西滤子：对均匀邻域$U$，取对称的$V$使$V \circ V \subseteq U$，于是$(V[x] \cap A)^2 \subseteq U$。因此它收敛于某个$a \in A$。若$a \ne x$，取$a$与$x$的不相交邻域$N_a$和$N_x$。该滤子包含$N_a$内的一个集合和集合$N_x \cap A$，因此包含它们的交集，而该交集为空。这是不可能的，故$x = a \in A$。
:::

::: solution exr:cplt-baire-thesis
1. $F_N$是闭集$\{ x : |f_m(x) - f_n(x)| \le \varepsilon \}$（其中$m, n \ge N$）的交集。对每个$x$，序列$f_n(x)$收敛，因此是柯西序列，于是存在$N$使$x \in F_N$。
2. 集合$O_\varepsilon$是开集。设$W$非空且是开集。由@exr:cplt-open-baire，$W$是贝尔空间，且它是集合$W \cap F_N$的并，其中各集合在$W$中闭。若这些集合都没有内点，则它们在$W$中的补集是$W$中的稠密开集，但交集为空。所以某个$W \cap F_N$包含一个非空开集，它位于$F_N$的内部。因此$W$与$O_\varepsilon$相交。设$x$在$F_N$的内部$G$中。对$y \in G$，取$|f_m(y) - f_N(y)| \le \varepsilon$中的$m \to \infty$；则$|f(y) - f_N(y)| \le \varepsilon$。由于$f_N$连续，存在$x$的邻域$G' \subseteq G$，使$|f_N(y) - f_N(x)| < \varepsilon$在$G'$上成立。在$G'$上有$|f(y) - f(x)| \le 3 \varepsilon$。
3. 在$\bigcap_k O_{1/k}$的任一点，对每个$k$，函数$f$在某个邻域内的变化至多为$3/k$。因此$f$在该点连续。该集合是可数个稠密开集的交，所以是稠密的。
:::
