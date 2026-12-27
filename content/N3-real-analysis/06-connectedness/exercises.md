---
title: 练习
---

::: exercise exr:mcon-which-connected {level=1}
下列$\mathbb{R}^2$的子集哪些是连通的？对于每个不连通的集合，给出一个分离；对于每个连通的集合，说明原因。

1. 双曲线 $\{ (x, y) : x^2 - y^2 = 1 \}$。
2. 单位闭盘加上线段 $\{ (x, 0) : 1 \le x \le 2 \}$。
3. 集合 $\{ (x, y) : y = 0 \text{ or } x \in \mathbb{Q} \}$。
4. 集合 $\{ (x, y) : xy \ge 0 \}$。
5. 平面去掉$x$轴。
:::

::: exercise exr:mcon-components-practice {level=1}
求这些集合的连通分支，并说明哪些分支是该集合中的开集。

1. 集合 $\{ (x, y) \in \mathbb{R}^2 : xy \ne 0 \}$。
2. 集合$\mathbb{Z} \times \mathbb{R}$在$\mathbb{R}^2$中。
3. 集合$\{ 0 \} \cup \{ 1/n : n \ge 1 \}$在$\mathbb{R}$中。
4. 集合 $\{ x \in \mathbb{R} : \sin(1/x) > 0 \}$。
:::

::: exercise exr:mcon-annulus-path {level=1}
设 $A = \{ x \in \mathbb{R}^2 : 1 < \lVert x \rVert < 2 \}$。

1. 在$A$中写出一条从$(-\tfrac32, 0)$到$(\tfrac32, 0)$的路径。
2. 证明$A$是路径连通的：先沿一条射线走到半径为$\tfrac32$的圆，再沿圆走，然后沿另一条射线走。
3. 证明：$A$去掉线段$\{ (x, 0) : 1 < x < 2 \}$后仍连通，而$A$去掉这条线段和线段$\{ (x, 0) : -2 < x < -1 \}$后不再连通。
:::

::: exercise exr:mcon-closure-interior {level=2}
1. 用分离的概念再证明一次@prop:mcon-closure。设$U$和$V$是分割$B$的两个开集。证明$A$落在其中一个里，比如$U$，并且$V$不含$\overline{A}$中的任何点。
2. $\mathbb{R}^2$中两个半径为$1$的闭圆盘，圆心分别为$(-1, 0)$和$(1, 0)$。证明它们的并是连通的，而它的内部不是连通的。
3. 证明一个连通集的边界不必是连通的。
4. 证明$\mathbb{R}$中连通子集的内部是连通的。
:::

::: exercise exr:mcon-countable {level=2}
设$X$是一个连通的度量空间，包含两个点$p \ne q$。

1. 证明函数$f(x) = d(x, p)$取遍$[0, d(p, q)]$中的每一个值。
2. 推导出$X$是不可数的。
3. 推导出每一个可数度量空间都是完全不连通的。
:::

::: exercise exr:mcon-sphere {level=2}
设$n \ge 2$，设$S = \{ x \in \mathbb{R}^n : \lVert x \rVert = 1 \}$为单位球面。

1. 证明$x \mapsto x / \lVert x \rVert$把$\mathbb{R}^n \setminus \{ 0 \}$映满$S$，并由@ex:mcon-line-plane及其最后一句推出$S$是连通的。
2. 设 $N = (0, \dots, 0, 1)$。证明映射 $\sigma(x) = (x_1, \dots, x_{n-1}) / (1 - x_n)$是从 $S \setminus \{ N \}$ 到 $\mathbb{R}^{n-1}$ 的同胚。其反函数将 $u$ 映到 $\big( 2u, \lVert u \rVert^2 - 1 \big) / (\lVert u \rVert^2 + 1)$。
3. 推出$S$没有割点，并且当$n \ge 3$时，$S \setminus \{ p \}$与$\mathbb{R}$不同胚。
:::

