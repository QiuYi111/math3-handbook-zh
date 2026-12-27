---
title: 答案与解法
---

## 自我检测

::: answer chk:wtop-examples
1. $\langle e_n, y \rangle = y_n = (-\frac12)^{n-1}$，趋近于$0$。
2. $\int_0^{2\pi} \sin(n x) \, dx = 0$和$\int_0^{2\pi} \sin(n x)^2 \, dx = \pi$。因此$\lVert \sin(n x) \rVert_2 = \sqrt{\pi}$对每个$n$成立，且该序列在范数下不趋于$0$。
3. 极限是$\sum_k (-1)^{k+1}/k = \log 2$。
:::

::: answer chk:wtop-weak
1. 对于$f \in X^*$，$f(x_n + t y_n) = f(x_n) + t f(y_n) \to f(x) + t f(y) = f(x + t y)$。
2. 向量$100 \, e_3$满足$f_1 = f_2 = 0$，所以对每个$\varepsilon > 0$，它都在$U(0; f_1, f_2; \varepsilon)$中。
3. 不对。它的范数$\sqrt{n}$无界，因此@prop:wtop-bounded排除了弱极限。
:::

::: answer chk:wtop-mazur
1. 半空间在范数下是凸且闭的，因此在弱拓扑下也是闭的。单位球面在弱拓扑下不是闭的：其弱闭包是整个球体，由@prop:wtop-sphere-dense可知。
2. 是的，因为平均值$\frac1n (e_1 + \dots + e_n)$的范数是$1/\sqrt{n}$。不是，因为有限多个$e_n$的任意凸组合，其坐标之和都等于$1$。
3. $x_n \rightharpoonup e_1 = x$。于是对$n \ge 2$，$\lVert x_n \rVert = \sqrt2$，所以范数的极限是$\sqrt2$，且$\lVert x \rVert = 1 < \sqrt2$。
:::

::: answer chk:wtop-weak-star
1. 不对。点$x \in c_0$取$x_n = 1/\sqrt{n}$时，得到$f_n(x) = \sqrt{n}$，它不收敛。该序列无界，因为$\lVert f_n \rVert_1 = n$。
2. $\int u \, d\nu_n = n \int_0^{1/n} u$位于$u$在$[0, \frac1n]$上的最小值与最大值之间，因此它趋近于$u(0)$。弱*极限是$\delta_0$。
3. 极集是正方形$\{ (a, b) : |a| \le 1, |b| \le 1 \}$。
:::

::: answer chk:wtop-alaoglu
1. 每个$f \in X^*$都是$f(x) = a x$，且$\lVert f \rVert = |a|$，所以$\overline{B}_{X^*}$是$[-1, 1]$。集合$P$是矩形$[-1, 1] \times [-2, 2]$，而球是满足$|a| \le 1$的点$(a, 2a)$组成的线段，它是矩形的一条对角线。
2. 是的，由@thm:wtop-alaoglu可知。它在范数下不紧，因为$\lVert e_n - e_m \rVert_1 = 2$对$n \ne m$（@cor:nsp-compact-ball）。
3. $\tau$固定$0$和$1$。因此$\delta_0$和$\delta_1$是不变概率测度。
:::

::: answer chk:wtop-reflexive
1. 于是$J$到$X^{**}$上是满射，因为两个空间维数相同，且$J(\overline{B}_X) = \overline{B}_{X^{**}}$。该定理没有说出新东西。
2. 不会。一个子列的弱极限将是$0$，因为每个坐标都趋于$0$。由舒尔定理，该子列应在范数下趋于$0$。但$\lVert e_n \rVert_1 = 1$。由@thm:wtop-reflexive-ball或@thm:refl-not-reflexive可知，单位球不是弱紧的。
3. $\varphi(x) = \lVert x - e_1 \rVert^2 - 1$。它的最小值是$-1$，在点$e_1$处取到。
:::

::: answer chk:wtop-krein-milman
1. 三角形的三个顶点是它的极值点，正方形的四个角也是它的极值点。
2. 不会。开圆盘中的每个点都是圆盘内一条短线段的中点，所以开圆盘没有极值点。开圆盘不是闭集，因此不是紧集。
3. 这个球是正方形，四个顶点是$\pm (1, 0)$和$\pm (0, 1)$，旋转了$45$度。它的四个顶点是$\pm \delta_1$和$\pm \delta_2$，正如@prop:wtop-extreme-ck所说。
:::

