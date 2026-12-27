---
title: 保持良好性质的映射
---

每个靠近良好映射的映射，是否仍然良好？答案取决于“靠近”是什么意思。

## 映射之间的距离

取圆$S^1 = \mathbb{R}/2\pi\mathbb{Z}$的恒等映射，写作$f(x) = x$；并取$g_n(x) = x + \tfrac2n \sin nx$。$f$与$g_n$的值相差至多为$2/n$。但$g_n'(x) = 1 + 2 \cos nx$有零点，所以无论$n$多大，$g_n$都不是浸入。在@fig:trnv-stability中，这是图(b)。因此我们还要比较一阶导数。

::: figure fig:trnv-stability {fig=g9-trnv-stability width=1.0}
从区间到直线的三个映射，画成图象。（a）映射$f(x) = x$，以及其图象周围的一条带状区域。（b）一个映射，其图象始终在带状区域内，但来回折返很多次。（c）一个映射，其斜率也接近$1$。它又是递增的。
:::

::: definition def:trnv-c1-topology (带导数的距离) {lean="none: a definition of this chapter; Mathlib has no such distance for maps between manifolds"}
设$M$是紧致的，且$N \subseteq \mathbb{R}^K$作为子集是闭集。选取$M$的有限多个坐标卡$\varphi_i \colon V_i \to \mathbb{R}^m$，以及覆盖$M$的紧集$K_i \subseteq V_i$。对光滑映射$f, g \colon M \to N$和$r \geq 0$，令$d_r(f, g)$为下面这些数的最大值：
$$ \bigl| \partial^\alpha \bigl( f \circ \varphi_i^{-1} - g \circ \varphi_i^{-1} \bigr)(u) \bigr| \qquad \text{for all } i , \ u \in \varphi_i(K_i) , \ |\alpha| \leq r . $$ {#eq:trnv-distance}
光滑映射$M \to N$的集合$\mathcal{O}$在$C^r$拓扑下是开集，如果每个$f \in \mathcal{O}$都存在$\delta > 0$，使得$d_r(f, g) < \delta$蕴含$g \in \mathcal{O}$。它在$C^\infty$拓扑下是开集，如果每个$f \in \mathcal{O}$都存在这样的$r$和这样的$\delta$。在$C^1$拓扑下是开集的映射类称为**稳定映射类**。
:::

这些开集与选择无关。对其他坐标卡，由链式法则，新导数可写成旧导数的组合，这些旧导数的阶数与新导数相同或更低，系数有界。设$e \colon N \to \mathbb{R}^{K'}$是另一个闭嵌入。利用@lem:trnv-retraction到$\rho$的收缩映射，映射$\Psi = e \circ \rho$在开集$U \supseteq N$上光滑。$\Psi$的导数在$f(M)$于$U$中的紧邻域上一致连续。因此，若$d_r(f, g)$很小，则$\Psi \circ f - \Psi \circ g$直到$r$阶的导数也很小。

设$F \colon M \times \mathbb{R} \to N$是光滑的。$F$的所有导数在紧集上一致连续，所以当$t \to 0$时，对每个$r$都有$d_r(F_t, F_0) \to 0$。因此，若$F_0$属于一个稳定类，则对所有充分小的$|t|$，$F_t$也属于该类。

## 稳定性定理

::: theorem thm:trnv-stability (映射的稳定类) {lean="none: Mathlib has no topology on the smooth maps between manifolds that sees derivatives"}
设$M$是不带边界的紧致流形，$Z \subseteq N$是作为闭集的子流形。在光滑映射$M \to N$的集合中，以下各类在$C^1$拓扑中是开集：浸入、淹没、与$Z$横截的映射、嵌入和微分同胚。
:::

::: proof
*横截映射。* 设$f \pitchfork Z$，并设$x \in M$。我们找到一个$x$的紧邻域$K$和一个$\delta > 0$，使得$d_1(f, g) < \delta$时，$g$在$K$的各点处与$Z$横截。若$f(x) \notin Z$，取$K$，使得$f(K) \cap Z = \emptyset$。紧集$f(K)$与闭集$Z$的距离为正。若$f(x) \in Z$，取邻域$V$上的淹没$\Phi \colon V \to \mathbb{R}^k$，它定义在$f(x)$附近，并满足$Z \cap V = \Phi^{-1}(\mathbf{0})$。$d(\Phi \circ f)$在$x$处的秩为$k$。因此坐标卡内存在$K$，满足$f(K) \subseteq V$，在其上该秩处处为$k$。若$d_1(f, g)$很小，则$g(K) \subseteq V$，并且$d(\Phi \circ g)$在$K$上一致接近$d(\Phi \circ f)$。所以它在$K$上仍有秩$k$，从而$g$在该处与$Z$横截。有限多个集合$K$覆盖$M$，取其中最小的$\delta$对$M$都适用。

*浸入和淹没。* 单射或满射的线性映射，在经过很小的改变后仍然如此。用紧邻域作同样的论证即可。

*嵌入。* 设$f$是一个嵌入。若该命题不成立，则存在$g_j$，使得$d_1(f, g_j) \to 0$成立，但它们不是嵌入。当$j$很大时，它们是浸入。由于$M$是紧致的，单射的浸入是嵌入，因此存在$x_j \neq y_j$，使得$g_j(x_j) = g_j(y_j)$成立。取子列后，$x_j \to x$且$y_j \to y$。于是$f(x) = f(y)$，从而$x = y$。取$x$附近的一个坐标卡，其像是球，令$u_j = (x_j - y_j)/|x_j - y_j|$。再取子列，得到$u_j \to u$。于是
$$ \mathbf{0} = \frac{g_j(x_j) - g_j(y_j)}{|x_j - y_j|} = \int_0^1 d(g_j)_{y_j + t(x_j - y_j)}(u_j) \, dt \longrightarrow df_x(u) . $$ {#eq:trnv-difference-quotient}
由于$|u| = 1$且$df_x$是单射，这导致矛盾。

*微分同胚。* 设$f$为一个微分同胚。则$N$是紧集，且其有限多个连通分支之间的距离为正。设$N_0$为一个连通分支，且$M_0 = f^{-1}(N_0)$。若$d_1(f, g)$足够小，则$g$是一个嵌入，且$g(M_0) \subseteq N_0$。由于$\dim M = \dim N$，集合$g(M_0)$在$N_0$中是开集。它也是紧致且非空的，因此$g(M_0) = N_0$。这对每个$N_0$都成立，所以$g$是满射。
:::

::: corollary cor:trnv-open-dense (横截映射构成开稠密集) {lean="none: Mathlib has no topology on the smooth maps between manifolds that sees derivatives"}
设$M$是不带边界的紧致流形，$Z \subseteq N$是作为闭集的子流形。与$Z$横截的映射在$C^1$拓扑中是开集，并且对每个光滑$f \colon M \to N$，在任意距离$d_r(f, g) < \delta$内都有这样的映射。
:::

::: proof
第一部分是@thm:trnv-stability。在@thm:trnv-homotopy的证明中，对几乎每一个$\mathbf{s}$有$g = F(\cdot, \mathbf{s})$，对$\mathbf{s} \to \mathbf{0}$有$d_r(F(\cdot, \mathbf{s}), f) \to 0$。
:::

如果$Z$的原像只由离散的点组成，那么只要途中所有映射都横截，这些点的个数也保持不变。

::: corollary cor:trnv-constant-count (点的个数不变) {lean="none: Mathlib has no transversality of maps to a submanifold"}
设$M$是不带边界的紧致流形，$Z \subseteq N$是作为闭集的子流形，并且$\dim M = \operatorname{codim} Z$。设$H \colon M \times \mathbb{R} \to N$是光滑的，并假设对每个$t \in [0, 1]$，$H_t = H(\cdot, t)$与$Z$横截。则对$t \in [0, 1]$，$H_t^{-1}(Z)$是有限集，并且其点数与$t$无关。
:::

::: proof
设$t_0 \in [0, 1]$。由@thm:trnv-preimage-boundary可知，集合$H_{t_0}^{-1}(Z)$是$0$维的紧致流形，所以它由有限个点$x_1, \dots, x_l$组成。

*在$x_i$附近。* 取淹没$\Phi$到$\mathbb{R}^k$，定义在$H(x_i, t_0)$附近，其零点恰好是$Z$的点，且$k = \dim M$。由横截性，$x \mapsto \Phi(H(x, t_0))$在$x_i$处的导数满射，因此可逆。由隐函数定理，$x_i$有一个开邻域$V_i$，它可任意小，使得对$t_0$附近的每个$t$，$H_t^{-1}(Z)$在$V_i$中恰有一个点。所以我们可以取两两不相交的集合$V_i$。

*远离所有$x_i$时。* 集合$L = M \setminus \bigcup V_i$是紧集。假设存在$t_j \to t_0$和$y_j \in L$，使得$H(y_j, t_j) \in Z$成立。取子列后，$y_j \to y \in L$。于是$H(y, t_0) \in Z$，因为$Z$是闭集。但$H_{t_0}^{-1}(Z)$在$L$中没有点，矛盾。

所以对所有靠近$t_0$的$t \in [0, 1]$，这个数都是$l$。$[0, 1]$上的局部常值函数是常值函数。
:::

特别地，设$M$和$Z$如推论所述，设$f \colon M \to N$与$Z$横截，且设$d_1(f, g)$很小。取@lem:trnv-retraction的收缩映射$\rho$和@lem:pou-step中的分步映射$h$。所有映射$\rho \circ (f + h(t)(g - f))$都接近$f$，所以它们与$Z$横截。因此$f$和$g$在$Z$的原像中的点数相同。

如果$Z$不是闭集，横截映射不必是开集。$\mathbb{R}^2$中有一个圆在$(0, 0)$处接触$x$轴，它避开了$Z = \{ (t, 0) : t > 0 \}$。但向右稍作平移，它就会接触$Z$。

## 当 M 不紧致时

对非紧致的$M$，有两种常用拓扑。在弱拓扑中，若导数在一个紧集上接近，则$g$接近$f$。一个在$[-n, n]$上与$\mathbb{R}$的恒等映射相同的映射，可以在外部折返。因此浸入在该拓扑中不是开集。对$\mathbb{R}$有一个统一界也不够。映射$f(x) = e^x$是嵌入，且$g(x) = e^x + \delta \sin x$满足$|g - f| \leq \delta$和$|g' - f'| \leq \delta$。但$g'(x) = e^x + \delta \cos x$在很靠左处有零点。

**强$C^1$拓扑**允许界变化。取$M$的一个局部有限覆盖，由位于坐标卡中的紧集$K_i$组成，并取正数$\varepsilon_i > 0$。对所有$i$，在$K_i$上函数值和一阶导数与$f$之差都小于$\varepsilon_i$的映射$g$，构成$f$的一个基本邻域。在这种拓扑下，对每个不带边界的$M$，@thm:trnv-stability中的五类都是开集[@hirsch1976，第2、3章]。对紧致的$M$，这三种概念一致。

::: check chk:trnv-stability
1. 设$f \colon M \to N$是紧致流形的浸入。每个满足$d_0(f, g)$较小的映射$g$都是浸入吗？
2. 微分同胚的证明在哪里用到$M$不带边界？请对闭圆盘举一个反例。
3. 设$M$是紧致的，$f \colon M \to \mathbb{R}$是有正则值$0$的函数。每个满足$d_1(f, g)$较小的$g$都以$0$为正则值吗？
:::