::: exercise exr:mcon-product {level=2}
设$X$和$Y$连通，并给$X \times Y$赋以@def:ms-product-metric的乘积度量$d_1$。

1. 证明：对每个$x \in X$和$y \in Y$，$X \times \{ y \}$与$\{ x \} \times Y$都是连通的。
2. 固定$y_0 \in Y$。证明集合$T_x = (X \times \{ y_0 \}) \cup (\{ x \} \times Y)$是连通的，并且集合$T_x$的并集是$X \times Y$。由此推出$X \times Y$是连通的。
3. 若$X \times Y$连通且非空，则$X$和$Y$均连通。
4. 给出另一个证明，说明$\mathbb{R}^n$是连通的。
:::

::: exercise exr:mcon-discrete-values {level=2}
设$X$为一个连通的度量空间。

1. 称$f \colon X \to \mathbb{R}$为局部常数，当且仅当每个点都存在一个邻域，在该邻域上$f$为常数。证明：在$X$上定义的局部常数函数是常数函数。
2. 设$f, g \colon X \to \mathbb{R}$连续，$f^2 = g^2$，且$g$没有零点。证明$f = g$或$f = -g$。
3. 找出连续的$f, g \colon \mathbb{R} \to \mathbb{R}$，满足$f^2 = g^2$，且既不满足$f = g$也不满足$f = -g$。
:::

::: exercise exr:mcon-lean {level=2 lean=true}
用 Lean 4 和 Mathlib 表述这些事实，并用库中的引理为每一事实证明。Mathlib 中称一个集合为预连通当且仅当它没有分离，称为连通当且仅当它既没有分离又非空。

1. $[a, b]$在连续$f \colon \mathbb{R} \to \mathbb{R}$下的像是前连通的（`IsPreconnected`）。
2. @cor:mcon-ivt在预连通空间上的介值定理。
3. 一个路径连通的集合是连通的（@thm:mcon-path-connected）。
:::

::: lean exr:mcon-lean
:::

::: exercise exr:mcon-comb {level=3}
设$K = ([0, 1] \times \{ 0 \}) \cup \bigcup_{n \ge 1} (\{ 1/n \} \times [0, 1])$，一把有底座和齿的梳子，设$C = K \cup \{ (0, 1) \}$。

1. 证明$K$是路径连通的，且$C$是连通的。
2. 设$\gamma$是$C$中的道路，且$\gamma(0) = (0, 1)$，并设$T = \{ t : \gamma(t) = (0, 1) \}$。证明$T$是闭集。
3. 设$t_0 \in T$。取$\delta > 0$，使得当$\lvert t - t_0 \rvert < \delta$时，$\gamma(t)$落在以$(0, 1)$为中心、半径为$\tfrac12$的球内。证明$\gamma$的第一个坐标在$t_0$附近是常数，并且@prop:mcon-constant。由此推出$T$在$[0, 1]$中是开集。
4. 推出$C$不是路径连通的。
:::

::: exercise exr:mcon-injections {level=3}
1. 证明不存在从圆$S$到$\mathbb{R}$的连续单射。使用@thm:mcont-compact-bijection和@ex:mcon-intervals-circle。
2. 证明不存在从$\mathbb{R}^2$到$\mathbb{R}$的连续单射。
3. 设$I$为一个区间，$f \colon I \to \mathbb{R}$为一个连续的单射。证明$f$是严格单调的。若不然，则存在$p < q$在$I$中，使得$f(p) > f(q)$，以及存在$r < s$在$I$中，使得$f(r) < f(s)$。将@cor:mcon-ivt应用于$f(y(t)) - f(x(t))$在$[0, 1]$上的情形，其中$x(t) = (1 - t) p + t r$和$y(t) = (1 - t) q + t s$。
:::

::: exercise exr:mcon-letters {level=3}
用直线笔画和圆弧绘制大写字母，且无衬线，如@fig:mcon-letters所示。在K字中，两条斜笔画在一点处与垂直笔画相接。

