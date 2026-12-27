---
title: 答案与解法
---

## 自我检测

::: answer chk:fsp-pointwise
1. 是的，对映射$0$：对每个$x$，数值$x/n$趋于$0$。由@prop:fsp-pointwise-product，该序列在$\mathbb{R}^{\mathbb{R}}$中收敛到$0$。
2. 是的，收敛到$0$。在$x = 0$处，所有值都是$0$。对$x > 0$，当$n$大时$1/n < x$成立，于是$f_n(x) = 0$。值$n$在增长，但每个点只看到其中一个。
3. 是的。映射$f \mapsto f(1) - f(0)$连续，因为每个投影都连续，且该集合是闭集$[0, \infty)$的原像。
:::

::: answer chk:fsp-uniform
1. 不是一致收敛：对每个$n$，在$x = n \pi/2$处的值都是$1$，所以$\rho(f_n, 0) = 1$。但在紧收敛拓扑中是的：在$[-a, a]$上有$|\sin(x/n)| \le a/n$。
2. 不是。在紧空间$[0, 1]$上，由@prop:fsp-comparison，这就是一致收敛。一致极限也是点态极限，而点态极限不连续，这正是@thm:nsp-uniform-limit所禁止的。
3. 取$K = \{ 1, 2 \}$和$\varepsilon = 1$。若$|g(x)| < 1$对$x = 1, 2$，则$|g(1)| < 1$和$|g(2)| < 3$。
:::

::: answer chk:fsp-compact-open
1. 它是所有满足$f(x) > 0$（对一切$x$成立）的连续函数组成的集合。它关于一致度量是开集：$f$在$[0, 1]$上有最小值$m > 0$，以$f$为中心、半径为$\min(m, 1)$的球包含在这个集合中。
2. 一个映射将$K \cup K'$映射到$U$当且仅当它将$K$映射到$U$且将$K'$映射到$U$。
3. 是的。映射$f \mapsto f(0)$连续，因为$V(\{ 0 \}, U)$是开集，且该集合是闭集$\{ 0 \}$的原像。
:::

::: answer chk:fsp-evaluation
1. 映射$y \mapsto 2 y$。
2. $H(x, t) = (1 - t) x$。于是$H_0$是恒等映射，且$H_1 = 0$。
3. 是的：映射$(t, x) \mapsto t x$连续，所以由@thm:fsp-exponential-law的第 1 部分，$\gamma$连续。但它关于一致度量不是路径：对$s \ne t$，有$\rho(\gamma(s), \gamma(t)) = \sup_x \min(|s - t| |x|, 1) = 1$。
:::

::: answer chk:fsp-ascoli
1. 是的：对该族的每个映射都有$|f(y) - f(x)| = |y - x|$，所以$\delta = \varepsilon$可行。在$x$处的值落在$[x, x + 1]$中，所以该族点态有界，由@thm:fsp-ascoli，它的闭包是紧的。
2. 不是：每个点处的值覆盖$\mathbb{R}$。该族等度连续，它的闭包不紧仅仅是因为缺少界。
3. 每个开覆盖中都有一个成员包含极限。这个成员包含从某下标开始的所有项，有限多个其他成员覆盖其余的项。如果$X$局部紧豪斯多夫，那么@thm:fsp-ascoli表明该序列等度连续。
:::

::: answer chk:fsp-looking-back
1. Ascoli 定理（@thm:fsp-ascoli）对乘积$\prod_x C_x$使用 Tychonoff 定理。指数律（@thm:fsp-exponential-law）的第 1 部分使用管引理。
2. 第 5 章定义了局部紧性并证明了管引理，第 11 章给出了@lem:cplt-lch-closures的小紧邻域，@thm:fsp-evaluation的证明用到了它。
:::

## 练习题

