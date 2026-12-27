---
title: 答案与解法
---

## 自我检测

::: answer chk:msbl-opening
1. 设$m'(B) = m(f^{-1}(B))$对$B \subseteq T$成立。原像保持不交并，所以性质3成立。性质2是对$f$的假设，而$m'(T) = m(S) = 1$。
2. 它在第一步就失败了：$A_n \in U$推出$5 > n$，所以$A_n \notin U$对$n \ge 5$成立。事实上，这个$U$对所有交都封闭。两个函数在$U$的某个集合上相等，当且仅当它们在$5$处的值相同。由于$f_n(5) = \max(5 - n, 0)$，满足$n \ge 5$的函数$f_n$在这样的集合上相等。
3. 如果不是这样，那么每个集合$S \setminus g^{-1}(\{n\})$都属于$U$。它们的交是空的，而空集也会属于$U$。
:::

::: answer chk:msbl-measurable
1. 是的。每个包含$0$的集合，其交也包含$0$。所以如果没有“非主”这个条件，每个不可数基数都会是可测的。
2. 至少有一个$B_n$是大的，因为可数多个测度为$0$的集合，其并集的测度为$0$。如果这些集合两两不交，那么恰有一个是大的。如果不是，则可以有多个是大的。
3. 对每个$\xi < \kappa$，集合$\kappa \setminus \{\xi\}$属于$U$。这些是$\kappa < \kappa^+$个集合，它们的交是空的。
4. 它不会失败。我们有$2^\omega \ge \omega_1$，而$\omega$个集合$A_\alpha$的交是大的，因为$U$是$\aleph_1$-完备的。所以，$\omega_1$上不存在非主$\aleph_1$-完备超滤子。这是@thm:club-ulam的第二个证明。
:::

::: answer chk:msbl-normal
1. 在$f$下取原像保持交，所以$D$是$\kappa$-完备的。每个$f^{-1}(\{\gamma\})$至多有一个元素，所以$D$是非主的。后继序数集属于$D$。设$g(\alpha + 1) = \alpha$，并对其余的$\xi$设$g(\xi) = 0$。那么$g(\xi) < \xi$在一个属于$D$的集合上成立。但$g$对每个值$\gamma$只在一个后继处取到，所以它在$D$中的任何集合上都不是常数。
2. 大集合上的恒等函数。如果$g <_U \mathrm{id}$，那么$g$在某个大集合上是常数，因此$g \notin \mathcal{F}$。所以恒等函数是$\mathcal{F}$中的最小函数。如果$h$是另一个这样的函数，那么$h <_U \mathrm{id}$和$\mathrm{id} <_U h$都不成立，于是$h =_U \mathrm{id}$。
3. 从开头说起：$\omega_1$不可测，所以它上面没有正规超滤子。我们仍然可以为每个$\alpha$选一个只有一种颜色的不可数集$H_\alpha$。但不可数集的对角交可能是$\{0\}$。
4. 颜色可以有无穷多种，只要少于$\kappa$种。有$\kappa$种颜色时，定理不成立。只有$\kappa$个二元组，所以我们可以给每个二元组涂不同的颜色。这样，就没有三点集合是同色的。
:::

::: answer chk:msbl-ultrapower
1. 元素$[c_\emptyset]$。它在$=_U$下的类由所有满足$\{s : f(s) = \emptyset\} \in U$的$f$组成。在这样的$f$中，大集合之外的部分可以取任意值。
2. 公式“$z = \{x, y\}$”在每个$s$处对$f(s), a(s), b(s)$成立。由@thm:msbl-los，它在$M$中对$[f], [a], [b]$成立。因为$M$是传递的，所以它在$\mathbf{V}$中也成立。
3. 在$\neg \varphi$这一步。对一般的滤子，$A \notin U$不推出$S \setminus A \in U$。
4. 序列$([f_n])_{n \in \omega}$存在于$\mathbf{V}$中。这个语句只说，*超幂中的元素*都不满足这个序列的定义。所以$\operatorname{Ult}(\mathbf{V}, U)$中没有元素能表示这个序列。
:::

