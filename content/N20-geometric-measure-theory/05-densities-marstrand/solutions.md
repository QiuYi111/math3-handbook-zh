---
title: 答案与解法
---

## 自我检测

::: answer chk:mdns-opening
1. $q(0, 1) = 2^{-s} = 0.6458$，以及$q(0, \frac23) = \frac12 (\frac34)^s = 4^{-s} = 0.4170$。
2. $C$在$[0, \frac13]$中的部分是$\frac13 C$，它承担了一半的质量。分母也减半，因为$3^{-s} = \frac12$。
3. 当$r > 1$时，球包含$C$的全部，所以$q(0, r) = (2r)^{-s}$。密度是$r \to 0$时的极限，只有小半径起作用。
:::

::: answer chk:mdns-density
1. 它是$1$。角点附近的小球包含两段长度为$r$的线段，所以商是$\frac{2r}{2r}$。
2. 选择下标$i_1, i_2, \dots$，使得$x \in F_k$。那么$F_k$位于以$x$为中心的球内。
3. 不对。由@cor:hcov-density-bounds，几乎每个点的上密度至多为$1$，下密度也不超过它。
:::

::: answer chk:mdns-tangent-measures
1. $\operatorname{Tan}(\mu, x) = \{ c \, \delta_0 : c > 0 \}$，其中$\delta_0$是位于$0$处的点质量。在$x$处的所有爆破都是$\delta_0$的相同倍数。
2. 极限$\nu$可以是$0$。这时它不是切测度，而选择$c_j = r_j^{-s}$对这个序列并不合适。
3. 点$a_j$具有自身的不良度量，这些度量依赖于$j$。在小集合$\mathcal{D}_l$中，所有这些度量都接近$\nu_{y,1}$。这为所有大的$j$产生一个矛盾。
:::

::: answer chk:mdns-marstrand
1. 在归纳法开始时，$\mathbb{R}^0$中所有球的质量相同，且这种情况仅适用于$c r^s$的$s = 0$。两个引理都具有相同的假设。
2. 第一个构造在支撑集外的球所接触到的点$y$处，在超平面的一侧给出均匀测度。第二个把支撑集移入超平面。
3. 左侧的情形。当$|y|$很小时，$|y|$的倍数大于$|y|^2$的倍数。因此这种情况被排除。
:::

::: answer chk:mdns-uniform
1. 它是$\frac{4\pi}{3} r^3$，只要球没有到达另一层。
2. 当$r \ge \sqrt2$时。下层上一点到该点的距离平方为$2(\varrho - 1)^2 + 2 \varrho v + 4 \varrho = 2 \varrho^2 + 2 + 2 \varrho v \ge 2$，且仅在顶点处取等号。
3. 带有$m = 1$的四角集。由@prop:mdns-self-similar可知，它的测度具有正的下密度，且上密度有限；由@thm:rcfb-four-corner可知，它是纯不可求长的。
:::

::: answer chk:mdns-frostman
1. 当$0 < s \le \frac{\log 2}{\log 3}$时。等号成立的情形见@exr:mdns-cantor-energy；更小的指数给出$r \le 1$的更弱上界。由@thm:mdns-frostman可知，$s$不可能更大。
2. 一个与$A$保持正距离的有界开集，对所有大的$k$都有测度$0$，因此对极限也成立。闭集$A$的补集是这样一些集合的可数并。
3. 取$x = L u$，我们得到$I_{1/2} = L^2 L^{-1/2} \cdot \frac83 = \frac83 L^{3/2}$。
:::

::: answer chk:mdns-projections
1. 在陈述$c_t < \infty$中，函数$|\cos \theta|^{-t}$在$\frac{\pi}{2}$附近仅当$t < 1$时可积。
2. 只有与线段垂直的方向$\theta$是例外方向，它的投影是一个点。例外方向的集合维数为$0$。该命题对每个$u > 0$给出上界$u$，由此推出$0$，因为该集合对所有$u \in (0, 1]$都相同。
3. 不对，它指出长度是正数。一个具有正长度的紧集不一定包含一个区间。
:::

