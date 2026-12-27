---
title: 答案与解法
---

## 自我检测

::: answer chk:lipf-opening
1. 零映射，因为斜率在方向$0$和$(1, 0)$及$(0, 1)$上为零。点$(1, 1)$表明它不是导数：$g(t, t) = \frac t2$。
2. 在$[-1, 1]$上不行：对$0$和$h > 0$，商是$h^{-1/2}$。在$[1, \infty)$上它恒为常数$\frac12$，即其导数的最大值。
3. 所有符号都是$-1$，所以$f'(x) = -\sum_j 2^{-j} = -1$。
:::

::: answer chk:lipf-extension
1. 对于$A = \varnothing$，@eq:lipf-mcshane中的下确界是$+\infty$。证明取一点$a_0 \in A$来说明下确界是一个实数。
2. 对于$x \in [0, 1]$，其中$F^+(x) = F^-(x) = x$。对于$x > 1$，我们有$F^+(x) = \min(x, x) = x$和$F^-(x) = \max(-x, 2 - x) = 2 - x < x$。对于$x < 0$，我们有$F^+(x) = |x|$和$F^-(x) = x$。
3. 就是公共中心$y_i$本身，因为所有半径都至少为$0$。
:::

::: answer chk:lipf-rademacher
1. 仅在$0$处。当$F = \{0\}$时，它就是函数$d$。每个$x \ne 0$都有唯一的最近点$0$，而在$0$处各方向的斜率都是$1$。
2. 莫雷不等式。$r$的幂仍适用于$p = n$，但由@ex:lipf-poles可知，$p = n \ge 2$上不存在这样的不等式。
3. 不。由@thm:lipf-rademacher可知，导数的范数至多为$1$。该矩阵将单位向量$\frac{1}{\sqrt2}(1, 1)$映射到$(\sqrt2, 0)$，因此其范数为$\sqrt2$。
:::

::: answer chk:lipf-stepanov
1. $S = \varnothing$。在每一点附近，$f$ 都取到两个值，因此对任意接近 $x$ 的点 $y$，都有 $|f(y) - f(x)| = 1$。
2. 对于$\sqrt{|x|}$，商$|y|^{-1/2}$无界，所以$0 \notin S$。对于$x \sin \frac1x$，商至多为$1$，所以$0 \in S$。在任何情况下，$f$在$0$处不可导：在第二种情形下，商$\sin \frac1y$没有极限。因此$S$的一个点可能不良。
3. 对每一对$(B, k)$，都有一个零测集$Z_{B,k}$。不可数多个零测集的并集不一定是零测集。
:::

::: answer chk:lipf-whitney
1. 取$j \in \mathbb{Z}$的区间$[2^j, 2^{j+1}]$。这样的区间长度为$2^j$，到$0$的距离为$2^j$，所以@eq:lipf-whitney-size取等号。下一个更大的二进区间$[0, 2^{j+1}]$包含$0$。这些区间覆盖$(0, \infty)$。
2. 在第2步和第3步中：如果$\varphi_Q(x) \ne 0$或$\nabla \varphi_Q(x) \ne 0$，则$x \in Q^*$，而@lem:lipf-whitney-cubes的第3部分得出$|x - p_Q| \le 6 \, d(x, F)$。对项数的上界同样需要它。
3. 所有数据。如果$t$小于$F$中任意两点间距离的最小值，就没有这样的点对，于是$\rho_K(t) = 0$。
:::

::: answer chk:lipf-lusin
1. $\mathbb{R}^n$的测度是无穷的，而叶戈罗夫定理和@lem:lipf-lusin-measure都要求测度有限。在$\mathbb{R}^n$中，没有紧集能使其余集的测度很小。
2. 不。如果为空，则$f = g$处处成立，且$f$属于类$C^1$。
3. 在每个点附近是的，因为$\nabla g$在每个球上有界。按陈述，该定理没有给出$\nabla g$在整个$\mathbb{R}^n$上的界，所以它并没有说明$g$在$\mathbb{R}^n$上是利普希茨的。
:::

