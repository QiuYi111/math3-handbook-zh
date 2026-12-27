---
title: 答案与解法
---

## 自我检测

::: answer chk:hcov-opening
1. 每个圆的直径是$2h$，每个面积为$\frac{3\sqrt3}{2} h^2$的六边形对应一个圆。因此极限是$4h^2 / \big( \frac{3\sqrt3}{2} h^2 \big) = \frac{8}{3\sqrt3} = 1.540$，与六边形的极限相同。
2. 直径的平方是$(1 + k^2) h^2$，面积是$k h^2$，因此极限是$k + \frac1k$。它至少为$2$，正方形时取等号，并且随$k$趋向无穷大。细长条块代价很大。
3. 设$d$为瓷砖的公共直径，或圆盘的最大直径。则$\sum_j d_j \ge \frac1d \sum_j d_j^2$。右边的和接近$d^2/a > 0$，且$d \to 0$。
:::

::: answer chk:hcov-normalized
1. $\omega_2 2^{-2} = \frac\pi4 = 0.785$和$\omega_3 2^{-3} = \frac{4\pi}{3 \cdot 8} = \frac\pi6 = 0.524$。点的两种测度都是$0$，因为点以直径$0$覆盖自身。
2. $\mathcal{H}^0(A) = 2$，这是点的个数。对于$\delta < 1$，覆盖中的一个集合至多包含这两个点中的一个，所以$\mathcal{H}^0_\delta(A) = 2$。对于$\delta = \infty$，一个集合覆盖两个点，所以$\mathcal{H}^0_\infty(A) = 1$。
3. 只有$\mathcal{H}^s(A) \le 1$。其余项在乘以正因子后真值不变。
:::

::: answer chk:hcov-isodiametric
1. $A_x$是$x$对于$0 \le x \le 1$的仅含一点，因此其长度为$0$。结果是$(0, 0)$到$(1, 0)$的线段。面积前后都是$0$。直径从$\sqrt2$降到$1$，线段长度也缩短。对称化保持面积，但不保持长度。
2. 对称化需要集合$A_x$具有长度，其引理适用于紧集。闭包与$A$具有相同的直径，且$|A| \le |K|$。因此只需对$K$证明该不等式。
3. $1 \le \frac\pi4 d^2$给出$d \ge \frac{2}{\sqrt\pi} = 1.128$。面积为$1$的圆具有这个直径。
4. 两个数的最大值不小于它们的平均数，而平均数$\frac12 \big( (b - a) + (d - c) \big)$至少为$0$。
:::

::: answer chk:hcov-lebesgue
1. 该表面由六个面积为$1$的正方形组成，它们沿线段相接。因此$\mathcal{H}^2 = 6$。该表面对体积而言是零测集，所以$\mathcal{H}^3 = 0$。
2. $\theta = \frac14 \cdot \frac19 \cdot \frac12 = \frac{1}{72}$。满足$(\frac{71}{72})^k < \frac12$的最小$k$是$50$。
3. 等周不等式给出了下界$|A| \le \mathcal{H}^n_\delta(A)$。Vitali引理是@lem:hcov-fill的根据，该引理给出上界。
:::

::: answer chk:hcov-besicovitch
1. 设$x$和$y$为圆心，$r$为半径。则$|x - y| > r$，且$|x|, |y| \le r$，因为两个球都包含$0$。$|x|$和$|y|$都是正数，否则$|x - y| \le r$。因此，在三角形$0, x, y$中，与$0$相对的边长于另外两边。最长边所对的角最大，此处它严格大于另外两个角。三个角的和为$180$度，所以$0$处的角大于$60$度。
2. 最大的半径是$2$，所以半径必须大于$1.6$。对中心$4$和$6$成立，其半径分别为$2$和$1.9$。中心$9$的半径恰好是$1.6$，所以它不能排在第一位。
3. 在第2步中。有限并集$F$是闭集，所以$U \setminus F$是开集，且$A \setminus F$中的每个点都是$\mathcal{F}$中小球的中心，这些小球位于$U \setminus F$内。
:::

::: answer chk:hcov-differentiation
1. $\operatorname{supp} \mu = \{ 0 \}$。在$0$处商为$\frac{2r}{1}$，所以$D_\mu \nu(0) = 0$。其他所有点都在支撑集之外，所以$S = \mathbb{R} \setminus \{ 0 \}$和$\nu = \nu \llcorner S$。
2. 当$x \notin L$时，对小的$r$，商为$0$，所以$D_\mu \nu(x) = 0$。当$x \in L$时，商为$\frac{2r}{\pi r^2} \to \infty$。因此$S = L$，且$\nu$是奇异的。
3. 第一个，$\nu(A) \le \sum_j \nu(\overline{B}_j)$。如果球只覆盖$A$至$\mu$的零测集外，那么$A$的其余部分对$\nu$可以有正测度。
:::