::: answer chk:msbl-embedding
1. 对$\alpha < \kappa$，我们有$\alpha = j(\alpha)$；并且$j(\alpha) \in j(X)$当且仅当$\alpha \in X$。如果$X \subseteq \beta < \kappa$，那么$j(X) \subseteq j(\beta) = \beta$。所以$j(X) = X$。
2. 因为$\kappa = [\mathrm{id}]$，函数$\xi \mapsto \xi + 1$表示$\kappa + 1$，而$\xi \mapsto 2^{|\xi|}$表示$(2^\kappa)^M$。这正是这些序数的定义，由@thm:msbl-los保证。
3. 不行。$j(\alpha) = \alpha$的上确界是$\kappa$，而$\kappa < j(\kappa)$。
4. 不行。数和$\omega$有$\Delta_0$定义，所以$j(n) = n$且$j(\omega) = \omega$。于是$\kappa > \omega$，由@thm:msbl-embedding的第2部分，$\kappa$是可测的。于是它不可达，而$\omega_1$不可达不成立。
:::

::: answer chk:msbl-scott
1. 最后，我们仍然得到$M = \mathbf{V}$，且$\kappa$和$j(\kappa)$都是可测的。但两个不同的可测基数并不矛盾。对任何$\kappa$，我们可以改用$U \notin M$。
2. 是的，例如 $N = \mathbf{L}$。如果可测基数是协调的，反过来也可能。设 $\kappa$ 在 $N = \mathbf{L}[U]$（@exr:msbl-l-of-u）中可测，并设 $\mathbf{V} = N[G]$，其中 $G$ 使 $\kappa$ 成为可数的。那么，对编码 $U \cap N$ 和 $G$ 的集合 $A$，有 $\mathbf{V} = \mathbf{L}[A]$。在 $\mathbf{V}$ 中的可测基数 $\mu$ 大于 $\kappa$，所以 $A \in V_\mu$。这与 @ex:msbl-l-of-real 矛盾。
3. 正是具有主$U$的那些。由@thm:msbl-ultrapower-wf，超滤子 $U$ 必须是可数完备的。非主的超滤子会通过@prop:msbl-least产生一个可测基数。
:::

::: answer chk:msbl-reals-of-l
1. 可数的 $X$ 有一个坍缩 $L_\beta$，其序数为可数的 $\beta$。证明的最后一步把每个 $x \in P$ 写成 $\pi(y)$，为此坍缩必须是整个 $L_\kappa$。所以我们需要$|X| = \kappa$。
2. 不对。$B$ 的坍缩是 $L_\kappa$，所以 $B$ 包含 $\kappa$ 个序数。在证明中会有 $\kappa$ 种颜色，而@thm:msbl-rowbottom需要更少。
3. 是的。由@thm:msbl-silver，它在 $\mathbf{L}$ 中是不可达的。$\aleph_0, \aleph_1, \aleph_2, \dots$ 是 $\mathbf{V}$ 的共尾序列，而这个序列不是 $\mathbf{L}$ 的元素。
:::

::: answer chk:msbl-hierarchy
1. 这个偏序集有$\kappa$个元素。因此 $\kappa$ 是 $\kappa$ 个集合 $A^0_r \cup A^1_r$ 的并，且它们都可以具有测度 $0$。事实上 $\kappa$ 在 $M[G]$ 中是可数的。
2. 先用理论1的偏序集在 @cor:msbl-ch 中力迫 CH。在新模型 $\kappa$ 中，$\aleph_n^{\aleph_0} = \aleph_n$ 对 $n \ge 1$ 成立。然后用有 $\aleph_n < \kappa$ 个元素的 $\operatorname{Fn}(\omega_n \times \omega, 2)$ 力迫。由@thm:cnch-continuum得到$2^{\aleph_0} = \aleph_n$，而 $\kappa$ 仍是可测的。
3. 设 $j : \mathbf{V} \to M$ 满足$V_{\kappa + 2} \subseteq M$，并设 $U$ 是 $\kappa$ 上的非主 $\kappa$-完全超滤子。则 $U \in V_{\kappa + 2}$，所以 $U \in M$，且 $\kappa$ 在 $M$ 中可测。因此“在 $j(\kappa)$ 之下有一个可测基数”在 $M$ 中成立。由初等性，在 $\kappa$ 之下也有一个。
4. 对 $\lambda = \kappa$，由@prop:msbl-closure它满足两个条件。对 $\lambda = \kappa^+$，它不满足。假设 $\alpha < \kappa^+$ 的 $j(\alpha)$ 序列在 $M$ 中。它在 $j(\kappa^+)$ 中共尾，因为从 $\kappa$ 到 $\kappa^+$ 的函数有界。所以 $j(\kappa^+)$ 在 $M$ 中的共尾性至多为 $\kappa^+ < j(\kappa^+)$。但 $j(\kappa^+)$ 在 $M$ 中是正则的。
:::

