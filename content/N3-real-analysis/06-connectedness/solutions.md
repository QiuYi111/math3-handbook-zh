---
title: 答案与解法
---

## 自我检测

::: answer chk:mcon-connected
1. 这个集合是$(-\infty, -1) \cup (1, \infty)$。开集$(-\infty, 0)$和$(0, \infty)$将其分割。
2. 开集$(\tfrac34, 2)$和$(-\infty, \tfrac34)$将$\{ 1/n : n \ge 1 \}$分割：前者包含$1$，后者包含其余各点。同样这两个开集也分割了添加$0$后的集合，所以该集合同样不连通。
3. 不成立。$A = \{ 0, 2 \}$、$U = (-1, \tfrac32)$和$V = (\tfrac12, 3)$。这些开集将$A$分割，且它们的交集为$(\tfrac12, \tfrac32)$，其中不含$A$的任何点。
:::

::: answer chk:mcon-intervals
1. 集合$\{ 0 \}$是区间，因此是连通的。其他三个不是区间，因此不连通。例如，$(-\infty, 0)$和$(0, \infty)$将$\mathbb{R} \setminus \mathbb{Q}$分割。
2. 点$a$和点$b$位于区间$I$内，因此$[a, b] \subseteq I$，且$a \le s \le b$。
3. 区间$[0, 1]$由@thm:mcon-intervals可知是连通的，且$0$位于$f(0) = -1$与$f(1) = 1$之间。
:::

::: answer chk:mcon-images
1. 抛物线是$\mathbb{R}$在$x \mapsto (x, x^2)$下的像，轴是$x \mapsto (x, 0)$下的像。两者由@thm:mcon-image相连，并共享点$(0, 0)$。因此，它们的并集由@prop:mcon-unions连接。
2. 集合$(0, 1) \cup (1, 2)$不连通：$(-\infty, 1)$和$(1, \infty)$将其分割。集合$(0, 1) \cup [1, 2)$是连通的。由@prop:mcon-closure可知集合$(0, 1]$是连通的，并且它与$[1, 2)$共享点$1$。
3. 该像是 $\mathbb{R}$ 的连通子集，因此是一个区间。如果它包含两个整数 $m < n$，它就会包含 $m + \tfrac12$，而这不是整数。所以该像是一个点。
:::

::: answer chk:mcon-components
1. 这个集合是$\mathbb{R}$去掉点$k\pi$、$k \in \mathbb{Z}$。它的连通分支是开区间$(k\pi, (k+1)\pi)$。
2. $\mathbb{Z}$的组成部分是它的点。$\mathbb{R} \setminus \mathbb{Z}$的组成部分是区间$(k, k + 1)$。
3. 相邻点之间的间隔是$1$、$2$和$4$，并且链可以使用相邻点。对于$\varepsilon = 1.5$，类别是$\{ 0, 1 \}$、$\{ 3 \}$和$\{ 7 \}$。对于$\varepsilon = 2.5$，类别是$\{ 0, 1, 3 \}$和$\{ 7 \}$。对于$\varepsilon = 5$，只有一个类别。
:::

::: answer chk:mcon-paths
1. 连接每个点到 $(-1, 0)$。点 $(x, y)$ 与点 $y > 0$ 由一段线段相连，该线段上除点 $(-1, 0)$ 外的所有点的第二个坐标均为正。情况 $y < 0$ 情况相同。点 $(x, 0)$ 与点 $x < 0$ 由一段负轴上的线段相连。
2. 该集合$\mathbb{Q}^2$不路径连通。对于其中的一条路径$\gamma = (x, y)$，$x$的像在$\mathbb{Q}$中是$\mathbb{R}$的一个区间，所以它是一个点；$y$也是如此。因此每条路径都是常值路径。第二个集合是路径连通的。它的每个点都位于某条直线$\{ q \} \times \mathbb{R}$或$\mathbb{R} \times \{ q \}$上，其中$q$是有理数。这样的直线与两条坐标轴之一相交，而两轴相交于$(0, 0)$。
3. 集合$\gamma^{-1}(J)$是非空且闭合的，因此包含其上确界$t_0$。
:::