::: solution exr:fsp-neighbourhoods
点态邻域是 $\{ g : |g(0)| < 1 \}$。紧收敛的邻域是 $B_{[-1, 1]}(0, 1)$，即满足：在 $[-1, 1]$ 上，有 $|g(x)| < 1$ 的那些映射组成的集合。一致邻域是球 $\{ g : \rho(g, 0) < 1/2 \}$。映射 $g(x) = x^2/100$ 属于前两个邻域，因为在 $[-1, 1]$ 上，有 $g(0) = 0$ 和 $|g| \le 1/100$。它不属于第三个：当 $|x| \ge 10$ 时，有 $g(x) \ge 1$，所以 $\rho(g, 0) = 1$。
:::

::: solution exr:fsp-powers
逐点收敛成立：对每个 $x \in [0, 1)$，都有 $x^n \to 0$。在紧-开拓扑下也成立：紧集 $K \subseteq [0, 1)$ 中有一个最大点 $a < 1$，因此 $\sup_K x^n = a^n \to 0$，而 @thm:fsp-compact-open-metric 说明它收敛到 $0$。在一致度量下不成立。一致极限也是逐点极限，所以应是 $0$，但对每个 $n$，都有 $\sup_{[0, 1)} x^n = 1$。因此 $\rho(f_n, 0) = 1$。
:::

::: solution exr:fsp-homotopy-plane
设 $H((\cos s, \sin s), t) = (2 t + \cos s, \sin s)$。它连续，且 $H_0 = f$、$H_1 = g$。每个 $H_t$ 都是把圆 $f$ 按向量 $(2 t, 0)$ 平移得到的，所以每个 $H_t$ 都是单射。
:::

::: solution exr:fsp-pointwise-product
设 $f_i \to f$，$x \in X$。设 $U$ 是 $Y$ 的开集，且 $f(x) \in U$。集合 $\{ g : g(x) \in U \}$ 是 $f$ 的开邻域，所以由 @def:fil-net-limit 可知，从某个下标起，对所有下标 $i$ 都有 $f_i$。于是对这些 $i$，有 $f_i(x) \in U$，所以 $f_i(x) \to f(x)$。

反过来，设对每个$f_i(x) \to f(x)$，有$x$，且设$W$是$f$的一个邻域。它包含一个基本集$\{ g : g(x_k) \in U_k \text{ for } k = 1, \dots, m \}$，该基本集包含$f$。对每个$k$，存在一个下标$i_k$，使得对所有$i \ge i_k$都有$f_i(x_k) \in U_k$。这个下标集合是有向的，因此存在一个$i_0$，使得对每个$k$都有$i_0 \ge i_k$。对于$i \ge i_0$，映射$f_i$位于该基本集中，所以$f_i \to f$。
:::

::: solution exr:fsp-discrete
每个子集都是 $X$ 的开集，所以每个原像都是开集，每个映射都连续。$X$ 中的每个点都是开集，所以 $X$ 中的紧集能被有限多个点覆盖，因此该集合是有限的。设 $K = \{ x_1, \dots, x_k \}$，
$$ V(K, U) = \{ f : f(x_1) \in U \} \cap \dots \cap \{ f : f(x_k) \in U \} , $$
乘积拓扑中子基本集的有限交。反过来，乘积拓扑的每个子基本集 $\{ f : f(x) \in U \}$ 都是 $V(\{ x \}, U)$。所以每个子基都属于另一个拓扑，因此两个拓扑相等。
:::

::: solution exr:fsp-convex
设$f, g \colon X \to C$连续，且设$H(x, t) = (1 - t) f(x) + t g(x)$。由于$C$是凸集，故$H(x, t) \in C$。映射$H$是连续的，因为连续映射的和与积仍是连续的。因此$H$是从$f$到$g$的同伦。由@thm:fsp-exponential-law的第一部分可知，映射$t \mapsto H_t$是$C(X, C)$中从$f$到$g$的一条路径。所以当$C$非空时，$C(X, C)$是路径连通的。@prop:fsp-homotopy-paths的这一部分无需对$X$施加条件，因此该结论对每个空间$X$成立。
:::

