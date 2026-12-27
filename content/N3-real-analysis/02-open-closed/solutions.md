---
title: 答案与解法
---

## 自我检测

::: answer chk:mtop-open-sets
1. 集合 $\{x_1 x_2 > 0\}$ 是开第一象限与开第三象限的并。第一象限中的点 $x$ 有以该点为中心、半径为 $\min(x_1, x_2)$ 的球完全位于该象限内，第三象限同理。点 $(1, 0)$ 位于 $\{x_1 x_2 \ge 0\}$ 中，且以它为中心的每个球都包含 $(1, -r/2)$，其中 $x_1 x_2 < 0$。
2. 否：每个有理数附近的区间都包含无理数。在离散度量下，每个集合都是开集，所以$\mathbb{Q}$是开集。
3. 设$s = \sup_k |x_k| < 1$和$r = 1 - s$。若$d_\infty(x, y) < r/2$，则对每个$k$有$|y_k| \le s + r/2$，所以$\sup_k |y_k| < 1$。因此$B(x, r/2)$在该集合中。
:::

::: answer chk:mtop-convergence
1. 极限是 $(0, 2)$，因为 $d_1(x_n, (0, 2)) = 1/n + 1/n^2 \le 2/n$。选择 $N = 200$是可行的。
2. 距离 $d_\infty(x_n, 0) = 1/n$，所以 $x_n \to 0$。也 $d_\infty(y_n, 0) = 1/n$，所以 $y_n \to 0$。
3. 部分和是 $(3^n - 1)/2$，且为 $|\tfrac{3^n - 1}{2} - (-\tfrac12)|_3 = |\tfrac{3^n}{2}|_3 = 3^{-n}$。所以极限是 $-\tfrac12$。
:::

::: answer chk:mtop-closed-sets
1. $\mathbb{Z}$是闭集，没有极限点。集合$\{1/n\}$不是闭集：它的唯一极限点是$0$，但该点不在集合中。集合$\{0\} \cup \{1/n\}$是闭集，其极限点为$0$。
2. 如果$x_n$在圆上且$x_n \to x$，则每个坐标收敛，且$x_{n,1}^2 + x_{n,2}^2 = 1$在极限时给出$x_1^2 + x_2^2 = 1$。
3. 若$x_n \to x$在$\ell^\infty$中，则对每个$k$有$x_{n,k} \to x_k$，数列$\ge 0$的极限为$\ge 0$。由@thm:mtop-closed-sequential可知该集合是闭集。
:::

::: answer chk:mtop-closure
1. 内部是空集，因为每个关于$1/n$的邻域都包含集合外的点。闭包是$\{0\} \cup \{1/n\}$，边界等于闭包。
2. 内部是去心开圆盘 $0 < x^2 + y^2 < 1$。闭包是闭圆盘 $x^2 + y^2 \le 1$。边界是包含原点的圆圈 $x^2 + y^2 = 1$。
3. 两个集合都包含 $A$ 和 $B$。集合 $\overline{A} \cup \overline{B}$ 是闭集且包含 $A \cup B$，因此由 @thm:mtop-closure-limits可知它也包含 $\overline{A \cup B}$。反之 $\overline{A} \subseteq \overline{A \cup B}$，因为每一个与 $A$ 相交的邻域也与 $A \cup B$ 相交，且对 $B$ 也是如此。
:::

::: answer chk:mtop-dense
1. 是的：对于$x < y$，在$x/\sqrt 2$与$y/\sqrt 2$之间存在一个有理数$q \ne 0$，且$q \sqrt 2$是$(x, y)$中的无理数。是的：对于$x < y$，选择$k$满足$2^{-k} < y - x$；某个倍数$m/2^k$位于$(x, y)$中。
2. 对于$x \in \ell^1$，截断$(x_1, \dots, x_N, 0, \dots)$在$d_1$距离$\sum_{k > N} |x_k|$上趋于0。在$\ell^\infty$中，序列$(1, 1, 1, \dots)$与每个仅有有限个非零项的序列的距离至少为1。
3. 不对。对于一个整数 $n$，$\tfrac12 - n = \tfrac{1 - 2n}{2}$，以及 $1 - 2n$是奇数，所以 $|\tfrac12 - n|_2 = 2$。球 $B(\tfrac12, 1)$ 中不包含任何整数。
:::