::: answer chk:msbl-computing
1. $a = 1$ 时，红色有 $2, 4, 6, 8$，蓝色有 $3, 5, 7$，所以 $H_1 = \{2, 4, 6, 8\}$。从此所有对都是蓝色。列表是 $1$（红色），$2$，$4$，$6$（蓝色），$8$（空闲），结果是 $\{2, 4, 6, 8\}$。它尽可能地大：蓝色集合只有偶数或只有奇数。红色集合至多有一个偶数和一 个奇数。
2. 大小是 $100, 33, 11, 4, 1, 0$。所以 $t(100) = 5$ 和 $h(100) = 1 + \lceil 4 / 3 \rceil = 3$。
3. 这给出 $t(6) = 3$ 和 $h(6) = 2$，所以只有两个点。这个界比事实弱。
:::

## 习题

::: solution exr:msbl-principal
如果所有集合 $A_i$ 都包含 $a$，那么对任意个集合，$\bigcap_i A_i$ 包含 $a$。反过来，设 $\mu > 2^{|S|}$。那么 *所有* 集合在 $U$ 中的交 $A$ 属于 $U$，所以它有一个元素 $a$。集合 $S \setminus \{a\}$ 不包含 $A$，所以它不属于 $U$。因此 $\{a\} \in U$，且 $U$ 是主的。
:::

::: solution exr:msbl-small-unions
集合 $N$ 的测度为 $0$ 当且仅当 $S \setminus N \in U$。由德摩根律，$S \setminus \bigcup_i N_i = \bigcap_i (S \setminus N_i)$。所以关于集合 $N_i$ 的并的陈述是关于它们补集的交的陈述。

把 $S$ 切成少于 $\mu$ 份。如果它们的测度都是 $0$，那么 $S$ 的测度会是 $0$。所以有一份是大的。两个大份的交会是 $\emptyset \in U$。
:::

::: solution exr:msbl-omega
在 $\omega$ 上存在非主超滤子（@thm:club-ultrafilter-exists），并且每个超滤子对少于 $\omega$ 个集合的交封闭。所以只有“不可数”不成立。证明的两部分对 $\omega$ 都成立：有限个有限集的并是有限的，且 $2^n < \omega$ 对 $n < \omega$ 成立。

不存在这样的超滤子。设 $f(n) = n - 1$ 对 $n > 0$ 和 $f(0) = 0$ 成立。那么 $f(n) < n$ 在一个大的集合上成立。但 $f$ 每个值至多取两次，而有限集的测度为 $0$。
:::

::: solution exr:msbl-not-moved
函数 $f$ 把 $\kappa$ 切成至多 $\omega_5 < \kappa$ 份。所以它在一个大的集合上取常值 $\beta$，且 $[f] = [c_\beta] = j(\beta) = \beta$。由@prop:msbl-identity，$j(\omega) = \omega$ 和 $j(\omega_5) = \omega_5$。由初等性，$j(\{3, \omega\}) = \{j(3), j(\omega)\} = \{3, \omega\}$。又由初等性，$j(\kappa + \alpha) = j(\kappa) + j(\alpha)$，且 $j(\alpha) = \alpha$。
:::

::: solution exr:msbl-small-sets
每个集合 $\{a\}$ 的测度为 $0$，因为 $U$ 是非主的。集合 $A$ 是 $|A| < \kappa$ 个这种集合的并。所以由@exr:msbl-small-unions，它的测度为 $0$。

作为例子，取 $\kappa$ 上的非主 $\kappa$-完全超滤子 $D$，并设 $U = \{A \subseteq \kappa^+ : A \cap \kappa \in D\}$。这是 $D$ 在 $\kappa$ 嵌入到 $\kappa^+$ 下的像。所以它是 $\kappa$-完全且非主的，而 $\kappa$ 本身是其中的一个大集合。
:::

