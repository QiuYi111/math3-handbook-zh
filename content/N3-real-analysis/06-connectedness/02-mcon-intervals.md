---
title: 直线上的连通子集
---

在 N1 中，如果对满足$x < z < y$的$x, y \in S$，总有$z \in S$，就称集合$S \subseteq \mathbb{R}$是凸的。N1 在@cor:int-image-interval之后证明：具有这一性质的非空集合恰好是@def:reals-interval中的区间。这里我们发现，这些集合也正是连通集。

::: theorem thm:mcon-intervals (直线上的连通集合)
一个非空子集$\mathbb{R}$是连通的，当且仅当它是区间。
:::

::: proof
*连通集是区间。* 设$A \subseteq \mathbb{R}$是连通集。取$x, y \in A$和$z$，满足$x < z < y$。如果$z \notin A$，那么开集$(-\infty, z)$和$(z, \infty)$把$A$分开：二者不相交，覆盖$A$，且分别包含$x$和$y$。因此$z \in A$，所以$A$是区间。

*区间是连通的。* 设$I$是区间，假设$(U, V)$是子空间$I$的一个分离。取$a \in U$和$b \in V$。如果$b < a$，就交换$U$和$V$的名称，使$a < b$。于是$[a, b] \subseteq I$。令
$$ S = \{ t \in [a, b] : [a, t] \subseteq U \} . $$
集合$S$包含$a$，且以$b$为上界。因此由@def:reals-supremum知，它有上确界$s$，且$a \le s \le b$。所以$s \in I$，$s$在$U$或$V$中。由于$U$和$V$在$I$中是开集，存在$\varepsilon > 0$，使得$[a, b]$中位于$(s - \varepsilon, s + \varepsilon)$的点都与$s$属于同一个集合。@fig:mcon-supremum-proof展示了这两种情形。

*$s \in U$的情形。* 这时$s < b$，因为$b \in V$。由@prop:reals-sup-approx知，存在$t \in S$，满足$t > s - \varepsilon$，因此$[a, t] \subseteq U$。满足$s' = \min(s + \varepsilon/2, b)$的$[t, s']$中的点都在$(s - \varepsilon, s + \varepsilon)$中，因而也在$U$中。所以$[a, s'] \subseteq U$且$s' \in S$。但$s' > s$，而$s$是$S$的上界。

*$s \in V$的情形。* 这时$s > a$，因为$a \in U$。由@prop:reals-sup-approx知，存在$t \in S$，满足$s - \varepsilon < t \le s$。由于$t \in S$，点$t$在$U$中。由于$t \in [a, b] \cap (s - \varepsilon, s + \varepsilon)$，它也在$V$中。但$U$和$V$不相交。

两种情形都不可行，因此$I$无分离。
:::

::: lean thm:mcon-intervals
:::

::: figure fig:mcon-supremum-proof {fig=n3-mcon-supremum-proof width=0.85}
证明中的两种情形。从$a$到$s$的粗线段是集合$S$，它位于$U$中。上图：如果$s \in U$，则包含$s$的一个区间位于$U$中，于是$S$超过$s$。下图：如果$s \in V$，则包含$s$的一个区间位于$V$中，并与$S$相交。
:::

该证明通过上确界利用了$\mathbb{R}$的完备性。同一个集合$S$在$\mathbb{Q}$中不一定在$\mathbb{Q}$中有上确界，且@ex:mcon-not-connected在$\sqrt 2$处找到了$\mathbb{Q}$的分离。

特别地，$\mathbb{R}$是连通的。所以由@prop:mcon-two-values知，$\mathbb{R}$中既开又闭的子集只有$\emptyset$和$\mathbb{R}$。单个点是一个区间$[a, a]$，它是连通的。

中间值定理现在在每个连通空间上成立。证明仅使用定义，不需要上确界。

::: corollary cor:mcon-ivt (介值定理)
设$X$是连通度量空间，$f \colon X \to \mathbb{R}$连续。如果$x, y \in X$，且$c$介于$f(x)$和$f(y)$之间，那么存在$z \in X$，使$f(z) = c$。
:::

::: proof
假设$f$不取值$c$。这些集合
$$ U = f^{-1}\big( (-\infty, c) \big) , \qquad V = f^{-1}\big( (c, \infty) \big) $$
由@thm:mcont-open-preimage知，它们是开集，彼此不相交，并且覆盖$X$。其中一个包含$x$，另一个包含$y$；除非$c = f(x)$或$c = f(y)$，而这时$c$是$f$的一个值。所以$(U, V)$是$X$的分离，这不可能。
:::

::: lean cor:mcon-ivt
:::

取$X = [a, b]$，由@thm:mcon-intervals知它是连通的，这就是 N1 中的@thm:intermediate-value。N1 证明中的工作现在放在区间定理里，而这个推论本身只需用原像做一个简短的论证。

没有连通性，这个推论不成立。在$X = \{ x \in \mathbb{Q} : 0 \le x \le 2 \}$上，连续函数$f(x) = x^2$取到值$0$和$4$，但不取$2$。

::: check chk:mcon-intervals
1. 下列集合中哪些是连通的：$\{ 0 \}$、$\mathbb{Q} \cap [0, 1]$、$[0, 1] \setminus \{ \tfrac12 \}$、$\mathbb{R} \setminus \mathbb{Q}$？
2. 在@thm:mcon-intervals的证明中，为什么$s$是$I$上的一个点？
3. 设$f \colon [0, 1] \to \mathbb{R}$连续，且$f(0) = -1$，$f(1) = 1$。利用@cor:mcon-ivt证明：存在$x$，使$f(x) = 0$。
:::