::: answer chk:lipf-linearization
1. 正有理数。在$E_i$中，速度$|f'(x)|$介于$\frac1t T_i$和$t \, T_i$之间。
2. 我们需要$\frac1t + \delta < 1$和$1 < t - \delta$留出余量：对于接近$S$的有理数$T$，$|Mv|$与$|Tv|$的商接近$1$，但一般不等于$1$。如果两边中有一边没有余量，接近$S$的有理数$T$就可能不满足条件，而$S$本身也不必是有理数。
3. 当$m > N$时，$N$行$m$列的矩阵没有一个是单射的。因此$E = \varnothing$，该命题在空集时成立，但什么也没说明。
:::

::: answer chk:lipf-null-sets
1. 在$I_k$上的斜率与$(-1)^k$的差至多为$2 \cdot \frac14 = \frac12$，所以$k$为偶数和奇数时的斜率始终分开。当取$\frac12$时，界为$1$，它允许所有$k$的斜率都为$0$。此时证明不再成立。任何小于$\frac12$的因子都足够。
2. $h = 0$，所以$f = 0$。不存在使$f$一定不可导的点。
3. 对于带角点的和，商在有理点处从两侧分别取两个不同的极限。对于@prop:lipf-null-line中的函数，商没有极限：绝对值至少为$\frac12$和至多为$-\frac12$的斜率交替出现。
:::

::: answer chk:lipf-computing
1. $F^+(x) = f(a) + L|x - a|$和$F^-(x) = f(a) - L|x - a|$是两个以数据点为顶点的圆锥。
2. 取商为$2$的两个点。在较大值处，$F^+$低于给定值；在另一点处，$F^-$高于给定值。所以这些结果不是延拓。
3. 这些数据合起来不具有常数$L$。如果具有，那么由@lem:lipf-balls可得$\lambda \le 1$，只在舍入误差范围内。
:::

## 练习题

::: solution exr:lipf-constants
*正弦。* 由中值定理，常数至多为$\sup |\cos| = 1$。商$\frac{\sin h}{h}$在$h \to 0$时趋于$1$。所以$\operatorname{Lip}(f) = 1$。

*平方。* 在单位球上有$\big| |x|^2 - |y|^2 \big| = |(x + y) \cdot (x - y)| \le 2|x - y|$。对$x = e_1$和$y = (1 - t) e_1$，商为$2 - t$，且当$t \to 0$时趋于$2$。所以$\operatorname{Lip}(f) = 2$。

*最大值。* 设$x_k$是$x$的最大坐标。则$f(x) - f(y) \le x_k - y_k \le |x - y|$，且我们可以交换$x$和$y$。点$e_1$和$0$的商为$1$。所以$\operatorname{Lip}(f) = 1$。
:::

::: solution exr:lipf-opening-constant
令$x = r \cos \theta$，$y = r \sin \theta$代入@eq:lipf-slopes-gradient。则$\partial_x g = 2 \cos \theta \sin^3 \theta$且$\partial_y g = \cos^2 \theta \, (\cos^2 \theta - \sin^2 \theta)$。用$u = \sin^2 \theta$
$$ |\nabla g|^2 = 4(1 - u) u^3 + (1 - u)^2 (1 - 2u)^2 = \big( 4u^3 - 4u^4 \big) + \big( 1 - 6u + 13u^2 - 12u^3 + 4u^4 \big) = 1 - 6u + 13u^2 - 8u^3 . $$
所以$1 - |\nabla g|^2 = u \, (6 - 13u + 8u^2)$。第二个因式的判别式为$169 - 192 < 0$，所以该因式为正。因此$|\nabla g| \le 1$在$0$之外成立，等号只在$u = 0$时成立。

由中值定理，若从$p$到$q$的线段不包含$0$，则$|g(p) - g(q)| \le |p - q|$。其他各对是这类对的极限，且$g$连续。所以$g$的常数为$1$。它没有更小的常数，因为$\partial_y g(1, 0) = 1$。所以$\operatorname{Lip}(g) = 1$。
:::

::: solution exr:lipf-tent
由@eq:lipf-mcshane得$F^+(x) = \min(|x|, |x - l|)$和$F^-(x) = -F^+(x)$。在$[0, l]$上，$F^+$的图像是以$x = \frac l2$为顶点、高为$\frac l2$的帐篷形。每个延拓$F$都满足$F \le F^+$，所以最大的积分是$F^+$的积分，即一个三角形的面积：$\frac12 \cdot l \cdot \frac l2 = \frac{l^2}{4}$。
:::

