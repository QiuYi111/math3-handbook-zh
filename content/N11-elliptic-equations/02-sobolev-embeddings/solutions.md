---
title: 答案与解法
---

## 自我检测

::: answer chk:esm-opening
仅对$q = 1^* = \frac{2}{2-1} = 2$成立。在第二个不等式中，证明@prop:esm-scaling时，$r$的指数$1 - \frac np + \frac nq$在$p = q = 2$时为$1 \ne 0$。因此，该不等式对任意$C$和任意$n$都不成立。
:::

::: answer chk:esm-sobolev
$u$有界，且具有紧支集。函数$u = 1$不属于任何$L^{p^*}(\mathbb{R}^n)$，因此无法做除法。另外，@eq:esm-lines对它不成立，因为$u$沿直线不趋于$0$。
:::

::: answer chk:esm-morrey
$|z|^{-(n-1)p'}$在$B_R$上的积分。当$p = n$时，幂是$-n$，积分是无穷大。这不是偶然的：当$p = n \ge 2$时，$W^{1,n}(\mathbb{R}^n)$中有无界函数，例如把截断函数乘以平面中的$\log\log \frac{e}{|x|}$。
:::

::: answer chk:esm-domains
$H^1(U) \subset L^q(U)$对于$1 \le q \le 4$。对于$H^2(U)$我们有$kp = 4 = n$，所以$H^2(U) \subset L^q(U)$对所有$q < \infty$成立。对于$H^3(U)$我们有$\frac np = 2$，是一个整数，且$m = 0$。因此$H^3(U) \subset C^{0,\gamma}(\bar U)$对每个$\gamma < 1$成立。
:::

::: answer chk:esm-compactness
在平面$p = n = 2$上，其嵌入对每一个$q < \infty$都是紧致的。在空间$6 = 2^*$上，它不是紧致的：将@eq:esm-bubbles的气泡放入空间$U$中的一个小球内。
:::

::: answer chk:esm-poincare
$C = \frac L\pi$，由@eq:esm-wirtinger通过代入$x \to \frac{\pi x}{L}$得到。该集合是利普希茨域，但不连通。
:::

::: answer chk:esm-limit
幂 $\frac32$。对于 $n \to \infty$，幂 $\frac{n}{n-1}$趋近于 $1$。
:::

::: answer chk:esm-best-constant
$\frac{\Gamma(4)}{\Gamma(2)} = 6$和$\pi n (n-2) = 8\pi$，所以$S_4 = \frac{6^{1/4}}{\sqrt{8\pi}} = \frac{1.5651}{5.0133} = 0.3122$。该函数是$u = (1 + |x|^2)^{-1}$：$a = 1$和$b = 1$。
:::

::: answer chk:esm-computing
这些点是 $e^{i/m}$。在编号为 $i$ 的点上的新函数值，等于在编号为 $i + 1$ 的点上的旧函数值。在各项的求和中，仅项的编号发生变化，而两个求和都保留了 @eq:esm-scaling 中的相同因子：在 $t = e^{1/m}$ 处，它们分别是 $t^{-n}$ 和 $t^{p-n}$。这些因子的阶数为 $p^*$ 和 $p$ 的根相等。
:::

## 习题

::: solution exr:esm-pairs
$2$，$\frac32$，$6$，$4$和$\frac{15}{2}$。由$\frac12 = \frac1p - \frac1n$得$p = \frac{2n}{n+2}$。当$n \ge 2$时，这至少是$1$。
:::

::: solution exr:esm-holder-plane
$\gamma = 1 - \frac24 = \frac12$. 对于 $W^{2,4}(U)$ 我们有 $k - \frac np = 2 - \frac12 = \frac32$，因此 $m = 1$ 和 $\gamma = \frac12$：这个空间是 $C^{1,1/2}(\bar U)$。
:::

::: solution exr:esm-h1-space
对于$2 \le q \le 6$，由@thm:esm-sobolev和@eq:esm-between得出。

*$q < 2$.* 设 $u = (1 + |x|^2)^{-a}$，其中 $\frac34 < a \le \frac{3}{2q}$。则 $u^2 \le |x|^{-4a}$，其中 $4a > 3$，因此 $u \in L^2$，而梯度衰减得更快。但 $u^q$ 在 $|x|$ 很大时大小为 $|x|^{-2aq}$，且满足 $2aq \le 3$，所以 $u \notin L^q$。

*$q > 6$.* 设 $u = \chi(x) |x|^{-a}$，其中截断函数 $\chi$ 在 $0$ 附近等于 $1$，在 $\frac3q \le a < \frac12$ 附近等于 $a > 0$。由 @prop:esb-powers 和 @lem:esb-leibniz 得 $u \in H^1(\mathbb{R}^3)$，而 $aq \ge 3$ 给出 $u \notin L^q$。
:::

::: solution exr:esm-interval
设$u \in H^1(0, L)$，并设$v(y) = u(\frac{Ly}{\pi})$在$(0, \pi)$上。两者的均值相等，$\int_0^\pi (v - v_{(0,\pi)})^2 \, dy = \frac\pi L \int_0^L (u - u_U)^2 \, dx$与$\int_0^\pi v'^2 \, dy = \frac L\pi \int_0^L u'^2 \, dx$。因此由@eq:esm-wirtinger得$C = \frac L\pi$。对$u = \cos \frac{\pi x}{L}$及其倍数，取等号。
:::

::: solution exr:esm-box
1. 方向$i$上的影子是一个体积为$\prod_{j \ne i} a_j$的长方体。在所有影子的乘积中，每个$a_j$出现$n - 1$次。因此，该乘积为$(a_1 \cdots a_n)^{n-1} = |E|^{n-1}$。
2. 体积是 $\frac{4\pi}{3}$，每个影子是一个面积为 $\pi$ 的圆盘。左边是 $\frac{16\pi^2}{9} = 17.55$，右边是 $\pi^3 = 31.01$。
:::

::: solution exr:esm-plane
由@eq:esm-lines得$|u(x_1, x_2)| \le \frac12 \int |\partial_1 u(s, x_2)| \, ds =: g(x_2)$和$|u(x_1, x_2)| \le \frac12 \int |\partial_2 u(x_1, t)| \, dt =: f(x_1)$。所以$u^2 \le f(x_1) \, g(x_2)$，再由Tonelli定理
$$ \int u^2 \, dx \le \int f \, dx_1 \int g \, dx_2 = \frac14 \int |\partial_1 u| \, dx \int |\partial_2 u| \, dx . $$
由$ab \le \frac14 (a + b)^2$和$|\partial_1 u| + |\partial_2 u| \le \sqrt2 \, |\nabla u|$可知，右边至多为$\frac{1}{16} \cdot 2 \, \lVert \nabla u \rVert_{L^1}^2 = \frac18 \lVert \nabla u \rVert_{L^1}^2$。
:::

::: solution exr:esm-strip
$S$位于两条平行线之间，距离为$1$，因此@prop:psv-poincare与$d = 1$可得第一个结论。

*嵌入。* 设 $Q_j = (j, j+1) \times (0, 1)$。由 @thm:esm-embedding 取 $p = n = 2$ 可得，对每个 $j$ 都有 $\lVert u \rVert_{L^q(Q_j)} \le C \lVert u \rVert_{H^1(Q_j)}$，且只需一个常数 $C$。由于 $q \ge 2$，满足 $a_j \ge 0$ 的各项 $a_j^{q/2}$ 之和至多为 $(\sum_j a_j)^{q/2}$。因此 $\int_S |u|^q \le C^q \sum_j \lVert u \rVert_{H^1(Q_j)}^q \le C^q \lVert u \rVert_{H^1(S)}^q$。

*不紧致。* 在$Q_0$上取非零测试函数 $\varphi \ne 0$，并令 $u_k(x) = \varphi(x_1 - k, x_2)$。该序列在 $H_0^1(S)$ 中有界，且当 $j \ne k$ 时满足 $\lVert u_j - u_k \rVert_{L^q}^q = 2 \lVert \varphi \rVert_{L^q}^q$。它的任何子列都不是柯西列。
:::

::: solution exr:esm-nash
在@eq:esm-between中取$a = 1$、$q = 2$和$b = 2^* = \frac{2n}{n-2}$。由$\frac12 = \theta + (1 - \theta) \frac{n-2}{2n}$得到$\theta = \frac{2}{n+2}$。借助@thm:esm-sobolev
$$ \lVert u \rVert_{L^2} \le \lVert u \rVert_{L^1}^{2/(n+2)} \big( K_{n,2} \lVert \nabla u \rVert_{L^2} \big)^{n/(n+2)} . $$
将它提升到$\frac{n+2}{n} = 1 + \frac2n$次方。对于$u(rx)$，左边含有因子$r^{-\frac n2 (1 + \frac2n)} = r^{-n/2 - 1}$。右边有$r^{1 - n/2} \cdot r^{-n \cdot \frac2n} = r^{-1 - n/2}$。
:::

::: solution exr:esm-zero-set
在$Z$上，几乎处处有$|u - u_U| = |u_U|$。所以
$$ |Z| \, |u_U|^p = \int_Z |u - u_U|^p \, dx \le \lVert u - u_U \rVert_{L^p(U)}^p . $$
常数函数 $u_U$ 的范数为 $|U|^{1/p} |u_U| \le \big( \frac{|U|}{|Z|} \big)^{1/p} \lVert u - u_U \rVert_{L^p(U)}$。由闵可夫斯基不等式 $\lVert u \rVert_{L^p(U)} \le \lVert u - u_U \rVert_{L^p(U)} + |U|^{1/p} |u_U|$。现在使用 @eq:esm-poincare-wirtinger。
:::

::: solution exr:esm-differentiable
1. 对每个坐标为有理数的向量 $c$，局部可积函数 $|\nabla u - c|^p$ 的 @thm:ldiff-lebesgue-differentiation 说明，对几乎每个 $x$，$|\nabla u(z) - c|^p$ 在 $B_r(x)$ 上的平均值趋于 $|\nabla u(x) - c|^p$。取使这一结论对这些 $c$ 都成立的 $x$。对 $\varepsilon > 0$，选 $c$，使 $|\nabla u(x) - c| < \varepsilon$。由 $|a + b|^p \le 2^p (|a|^p + |b|^p)$，$|\nabla u(z) - \nabla u(x)|^p$ 的平均值的上极限至多为 $2^{p+1} \varepsilon^p$。这对每个 $\varepsilon$ 都成立，且 $|B_r| = \omega_n r^n$。
2. 设$\chi$为截断函数，在$B_2(x)$上满足$\chi = 1$。则$\chi w \in W^{1,p}(\mathbb{R}^n)$，且当$|y - x| = r < 1$时，对$\chi w$的Morrey不等式只用到$B_{2r}(x)$，其中$\nabla (\chi w) = \nabla u - \nabla u(x)$。由于$w(x) = 0$且$\gamma = 1 - \frac np$，
$$ |w(y)| \le C r^{1 - n/p} \Big( \int_{B_{2r}(x)} |\nabla u(z) - \nabla u(x)|^p \, dz \Big)^{1/p} = C r \Big( r^{-n} \int_{B_{2r}(x)} |\nabla u(z) - \nabla u(x)|^p \, dz \Big)^{1/p} . $$
由第1部分可知，这是$o(r)$，这也是导数的定义。
:::

::: solution exr:esm-radial
1. 设$u$为一个径向测试函数，是$r = |x|$的函数。则在积分中，$u(r)^2 = -2 \int_r^\infty u u' \, ds$和$r \le s$给出
$$ r^{n-1} u(r)^2 \le 2 \int_r^\infty |u u'| \, s^{n-1} \, ds \le \frac{2}{n \omega_n} \int_{\mathbb{R}^n} |u| \, |\nabla u| \, dx \le \frac{2}{n \omega_n} \lVert u \rVert_{L^2} \lVert \nabla u \rVert_{L^2} . $$
对于$u \in H$，取$H^1$中的径向测试函数$u_j \to u$，其几乎处处收敛。
2. 设 $\lVert u_j \rVert_{H^1} \le M$，且 $u_j \in H$。由第1部分，当 $|x| > R$ 时有 $|u_j(x)|^2 \le C M^2 R^{1-n}$，因此 $\int_{|x| > R} |u_j|^q \, dx \le (C M^2 R^{1-n})^{(q-2)/2} M^2$。当 $R \to \infty$ 时，这关于 $j$ 一致地趋于 $0$，因为 $q > 2$ 且 $n \ge 2$。在每个球 $B_R$ 上（其中 $R$ 为整数），嵌入 $H^1(B_R) \to L^q(B_R)$ 是紧的（@thm:esm-rellich-kondrachov）。对角子列在这些 $R$ 上全都收敛于 $L^q(B_R)$。结合对尾部的估计，它是 $L^q(\mathbb{R}^n)$ 中的柯西列。
3. 它阻碍了向无穷远平移。当$q = 2$时，嵌入不紧致。取$u_k(x) = k^{-n/2} \varphi(x/k)$，其中$\varphi \ne 0$是径向测试函数。$L^2$中的范数不变，梯度趋于$0$，所以该序列有界。但$\sup |u_k| \to 0$，因此唯一可能的极限是$0$。
:::

::: solution exr:esm-convex
由@thm:esb-meyers-serrin可知，可取$u \in C^\infty(K) \cap W^{1,p}(K)$。对于$x, y \in K$，该线段位于$K$中，且$u(y) - u(x) = \int_0^1 (y - x) \cdot \nabla u(x + t(y-x)) \, dt$上的霍尔德不等式给出了本题的界。由詹森不等式
$$ \int_K |u - u_K|^p \, dx \le \frac{1}{|K|} \int_K \int_K |u(x) - u(y)|^p \, dy \, dx \le \frac{d^p}{|K|} \int_0^1 \int_K \int_K |\nabla u(x + t(y - x))|^p \, dy \, dx \, dt . $$
如果我们交换$x$和$y$，那么$t$变为$1 - t$。因此，含有$t \le \frac12$的部分等于含有$t \ge \frac12$的部分。对于$t \ge \frac12$和固定的$x$，取$z = x + t(y - x) \in K$。则得到$dy = t^{-n} dz \le 2^n dz$，且在$y$上的积分至多为$2^n \int_K |\nabla u|^p \, dz$。在$x$上的积分给出$|K|$。两者相加，右边至多为$\frac{d^p}{|K|} \cdot 2 \cdot \frac12 \cdot 2^n |K| \int_K |\nabla u|^p \, dz$。
:::

::: solution exr:esm-iso-constant
1. 比值是$\frac{1}{2\sqrt n} \cdot n \omega_n^{1/n} = \frac{\sqrt n}{2} \, \omega_n^{1/n}$。当$n = 2$时，它是$\frac{\sqrt{2\pi}}{2} = 1.2533$；当$n = 3$时，它是$\frac{\sqrt3}{2} \big( \frac{4\pi}{3} \big)^{1/3} = 1.3960$。由$\omega_n = \pi^{n/2} / \Gamma(\frac n2 + 1)$的斯特林公式，$\sqrt n \, \omega_n^{1/n} \to \sqrt{2\pi e}$。所以极限是$\sqrt{\pi e / 2} = 2.0664$。
2. @thm:esm-sobolev的证明给出$\lVert u \rVert_{L^{n/(n-1)}} \le \frac12 \prod_i \lVert \partial_i u \rVert_{L^1}^{1/n}$。当$u_\varepsilon$时，如同@prop:esm-isoperimetric的证明中那样，取$\nabla u_\varepsilon$公式的第 $i$ 个坐标，得到$\lVert \partial_i u_\varepsilon \rVert_{L^1} \le \int_{\partial E} |\nu_i| \, dS$。令$\varepsilon \to 0$。对于边 $a_j$ 平行于坐标轴的盒子，$\int_{\partial E} |\nu_i| \, dS = 2 \prod_{j \ne i} a_j$。右边等于$\big( |E|^{n-1} \big)^{1/n}$，所以取等号。
:::

::: solution exr:esm-trudinger-sharp
1. 该函数在球面上是利普希茨连续且$0$，因此属于$W_0^{1,n}(B_1)$（@prop:esb-zero-boundary）。其梯度在$|x| < \frac1k$上是$0$，在$|x| > \frac1k$上的长度为$(n \omega_n \log k)^{-1/n} |x|^{-1}$。$|x|^{-n}$在$\frac1k < |x| < 1$上的积分等于$n \omega_n \log k$。
2. 当$|x| < \frac1k$时，有$w_k = (n \omega_n)^{-1/n} (\log k)^{1 - 1/n}$。所以
$$ \int_{B_1} \exp(c \, w_k^\beta) \, dx \ge \omega_n \exp \big( c \, (n\omega_n)^{-\beta/n} (\log k)^{\beta(n-1)/n} - n \log k \big) . $$
由于$\beta \frac{n-1}{n} > 1$，指数趋近于$\infty$。
3. 现在指数是 $\big( c \, (n\omega_n)^{-1/(n-1)} - n \big) \log k$。当 $c > n \, (n \omega_n)^{1/(n-1)}$ 时，它趋于 $\infty$。当 $n = 2$ 时，此指数等于 $c > 4\pi$。Moser 定理指出，对所有更小的 $c$ 以及等号情形，积分是有界的。
:::

::: solution exr:esm-talenti
1. 由 $u = e^{-s/2} v$ 得 $r u'(r) = \frac{du}{ds} = e^{-s/2} (v' - \frac v2)$。当 $r^2 \, dr = e^{3s} \, ds$ 与 $u'^2 = e^{-2s} \cdot e^{-s} (v' - \frac v2)^2$ 时
$$ \int_0^\infty u'^2 r^2 \, dr = \int_{\mathbb{R}} \Big( v' - \frac v2 \Big)^2 ds = \int_{\mathbb{R}} \Big( v'^2 + \frac{v^2}{4} \Big) ds - \int_{\mathbb{R}} v v' \, ds . $$
最后一个积分是 $0$：当 $s \to -\infty$ 时，$v = e^{s/2} u$ 趋于 $0$；而当 $s$ 很大时，它为 $0$。同样地，$u^6 r^2 \, dr = v^6 \, ds$。单位球给出因子 $4\pi$。
2. 我们有 $g(v)^2 = \frac{v^2}{4} - \frac{v^6}{4m^4}$。因此 $A = \int (v'^2 + g(v)^2) \, ds + \frac{B}{4m^4} \ge 2 \int |v'| \, g(v) \, ds + \frac{B}{4m^4}$。函数 $v$ 的值从 $0$ 上升到 $m$，再下降到 $0$。所以积分至少为 $2 \int_0^m g(t) \, dt$。作代换 $y = t^2/m^2$ 后，它等于 $\frac{m^2}{2} \int_0^1 \sqrt{1 - y^2} \, dy = \frac{\pi m^2}{8}$，两倍则为 $\frac{\pi m^2}{4}$。
3. 设 $z = m^2$。函数 $\frac{B}{4z^2} + \frac{\pi z}{4}$ 在 $z > 0$ 上的最小值在 $z^3 = \frac{2B}{\pi}$ 处取得。此处 $\frac{B}{4z^2} = \frac{\pi z}{8}$，最小值为 $\frac{3\pi}{8} z$。因此 $A^3 \ge \frac{27\pi^3}{512} \cdot \frac{2B}{\pi} = \frac{27\pi^2}{256} B$。于是
$$ \frac{\lVert u \rVert_{L^6}^6}{\lVert \nabla u \rVert_{L^2}^6} = \frac{4\pi B}{(4\pi A)^3} \le \frac{1}{16\pi^2} \cdot \frac{256}{27\pi^2} = \frac{16}{27\pi^4} . $$
$6$ 阶方程的根是 $\frac{2^{2/3}}{\sqrt3 \, \pi^{2/3}} = S_3$。第2部分的等号条件需要 $|v'| = g(v)$。由此得到 $v = m (\cosh(s - s_0))^{-1/2}$，进而 $u$ 是 $(1 + b^2 r^2)^{-1/2}$ 的倍数，其中 $b = e^{-s_0}$。它没有紧支集，但它是 @ex:esm-extremal 中的极限。
:::

::: solution exr:esm-rellich
1. 我们有 $\int_Q u^2 = \int_Q (u - u_Q)^2 + |Q| u_Q^2$，以及 $|Q| u_Q^2 = h^{-n} \big( \int_Q u \big)^2$。立方体是凸的，直径为 $h \sqrt n$，所以在 @exr:esm-convex 中取 $p = 2$ 时，第一项以 $2^n n h^2 \int_Q |\nabla u|^2$ 为界。
2. 每个网格中只有有限多个立方体与 $\bar U$ 相交，因此只需要可数多个立方体。对其中每一个，数 $\int_Q u_j$ 是有界的，因为 $|\int_Q u_j| \le |Q|^{1/2} \lVert u_j \rVert_{L^2}$。存在一个对角子列，它在所有这些立方体上都收敛。
3. 设 $\lVert u_j \rVert_{H^1} \le M$。延拓后的函数属于 $H^1(\mathbb{R}^n)$。对 $w = u_j - u_k$ 使用第1部分，并在与 $\bar U$ 相交、边长为 $h$ 的网格立方体 $Q$ 上求和：
$$ \int_U (u_j - u_k)^2 \, dx \le h^{-n} \sum_Q \Big( \int_Q (u_j - u_k) \, dx \Big)^2 + 2^n n h^2 (2M)^2 . $$
对 $\varepsilon > 0$，选取足够小的 $h$，使最后一项小于 $\varepsilon$。对这个 $h$，当 $j, k \to \infty$ 时，有限和沿该子列趋于 $0$。
:::

::: solution exr:esm-compute-dumbbell
在 `examples/N11/embeddings` 中运行 `Dumbbell(w, 64).FirstNeumann(6)` 得到

| $w$ | $\lambda$ | $\lambda^{-1/2}$ | $\frac{4w}{2 + w/3}$ | $\frac{\lambda}{2w}$ |
| --- | --- | --- | --- | --- |
| $\frac14$ | $0.3653$ | $1.655$ | $0.4800$ | $0.731$ |
| $\frac18$ | $0.2014$ | $2.228$ | $0.2449$ | $0.806$ |
| $\frac1{16}$ | $0.1085$ | $3.035$ | $0.1237$ | $0.868$ |

特征值低于 @eq:esm-dumbbell 给出的界，这是必然的。商 $\frac{\lambda}{2w}$ 趋于 $1$。这正是简单函数在 $w \to 0$ 时预测的结果：房间的温度为 $\pm 1$，所有能量都集中在走廊中。走廊的转角使收敛变慢。
:::

::: solution exr:esm-lean-exponent
把左边写成一个分数。它等于 $0$ 当且仅当分子 $pq - nq + np$ 为 $0$，而这正是方程 $q (n - p) = np$。

```lean
import Mathlib.Basic.Real.Basic
import Mathlib.Tactic.FieldSimp
import Mathlib.Tactic.Linarith

theorem sobolev_exponent (n p q : ℝ) (hp : 0 < p) (hpn : p < n) (hq : 0 < q) :
    1 - n / p + n / q = 0 ↔ q = n * p / (n - p) := by
  have hnp : n - p ≠ 0 := (sub_pos.mpr hpn).ne'
  have hpq : p * q ≠ 0 := (mul_pos hp hq).ne'
  have h : 1 - n / p + n / q = (p * q - n * q + n * p) / (p * q) := by
    field_simp
  rw [h, eq_div_iff hnp, div_eq_zero_iff, or_iff_left hpq]
  constructor <;> intro h1 <;> linarith
```
:::