::: answer chk:mdns-furstenberg
1. 若$\dim_H A \le 1$，则当$u = \dim_H A$时两者都等于$u$。当$u > 0$更小时，精确上界更小，因为$2u - \dim_H A < u$。若$\dim_H A > 1$，则不存在使它 们相等的$u > 0$。
2. 项是$1.5$、$1.25$和$1.5$。中间那个是最小的。
3. 平面包含所有直线，并且这个族的维数是$2$。因此$\mathbb{R}^2$对所有$s \le 1$和$t \le 2$都满足条件。一条直线$E$与另一条直线至多交于一点。只有单元素族$E$的$\dim_H(E \cap \ell) > 0$成立，而这个族的维数是$0$。因此$E$对任何$t > 0$都不满足条件。
:::

::: answer chk:mdns-computing
1. 余数依次是$\frac{5}{36}, \frac{5}{12}, \frac14, \frac34$，然后又回到$\frac14$。所以共有$4$个不同的余数。
2. 余数是 $\frac{1}{10}, \frac{3}{10}, \frac{9}{10}, \frac{7}{10}, \frac{1}{10}$，各位数字为 $0, 0, 2, 2$。所以 $F(\frac{1}{10}) = \frac18 + \frac{1}{16} + \frac{1}{16} F(\frac{1}{10})$，且 $F(\frac{1}{10}) = \frac15$。
3. 这些配对给出$\infty$，因为每个端点都有正质量。测度$\nu$没有点质量，所以配对$x = y$是$\nu \times \nu$的一个零测集。
:::

## 练习题

::: solution exr:mdns-three-radii
质量分别为$F(\frac19) = \frac14$、$F(\frac29) = \frac14$和$F(\frac13) = \frac12$。由$9^s = 4$和$3^s = 2$可得
$$ q(0, \tfrac19) = \tfrac14 \big( \tfrac92 \big)^s = 2^{-s} = 0.6458 , \quad q(0, \tfrac29) = \tfrac14 \big( \tfrac94 \big)^s = 4^{-s} = 0.4170 , \quad q(0, \tfrac13) = \tfrac12 \big( \tfrac32 \big)^s = 2^{-s} = 0.6458 . $$
这两个是@eq:mdns-extremes的两个极值。
:::

::: solution exr:mdns-three-segments
在公共端点处，一个小球包含三条长度为$r$的线段，因此密度为$\frac{3r}{2r} = \frac32$。在另外三个端点处，密度为$\frac12$。在$E$的其他所有点处，一个小球包含一条长度为$2r$的线段，密度为$1$。这四个例外点构成$\mathcal{H}^1$的零测集。所以$E$是正则的。
:::

::: solution exr:mdns-point-mass
设$\mu = m \, \delta_a$，其中$m > 0$。乘积测度$\mu \times \mu$是在点对$(a, a)$处的质量$m^2$，且在这里$|x - y|^{-s} = \infty$。因此对每个$s > 0$都有$I_s(\mu) = \infty$。对于$\mu = m \, \delta_a + \rho$，能量至少包含点对$(a, a)$对应的部分，因此它也是$\infty$。有限能量排除了点质量。
:::

::: solution exr:mdns-segment-projection
$A$中的点是$x_0 + t (\cos \alpha, \sin \alpha)$，其中$0 \le t \le 1$。因此$p_\theta(x) = p_\theta(x_0) + t \cos(\theta - \alpha)$，而$p_\theta(A)$是一个长度为$|\cos(\theta - \alpha)|$的区间。当$\cos(\theta - \alpha) \ne 0$时，维数为$1$。对于唯一与$A$垂直的方向$\theta \in [0, \pi)$，投影是一个点，长度为$0$，维数为$0$。
:::