::: solution exr:lipf-square
*实心正方形。* 在内部$d = 0$，且$d$可微。凸集$Q$外的点有唯一的最近点，所以由@ex:lipf-distance，$d$在该点可微。设$x \in \partial Q$，例如取$x_1 = 1$。则当$t \ge 0$时$d(x + te_1) = t$，当$-2 \le t \le 0$时$d(x + te_1) = 0$。两个斜率是$1$和$0$。所以坏集为$\partial Q$，包括角点。

*边界。* 在$Q$外没有变化。在$x \in \partial Q$处，函数$d \ge 0$取最小值，所以导数若存在则为$0$。但对$x_1 = 1$，当$t \ge 0$时$d(x + te_1) = t$，所以导数不存在。对内部的$x$，到四边的距离为$1 - x_1$、$1 + x_1$、$1 - x_2$、$1 + x_2$，且$d(x) = 1 - \max(|x_1|, |x_2|)$。最近点唯一，当且仅当四个数中恰好一个是最小的。这恰好在$|x_1| = |x_2|$时不成立。所以坏集由$\partial Q$和两条对角线组成。
:::

::: solution exr:lipf-chain
*第1部分。* 我们可以让$Z$更大，所以设$Z$为博雷尔集。设$n = 1$，并设$E$为这样的点$x \in u^{-1}(Z)$的集合：$u'(x)$存在且不为$0$。对$k \in \mathbb{N}$，设$A_k$为点$x \in E$的集合，其中对所有满足$|y - x| < \frac1k$的$y$都有$|u(y) - u(x)| \ge \frac1k |y - x|$。则$E = \bigcup_k A_k$。设$J$为长度小于$\frac1k$的区间。在$A_k \cap J$上，函数$u$是单射，其反函数的常数为$k$。集合$u(A_k \cap J) \subseteq Z$的测度为$0$。由@thm:cvar-lipschitz-null，它在反函数下的像$A_k \cap J$的测度为$0$。可数多个区间$J$覆盖直线，所以$|E| = 0$。

对$n \ge 2$，设$E_i$为$u^{-1}(Z)$中$\partial_i u$存在且不为$0$的点的集合。它是博雷尔集，如@lem:lipf-borel。由第一种情形，它与沿方向$e_i$的每条直线相交于测度为$0$的集合。由托内利定理，$|E_i| = 0$。由于$Du$几乎处处存在，所以$Du = 0$在$u^{-1}(Z)$的几乎每一点处成立。

*第2部分。* 函数$h \circ u$是利普希茨的。设$Z$为$h$不可微的零测集。设$u$在$x$处可微。若$u(x) \notin Z$，这是链式法则。若$u(x) \in Z$，则由第1部分可设$Du(x) = 0$。取$h$的常数$H$，
$$ |h(u(y)) - h(u(x))| \le H |u(y) - u(x)| , $$
且右边除以$|y - x|$趋于$0$。所以$D(h \circ u)(x) = 0$。
:::

::: solution exr:lipf-limits
不等式$|f_j(x) - f_j(y)| \le L|x - y|$取极限后仍成立。所以$f$的常数为$L$。

设$K$是紧集，$\varepsilon > 0$。存在点$z_1, \dots, z_k$，使每个$x \in K$到其中一点的距离至多为$\varepsilon$。当$j$充分大时，对所有$i$有$|f_j(z_i) - f(z_i)| \le \varepsilon$。则对$x \in K$和最近的点$z_i$，
$$ |f_j(x) - f(x)| \le |f_j(x) - f_j(z_i)| + |f_j(z_i) - f(z_i)| + |f(z_i) - f(x)| \le (2L + 1) \varepsilon . $$

导数不必收敛。直线上的函数$f_j(x) = \frac1j \sin(jx)$的常数为$1$，且趋于$0$。若$f_j'(x) = \cos(jx)$几乎处处趋于$0$，则由@thm:mct-dominated得$\int_0^{2\pi} \cos^2(jx) \, dx \to 0$。但对每个$j$，该积分都是$\pi$。
:::