::: solution exr:msbl-club
设 $f(\xi) = \sup(C \cap \xi)$，其中 $\sup \emptyset = 0$。设 $\xi \notin C$ 和 $\xi > 0$。那么 $f(\xi) < \xi$，因为 $C$ 是闭的。假设 $C \notin U$。那么 $f(\xi) < \xi$ 在与 $C$ 不相交的大集合 $A$ 上成立。所以 $f$ 在大集合 $B \subseteq A$ 上取常值 $\gamma$。设 $\delta$ 是 $C$ 中在 $\gamma$ 之上的元素。对 $\xi > \delta$，有 $f(\xi) \ge \delta > \gamma$，所以 $B \subseteq \delta + 1$。这个集合有少于 $\kappa$ 个元素，矛盾。

在嵌入下：$j(C)$ 在 $j(\kappa)$ 中是闭的，由初等性。我们有 $j(C) \cap \kappa = C$，并且这在 $\kappa$ 中是无界的。所以 $\kappa \in j(C)$。由于 $U$ 是正规的，$\kappa = [\mathrm{id}]$，而 @prop:msbl-identity 的第3部分给出 $C \in U$。
:::

::: solution exr:msbl-regular-cardinals
序数 $\alpha > 0$ 是无穷正则基数当且仅当 $\operatorname{cf} \alpha = \alpha$ 且 $\alpha > 1$。假设命题不成立。$\operatorname{cf} \alpha < \alpha$ 在一个大集合上成立。所以有一个 $\gamma < \kappa$ 和一个大的 $A$，使得对所有 $\alpha \in A$ 都有 $\operatorname{cf} \alpha = \gamma$。

对于$\alpha \in A$选择$c_\alpha : \gamma \to \alpha$，使得$\alpha$是所有$c_\alpha(\delta)$之上的最小序数。对每个$\delta < \gamma$，映射$\alpha \mapsto c_\alpha(\delta)$在$A$上低于恒等映射。因此，它在一个大集合$A_\delta \subseteq A$上取常值$e(\delta)$。$\gamma < \kappa$个集合$A_\delta$的交集是大的。但其中每个$\alpha$都是所有$e(\delta)$之上的最小序数。因此它至多有一个元素，矛盾。
:::

::: solution exr:msbl-gch
设 $U$ 是 $\kappa$ 上的正规超滤子，使 $2^\alpha = \alpha^+$ 在 $U$ 中的一个集合上成立。如果对每个无穷基数 $\alpha < \kappa$ 等式都成立，那么每个正规超滤子都有这个性质，因为由@prop:msbl-many-inaccessibles，$\kappa$ 以下的无穷基数构成它的一个集合。由@thm:msbl-los，句子 $2^\kappa = \kappa^+$ 在 $M$ 中成立，因为 $\kappa = [\mathrm{id}]$。所以在 $M$ 中有一个从 $\mathcal{P}(\kappa)$ 到 $(\kappa^+)^M$ 的双射。由@prop:msbl-closure，$M$ 包含 $\kappa$ 的所有子集。$\mathbf{V}$ 的基数 $\kappa^+$ 也是 $M$ 中的基数，所以 $(\kappa^+)^M \le \kappa^+$。因此在 $\mathbf{V}$ 中有 $2^\kappa \le \kappa^+$。
:::

::: solution exr:msbl-v-kappa
由@lem:msbl-critical的第3部分，每个 $x \in V_\kappa$ 满足 $x = j(x) \in M$。秩是绝对的，所以 $V_\kappa = (V_\kappa)^M \in M$。设 $X \subseteq V_\kappa$。对 $x \in V_\kappa$，有 $x \in X$ 当且仅当 $x = j(x) \in j(X)$。所以 $X = j(X) \cap V_\kappa$，且这个集合在 $M$ 中。因此 $V_{\kappa + 1} \subseteq M$。

超滤子 $U$ 是 $\kappa$ 的子集族，所以 $U \in V_{\kappa + 2}$。由@prop:msbl-closure的第3部分，$U \notin M$。
:::

