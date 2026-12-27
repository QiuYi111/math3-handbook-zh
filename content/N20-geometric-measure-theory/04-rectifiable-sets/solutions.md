---
title: 答案与解法
---

## 自我检测

::: answer chk:rcfb-opening
1. 有$4^k$个边长为$4^{-k}$的正方形。对所有$k$，它们的边长之和是$1$。
2. $h$是一个映射，它能把距离放大到$\sqrt5$倍。所以我们只得到$\sqrt5 \, \mathcal{H}^1(F) \ge 3$。
3. $x$轴可行。投影是$C$，对每个$k$，它都能被$2^k$个长度为$4^{-k}$的区间覆盖。$y$轴也可行，对角线同样可行，如@sec:rcfb-unrectifiable所示。
:::

::: answer chk:rcfb-definition
1. 集合$\mathbb{Q}^2$是可数的，因此$\mathcal{H}^1(\mathbb{Q}^2) = 0$；它是可$1$求长的。平面则不是。它的测度$\mathcal{H}^1$不是σ-有限的，因为满足$\mathcal{H}^1(A) < \infty$的集合，其面积为$0$。
2. 全都行。取$f_1$为$\mathbb{R}^n$上的恒等映射。
3. 它使用了@thm:lipf-lusin，并且用到了$f$把零测集$Z$映成零测集这一点。连续映射可以把零测集映到整个正方形上。
:::

::: answer chk:rcfb-tangent
1. 过$0$、方向为$E$的直线。一个点的长度为$0$，而点$x$不一定在$E$中。
2. $\varphi$沿从$0$出发、方向与线段相同的射线积分。所以端点处没有近似切线。那里的密度为$\frac12$。
3. 函数$1$没有紧支集。在$T$上的积分会是无穷大，左边等于$r^{-m} \mathcal{H}^m(E)$，而它没有考虑靠近$x$的点。
:::

::: answer chk:rcfb-area
1. 切向导数把单位向量$(\cos \alpha, \sin \alpha)$映为$\cos \alpha$。所以$J^E f = |\cos \alpha|$。
2. 在两极点处，$x_3 = \pm 1$。在那里，切平面垂直于$e_3$。
3. 在用coarea公式时，我们把$E$的切片与$\mathbb{R}^m$中的切片作比较，映射$g_i$会把切片的测度$\mathcal{H}^{m-k}$乘上一个因子。这个因子只有在$\varepsilon$很小时才接近$1$。面积公式对$g$和对任意$\varepsilon$的$f \circ g$都是精确恒等式。
:::

::: answer chk:rcfb-cones
1. 当$m = n$时，有$T = \mathbb{R}^n$和$T^\perp = \{0\}$，所以$X(x, T, a) = \mathbb{R}^n$。引理说明$E$位于从$\mathbb{R}^n$到$\{0\}$的函数的图像上，这个图像就是$\mathbb{R}^n$。
2. 在同一张图上。对$x, y \in E$，条件说的是$|P_{T^\perp}(y - x)| \le |P_T(y - x)|$。所以$E$是$P_T(E)$上函数的图像，其利普希茨常数为$1$，并且该函数可延拓到$T$上。
3. 界$\mu(\overline{B}(y_i, \frac{\rho_i}{4})) \ge \frac1j (\frac{\rho_i}{4})^m$需要对所有$i$取同一个$j$。对$y_i \in E'$，数值$j$可能随$i$增长。
:::

::: answer chk:rcfb-unrectifiable
1. $R$是线段，$U$是$F$去掉线段上的点，至多相差一个零测集。集合$F$与线段的交集是$C \times \{0\}$，它是一个零测集。
2. 是的。如果$U' \subset U$，那么$\mathcal{H}^m(U' \cap f(\mathbb{R}^m)) \le \mathcal{H}^m(U \cap f(\mathbb{R}^m)) = 0$。
3. 该定理说的是几乎所有的$\theta$。例外方向构成一个零测集，而$\arctan 2$就是其中之一。
:::