::: solution exr:lipf-modulus
设$F(x) = \inf_{a \in A} \big( f(a) + \omega(d(x, a)) \big)$。固定$a_0 \in A$。由于$\omega$非减，$\omega(d(a, a_0)) \le \omega \big( d(a, x) + d(x, a_0) \big) \le \omega(d(a, x)) + \omega(d(x, a_0))$。所以
$$ f(a) + \omega(d(x, a)) \ge f(a_0) - \omega(d(a, a_0)) + \omega(d(x, a)) \ge f(a_0) - \omega(d(x, a_0)) , $$
且$F(x)$是实数。

对$x \in A$，取$a = x$得$F(x) \le f(x)$，因为$\omega(0) = 0$。关于$f$的假设给出$f(a) + \omega(d(x, a)) \ge f(x)$，所以$F(x) = f(x)$。对$x, y \in X$，有$\omega(d(x, a)) \le \omega(d(x, y)) + \omega(d(y, a))$。加$f(a)$并取下确界：$F(x) \le F(y) + \omega(d(x, y))$。交换$x$和$y$。

现在设$\omega(t) = t^2$、$A = \{0, 1\}$、$f(0) = 0$、$f(1) = 1$。数据满足不等式。延拓应有$|F(\frac12) - 0| \le \frac14$和$|1 - F(\frac12)| \le \frac14$，从而$1 \le \frac12$。这是错的。
:::

::: solution exr:lipf-maxnorm
$A$中两个不同的点之差为$(2, -2)$、$(2, 0)$或$(0, 2)$，至多差一个符号。在最大范数下，它们每个的长度都是$2$。三角形的三个顶点$y_1, y_2, y_3$彼此之间的距离也是$2$。所以$f$保持所有距离，且其常数为$1$。

$A$中每一点到$0$的距离都是$1$。常数为$c$的延拓需要一点$y$，使它对所有$i$满足$|y - y_i| \le c$。设$s$为三角形的中心，满足$|y_i - s| = \frac{2}{\sqrt3}$。由于$\sum_i (y_i - s) = 0$，
$$ 3c^2 \ge \sum_{i=1}^{3} |y - y_i|^2 = 3|y - s|^2 + \sum_{i=1}^{3} |y_i - s|^2 \ge 3 \cdot \tfrac43 = 4 . $$
所以$c \ge \frac{2}{\sqrt3} > 1$。取$y = s$时，常数$\frac{2}{\sqrt3} = 1.1547\ldots$是可能的，所以这是最小的。
:::

::: solution exr:lipf-level
设$Z = \{f = c\}$，它是闭集。由@thm:lipf-rademacher和@thm:ldiff-density，几乎每个$x \in Z$都是$Z$的密度点，且$f$在该点可微。设$x$是这样一个点，并假设对单位向量$v$有$Df(x) v \ne 0$。则存在$\eta > 0$和单位向量的开集$V$，满足$v \in V$，且对所有$w \in V$有$|Df(x) w| \ge \eta$。当$s > 0$很小时，对所有$w \in V$成立
$$ |f(x + sw) - c| \ge s|Df(x) w| - \tfrac{\eta}{2} s \ge \tfrac{\eta}{2} s > 0 . $$
所以当$r$很小时，满足$0 < s < r$和$w \in V$的点$x + sw$不在$Z$中。它们占$B(x, r)$的一个固定的正的部分。这与密度矛盾。所以$Df(x) = 0$。

对两个利普希茨映射$f$和$g$，把此结论用于$f - g$和$c = 0$：$Df = Dg$在$\{f = g\}$的几乎每一点成立。
:::

::: solution exr:lipf-monotone
设$E$为点$x \in (a, b)$的集合，在这些点附近商$\frac{|f(y) - f(x)|}{|y - x|}$无界，并设$M > 0$。对每个$x \in E$，存在$y \in (a, b)$、$y \ne x$，满足$|f(y) - f(x)| > M|y - x|$。设$I_x$为以$x$和$y$为端点的开区间。由@thm:ldiff-vitali-lemma的第2部分，其中有可数个互不相交的区间$I_1, I_2, \dots$，使区间$5I_j$覆盖所有$I_x$的并。对每个$x$，区间$I_x$包含在某个$5I_j$中。所以它的端点$x$在$5I_j$的闭包中。