::: answer chk:hcov-densities
1. 以$0$为中心的小球包含$m$个长度为$r$的片段，所以密度为$\frac{mr}{2r} = \frac m2$。当$m \ge 3$时，这大于$1$。这些界几乎处处成立，且有一个点的$\mathcal{H}^1$测度为$0$。
2. 商是 $\frac{\omega_n}{\omega_s} r^{n - s}$。因此，$s < n$的密度是 $0$，$s = n$的密度是 $1$，$s > n$的密度是 $\infty$。
3. $\omega_0 = 1$，且$\overline{B}(x, r)$的测度趋于$\mu(\{ x \})$，所以$\Theta^0(\mu, x) = \mu(\{ x \})$。测度$\mathcal{H}^0$数点。若$A$中每个点的质量至少为$t$，则$\mu(A)$至少是点数的$t$倍。若每个点的质量至多为$t$，则$\mu(A)$至多是点数的$t$倍。对于不可数集，第二个上界是$\infty$。
:::

::: answer chk:hcov-vector-measures
1. $|\nu| = 3 \delta_0 + 2 \delta_1$、$\sigma(0) = 1$和$\sigma(1) = -1$。其他点的值无关紧要。
2. $\int \varphi \, d\mu_j = \varphi(\frac1j) \to \varphi(0)$，所以$\mu = \delta_0$。在$[0, 1]$上值为$1 \to 1$，这就是$\mu([0, 1])$，尽管边界包含$0$。@prop:hcov-weak-limits中的条件是充分的，但不是必要的。对于$(0, 1]$，有$\mu_j(B) = 1$和$\mu(B) = 0$，所以极限不对。对于$[-1, 1]$，极限是对的。
3. 是的，取$\nu = 0$：$\varphi(\frac1j) - \varphi(0) \to 0$。变差$|\nu_j| = \delta_{1/j} + \delta_0$收敛到$2 \delta_0$，但$|\nu| = 0$。
:::

::: answer chk:hcov-computing
1. 一个球仅在它的中心位于某个选定的球内时才会被跳过。否则，该球本身被选中，且它包含其自身中心。
2. 第二个。现在对$i < j$有$r_j \ge r_i$，而$r_j / r_i$没有上界。第一个不等式仍成立，因为所选中心不在先前的球内。证明的第3步用到第二个不等式。没有它，新球可以与任意多个先前的球相交，如@exr:hcov-greedy-random所示。
:::

## 练习题

::: solution exr:hcov-omega
$\Gamma(\frac32) = \frac{\sqrt\pi}{2}$、$\Gamma(2) = 1$、$\Gamma(\frac52) = \frac{3 \sqrt\pi}{4}$、$\Gamma(3) = 2$和$\Gamma(\frac72) = \frac{15 \sqrt\pi}{8}$。所以
$$ \omega_1 = 2 , \quad \omega_2 = \pi , \quad \omega_3 = \frac{4\pi}{3} = 4.189 , \quad \omega_4 = \frac{\pi^2}{2} = 4.935 , \quad \omega_5 = \frac{8 \pi^2}{15} = 5.264 . $$
对于递推关系使用$\Gamma(\frac{n+2}{2} + 1) = \frac{n+2}{2} \, \Gamma(\frac n2 + 1)$。然后
$$ \omega_{n+2} = \frac{\pi \cdot \pi^{n/2}}{\frac{n+2}{2} \, \Gamma(\frac n2 + 1)} = \frac{2\pi}{n+2} \, \omega_n . $$
:::

::: solution exr:hcov-polygon
在一条线上，因此在每条边上，$\mathcal{H}^1$是长度。两条边至多有一个公共点，而点的$\mathcal{H}^1$测度为$0$。所以$\mathcal{H}^1(\partial P) = \ell$。有限$\mathcal{H}^1$测度的集合其$\mathcal{H}^2$测度为$0$，所以$\mathcal{H}^2(\partial P) = 0$。

由@thm:hcov-lebesgue$\mathcal{H}^2(P) = |P| = a$可知，$P$的内部包含一个正方形，其边长为$h > 0$。对每个$m$，这个正方形都包含$m$条互不相交的平行线段，每条长度为$h$。因此，对每个$m$都有$\mathcal{H}^1(P) \ge mh$，且$\mathcal{H}^1(P) = \infty$。
:::