::: answer chk:rcfb-continua
1. 一个例子是函数$\sin \frac1x$在$(0, 1]$上的图像的闭包$E$。它紧致且连通。连续映射下$[0, 1]$的像中任意两点在像内都可用路径连接，而$E$中没有路径连接点$(0, 0)$和$(1, \sin 1)$。由@thm:rcfb-continua可知，它的长度是无穷大。
2. 在@lem:rcfb-growth中用来给出小球内长度的下界。然后在第3步中用到，那里两个缺失点之间的空隙会把$E_j$分开。而@lem:rcfb-blaschke需要它来证明$E$连通。
3. 是的。取一个子列，使$\mathcal{H}^1(E_j)$趋于它的下极限。如果对该子列中无穷多个$j$，$E_j$都是连通的，就对这些$j$应用该定理。否则，对子列中所有充分大的$j$，$E_j$是两个部分$A_j$和$B_j$的并。由@lem:rcfb-blaschke，再取一个子列，使$A_j \to A$和$B_j \to B$，其中$E = A \cup B$。于是$\mathcal{H}^1(E) \le \mathcal{H}^1(A) + \mathcal{H}^1(B) \le \liminf_j (\mathcal{H}^1(A_j) + \mathcal{H}^1(B_j))$。
:::

::: answer chk:rcfb-beta
1. 对于直线的子集。如果$E$不包含在一条直线内，那么$E$中有三个不共线的点。设$Q = [0, 2^k)^n$。那么$3Q$包含立方体$[-2^k, 2^k)^n$。当$k$充分大时，这三个点都在其中，并且$\beta_E(Q) > 0$。
2. 对小立方体，$3Q$中至多含$E$的一个点，所以$\beta_E(Q) = 0$。对大立方体，有正文中的界，它在所有层级上的和是有限的。介于两者之间，只有有限个立方体满足$E \cap 3Q \ne \emptyset$。
3. 是的。该集合位于两条线段的并上，是长度有限的连续统。
:::

::: answer chk:rcfb-computing
1. 正方形$Q'$的点$y$属于$3Q$，当且仅当$Q$是$Q'$或其八个相邻之一。
2. 集合$p_\theta(F_k)$紧致且递减。它们的交集是$p_\theta(F)$：如果$t$属于所有这些集合，那么紧集$\{ x \in F_k : p_\theta(x) = t \}$非空且递减，所以它们有公共点。交集的长度是这些长度的极限。
3. 最后一句。四个点共线，所以凸包只有两个角点。
:::

## 练习题

::: solution exr:rcfb-union
设$E = \bigcup_j E_j$，并设映射$f_{j,i}$覆盖$E_j$，至多相差一个零测集$Z_j$。所有$f_{j,i}$合起来是可数多个映射，它们覆盖$E$，至多相差零测集$\bigcup_j Z_j$。集合$E$是可数个可测集的并，所以可测。对可测子集$E' \subset E$，$E$中的映射同样适用，因为$E' \setminus \bigcup_i f_i(\mathbb{R}^m) \subset E \setminus \bigcup_i f_i(\mathbb{R}^m)$。
:::

::: solution exr:rcfb-koch-length
长度是$4^k \cdot 3^{-k} = (\frac43)^k$。我们需要$k > \frac{\log 100}{\log (4/3)} = 16.007\ldots$。所以$k = 17$。确实，$(\frac43)^{16} = 99.77$和$(\frac43)^{17} = 133.03$。
:::

::: solution exr:rcfb-circle-tangent
设$x = (\cos \alpha, \sin \alpha)$。在$x$附近，圆是直线$T = \{ v : v \cdot x = 0 \}$上$C^1$函数的图像，点$x$正下方那一点的导数为$0$。圆的另一半与$x$有正距离，所以在极限中不起作用。由@thm:rcfb-tangent的证明中的第1步，在每个$x \in E$处都存在近似切线。它就是$T_xE = T$，即与$x$正交的向量之集。

如果$x \notin E$，那么球$B(x, \delta)$与$E$不相交。如果$\varphi = 0$在$B(0, R)$之外，那么对$Rr < \delta$，@eq:rcfb-tangent中的积分为$0$。极限是$0$，而这对每个$\varphi$都不是沿一条直线的积分。所以不存在近似切线。
:::