## 练习题

::: solution exr:wtop-unit-vectors
1. 由@thm:bop-dual-ellp可知，每个$f \in (\ell^p)^*$都可写成$f(x) = \sum_k b_k x_k$，其中$b \in \ell^q$。因此$f(e_n) = b_n \to 0$，因为$\sum_k |b_k|^q < \infty$。
2. 每个$f \in c_0^*$都有形式$f(x) = \sum_k a_k x_k$，其中$a \in \ell^1$，所以$f(e_n) = a_n \to 0$。
3. $b$的泛函给出$b(e_n) = (-1)^{n+1}$，它不收敛。因此$(e_n)$在$\ell^1$中没有弱极限。
:::

::: solution exr:wtop-operators
1. $T x \in U(T x_0; g_1, \dots, g_n; \varepsilon)$当且仅当对每个$i$，$|g_i(T x) - g_i(T x_0)| < \varepsilon$成立。因此原像是$U(x_0; g_1 \circ T, \dots, g_n \circ T; \varepsilon)$，且$g_i \circ T \in X^*$。基本集的原像是弱开集，所以$T$连续。
2. 对于$g \in Y^*$，$g(T x_n) = (g \circ T)(x_n) \to (g \circ T)(x) = g(T x)$。
3. $\lVert T^n x \rVert^2 = \sum_{k > n} x_k^2 \to 0$，所以$T^n x \to 0$在范数和弱意义下都成立。但对每个$n$，$T^n e_{n+1} = e_1$，所以它的极限是$e_1$。
:::

::: solution exr:wtop-dirac-sequence
1. $|u(1/n) - u(0)| \le L/n$。对于$u(x) = \sqrt{x}$，差值是$1/\sqrt{n}$，它不能被$1/n$的常数倍控制。因此$\delta_{1/n}(u) \to \delta_0(u)$的速度取决于$u$。
2. 由导数的定义得$\eta_n(u) = \big( u(1/n) - u(0) \big) / (1/n) \to u'(0)$。对于$u(x) = \sqrt{x}$，$\eta_n(u) = \sqrt{n}$，它不收敛。所以$(\eta_n)$没有弱*极限。
3. 设$N = \{ \frac1n, \frac2n, \dots, 1 \}$。则$\mu_n$集中在$N$上，且$\lambda(N) = 0$。由@def:radn-total-variation，取分割$\{ N, [0, 1] \setminus N \}$，
$$ |\mu_n - \lambda|([0, 1]) \ge |\mu_n(N) - \lambda(N)| + |\mu_n([0, 1] \setminus N) - \lambda([0, 1] \setminus N)| = 1 + 1 = 2 . $$
三角不等式给出$\lVert \mu_n - \lambda \rVert \le 2$。弱*收敛由@prop:rmk-riemann-sums成立。
:::

::: solution exr:wtop-plane-balls
$\lVert \cdot \rVert_1$的球是一个正方形，其顶点为$\pm e_1$、$\pm e_2$。$\lVert \cdot \rVert_\infty$的球是顶点为$(\pm 1, \pm 1)$的正方形。在两种情况下，极值点都是四个顶点：内部点或边上的点是正方形内一条短线段的中点。$\lVert \cdot \rVert_2$的球是圆盘，圆周上的每个点都是极值点。若$u = \frac12 (y + z)$与$\lVert y \rVert, \lVert z \rVert \le 1$、$\lVert u \rVert = 1$，平行四边形法则给出$\lVert y - z \rVert^2 = 2 \lVert y \rVert^2 + 2 \lVert z \rVert^2 - 4 \lVert u \rVert^2 \le 0$，因此$y = z$。每个正方形是其顶点的凸包，圆盘上的每个点都位于连接圆上两个点的弦上。
:::