::: solution exr:hcov-reuleaux-ratio
1. 直径为$1$时，面积是$\frac{\pi - \sqrt3}{2}$和$\frac\pi4$。商是$\frac{2 (\pi - \sqrt3)}{\pi} = 2 - \frac{2\sqrt3}{\pi} = 0.8973$，所以是$89.7$%。无论直径多大，这个商都相同。
2. 兰兰三角形有三条弧，半径都是$1$，圆心角都是$\frac\pi3$。它们的总长度是$\pi$。直径为$1$的圆的周长也是$\pi$。所以两个长度相等，只有面积不同。
:::

::: solution exr:hcov-half-disc
*方向$(1, 0)$。*高度为$y \in [0, 1]$的弦是从$-\sqrt{1 - y^2}$到$\sqrt{1 - y^2}$的线段。它的中点已经在轴$x = 0$上，因此结果就是$H$本身。

*方向$(0, 1)$。*在$x \in [-1, 1]$上的弦从$0$到$\sqrt{1 - x^2}$。因此结果是$\{ |y| \le \frac12 \sqrt{1 - x^2} \}$。这是半轴为$1$和$\frac12$的椭圆$x^2 + 4y^2 \le 1$。

三个区域的面积都是 $\frac\pi2$。直径每次都是 $2$：这三个集合位于闭单位圆盘内，并且包含 $(\pm 1, 0)$。
:::

::: solution exr:hcov-besicovitch-line
1. 选取一个区间数最少的子族，使它覆盖$A$。假设点$p$在其中的三个区间里。设$I = [a, b]$是左端点最小的那个区间，$J = [c, d]$是右端点最大的那个区间。那么$I \cup J \supset [a, p] \cup [p, d] = [a, d]$，它包含这三个区间。所以，可以去掉一个区间；如果$I = J$，则可以去掉两个区间。这与最初的选取矛盾。
2. 由于选取方式，子族中的任何区间都不包含另一个区间。所以，如果按左端点排序，得到$a_1 < a_2 < \dots < a_m$，那么也有$b_1 < b_2 < \dots < b_m$。假设$I_j$和$I_k$相交，且$k \ge j + 2$。那么$a_k \le b_j$，且
$$ a_j < a_{j+1} < a_k \le b_j < b_{j+1} . $$
所以$a_k$在$I_j$、$I_{j+1}$和$I_k$中，这与第1部分矛盾。因此，奇数编号的区间两两不相交，偶数编号的区间也两两不相交。
3. 设$A = \{ 0, 2 \}$，其区间为$[-1, 1]$和$[1, 3]$。每个中心仅位于其对应的区间内，因此需要两者，且它们有公共点$1$。
:::

::: solution exr:hcov-unbounded
1. 每个区间$[0, 2k]$都包含$0$。因此，由$\mathcal{F}$中互不相交的区间组成的族至多有一个成员。有限个这样的族合在一起，区间总数有限，并且它们的并集有界。但$A$无界。区间$[0, 2k]$的中心是$k$，半径是$k$，所以@thm:hcov-besicovitch的所有假设都成立，只有对半径有界的条件不成立。
2. 这个定理仍然成立。假设$\mathcal{F}$中有以$A$为中心、半径为$r \ge \operatorname{diam} A$的球。这个球包含$A$，只要一个只含一个球的族就够了。否则，所有半径都小于$\operatorname{diam} A < \infty$。这时定理照原样适用。
:::