::: solution exr:msbl-principal-ult
我们有 $f =_U g$ 当且仅当 $f(a) = g(a)$，且 $f \in_U g$ 当且仅当 $f(a) \in g(a)$。所以 $[f] \mapsto f(a)$ 是良定义的单射，并且在两个方向上都保持关系。每个集合 $x$ 是 $c_x$ 在 $a$ 处的值。所以这个映射是到传递类 $\mathbf{V}$ 的同构。由@thm:msbl-ultrapower-wf中的唯一性，它就是坍缩。所以 $M = \mathbf{V}$ 且 $j(x) = c_x(a) = x$。
:::

::: solution exr:msbl-limits
设 $U$ 是正规的。由@prop:msbl-many-inaccessibles的证明，$\mathbf{V}$ 的每个不可达基数在 $M$ 中也是不可达的。在 $\kappa$ 以下有 $\kappa$ 个这样的基数。所以“$\kappa$ 是类型为 的不可达基数的不可达极限”在 $M$ 中成立。由于 $\kappa = [\mathrm{id}]$，具有这个性质的 $\alpha < \kappa$ 的集合 $A$ 在 $U$ 中。所以它有 $\kappa$ 个元素。

每个 $\alpha \in A$ 在 $M$ 中具有同样的性质，且 $A$ 在 $\kappa$ 中无界。所以 $\kappa$ 在 $M$ 中是这种新类型的基数的不可达极限。和以前一样，一个大的 $\alpha < \kappa$ 集合具有这个性质。
:::

::: solution exr:msbl-tree-property
由于$T$有$\kappa$层，每层少于$\kappa$个节点，因此$|T| = \kappa$。所以集合$T$上存在一个非主的$\kappa$-完全超滤子$U$。设$\alpha < \kappa$。因为$\kappa$是正则的，所以第$\alpha$层及以下各层的节点构成的集合少于$\kappa$个元素。因此第$\alpha$层以上的节点集合是大的。每个这样的节点都恰好位于第$\alpha$层的一个节点之上。这会把一个大集合分成少于$\kappa$个部分。所以第$\alpha$层中恰有一个$x_\alpha$，使得$B_\alpha = \{y \in T : x_\alpha < y\}$是大的。

设$\alpha < \beta$。集合$B_\alpha \cap B_\beta$是大的，因此包含一个元素$y$。$y$以下的节点是全序排列的，而$x_\alpha$和$x_\beta$是其中两个。所以$x_\alpha < x_\beta$。因此节点$x_\alpha$构成一条与每一层都相交的分支。
:::

::: solution exr:msbl-iterate
1. 命题“$U$是$\kappa$上的非主$\kappa$-完全超滤子”应用$j$。所以$M$中的@prop:msbl-identity表示$\operatorname{crit}(k) = j(\kappa)$。
2. 在$\mathbf{V}$中，集合$j(x)$是公式$\chi(U, x)$的值：“由$U$作超幂时的元素$[c_x]$”。由初等性，$j(j(x))$是$M$中对$j(U)$和$j(x)$取$\chi$所得的值，而这正是$k(j(x))$。

   类$M$由公式$\mu(U, \cdot)$定义。在$M$中，把公式中的$j(U)$换成相应的对象后，同一公式定义了$N$。设$a \in M$，并设$\varphi$是一个公式。那么“$\varphi^M(a)$”是关于$U$和$a$的命题。由初等性，它成立当且仅当$\varphi^N(j(a))$成立。因此$j \restriction M$是一个到$N$的初等嵌入。这两个映射不同：$k(\kappa) = \kappa$，因为$\kappa < j(\kappa) = \operatorname{crit}(k)$，但$j(\kappa) > \kappa$。