::: solution exr:rcfb-countable
我们有$\mathcal{H}^1(D) = 0$。所以$D$可测，并且它是$1$-可求长的，对任意映射$f_1$都是如此。另外，对每个$f$，有$\mathcal{H}^1(D \cap f(\mathbb{R})) = 0$，所以$D$是纯$1$-不可求长的。在每个$x \in \mathbb{R}^n$处，对所有的$r$和$\varphi$，@eq:rcfb-tangent中的积分都是$0$。如果$\varphi \ge 0$且$\varphi(0) > 0$，则$\varphi$沿过$0$的直线$T$的积分是正的。所以$D$在任何点处都没有近似切线。
:::

::: solution exr:rcfb-product
*零测集。* 设$\mathcal{H}^m(Z) = 0$，$\varepsilon > 0$，$\delta \in (0, 1)$。存在集合$Z_j$覆盖$Z$，以及数$d_j \in (0, \delta)$，满足$\operatorname{diam} Z_j \le d_j$和$\sum_j d_j^m < \varepsilon$。（取直径足够小的覆盖，再给每个直径加一个小数。）把$[0, 1]$分成至多$\frac{1}{d_j} + 1 \le \frac{2}{d_j}$个区间$I$，每个长度不超过$d_j$。集合$Z_j \times I$覆盖$Z \times [0, 1]$，直径至多为$\sqrt2 \, d_j$。幂之和不超过
$$ \sum_j \frac{2}{d_j} (\sqrt2 \, d_j)^{m+1} = 2^{(m+3)/2} \sum_j d_j^m < 2^{(m+3)/2} \varepsilon . $$
这里$\delta$和$\varepsilon$是任意的。所以$\mathcal{H}^{m+1}(Z \times [0, 1]) = 0$。

*集合$E \times [0, 1]$。* 由@lem:rcfb-pieces，$E = Z \cup \bigcup_i K_i$，其中$K_i$是紧集，$Z$是零测集。所以$E \times [0, 1]$是紧集$K_i \times [0, 1]$与一个零测集的并，因而可测。如果利普希茨映射$f_i$覆盖$E$，至多相差零测集$Z'$，那么从$\mathbb{R}^{m+1}$到$\mathbb{R}^{n+1}$的映射$(u, t) \mapsto (f_i(u), t)$是利普希茨的。它们覆盖$E \times [0, 1]$，至多相差$Z' \times [0, 1]$的一个子集，而后者是零测集。
:::

::: solution exr:rcfb-image
设$E = Z \cup \bigcup_i K_i$如@lem:rcfb-pieces中那样。那么$f(E) = f(Z) \cup \bigcup_i f(K_i)$。集合$f(K_i)$是紧集，且$\mathcal{H}^m(f(Z)) \le \operatorname{Lip}(f)^m \mathcal{H}^m(Z) = 0$。所以$f(E)$可测。如果映射$f_i$覆盖$E$，至多相差零测集$Z'$，那么利普希茨映射$f \circ f_i$覆盖$f(E)$，至多相差零测集$f(Z')$的一个子集。

这个问题的答案是否定的。由@thm:rcfb-four-corner，$F$是纯$1$-不可求长的。利普希茨映射$(x, y) \mapsto (x + 2y, 0)$把它映到线段$[0, 3] \times \{0\}$上，而这条线段是$1$-可求长的，长度为$3$。
:::

::: solution exr:rcfb-infinite
集合$E$是直线$\mathbb{R} \times \{q\}$（$q \in \mathbb{Q}$）的并。每条直线都是$\mathbb{R}$在利普希茨映射$t \mapsto (t, q)$下的像。所以$E$是$1$-可求长的。

设$x = (x_1, x_2)$，$r > 0$。对无穷多个满足$|q - x_2| < \frac r2$的有理数$q$，直线$\mathbb{R} \times \{q\}$与$B(x, r)$相交于长度为$2\sqrt{r^2 - (q - x_2)^2} > \sqrt3 \, r$的线段。所以$\mathcal{H}^1(E \cap B(x, r)) = \infty$。设$\varphi \in C_c(\mathbb{R}^2)$，其中$\varphi \ge 0$且$\varphi = 1$在$B(0, 1)$上。$E$在$\varphi(\frac{y - x}{r})$上的积分至少为$\mathcal{H}^1(E \cap B(x, r)) = \infty$。
:::