::: solution exr:fsp-lean
Mathlib 给 $C(X, Y)$赋予紧开拓扑。求值是 `continuous_eval`，指数律的两部分分别是 `ContinuousMap.curry` 和 `ContinuousMap.uncurry`。

```lean
import Mathlib

theorem fsp_eval {X Y : Type*} [TopologicalSpace X] [TopologicalSpace Y] [LocallyCompactSpace X] :
    Continuous (fun p : C(X, Y) × X => p.1 p.2) :=
  continuous_eval

theorem fsp_curry {X Y Z : Type*} [TopologicalSpace X] [TopologicalSpace Y] [TopologicalSpace Z]
    (f : C(X × Y, Z)) : ∃ g : C(X, C(Y, Z)), ∀ x y, g x y = f (x, y) :=
  ⟨f.curry, fun _ _ => rfl⟩

theorem fsp_uncurry {X Y Z : Type*} [TopologicalSpace X] [TopologicalSpace Y] [TopologicalSpace Z]
    [LocallyCompactSpace Y] (g : C(X, C(Y, Z))) : ∃ f : C(X × Y, Z), ∀ x y, f (x, y) = g x y :=
  ⟨g.uncurry, fun _ _ => rfl⟩

#print axioms fsp_eval
#print axioms fsp_curry
#print axioms fsp_uncurry
```

最后三行打印：

```text
'fsp_eval' depends on axioms: [propext, Classical.choice, Quot.sound]
'fsp_curry' depends on axioms: [propext, Classical.choice, Quot.sound]
'fsp_uncurry' depends on axioms: [propext, Classical.choice, Quot.sound]
```

Mathlib 的`LocallyCompactSpace`只要求每个点都有紧邻域基，不要求豪斯多夫条件，所以这些命题比@thm:fsp-evaluation更一般。按定义，两个映射`curry`和`uncurry`与$f$和$g$一致，所以`rfl`使这些等式成立。证明它们连续时用到了`Classical.choice`，并依赖紧集的一般性质。
:::

::: solution exr:fsp-closure-dense
设 $h \in \mathbb{R}^{[0, 1]}$，设 $W$ 是 $h$ 的一个邻域。它包含一个基本集，由点 $x_1 < \dots < x_k$ 和开区间 $U_i \ni h(x_i)$ 给出。设 $g$ 是满足下列条件的映射：在 $[0, x_1]$ 上取 $h(x_1)$，在 $[x_k, 1]$ 上取 $h(x_k)$，在每个 $[x_i, x_{i + 1}]$ 上作线性插值，使得 $g(x_i) = h(x_i)$。那么 $g$ 连续，且 $g(x_i) = h(x_i) \in U_i$，所以 $g \in W$。每个点的每个邻域都与 $C([0, 1], \mathbb{R})$ 相交，所以这个集合是稠密的。
:::

::: solution exr:fsp-eval-rationals
首先，紧集 $K \subseteq \mathbb{Q}$ 的内部为空。若 $K$ 包含 $(a, b) \cap \mathbb{Q}$ 且 $a < b$，取无理数 $r \in (a, b)$ 和有理数 $q_n \in (a, b)$ 使 $q_n \to r$。序列 $(q_n)$ 的每个子列都在 $\mathbb{R}$ 中趋于 $r$，所以在 $\mathbb{Q}$ 中没有极限。紧度量空间是序列紧的，矛盾。

设 $0$ 也表示零映射，并假设 $\operatorname{ev}$ 在 $(0, 0)$ 处连续。存在零映射的一个邻域 $W$，以及 $\mathbb{Q}$ 中的开集 $N \ni 0$，使得 $\operatorname{ev}(W \times N) \subseteq (-1, 1)$。可以取 $W = V(K_1, U_1) \cap \dots \cap V(K_m, U_m)$，使对每个 $j$ 都有 $0 \in U_j$。设 $K = K_1 \cup \dots \cup K_m$，它是紧集。它内部为空，所以存在 $q \in N$ 不在 $K$ 中。若 $K$ 为空，令 $g = 2$。否则 $K$ 是闭集，所以 $d(q, K) > 0$。令
$$ g(x) = 2 \min \bigl( 1, d(x, K)/d(q, K) \bigr) . $$
然后$g$是连续的，$g = 0$在每个$K_j$上成立，因此$g \in W$，且$g(q) = 2$。所以$\operatorname{ev}(g, q) \notin (-1, 1)$，矛盾。
:::