::: solution exr:wtop-norms
1. 因为$x_n \rightharpoonup x$，所以$\langle x_n, x \rangle \to \langle x, x \rangle = \lVert x \rVert^2$。因此
$$ \lVert x_n - x \rVert^2 = \lVert x_n \rVert^2 - 2 \langle x_n, x \rangle + \lVert x \rVert^2 \to \lVert x \rVert^2 - 2 \lVert x \rVert^2 + \lVert x \rVert^2 = 0 . $$
2. 设$y \in \ell^2$。则$\langle x_n, y \rangle = y_1 + t_n y_n$。若$(t_n)$有界，则$t_n y_n \to 0$且$x_n \rightharpoonup e_1$。若$x_n \rightharpoonup e_1$，则范数$\lVert x_n \rVert = \sqrt{1 + t_n^2}$以@prop:wtop-bounded为界。因此$x_n \rightharpoonup e_1$当且仅当$(t_n)$有界。$\lVert x_n \rVert \to 1$和$\lVert x_n - e_1 \rVert = |t_n| \to 0$同时成立，当且仅当$t_n \to 0$，这与第1部分的预测一致。
3. 设$f \in c_0^*$由$a \in \ell^1$给出。则$f(x_n) = a_1 + a_n \to a_1 = f(e_1)$，因此$x_n \rightharpoonup e_1$。对于$n \ge 2$，$\lVert x_n \rVert_\infty = 1$。但$\lVert x_n - e_1 \rVert_\infty = \lVert e_n \rVert_\infty = 1$。
:::

::: solution exr:wtop-ball-c
1. 设$\lVert x \rVert_\infty \le 1$。若对某个$N$有$|x_N| < 1$，令$\varepsilon = 1 - |x_N|$。则$x \pm \varepsilon e_N$都在$\overline{B}_c$中，中点是$x$，所以$x$不是极值点。若对每个$k$都有$|x_k| = 1$，则$|x_k - x_m|$是$0$或$2$，且$x$是柯西序列，所以对充分大的$k$，都有$x_k = x_m$和$m$。反之，设对每个$k$都有$x_k \in \{ -1, 1 \}$，并设$x = \frac12 (y + z)$在球内。则$|y_k|, |z_k| \le 1$和$\frac12 (y_k + z_k) = x_k = \pm 1$推出$y_k = z_k = x_k$。所以$x$是极值点。等距同构把球的极值点映到球的极值点。$c$的球有极值点，例如$(1, 1, \ldots)$；$c_0$的球没有极值点（@prop:wtop-c0-not-dual）。
2. 同样的论证表明：$\overline{B}_{\ell^\infty}$的极值点恰好是每个$k$都满足$x_k \in \{ -1, 1 \}$的序列。
3. 设$\lVert x \rVert_1 \le 1$。若$\lVert x \rVert_1 < 1$，则$x$是$x \pm \varepsilon e_1$的中点，其中$\varepsilon = 1 - \lVert x \rVert_1$。设$\lVert x \rVert_1 = 1$，并设$x_j \ne 0$、$x_k \ne 0$满足$j \ne k$。令$\varepsilon = \min(|x_j|, |x_k|)$，$d = \varepsilon (\operatorname{sign}(x_j) \, e_j - \operatorname{sign}(x_k) \, e_k)$。则$\lVert x + d \rVert_1 = \lVert x - d \rVert_1 = 1$，且$x$是$x \pm d$的中点。因此，极值点至多有一个坐标不等于$0$，它就是$\pm e_n$。反之，设$e_n = \frac12 (y + z)$在球内。则$y_n = z_n = 1$，所以$y$和$z$的其他坐标都是$0$，且$y = z = e_n$。对$-e_n$同理。若点$x$只有有限多个坐标不等于$0$，且$\lVert x \rVert_1 \le 1$，则它是$\pm e_k$的凸组合，组合系数为$\sum_k |x_k| \operatorname{sign}(x_k) \, e_k + (1 - \lVert x \rVert_1) \big( \frac12 e_1 + \frac12 (-e_1) \big)$。这些点在球内稠密。这与@thm:wtop-krein-milman一致，因为$\ell^1 = c_0^*$的球弱*紧，且弱*闭包包含范数闭包。
:::