::: solution exr:hcov-jung
1. 函数$f(x) = \max_{y \in K} |x - y|$是连续的，因为$|f(x) - f(x')| \le |x - x'|$。当$|x| \to \infty$时，它趋于无穷大。因此它有最小值$\varrho$。满足$f$取这个值的点就是中心。这里$\varrho > 0$，因为$K$的直径是$1$。我们把中心移到$0$。

2. 设$T = \{ y \in K : |y| = \varrho \}$。它是紧致且非空的。我们来证明$0$在它的凸包中。$\mathbb{R}^n$中的紧致集的凸包是紧致的。如果它的凸包不含$0$，设$p$是凸包中离$0$最近的点，并设$c = |p| > 0$和$e = p / c$。那么对所有$y \in T$都有$e \cdot y \ge c$。把中心移到$\varepsilon e$，取$0 < \varepsilon < c$。满足$e \cdot y > \frac c2$的点$y \in K$有
$$ |y - \varepsilon e|^2 = |y|^2 - 2 \varepsilon \, e \cdot y + \varepsilon^2 \le \varrho^2 - \varepsilon c + \varepsilon^2 < \varrho^2 . $$
满足$e \cdot y \le \frac c2$的点$y \in K$构成一个紧致集，其中不含$T$的点。因此，对它存在某个$\varrho' < \varrho$，使$|y| \le \varrho'$成立；当$\varepsilon$很小时，$|y - \varepsilon e| \le \varrho' + \varepsilon < \varrho$成立。对这样的$\varepsilon$，有$f(\varepsilon e) < \varrho$，这是不可能的。

所以$0 = \sum_{i=1}^m \lambda_i x_i$，其中$x_i \in T$、$\lambda_i > 0$且$\sum_i \lambda_i = 1$。在所有这样的和中，取项数$m$最少的一个。如果$m > n + 1$，就存在数$\beta_i$，不全为$0$，满足$\sum_i \beta_i = 0$和$\sum_i \beta_i x_i = 0$，因为这是关于$m$个未知数的$n + 1$个线性方程。设$t$是使$\lambda_i - t \beta_i \ge 0$对所有$i$都成立的最大数。它存在，因为某个$\beta_i$为正。那么$\lambda_i - t \beta_i$中的一个数等于$0$，而$0$是更少点的凸组合。这与$m$的选取矛盾。

3. 因为 $\sum_i \lambda_i x_i = 0$，
$$ \sum_i \lambda_i |x_i - x_k|^2 = \sum_i \lambda_i \big( 2 \varrho^2 - 2 x_i \cdot x_k \big) = 2 \varrho^2 . $$
含$i = k$的项是$0$，其余各项都不超过$\lambda_i$。所以$2 \varrho^2 \le 1 - \lambda_k$。对$k = 1, \dots, m$求和得$2 m \varrho^2 \le m - 1$。因此
$$ \varrho^2 \le \frac{m - 1}{2m} = \frac12 - \frac{1}{2m} \le \frac12 - \frac{1}{2(n + 1)} = \frac{n}{2n + 2} . $$

4. 设$x_1, \dots, x_{n+1}$为边长为$1$的正单纯形的顶点，例如$\mathbb{R}^{n+1}$的超平面$\sum_i y_i = \frac{1}{\sqrt2}$中的点$\frac{1}{\sqrt2} e_i$。设它的中心为$0$，于是对所有$i$有$\sum_i x_i = 0$和$|x_i| = \varrho$。第3部分的和中取$\lambda_i = \frac{1}{n+1}$，现在得到$\frac{n}{n+1} = 2 \varrho^2$，即$\varrho^2 = \frac{n}{2n+2}$。对每个$z \in \mathbb{R}^n$
$$ \sum_i |x_i - z|^2 = (n + 1) ( \varrho^2 + |z|^2 ) , $$
所以某个顶点到$z$的距离至少为$\varrho$。半径更小的球不能包含这个单纯形。
:::

::: solution exr:hcov-isodiametric-equality
当$n = 1$时，集合$K$是一个长度为$2$的区间。它是一个球。设$n \ge 2$。

1. $K$是紧致且凸的，$K^s$是单位球。因此，当$|x| \le 1$时，集合$K_x$是长度为$2H(x)$的线段，由从$c(x) - H(x)$到$c(x) + H(x)$的数组成。点$x + (c(x) + H(x)) e$和$-x + (c(-x) - H(x)) e$属于$K$。由$D = c(x) - c(-x)$，它们的距离给出
$$ 4 |x|^2 + (D + 2H(x))^2 \le 4 , \quad \text{so} \quad (D + 2H(x))^2 \le 4H(x)^2 \quad \text{and} \quad D \le 0 . $$
把$x$换成$-x$，得到$-D \le 0$。所以$D = 0$。

2. 设$H = H(x)$，$H' = H(z)$，且$D = c(x) - c(z)$。我们可以假设$D \ge 0$。点$x + (c(x) + H) e$和$-z + (c(-z) - H') e$属于$K$，且$c(-z) = c(z)$。所以$|x + z|^2 + (D + H + H')^2 \le 4$。因为$|x + z|^2 = 2|x|^2 + 2|z|^2 - |x - z|^2$，我们有$4 - |x + z|^2 = 2H^2 + 2H'^2 + |x - z|^2$。因此
$$ 2D (H + H') \le D^2 + 2D (H + H') \le 2H^2 + 2H'^2 - (H + H')^2 + |x - z|^2 = (H - H')^2 + |x - z|^2 . $$
在球$\{ |x| \le \rho \}$上，当$\rho < 1$时，函数$H$是Lipschitz的，并且至少为$\sqrt{1 - \rho^2} > 0$。因此存在一个数$M$，使$|c(x) - c(z)| \le M |x - z|^2$在这个球上成立。把从$x$到$z$的线段分成$k$等份。那么对$k \to \infty$有$|c(x) - c(z)| \le k M (|x - z| / k)^2 \to 0$。所以，对$|x| < 1$，$c$是常数$c_0$。

因此，$K$包含满足$|x| < 1$且$|t - c_0| \le H(x)$的点$x + te$。因为$K$是闭集，它包含以$c_0 e$为中心的闭单位球。假设$K$有一个点$y$在这个球外。球上与$y$相对的点到$y$的距离大于$2$，这与$\operatorname{diam} K = 2$矛盾。所以$K$就是这个球。

3. 设$K_0 = K$，并设$K_i$是$K_{i-1}$沿方向$e_i$的对称化。所有$K_i$都是紧致的，且$|K_i| = \omega_n$，$\operatorname{diam} K_i \le 2$。它们也都是凸的：如果$A$是凸的，那么$A_{(1 - t) x + t z}$包含$(1 - t) A_x + t A_z$，所以长度$|A_x|$是$x$的凹函数。由@thm:hcov-isodiametric，直径恰好是$2$。

由定理的证明，$K_n$在以$0$为中心的闭单位球内。它是闭集，并且体积达到全体积，所以它就是单位球。如果球内缺少一个点，那么它周围的一个小球也会缺失，这个小球在单位球内占据正体积。

现在倒着推。假设$K_i$是以$w$为中心的闭单位球。因为$K_i$关于$e_i^\perp$的反射是对称的，所以有$w \in e_i^\perp$。平移$-w$与沿方向$e_i$的对称化可交换。所以$K_{i-1} - w$的对称化是以$0$为中心的闭单位球，由第2部分，集合$K_{i-1}$是一个球。经过$n$步，可得$K_0 = K$是一个球。
:::

::: solution exr:hcov-line-density
1. 对于$x \in L$，有$\mu(\overline{B}(x, r)) = 2r$，所以商是$\frac{2}{\omega_s} r^{1 - s}$。当$s < 1$时密度是$0$，当$s = 1$时是$1$，当$s > 1$时是$\infty$。对于$x \notin L$，小球不与$L$相交，所以对每个$s$，密度都是$0$。
2. 当$r \ge a$时，球截出一段长度为$2 \sqrt{r^2 - a^2}$的弦。这条弦比$r$长，当且仅当$4 (r^2 - a^2) > r^2$，也就是$r > \frac{2a}{\sqrt3} = 1.155 \, a$。当$r < a$时，测度为$0$。
:::

::: solution exr:hcov-different-densities
设$\nu = \mu / \mu(C)$。按比例缩放后，每个$k$级区间在测度$\nu$下的测度是$2^{-k}$，且$(3^{-k})^s = 2^{-k}$。我们来证明$q(r) = \nu(\overline{B}(x, r)) / r^s$当$r \to 0$时有不同的上、下极限。$\mu$的密度就是这些极限乘以常数$\mu(C) / \omega_s$。

*端点。*设$x$是$j$级区间的一个端点。由对称性，设它是左端点。在$x$的左侧有一个空隙，长度至少为$3^{-j}$。当$k \ge j$时，半径为$3^{-k}$的球包含从$x$开始的$k$级区间，所以$q(3^{-k}) \ge 1$。当$k > j$时，设$r = 2 \cdot 3^{-k-1}$。这个球包含该$k$级区间的左三分之一，只包含右三分之一中的一个点。它的测度是$2^{-k-1}$，所以
$$ q(r) = \frac{2^{-k-1}}{2^s \cdot 2^{-k-1}} = 2^{-s} = 0.6458 . $$
所以下极限至多为$0.6458$，上极限至少为$1$。

*其他点。* 将$x$写成以$3$为底的小数，只用数码$0$和$2$。因为$x$不是端点，所以各位数码不会保持不变。因此，有无穷多个$k$，使它的第$k + 1$位和第$k + 2$位数码是$02$或$20$。设$I$是包含$x$的第$k$级区间。于是$x$把$I$分成两部分，每部分的长度都不超过$\frac79 \cdot 3^{-k}$。半径为$r = \frac79 \cdot 3^{-k}$的球包含$I$，所以$q(r) \ge (\frac97)^s = 1.172$。

另一方面，紧挨$I$的空隙长度至少为$3^{-k}$。所以当$r < 3^{-k}$时，球不与第$k$级的其他区间相交，并且$q(r) \le 2^{-k} / r^s$。当$r \to 3^{-k}$时，这个量趋于$1$。所以下极限至多为$1$，上极限至少为$1.172$。
:::

::: solution exr:hcov-spherical-segment
1. 设$\ell$为$E$的长度。把$E$分成$m$等份，并取以各段中点为球心、半径为$\frac{\ell}{2m}$的闭球。这些球覆盖$E$，并且$\omega_1 \cdot m \cdot \frac{\ell}{2m} = \ell$。当$m \to \infty$时，直径趋于$0$，所以$\mathcal{S}^1(E) \le \ell$。

对于另一个方向，设集合$U_j$覆盖$E$。每个$E \cap U_j$位于长度至多为$\operatorname{diam} U_j$的闭区间内。覆盖$E$的区间的长度之和至少为$\ell$。因此$\ell \le \mathcal{H}^1(E) \le \mathcal{S}^1(E) \le \ell$。

2. 设$T \colon V \to \mathbb{R}^m$是一个等距映射。用$\mathbb{R}^m$中以$y_j$为球心、半径为$r_j$的球覆盖$T(A)$。那么$\mathbb{R}^n$中以$T^{-1} y_j$为球心、同样半径的球覆盖$A$。所以$\mathcal{S}^m(A) \le \mathcal{S}^m(T(A))$。由$\mathbb{R}^m$中的@thm:hcov-lebesgue可知，右侧等于$\mathcal{H}^m(T(A))$，而这就是$\mathcal{H}^m(A)$，因为$T$是等距映射。结合$\mathcal{H}^m(A) \le \mathcal{S}^m(A)$和@prop:hcov-spherical，得到等号。
:::

::: solution exr:hcov-lost-mass
1. 设$\varphi \in C_c((0, 1))$。它的支撑从某个$a > 0$开始，所以当$\frac1j < a$时，$\int \varphi \, d\mu_j = 0$。在$\Omega$中的极限是$0$。对于$\varphi \in C_c(\mathbb{R})$，数$j \int_0^{1/j} \varphi \, dx$是$\varphi$在$0$附近的平均值，它趋于$\varphi(0)$。在$\mathbb{R}$中的极限是$\delta_0$。质量$1$趋向$\Omega$的边界。
2. 由@prop:hcov-weak-limits的第1部分，取$V = \Omega$，得到$\mu(\Omega) \le \liminf_j \mu_j(\Omega)$。设$\varepsilon > 0$，并取紧集$K$。那么$\mu_j(\Omega) \le \mu_j(K) + \varepsilon$，并且由命题的第2部分可知
$$ \limsup_{j \to \infty} \mu_j(\Omega) \le \limsup_{j \to \infty} \mu_j(K) + \varepsilon \le \mu(K) + \varepsilon \le \mu(\Omega) + \varepsilon . $$
数$\mu(K)$是有限的，所以这些极限都是有限的。令$\varepsilon \to 0$。
:::

::: solution exr:hcov-greedy-random
1. 这个包`examples/N20/covering`有一个随机圆盘生成器。使用起始值$1$时，程序得到以下数字。

| $m$ | $100$ | $1000$ | $10000$ |
| --- | --- | --- | --- |
| 选定的圆盘 | $49$ | $76$ | $74$ |
| 圆族 | $3$ | $6$ | $6$ |

其他初值在$m = 100$时产生$3$个或$4$个圆族，对另外两个较大的数产生$5$个或$6$个圆族。证明中的上界是$81$。只有当没有更大的圆盘覆盖某个圆心时，才会选取半径接近$0$的圆盘，所以选中的小圆盘很少。

2. 所有$m$包含点$0$，因此任意两个圆盘相交。圆盘编号$i$与水平轴的交点为$[0, 2 \cdot 3^{-i}]$。

*最大优先。* 第一个圆盘的中心是$\frac13$，半径是$\frac13$。它包含所有点$3^{-j}$。该程序选择一个圆盘，一个族就足够了。

*最小优先。* 中心$3^{-j}$不在任何编号小于$i > j$的圆盘中，因为$3^{-j} \ge 3 \cdot 3^{-i} > 2 \cdot 3^{-i}$。所以程序选择全部$m$个圆盘，每个圆盘都需要各自的一个圆族。按大小排序正是用来控制圆族数量的上界的。
:::

::: solution exr:hcov-counting
1. $\kappa(B) = 0$只在$B = \varnothing$时成立，并且$\lambda(\varnothing) = 0$。
2. 假设存在这样的$f$。令$B = \{ x \}$，则对每个$x$，都有$f(x) = \int_{\{ x \}} f \, d\kappa = \lambda(\{ x \}) = 0$。因此$f = 0$且$\lambda = 0$，但这是假的。
3. 拉东-尼科迪姆定理要求测度是$\sigma$-有限的。有限计数测度有限的集合，其可数并仍然是可数的，所以$\kappa$在$\mathbb{R}$上不是$\sigma$-有限的。@thm:hcov-differentiation要求测度是拉东测度。但是$\kappa([0, 1]) = \infty$，而$[0, 1]$是紧集。
:::

::: solution exr:hcov-cantor-densities
设$\nu = \mu / \mu(C)$，并设$F(t) = \nu([0, t])$。那么
$$ \frac{\mu(\overline{B}(x, r))}{\omega_s r^s} = \frac{\nu(\overline{B}(x, r))}{(2r)^s} . $$
一个水平区间$k$的长度是$3^{-k}$，其$\nu$测得为$2^{-k} = (3^{-k})^s$。我们用$F(t) \le t^s$表示$0 \le t \le 1$，它是@exr:haus-hausdorff的一部分。

1. 以$x$为球心、半径为$3^{-k}$的球包含$x$的水平为$k$的区间。因此，$r = 3^{-k}$对应的商至少为$2^{-k} / (2^s \cdot 2^{-k}) = 2^{-s}$。在$x = 0$处，对每个$r \le 1$，商都是$F(r) / (2r)^s \le 2^{-s}$。所以$0$处的上密度为$2^{-s}$。

2. 设$x \in C$，$0 < r < \frac13$。设$I$是包含$\overline{B}(x, r) \cap C$的、水平最高的$k$级区间。该集合不止一个点，所以这样的区间存在。把$I$缩放成$[0, 1]$。于是$\nu$乘以因子$2^k$，$r^s$也乘以同一因子$3^{ks} = 2^k$，所以商不变。现在缩放后的球与$[0, \frac13]$和$[\frac23, 1]$中的集合$C$都有交点。由对称性，设$x \le \frac13$，并把缩放后的半径记为$r$。于是$x + r \ge \frac23$，所以$r \ge \frac13$。在右三分之一里，球最多延伸到长度$x + r - \frac23 \le r - \frac13$处。取$v = \min(3r - 1, 1)$可得
$$ \nu(\overline{B}(x, r)) \le \tfrac12 + \tfrac12 F(v) \le \tfrac12 (1 + v^s) \le \Big( \frac{1 + v}{2} \Big)^s \le \Big( \frac{3r}{2} \Big)^s , $$
因为$t^s$是凹函数。所以对所有$r < \frac13$，商至多为$(\frac34)^s = 0.8340$。

3. 设 $m \ge 1$。假设 $x$ 在以 $3$ 为底时，第 $k$ 位之后的各位数字依次为$0$，然后是 $m$ 个$2$。把$x$的水平为 $k$ 的区间$I$缩放到$[0, 1]$上。于是$\frac13 - 3^{-m-1} \le x \le \frac13$。半径为$\frac23$的球包含$[0, \frac13]$，也包含$[\frac23, 1 - 3^{-m-1}]$。它最多漏掉一个测度为$2^{-m-1}$的区间。因此，商至少为
$$ \frac{1 - 2^{-m-1}}{(4/3)^s} = \big( \tfrac34 \big)^s \big( 1 - 2^{-m-1} \big) . $$
$x$的各数字在$\nu$下相互独立，每一位以概率$\frac12$取$0$或$2$。把各位分成长度为$m + 1$的块。一个块是$0$，接着是 $m$ 个$2$，其概率为$2^{-m-1}$。在某一位置之后的各个块都不是这种形式的概率为$\prod (1 - 2^{-m-1}) = 0$。因此，对$\nu$-几乎处处的$x$，都有无穷多个这样的$k$，并且这对所有$m$同时成立。半径$\frac23 \cdot 3^{-k}$趋于$0$。所以对每个$m$，都有$\Theta^{*s}(\mu, x) \ge (\frac34)^s (1 - 2^{-m-1})$；令$m \to \infty$，就得到第2部分中的等号。

4. 由第3部分可知，上密度在$C$的几乎每一个点处为$t = (\frac34)^s$。其余的点对$\mu$和$\mathcal{H}^s$而言构成零测集。因此该定理给出
$$ 0.8340 \cdot \mathcal{H}^s(C) \le \mu(C) \le 2^s \big( \tfrac34 \big)^s \, \mathcal{H}^s(C) = \big( \tfrac32 \big)^s \, \mathcal{H}^s(C) = 1.2915 \cdot \mathcal{H}^s(C) . $$
事实上，$\mu(C) = \mathcal{H}^s(C)$。所以这两个常数都不等于$1$，损失在两个方向上都可能发生。
:::

::: solution exr:hcov-cubes
1. $Q(x, r)$是范数$|x|_\infty = \max_i |x_i|$的闭球。@thm:hcov-besicovitch的证明仅使用以下事实。

- 第1、2、3和第5步使用三角不等式和$|tx| = |t| \, |x|$。在第3步中，点$y_i = 2 x_i / |x_i|$和$z = \rho x_j / |x_j|$对每一个范数都定义明确，且$|x_j - z| = |x_j| - \rho$对每一个范数成立。
- 第2步和第3步利用了一个半径为$r$的球体体积是单位球体的$r^n$倍。立方体的体积是$(2r)^n$。

因此，把$|\cdot|$换成$|\cdot|_\infty$后，证明逐字成立，并再次得到$9^n$。

2. @thm:hcov-fill-radon的证明使用了覆盖定理，并利用了开集内某点附近的小闭球都包含在该集合中的性质。因此，该结论也适用于立方体。@lem:hcov-derivative-bounds和@thm:hcov-differentiation的证明仅使用了填充定理和一般测度论。$\mu$的支持集在立方体与球体情形下是相同的，因为每个立方体包含一个同中心的球，反之亦然。关于博雷尔函数部分的极限也成立：对于$x_k \to x$有$\limsup_k 1_{Q(x_k, r)} \le 1_{Q(x, r)}$。

所以对$\mu$-几乎处处的$x$，极限$D'(x) = \lim_{r \to 0} \nu(Q(x, r)) / \mu(Q(x, r))$存在。由@eq:hcov-decomposition在立方体情形下的结论，$D'$是绝对连续部分$\nu_a$关于$\mu$的密度，$D_\mu \nu$也满足同样的结论。由@thm:radn-radon-nikodym可知，这样的密度在相差一个$\mu$零测集的意义下是唯一的。
:::

::: solution exr:hcov-lean
```lean
import Mathlib.Analysis.SpecialFunctions.Gamma.BohrMollerup
import Mathlib.MeasureTheory.Measure.Hausdorff

open MeasureTheory Measure

theorem square : (μH[2] : Measure (Fin 2 → ℝ)) = volume := by
  have h := hausdorffMeasure_pi_real (ι := Fin 2)
  simpa using h

theorem factor : Real.pi ^ ((2 : ℝ) / 2) / Real.Gamma ((2 : ℝ) / 2 + 1) / 2 ^ (2 : ℝ)
    = Real.pi / 4 := by
  norm_num [Real.Gamma_two]
```

1. Mathlib 中的定理`hausdorffMeasure_pi_real`适用于任意有限索引类型的`ι → ℝ`，此处索引类型有两个元素。距离是$|x_1 - y_1|$与$|x_2 - y_2|$的最大值，其球形为正方形。对于这种距离，直径为$d$的集合包含在一个边长为$d$的正方形内，因此其面积至多为$d^2$。该正方形具有此直径，且正方形可以平铺平面。因此无需出现因子。
2. 当$s = 2$时，左边是$\pi^{s/2} / \Gamma(\frac s2 + 1) / 2^s$，并且$\Gamma(2) = 1$。
:::

::: solution exr:hcov-many-balls
数$\kappa$是有限的，因为以$P$中各点为球心、半径为$\frac12$的球两两不相交，并且都落在一个有界集合内。

1. 取$A = P$，令$\mathcal{F}$由球心在$P$中的闭单位球组成。点$p$不在任何其他球内，因为各距离都大于$1$。所以要覆盖$A$，$\kappa$个球全部需要用到。所有这些球都包含$0$，所以两两不相交的球族至多有一个成员。由此得到$N(n) \ge \kappa$。
2. 设 $|y| = 1$。若对所有 $p \in P$ 都有 $|y - p| > 1$，则 $P \cup \{ y \}$ 将是同类集合中更大的一个。因此存在一个 $p \in P$，满足 $|y - p| \le 1$。若 $\gamma$ 是 $y$ 与 $p$ 之间的夹角，则 $1 \ge |y - p|^2 = 2 - 2 \cos \gamma$。所以 $\cos \gamma \ge \frac12$，且 $\gamma \le 60$ 度。
3. 设$x$属于锥，即$x \cdot p \ge \frac12 |x|$，且设$|x| = t \le 1$。则
$$ \big| x - \tfrac12 p \big|^2 = t^2 - x \cdot p + \tfrac14 \le t^2 - \tfrac t2 + \tfrac14 \le \tfrac34 . $$
最后一步成立，因为凸函数$t^2 - \frac t2$在区间$[0, 1]$两端点处的值$0$和$\frac12$，函数值不超过两者中较大者。因此，单位球的这部分位于以$\frac12 p$为中心、半径为$\frac{\sqrt3}{2}$的球内。由第2部分可知，$\kappa$个圆锥覆盖整个空间。所以，$\kappa$个半径为$\frac{\sqrt3}{2}$的球覆盖了单位球。比较体积可得$\kappa \, (\frac{\sqrt3}{2})^n \ge 1$，因而得到$N(n) \ge \kappa \ge (\frac{2}{\sqrt3})^n$。
:::