::: solution exr:fsp-metric-r
记 $p_n(f, g) = \min(\sup_{|x| \le n} |f(x) - g(x)|, 1)$。每个 $p_n$ 都对称，并满足三角不等式，所以 $D$ 也满足，且 $D \le 1$。若 $D(f, g) = 0$，则对每个 $[-n, n]$ 有 $f = g$，所以 $f = g$。因此 $D$ 是度量。

这两个拓扑一致。设 $0 < \varepsilon < 1$，$K \subseteq [-n, n]$ 为紧集。若 $D(f, g) < 2^{-n} \varepsilon$，则 $p_n(f, g) < \varepsilon$，所以 $g \in B_K(f, \varepsilon)$。因此每个集合 $B_K(f, \varepsilon)$ 对 $D$ 都是开集，因为其中每一点 $g$ 都有一个这样的集合 $B_K(g, \delta)$ 包含在它里面。反过来，设 $r > 0$，取 $N$ 使 $2^{-N} < r/2$。若 $g \in B_{[-N, N]}(f, r/2)$，则对 $n \le N$ 有 $p_n(f, g) < r/2$，且
$$ D(f, g) < \sum_{n \le N} 2^{-n} \frac{r}{2} + \sum_{n > N} 2^{-n} < \frac{r}{2} + 2^{-N} < r . $$
所以每个$D$-球对紧收敛而言都是开集。由@thm:fsp-compact-open-metric可知，这就是紧开拓扑。

设$(f_k)$是$D$的柯西序列。第一个估计表明，$(f_k)$在每个$[-n, n]$上是一致柯西序列。由@prop:nsp-uniformly-cauchy知，它在$[-n, n]$上一致收敛，且各区间上的极限值相同。因此，$f_k \to f$在每个$[-n, n]$上一致成立，且由@thm:nsp-uniform-limit知，$f$在每个$(-n, n)$上连续。所以$f$是连续的，且由第二个估计得$D(f_k, f) \to 0$。
:::

::: solution exr:fsp-regular
对每个 $K \subseteq X$ 和每个闭集 $F$，集合 $\{ f : f(K) \subseteq F \}$ 是闭集。它的补集是 $x \in K$ 的并为开集 $V(\{ x \}, Y \setminus F)$ 所得之集。

空间 $Y$ 是正则的，所以是豪斯多夫空间，而 $C(X, Y)$ 由 @prop:fsp-hausdorff 也是豪斯多夫空间。所以它是 $T_1$ 空间，可以用 @prop:sax-regular-nbhd。设 $f \in W = V(K_1, U_1) \cap \dots \cap V(K_m, U_m)$。固定 $j$。每个 $y \in f(K_j)$ 都有一个开集 $O_y \ni y$，满足 $\overline{O_y} \subseteq U_j$。这些集合中有限多个覆盖紧集 $f(K_j)$；令 $O_j$ 为它们的并集。那么 $\overline{O_j}$ 是这些闭包的并，所以 $\overline{O_j} \subseteq U_j$。现在
$$ f \in V(K_j, O_j) \subseteq \{ g : g(K_j) \subseteq \overline{O_j} \} \subseteq V(K_j, U_j) . $$
中间这些集合对 $j$ 取交集，得到一个闭集。它包含开集 $\bigcap_j V(K_j, O_j) \ni f$，并且包含在 $W$ 中。所以 $C(X, Y)$ 是正则的。
:::