::: solution exr:wtop-not-norm
1. 分部积分法得到
$$ \nu_n(u) = \frac{u(0) - u(1)}{2 \pi n} + \frac{1}{2 \pi n} \int_0^1 u'(x) \cos(2 \pi n x) \, dx , $$
所以$|\nu_n(u)| \le (2 \lVert u \rVert_\infty + \lVert u' \rVert_\infty) / (2 \pi n) \to 0$。
2. 由@prop:radn-density-parts可知，$|\nu_n|$的密度是$|\sin(2 \pi n x)|$。作代换$y = n x$，并利用周期$1$，得$\int_0^1 |\sin(2 \pi n x)| \, dx = \int_0^1 |\sin(2 \pi y)| \, dy = 2 \int_0^{1/2} \sin(2 \pi y) \, dy = \frac{2}{\pi}$。
3. 设 $u \in C[0, 1]$ 和 $\varepsilon > 0$。由 @thm:sw-weierstrass 知存在多项式 $p$，满足 $\lVert u - p \rVert_\infty < \varepsilon$。则 $|\nu_n(u)| \le \lVert \nu_n \rVert \, \varepsilon + |\nu_n(p)| < \varepsilon + |\nu_n(p)|$，且由第1部分得 $\nu_n(p) \to 0$。所以 $\nu_n \to 0$ 弱*收敛。按范数收敛也必是弱*收敛，因此极限为 $0$。但 $\lVert \nu_n \rVert = 2/\pi$。
:::

::: solution exr:wtop-sphere-l2
1. 由@thm:hahn-norming，$\lVert x \rVert = \sup \{ |f(x)| : f \in X^*, \lVert f \rVert \le 1 \}$。所以$\overline{B}_X$是弱闭集$\{ x : |f(x)| \le 1 \}$的交集，因而是弱闭的。它包含$S$，因此包含$S$的弱闭包。反之，设$\lVert x_0 \rVert < 1$，并设$U = U(x_0; f_1, \dots, f_n; \varepsilon)$。如同第7.2节，对每个$i$，存在$y \ne 0$满足$f_i(y) = 0$，因此对每个$t \in \mathbb{R}$都有$x_0 + t y \in U$。函数$t \mapsto \lVert x_0 + t y \rVert$连续，在$t = 0$处小于$1$，且$t \lVert y \rVert - \lVert x_0 \rVert$。因此它在某个$t > 0$处取值$1$，且$x_0 + t y \in U \cap S$。故$x_0$的每个弱邻域都与$S$相交，$S$的弱闭包就是$\overline{B}_X$。若$B_X$是弱开集，它就是$0$的一个弱邻域，且不与$S$相交。
2. $\lVert x + t e_n \rVert^2 = \lVert x \rVert^2 + 2 t x_n + t^2$，所以$t_n = -x_n + \sqrt{x_n^2 + 1 - \lVert x \rVert^2}$是一个正根。由于$x_n \to 0$，$t_n \to \sqrt{1 - \lVert x \rVert^2}$，且$(t_n)$有界。当$y \in \ell^2$时，$\langle t_n e_n, y \rangle = t_n y_n \to 0$。因此$x + t_n e_n \rightharpoonup x$。
3. 由舒尔定理，$x_n \to x$按范数成立，因此$\lVert x \rVert = \lim_n \lVert x_n \rVert = 1$。在$\ell^1$中，$S$中序列的弱极限都在$S$中，但$S$的弱闭包是整个球。所以一个集合的弱闭包可以严格大于其序列弱极限的集合。描述它需要用到网。
:::

::: solution exr:wtop-direct-nearest
1. $\lVert (1, t) \rVert_\infty = \max(1, |t|) \ge 1$，当且仅当$|t| \le 1$时取等。因此每个点$(1, t)$满足$|t| \le 1$都最接近$0$。
2. 设$g(f) = \int_0^1 t f(t) \, dt$是$L^1[0, 1]$上的有界泛函，且满足$|g(f)| \le \lVert f \rVert_1$。则$A = \{ g = 1 \}$是闭且凸的。若$f \in A$，则$1 = g(f) \le \int_0^1 t |f(t)| \, dt \le \lVert f \rVert_1$。第二步取等需要$\int_0^1 (1 - t) |f(t)| \, dt = 0$，所以$f = 0$几乎处处成立，这对$f \in A$不成立。所以$A$中每个点的范数都大于$1$。设$f_m = a_m m \mathbb{1}_{[1 - 1/m, 1]}$，其中$a_m = (1 - \frac{1}{2m})^{-1}$。则$g(f_m) = a_m (1 - \frac{1}{2m}) = 1$，且$\lVert f_m \rVert_1 = a_m \to 1$。因此距离为$1$。
3. 设 $g(x) = \sum_k (1 - 2^{-k}) x_k$ 是 $\ell^1$ 上的泛函。若 $g(x) = 1$，则 $1 \le \sum_k (1 - 2^{-k}) |x_k| < \lVert x \rVert_1$，因为 $x \ne 0$。点 $e_k / (1 - 2^{-k})$ 位于 $A$ 中，其范数趋于 $1$。因此距离为 $1$，且不能达到。$L^1[0, 1]$ 和 $\ell^1$ 都不是自反空间，@prop:wtop-direct-method 也不适用。
:::

::: solution exr:wtop-mazur
1. 设 $C_n = \overline{\operatorname{conv}} \{ x_n, x_{n+1}, \ldots \}$。它在范数下凸且闭，因此由第1部分知它是弱闭的。若 $x \notin C_n$，则 $C_n$ 的补集是 $x$ 的弱邻域，因此对所有足够大的 $m$，它包含 $x_m$，与事实矛盾。所以 $x \in C_n$，且存在 $y_n \in \operatorname{conv} \{ x_n, x_{n+1}, \ldots \}$ 满足 $\lVert y_n - x \rVert < \frac1n$。
2. 设 $|u_n| \le M$。由 @thm:rmk-dual，每个 $f \in C[0, 1]^*$ 都对应一个有符号拉东测度 $\nu = \nu^+ - \nu^-$，使 $f(u) = \int u \, d\nu$。常数 $M$ 对有限测度 $\nu^\pm$ 可积，因此控制收敛定理给出 $\int u_n \, d\nu^\pm \to 0$。所以 $f(u_n) \to 0$。
3. 帐篷$u_n$在$[\frac{1}{n+1}, \frac1n]$外为$0$，这些区间只在端点处相接，而帐篷在端点处取$0$。因此$y_n = \frac1n (u_n + u_{n+1} + \dots + u_{2n-1})$满足$\lVert y_n \rVert_\infty = \frac1n \to 0$。由第2部分知$u_n \rightharpoonup 0$，且$y_n$是$u_n, u_{n+1}, \ldots$的凸组合。
4. 每个集合$\{ \varphi \le c \}$都凸且在范数下闭，因此由@thm:wtop-mazur知它是弱闭的。设$x_n \rightharpoonup x$，并假设对某个$c \in \mathbb{R}$有$\varphi(x) > c > \liminf_n \varphi(x_n)$。无穷多个$x_n$落在$\{ \varphi \le c \}$中，它们构成一个子列，弱收敛于$x$，所以$\varphi(x) \le c$，这不可能。对于$\varphi(x) = \sum_k k x_k^2$，每个部分和$\varphi_N(x) = \sum_{k \le N} k x_k^2$都凸且连续，且$\varphi = \sup_N \varphi_N$，因为各项至少为$0$。因此$\varphi$凸，且$\{ \varphi \le c \} = \bigcap_N \{ \varphi_N \le c \}$是闭的。点$e_n / \sqrt{n}$按范数趋于$0$，对每个$n$有$\varphi(e_n / \sqrt{n}) = 1$，而$\varphi(0) = 0$。因此$\varphi$在$0$处不连续，故@cor:wtop-lower-semicontinuous不适用。若$x_n \rightharpoonup x$且$\varphi(x_n) \le C$，则$\varphi(x) \le \liminf_n \varphi(x_n) \le C$。
:::

::: solution exr:wtop-polar-compact
1. 设$f \in U^\circ$。若$\lVert x \rVert < r$，则$x \in U$且$|f(x)| \le 1$。所以$\lVert f \rVert \le 1/r$。如同第 7.4 节，$U^\circ$是弱*闭的。它是$\frac1r \overline{B}_{X^*}$的弱*闭子集，而后者由@thm:wtop-alaoglu是弱*紧的，所以它是弱*紧的。
2. 对于每一个$x$，映射$f \mapsto f(x)$在紧集$C$上是弱星连续的，因此$\sup_{f \in C} |f(x)| < \infty$。由@thm:baire-uniform-boundedness得$\sup_{f \in C} \lVert f \rVert < \infty$。
3. 设$M$是$x_1, \dots, x_n$的张成空间。它是有限维的，因此是闭的（@cor:nsp-finite-dim），且$M \ne X$。取$x \notin M$。由@cor:hahn-closed-convex知存在$f \in X^*$满足$\sup_M f < f(x)$。由于$M$是子空间，$f = 0$在$M$上成立。所以对每个$t \in \mathbb{R}$，$t f$都在$\{ x_1, \dots, x_n \}$的极中。弱*连续映射$g \mapsto g(x)$在极上取值$t f(x)$，而这些值无界。因此极不是弱*紧的。
4. $X^*$是巴拿赫空间（@prop:bop-dual-complete）。对$X^*$应用@thm:wtop-reflexive-ball，其球弱紧当且仅当$X^*$自反。由@thm:refl-dual-reflexive，这成立当且仅当$X$自反。
:::

::: solution exr:wtop-sequential
1. 级数的每一项至多为$2^{-k} \cdot 2$，所以$d$有限。它对称，并逐项满足三角不等式。若$d(f, g) = 0$，则$f = g$在$\overline{B}_X$中$x_k$的稠密集上成立，所以由连续性，$f = g$在$\overline{B}_X$上成立；再由线性，在$X$上也成立。
2. 固定$g$。每个有限和$\sum_{k \le N} 2^{-k} |f(x_k) - g(x_k)|$作为$f$的函数是弱*连续的，级数的其余部分至多为$2^{1-N}$。因此$f \mapsto d(f, g)$是弱*连续函数的一致极限，所以弱*连续。于是$d$中每个球都是弱*开集，恒等映射连续。其定义域由@thm:wtop-alaoglu紧，其值域是度量空间，因而是豪斯多夫空间。由@thm:tcpt-homeomorphism知它是同胚。
3. 有界序列落在某个$r \overline{B}_{X^*}$中，而它是$\overline{B}_{X^*}$在弱*同胚$f \mapsto r f$下的像。所以它落在一个紧度量空间中，由@thm:cpt-sequential-equivalence得到收敛子列。
:::

::: solution exr:wtop-minkowski
1. 情形$n = 1$是一段线段，是它两个端点的凸包。设$n \ge 2$和$p \in A$。若$p$在$A$的边界上，取$q_j \notin A$满足$q_j \to p$。由@thm:hahn-separation-strict，存在范数为$1$的线性泛函$\psi_j$，满足$\psi_j(q_j) > \max_A \psi_j$。$(\psi_j)$的一个子列收敛于某个范数为$1$的$\psi$，且$\psi(p) \ge \max_A \psi$。面$A_\psi$紧且凸，位于超平面$\{ \psi = \psi(p) \}$中，该超平面是$\mathbb{R}^{n-1}$的一个副本。由归纳法，$p \in \operatorname{conv}(\operatorname{ext} A_\psi)$，且$\operatorname{ext} A_\psi \subseteq \operatorname{ext} A$，如同@thm:wtop-krein-milman证明中的第3步。若$p$是内点，则过$p$的直线与$A$交于一段线段，其两端点$a$、$b$是边界点，且$p \in \operatorname{conv} \{ a, b \}$。$a$和$b$都是极点的凸组合。
2. 点$(0, 0, \pm 1)$以及圆上除$0$之外的点都是极点。对圆上一点$c$，泛函$\psi(x, y, z) = (c_1 - 1) x + c_2 y$在$A$上的最大值仅在$c$处取得，当且仅当$c \ne 0$。但$0$是$(0, 0, 1)$和$(0, 0, -1)$的中点，所以它不是极点，并且是圆上点的极限。
3. 设$E$为带有其拓扑的空间，如同@thm:wtop-krein-milman的证明所示，且设$u \in \operatorname{ext} A \setminus F$。第7.2节和第7.4节中的基本集合，将$\le$替换为$<$，是$0$的闭凸邻域。由于$F$是闭集，其中有一个，即$V$，满足$(u + V) \cap F = \emptyset$，且$V = -V$。于是$u \notin F + V$：若$u = x + v$满足$x \in F$和$v \in V$，则$x = u - v \in u + V$。集合$F$是紧集，因此它包含于有限个集合$x_i + V$中，这些集合满足$x_i \in F$，$i = 1, \dots, m$。设$A_i$为$\operatorname{conv}(F \cap (x_i + V))$的闭包。它是凸的且紧的，并满足$A_i \subseteq A \cap (x_i + V)$，因为$x_i + V$是闭且凸的。$A_1 \cup \dots \cup A_m$的凸包是点集$(a_1, \dots, a_m, t_1, \dots, t_m)$（满足$a_i \in A_i$、$t_i \ge 0$和$\sum_i t_i = 1$）在到$\sum_i t_i a_i$的连续映射下的像。因此它是紧的，也是闭集。它是凸的，包含$F$，且位于$A$内，所以它就是$A$。因此$u = \sum_i t_i a_i$满足$a_i \in A_i$。由于$u$是极点，对每个满足$t_i > 0$的$i$，有$u = a_i$（对这些$i$的个数作归纳）。所以$u \in A_i \subseteq x_i + V \subseteq F + V$，这与事实矛盾。
:::

::: solution exr:wtop-not-metrizable
1. 设 $Q x = (f_1(x), \dots, f_n(x))$。$Q$的核包含于$f$的核，因此对定义在$Q(X) \subseteq \mathbb{R}^n$上的线性$g$有$f = g \circ Q$。将$g$线性地延拓到$\mathbb{R}^n$，得$g(y) = \sum_i c_i y_i$，且$f = \sum_i c_i f_i$。
2. 设 $f \in X^*$。集合 $\{ |f| < 1 \}$是$0$的一个弱邻域，因此它包含以$0$为中心、半径为$\frac1m$的球，以及其中的基本集合$U_m = U(0; f_{m, 1}, \dots, f_{m, k_m}; \varepsilon_m)$。若$f_{m, i}(x) = 0$对每个$i$成立，则$t x \in U_m$对每个$t \in \mathbb{R}$成立，于是$|t f(x)| < 1$对每个$t$成立，且$f(x) = 0$成立。由第1部分可知，$f$是$f_{m, i}$的线性组合。
3. 所以$X^*$是$f_{m, 1}, \dots, f_{m, k_m}$的张成空间$F_m$的并集。每个$F_m$都是闭集（@cor:nsp-finite-dim），且$X^*$是完备的（@prop:bop-dual-complete）。由@thm:baire-category可知，某个$F_m$包含一个球，而包含球的子空间就是整个空间。因此$X^*$的维数$d$有限。若$g_1, \dots, g_d$是一组基，则由@cor:hahn-separates-points可知映射$x \mapsto (g_1(x), \dots, g_d(x))$是单射，因此$X$的维数至多为$d$。这与假设矛盾。
:::

::: solution exr:wtop-alaoglu-1940
1. 由@prop:fil-image-ultrafilter可知，$\mathcal{U}$的像是紧区间$I_x = [-\lVert x \rVert, \lVert x \rVert]$上的超滤子。由@thm:fil-compact-ultrafilters可知它收敛。由于$I_x$是 Hausdorff 空间，其极限唯一。
2. 由第1部分可知，对$z = x, y, x + y$中的每个点 z，集合$\{ g : |g(z) - f(z)| < \varepsilon \}$都在$\mathcal{U}$中。它们的交集在$\mathcal{U}$中，因此包含某个$g$。由于$g$是线性的，故$|f(x + y) - f(x) - f(y)| < 3 \varepsilon$。所以$f$具有可加性，同样地，$f(t x) = t f(x)$也成立。此外，$|f(x)| \le \lVert x \rVert$，因为$f(x) \in I_x$。
3. 一个基本集合$V(f; x_1, \dots, x_n; \varepsilon)$是$\mathcal{U}$中$n$个集合的交集，因此属于$\mathcal{U}$。所以$\mathcal{U}$收敛于$f$。每个在$\overline{B}_{X^*}$上的超滤子都收敛，且由@thm:fil-compact-ultrafilters可知$\overline{B}_{X^*}$是紧致的。该证明用超滤子代替 Tychonoff 定理。两者都依赖于选择公理。
:::

::: solution exr:wtop-de-branges-1959
1. 如同在@thm:wtop-de-branges的证明中，有$|\mu|(K) = 1$，且对每个$h \in \mathcal{A}$，若$\lVert h \rVert_\infty \le 1$，测度$|\mu|$在$\{ h \ne r_h \}$上为$0$。该证明中的集合$P$满足$|\mu|(K \setminus P) = 0$，且每个$h \in \mathcal{A}$在$P$上为常数，因为$h$乘以一个数（其绝对值至多为$1$）后范数不超过 1。因此，没有$h \in \mathcal{A}$能分离$P$中的两个点，且$u$在$P$上为常数，其值为$b$。于是$\int u \, d\mu = b \, \mu(P) = b \int 1 \, d\mu = 0$，因为$1 \in \mathcal{A}$。
2. 映射$\nu \mapsto \int u \, d\nu$在$C(K)^*$上是线性的且弱星连续的。它由第1部分可知在$\operatorname{ext} W$上是$0$的，因此在$\operatorname{conv}(\operatorname{ext} W)$上以及在其弱星闭包上都是$0$的，而其弱星闭包由@thm:wtop-krein-milman给出，即为$W$。
3. 若$u \notin \overline{\mathcal{A}}$，则@thm:wtop-de-branges的证明得到一个点$\nu \in W$，具有$\int u \, d\nu \ne 0$，与第2部分矛盾。因此，$\overline{\mathcal{A}}$是所有在每个集合$\{ s : h(s) = h(t) \text{ for each } h \in \mathcal{A} \}$上恒定的$u \in C(K)$的集合。这样的函数的均匀极限仍是此类函数，故该集合恰好是闭包。若$\mathcal{A}$能分离点，则这些集合都是单点集，且$\overline{\mathcal{A}} = C(K)$。
:::

::: solution exr:wtop-empirical-compute
1. 该程序给出这些数值，其界限以@eq:wtop-geometric括起。

| $n$ | $c_1$ | $c_2$ | $c_3$ | $c_4$ | $c_5$ |
| --- | --- | --- | --- | --- | --- |
| $10^2$ | $0.01006$ $(0.01037)$ | $0.00923$ $(0.01948)$ | $0.01066$ $(0.01448)$ | $0.00944$ $(0.01135)$ | $0.01477$ $(0.04516)$ |
| $10^3$ | $0.00052$ $(0.00104)$ | $0.00058$ $(0.00195)$ | $0.00041$ $(0.00145)$ | $0.00041$ $(0.00114)$ | $0.00095$ $(0.00452)$ |
| $10^4$ | $0.00003$ $(0.00010)$ | $-0.00003$ $(0.00019)$ | $0.00012$ $(0.00014)$ | $0.00011$ $(0.00011)$ | $-0.00013$ $(0.00045)$ |

每个值都在其范围内，且这些范围按$1/n$的速度缩小。
2. 将$[0, 1]$的两端粘合成一个圆周。由@prop:wtop-sequential可知，经验测度的每个子列都有一个进一步子列，弱*收敛于某个概率测度$\mu$。对$\cos(2 \pi k x)$和$\sin(2 \pi k x)$的积分在$k \ge 1$时都等于$0$，与关于勒贝格测度$\lambda$的情形相同。三角多项式构成一个代数，它包含常数，并且能分离圆周上的点，因此由@thm:sw-stone-weierstrass可知，它们在圆周上的连续函数中稠密。所以$\mu = \lambda$。每个子列都有一个进一步子列收敛于$\lambda$，因此整个序列在@prop:wtop-sequential的度量下收敛于$\lambda$。
3. 轨道是$0, \frac25, \frac45, \frac15, \frac35$，周期为$5$。精确值为$c_1 = c_2 = c_3 = c_4 = 0$和$c_5 = 1$，因为当$k = 1, \dots, 4$时，点$e^{2 \pi i k x_j}$恰好各取一次五次单位根。程序输出：$c_1$和$c_2$对应$0.00000$；$c_3$和$c_4$对应$-0.00000$，舍入后留下一个极小的负值；$c_5$对应$1.00000$。经验测度趋于$\frac15 (\delta_0 + \delta_{1/5} + \delta_{2/5} + \delta_{3/5} + \delta_{4/5})$。
:::

::: solution exr:wtop-lean
```lean
import Mathlib.Analysis.Normed.Module.WeakDual

variable {E : Type*} [NormedAddCommGroup E] [NormedSpace ℝ E]

example : IsCompact (WeakDual.toStrongDual ⁻¹' Metric.closedBall (0 : StrongDual ℝ E) 1) :=
  WeakDual.isCompact_closedBall (𝕜 := ℝ) 0 1
```

`WeakDual ℝ E`是带有弱星拓扑的对偶空间，`WeakDual.toStrongDual`是到带有范数拓扑的对偶空间的恒等映射。因此，该集合就是从弱星拓扑来看的对偶空间的闭单位球。Mathlib 用 Tychonoff 定理证明该定理，如第7.5节所述。
:::