::: solution exr:mdns-square-corner
*面积*。测度$r^{-2} \mu_{0,r}$是$[0, \frac1r]^2$上的勒贝格测度。当$r \to 0$时，它收敛到象限$W = [0, \infty)^2$上的勒贝格测度。由@prop:mdns-tangent-exists可知$\operatorname{Tan}(\mu, 0) = \{ c \, \mathcal{L}^2 \llcorner W : c > 0 \}$，其中$\mathcal{L}^2$是勒贝格测度。它不是均匀的：以$0$为中心的球的质量为$\frac{\pi}{4} r^2$，而以$W$的内点为球心的小球的质量为$\pi r^2$。

*长度*。靠近$0$的边界由坐标轴上的两条线段组成。如同@ex:mdns-corner所述，$\operatorname{Tan}(\mu, 0) = \{ c \, \mathcal{H}^1 \llcorner V : c > 0 \}$，其中$V$是两条射线$[0, \infty) \times \{ 0 \}$和$\{ 0 \} \times [0, \infty)$的并集。它不均匀。以$0$为球心、半径为$\sqrt2$的球所截长度是$2\sqrt2 = 2.83$。以$(1, 0)$为球心、半径相同的球所截长度是$(\sqrt2 + 1) + 1 = 3.41$。
:::

::: solution exr:mdns-line-uniform
设$\nu$是$\mathbb{R}$上$1$-均匀的测度，常数为$c$。假设$\operatorname{supp} \nu \ne \mathbb{R}$。那么@thm:mdns-marstrand的证明中的第二种情形会在一个点上给出$1$-均匀测度，但这样的测度不存在。所以$\operatorname{supp} \nu = \mathbb{R}$，并且每个满足$a < b$的区间$[a, b]$都是围绕支撑中某点的球。因此$\nu([a, b]) = \frac c2 (b - a)$，并且$\nu$是$\frac c2$倍勒贝格测度。

对于$\mathbb{Z}$的计数测度，围绕整数$k$的闭球$\overline{B}(k, r)$的测度为$2 \lfloor r \rfloor + 1$。它与$k$无关，因此这个测度是均匀分布的。当$r < 1$时，测度为$1$。这不等于$c r^s$，且$s > 0$。
:::

::: solution exr:mdns-uniform-support
设$c$是$\nu$和$t = c/\omega_s$的常数。对于$x \in S$，商$\nu(\overline{B}(x, r))/(\omega_s r^s)$对所有$r$都等于$t$，因此$\Theta^s(\nu, x) = t$。集合$A = S \cap \overline{B}(x, r)$是紧集，测度为$c r^s \in (0, \infty)$。由@thm:hcov-density-comparison
$$ t \, \mathcal{H}^s(A) \le \nu(A) \le 2^s t \, \mathcal{H}^s(A) . $$
因此$0 < \mathcal{H}^s(A) < \infty$，并且$\dim_H A = s$。集合$S$是集合$S \cap \overline{B}(x, k)$（其中$k \ge 1$）的并集。由@prop:haus-countable-stability得$\dim_H S = s$。
:::

::: solution exr:mdns-lower-upper
由@sec:mdns-opening可知，下密度为$\liminf_{r \to 0} q(x, r)$。设$L \ge 1$。我们要证明，对几乎所有$x \in C$，都有无穷多个位置$m$，这些位置之后跟着$L$个数字$0$。对$i = 1, \dots, J$取互不相交的块，位置为$M + (i - 1)L + 1, \dots, M + iL$。在这些块都不为零的步$M + JL$区间，其测度之和为$(1 - 2^{-L})^J$。当$J \to \infty$时，它趋于$0$。因此，对每个$M$，几乎所有$x$在位置$M$之后都有这样一个块。所有$M$和$L$对应的零测集之并是零测集。