::: answer chk:mtop-equivalent
1. 在$\mathbb{R}^3$、$d_1 \le 3\, d_\infty$中，所以$s = r/3$成立。
2. 不对。对于 2-进度量 $2^n \to 0$，以及通常的度量 $2^n$没有极限。由 @prop:mtop-equivalent-same-open可知，这两种度量不等价。
3. 映射$x \mapsto x^3$是$\mathbb{R}$上的严格递增双射，且连续，其反函数也连续。因此$x_n \to x$当且仅当$x_n^3 \to x^3$，且适用@prop:mtop-equivalent-same-open的第3部分。比值$|x^3 - y^3|/|x - y| = x^2 + xy + y^2$取遍$(0, \infty)$中的所有值，因此两个度量均不能被某个常数倍表示。
:::

::: answer chk:mtop-subspaces
1. 是的，因为$(0, 1] = [-1, 1] \cap (0, 2)$是一个开集的迹。在$[0, 1]$中它是$[0, 1] \cap (0, 2)$，所以它是开集。在$(0, 2)$中它是$(0, 2) \cap [0, 1]$，所以它是闭集。
2. 点 $1/n$ 有以它为中心、半径为 $\tfrac{1}{n} - \tfrac{1}{n+1}$ 的球，这个球与子空间只相交于 $1/n$。以 $0$ 为中心的每个球，在 $n$ 足够大时都包含 $1/n$，所以 $\{0\}$ 不是开集。
3. 开集是形如 $\{ (x, 0) : x \in U \}$ 的集合，其中 $U$ 在 $\mathbb{R}$ 中是开集；因为圆盘 $B((x, 0), r)$ 与轴的交，是以 $x$ 为中心、半径为 $r$ 的区间。
:::

## 习题

::: solution exr:mtop-open-closed-practice
1. $(0, 1]$ 两者都不是：没有哪个包含 1 的区间整体位于其中，且 $0$ 是其点的极限点。$\mathbb{Z}$ 是闭集但不是开集。$\{1/n\}$ 两者都不是，因为它不包含自身的极限点 $0$。无理数集既不是开集也不是闭集，因为每个区间都同时含有有理数和无理数。
2. $\{xy > 1\}$ 是开集，因为它是连续函数值超过 1 的集合；直接验证：若 $xy > 1$，则在足够接近的点上乘积仍大于 1。去掉竖直直径的圆盘，即 $\{x^2 + y^2 \le 1, x \ne 0\}$，两者都不是：$(1, 0)$ 在它里面，但附近有点在它外，且 $(0, \tfrac12)$ 是其点的极限点。$\mathbb{Q} \times \mathbb{Q}$ 两者都不是。
3. $\{x_1 > 0\}$是开集：以$x$为中心、半径为$x_1$的球包含于其中。$\{x_k > 0 \text{ for each } k\}$既不是开集也不是闭集。它不是开集，因为在@ex:mtop-open-sets中存在$x_k = 1/k$。它不是闭集，因为$\tfrac1n (1, 1, \dots) \to 0$。
:::

::: solution exr:mtop-linf-limits
1. $d_\infty(x_n, 0) = 1/n$，所以 $x_n \to 0$。
2. 极限是$x = (1, \tfrac12, \tfrac13, \dots)$，因为$d_\infty(x_n, x) = \tfrac{1}{n+1}$。
3. 极限的坐标是$(1, 1, 1, \dots)$，但$d_\infty(x_n, (1, 1, \dots)) = 1$。所以不存在极限。
4. $\ell^1$中的极限也是每个坐标的极限，因此为$(1, \tfrac12, \tfrac13, \dots)$，但它不在$\ell^1$中。所以该序列在$\ell^1$中没有极限。
:::

::: solution exr:mtop-closure-practice
1. 内部 $\emptyset$，闭包 $[0, 1]$，边界 $[0, 1]$。
2. 函数$y - x^2$是连续的，所以内部是该集合本身，闭包是$\{y \le x^2\}$，边界是抛物线$y = x^2$。
3. 每个$1/m = \tfrac{1}{2m} + \tfrac{1}{2m}$都属于$A$。极限点是数$1/m$和$0$，所以闭包是$A \cup \{0\}$。由于$A$是可数的，内部是空集；边界是$A \cup \{0\}$。
4. 每个集合都是开集也是闭集，所以$\operatorname{int} A = \overline{A} = A$和$\partial A = \emptyset$。
:::

