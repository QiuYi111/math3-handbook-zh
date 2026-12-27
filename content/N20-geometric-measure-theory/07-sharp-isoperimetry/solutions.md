---
title: 答案与解法
---

## 自我检测

::: answer chk:isop-opening
1. 它们相等。如果长度乘以$s$，那么$A$和$L^2$都乘以$s^2$。
2. 它证明了除圆盘外没有别的图形是最优的。它还需要额外假设最优图形存在。
3. 一个长为$\ell$、半径为$\varepsilon$的细圆柱，其周长为$2\pi\varepsilon\ell + 2\pi\varepsilon^2$。当$\ell = \frac{1}{\varepsilon}$时，这近似于$2\pi$，且直径趋于$\infty$。
:::

::: answer chk:isop-steiner
1. 在开投影上，每个截面有两个区间，所以$N(z) = 4$。该截面的长度为$v(z) = 4\sqrt{1 - z^2}$。所以$E^s = \{ |t| < 2\sqrt{1 - z^2} \}$是半轴为$1$和$2$的椭圆。其周长为$9.688$，且$P(E) = 4\pi = 12.566$。
2. 两个半径为$1$的圆盘，圆心在轴$\{t = 0\}$上。只有圆盘的高度发生变化。
3. 在上一个估计中：$g = 1_{\{v > 0\}}$必须可积，因此$\int |g - g_\varepsilon| \to 0$。
:::

::: answer chk:isop-inequality
1. 它们全都满足。在边界上有$T \cdot \nu_E = 1$，且$DT = \frac1r I$的对角线元素相等。
2. 对于均匀密度，$S_f$是恒等映射。对于$4xy$，有$f_1(x) = 2x$。所以$S_1 = x^2$和$S_2 = \frac{1}{2x} \int_0^y 4xs \, ds = y^2$。
3. 集合$E$以等号给出。这样的集合存在是已知的，因为球能取等号。
:::

::: answer chk:isop-brunn-minkowski
1. $A + B$是边长为$1 + b$、面积为$(1 + b)^2$的正方形。其平方根是$1 + b = |A|^{1/2} + |B|^{1/2}$，所以取等号。
2. 如果$B$是空集，那么$A + B$是空集，而命题$0 \ge |A|^{1/n}$对$|A| > 0$不成立。
3. $B$的平移必须给出比值$\frac{|B^+|}{|B|} = \theta^+$。该比值从$0$变到$1$，并取遍二者之间的每个值，因为它是连续的。
:::

::: answer chk:isop-sobolev
1. 在$\{u > t\}$上对属于$u$的函数$g$使用Hölder不等式，并对$\{u > t\}$使用等周不等式。两者都必须对几乎每个$t > 0$取等号。
2. 我们有$\lVert u \rVert_2^2 = 2\pi \int_0^1 (1 - r)^2 r \, dr = \frac\pi6$和$\int |\nabla u| = \pi$。该结论是$0.7236 \le 0.2821 \cdot \pi = 0.8862$。
3. 不对。左边是$(2 |B|)^{(n-1)/n}$，右边是$\frac{2 P(B)}{n \omega_n^{1/n}} = 2 |B|^{(n-1)/n}$。
:::

::: answer chk:isop-rearrangement
1. $u^* = 1_{A^*} + 1_{B^*}$，其中$A^*$和$B^*$是以$0$为中心的开球，体积分别为$|A|$和$|B|$。
2. 它们全都满足。水平集是球面，$|\nabla u|$在球面上为常数，且$\nabla u \ne 0$在$\{u > 0\}$上几乎处处成立。
3. 如果一个集合缩放$2$倍，则特征值除以$4$。所以$\lambda_1(U) \ge \frac{\pi j_{0,1}^2}{4} = 4.54$。
:::

::: answer chk:isop-first-variation
1. 我们有$\operatorname{div}_E X = n - 1$和$X \cdot \nu_E = r$。导数是$(n - 1) P(B(0, r))$和$r P(B(0, r)) = n |B(0, r)|$。这与$P(B(0, (1 + t) r)) = (1 + t)^{n-1} P(B(0, r))$一致。
2. 不对。在外圆上$H = \frac12$，在内圆上，圆环的外法向量指向$0$，所以$H = -1$。
3. 在第一个球的中心$a$附近取$X = x - a$，在第二个球的中心$b$附近取$X = -\mu (x - b)$。对于平面上的$2\pi = \mu \cdot 8\pi$，体积不变，所以$\mu = \frac14$。周长的导数为$2\pi - \frac14 \cdot 4\pi = \pi \ne 0$。在$\mathbb{R}^n$中，同样的情况适用于$\mu = 2^{-n}$，其导数为$(n - 1) n \omega_n (1 - \frac12)$。
:::