设$x$在位置$m + 1, \dots, m + L$处的数字为$0$。设$a$是包含$x$的步$m$区间的左端点。则$0 \le x - a \le 3^{-m-L}$。置
$$ r = \tfrac23 \cdot 3^{-m} - 3^{-m-L} . $$
右边有$x + r \le a + \frac23 \cdot 3^{-m}$。因此，球与区间右半至多交于一点。在$a$左边有一个长度至少为$3^{-m} > r$的空隙。因此，球的质量至多为$\frac12 \cdot 2^{-m}$。由$(3^{-m})^s = 2^{-m}$可得
$$ q(x, r) \le \frac{2^{-m}/2}{(2r)^s} = \frac12 \Big( \frac43 - 2 \cdot 3^{-L} \Big)^{-s} . $$
这对无穷多个$m$成立，因此给出了下密度的上界。设$L \to \infty$。该上界趋于$\frac12 (\frac34)^s = 4^{-s}$。

由@exr:hcov-cantor-densities可知，上密度在几乎每一个点处为$(\frac34)^s = 2 \cdot 4^{-s}$。因此，两者至少相差因子$2$。
:::

::: solution exr:mdns-sum-uniform
1. 设$S$为公共支撑，设$c_1$、$c_2$为常数。和的支撑是$S$，对于$x \in S$，球$\overline{B}(x, r)$具有质量$(c_1 + c_2) r^s$。
2. 对于$r < 1$，围绕一条直线上一点的球的质量为$2r$。对于$r \ge 1$，质量为$2r + 2 \sqrt{r^2 - 1}$。它与点的位置无关，所以和是均匀分布的。它不是$1$-均匀的，因为除以$r$后的商不是常数。
3. 围绕交点的小球质量为$4r$。对于小的$r$，围绕另一点的小球质量为$2r$。所以这个和不是均匀分布的，也不是$1$-均匀的。
:::

::: solution exr:mdns-energy-levels
对所有$x, y$都有$|x - y|^{-s} = s \int_{|x - y|}^\infty r^{-s-1} \, dr$，同样对$x = y$，两边都是$\infty$。由@thm:fub-tonelli可知，可以交换对$r$和$y$的积分：
$$ \int \frac{d\mu(y)}{|x - y|^s} = s \int_0^\infty \mu \{ y : |x - y| \le r \} \, \frac{dr}{r^{s+1}} . $$
对$x$积分。这就是公式。

设$I_s(\mu) < \infty$。那么对$\mu$-几乎每个$x$，内层积分是有限的。对于这样的$x$，当$r \to 0$时，$[r, 2r]$上的积分趋于$0$。小球的质量随半径增大，所以
$$ s \int_r^{2r} \frac{\mu(\overline{B}(x, \varrho))}{\varrho^{s+1}} \, d\varrho \ge \mu(\overline{B}(x, r)) \, \big( r^{-s} - (2r)^{-s} \big) = (1 - 2^{-s}) \, \frac{\mu(\overline{B}(x, r))}{r^s} . $$
因此 $r^{-s} \mu(\overline{B}(x, r)) \to 0$。
:::

::: solution exr:mdns-product-energy
对于$z = (x, y) \in \mathbb{R}^n \times \mathbb{R}^k$我们有$|z| \ge |x|$和$|z| \ge |y|$。所以$|z|^{-(s+t)} = |z|^{-s} |z|^{-t} \le |x|^{-s} |y|^{-t}$，其中分母中的零给出$\infty$。由@thm:fub-tonelli
$$ I_{s+t}(\mu \times \nu) \le \int \int \int \int \frac{d\mu(x) \, d\mu(x') \, d\nu(y) \, d\nu(y')}{|x - x'|^s \, |y - y'|^t} = I_s(\mu) \, I_t(\nu) . $$