::: solution exr:mtop-boundary-closed
1. 由@thm:mtop-closure-limits的第4部分可知，$X \setminus \operatorname{int} A = \overline{X \setminus A}$。因此$\partial A = \overline{A} \setminus \operatorname{int} A = \overline{A} \cap \overline{X \setminus A}$，是闭集的交集。该公式对$A$和$X \setminus A$也相同。
2. 如果$A$是开且闭的，$\overline{A} = A = \operatorname{int} A$，因此$\partial A = \emptyset$。如果$\partial A = \emptyset$，则$\overline{A} \subseteq \operatorname{int} A \subseteq A \subseteq \overline{A}$，所以三者相等。
3. 一个点在$\operatorname{int} A$当且仅当某个球落在$A$内，处于$\operatorname{int}(X \setminus A)$当且仅当某个球未落入$A$，处于$\partial A$当且仅当上述两种情况都不发生。
4. 对于$A = \mathbb{Q}$，有$\partial A = \mathbb{R}$和$\partial \mathbb{R} = \emptyset$。
:::

::: solution exr:mtop-derived-closed
1. 以$x$为中心、半径小于$x$到$A$中有限多个点的最小正距离的球，除$x$外不含$A$中的任何点。所以$A' = \emptyset \subseteq A$，且$A$是闭集。
2. 设$x$是$A'$和$r > 0$的极限点。球$B(x, r)$包含一点$y \in A'$。以$y$为中心的球在$B(x, r)$内，由@prop:mtop-limit-point-sequence可知，它包含$A$的无穷多个点。因此$x \in A'$，且$A'$包含其极限点。
3. 第一个公式是@thm:mtop-closure-limits的第1部分。对于第二个公式，含无穷多个$A \cup B$的点的球，含无穷多个$A$的点或无穷多个$B$的点。如果$x$不在$A' \cup B'$中，则有一个以$x$为中心的球含$A$的有限个点，另一个球含$B$的有限个点。较小的球含$A \cup B$的有限个点。
:::

::: solution exr:mtop-normed-ball-closure
1. 闭包位于$\overline{B}(x, r)$，它是闭合的。如果$d(x, y) = r$，则点$y_t = x + t(y - x)$对于$0 < t < 1$具有$d(x, y_t) = t r < r$和$d(y_t, y) = (1 - t) r \to 0$。因此$y$在闭包中。对于内部：如果$d(x, y) = r$，则点$x + t(y - x)$具有$t > 1$且接近$y$但位于$\overline{B}(x, r)$之外，所以$y$不是内部点。
2. $|\cdot|_2$的值为$0$以及2的幂，因此当且仅当$|x|_2 \le \tfrac12$时有$|x|_2 < 1$。闭球是闭集，所以$B(0, 1)$是闭集且等于其闭包。它不包含$1$，而后者位于$\overline{B}(0, 1)$中。
3. 设$d(x, y) \ge r$。若$z \in B(x, r) \cap B(y, r)$，则超度量法则给出$d(x, y) \le \max(d(x, z), d(z, y)) < r$，矛盾。所以$B(y, r)$与$B(x, r)$不相交，而$B(x, r)$的补集是开集。
:::

::: solution exr:mtop-integers-open
1. $B(n, \tfrac12) \cap \mathbb{Z} = \{n\}$，所以每个单点集都是开集，它们的每个并集也是开集。于是每个补集也是开集。收敛的整数序列在$n$较大时有$|x_n - x| < \tfrac12$，这只留下一个整数。
2. 函数$n \mapsto 1/n$是单射，所以由@ex:ms-metric-from-injection可知$d$是度量。以$n$为中心、半径为$\tfrac1n - \tfrac{1}{n+1}$的球是$\{n\}$，所以每个集合对$d$都是开集，如同对$\delta$一样。但$d(n, n+1) \to 0$，而$\delta(n, n + 1) = 1$。
3. $\{2\} = Y \cap (1, 3)$是开集，$\{2\} = Y \cap [2, 2]$是闭集。它在$Y$中的补集$[0, 1)$则是既闭又开的。
:::