1. C、I、L、M、N、S、U、V、W 和 Z 都与 $[0, 1]$同胚。
2. 证明 E、F、T 和 Y 两两同胚，且它们都不与第1部分中的字母同胚。
3. 证明 K 与 X 是同胚的。
4. 证明 D 和 O 是同胚的，且 H 不与上述任何字母同胚。
:::

::: exercise exr:mcon-countable-complement {level=3}
设$A \subseteq \mathbb{R}^2$是可数的。

1. 设$x, y \notin A$，且$x \ne y$。设$L$为平面上到$x$和$y$距离相等的点的集合。对$z \in L$，设$P_z$为从$x$到$z$再到$y$的折线路径。证明对每个$a \in A$，满足条件的点$z$至多有两个在$P_z$上。
2. 由此推出$\mathbb{R}^2 \setminus A$是道路连通的。
3. 由此推出$\mathbb{R}^2 \setminus \mathbb{Q}^2$是连通的，而$\mathbb{R} \setminus \mathbb{Q}$是完全不连通的。
:::

::: exercise exr:mcon-epsilon-chains {level=3}
设$K$为紧致度量空间。

1. 假设对每个$\varepsilon > 0$，$K$中任意两点都可以用一条ε链连接起来。证明$K$是连通的。若$(U, V)$是一个分离，证明$U$和$V$都是紧致的，并利用@cor:mcont-nearest-point的第3部分。
2. 由@prop:mcon-epsilon-chain可知，$K$连通当且仅当其中任意两点均可通过每个$\varepsilon > 0$的ε链相连。
3. 利用$\mathbb{Q} \cap [0, 1]$说明：去掉紧致性后，第1部分不成立。
4. 证明康托尔集中有两个点，当$\varepsilon = \tfrac13$时，没有ε链能连接它们。
:::

::: exercise exr:mcon-sierpinski {level=4 source=sierpinski1918}
西尔皮恩斯基于1918年证明：至少包含两个非空闭集的紧致连通度量空间，不可能是可数多个不相交非空闭集的并集。本题对$[0, 1]$证明这一结论。假设$[0, 1] = \bigcup_{k \ge 1} F_k$，其中闭集$F_k$两两不相交，且至少有两个非空。

1. 说明当只有有限多个$F_k$非空时，就没有什么需要再证明的了。
2. 设$a < b$位于族的不同集合中，且设$k \ge 1$。证明存在$a' < b'$在$[a, b]$中，位于族的不同集合内，满足$[a', b'] \cap F_k = \emptyset$。若$a \notin F_k$与$F_k$相交于$[a, b]$，令$c$为$F_k \cap [a, b]$的最小点，令$a \in F_i$，并令$a'$为$F_i \cap [a, c]$的最大点。取$b'$在$(a', c)$中。
3. 依次对$k = 1, 2, 3, \dots$应用第2部分，并利用@prop:reals-nested-intervals找到$[0, 1]$中不属于任何$F_k$的点。
4. 证明该结果对$\mathbb{R}$成立，对$\mathbb{Q}$不成立。
:::

::: exercise exr:mcon-epsilon-components-compute {level=2 compute=true}
1. 为@alg:mcon-epsilon-chains编写程序。在康托尔构造中步长为$10$的区间端点处，用$2^{11}$个这样的端点检验程序，其中当$3^{-(j+1)} < \varepsilon \le 3^{-j}$和$j < 10$时，计数分别是$2^j$。
2. 取两个半径为$1$的圆，圆心分别为$(0, 0)$和$(3, 0)$，每个圆上均匀分布$100$个点，从角度$0$开始。求$\varepsilon = 0.5$和$\varepsilon = 1.5$的ε-成分数量，并加以说明。
3. 在单位正方形中取$n$个随机点，分别取$n = 100, 1000$和$10000$。求使它们构成一个ε-连通分量的最小$\varepsilon$。它如何随$n$变化？
:::
