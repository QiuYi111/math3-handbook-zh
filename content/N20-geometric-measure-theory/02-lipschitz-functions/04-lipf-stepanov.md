---
title: 斯坦诺夫定理
---

一个函数可以不在任何一点的邻域内是 Lipschitz 的，却仍在许多点处可微。有没有逐点考察的拉德马赫型定理？

设$U \subseteq \mathbb{R}^n$为开集，设$f \colon U \to \mathbb{R}^N$为任意映射。我们不假设它连续或可测。设
$$ S = \Big\{ x \in U : \limsup_{y \to x} \frac{|f(y) - f(x)|}{|y - x|} < \infty \Big\} . $$ {#eq:lipf-stepanov-set}
若$f$在$x$处可微，则$x \in S$。该定理说，反过来，除去一个零测集外，这总是成立的。

::: lemma lem:lipf-stepanov-set (集合 S 是一个博雷尔集)
对于$k \in \mathbb{N}$，设$S_k$为点$x \in U$的集合。
$$ |f(y) - f(x)| \le k|y - x| \qquad \text{for all } y \in U \text{ with } |y - x| < \tfrac1k . $$ {#eq:lipf-stepanov-k}
每一个$S_k$都在$U$中闭合，且$S = \bigcup_k S_k$。因此$S$是一个贝塞尔集。
:::

::: proof
第二个陈述是上极限的定义。令$x_i \in S_k$趋近于$x \in U$。当$i$足够大时，有$|x - x_i| < \frac1k$，因此$|f(x) - f(x_i)| \le k|x - x_i|$且$f(x_i) \to f(x)$。令$y \in U$满足$|y - x| < \frac1k$。则当$i$足够大时，有$|y - x_i| < \frac1k$，且$|f(y) - f(x_i)| \le k|y - x_i|$。极限$i \to \infty$给出@eq:lipf-stepanov-k对$x$成立。
:::

::: theorem thm:lipf-stepanov (斯特潘诺夫)
设$U \subseteq \mathbb{R}^n$为开集，$f \colon U \to \mathbb{R}^N$为任意映射。则$f$在集合$S$中的几乎每一个点处关于@eq:lipf-stepanov-set可微。
:::

这是**斯坦诺夫定理**。证明出自马利[@maly1999]。在$S$点附近，函数$f$的图像位于两个 Lipschitz 函数之间，这两个函数在该点与之相切，如@fig:lipf-stepanov所示。

::: proof
$S$的$f$包含于每个坐标$f_i$的$S$之中。因此我们可以假设$N = 1$。

考虑所有满足$(B, k)$的数对，其中$k \in \mathbb{N}$，以及一个半径为有理数、中心坐标为有理数的开球$B \subseteq U$，使得$f$在$B$上有界。这样的数对有可数多个。对于每一对数对，令
$$ u(x) = \sup_{y \in B} \big( f(y) - k|x - y| \big) , \qquad v(x) = \inf_{y \in B} \big( f(y) + k|x - y| \big) , \qquad x \in B . $$ {#eq:lipf-envelopes}
两者都是实值的，因为$f$在$B$上有界。如同@thm:lipf-mcshane所示，两者都有常数$k$，而$y = x$表明了$v \le f \le u$在$B$上成立。由@thm:lipf-rademacher可知，存在一个零测集$Z_{B, k} \subset B$，使得$u$和$v$在$B \setminus Z_{B, k}$中的每一点上可微。所有这些零测集的并集$Z$仍是一个零测集。

设 $x \in S \setminus Z$。对某个 $k$，有 $x \in S_k$。选取一个如上所述的球 $B$，它包含 $x$，且直径小于 $\frac1k$。对于 $y \in B$，有 $|f(y) - f(x)| \le k|y - x| \le 1$。因此 $f$ 在 $B$ 上有界，且 $(B, k)$ 是其中一对。此外，对所有 $y \in B$ 都有 $f(y) - k|x - y| \le f(x)$，所以 $u(x) = f(x)$。同样地，$v(x) = f(x)$。

函数$u - v \ge 0$在$x$处取值为$0$，且在该点可导。因此$D(u - v)(x) = 0$，且$u$与$v$在$x$处有相同的导数$M$。由$v \le f \le u$在$B$上可得
$$ v(y) - v(x) - M(y - x) \le f(y) - f(x) - M(y - x) \le u(y) - u(x) - M(y - x) . $$
两个外项除以$|y - x|$在$y \to x$时趋近于$0$。所以$f$在$x$处可导，导数为$M$。
:::

::: figure fig:lipf-stepanov {fig=n20-lipf-stepanov width=0.85}
一个在 $B = (-1, 1)$ 处有跳跃的函数 $f$。它在收缩到 $0$ 的区间上依次为 $\frac12 y^2$ 或 $-\frac12 y^2$（粗线）。$k = 1$ 的证明中（细线）的函数 $u$ 和 $v$ 把 $f$ 夹在中间，并在 $0$ 处与它相切。因此，$f$ 在该点的导数为 $0$。
:::

::: example ex:lipf-wild (一个在闭集之外不规则的函数)
设$K \subset \mathbb{R}$为闭的非空集，设$E \subset \mathbb{R}$为一个集合，使得$E$及其补集都稠密，且对$x \in E$有$f(x) = d(x, K)^2$，对$x \notin E$有$f(x) = 0$。在$x \in K$处有$|f(y) - f(x)| \le |y - x|^2$，所以$f'(x) = 0$，且$x \in S$。若$x \notin K$，则在$x$附近，函数在一个稠密集上取值为$0$，在另一个稠密集上取值大于某个固定的正数。所以$f$在$x$处不连续，且$x \notin S$。因此$S = K$，且$f$在$S$的每一点可导。若$K$是胖康托集，则$S$具有正测度，但在任何开区间上$f$都不是利普希茨的。
:::

若$f$在$U$的紧子集上满足利普希茨条件，则$S = U$成立，且可得@thm:lipf-rademacher。对于定义在直线上的单调函数，该定理表明其几乎处处存在导数（@exr:lipf-monotone）。

::: check chk:lipf-stepanov
1. 在有理数上定义为$f = 1$，其余地方为$f = 0$。$S$是什么？
2. $0 \in S$对于$f(x) = \sqrt{|x|}$是否成立？对于$f(x) = x \sin \frac1x$与$f(0) = 0$呢？在两种情况下，$f$在$0$处是否可导？
3. 为何证明只使用可数个球 $B$？
:::
