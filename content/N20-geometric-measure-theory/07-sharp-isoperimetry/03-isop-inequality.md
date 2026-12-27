---
title: 该定理
---

格罗莫夫找到了一个证明，需要从集合到球的映射以及散度定理。这个映射正是克诺特 1957 年为凸体所用的映射@knothe1957。文献@fusco2015第 5.1 节给出了使用另一映射的变体。

思路如下。设$T$将$E$映到单位球，使所有体积都乘以同一个数$\det DT = \frac{\omega_n}{|E|}$。假设$DT$是三角矩阵，且对角元为正。散度是这些对角元之和，行列式是它们的乘积。所以均值不等式给出$\operatorname{div} T \ge n (\det DT)^{1/n}$。由于$|T| \le 1$，散度定理给出
$$ P(E) \ge \int_{\partial^*E} T \cdot \nu_E \, d\mathcal{H}^{n-1} = \int_E \operatorname{div} T \, dx \ge n \Big( \frac{\omega_n}{|E|} \Big)^{1/n} |E| = n \omega_n^{1/n} |E|^{(n-1)/n} . $$ {#eq:isop-formal}
中间步骤存在缺口：一个集合的三角映射未必连续。我们将用属于$C^1$类的函数代替集合，最后再回到集合本身。

## 三角映射

::: definition def:isop-knothe (克诺特映射)
设$f$是$\mathbb{R}^n$上的概率密度，并设$f_k(x_1, \dots, x_k)$是它对变量$x_{k+1}, \dots, x_n$积分后的函数。所以$f_n = f$，且令$f_0 = 1$。在$f_{k-1} > 0$处，令
$$ S_k(x) = \frac{1}{f_{k-1}(x_1, \dots, x_{k-1})} \int_{-\infty}^{x_k} f_k(x_1, \dots, x_{k-1}, s) \, ds , \qquad S_f = (S_1, \dots, S_n) . $$ {#eq:isop-knothe}
如果$g$是另一个密度，那么从$f$到$g$的**克诺特映射**是$\{f > 0\}$上的映射$T$，满足$S_g \circ T = S_f$——若这样的映射恰好存在一个。
:::

数$S_k$只依赖于$x_1, \dots, x_k$。它是在固定$x_1, \dots, x_{k-1}$的直线上，位于$x_k$左侧的那部分质量。

::: lemma lem:isop-knothe (立方体的映射)
设$f \in C_c^1(\mathbb{R}^n)$，且$f \ge 0$、$\int f = 1$，并设$\Omega = \{f > 0\}$。则$S_f \colon \Omega \to (0, 1)^n$属于$C^1$类。它的导数是下三角矩阵，对角元为正，且$\det DS_f = f$。若$\Omega$是凸集，则$S_f$是到$(0, 1)^n$的双射，其逆属于$C^1$类。
:::

::: proof
我们可以在积分号下求导，所以$f_k \in C_c^1(\mathbb{R}^k)$。对$x \in \Omega$，函数$f$在$x$附近为正，因此$f_k(x_1, \dots, x_k) > 0$。故$S_k$在$\Omega$上属于$C^1$类。函数$s \mapsto f_k(x_1, \dots, x_{k-1}, s)$的积分是$f_{k-1}(x_1, \dots, x_{k-1})$，且在$x_k$附近为正。所以$0 < S_k < 1$。有$\partial_k S_k = \frac{f_k}{f_{k-1}} > 0$，且对$j > k$有$\partial_j S_k = 0$。对角元的乘积是$\frac{f_n}{f_0} = f$。

设$\Omega$是凸集。集合$\{f_k > 0\}$是$\Omega$到前$k$个坐标的投影，因此是开凸集。固定$q \in (0, 1)^n$，并假设已找到$x_1, \dots, x_{k-1}$满足$f_{k-1}(x_1, \dots, x_{k-1}) > 0$。使$f_k(x_1, \dots, x_{k-1}, s) > 0$成立的数$s$构成一个开区间，$S_k$在其上从$0$严格增加到$1$。因此恰有一个$x_k$在该区间内给出值$q_k$。经过$n$步，得到唯一的$x \in \Omega$满足$S_f(x) = q$。由@thm:bder-inverse-function，其逆属于$C^1$类。
:::

::: example ex:isop-knothe (从三角形到正方形)
设$f = 2$在三角形$\Omega = \{0 < y < x < 1\}$上，$f = 0$在别处。则$f_1(x) = 2x$在$(0, 1)$上。所以$S_1 = \int_0^x 2s \, ds = x^2$和$S_2 = \frac{1}{2x} \int_0^y 2 \, ds = \frac yx$。到单位正方形均匀密度的克诺特映射为
$$ T(x, y) = \Big( x^2, \ \frac yx \Big) , \qquad DT = \begin{pmatrix} 2x & 0 \\ -y/x^2 & 1/x \end{pmatrix} , \qquad \det DT = 2 . $$ {#eq:isop-triangle-map}
逆映射是$(p, q) \mapsto (\sqrt p, q \sqrt p)$。散度$2x + \frac1x$至少为$2\sqrt2 = 2 (\det DT)^{1/2}$，仅当$x = \frac{1}{\sqrt2}$时取等。在顶点$0$处，映射没有极限：满足$0 < c < 1$的点$(x, cx)$映到$(x^2, c)$，因此趋于$(0, c)$。如@fig:isop-knothe所示，正方形的整个左侧都对应这个顶点。映射有界，但其导数无界。
:::

::: figure fig:isop-knothe {fig=n20-isop-knothe width=0.95}
@ex:isop-knothe的克诺特映射。(a) 三角形中的曲线：竖直线段和从顶点出发的射线。(b) 它们的像是正方形中的网格线。图(a)中所有小格面积相同。
:::

对于有跳跃的集合，该映射本身也会跳跃。设$E = ((0, 1] \times (0, 1)) \cup ((1, 2) \times (0, 2))$具有恒定密度。在$x$上的截面，当$x \le 1$时长度为$1$，当$x > 1$时长度为$2$。因此左侧$S_2 = y$，右侧$S_2 = \frac y2$，而$S_f$在两部分之间的线段上不连续。

## 函数的不等式

下一个命题中，用的是一个开凸集$K$，而非球体。第7.8节将其用于除球体以外的其他集合。设$h_K(y) = \sup_{x \in K} x \cdot y$为$K$的*支撑函数*。对于单位球，其为$|y|$。

::: proposition prop:isop-functions (函数的不等式)
设$K \subset \mathbb{R}^n$为开、有界且凸的区域，且满足$0 \in K$。设$u \in C_c^1(\mathbb{R}^n)$满足$u \ge 0$，且设$p = \frac{n}{n-1}$。则
$$ n |K|^{1/n} \, \lVert u \rVert_p \le \int_{\mathbb{R}^n} h_K(-\nabla u) \, dx . $$ {#eq:isop-functions}
:::

::: proof
若将$cu$与$c > 0$相乘，两边同乘以$c$；且当$u = 0$时，该命题成立。因此设$\int u^p = 1$。

*第1步：密度。* 因为$p > 1$，函数$f = u^p$属于$C_c^1(\mathbb{R}^n)$，且$\int f = 1$。设$\Omega = \{u > 0\}$。设$0 < \delta < 1$。我们构造密度$g \in C_c^1(\mathbb{R}^n)$，满足$\{g > 0\} = K$和$g \le \frac{1 + \delta}{|K|}$。设$K_1 \subset K_2 \subset \cdots$为紧集，其并集为$K$，并设$\zeta_j \in C_c^\infty(K)$满足$0 \le \zeta_j \le 1$，且在$K_j$上$\zeta_j = 1$。取$c_j > 0$满足$\sum_j c_j = 1$和$\sum_j c_j \sup |\nabla \zeta_j| < \infty$。则$G = \sum_j c_j \zeta_j$是$C^1$类，$0 \le G \le 1$，且恰在$K$上$G > 0$。我们选取$c_1$靠近$1$、$|K_1|$靠近$|K|$，使得$\int G \ge c_1 |K_1| \ge \frac{|K|}{1 + \delta}$。设$g = G / \int G$。

*第2步：映射。* 由@lem:isop-knothe，Knothe映射$T = S_g^{-1} \circ S_f \colon \Omega \to K$属于$C^1$类。其导数是下三角矩阵的乘积，对角线为正，因此也具有这种形式。由$S_g \circ T = S_f$得到$g(T) \det DT = f$。因此
$$ \det DT \ge \frac{|K|}{1 + \delta} \, u^p , \qquad \operatorname{div} T \ge n (\det DT)^{1/n} \ge n \Big( \frac{|K|}{1 + \delta} \Big)^{1/n} u^{p/n} . $$ {#eq:isop-divergence-bound}
这里@prop:lag-am-gm用于$n$的对角线元素。

*第3步：积分。* 设$\varepsilon > 0$。场$(u - \varepsilon)^+ \, T$经$0$延拓后是利普希茨的。其支撑在紧集$\{u \ge \varepsilon\} \subset \Omega$内。因此其散度的积分为$0$，且
$$ \int (u - \varepsilon)^+ \operatorname{div} T \, dx = \int_{\{u > \varepsilon\}} T \cdot (-\nabla u) \, dx \le \int h_K(-\nabla u) \, dx , $$
因为$T(x) \in K$和$h_K \ge 0$。我们代入@eq:isop-divergence-bound，并令$\varepsilon \to 0$。由$1 + \frac pn = p$，单调收敛定理给出
$$ n \Big( \frac{|K|}{1 + \delta} \Big)^{1/n} \int u^p \, dx \le \int h_K(-\nabla u) \, dx . $$
设 $\delta \to 0$。
:::

::: theorem thm:isop-inequality (等周不等式)
设$E \subset \mathbb{R}^n$可测，且$|E| < \infty$成立。则
$$ P(E) \ge n \omega_n^{1/n} \, |E|^{(n-1)/n} . $$ {#eq:isop-inequality}
对于一个球而言，存在相等关系。
:::

::: proof
可以假设$P(E) < \infty$。@cor:fper-smooth-sets的证明给出取值在$[0, 1]$中的函数$w_j \in C_c^\infty(\mathbb{R}^n)$，满足$\int |w_j - 1_E| \to 0$和$\limsup_j \int |\nabla w_j| \le P(E)$。对于单位球$K$，@eq:isop-functions给出$n \omega_n^{1/n} \lVert w_j \rVert_p \le \int |\nabla w_j|$。存在子列$w_j \to 1_E$几乎处处成立。因此由Fatou引理得$n \omega_n^{1/n} |E|^{1/p} \le P(E)$。对于半径为$r$的球，两边均为$n \omega_n r^{n-1}$。
:::

这是**锐利的等周不等式**。“锐利”表示无法使用更大的常数。

## 取等号的集合

::: theorem thm:isop-equality (只有球)
设$E \subset \mathbb{R}^n$可测，且满足$0 < |E| < \infty$，并在@eq:isop-inequality中取等号。则存在一个球$B$，使得$|E \Delta B| = 0$成立。
:::

这个想法归功于德吉奥吉：对称化无法使$E$更好，因此@thm:isop-steiner等号成立的情况在每个方向上都成立。@fig:isop-equality展示了一个在某一方向上截面为最优，但仍不是最佳的集合。

::: figure fig:isop-equality {fig=n20-isop-equality width=0.95}
(a) 单位圆及其竖直弦和弦的中点。 (b) 一组弦长度相同，但中点位于曲线 $y = 0.35 \sin 2x$ 上的集合。两组的面积相等，第二组的周长更大。
:::

::: proof
*第1步：区间。* 设$E^s$为$E$在某方向上的对称化。由关于$E^s$的@thm:isop-steiner和@eq:isop-inequality，有$P(E^s) \le P(E) \le P(E^s)$。因此，在每个方向上，$E$的几乎每条截面都是区间，除一个零测集外。

*第2步：凸性。* 设$E$为博雷尔集，固定$0 < s < 1$。我们断言
$$ (1 - s) x + s y \in E \qquad \text{for almost every } (x, y) \in E \times E . $$ {#eq:isop-almost-convex}
设$M$为$E \times E$中使该命题不成立的数对集合。用极坐标写出$y = x + \rho \theta$（@thm:cvar-polar），并应用Tonelli定理。只需证明：对每个方向$\theta$，该方向上几乎每条直线上，属于$M$的数对$(a, b) \in \mathbb{R}^2$构成零测集。设该直线上的截面除零测集外为区间$J$。则其内几乎每个点对都在$J \times J$中，所以$(1 - s) a + s b \in J$。点落在零测集$J \setminus E$中的数对构成零测集。这就证明了@eq:isop-almost-convex。

现设$x_0, y_0$是$E$的密度$1$点，且$c = (1 - s) x_0 + s y_0$。对$h, k \in B(0, r)$，令
$$ x = x_0 + h - s k , \qquad y = y_0 + h + (1 - s) k , \qquad \text{so} \quad (1 - s) x + s y = c + h . $$
线性映射$(h, k) \mapsto (x - x_0, y - y_0)$的行列式为$1$。因此，对几乎每个满足$c + h \notin E$的数对$(h, k)$，有$x \notin E$或$y \notin E$。对固定的$k$，满足$x \notin E$的$h$的测度至多为$|B(x_0, 2r) \setminus E| = o(r^n)$，对$y$同样如此。因此
$$ |B(c, r) \setminus E| \cdot |B(0, r)| \le o(r^n) \cdot |B(0, r)| , $$
且$c$是密度$1$点。因此$E^{(1)}$是凸集，由@thm:ldiff-density得$|E \Delta E^{(1)}| = 0$。

正测度的凸集不包含于任何超平面内，因此有内点。设$K$为$E^{(1)}$的内部。若$B(q, r) \subset K$，则对$\lambda > 1$，$K$的闭包包含于$q + \lambda (K - q)$。因此$|\partial K| = 0$且$|E \Delta K| = 0$。集合$K$有界：由$B(q, r)$和一点$x$，它包含二者的凸包，其体积至少为$\frac{\omega_{n-1}}{n} r^{n-1} |x - q|$。

*第3步：每个方向上的对称性。* 考虑方向 $e_n$。存在一个有界开凸集 $D \subset \mathbb{R}^{n-1}$ 以及定义在 $D$ 上的函数 $a < b$，
$$ K = \{ (z, t) : z \in D, \ a(z) < t < b(z) \} , $$ {#eq:isop-two-functions}
其中$a$是凸函数，$b$是凹函数。它们有界。具有$|a| \le m$的凸函数，在距离$\partial D$超过$r$的点处，斜率最多为$\frac{2m}{r}$，因为我们可以将一条弦延长长度$r$。因此$a$和$b$在局部上满足利普希茨条件。令$v = b - a$在$D$上成立，其余地方为$v = 0$。

设$D'$是$D$中的开凸集，且闭包为紧集。在其上$a$和$b$都是利普希茨的，且可在两个图形附近使用@exr:fper-graph。现令$D'$增大到$D$。得到$P(K; D \times \mathbb{R}) = \int_D \big( \sqrt{1 + |\nabla a|^2} + \sqrt{1 + |\nabla b|^2} \big) \, dz$。由@lem:isop-sections，对每个开集$W \supset \partial D$有$P(K; W \times \mathbb{R}) \ge |Dv|(\partial D)$。若这些集合$W$递减到$\partial D$，则得到$P(K; \partial D \times \mathbb{R}) \ge |Dv|(\partial D)$。该引理的第2部分给出$K^s$的界。边界$\partial D$是零测集，在$D$上测度$Dv$的密度为$\nabla v$。因此
$$ P(K^s) \le \int_D \sqrt{4 + |\nabla v|^2} \, dz + |Dv|(\partial D) . $$
由于 $P(K^s) = P(K)$，我们得到
$$ \int_D \Big( \sqrt{1 + |\nabla a|^2} + \sqrt{1 + |\nabla b|^2} - \sqrt{4 + |\nabla b - \nabla a|^2} \Big) \, dz \le 0 . $$ {#eq:isop-strict}
向量$(1, -\nabla a)$与$(1, \nabla b)$之和为$(2, \nabla b - \nabla a)$。由三角不等式，被积函数至少为$0$。仅当两向量平行时它才等于$0$，即满足$-\nabla a = \nabla b$时。因此$\nabla(a + b) = 0$在$D$上几乎处处成立。由@prop:esb-constant，$a + b$是常数$2c$，且$K$关于超平面$\{t = c\}$对称。

*第4步：球。* 对每个方向$\theta$，集合$K$关于垂直于$\theta$的超平面对称。该超平面过$K$的质心。把质心放在$0$。因此，过$0$的每个超平面反射都将$K$映到自身。若$|x| = |y|$且$x \ne y$，则法向量为$x - y$的反射将$x$映到$y$（@prop:orth-householder-target）。因此对$x$，集合$K$包含半径为$|x|$的整个球面，由凸性还包含整个球。具有此性质的开有界集是开球$B(0, r)$。
:::

::: check chk:isop-inequality
1. @eq:isop-formal中的哪一个不等式在半径为$r$的球$E$上，对于映射$T(x) = \frac xr$成立为等式？
2. 计算单位正方形在均匀密度下以及在密度$f(x, y) = 4xy$下的$S_f$。
3. 为什么@thm:isop-equality的证明不采用周长最小的一组集合？
:::