3. 对于$X \subseteq \kappa \times \kappa$，令$X_\alpha = \{\beta : (\alpha, \beta) \in X\}$。如果$X \notin U^2$，则$X_\alpha \notin U$在一个大集合上成立。对于这些$\alpha$，$X$的补集在$\alpha$处有一个大的部分，因此补集属于$U^2$。对于少于$\kappa$个$U^2$中的集合，存在一个$\alpha$的大集合对它们都成立。对于这些$\alpha$，在$\alpha$处各部分的交集是大的。因此$U^2$是一个$\kappa$-完全超滤子。只含一个对的集合不在其中。

   对于函数$f$, 它在$\kappa \times \kappa$上有定义, 令$F(\alpha)$为$\kappa$上的函数$\beta \mapsto f(\alpha, \beta)$。于是$[F]$是$M$中一个定义域为$j(\kappa)$的函数，因此表示$N$中的一个元素$e(f)$。由$U$的@thm:msbl-los，
   $$ \{\beta < j(\kappa) : [F](\beta) \in [G](\beta)\} \in j(U) \iff \{\alpha : \{\beta : f(\alpha, \beta) \in g(\alpha, \beta)\} \in U\} \in U . $$
   所以$e(f) \in e(g)$当且仅当$f \in_{U^2} g$，相等关系也如此。$M$中定义域为$j(\kappa)$的函数都具有形式$[F]$，其中$F$的值是定义域为$\kappa$的函数。因此$e$给出了从$U^2$的超幂到$N$的同构。对于取值为$x$的常值函数，函数$[F]$是取值为$j(x)$的常值函数。因此它表示$k(j(x))$。
:::

::: solution exr:msbl-l-of-u
1. 由@thm:cstr-l-of-a的第1部分，取$A = U$，我们得$U \cap \mathbf{L}[U] \in \mathbf{L}[U]$，且$\mathbf{L}[U]$是 ZFC 的内模型。我们在此检查定义。$\kappa$是$\mathbf{V}$中的不可数基数，因此也是$\mathbf{L}[U]$中的不可数基数。对于$\mathbf{L}[U]$中的$X \subseteq \kappa$，$X$与$\kappa \setminus X$中恰有一个属于$U$，而两者都属于$\mathbf{L}[U]$。只含一个元素的集合都不属于$W$。如果$W$中少于$\kappa$个集合构成的族是$\mathbf{L}[U]$的元素，那么这些集合的交集属于$\mathbf{L}[U]$且属于$U$，因而属于$W$。如果$f \in \mathbf{L}[U]$在$W$的某个集合上低于恒等映射，则存在一个$\gamma$，使得$\{\alpha : f(\alpha) = \gamma\} \in U$。这个集合属于$\mathbf{L}[U]$，所以也属于$W$。
2. 我们有 $W \in \mathbf{L}[U]$，所以由 @thm:cstr-l-of-a中的第二个命题得 $\mathbf{L}[W] \subseteq \mathbf{L}[U]$。反过来 $U \cap \mathbf{L}[W] = W \cap \mathbf{L}[W]$成立，因为 $\mathbf{L}[W] \subseteq \mathbf{L}[U]$。这个集合属于 $\mathbf{L}[W]$。因此对 $N = \mathbf{L}[W]$应用相同的命题得到 $\mathbf{L}[U] \subseteq \mathbf{L}[W]$。$\mathbf{L}[W]$的阶段在内模型 $\mathbf{L}[U]$中相同，而该模型包含 $W$。所以 $\mathbf{V} = \mathbf{L}[W]$在那里成立。
:::

::: solution exr:msbl-real-valued
1. $A$不是原子，所以存在一个$B \subseteq A$，满足$0 < m(B) < m(A)$。$B$与$A \setminus B$中有一个的正测度至多为$m(A) / 2$。我们重复此过程，直到测度小于$\varepsilon$。
2. 设$a = m(A)$。设$B_0, \dots, B_{n - 1}$是$A$的不相交子集，其总测度为$b_n \le a / 2$。设$s_n$为所有满足$m(B) \le a / 2 - b_n$的$B \subseteq A \setminus (B_0 \cup \dots \cup B_{n - 1})$所对应的$m(B)$的上确界。取这样的一个$B_n$，满足$m(B_n) \ge s_n / 2$。令$B$为所有$B_n$的并集。则$m(B) \le a / 2$。假设$m(B) < a / 2$。由第1部分存在一个$C \subseteq A \setminus B$，满足$0 < m(C) < a / 2 - m(B)$。每一步都可以取到集合$C$，因此$m(B_n) \ge m(C) / 2$对所有$n$成立。于是$m(B_n)$的和为无穷大，矛盾。
3. 由第2部分，对每个由0和1组成的有限序列$w$，都有集合$S_w$，使得$S_w$是$S_{w0}$和$S_{w1}$的不相交并，且当$w$的长度为$n$时$m(S_w) = 2^{-n}$。每个$s \in S$确定一个无限数字序列。设$\varphi(s)$为以这些二进制数字为数字的数。原像保持不相交并，所以$\nu$具有性质3。点$x$至多属于两个区间$[i / 2^n, (i + 1) / 2^n]$。因此对于长度为$n$的$w$，$\varphi^{-1}(\{x\})$至多包含两个集合$S_w$，且对每个$n$有$\nu(\{x\}) \le 2 \cdot 2^{-n}$。所以$\nu(\{x\}) = 0$。

   每个$2^n$区间的测度$\nu$至少为$2^{-n}$。它们只在端点处有公共点，因此测度之和为$1$，且每个的测度都是$2^{-n}$。所以$\nu$与勒贝格测度在这些区间上相等，进而也在所有博雷尔集上相等。勒贝格测度为$0$的集合包含在一个测度为$0$的博雷尔集中。因此$\nu$在所有勒贝格可测集上都等于勒贝格测度。