::: answer chk:isop-neighbors
1. $W$是圆盘$B(0, 2)$，且$P_f(W) = 2 \cdot 4\pi = 8\pi$。
2. 在@prop:isop-functions中，Knothe映射必须在目标上有逆映射。对于等式它给出$P(W) < \infty$。
3. 面积相等，所以图形是对称的，且$r_1 = r_2$。那么$\frac{1}{r_3} = 0$，墙是一条线段。
:::

::: answer chk:isop-computing
1. 截面长度为$x$当$0 \le x \le 1$，为$2 - x$当$1 \le x \le 2$。于是得到顶点为$(0, 0), (1, -\frac12), (2, 0), (1, \frac12)$的菱形。周长从$2 + 2\sqrt2 = 4.828$降到$2\sqrt5 = 4.472$。
2. @thm:isop-steiner说明周长不增加。翻转不会改变它。
3. 多边形缩放$2$倍，所以特征值除以$4$。由此得$\frac{18.59}{4} = 4.65$。
:::

## 练习题

::: solution exr:isop-rectangle
当$A = ab$且$L = 2(a + b)$时，这个数为$\frac{\pi ab}{(a + b)^2}$。当$b \to 0$时，它趋于$0$。当$a = b$时，它是$\frac\pi4 = 0.785$。
:::

::: solution exr:isop-best-rectangle
我们有$\sqrt{ab} \le \frac{a + b}{2} = \frac L4$，所以$A = ab \le \frac{L^2}{16}$。仅当$a = b$时取等号。因此边长为$\frac L4$的正方形最优。
:::

::: solution exr:isop-parallelogram
高度为$y \in (0, h)$的截面是一个长度为$b$的区间。所以新集合（至多差一个零测集）是矩形$\{ |x| < \frac b2, \ 0 < y < h \}$。如果$s \ne 0$，那么周长从$2b + 2h\sqrt{1 + s^2}$降到$2b + 2h$。这些截面原本就是区间。所以@thm:isop-steiner中的最后一个条件不足以保证取等号。
:::

::: solution exr:isop-segments
$A + B = \{ sp + tq : 0 \le s, t \le 1 \}$是$p$和$q$张成的平行四边形。它的面积是$|\det(p, q)|$。定理只说明$|A + B| \ge 0$，因为$|A| = |B| = 0$。所以和可能远大于该上界。
:::