::: answer chk:mcon-uses
1. L 上除两个端点以外的每个点都是割点，交点也算在内。在 E 中，只有中横线与竖线相交的那个点会把图形分成三个分支。
2. 将$t \in (-1, 0)$映到$(0, -t)$、将$t \in [0, 1)$映到$(t, 0)$的映射，是从$(-1, 1)$到$L$的同胚；同时$(-1, 1)$与$(0, 1)$同胚，因此$L$与$(0, 1)$同胚。$L$的每个点都是割点，而$0$不是$[0, 1)$的割点；由@prop:mcon-cut-points可知$L$与$[0, 1)$不同胚。
3. 兰兰也不行。映射$x \mapsto x/2$在$(0, 1)$上没有不动点，映射$x \mapsto x + 1$在$\mathbb{R}$上也没有不动点。
:::

## 练习题

::: solution exr:mcon-which-connected
1. 不连通。双曲线上$x^2 = 1 + y^2 \ge 1$，所以$x \ne 0$，且$x > 0$与$x < 0$两个半平面将其分割。
2. 连通。圆盘与线段由@sec:mcon-images可知是连通的，且二者共享点$(1, 0)$。
3. 连通的。$x$轴是连通的，且每条线$\{ q \} \times \mathbb{R}$与$q \in \mathbb{Q}$均与之相接并相交。@prop:mcon-unions的第二部分适用。
4. 连通。该集合是闭象限$[0, \infty)^2$和$(-\infty, 0]^2$的并集。每个闭象限中任意两点之间的线段都包含在内，因此它是路径连通的，也是连通的。它们共享点$(0, 0)$。
5. 不连通。半平面$y > 0$和$y < 0$将其分割。
:::

::: solution exr:mcon-components-practice
1. 四个开象限。每个象限$Q$都是连通的，因为它包含其中任意两点之间的线段。每个$Q$都是开集，其余三个的并集也是开集，所以$Q$在该集合中既开又闭。与$Q$相交的连通集必含于$Q$。因此连通分支就是各个象限，且它们都是开集。
2. 这些线条是$\{ k \} \times \mathbb{R}$。每条线都连通，并且是集合与开带状区域$(k - \tfrac12, k + \tfrac12) \times \mathbb{R}$的交集，因此在集合中既是开集又是闭集。连通分量就是这些线条，它们都是开集。
3. 这些单个点。因为该集合可数（@exr:mcon-countable），或者因为其中连通子集都是区间。点$1/n$是孤立的，因此它们的连通分支是开集。连通分支$\{ 0 \}$不是开集。
4. 该集合在$\mathbb{R}$中是开集，因此由@ex:mcon-open-line可知其连通分支是开区间。对于$x > 0$，条件说明存在某个$k \ge 0$使$1/x \in (2k\pi, (2k+1)\pi)$成立。这给出$(1/\pi, \infty)$，以及$k \ge 1$情形下的区间$\big( 1/((2k+1)\pi), 1/(2k\pi) \big)$；对于$x < 0$，它给出$j \ge 1$情形下的区间$\big( -1/((2j-1)\pi), -1/(2j\pi) \big)$。
:::

::: solution exr:mcon-annulus-path
1. 路径$\gamma(t) = \tfrac32 \big( \cos(\pi(1 - t)), \sin(\pi(1 - t)) \big)$沿着半径为$\tfrac32$的圆的上半部分延伸。
2. 对于$x \in A$，从$x$到$\tfrac32 x / \lVert x \rVert$的线段位于一条射线上，其上各点的范数介于$\lVert x \rVert$与$\tfrac32$之间，因此它位于$A$内。半径为$\tfrac32$的圆上任意两点可经由圆上的一段弧相连。三条路径首尾相接，即可连接$A$中任意两点。
3. 没有第一个线段时，$A$是集合$(1, 2) \times (0, 2\pi)$在$(r, \theta) \mapsto (r \cos \theta, r \sin \theta)$下的像。该集合中任意两点之间的线段都包含在内，因此它是连通的，其像也是连通的。没有两个线段时，半平面$y > 0$和$y < 0$将该集合分割，因为集合$A$上的所有$x$轴上的点都被去除了。
:::