::: solution exr:rcfb-bv
函数$v$是递增的，所以$s$是严格递增的。设$S = s([a, b])$。它是区间$[s(a), s(b)] = [a, b + V]$的子集，长度为$b - a + V$。对$x < x'$，各变化量可相加（@prop:bv-additive），所以$|u(x') - u(x)| \le v(x') - v(x)$，并且
$$ |(x', u(x')) - (x, u(x))| \le (x' - x) + |u(x') - u(x)| \le s(x') - s(x) . $$
所以映射$\gamma \colon S \to \mathbb{R}^2$，即$\gamma(s(x)) = (x, u(x))$，其利普希茨常数为$1$，并且$\gamma(S) = G$。由@thm:lipf-kirszbraun，它可延拓为$\mathbb{R}$上的利普希茨映射。

函数$u$是两个递增函数$v$和$v - u$的差。因此，它是 Borel 函数，其图像$G$是 Borel 集。故$G$是$1$-可求长的。由@prop:haus-lipschitz得$\mathcal{H}^1(G) \le \mathcal{H}^1(S) \le b - a + V$。
:::

::: solution exr:rcfb-touching
设$T$为$x$轴。两条抛物线都是在$T$上的$C^1$函数，其导数为$0$，在$0$处。它们仅在点$0$相交。由@eq:rcfb-smooth-blow-up应用于它们各自在$0$附近的区域，极限为$2 \int_T \varphi \, d\mathcal{H}^1$。取$\varphi \ge 0$，其中$\varphi(0) > 0$仅依赖于$|x|$。则所有过$0$的直线都给出相同的正数，且极限是这个数的两倍。因此，$E$在$0$处没有近似的切线。该处的密度为$2$。

在$E$的其他每一点处，切线都存在。由推论，两条抛物线的切线在几乎每个公共点处都一致。唯一的公共点是$0$，它是零测集，所以推论在这里什么也说明不了。不过切线仍然一致。
:::

::: solution exr:rcfb-diagonal
集合$C$是$\frac14 C$与$\frac14 C + \frac34$的并集。两个相似映射的相似比为$\frac14$，它们将开区间$(0, 1)$分别映射到不相交的子区间$(0, \frac14)$和$(\frac34, 1)$。由@thm:haus-self-similar可知，$C$的维数$s$满足$2 \cdot 4^{-s} = 1$，因此$s = \frac12$。

点$(t, t)$位于$F = C \times C$中，当且仅当$t \in C$。因此，第一条对角线与$F$的交集，是$C$在映射$t \mapsto (t, t)$下的像。该映射把距离乘以$\sqrt2$。这个像的维数为$\frac12$。

集合$C$满足$1 - C = C$：因为$\sum_j 3 \cdot 4^{-j} = 1$，数$1 - \sum_j a_j 4^{-j}$等于$\sum_j (3 - a_j) 4^{-j}$，其各位数字仍然属于$\{0, 3\}$。因此，点$(t, 1 - t)$位于$F$中，当且仅当$t \in C$。同样地，第二条对角线给出维数$\frac12$。
:::

::: solution exr:rcfb-arctan2
1. 我们有$F \subset F_k \subset [0, 1]^2$。因此由@eq:rcfb-onto得$[0, 3] = h(F) \subset h(F_k) \subset h([0, 1]^2) = [0, 3]$。
2. 点$z = (x, y) \in F$的数字为$a_j, b_j \in \{0, 3\}$，它们由$z$唯一确定。确实，第一位数字说明是$x \le \frac14$还是$x \ge \frac34$，依此类推。我们有$h(z) = 3 \sum_j c_j 4^{-j}$，其中$3c_j = a_j + 2b_j$。映射$(a_j, b_j) \mapsto c_j$是到$\{0, 1, 2, 3\}$上的双射。如果$\frac t3$在以$4$为底时只有一种展开式，那么$t$决定了所有$c_j$，从而决定$z$。在$[0, 1]$中具有两种展开式的数，正是形如$i 4^{-k}$的数，其中整数$i$满足$k$，$0 < i < 4^k$。设$N$是由数$3i4^{-k}$组成的可数集。
3. 不能。假设$A \subset F$满足$\mathcal{H}^1(A) > 0$，且存在利普希茨映射$g \colon h(A) \to A$，使得$g(h(z)) = z$。由@thm:lipf-kirszbraun，它可延拓为利普希茨映射$g \colon \mathbb{R} \to \mathbb{R}^2$。那么$A \subset F \cap g(\mathbb{R})$。这是零测集，因为$F$是纯$1$-不可求长的。这导致矛盾。
:::

::: solution exr:rcfb-circles
这样的圆只有可数多个。以$c$为圆心、以$\rho > 0$为半径的圆，是$\mathbb{R}$在利普希茨映射$t \mapsto c + \rho (\cos t, \sin t)$下的像。因此$E$是$1$-可求长的。

设$B(x, r)$为球。取有理数中心$c$，使得$|c - x| < \frac r4$。对无穷多个有理数$\rho \in (\frac r4, \frac r2)$，以$c$为圆心、以$\rho$为半径的圆都包含在$B(x, r)$中，且其周长大于$\frac{\pi r}{2}$。这些圆两两不相交。因此$\mathcal{H}^1(E \cap B(x, r)) = \infty$。

抛物线与圆 $(x - c_1)^2 + (y - c_2)^2 = \rho^2$ 的交点满足方程 $(x - c_1)^2 + (x^2 - c_2)^2 = \rho^2$。这是一个关于 $x$ 的次数为 $4$ 的多项式方程，因此这样的交点最多有四个。故抛物线与 $E$ 的交点构成一个可数集。
:::

::: solution exr:rcfb-projection-length
该软件包中的函数`Length(6, 1, q)`给出以下数值。

| $q$ | $1$ | $2$ | $3$ | $4$ | $5$ | $6$ | $7$ | $8$ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 长度 | $0.2517$ | $1.3416$ | $0.5040$ | $0.2302$ | $0.3884$ | $0.5712$ | $0.6125$ | $0.7442$ |

对于$q = 8$，在每一步从$1$到$6$的长度是$0.7442$。我们求$F$在这个方向上的投影。设$e_j, f_j \in \{0, 1\}$和$a_j = 3e_j$，$b_j = 3f_j$。
$$ x + 8y = 3 \sum_{j \ge 1} (e_j + 8 f_j) 4^{-j} = 6 f_1 + 3 \sum_{j \ge 1} (e_j + 2 f_{j+1}) 4^{-j} , $$
因为$8 \cdot 4^{-j} = 2 \cdot 4^{-(j-1)}$。数字$e_j + 2f_{j+1}$取遍$\{0, 1, 2, 3\}$中的所有值，且与$f_1$无关。所以$F$的像是$[0, 3] \cup [6, 9]$，长度为$6$。投影的长度为$\frac{6}{\sqrt{65}} = 0.7442$。由于$F \subset F_k$，每一步的长度至少为此值；第$1$步的长度为$\frac{24}{4 \sqrt{65}} = \frac{6}{\sqrt{65}}$。由于各步长度递减，从$1$起每一步的长度都等于此值。
:::

::: solution exr:rcfb-half
设$L_j = \mathcal{H}^1(E_j)$，$\ell = \liminf_j L_j$。我们可以假设$\ell < \infty$，并取子列使$L_j \to \ell$。由@thm:rcfb-continua可知，存在映射$\gamma_j$，把$[0, 1]$映满$E_j$，其常数为$2L_j$。所有$E_j$都在同一个球内。由 Arzelà–Ascoli 定理，存在一个子列一致收敛到映射$\gamma$，且$\gamma$的常数为$2\ell$。

我们来证明$\gamma([0, 1]) = E$。点$\gamma(t)$是点$\gamma_j(t) \in E_j$的极限，因此它到$E$的距离为$0$。设$x \in E$。存在$x_j \in E_j$满足$x_j \to x$，且$x_j = \gamma_j(t_j)$。取子列使$t_j \to t$，于是有$\gamma_j(t_j) \to \gamma(t)$，因为收敛是一致的。所以$x = \gamma(t)$。由@prop:haus-lipschitz得$\mathcal{H}^1(E) \le 2\ell \, \mathcal{H}^1([0, 1]) = 2\ell$。
:::

::: solution exr:rcfb-normal-cone
1. 设
$$ E = [0, 1] \times \{0\} \; \cup \; \bigcup_{k \ge 1} \Big\{ \Big( \frac{i}{k 2^k}, 2^{-k} \Big) : i = 0, 1, \dots, k 2^k \Big\} . $$
线段外的点只有可数多个，所以$E$是$1$-可求长的，且$\mathcal{H}^1(E) = 1$。它是有界的。它是闭集：在$E$中，线段外不同的点序列在每个高度上只有有限个点，因此其高度趋于$0$，极限点都在线段上。在$x = (t, 0)$处（其中$0 < t < 1$）的近似切线是$x$轴$T$，因为添加的点构成零测集。

对于每一个$k$，都存在一个$i$，满足$|\frac{i}{k 2^k} - t| \le \frac{1}{k 2^k}$。对于这个点$y$，我们有$|P_T(y - x)| \le \frac1k 2^{-k} = \frac1k |P_{T^\perp}(y - x)|$，且$|y - x| \le 2 \cdot 2^{-k}$。当$k$很大时，我们有$\frac1k \le \varepsilon$和$|y - x| < r$。

2. 设$E$是一个具有$0 < \mathcal{H}^1(E) < \infty$的连续统。在几乎每一个$x \in E$处，直线$T = T_xE$存在，且命题@thm:rcfb-golab证明中的第2步表明@eq:rcfb-strip对每个$\varepsilon \in (0, \frac14)$及所有$r < r_0(\varepsilon)$成立。设$y \in E$带有$0 < |y - x| < 2r_0$，取$r = \frac12 |y - x|$。则$|P_{T^\perp}(y - x)| \le \varepsilon r = \frac\varepsilon2 |y - x| < \frac18 |y - x|$。因此$|P_T(y - x)| > |P_{T^\perp}(y - x)|$，该性质在$x$处对$\varepsilon = 1$和$r = 2r_0$失效。
:::

::: solution exr:rcfb-density-set
由@thm:rcfb-tangent可知，在几乎每个$x \in E$处，$\mathcal{H}^1 \llcorner E$的密度为$1$。因此$D(E)$是零测集。

设当$t \in [0, 1]$时$g(t) = d(t, C)$，设$S = [0, 1] \times \{0\}$，并设$G$为$g$的图像。函数$g$的利普希茨常数为$1$，且$0$恰好在$C$上成立。集合$E = S \cup G$是紧集，是$1$-可求长的，且$\mathcal{H}^1(E) \le 1 + \sqrt2$。我们有$G \cap S = C \times \{0\}$，它是零测集。

设$c \in C$，其中$0 < c < 1$且$x = (c, 0)$。设$r$足够小，使得$(c - r, c + r) \subset [0, 1]$成立。对$|t - c| \le \frac{r}{\sqrt2}$，有$0 \le g(t) \le |t - c| \le \frac{r}{\sqrt2}$。因此点$(t, g(t))$在$\overline{B}(x, r)$中。投影到$x$轴不会增加长度，所以$G$的这一部分长度至少为$\sqrt2 \, r$。合起来
$$ \frac{\mathcal{H}^1(E \cap \overline{B}(x, r))}{2r} \ge \frac{2r + \sqrt2 \, r}{2r} = 1 + \frac{1}{\sqrt2} . $$
因此，在$x$处（如果存在的话），密度不是$1$。集合$C$不可数，因为$\{0, 3\}$中不同的数字序列给出不同的数。因此$D(E)$不可数。
:::

::: solution exr:rcfb-lean
```lean
import Mathlib.Topology.MetricSpace.HausdorffDimension

open MeasureTheory MeasureTheory.Measure
open scoped NNReal ENNReal

variable {X Y : Type*} [MetricSpace X] [MetricSpace Y] [MeasurableSpace X] [BorelSpace X]
  [MeasurableSpace Y] [BorelSpace Y]

theorem image_null {K d : ℝ≥0} {f : X → Y} (hf : LipschitzWith K f) (s : Set X)
    (hd : dimH s < d) : μH[(d : ℝ)] (f '' s) = 0 := by
  have h0 : μH[(d : ℝ)] s = 0 := hausdorffMeasure_of_dimH_lt hd
  have h := hf.hausdorffMeasure_image_le d.coe_nonneg s
  rw [h0, mul_zero] at h
  exact le_antisymm h zero_le

theorem dim_image_le {K : ℝ≥0} {f : X → Y} (hf : LipschitzWith K f) (s : Set X) :
    dimH (f '' s) ≤ dimH s := by
  by_contra! h
  obtain ⟨d, h1, h2⟩ := ENNReal.lt_iff_exists_nnreal_btwn.mp h
  have h3 : μH[(d : ℝ)] (f '' s) = ⊤ := hausdorffMeasure_of_lt_dimH h2
  rw [image_null hf s h1] at h3
  exact ENNReal.zero_ne_top h3
```

在第一个定理中，`h0`表示`s`在维数`d`下的测度为`0`。库中的定理`hausdorffMeasure_image_le`就是@prop:haus-lipschitz：像的测度至多是`s`的测度的`K ^ d`倍。在第二个定理中，我们假设像的维数更大。那么存在一个数`d`，严格介于两个维数之间。像在维数`d`下的测度为无穷大，因为`d`小于它的维数，而由第一个定理，其测度为`0`。

库中测度的定义与 N6 相同，但不带因子$\omega_s 2^{-s}$。不论测度为$0$还是无穷大，这个因子都不改变。
:::

::: solution exr:rcfb-inner
对从$x$到$y$的利普希茨映射$\gamma \colon [0, 1] \to E$，如果其常数为$d_E(x, y)$，就称它为*最短*的。由@lem:rcfb-arcs可知，对$x \ne y$存在这样的映射。

1. 数$d_E(x, y)$是有限的，并且$|x - y| = |\gamma(1) - \gamma(0)| \le d_E(x, y)$。因此$d_E(x, y) = 0$只对$x = y$成立。反向曲线$t \mapsto \gamma(1 - t)$表明$d_E(y, x) = d_E(x, y)$。对于三角不等式，取三个不同的点，设$\gamma$是从$x$到$y$的最短曲线，$\sigma$是从$y$到$z$的最短曲线。设$a = d_E(x, y)$，$b = d_E(y, z)$。先用时间$\frac{a}{a + b}$走完$\gamma$，再用时间$\frac{b}{a + b}$走完$\sigma$。两段的常数都是$a + b$。因此$d_E(x, z) \le a + b$。如果其中两点相同，不等式由前面的结论直接得到。

2. 由第1部分可知，$d_E(x_j, x) \to 0$可推出$|x_j - x| \to 0$。反过来，假设$x_j \to x$，但某个子列满足$d_E(x_j, x) \ge \delta > 0$。由@thm:rcfb-continua可知，存在从$[0, 1]$到$E$的满射$\gamma$，其常数为$2L$。令$x_j = \gamma(t_j)$。对另一个子列有$t_j \to t$，并且$\gamma(t) = \lim_j x_j = x$。$\gamma$中介于$t_j$与$t$之间的部分，拉伸到$[0, 1]$后，以常数$2L |t_j - t|$把$x_j$与$x$连接起来。因此$d_E(x_j, x) \le 2L |t_j - t| \to 0$，矛盾。

3. 设$\gamma$是从$x$到$y$的最短曲线，其常数为$\ell = d_E(x, y)$，并令$0 \le s < t \le 1$。$\gamma$在$[s, t]$上的部分拉伸到$[0, 1]$后，常数为$\ell(t - s)$。因此$d_E(\gamma(s), \gamma(t)) \le \ell (t - s)$，在$[0, s]$和$[t, 1]$上同样成立。由三角不等式
$$ \ell \le d_E(x, \gamma(s)) + d_E(\gamma(s), \gamma(t)) + d_E(\gamma(t), y) \le \ell s + \ell (t - s) + \ell (1 - t) = \ell . $$
所以三个不等式都变成等式。
:::