::: solution exr:mtop-arctan-metric
1. 函数$\arctan$是单射，所以由@ex:ms-metric-from-injection可知$d$是度量。它连续且严格递增，在$(-\pi/2, \pi/2)$上有连续的反函数$\tan$。所以$x_n \to x$当且仅当$\arctan x_n \to \arctan x$，且@prop:mtop-equivalent-same-open的第3部分适用。
2. $d(x, y) < \pi$ 对所有 $x$ 和 $y$ 成立，而 $|x - y|$ 无界。因此 $|x - y| \le b\, d(x, y)$ 对每个 $b$ 都不成立。
3. $\arctan n \to \pi/2$，所以 $d(m, n) \to 0$。如果 $n \to x$ 对于 $d$，那么 $\arctan n \to \arctan x < \pi/2$，矛盾。
:::

::: solution exr:mtop-closed-lean
Mathlib 同时包含事实，而第二个事实需要性质`∀ᶠ n in atTop, x n ∈ s`，该性质对所有`n`成立：

```lean
example {X : Type*} [MetricSpace X] (a : X) (r : ℝ) :
    IsClosed (Metric.closedBall a r) :=
  Metric.isClosed_closedBall

example {X : Type*} [MetricSpace X] {s : Set X} (hs : IsClosed s)
    {x : ℕ → X} {a : X} (hx : ∀ n, x n ∈ s)
    (ha : Filter.Tendsto x Filter.atTop (nhds a)) : a ∈ s :=
  hs.mem_of_tendsto ha (Filter.Eventually.of_forall hx)
```
:::

::: solution exr:mtop-binary-compute
1. 两个不同的词在某些位置上的字母不同，这些字母是0和1，所以最大差为1。该程序检查$2^n (2^n - 1)/2$对，当$n = 12$时，约$8 \cdot 10^6$对。
2. 在$k$处，$v$和$w_k$不同，因此$d_\infty(v, w_k) = 1$。
3. 设$x_1, x_2, \dots$是$\ell^\infty$中的点。把$x_n$的每一项舍入到0或1中较近的一个，并设$v$在第$k$处与舍入后的$x_k$不同。于是$|v_k - x_{k,k}| \ge \tfrac12$，所以对每个$k$有$x_k \notin B(v, \tfrac12)$。所以该序列漏掉一个球，如同@thm:mtop-linf-not-separable的证明。
:::

::: solution exr:mtop-countable-base
1. 设$U$是开集，$x \in U$，且$B(x, 2/m) \subseteq U$。选取$a \in D$满足$d(a, x) < 1/m$。则$x \in B(a, 1/m) \subseteq B(x, 2/m) \subseteq U$。所以$U$是球$B(a, 1/m) \subseteq U$的并，其中$a \in D$，这是可数族。
2. 在基的每个非空成员中选一点。每个球包含一个基成员，所以包含一个所选的点。这些所选的点构成可数稠密集。
3. $X$的可数基在$Y$上的迹，由@prop:mtop-relatively-open可知是$Y$的可数基，且第2部分适用。
4. 集合$\mathbb{Q} \times (\mathbb{Q} \setminus \{0\})$在$\mathbb{R}^2$中稠密，且避开坐标轴。所以$X$的稠密集不能给出$Y$的稠密集，证明需要通过基来进行。
:::

::: solution exr:mtop-open-sets-of-r
1. 并集中每个区间都包含$x$，所以并集是区间；它是开集的并，所以是开区间。如果$I_x$和$I_y$相交，则$I_x \cup I_y$是$U$中的开区间，包含$x$，所以它在$I_x$中。同样，它在$I_y$中，所以$I_x = I_y$。
2. 在每个区间中取一个有理数，便可给出从这些区间构成的集合到$\mathbb{Q}$的单射，而它是可数的。的每个点$x$属于$U$，因此$I_x$是它们的并。$U$是其并集。
3. 不对。开正方形不是两两不相交的开圆盘的并：需要两个圆盘，而正方形不能分成两个不相交的非空开集，如第6章所示。
:::