::: solution exr:mcon-closure-interior
1. 集合$U$和$V$不分割$A$，所以$A$必属于二者之一，不妨设为$U$。于是$A \cap V = \emptyset$，因为$A \subseteq B$且$B$中没有任何点同时属于这两个集合。取$b \in B \cap V$。由于$V$是开集，以$b$为中心的球包含于$V$；又由于$b \in \overline{A}$，该球与$A$相交。这与$A \cap V = \emptyset$矛盾。
2. 这些圆盘是连通的，且共享点$(0, 0)$，因此它们的并集是连通的。点$(0, 0)$不是内点：满足$y \ne 0$的点$(0, y)$到两个圆心的距离均为$\sqrt{1 + y^2} > 1$。所以内部是两个开圆盘的并集，这两个开圆盘互不相交且都是开集，它们将内部集合分割。
3. 区间$[0, 1]$是连通的，其边界$\{ 0, 1 \}$不连通。
4. $\mathbb{R}$的一个连通子集是区间。一个端点为$a < b$的区间的内部是$(a, b)$，采用无穷端点的约定，点的内部为空。两者都是连通的。
:::

::: solution exr:mcon-countable
1. 函数$f$连续，所以由@thm:mcon-image可知$f(X)$是连通的，再由@thm:mcon-intervals可知它是一个区间。它包含$f(p) = 0$和$f(q) = d(p, q)$，所以也包含$[0, d(p, q)]$。
2. 可数集的像仍是可数集，且$[0, d(p, q)]$是不可数的。
3. 若一个连通分支含有两个点，它就会是一个只含两个点的可数连通空间。
:::

::: solution exr:mcon-sphere
1. 这个映射是连续的，并且在$S$上的每一点处保持不变，因此它将$\mathbb{R}^n \setminus \{ 0 \}$映射到$S$。对于$n \ge 2$，空间$\mathbb{R}^n \setminus \{ 0 \}$由@ex:mcon-line-plane连通，所以$S$由@thm:mcon-image连通。
2. 在$S \setminus \{ N \}$上，有$x_n < 1$，所以$\sigma$是连续的。设$\tau(u)$为给定的映射。一个简单的计算得到$\lVert \tau(u) \rVert = 1$，且$\tau(u)$的最后一个坐标小于$1$。因此$\sigma(\tau(u)) = u$，因为$1 - (\lVert u \rVert^2 - 1)/(\lVert u \rVert^2 + 1) = 2/(\lVert u \rVert^2 + 1)$。反之，对于$x \in S \setminus \{ N \}$和$u = \sigma(x)$，关系$\sum_{i < n} x_i^2 = 1 - x_n^2$给出$\lVert u \rVert^2 + 1 = 2/(1 - x_n)$。由此得到$\tau(u) = x$。这两个映射都是连续的。
3. $\mathbb{R}^n$中把$p$映到$N$的正交映射把$S$映到$S$上，并且是等距映射。所以$S \setminus \{ p \}$与$S \setminus \{ N \}$以及连通的$\mathbb{R}^{n-1}$都同胚。因此$S$没有割点。对于$n \ge 3$，空间$\mathbb{R}^{n-1}$由@ex:mcon-line-plane知没有割点，而$\mathbb{R}$的每个点都是割点。
:::