函数$f$非递减，且在$I_j$上的增加量超过$M|I_j|$。有限个互不相交的区间，其增加量之和至多为$f(b) - f(a)$。因此
$$ |E| \le \sum_j 5|I_j| \le \frac5M \sum_j M |I_j| \le \frac5M \big( f(b) - f(a) \big) . $$
对所有$M > 0$都成立，因此$|E| = 0$。$(a, b)$中几乎每个点都属于使$U = (a, b)$成立的@eq:lipf-stepanov-set的集合$S$。由@thm:lipf-stepanov可知，$f$几乎处处可导。
:::

::: solution exr:lipf-convex
*有界。* 设$a \in \mathbb{R}^n$，且$R > 0$。球$B(a, R)$位于一个以$a$为中心的闭立方体内。立方体中的每个点都是其$2^n$个顶点的凸组合。因此，在立方体上$f \le m$，其中$m$是顶点处的最大值。对于$x \in B(a, R)$，点$2a - x$也在球内，且$f(a) \le \frac12 f(x) + \frac12 f(2a - x)$。所以$f(x) \ge 2f(a) - m$。

*利普希茨。* 设$|f| \le m'$在$B(a, 2r)$上成立。设$x \ne y$是$B(a, r)$中的两个不同点，设$\delta = |y - x|$和$z = y + \frac{r}{\delta}(y - x)$。则$z \in B(a, 2r)$且$y = \frac{r}{r + \delta} x + \frac{\delta}{r + \delta} z$。由凸性
$$ f(y) - f(x) \le \frac{\delta}{r + \delta} \big( f(z) - f(x) \big) \le \frac{2m'}{r} |y - x| . $$
交换$x$和$y$。所以$f$在$B(a, r)$上的常数为$\frac{2m'}{r}$。

*可微。* 所以$f$在紧集上是利普希茨的，且@thm:lipf-rademacher可以在$U = \mathbb{R}^n$时应用。
:::

::: solution exr:lipf-touching
设$s$为$Q$的边长。设$Q' \ne Q$是与点$z \in Q \cap Q'$共点的怀特尼立方体。由@lem:lipf-whitney-cubes的第2部分可知，$Q'$的边长至少为$\frac s4$。因此$Q'$是边长为$\frac s4$的dyadic立方体的并集，其中某个立方体$P$包含$z$。$P$与$Q$的内部不相交，因为$Q'$与$Q$的内部不相交。

所以$P$是边长为$\frac s4$的一个二元立方体，它从外部接触$Q$。与该边在$Q$中的$4^n$个立方体一起，构成一个边长为$\frac{6s}{4}$的立方体，其中包含$6^n$个立方体。因此共有$6^n - 4^n$个这样的立方体。两个不同的怀特尼立方体的内部互不相交，因此它们包含不同的立方体$P$。这给出了上述界限。在平面上的情况是$36 - 16 = 20$。
:::

::: solution exr:lipf-random
*上界。* 设$a \in A$。则$F^+(x) \le f(a) + L|x - a|$且$F^-(x) \ge f(a) - L|x - a|$。所以对所有$a \in A$有$F^+(x) - F^-(x) \le 2L|x - a|$。对于有限集$A$，最小的$|x - a|$是$d(x, A)$。

函数$f$的常数为$1$，因为它是一个距离。该软件包的测试使用一个固定的随机点列表。它给出以下数值，四舍五入到小数点后三位。

| $k$ | 数据的常数 | 最大的$F^+ - F^-$ | 均值的最大误差 |
| --- | --- | --- | --- |
| $10$ | $0.840$ | $0.732$ | $0.285$ |
| $40$ | $1.000$ | $0.429$ | $0.213$ |
| $160$ | $1.000$ | $0.192$ | $0.095$ |
| $640$ | $1.000$ | $0.120$ | $0.060$ |

如@sec:lipf-computing所示，误差从不大于间隙的一半；在最后三行中，误差接近这个界。从第一行到最后一行，点的数量乘以$64$，所以一个点到数据的典型距离约缩小为原来的 1/$8$。间隙缩小为原来的 1/$6.1$。第一行显示了一种危险。如果取数据常数$0.840$作为$L$，那么函数$f$本身并不是常数为此值的延拓。其他随机点会给出其他数值。
:::

::: solution exr:lipf-dense-poles
*一个极点。* 当$|x| \ge 1$时$\varphi$取值为$0$，并且在$0$之外连续；又因$\varphi$的增长比$\frac{1}{|x|}$的任何幂都慢，所以$\int |\varphi|^2$是有限的。由@eq:lipf-pole-energy取$n = 2$，得$\int |\nabla \varphi|^2 = 2\pi$。函数$\nabla \varphi$是弱梯度。取测试函数$\psi$，在$\{\varepsilon < |x| < 1\}$上分部积分。在$|x| = 1$上的边界项为$0$，因为在该处$\varphi = 0$。在$|x| = \varepsilon$上的边界项至多为$2\pi\varepsilon \, \varphi(\varepsilon) \sup |\psi|$，它趋于$0$。对照@ex:esb-loglog，所以$\varphi \in W^{1,2}(\mathbb{R}^2)$。

*和。* 所有函数$\varphi(\cdot - q_j)$在$W^{1,2}(\mathbb{R}^2)$中范数相同，都是$c$。当$k < l$时，部分和满足$\lVert u_l - u_k \rVert \le \sum_{j > k} 2^{-j} c = 2^{-k} c$。该空间是完备的（@thm:esb-complete），所以$u_k$在$W^{1,2}(\mathbb{R}^2)$中收敛到一个函数$u$。

*无界。* 每一项都至少为$0$。$u_k$的一个子列几乎处处趋于$u$，所以对每个$j$，几乎处处有$u \ge 2^{-j} \varphi(\cdot - q_j)$。设几乎处处$v = u$。设$B$是一个开球，且$T > 0$。它包含某个$q_j$。由于$x \to 0$时$\varphi(x) \to \infty$，存在$\delta > 0$，使得$B(q_j, \delta) \subset B$且当$0 < |x - q_j| < \delta$时$2^{-j} \varphi(x - q_j) > T$。所以$v > T$在$B(q_j, \delta)$中几乎每个点成立。因此$v$在$B$上无界。
:::

::: solution exr:lipf-sequence
*第一部分，必要性。* 如果$g$如题设，则$c_j = g(a_j) \to g(0)$。由中值定理，$s_j = g'(\xi_j)$，其中$a_{j+1} < \xi_j < a_j$。所以$s_j \to g'(0)$。

*第一部分，充分性。* 设$c_j \to c$且$s_j \to s$。设$F = \{0\} \cup \{a_1, a_2, \dots\}$，它是一个紧集，并满足$f(a_j) = c_j$，$f(0) = c$，$L(a_j) = s_j$，$L(0) = s$。$F$唯一的极限点是$0$，所以$f$和$L$连续。当$i < j$时，$f$在$a_i$与$a_j$间的斜率是数$s_i, \dots, s_{j-1}$的加权平均，权重为$a_l - a_{l+1}$。当$j \to \infty$时，$a_i$与$0$间的斜率是这类平均的极限。

设$\varepsilon > 0$。选取$k$，使得当$j \ge k$时$|s_j - s| \le \varepsilon$。对于$F \cap [0, a_k]$中的任意两点，斜率与$s$相差至多$\varepsilon$，$L$的值也是如此。所以对这样的一对点，@eq:lipf-whitney-condition中的商至多为$2\varepsilon$。如果一对点中含有满足$i < k$的点$a_i$，则它们的距离至少是数$a_l - a_{l+1}$（其中$l < k$）中的最小值。对于更小的$t$，不存在这样的点对，且$\rho_F(t) \le 2\varepsilon$。由@thm:lipf-whitney，存在函数$g \in C^1(\mathbb{R})$，使它在$F$上满足$g = f$。

*第二部分。* 按递减顺序，这些点是$a_{2i-1} = 2^{-i} + 8^{-i}$和$a_{2i} = 2^{-i}$，因为$2^{-i-1} + 8^{-i-1} < 2^{-i}$。当$j$为偶数时$\frac{c_j}{a_j} = 0$，当$j = 2i - 1$时$\frac{c_j}{a_j} \le \frac{8^{-i}}{2^{-i}} = 4^{-i}$。所以$\frac{c_j}{a_j} \to 0$，数据在点$0$处的导数为$0$。但$s_{2i-1} = \frac{8^{-i}}{8^{-i}} = 1$，且$s_{2i} < 0$，因为当点从$a_{2i}$降到$a_{2i+1}$时，值从$0$升到$8^{-i-1}$。所以斜率不收敛，不存在这样的函数$g$。
:::

::: solution exr:lipf-mixed
*没有内点的闭集。* 在每个开区间$J$中，都有一个不含任何区间的正测度紧集。取长度为$l > 0$的紧区间$J' \subset J$，对每个$j$，从$J'$中去掉一个以有理数$q_j$为中心、长度为$2^{-j-1} l$的开区间。去掉的部分测度至多为$\frac l2$。

*集合。* 设$I_1, I_2, \dots$为端点是有理数的开区间。我们依次选取紧集$A_1, B_1, A_2, B_2, \dots$，它们都有正测度、没有内点、互不相交，且满足$A_j, B_j \subset I_j$。这是可以做到的。此前已选有限个集合的并是闭集，且不含任何区间。所以它在$I_j$中的补集是开集且非空，并且包含一个开区间；下一个集合就可以在这个开区间中找到。

*函数。* 设$E = \bigcup_j A_j$，在$E$上设$h = 1$，在$\mathbb{R} \setminus E$上设$h = -1$，并设$f(x) = \int_0^x h(s) \, ds$。则$f$的常数为$1$，且由@thm:ldiff-ftc，$f' = h$几乎处处成立。每个开区间都包含某个$I_j$。所以它包含$A_j$，其中$h = 1$；也包含$B_j$，其中$h = -1$，因为$B_j$与所有集合$A_i$都不相交。
:::

::: solution exr:lipf-lean
证明按@thm:lipf-mcshane展开。第一步是证明不等式$F(x) \le F(y) + L \, d(x, y)$，它被称为`one`。记号`IsGLB`表示两个事实：`(hF x).1`说明`F x`是一个下界，而`(hF x).2`说明它是最大的下界。

```lean
import Mathlib.Topology.MetricSpace.Basic
import Mathlib.Tactic.Linarith

variable {X : Type*} [PseudoMetricSpace X]

/-- The largest extension, from a greatest lower bound. -/
theorem largest_extension {A : Set X} {f F : X → ℝ} {L : ℝ} (hL : 0 ≤ L)
    (hf : ∀ a ∈ A, ∀ b ∈ A, |f a - f b| ≤ L * dist a b)
    (hF : ∀ x, IsGLB ((fun a => f a + L * dist x a) '' A) (F x)) :
    (∀ a ∈ A, F a = f a) ∧ (∀ x y, |F x - F y| ≤ L * dist x y) ∧
      ∀ G : X → ℝ, (∀ a ∈ A, G a = f a) → (∀ x y, |G x - G y| ≤ L * dist x y) →
        ∀ x, G x ≤ F x := by
  have one : ∀ x y, F x ≤ F y + L * dist x y := by
    intro x y
    have h : F x - L * dist x y ≤ F y := by
      apply (hF y).2
      rintro _ ⟨a, ha, rfl⟩
      have h1 : F x ≤ f a + L * dist x a := (hF x).1 ⟨a, ha, rfl⟩
      have h2 := mul_le_mul_of_nonneg_left (dist_triangle x y a) hL
      rw [mul_add] at h2
      change F x - L * dist x y ≤ f a + L * dist y a
      linarith
    linarith
  refine ⟨?_, ?_, ?_⟩
  · intro a ha
    apply le_antisymm
    · have h : F a ≤ f a + L * dist a a := (hF a).1 ⟨a, ha, rfl⟩
      simpa using h
    · apply (hF a).2
      rintro _ ⟨b, hb, rfl⟩
      have h := (abs_le.1 (hf a ha b hb)).2
      change f a ≤ f b + L * dist a b
      linarith
  · intro x y
    have h1 := one x y
    have h2 := one y x
    rw [dist_comm y x] at h2
    exact abs_le.2 ⟨by linarith, by linarith⟩
  · intro G hG hGL x
    apply (hF x).2
    rintro _ ⟨a, ha, rfl⟩
    have h := (abs_le.1 (hGL x a)).2
    rw [hG a ha] at h
    change G x ≤ f a + L * dist x a
    linarith
```

假设`hF`代替了下确界的条件。在 Mathlib 中，没有下界的集合的下确界是$0$，所以使用`sInf`时，你要先证明这些数有下界。对于空集$A$，没有任何实数`F x`是最大下界，而该假设排除了这种情况。
:::

::: solution exr:lipf-c11
*函数。* 数据满足$\rho_K(t) \le Mt$，且$L$连续。由第一个不等式，函数$f$也连续。所以@thm:lipf-whitney给出$g \in C^1(\mathbb{R}^n)$，其中在$F$上$g = f$且$\nabla g = L$。若$F = \mathbb{R}^n$，则$\nabla g = L$的常数为$M$。否则，我们使用@eq:lipf-whitney-extension中的函数。在下面，$C_1, C_2, \dots$只依赖于$n$。

*多项式。* 对于$b, c \in F$，第一步的公式给出
$$ |P_b(x) - P_c(x)| \le M|b - c| \, \big( |b - c| + |x - b| \big) , \qquad |\nabla P_b - \nabla P_c| \le M|b - c| . $$
设$x \in U$，设$d = d(x, F)$，且设$b$是$x$在$F$中的最近点。若$x \in Q^*$，则$|x - p_Q| \le 6d$且$|p_Q - b| \le 7d$。所以
$$ |P_{p_Q}(x) - P_b(x)| \le 7Md \cdot 13d = 91 Md^2 , \qquad |L(p_Q) - L(b)| \le 7Md . $$

*$U$中的二阶导数。* 函数$P_{p_Q} - P_b$是仿射的，而$\sum_Q \varphi_Q = 1$的导数为$0$。所以
$$ \partial_i \partial_k g = \sum_Q \Big( \partial_i \partial_k \varphi_Q \, (P_{p_Q} - P_b) + \partial_i \varphi_Q \, \partial_k (P_{p_Q} - P_b) + \partial_k \varphi_Q \, \partial_i (P_{p_Q} - P_b) \Big) $$
在$x$处。至多有$3 \cdot 2^n$项不为$0$。由@eq:lipf-partition-bound，和至多为$C_1 \big( d^{-2} \cdot Md^2 + d^{-1} \cdot Md \big) = 2C_1 M$。所以在$U$中$|D^2 g| \le C_2 M$。

*$F$中的点。* 由@eq:lipf-whitney-gradient，在第一个和中减去$L(b)$，得$|\nabla g(x) - L(b)| \le 7Md + C_3 \, d^{-1} \cdot Md^2 = C_4 Md$。设$a \in F$。则$d \le |x - a|$且$|b - a| \le |b - x| + |x - a| \le 2|x - a|$。所以
$$ |\nabla g(x) - \nabla g(a)| \le C_4 Md + M|b - a| \le (C_4 + 2) M|x - a| . $$
对于$x \in F$，由假设知此式成立。

*两个点。* 设 $x, y \in \mathbb{R}^n$。若从 $x$ 到 $y$ 的线段位于 $U$ 内，则由中值定理得 $|\nabla g(x) - \nabla g(y)| \le C_2 M|x - y|$。否则，该线段上含有一个点 $a \in F$，且
$$ |\nabla g(x) - \nabla g(y)| \le (C_4 + 2) M \big( |x - a| + |a - y| \big) = (C_4 + 2) M|x - y| . $$
所以$\nabla g$具有常数$CM$，其中$C = \max(C_2, C_4 + 2)$。

*必要条件。* 设$g \in C^1(\mathbb{R}^n)$，并设$\nabla g$具有常数$M'$。设$f = g$且在$F$上$L = \nabla g$。则$|L(b) - L(a)| \le M'|b - a|$，且
$$ |g(b) - g(a) - \nabla g(a) \cdot (b - a)| = \Big| \int_0^1 \big( \nabla g(a + t(b - a)) - \nabla g(a) \big) \cdot (b - a) \, dt \Big| \le M'|b - a|^2 \int_0^1 t \, dt = \tfrac{M'}{2} |b - a|^2 . $$
所以@eq:lipf-c11成立，其中$M = M'$。
:::