::: solution exr:mtop-sequences-c0
1. 设$x_n \in c_0$且$x_n \to x$在$\ell^\infty$中。给定$\varepsilon$，选$n$使$d_\infty(x_n, x) < \varepsilon/2$，再选$K$使对$k \ge K$有$|x_{n,k}| < \varepsilon/2$。则对$k \ge K$有$|x_k| < \varepsilon$，所以$x \in c_0$。
2. 只有有限个非零项的有理数序列构成可数集。给定$x \in c_0$和$\varepsilon$，选$K$使对$k > K$有$|x_k| < \varepsilon$，并对$k \le K$选有理数$q_k$，使其与$x_k$相差不到$\varepsilon$。则$d_\infty(x, q) < \varepsilon$。
3. 子集 $S$ 的特征函数 $\chi_S$ 关于 $X$ 是两两距离为 1。一个无限集 $X$ 包含 $\mathbb{N}$ 的一个副本，因此根据 @cor:card-power-nat-uncountable，它有不可数多个子集。@thm:mtop-linf-not-separable 的证明由此成立。
:::

::: solution exr:mtop-cantor-set
1. 每个$C_n$是有限个闭区间的并，所以是闭集，而$C$是闭集的交。集合$C_n$不含长度大于$3^{-n}$的区间，所以$C$不含任何区间。
2. 设$x \in C$和$r > 0$。选$n$使$3^{-n} < r$。点$x$位于$C_n$的一个长为$3^{-n}$的区间中，该区间的两个端点都在$C$中。其中一个端点不同于$x$，且在$B(x, r)$中。
3. $x$的前$n$位三进制数字确定$C_n$中包含$x$的那个区间。去掉中间三分之一，就去掉了某一位需要数字1的数。从$\{0, 1\}^{\mathbb{N}}$出发、把$(b_k)$映到$\sum 2 b_k 3^{-k}$的映射是到$C$上的单射，所以由@thm:cantor-diagonal可知$C$不可数。
:::

::: solution exr:mtop-derived-sets
1. $A' = \{0\} \cup \{1/m : m \ge 1\}$，$A^{(2)} = \{0\}$和$A^{(3)} = \emptyset$。
2. 所有形如$1/n_1 + \dots + 1/n_k$的和的集合，其中所有$n_i \ge 1$。其导集是项数为$k - 1$的这类和再并上0，归纳可得$A^{(k)} = \{0\}$。
3. 设$A_k$为第2部分中所述的集合，经缩放后位于$[0, \tfrac12]$内，且设$A = \bigcup_k (k + A_k)$。则$A^{(j)}$包含点$k$当且仅当$k \ge j$，因此每个$A^{(j)}$均非空，且没有任何一点同时属于所有这些集合。
:::

::: solution exr:mtop-cantor-bendixson
1. 设$x \in F \setminus P$。以$x$为中心的某个区间与$F$的交是可数集，并且一个端点是有理数的更小区间$J$包含$x$，也有同样性质。这样的$J$只有可数多个，而$F \setminus P$属于可数个集合$F \cap J$的并。
2. $F$的凝聚点是$F$的极限点，因此属于闭集$F$。若$x$是$P$的极限点，则关于$x$的每个球都包含关于$P$中某点的球，所以它含有$F$的不可数个点；因此$P$是闭集。若$x \in P$与$B(x, r)$同$P$的交集仅为$x$，则$B(x, r) \cap F$属于$\{x\}$与$B(x, r) \cap (F \setminus P)$的并集，而由第 1 部分，该并集可数，产生矛盾。
3. $F = P \cup (F \setminus P)$.
:::

::: solution exr:mtop-perfect-uncountable
1. 从长度不超过1的闭区间$I_\emptyset$开始，其内部与$P$相交。给定$I_s$，其内部与$P$在一点$x$相交，该点不是孤立点，因此其内部包含$P$中两个不同的点$y$和$z$。在$I_s$内选取关于$y$和$z$的不相交的闭区间，使得$y$和$z$分别位于其中，且这些区间的长度不超过$2^{-|s| - 1}$。
2. $\sigma$上的区间嵌套且闭，长度趋于0，因此根据嵌套区间性质（@prop:reals-nested-intervals），它们相交于一点$f(\sigma)$。每个区间都包含$P$中的一个点，这些点收敛于$f(\sigma)$，所以$f(\sigma) \in P$，因为$P$是闭集。若$\sigma \ne \tau$首次在第$n$位不同，则$f(\sigma)$与$f(\tau)$位于不相交的区间中。
3. 由第2部分及@thm:cantor-diagonal可知，$P$是不可数的。不可数的闭集是完美集，而由@exr:mtop-cantor-bendixson可知它是可数集，且完美部分非空，因此它包含这样的副本。
:::