4. 设$m$是$\omega_1$上的这样一个函数。可数集的测度为$0$。对每个$\xi < \omega_1$，集合$A_{n, \xi}$（对$n \in \omega$）互不相交，其并集$\{\beta : \beta > \xi\}$的测度为$1$。所以存在一个$n(\xi)$，使得$m(A_{n(\xi), \xi}) > 0$。某个数$n$对不可数多个$\xi$取值为$n(\xi)$。对于这些$\xi$，集合$A_{n, \xi}$两两不相交，因为每个$f_\beta$都是单射。对某些$i$，其中无穷多个的测度大于$1 / i$。这与$m(\omega_1) = 1$矛盾。

   如果存在第3部分中的测度$\nu$，那么 CH 不成立。在 CH 下存在从$[0, 1]$到$\omega_1$的双射，它会把$\nu$映为$\omega_1$。
:::

::: solution exr:msbl-kunen
1. 由@thm:msbl-embedding，$\kappa_0$是可测基数。由初等性，每个$\kappa_n$都是基数，且$\kappa_0 < \kappa_1$给出$\kappa_n < \kappa_{n + 1}$。所以$\lambda$是基数。按带有$j$的公式使用替换公理，序列$s = (\kappa_n)_{n \in \omega}$是一个集合。由初等性，$j(s)$是定义域为$\omega$、值为$j(s)(n) = j(\kappa_n) = \kappa_{n + 1}$的序列。它的上确界是$j(\lambda)$，也是$\lambda$。因此$j(\lambda) = \lambda$且$j(\lambda^+) = j(\lambda)^+ = \lambda^+$。
2. 集合$S$是平稳的：一个闭无界集的前$\omega$个元素的上确界属于该闭无界集，也属于$S$。对每个$\beta < \lambda^+$，选择公理给出一个单射$f_\beta$。设$A_{\eta, \xi} = \{\beta \in S : \beta > \xi, \ f_\beta(\xi) = \eta\}$。固定$\xi$，$\lambda$个集合$A_{\eta, \xi}$覆盖平稳集$S \setminus (\xi + 1)$。如果它们都不平稳，那么$\lambda$个闭无界集将表明$S \setminus (\xi + 1)$不平稳。所以存在一个$\eta(\xi)$，使得$A_{\eta(\xi), \xi}$平稳。由于$\lambda^+$是正则的，有一个$\eta$对$\lambda^+$个$\xi$等于$\eta(\xi)$。对于这样的不同$\xi$，集合$A_{\eta, \xi}$互不相交，因为$f_\beta$是单射。取其中$\kappa_0$个，并把$S$的其余部分加入其中一个。
3. 集合$S$由$\lambda^+$定义，且$j(\lambda^+) = \lambda^+$。所以$j(S) = S$。现在对命题“$(S_\alpha)_{\alpha < \kappa_0}$是$\lambda^+$的若干两两不交的平稳子集构成的序列，其并集为$S$”应用$j$。新序列在$j(\alpha)$处的值为$j(S_\alpha)$，且对$\alpha < \kappa_0$有$j(\alpha) = \alpha$。
4. 设$C$为所有满足以下条件的极限序数$\alpha < \lambda^+$的集合：对每个$\beta < \alpha$，均有$j(\beta) < \alpha$。$j$限制在$\lambda^+$上是$\lambda^+$到$\lambda^+$的函数，由替换公理它是一个集合。所以$C$是闭无界集，对每个从$\lambda^+$到$\lambda^+$的函数都如此。设$\beta \in C \cap S$。存在序列$(\beta_n)_{n \in \omega}$，其上确界为$\beta$。由初等性，$j(\beta)$是各个$j(\beta_n)$的上确界。这些值都小于$\beta$，所以$j(\beta) \le \beta$。因此$j(\beta) = \beta$。
5. $T_{\kappa_0}$是平稳的，所以存在一个$\beta \in C \cap T_{\kappa_0}$。它属于$S$，因此对某个$\alpha < \kappa_0$有$\beta \in S_\alpha$。于是$\beta = j(\beta) \in j(S_\alpha) = T_\alpha$。但$T_\alpha$与$T_{\kappa_0}$不相交，矛盾。

   兰兰给出了注射 $f_\beta$ 和集合 $S_\alpha$，并使其成为 $\lambda^+$ 的正则性。对于嵌入到一个类 $M$ 中，集合 $T_{\kappa_0}$ 仅在 $M$ 中是站稳的。俱乐部 $C$ 并不一定属于 $M$，此时最后一步会失败。