设$A$和$B$为非空紧集。若两个维度均为正，则设$0 < s < \dim_H A$和$0 < t < \dim_H B$。由@cor:mdns-energy-dimension可知，存在有限测度$\mu \ne 0$定义在$A$上，有限测度$\nu \ne 0$定义在$B$上，其能量$I_s(\mu)$和$I_t(\nu)$均为有限。测度$\mu \times \nu$定义在紧集$A \times B$上，其$s + t$阶能量有限。因此$\dim_H(A \times B) \ge s + t$。现在令$s$和$t$趋于维度。若其中一个维度为$0$，例如$\dim_H B = 0$，则$A$在$A \times B$中的等距拷贝$A \times \{ b \}$给出该不等式。
:::

::: solution exr:mdns-infinite-measure
由@exr:mdns-energy-levels可知，存在一个博雷尔集$A' \subset A$，满足$\mu(A') = \mu(A) > 0$，且对所有$x \in A'$有$\Theta^{*s}(\mu, x) = 0$。对每一个$t > 0$，@thm:hcov-density-comparison的第二部分给出$\mu(A') \le 2^s t \, \mathcal{H}^s(A')$。因此，$\mathcal{H}^s(A') \ge \frac{\mu(A')}{2^s t}$对每个$t > 0$成立。令$t \to 0$，则$\mathcal{H}^s(A) \ge \mathcal{H}^s(A') = \infty$。
:::

::: solution exr:mdns-four-corner
1. 对于$r < 3$，球$\overline{B}(0, \frac r4)$的半径小于$\frac34$。因此，它只与第一级的正方形在$0$处相交。在那里，$F$等于$\frac14 F$，即质量的四分之一。故$\lambda(\overline{B}(0, \frac r4)) = \frac14 \lambda(\overline{B}(0, r))$，而除以$2 \cdot \frac r4$所得的商为$Q(r)$。

2. 正方形$[0, \frac14]^2$位于半径为$\frac34$的球内。其他正方形与该球至多相交于点$(\frac34, 0)$和$(0, \frac34)$，而这些点没有质量。因此$Q(\frac34) = \frac14/\frac32 = \frac16$。数$\frac{\sqrt{17}}{4} = 1.0308$是$0$到$(1, \frac14)$是正方形$[\frac34, 1] \times [0, \frac14]$上离$0$最远的点。因此，这个球包含三个正方形，并且$Q(\frac{\sqrt{17}}{4}) \ge \frac34 / \frac{\sqrt{17}}{2} = \frac{3}{2\sqrt{17}} = 0.3638$.

   由第1部分可知，半径除以$4^k$时，两个值重复出现。测度$\mathcal{H}^1 \llcorner F$等于$\mathcal{H}^1(F) \, \lambda$乘以$0 < \mathcal{H}^1(F) < \infty$。所以它在$0$处的下密度至多为$\frac16 \mathcal{H}^1(F)$，上密度至少为$0.3638 \, \mathcal{H}^1(F)$。不存在密度。

3. 函数`Corner`在`examples/N20/densities`中从单位正方形开始。如果一个正方形落在圆内，就加上它的质量。如果圆截断正方形，就继续考察四个较小的正方形。在最后一层，被截断的正方形给出上下界之间的差。一个周期内的半径网格给出最小值$0.167$和最大值$0.364$。它们就是第2部分中的两个值。
:::

::: solution exr:mdns-cantor-energy
对于$r \ge 1$，质量至多为$1 \le 4 r^s$。设$3^{-k-1} \le r < 3^{-k}$满足$k \ge 0$。步长为$k$的区间长度为$3^{-k}$，它们之间的间隙至少也这么长。一个区间若与其中三个相交，其长度至少为$3 \cdot 3^{-k}$。而球的长度为$2r < 2 \cdot 3^{-k}$，所以它至多与其中两个相交。因此
$$ \nu(\overline{B}(x, r)) \le 2 \cdot 2^{-k} = 4 \cdot (3^{-k-1})^s \le 4 r^s . $$

对于$0 < t < s$，将@lem:mdns-energy的第一部分取$M = 1$和$b = 4$可得$I_t(\nu) \le 1 + \frac{4t}{s - t} < \infty$。若$I_s(\nu)$有限，则由@exr:mdns-infinite-measure得$\mathcal{H}^s(C) = \infty$。但$\mathcal{H}^s(C)$是有限的。
:::

::: solution exr:mdns-plane-lines
1. 对于$y \in S$，以$y$为心的球的质量只取决于半径。由分层公式，对一切$y \in S$有$\int e^{-t|z - y|^2} d\nu(z) = \int_0^\infty 2tr \, e^{-tr^2} c r \, dr = I(t)$，且$0 < I(t) < \infty$。取$|z - y|^2 = |z|^2 - 2 z \cdot y + |y|^2$时，这就是该公式。

   设$P_t$为概率测度$e^{-t|z|^2} \nu/I(t)$，$E$为其均值。$\overline{B}(0, r)$的质量为$cr$。因此，对只依赖于$|z|$的函数，可用$c \, dr$进行积分；代换$u = \sqrt{t} \, r$表明，$\sqrt{t} \, |z|$的分布与$t$无关。它在$[0, \infty)$上有密度$\frac{2}{\sqrt{\pi}} e^{-u^2}$，且$E|z|^2 = \frac{1}{2t}$。现在对$h = 2t z \cdot y$使用$|e^h - 1 - h - \frac{h^2}{2}| \le |h|^3 e^{|h|}$。对固定的$y$和$t \le 1$，误差的均值至多为
$$ 8 t^{3/2} |y|^3 \, E \big[ (\sqrt{t} |z|)^3 e^{2 \sqrt{t} |z| |y|} \big] = O(t^{3/2}) . $$
设$b_t = E z$，设$M_t$为元素为$2t \, E(z_i z_j)$的矩阵。该矩阵是对称的，满足$M_t \ge 0$，且迹为$2t \, E|z|^2 = 1$。该公式变为
$$ 1 + 2t \, b_t \cdot y + t \, y \cdot M_t y + O(t^{3/2}) = e^{t|y|^2} = 1 + t|y|^2 + O(t^2) , $$
于是对每个$y \in S$有$2 b_t \cdot y + y \cdot M_t y \to |y|^2$。矩阵$M_t$是一致有界的。所以对每个$y \in S$，$b_t \cdot y$有界。集合$S$含有两个线性无关的向量，因为它含有$0$，且不落在任何一条直线上。所以$b_t$有界。序列$t_j \to 0$给出极限$b$和$M$，它们满足该方程。

2. 在使$M$为对角矩阵的坐标系中，其对角元为$1 - \kappa$和$\kappa$，方程为$\kappa y_1^2 + (1 - \kappa) y_2^2 = 2 b \cdot y$。若$0 < \kappa < 1$，则$S$有界。这是不可能的，因为$\nu(\overline{B}(0, r)) = cr$无界。否则，交换坐标后设$\kappa = 1$。则$y_1^2 = 2 b_1 y_1 + 2 b_2 y_2$。若$b_2 \ne 0$，这是抛物线。若$b_2 = 0$，它表示$y_1 \in \{ 0, 2b_1 \}$，且$S$位于一条或两条平行直线上。其中一条直线在此被排除。

3. 设$\Gamma$为抛物线或两条直线。对所有$y \in S$，密度$\Theta^1(\nu, y)$等于$\frac c2$。由@thm:hcov-density-comparison知，$\nu$在$S$的长度为$0$的子集上为零。由@thm:rcfb-tangent知，$\mathcal{H}^1 \llcorner S$在$S$的几乎每一点处有密度$1$。所以$\nu$关于$\mathcal{H}^1 \llcorner S$的导数几乎处处为$\frac c2$，而@thm:hcov-differentiation给出$\nu = \frac c2 \mathcal{H}^1 \llcorner S$。因此，对所有$y \in S$和$r > 0$有$\mathcal{H}^1(S \cap \overline{B}(y, r)) = 2r$。

   设$\Gamma$的一个分支既含有$S$的点，又含有其他点。则存在开弧$\Gamma \setminus S$的一个端点$y \in S$。当$r$很小时，以$y$为心的球内有从$y$出发的两条$\Gamma$弧，每条长度至多为$\frac32 r$，其中一条除$y$外不含$S$的点。于是$2r \le \frac32 r$，矛盾。因此，$S$是$\Gamma$的若干分支之并；又由于它不落在任何直线上，所以$S = \Gamma$。若$\Gamma$是两条相距$d$的直线，则以$S$上一点为心、半径为$r > d$的球有长度$2r + 2\sqrt{r^2 - d^2} > 2r$。若$\Gamma$是抛物线，则从$y$出发的两条分支都离开该球。每条分支在球内的长度至少为$r$，又因弯曲而大于$r$。两者都与长度$2r$矛盾。

   所以$S$位于一条直线上。平面上以这条直线上的点为心的小球从直线上截出区间，而$\nu$是直线上的一个$1$-均匀测度。由@exr:mdns-line-uniform可知，$S$就是整条直线，且$\nu = \frac c2 \mathcal{H}^1 \llcorner S$。
:::

::: solution exr:mdns-frostman-line
设$h = \mathcal{H}^s_\infty(A)$。函数$\varphi$递增，在$A$左侧为$0$，在$A$右侧为$h$。对$a < b$，容量的次可加性给出
$$ 0 \le \varphi(b) - \varphi(a) \le \mathcal{H}^s_\infty(A \cap (a, b]) \le \frac{\omega_s}{2^s} (b - a)^s . $$
所以$\varphi$连续。由@thm:omeas-stieltjes可知存在一个博雷尔测度$\mu$，满足$\mu((a, b]) = \varphi(b) - \varphi(a)$。它没有点质量，且总质量为$h$。

$A$的补集是可数个开区间$(a, b)$的并。对$a < a' < b' < b$，集合$A \cap (a', b']$为空，所以$\mu((a', b']) = 0$。因此$\mu(\mathbb{R} \setminus A) = 0$。对于一个球
$$ \mu(\overline{B}(x, r)) = \varphi(x + r) - \varphi(x - r) \le \frac{\omega_s}{2^s} (2r)^s = \omega_s r^s . $$

测度$\mu/\omega_s$满足@eq:mdns-frostman，其质量为$h/\omega_s$。@thm:mdns-frostman的界对$n = 1$为$h/(2^{1+s} \omega_s)$。所以直线的阶给出的常数优于因子$2^{1+s}$，且不需要测度的极限。
:::

::: solution exr:mdns-lean
```lean
import Mathlib.Topology.MetricSpace.HausdorffDimension

open MeasureTheory MeasureTheory.Measure
open scoped NNReal ENNReal

variable {X : Type*} [MetricSpace X] [MeasurableSpace X] [BorelSpace X]

theorem mass_le {μ : Measure X} {d : ℝ} {b ε : ℝ≥0∞} (hb0 : b ≠ 0) (hb : b ≠ ⊤)
    (hε : 0 < ε) (h : ∀ U : Set X, Metric.ediam U ≤ ε → μ U ≤ b * Metric.ediam U ^ d)
    (E : Set X) : μ E ≤ b * μH[d] E := by
  have h1 : b⁻¹ • μ ≤ μH[d] := by
    refine le_hausdorffMeasure d _ ε hε fun U hU => ?_
    calc b⁻¹ * μ U ≤ b⁻¹ * (b * Metric.ediam U ^ d) := by gcongr; exact h U hU
      _ = Metric.ediam U ^ d := by
        rw [← mul_assoc, ENNReal.inv_mul_cancel hb0 hb, one_mul]
  have h2 : b⁻¹ * μ E ≤ μH[d] E := h1 E
  calc μ E = b * (b⁻¹ * μ E) := by
        rw [← mul_assoc, ENNReal.mul_inv_cancel hb0 hb, one_mul]
    _ ≤ b * μH[d] E := by gcongr

theorem le_dim {μ : Measure X} {d : ℝ≥0} {b ε : ℝ≥0∞} (hb0 : b ≠ 0) (hb : b ≠ ⊤)
    (hε : 0 < ε)
    (h : ∀ U : Set X, Metric.ediam U ≤ ε → μ U ≤ b * Metric.ediam U ^ (d : ℝ))
    {E : Set X} (hE : μ E ≠ 0) : (d : ℝ≥0∞) ≤ dimH E := by
  refine le_dimH_of_hausdorffMeasure_ne_zero fun h0 => hE ?_
  have h1 := mass_le hb0 hb hε h E
  rw [h0, mul_zero] at h1
  exact le_antisymm h1 zero_le
```

第一个定理是@thm:haus-mass-distribution。库中常数`1`的定理是`le_hausdorffMeasure`：若对所有小直径的集合`μ U ≤ ediam U ^ d`，则`μ ≤ μH[d]`。我们把它用于测度`b⁻¹ • μ`，最后再乘以`b`。这里`b ≠ 0`和`b ≠ ⊤`给出在`ℝ≥0∞`中`b * b⁻¹ = 1`。在第二个定理中，`μH[d] E = 0`会推出`μ E = 0`。所以`E`的豪斯多夫测度不为`0`，而`d`至多为维数。

库中的测度是N6中的那个，不含因子$\omega_s 2^{-s}$。所以这里的常数是`b`，而本卷中为$b \, 2^s/\omega_s$。
:::

::: solution exr:mdns-lines-in-space
1. 设$z \ne 0$，设$\beta$为$z$与$e$之间的夹角。在以$z$为轴的球面坐标中，面积测度为$\sin \beta \, d\beta \, d\varphi$。取$u = \cos \beta$
$$ \int_{S^2} \frac{d\sigma(e)}{|z \cdot e|^t} = \frac{2\pi}{|z|^t} \int_{-1}^1 \frac{du}{|u|^t} = \frac{4\pi}{1 - t} \cdot \frac{1}{|z|^t} . $$

2. 映射$p_e$的利普希茨常数为$1$，且映入$\mathbb{R}$，所以$\dim_H p_e(A) \le \min(\dim_H A, 1)$。设$0 < t < \min(\dim_H A, 1)$，并在$A$上取有限测度$\mu \ne 0$，满足$I_t(\mu) < \infty$（@cor:mdns-energy-dimension）。设$\mu_e$为它在$p_e$下的像。由@thm:fub-tonelli和第1部分
$$ \int_{S^2} I_t(\mu_e) \, d\sigma(e) = \frac{4\pi}{1 - t} \, I_t(\mu) < \infty . $$
所以对几乎每个$e$有$I_t(\mu_e) < \infty$和$\dim_H p_e(A) \ge t$。取一个递增到$\min(\dim_H A, 1)$的$t$序列。

3. 取$A$上的$\mu \ne 0$，满足$I_1(\mu) < \infty$。第1部分的计算表明$\sigma \{ e : |z \cdot e| \le r \} \le 4\pi r/|z|$。如同@thm:mdns-projections证明的第二部分一样，法图引理给出
$$ \int_{S^2} \int \liminf_{j \to \infty} \frac{\mu_e(\overline{B}(u, 1/j))}{2/j} \, d\mu_e(u) \, d\sigma(e) \le 2\pi \, I_1(\mu) < \infty . $$
对几乎每个$e$，$\mu_e$的下导数在$\mu_e$-几乎处处有限。由@lem:hcov-derivative-bounds可知，$\mu_e$在零测集上为零。由于$\mu_e(p_e(A)) > 0$，集合$p_e(A)$有正长度。

4. 设$A$是一条长度为$1$、方向为$v \in S^2$的线段。它的维数是$1$。其投影$p_e(A)$是一个长度为$|v \cdot e|$的区间。它恰好是一个点，当且仅当$e$垂直于$v$。这些$e$构成一个大圆，其维数是$1$。
:::