::: solution exr:fsp-ascoli-sin
这族映射在 $0$ 处不等度连续。设 $N$ 是 $0$ 的一个邻域，取 $y \in N$ 使 $y > 0$。对 $t = \pi/(2 y)$，有 $|f_t(y) - f_t(0)| = 1$。所以不存在 $N$ 对 $\varepsilon = 1/2$ 成立。由 @thm:fsp-ascoli 可知，这族映射的闭包不紧。

映射 $(t, x) \mapsto \sin(t x)$ 在 $[-1, 1] \times \mathbb{R}$ 上连续。由 @thm:fsp-exponential-law 的第一部分，从 $[-1, 1]$ 到 $C(\mathbb{R}, \mathbb{R})$ 的映射 $t \mapsto f_t$ 连续。所以由 @thm:tcpt-image 可知，它的像 $\{ f_t : |t| \le 1 \}$ 是紧集。
:::

::: solution exr:fsp-fox-paper
Fox 取空间 $X$、空间 $Y$ 和连续映射 $X \to Y$ 的集合 $F$。若映射 $h \colon X \times T \to Y$ 关于 $x$ 连续，就给出映射 $h^* \colon T \to F$。他问：能否在 $F$ 上给一个拓扑，使得对所有空间 $T$，$h^*$ 连续当且仅当 $h$ 连续 [@fox1945]？当 $T = [0, 1]$ 时，$h$ 是同伦，$h^*$ 是 $F$ 中的路径，所以这样的拓扑使同伦等同于路径。这就是 @prop:fsp-homotopy-paths。

Fox 指出，当 $X$ 是局部紧空间时，紧-开拓扑具有这一性质。这就是 @thm:fsp-exponential-law 把两个因子顺序对调后的形式。他还证明：对可分度量空间 $X$，只有当 $X$ 局部紧时，这样的拓扑才存在。所以一般情形下，我们定理的第二部分需要对 $Y$ 加条件。
:::

::: solution exr:fsp-arens-paper
设 $\tau$ 是 $C(X, Y)$ 上的拓扑，使 $\operatorname{ev}$ 连续。我们证明每个 $V(K, U)$ 对 $\tau$ 都是开集。设 $f \in V(K, U)$。对每个 $x \in K$，有 $\operatorname{ev}(f, x) = f(x) \in U$。由 $\operatorname{ev}$ 的连续性，存在 $\tau$-开集 $W_x \ni f$ 和开集 $N_x \ni x$，使得对所有 $g \in W_x$ 和 $y \in N_x$，都有 $g(y) \in U$。这是关于紧集 $\{ f \} \times K$ 的管状引理。有限多个集合 $N_{x_1}, \dots, N_{x_m}$ 覆盖 $K$。令 $W = W_{x_1} \cap \dots \cap W_{x_m}$，它是包含 $f$ 的 $\tau$-开集。对 $g \in W$ 和 $y \in K$，取 $i$ 使 $y \in N_{x_i}$；那么 $g(y) \in U$。所以 $W \subseteq V(K, U)$，因此 $V(K, U)$ 是 $\tau$-开集。

所以$\tau$比紧-开拓扑更细，而且对$X$不加任何条件。若$X$是局部紧豪斯多夫空间，紧-开拓扑本身就使$\operatorname{ev}$连续（@thm:fsp-evaluation）。因此它是最粗的这类拓扑@arens1946。
:::

::: solution exr:fsp-ascoli-paper
阿斯科利研究闭区间$[a, b]$[@ascoli1884]上的一个曲线族$y = f(x)$。他的条件要求：对每个$\varepsilon > 0$，存在同一个$\delta > 0$，使得只要$|x - x'| < \delta$成立，就有$|f(x) - f(x')| < \varepsilon$对所有曲线同时成立。用N3的话说，这个曲线族是一致等度连续的（@def:asc-uniformly-equicontinuous）。在紧区间上，这等价于在每点处等度连续（@thm:asc-uniform-equicontinuity），因此按本章的说法，这个曲线族是等度连续的。若函数值再有界，阿斯科利定理就保证存在一致收敛的子列，而阿泽拉证明了其逆命题[@arzela1895]。
:::