:::

::: solution exr:msbl-sixty
该算法两次找到4个点，七次找到5个点，十一次找到6个点。因此其最大集合有6个点。该界限为`Bound(2, 2, 60)`，且为$h(60) = 1 + \lceil 5 / 2 \rceil = 4$。完整搜索使用`Largest`，在18种染色中找到8个点，在另外两种染色中找到9个点。因此该算法优于其界限，但仍远未达到最优集合。测试`TestSixty`验证了这些数值。
:::

::: solution exr:msbl-lean
```lean
import Mathlib.Order.Filter.CardinalInter
import Mathlib.Order.Filter.Ultrafilter.Basic

open Cardinal Set

universe u

theorem least_complete {α : Type u} (U : Ultrafilter α)
    [CountableInterFilter (U : Filter α)] (hU : ∀ a, {a} ∉ U)
    (least : ∀ (β : Type u) (D : Ultrafilter β),
      CountableInterFilter (D : Filter β) → (∀ b, {b} ∉ D) → #α ≤ #β) :
    CardinalInterFilter (U : Filter α) #α := by
  classical
  refine ⟨fun S hS hmem ↦ ?_⟩
  by_contra hnot
  have hN : (⋂₀ S)ᶜ ∈ U := Ultrafilter.compl_mem_iff_notMem.2 hnot
  obtain ⟨s₀, h₀⟩ : S.Nonempty := by
    rw [nonempty_iff_ne_empty]
    rintro rfl
    exact hnot (by simp)
  let f : α → S := fun x ↦
    if h : ∃ s ∈ S, x ∉ s then ⟨h.choose, h.choose_spec.1⟩ else ⟨s₀, h₀⟩
  have key : ∀ x ∈ (⋂₀ S)ᶜ, x ∉ (f x : Set α) := by
    intro x hx
    have h : ∃ s ∈ S, x ∉ s := by simpa using hx
    simp only [f, dif_pos h]
    exact h.choose_spec.2
  refine absurd (least S (U.map f) ?_ fun s hs ↦ ?_) (not_le.2 hS)
  · rw [Ultrafilter.coe_map]
    infer_instance
  · have h1 : f ⁻¹' {s} ∈ U := hs
    have h2 : (s : Set α) ∈ U := hmem s s.2
    refine U.empty_notMem (Filter.mem_of_superset
      (Filter.inter_mem (Filter.inter_mem h1 h2) hN) ?_)
    rintro x ⟨⟨hx, hxs⟩, hxN⟩
    have : f x = s := hx
    exact key x hxN (this ▸ hxs)
```

集合 `S` 的成员少于 `#α` 个，且所有成员均属于 `U`。如果其交集不在 `U` 中，则交集的补集是。函数 `f` 将该补集中的每个点 `x` 映射到 `S` 中的一个成员，该成员不包含 `x`。像 `U.map f` 是 `S` 上的一个可数完备超滤子。它是非主的：补集中存在一个点 `x` 与 `f x = s`，它不在 `s` 中，但 `s` 是大的。因此 `least` 给出 `#α ≤ #S`，产生矛盾。该证明从未使用假设 `hU`，Lean 报告其为未使用变量。该结论对主超滤子 `U` 也成立。
:::