::: solution exr:mcon-product
1. 映射$x \mapsto (x, y)$是将$X$同构到$X \times \{ y \}$的等距映射，因为$d_1((x, y), (x', y)) = d(x, x')$。所以$X \times \{ y \}$由@thm:mcon-image连接，对$\{ x \} \times Y$也成立。
2. $T_x$的两个部分都是连通的，并且共享点$(x, y_0)$，所以$T_x$是连通的。如果$X$或$Y$为空，则无需证明。否则取定$x_0 \in X$。每个$T_x$都包含$(x_0, y_0)$，并且$(x, y) \in T_x$。所以$X \times Y$是若干具有公共点的连通集的并集。
3. 映射$(x, y) \mapsto x$是利普希茨映射，利普希茨常数为$1$，当$Y$非空时，它将$X \times Y$映射到$X$。因此$X$是连通的，同样地，$Y$也是连通的。
4. 由第2部分及归纳法可知，对于乘积度量$d_1$，$\mathbb{R}^n = \mathbb{R}^{n-1} \times \mathbb{R}$是连通的。由于$d_2 \le d_1 \le \sqrt{n}\, d_2$，恒等映射是两个度量之间的同胚，而连通性是拓扑性质。
:::

::: solution exr:mcon-discrete-values
1. 对每个值$c$，集合$f^{-1}(\{ c \})$在它的每个点处都包含一个邻域，所以它是开集。它的补集是集合$f^{-1}(\{ c' \})$的并，其中$c' \ne c$，所以它也是开集。当$c = f(x_0)$时，该集合非空，所以由@prop:mcon-two-values它是$X$。
2. 函数$h = f/g$连续，且$h^2 = 1$，所以它的值属于$\{ -1, 1 \}$。由@prop:mcon-two-values，从$X$到两点集的连续映射是常值映射。所以$h = 1$或$h = -1$。
3. 取$f(x) = x$和$g(x) = \lvert x \rvert$。
:::

::: solution exr:mcon-lean
在第二个陈述中，$a$和$b$是空间中的点，该陈述说$f(a)$与$f(b)$之间的每个值都是$f$的一个取值。

```lean
example (a b : ℝ) (f : ℝ → ℝ) (hf : Continuous f) :
    IsPreconnected (f '' Set.Icc a b) :=
  isPreconnected_Icc.image f hf.continuousOn

example {X : Type*} [TopologicalSpace X] [PreconnectedSpace X] (a b : X) {f : X → ℝ}
    (hf : Continuous f) : Set.Icc (f a) (f b) ⊆ Set.range f :=
  intermediate_value_univ a b hf

example {X : Type*} [TopologicalSpace X] {s : Set X} (h : IsPathConnected s) :
    IsConnected s :=
  h.isConnected
```
:::

::: solution exr:mcon-comb
1. 底边和每个齿都是线段，所以它们都是路径连通的。齿上的点可以沿着这个齿连到底边，所以$K$中任意两点都可经一条路径相连：先沿着一个齿向下，沿底边前进，再沿另一个齿向上。点$(0, 1)$是$K$中的点$(1/n, 1)$的极限，所以$K \subseteq C \subseteq \overline{K}$，并且$C$由@prop:mcon-closure是连通的。
2. 集合$T$是连续映射$\gamma$下闭集$\{ (0, 1) \}$的原像。
3. 以$(0, 1)$为球心、半径为$\tfrac12$的球$B$中，$C$的点有$(0, 1)$，以及满足$y > \tfrac12$的点$(1/n, y)$，因为底边的距离至少为$1$。所以在区间$(t_0 - \delta, t_0 + \delta) \cap [0, 1]$上，$\gamma$的第一个坐标取值于$\{ 0 \} \cup \{ 1/n : n \ge 1 \}$。这个集合是可数的，所以由@exr:mcon-countable它是完全不连通的。由@prop:mcon-constant，第一个坐标在该区间上取常值，且等于$0$。$C \cap B$中第一个坐标为$0$的点只有$(0, 1)$。所以在$t_0$附近$\gamma(t) = (0, 1)$，并且$T$在$[0, 1]$中是开集。
4. 集合$T$包含$0$，并且它在连通空间$[0, 1]$中既是开集又是闭集。所以$T = [0, 1]$，且$\gamma$是常值映射。没有路径把$(0, 1)$与$C$中的其他点连接起来。
:::

::: solution exr:mcon-injections
1. 设$f \colon S \to \mathbb{R}$是连续单射。圆是紧集，所以由@thm:mcont-compact-bijection，$f$是到$f(S)$的同胚。集合$f(S)$是紧致且连通的，所以它是区间$[m, M]$，且$m < M$，因为$f$是单射。这与@ex:mcon-intervals-circle矛盾。
2. 从 $\mathbb{R}^2$ 到 $\mathbb{R}$ 的连续单射会限制为从圆上的一个单射。
3. 点$x(t)$和$y(t)$在$I$中，并且对所有的$t \in [0, 1]$都有$x(t) < y(t)$，因为$p < q$和$r < s$。函数$h(t) = f(y(t)) - f(x(t))$连续，且$h(0) = f(q) - f(p) < 0$、$h(1) = f(s) - f(r) > 0$。由@cor:mcon-ivt，存在$t$使$h(t) = 0$，所以$f$在两个不同的点$x(t)$和$y(t)$处取相同的值。这与单射性矛盾。
:::

::: solution exr:mcon-letters
1. 这些字母中的每一个都由一笔画成，且笔画不与自身相交。所以它是$[0, 1]$在一个连续单射下的像，由线段和弧段依次拼接而成，拼接方式为@exr:mcont-pasting。由@thm:mcont-compact-bijection，它与$[0, 1]$同胚。
2. E、F、T 和 Y 中的每一个都是三条弧的并，这些弧只在一个公共端点相交，即中间笔画或两臂相交的点。在 E 中，三条弧分别是中间笔画、竖笔上半段连同顶部笔画、竖笔下半段连同底部笔画。用保持公共端点的同胚，把一个字母的每条弧映到另一个字母的一条弧上。拼接所得的映射是紧集之间的连续双射，所以它是同胚。去掉 T 的公共端点后剩下三个连通分支，而$[0, 1]$中没有点具有这一性质，所以 T 与第1部分中的字母都不同胚。
3. 这两个字母都是四条弧的并，这些弧只在一个公共端点相交，第2部分的论证适用。
4. D 和 O 都是无交叉的闭曲线，所以每个都是圆在连续单射下的像，并且都与圆同胚。字母 H 有两个点，去掉其中任一个后都剩下三个连通分支。第2部分的字母有一个这样的点，第1、3和4部分的字母没有这样的点，所以@prop:mcon-cut-points把每一类都排除了。
:::

::: solution exr:mcon-countable-complement
1. 如果$a$在线段从$x$到$z$上，则$a \ne x$，且$z$在过$x$和$a$的直线上。这条直线不是$L$，因为$x \notin L$，所以它与$L$至多交于一点。从$z$到$y$的线段也是如此。所以至多有两个点$z$对$a$是不好的。
2. 直线$L$是不可数的，其中只有可数多个点对某个$a \in A$是坏的。对其他任何$z$，路径$P_z$避开$A$，并且在$\mathbb{R}^2 \setminus A$中把$x$与$y$连接起来。
3. 集合$\mathbb{Q}^2$是可数的，所以第2部分适用，由@thm:mcon-path-connected得到连通性。$\mathbb{R} \setminus \mathbb{Q}$中若有两个不同的点，则其连通子集是一个正长度的区间，并且含有有理数。
:::

::: solution exr:mcon-epsilon-chains
1. 集合$U$和$V$在$K$中都是闭集，因为它们互为补集，所以由@prop:cpt-closed-subset它们是紧集。由@cor:mcont-nearest-point的第3部分，存在$r > 0$，使得对$u \in U$和$v \in V$有$d(u, v) \ge r$。取一条从$U$中的点到$V$中的点的$r$-链。其中有一步从$U$中的点到$V$中的点，其长度小于$r$，这是不可能的。
2. 一个方向是第1部分，另一个是@prop:mcon-epsilon-chain。
3. 对于有理数$x < y$和整数$m > (y - x)/\varepsilon$，点$x + k(y - x)/m$（$k = 0, \dots, m$）是有理点，并构成一个 ε-链。但$\mathbb{Q} \cap [0, 1]$不连通。
4. 康托尔集在$[0, \tfrac13] \cup [\tfrac23, 1]$中。从$0$到$1$的链中，有一步从一个不超过$\tfrac13$的点到一个至少为$\tfrac23$的点。这一步的长度至少为$\tfrac13$，所以它不是$\tfrac13$-链。
:::

::: solution exr:mcon-sierpinski
1. 假设只有$F_1, \dots, F_m$非空，且$m \ge 2$。那么$F_1$是闭集，它的补集$F_2 \cup \dots \cup F_m$也是闭集。所以$F_1$在$[0, 1]$中既是开集又是闭集，它非空，也不是$[0, 1]$的全部。这与@thm:mcon-intervals矛盾。
2. 如果$F_k$不与$[a, b]$相交，取$a' = a$和$b' = b$。否则$a$或$b$不在$F_k$中，因为它们属于不同的集合；由对称性，设$a \notin F_k$。集合$F_k \cap [a, b]$是闭的、有界的且非空的，所以它有最小点$c$，并且$c > a$。取$a \in F_i$，其中$i \ne k$。集合$F_i \cap [a, c]$有最大点$a'$，并且$a' < c$，因为$c \in F_k$。任取$b' \in (a', c)$，令$b' \in F_m$。那么$m \ne i$，因为$a'$是$F_i$在$[a, c]$中的最大点。区间$[a', b']$包含在$[a, c)$中，所以它避开$F_k$。
3. 取两个不同集合中的$a_0 < b_0$，令$J_0 = [a_0, b_0]$。把第2部分用于$k = 1, 2, \dots$，得到嵌套闭区间$J_k$，满足$J_k \cap F_k = \emptyset$。由@prop:reals-nested-intervals，某点$x$属于每个$J_k$。那么$x$不属于任何$F_k$，但$x \in [0, 1]$。
4. 第2和第3部分仅使用了端点位于不同集合的区间$[a, b]$，因此相同的证明也适用于$\mathbb{R}$。空间$\mathbb{Q}$是可数多个闭集$\{ q \}$、$q \in \mathbb{Q}$的并集，因此该结论在此空间中不成立。在证明中，嵌套区间的公共点不必是有理数。
:::

::: solution exr:mcon-epsilon-components-compute
1. 这个包`examples/N3/components`实现了这一功能。它的测试检查$j = 0, \dots, 9$的计数$2^j$，其中$\varepsilon$略低于$3^{-j}$，略高于$3^{-(j+1)}$。它还验证并查集程序在$300$个随机线段点上的大间隙计数是否一致。
2. 圆上的相邻点相距$2 \sin(\pi/100) \approx 0.063$，两个圆在点$(1, 0)$和$(2, 0)$处相距$1$。对于$\varepsilon = 0.5$，每个圆是一个ε-组件，且没有步骤连接这两个圆，因此共有$2$个。对于$\varepsilon = 1.5$，从$(1, 0)$到$(2, 0)$的步骤连接了它们，因此有$1$个。测试验证了这两种情况的计数。
3. 最小$\varepsilon$是经过所有点的最短树中最长边的长度。为了求它，按距离对点对排序，然后按此顺序连接类，直到只剩一类为止。对于每种大小的三个随机样本，程序得到$n = 100$的值在$0.13$到$0.21$之间，$n = 1000$的值在$0.050$到$0.061$之间，$n = 10000$的值在$0.018$到$0.023$之间。单位正方形中$n$个点的典型间距为$1/\sqrt{n}$，最大间隙稍慢地缩小。这些数值接近$\sqrt{\log n / (\pi n)}$，即$0.12$，$0.047$和$0.017$。
:::