::: solution exr:isop-wirtinger
速度为$1$，所以$2\pi = \int (x'^2 + y'^2)$。因此
$$ 2\pi - 2\mathcal{A} = \int \big( x'^2 + y'^2 - 2xy' \big) \, d\theta = \int (x'^2 - x^2) \, d\theta + \int (y' - x)^2 \, d\theta . $$
第一个积分至少为$0$。这是因为由@thm:fwrk-wirtinger以及$x$的均值为$0$。

设一条简单闭曲线的长度为$L$。把它缩放成长度$2\pi$，用速度$1$参数化，并平移使得$\int x = 0$。由Green公式，对曲线的两个方向之一，$\mathcal{A}$是面积。所以$2A \le 2\pi$，当$L = 2\pi$时这就是$4\pi A \le L^2$。这一形式在缩放下不变。

取等号时两个积分都为$0$。由Wirtinger不等式的等号情形，$x = a \cos \theta + b \sin \theta$。那么$y' = x$给出$y = a \sin \theta - b \cos \theta + c$。这是圆心为$(0, c)$的圆。其半径为$1$，因为长度为$2\pi$。
:::

::: solution exr:isop-constants
对于$n = 2$，比值是$\frac{2\sqrt\pi}{2\sqrt2} = \sqrt{\pi/2} = 1.2533$。对于$n = 3$，我们有$\kappa_3 = 3 \big( \frac{4\pi}{3} \big)^{1/3} = 4.8360$，比值是$\frac{4.8360}{3.4641} = 1.3960$。一般地，$\omega_n = \frac{\pi^{n/2}}{\Gamma(\frac n2 + 1)}$。由斯特林公式可知，$\Gamma \big( \frac n2 + 1 \big)^{1/n}$除以$\sqrt{\frac{n}{2e}}$趋近于$1$。所以
$$ \frac{\kappa_n}{2\sqrt n} = \frac{\sqrt n}{2} \, \omega_n^{1/n} \to \frac{\sqrt n}{2} \cdot \sqrt{\frac{2\pi e}{n}} = \frac{\sqrt{2\pi e}}{2} = 2.0664 . $$
所以，N11 的简单证明最多只损失一个有界因子，该因子在所有维度中均保持有界。
:::

::: solution exr:isop-concave
设$K_t \subset \mathbb{R}^{n-1}$为高度$t$处的截面，且$K_s$与$K_t$均非空。因为$K$是凸的，所以$(1 - \lambda) K_s + \lambda K_t \subset K_{(1 - \lambda) s + \lambda t}$对$0 < \lambda < 1$成立。由@thm:isop-brunn-minkowski中的$\mathbb{R}^{n-1}$及体积的缩放关系
$$ v \big( (1 - \lambda) s + \lambda t \big)^{1/(n-1)} \ge (1 - \lambda) v(s)^{1/(n-1)} + \lambda v(t)^{1/(n-1)} . $$
:::

::: solution exr:isop-box
与$e_i$垂直的两个面每个面积为$\frac{|E|}{a_i}$。因此由@prop:lag-am-gm
$$ P(E) = 2 |E| \sum_i \frac{1}{a_i} \ge 2n |E| \Big( \prod_i \frac{1}{a_i} \Big)^{1/n} = 2n |E|^{(n-1)/n} . $$
只有当所有边相等时才成立，即为立方体。单位球包含在一个边长为$2$的立方体中。因此$\omega_n \le 2^n$和$\kappa_n = n \omega_n^{1/n} \le 2n$。盒子的界限比所有集合的界限更强。
:::

::: solution exr:isop-extremal
*函数 $w = |u|$.* 设 $p = \frac{n}{n-1}$。@thm:isop-sobolev的证明显示 $\lVert w \rVert_p \le \frac{1}{\kappa_n} |Dw|(\mathbb{R}^n) \le \frac{1}{\kappa_n} |Du|(\mathbb{R}^n)$，因此两步中均成立等式。在 @eq:isop-layers中取 $g = w^{p-1} / \lVert w \rVert_p^{p-1}$。第一项是 $\lVert w \rVert_p$，最后一项是同一个数。所以对于几乎每一个 $t > 0$，集合 $A_t = \{w > t\}$有
$$ \int_{A_t} g \, dx = |A_t|^{1/p} \qquad \text{and} \qquad P(A_t) = \kappa_n |A_t|^{(n-1)/n} . $$
固定这样一个 $t$ 与 $|A_t| > 0$。第一个方程是 Hölder 不等式中关于 $1_{A_t}$ 和 $g$ 的等式。由 @thm:lsp-holder 知，$g^n$ 几乎处处是 $1_{A_t}$ 的倍数。因此，$w$ 在 $A_t$ 上取值为 $c > 0$，其余地方为 $0$。第二个方程与 @thm:isop-equality 一起表明，$A_t$ 是一个球，几乎处处等于 $B$。

*符号。* 所以 $u = c (1_{A^+} - 1_{A^-})$ 对不相交的集合 $A^\pm$ 和 $|(A^+ \cup A^-) \Delta B| = 0$ 成立。由 @thm:fper-coarea 得到 $|Du|(\mathbb{R}^n) = c P(A^+) + c P(A^-)$。当 @thm:isop-inequality 时，对 $u$ 的等式成立。
$$ \big( |A^+| + |A^-| \big)^{1/p} \ge |A^+|^{1/p} + |A^-|^{1/p} . $$
对于$a, b > 0$和$p > 1$我们有$(a + b)^{1/p} < a^{1/p} + b^{1/p}$。因此，两个集合中的一个为零集，且$u = \pm c \, 1_B$几乎处处成立。
:::

::: solution exr:isop-lp
由分层积分公式 $\int |u|^p = \int_0^\infty p t^{p-1} |\{|u| > t\}| \, dt$。函数 $u^*$的超水平集的测度相同，因此范数相等。

对于第二个命题，我们可以取$u, v \ge 0$，因为$\big| |u| - |v| \big| \le |u - v|$。首先令$p > 1$。对于数字$a, b \ge 0$
$$ \big( (a - b)^+ \big)^p = p (p - 1) \int_0^\infty \int_0^\infty \tau^{p-2} \, 1_{\{ a > s + \tau, \ b \le s \}} \, ds \, d\tau . $$
确实，对于$a > b$和$\tau < a - b$，集合$s$是一个长度为$a - b - \tau$的区间，且$\int_0^c \tau^{p-2} (c - \tau) \, d\tau = \frac{c^p}{p(p-1)}$。设$A = \{u > s + \tau\}$和$B = \{v > s\}$。则
$$ |\{ u > s + \tau, \ v \le s \}| = |A| - |A \cap B| \ge |A| - \min(|A|, |B|) = |\{ u^* > s + \tau, \ v^* \le s \}| . $$
最后一步成立，因为$u^*$和$v^*$的超水平集都是围绕$0$的球，因此一个包含另一个。我们进行积分得到$\int ((u^* - v^*)^+)^p \le \int ((u - v)^+)^p$。交换$u$和$v$，并相加。对于$p = 1$，同样使用$(a - b)^+ = \int_0^\infty 1_{\{a > s \ge b\}} \, ds$。
:::

::: solution exr:isop-product
由托内利定理 $\int uv = \int_0^\infty \int_0^\infty |\{u > s\} \cap \{v > t\}| \, ds \, dt$。交集的测度至多为 $\min(|\{u > s\}|, |\{v > t\}|)$。对于 $u^*$ 和 $v^*$，两个集合是围绕 $0$ 的球，因此该最小值等于交集的测度。故得 $\int uv \le \int u^* v^*$。
:::

::: solution exr:isop-rope
将区域关于海岸线反射。该区域与其像合起来的边界长度至多为$2L$，因为海岸线在内部。若该区域的面积为$A$，则@thm:isop-inequality对$n = 2$成立，由此得$4\pi \cdot 2A \le (2L)^2$，所以$A \le \frac{L^2}{2\pi}$。一个以海岸线上某点为中心、半径为$\frac L\pi$的半圆盘的面积为$\frac\pi2 \cdot \frac{L^2}{\pi^2} = \frac{L^2}{2\pi}$。由@thm:isop-equality可知，只有这类半圆盘能取等号。最优区域的面积等于绳子的长度在无海岸线时围成面积的两倍，即$\frac{L^2}{4\pi}$。
:::

::: solution exr:isop-random
种子$1$到$5$的商分别为$0.9944$、$0.9992$、$0.9997$、$0.9990$和$0.9916$。L形多边形本身的数值是$\frac{4\pi \cdot 5}{144} = 0.4363$。

如果我们只使用两条轴，那么在每个方向上走一步后，该集合关于两条轴都对称。它形成一个带$12$个角的加号。在两个方向上的截面都是以中点$0$为中心的区间，因此再多步也不会改变它。周长仍为$12$，比值为$0.4363$。因此，一个在两个方向上都不受步数影响的集合可能远离圆盘。
:::

::: solution exr:isop-wulff-max
$x \cdot \nu < \max(|\nu_1|, |\nu_2|)$对所有$\nu$成立的条件是$|x_1| + |x_2| < 1$。若此条件成立，则$x \cdot \nu \le (|x_1| + |x_2|) \max(|\nu_1|, |\nu_2|)$。反之，取四个方向$\nu = \frac{1}{\sqrt2} (\pm1, \pm1)$。因此$W$是一个角为直角的正方形，面积为$2$。它有四条边长为$\sqrt2$，在这些边上$f = \frac{1}{\sqrt2}$，所以$P_f(W) = 4 = 2|W|$。

@thm:isop-wulff说$P_f(E) \ge 2\sqrt2 \, |E|^{1/2}$。对于单位圆盘$P_f = 8 \int_0^{\pi/4} \cos \theta \, d\theta = 4\sqrt2 = 5.657$，其上界为$2\sqrt{2\pi} = 5.013$。对于边长为$1$且边与坐标轴平行的正方形$P_f = 4$，其上界为$2.828$。对于这个权重，正方形的表现比圆盘差。
:::

::: solution exr:isop-half-space
设$R$为关于$\partial H$的反射，并设$F = E \cup R(E)$，因此$|F| = 2|E|$。我们可以假设$P(E; H) < \infty$。设$X \in C_c^1(\mathbb{R}^n; \mathbb{R}^n)$满足$|X| \le 1$，并设$Y = X + R \circ X \circ R$。$R \circ X \circ R$的散度为$(\operatorname{div} X) \circ R$。因此$\int_F \operatorname{div} X = \int_E \operatorname{div} Y$。我们有$|Y| \le 2$，且$Y_n(x) = X_n(x) - X_n(Rx)$。所以存在一个$C$，它在$H$上满足$|Y_n(x)| \le C x_n$。

对于$\varepsilon > 0$设$\eta_\varepsilon(x) = \min \big( (\frac{x_n}{\varepsilon} - 1)^+, 1 \big)$。在$H$上的场$\eta_\varepsilon Y$在$H$中具有紧支集且是利普希茨的，其长度至多为$2$。所以
$$ 2 P(E; H) \ge \int_E \operatorname{div}(\eta_\varepsilon Y) \, dx = \int_E \eta_\varepsilon \operatorname{div} Y \, dx + \frac1\varepsilon \int_{E \cap \{\varepsilon < x_n < 2\varepsilon\}} Y_n \, dx . $$
在最后一个积分$\frac1\varepsilon |Y_n| \le 2C$中，且$Y$有有界支撑，因此它趋近于$0$随着$\varepsilon$。它前面的积分趋近于$\int_E \operatorname{div} Y = \int_F \operatorname{div} X$。对$X$上的上确界得到$P(F) \le 2 P(E; H)$。随着@thm:isop-inequality
$$ P(E; H) \ge \tfrac12 \kappa_n (2|E|)^{(n-1)/n} = 2^{-1/n} \kappa_n |E|^{(n-1)/n} . $$
对于半球 $E = B(0, r) \cap H$，集合 $F$在零测集意义上是一个球，且 $P(E; H) = \frac12 P(F)$。因此成立等式。
:::

::: solution exr:isop-double-bubble
给每个弧 $\gamma_i$ 从 $p$ 到 $q$ 赋予速度 $1$。令 $\tau_i = \gamma_i'$，令 $N_i$ 为 $\tau_i$ 向左旋转 $90°$，且令 $\gamma_i'' = k_i N_i$。令 $\Gamma_1$ 为左弧，$\Gamma_3$ 为墙，$\Gamma_2$ 为右弧。如果点随场 $X$ 运动，则弧长 $\Gamma_i$ 的导数为 $\int \tau_i \cdot (X \circ \gamma_i)' \, ds$。我们进行分部积分。因此，总长度的导数为
$$ \delta L = \sum_i \big( X(q) \cdot \tau_i(q) - X(p) \cdot \tau_i(p) \big) - \sum_i \int_{\Gamma_i} k_i \, X \cdot N_i \, ds . $$
设$I_i = \int_{\Gamma_i} X \cdot N_i \, ds$。由@eq:isop-volume-variation可知，左区域和右区域的面积的导数分别为$\delta A_1 = I_1 - I_3$和$\delta A_2 = I_3 - I_2$。线性泛函$\delta L$为$0$，其中$\delta A_1$和$\delta A_2$为$0$。因此由线性代数可知，对两个数$\lambda_1, \lambda_2$和所有$X$，有$\delta L = \lambda_1 \, \delta A_1 + \lambda_2 \, \delta A_2$。

*弧段。* 取在$0$附近、位于$p$和$q$之间、且其支撑集只与一条弧相交的场。我们得到$-k_1 = \lambda_1$、$-k_3 = \lambda_2 - \lambda_1$和$-k_2 = -\lambda_2$。因此曲率都是常数，每条弧都是圆的一部分或直线的一部分，且$k_1 + k_2 + k_3 = 0$。

*角的部分。* 现在两边的积分对于每一个 $X$都相等。剩下的部分是 $X(q) \cdot \sum_i \tau_i(q) - X(p) \cdot \sum_i \tau_i(p) = 0$，对所有 $X$成立。因此得到 $\sum_i \tau_i(p) = 0$和$\sum_i \tau_i(q) = 0$。由 $|\tau_1 + \tau_2|^2 = |\tau_3|^2 = 1$可得 $\tau_1 \cdot \tau_2 = -\frac12$，其他对应组也是如此。所以所有角度都是 $120°$。

*半径。* 半径是 $r_i = \frac{1}{|k_i|}$。三个数之和为 $0$，其中有一个数的绝对值等于另两个数的和。在 $p$ 处，墙与从 $p$ 到 $q$ 的线段成角 $\theta$。外侧弧所对的角分别为 $\theta + 120°$ 和 $\theta - 120°$。这三个角都在 $-180°$ 与 $180°$ 之间，因此 $|\theta| < 60°$，且外侧角符号相反。圆弧若从线段左侧开始，则向右弯曲；反之则向左弯曲。所以 $k_1$ 和 $k_2$ 符号相反。设 $r_1 \le r_2$，则 $|k_3| = |k_1| - |k_2|$。这等于 @eq:isop-bubble-radii。
:::

::: solution exr:isop-lean
如果一个因子是$0$，则左边是$0$。否则，对数是凹的，因此$\frac1n \sum_i \log a_i \le \log \big( \frac1n \sum_i a_i \big)$。对两边取指数函数，并乘以$n$。Mathlib 中有加权不等式，我们使用权重为$\frac1n$的版本。

```lean
import Mathlib.Analysis.MeanInequalities

theorem mul_geom_mean_le_sum {ι : Type*} [Fintype ι] [Nonempty ι]
    (a : ι → ℝ) (ha : ∀ i, 0 ≤ a i) :
    Fintype.card ι * (∏ i, a i) ^ (1 / (Fintype.card ι : ℝ)) ≤ ∑ i, a i := by
  have hn : (0 : ℝ) < Fintype.card ι := by exact_mod_cast Fintype.card_pos
  have h := Real.geom_mean_le_arith_mean_weighted Finset.univ
    (fun _ => 1 / (Fintype.card ι : ℝ)) a (fun _ _ => by positivity)
    (by simp [hn.ne']) (fun i _ => ha i)
  rw [Real.finsetProd_rpow _ _ (fun i _ => ha i), ← Finset.mul_sum] at h
  calc Fintype.card ι * (∏ i, a i) ^ (1 / (Fintype.card ι : ℝ))
      ≤ Fintype.card ι * (1 / (Fintype.card ι : ℝ) * ∑ i, a i) :=
        mul_le_mul_of_nonneg_left h hn.le
    _ = ∑ i, a i := by field_simp
```
:::

::: solution exr:isop-fuglede
设 $a = \int_0^{2\pi} u^2 \, d\theta$ 和 $b = \int_0^{2\pi} u'^2 \, d\theta$。写出 $u = \sum_k c_k e^{ik\theta}$，所以 $a = 2\pi \sum_k |c_k|^2$ 和 $b = 2\pi \sum_k k^2 |c_k|^2$。因为 $|u| \le \frac1{10}$，我们有 $a \le \frac{2\pi}{100}$。

*第一步：系数$c_0$和$c_{\pm1}$都很小。* 面积是$\frac12 \int (1 + u)^2 = \pi$，所以$\int u = -\frac a2$和$2\pi |c_0|^2 = \frac{a^2}{8\pi} \le 0.0025 \, a$。质心是$0$，所以$\int (1 + u)^3 e^{-i\theta} \, d\theta = 0$。这得到$3 \int u e^{-i\theta} = -\int (3u^2 + u^3) e^{-i\theta}$，并
$$ 2\pi |c_1| \le \int \Big( u^2 + \frac{|u|^3}{3} \Big) \, d\theta \le \frac{31}{30} \, a , \qquad 2\pi \big( |c_1|^2 + |c_{-1}|^2 \big) \le \frac1\pi \Big( \frac{31}{30} \Big)^2 a^2 \le 0.0214 \, a . $$

*第二步：$a$小于约$\frac b4$。* 其他系数满足$k^2 \ge 4$。因此$b \ge 4 (1 - 0.0025 - 0.0214) \, a \ge 3.9 \, a$。

*第3步：长度。* 当$x \ge 0$时，我们有$\sqrt{1 + x} \ge 1 + \frac x2 - \frac{x^2}{8}$。由$\rho = 1 + u$、$0.9 \le \rho \le 1.1$和$u'^2 \le 0.01$
$$ \sqrt{\rho^2 + u'^2} \ge \rho + \frac{u'^2}{2\rho} - \frac{u'^4}{8 \rho^3} \ge 1 + u + \Big( \frac{1}{2.2} - \frac{0.01}{8 \cdot 0.9^3} \Big) u'^2 \ge 1 + u + 0.452 \, u'^2 . $$
积分并利用$\int u = -\frac a2 \ge -\frac{b}{7.8}$，得$P(E) - 2\pi \ge \big( 0.452 - \frac{1}{7.8} \big) b \ge 0.32 \, b \ge \frac b4$。

*第4步：差集的面积。* 我们有
$$ |E \Delta D| = \int_0^{2\pi} \Big| u + \frac{u^2}{2} \Big| \, d\theta \le 1.05 \int_0^{2\pi} |u| \, d\theta \le 1.05 \sqrt{2\pi a} . $$
因此$|E \Delta D|^2 \le 6.93 \, a \le \frac{6.93}{3.9} \, b \le 1.78 \, b \le \frac{1.78}{0.32} (P(E) - 2\pi) \le 8 \, (P(E) - 2\pi)$。
:::
