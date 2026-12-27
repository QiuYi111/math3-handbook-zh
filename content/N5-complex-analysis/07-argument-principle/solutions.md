---
title: 答案与解法
---

## 自测

::: answer chk:argp-log-derivative
1. 由@eq:argp-log-rules，得$f'/f = 3/(z - 2) + 1 - 1/(z + 1)$。留数在$2$处为$3$，在$-1$处为$-1$。
2. 函数$\cos z$在$\pi/2$处有单零，所以$(\cos z)'/\cos z$在该点的留数为$1$，依据@prop:argp-log-derivative-residues。因此$\tan z$在该点的留数为$-1$。
3. 当$|z|$很大时，$\frac{p'}{p} = \frac{2}{z} \big( 1 - \frac{1}{z} \big) \big( 1 - \frac{2}{z} + \frac{5}{z^2} \big)^{-1} = \frac{2}{z} \big( 1 - \frac{1}{z} \big) \big( 1 + \frac{2}{z} - \frac{1}{z^2} + \dots \big) = \frac{2}{z} + \frac{2}{z^2} - \frac{6}{z^3} + \dots$。因此$s_1 = 2$和$s_2 = -6$。根为$1 \pm 2i$，确实$(1 + 2i)^2 + (1 - 2i)^2 = -6$。
:::

::: answer chk:argp-principle
1. 在$D(0, 4)$中，函数$\tan z$有简单零点$0$和$\pm \pi$，以及简单极点$\pm \pi/2$。下一个极点$\pm 3\pi/2$的模大于$4$。积分是$3 - 2 = 1$。
2. 一个多项式没有极点，仅有有限个零点。当$R$大于所有零点的模时，该圆包含所有零点，且它们的阶数之和为$n$。
3. $f$的零点是$-1/10$的五个五次方根，其模为$10^{-1/5} \approx 0.63 < 1$。因此，该圆的像绕$0$转了$5$圈。
:::

::: answer chk:argp-rouche
1. 在$|z| = 1$上，$|z^4 + 3| \le 4 < 6 = |6z|$成立，因此多项式在$\mathbb{D}$内的零点与$6z$的零点一样多，即一个。在$|z| = 2$上，$|6z + 3| \le 15 < 16 = |z^4|$成立，因此它在$D(0, 2)$内有四个零点。
2. 在$|z| = 1$，$|z^6 + z - 1| \le 3 < 5 = |{-5z^4}|$。所以$\mathbb{D}$有四个零。
3. 取$f(z) = z$和$g(z) = 2z$时，在圆周上$|f - g| = 1 = |f|$，因此严格不等式不成立。把两个函数的角色互换，可得$|g - f| = 1 < 2 = |g|$，此时定理适用。两个函数在$\mathbb{D}$内各有一个零点。
:::

::: answer chk:argp-open-mapping
1. 一个包含$0$的圆也包含$\varepsilon$和$-\varepsilon$，当$\varepsilon > 0$较小时，它们的平方相同。在右半平面，$z^2 = w^2$给出$z = \pm w$，而$-w$不在$w$所在的半平面内。
2. 像$f(U)$位于圆$|w| = c$上，而圆内放不下任何一个圆盘。若$f$不是常数，则由@thm:argp-open-mapping，$f(U)$将是开集且非空，这是不可能的。因此$f$是常数。
3. 对每个满足$|w| < 1$的$w$，都存在平方根$z$满足$|z| = |w|^{1/2} < 1$。因此它的像是单位圆盘，是开集。
:::

::: answer chk:argp-hurwitz
1. $\cos(z/n)$的零点是$n \pi (k + 1/2)$，其最小模为$n\pi/2 > R$。极限是常数$1$，它没有零点；对足够大的$n$，@thm:argp-hurwitz在$D(0, R)$外的圆盘中也无零点。
2. $f_n$的零点是$0$和$\pm \sqrt{3/n}$，极限$z^3$在$0$处有$3$阶零点。当$n > 12$时，$\sqrt{3/n} < 1/2$，因此$f_n$在$D(0, 1/2)$内有三个零点，与$z^3$的零点数相同。
3. 是的，极限是$z$。每个$f_n$都是单叶的：由$f_n(z) = f_n(w)$得$(z - w)(1 + (z + w)/n) = 0$，且$|z + w| < 2 \le n$。这与@cor:argp-univalent-limits一致。
:::

::: answer chk:argp-counting
1. 零点$0$和$\pm 1$位于$D(0, 2)$内，因此积分值为$s_2 = 0 + 1 + 1 = 2$。
2. 由@eq:argp-newton，$e_1 = 0$，$e_2 = (0 - 2)/2 = -1$和$3 e_3 = e_2 s_1 - e_1 s_2 + s_3 = 0$。该多项式是$z^3 - z$，其零点为$0$和$\pm 1$。
3. 由于$\pi > 3$，$\sin z$在$D(0, 3)$内的唯一零点是$0$。该积分等于幂和$s_1 = 0$。
:::

::: answer chk:argp-stability
1. 第一个是$(z + 1)^3$，零点全在$-1$处，因此稳定。第二个中$a b = 2 < 3 = c$，所以不稳定。其零点接近$-1.28$和$0.14 \pm 1.53 i$。
2. 若$c = 0$，则$0$是零点。若$b = 0$且$c > 0$，则零点$\pm i \sqrt c$位于虚轴上。否则$p(iy) = (c - y^2) + i b y$无零点。当$b > 0$且$c > 0$时，曲线从下半平面方向$-1$出发，经过负虚轴上的点$c > 0$，再经过正虚轴，然后回到上半平面方向$-1$。幅角增加$2\pi$，所以$L - R = 2$且$L = 2$。当$b < 0$时，曲线沿相反方向运行，幅角变化为$-2\pi$，于是$R = 2$。当$c < 0$时，曲线始终位于左半平面，幅角变化为$0$，于是$L = R = 1$。
3. 由三次方程的判据，它稳定的充要条件是$k > 0$且$2 \cdot 3 > k$，即$0 < k < 6$。
:::

## 习题

::: solution exr:argp-rouche-polynomials
对$z^4 - 5z + 1$：在$|z| = 1$上，$|z^4 + 1| \le 2 < 5 = |5z|$，因此$\mathbb{D}$内有一个零点，圆周上没有零点。在$|z| = 2$上，$|5z - 1| \le 11 < 16 = |z^4|$，所以四个零点都在$D(0, 2)$内。因此圆环内有三个零点。其中两个的模为$1.75$，另一个零点的模为$1.64$，第四个零点接近$0.2$。

对$z^6 + 4z^2 - 1$：在$|z| = 1$上，$|z^6 - 1| \le 2 < 4 = |4z^2|$，因此$\mathbb{D}$内有两个零点。在$|z| = 2$上，$|4z^2 - 1| \le 17 < 64$，所以六个零点都在$D(0, 2)$内，其中四个位于圆环内。事实上，$w = z^2$满足$w^3 + 4w - 1 = 0$，该方程有一个接近$0.246$的实根和两个模为$2.015$的复根。
:::

::: solution exr:argp-index-picture
由@eq:argp-w-points可知，对$\gamma = C(0, 1)$而言，$\mathbb{D}$中解的个数是$n(f \circ \gamma, w)$的索引。像曲线与从$w$出发的射线相交，计交点数，如@eq:argp-winding所示。点$w = 2$位于两个环之间，索引为$1$。点$w = -0.3$位于小环内部，索引为$2$。点$w = 4$位于大环外部，索引为$0$。对$w = -0.3$的直接验证：三次方程$f + 0.3$在$\mathbb{D}$内有两个零点，分别在$0.82 - 0.15i$和$-0.17 - 0.29i$附近，还有一个在$1.66$附近。
:::

::: solution exr:argp-residues
对于第一个函数$f(z) = (z - 1)^2 / \big( (z - i)^3 (z + i)^2 \big)$，由于$z^2 + 1 = (z - i)(z + i)$且一个因子$z + i$被约去。由@prop:argp-log-derivative-residues知，$f'/f$在$1$处有留数$2$，在$i$处有留数$-3$，在$-i$处有留数$-2$。

对$\sin z/z^3$，有$f'/f = \cot z - 3/z$。它在$k\pi$处有单极点，对$k \ne 0$的留数为$1$；在$0$处的留数为$1 - 3 = -2$，即$f$在$0$处的极点阶数取负号。

对于$\cos(\pi z)$，$f'/f = -\pi \tan(\pi z)$。它在点$k + 1/2$、$k \in \mathbb{Z}$处有简单极点，每个极点的留数为$1$。
:::

::: solution exr:argp-quintic
在$|z| = 1/2$上，$|z^5 + 1| \le 1 + 1/32 < 7.5 = |15 z|$，所以$D(0, 1/2)$中有一个零点。在$|z| = 3/2$上，$|z^5 + 1| \le 7.6 + 1 < 22.5 = |15 z|$，所以$D(0, 3/2)$中有一个零点。在$|z| = 2$上，$|15 z + 1| \le 31 < 32 = |z^5|$，所以五个零点都在$D(0, 2)$中。三个圆上没有零点，因为不等式是严格的。因此$3/2 < |z| < 2$的环形区域中有四个零点。它们的模为$1.96$和$1.98$，各出现两次。
:::

::: solution exr:argp-exp-power
设$f(z) = 3z^n$，$g(z) = 3z^n - e^z$。在$|z| = 1$上，$|f - g| = |e^z| = e^{\operatorname{Re} z} \le e < 3 = |f|$。由@thm:argp-rouche知，$g$在$\mathbb{D}$中有$n$个零点，计重数。在零点处，$e^z = 3z^n$，所以$g'(z) = 3n z^{n - 1} - e^z = 3 z^{n - 1} (n - z)$。这里$z \ne 0$，因为$g(0) = -1$；$z \ne n$，因为$|z| < 1$。所以$g'(z) \ne 0$，这$n$个零点都是单零点且互不相同。
:::

::: solution exr:argp-injective-entire
1. 单射函数不是常数函数。由@thm:argp-open-mapping知，$f(\mathbb{D})$是开集。假设$g(z) = f(1/z)$在$0$处有本质奇点。由@thm:laur-casorati-weierstrass知，$g(\{ 0 < |z| < 1 \}) = f(\{ |z| > 1 \})$在$\mathbb{C}$中稠密，因此与开集$f(\mathbb{D})$相交。于是$f(z) = f(w)$，且$|z| > 1 > |w|$，与单射性矛盾。
2. 所以$g$在$0$处有可去奇点或极点。如果是可去奇点，则$f$在$\mathbb{D}$外和$\bar{\mathbb{D}}$上有界，由@thm:cif-liouville知$f$是常数，这不可能。所以$f$在$\infty$处有极点，由@thm:laur-entire-polynomial知它是多项式。如果它的次数$d$至少为$2$，那么$f - f(0)$有$d$个零点，计重数。单射性只允许零点$0$，其阶为$d \ge 2$，所以$f'(0) = 0$，与@prop:argp-univalent-derivative矛盾。因此$d = 1$。
:::

::: solution exr:argp-open-z2
1. 如果$|z| < r$，那么$|z^2| < r^2$。如果$w = \rho e^{i\theta}$且$\rho < r^2$，那么$z = \rho^{1/2} e^{i\theta/2}$有$z^2 = w$和$|z| < r$。在半圆盘上，$z = \rho e^{i\theta}$且$0 < \rho < 1$、又$|\theta| < \pi/2$，而$z^2 = \rho^2 e^{2i\theta}$且$|2\theta| < \pi$。这些是$\mathbb{D}$中不在半直线$(-1, 0]$上的点，每一点都来自唯一一个$z$。
2. 设$|w - a^2| < r(2|a| - r)$，并设$\pm z$为$w$的平方根。令$u = z - a$，$v = -z - a$。则$uv = a^2 - w$，$u + v = -2a$，所以$|u| + |v| \ge 2|a|$。设$m = \min(|u|, |v|)$。如果$m \ge r$，那么要么$m \le |a|$且$|uv| \ge m(2|a| - m) \ge r(2|a| - r)$，因为$t(2|a| - t)$在$[0, |a|]$上递增；要么$m > |a|$且$|uv| \ge m^2 > |a|^2 \ge r(2|a| - r)$。这两种情况都与$|uv| = |w - a^2| < r(2|a| - r)$矛盾。所以$w$有一个平方根在$D(a, r)$中。
3. $(-1, 1)$的像是$[0, 1)$，其中不含以$0$为中心的区间。没有实数对应的是这一步：当$w$接近$f(a)$时，方程$f(z) = w$在$a$附近有$m$个复解，由@thm:argp-local-form可知；但当$w < 0$时，方程$x^2 = w$没有实数解。
:::

::: solution exr:argp-stable-cubic
对$z^3 + 4z^2 + 5z + 2$，$\Delta_1 = 4$，$\Delta_2 = 20 - 2 = 18$和$\Delta_3 = 2 \cdot 18 = 36$。它是稳定的。事实上它是$(z + 1)^2 (z + 2)$。

对$z^3 + z^2 + 4z + 30$，$\Delta_2 = 4 - 30 < 0$，所以它不稳定。事实上$-3$是一个零点，多项式为$(z + 3)(z^2 - 2z + 10)$，零点为$1 \pm 3i$。所以$L = 1$，$R = 2$。在轴上，$p(iy) = (30 - y^2) + i y (4 - y^2)$。当$y \to -\infty$时，点沿$i$方向趋向$\infty$；当$y \to \infty$时，沿$-i$方向。中间它在$y = -\sqrt{30}$处穿过正虚轴，在$y = -2, 0, 2$处三次穿过正实轴，而不绕$0$转，并在$y = \sqrt{30}$处穿过负虚轴。辐角从$\pi/2$变到$-\pi/2$，变化量为$-\pi = \pi (L - R)$。

对$z^4 + 2z^3 + 3z^2 + 2z + 1$，Hurwitz矩阵的各行为$(2, 2, 0, 0)$，$(1, 3, 1, 0)$，$(0, 2, 2, 0)$和$(0, 1, 3, 1)$。各阶主子式为$\Delta_1 = 2$，$\Delta_2 = 4$，$\Delta_3 = 4$和$\Delta_4 = 4$，所以它是稳定的。事实上它是$(z^2 + z + 1)^2$。
:::

::: solution exr:argp-one-root
乘以$e^{z}$：解是$g(z) = e^{\lambda} z - e^{z}$的零点。设$f(z) = e^\lambda z$。在$|z| = 1$上，$|f - g| = |e^z| \le e < e^\lambda = |f|$。由@thm:argp-rouche知，$g$在$\mathbb{D}$中有一个零点，$f$也有一个。在$[0, 1]$上，实函数$x e^{\lambda - x} - 1$在$0$处为$-1$，在$1$处为$e^{\lambda - 1} - 1 > 0$。所以它在$(0, 1)$中有一个零点，这是$\mathbb{D}$中的唯一解。
:::

::: solution exr:argp-principle-direct
在 $\bar D(c, r)$ 附近，$f$ 是亚纯的，且在 $C(c, r)$ 上没有零点或极点。零点和极点是孤立的，因此在 $\bar D(c, r)$ 内只有有限多个，且存在 $r' > r$，使得这些零点和极点都不在 $r \le |z - c| < r'$ 内。设 $a_j$ 为 $D(c, r)$ 内的零点，$b_k$ 为极点，且按其阶数重复计数。则 $g = f \prod_k (z - b_k) / \prod_j (z - a_j)$ 在这些点处有可去奇点，去除这些奇点后得到的 $g$ 在 $D(c, r')$ 上是无零点的全纯函数。由 @eq:argp-log-rules，
$$ \frac{f'}{f} = \frac{g'}{g} + \sum_j \frac{1}{z - a_j} - \sum_k \frac{1}{z - b_k} . $$
$g'/g$在$D(c, r')$上全纯，所以由@thm:cint-cauchy-disc知，它沿$C(c, r)$的积分等于$0$。对于$|a - c| < r$，$\oint_{C(c, r)} dz/(z - a) = 2\pi i$，因为$C(c, r)$绕$a$的索引为$1$。所以$f'/f$的积分等于零点数减极点数，再乘以$2\pi i$。
:::

::: solution exr:argp-rouche-symmetric
如果$f(z) = 0$在$\Gamma^*$的某点成立，则该不等式给出$|g(z)| < |g(z)|$。所以$f \ne 0$在$\Gamma^*$上成立，同理$g \ne 0$。设$h = g/f$靠近$\Gamma^*$。除以$|f|$得$|1 - h| < 1 + |h|$。三角不等式$|1 - h| \le 1 + |h|$取等号当且仅当$-h$是实数$\ge 0$。所以$h$在$\Gamma^*$上不取$(-\infty, 0]$中的值，因此在开集$W \supseteq \Gamma^*$上也不取。在$W$上，$\operatorname{Log} h$全纯，导数为$h'/h$。所以由@thm:cint-primitive-integral得$\oint_\Gamma h'/h \, dz = 0$，且@thm:argp-rouche证明的结尾给出$f$和$g$的相同计数。
:::

::: solution exr:argp-open-minimum
由于在紧致圆上$|f - f(a)| > 0$，所以$\delta > 0$。设$|w - f(a)| < \delta$。在$C(a, r)$上，$|f - w| \ge |f - f(a)| - |f(a) - w| > 2\delta - \delta = \delta$，而$|f(a) - w| < \delta$。所以$|f - w|$在$\bar D(a, r)$上的最小值在$D(a, r)$的某点取得。如果$f - w$在$D(a, r)$中没有零点，则由@cor:cif-minimum-modulus知，$f - w$在$D(a, r)$上是常数；由@thm:cif-identity知，$f$在$U$上是常数。所以$D(f(a), \delta) \subseteq f(D(a, r))$。

设开集$V \subseteq U$和$a \in V$。则$f - f(a)$的零点是孤立的，所以存在$r > 0$，使得$\bar D(a, r) \subseteq V$且$f \ne f(a)$在$C(a, r)$上成立。这样$f(V)$包含以$f(a)$为中心的圆盘，所以$f(V)$是开集。
:::

::: solution exr:argp-hurwitz-integral
设$\delta = \min_{C(a, r)} |f| > 0$。由@thm:cif-weierstrass知，$f_n \to f$和$f_n' \to f'$在紧致圆上一致成立。当$n$很大时，$|f_n| \ge \delta/2$在圆上成立，并且
$$ \Big| \frac{f_n'}{f_n} - \frac{f'}{f} \Big| = \frac{|f_n' f - f' f_n|}{|f_n| \, |f|} \le \frac{2}{\delta^2} \big( |f_n' - f'| \, |f| + |f'| \, |f - f_n| \big) \to 0 $$
在$C(a, r)$上一致。所以由@thm:cint-estimate知积分收敛。由@thm:argp-argument-principle知，这些积分是$f_n$在$D(a, r)$中的零点个数$N_n$，其极限是$f$的零点个数$N$。收敛的整数序列从某一项起为常数，所以当$n$很大时，$N_n = N$。
:::

::: solution exr:argp-szego
1. 当$j = n - k$时，
$$ \frac{n!}{(nz)^n} s_n(nz) = \sum_{j = 0}^{n} c_{n, j} \, z^{-j} , \qquad c_{n, j} = \frac{n (n - 1) \cdots (n - j + 1)}{n^j} . $$
这里$0 \le c_{n, j} \le 1$，而$c_{n, j} \to 1$对每个固定的$j$成立。对于$|z| \ge \rho > 1$，各项至多为$\rho^{-j}$，这是可求和的，所以和在$|z| \ge \rho$上一致趋于$\sum_j z^{-j} = 1/(1 - 1/z)$。
2. 当$k = n + j$时，
$$ \frac{n!}{(nz)^n} \big( e^{nz} - s_n(nz) \big) = \sum_{j \ge 1} d_{n, j} \, z^j , \qquad d_{n, j} = \frac{n^j}{(n + 1) \cdots (n + j)} . $$
同样$0 < d_{n, j} \le 1$，$d_{n, j} \to 1$；对于$|z| \le \rho < 1$，各项至多为$\rho^j$。所以和在$|z| \le \rho$上一致趋于$z/(1 - z)$。
3. 由Stirling公式，$n! = \sqrt{2\pi n} \, n^n e^{-n} (1 + o(1))$。所以$\big| (nz)^n/(n! \, e^{nz}) \big| = |z|^n e^{n (1 - \operatorname{Re} z)} (2\pi n)^{-1/2} (1 + o(1))$，且其$n$次方根趋于$|z| e^{1 - \operatorname{Re} z} = |z e^{1 - z}|$。
4. 将$K$拆分为紧致部分$K_1 = K \cap \{ |z| \ge 1 \}$、$K_2 = K \cap \{ |z| \le 1, |z e^{1 - z}| \le 1 \}$和$K_3 = K \cap \{ |z| \le 1, |z e^{1 - z}| \ge 1 \}$。在$K_1$上，点具有$|z| \ge \rho > 1$，而第一部分给出$s_n(nz) = \frac{(nz)^n}{n!} \big( \frac{z}{z - 1} + o(1) \big)$，这对大的$n$而言并非$0$。在$K_2$、$|z e^{1 - z}| \le q < 1$和$|z| \le \rho < 1$上，因此由第二部分和第三部分可得
$$ s_n(nz) = e^{nz} \Big( 1 - \frac{(nz)^n}{n! \, e^{nz}} \big( \tfrac{z}{1 - z} + o(1) \big) \Big) , $$
括号内的第二项趋于$0$。在$K_3$上，$|z e^{1 - z}| \ge q > 1$，因此$z \ne 0$，而同样的公式除以$(nz)^n/n!$得到$s_n(nz) \, n!/(nz)^n = -z/(1 - z) + o(1)$，这对大的$n$而言并非$0$。所以$s_n(nz)$零点的每一个极限点都位于该曲线或单位圆上。西格尔通过在$|z| = 1$附近更精细的估计表明，极限点恰好是该曲线上的点，正如@fig:argp-szego所暗示的那样。
:::

::: solution exr:argp-delves-lyness
1. 对于$|z| = r$，$\frac{z^{p + 1}}{z - a} = \sum_{m \ge 0} a^m z^{p - m}$。$(r\omega^k)^{p - m}$在$k$上的平均值是$r^{p - m}$，当$N$整除$p - m$时，否则为$0$。由于$0 \le p < N$，所计的指数是$m = p + jN$、$j \ge 0$。总和是$\sum_j a^{p + jN} r^{-jN} = a^p/(1 - (a/r)^N)$。
2. 由@eq:argp-log-rules，$f'/f = \sum_j 1/(z - a_j) + h$，其中$h = g'/g$，且$g = f / \prod_j (z - a_j)$在$D(0, \rho)$内无零点。和@eq:argp-trapezoid取$c = 0$时是$z_k^{p + 1} f'(z_k)/f(z_k)$的平均值。由第一部分，第一部分给出$\sum_j a_j^p / (1 - (a_j/r)^N)$，它与$s_p$至多相差$\sum_j |a_j|^p \, q^N / (1 - q^N)$，其中$q = \max_j |a_j|/r$。第二部分是$H(z) = z^{p + 1} h(z)$的离散平均值，它在$D(0, \rho)$上全纯，且$H(0) = 0$。由@prop:cif-trapezoid-error（取$n = 0$，半径为$\rho' < \rho$），它至多为$M' (r/\rho')^N / (1 - (r/\rho')^N)$，其中$M' = \max_{C(0, \rho')} |H|$。
3. 如果$s_0$很大，第6步的多项式次数很高，其零点对其系数极为敏感，而这些系数包含了求和过程中的误差。因此，德弗斯和林尼斯将圆盘分割，直到每部分包含几个零点。若一个零点靠近圆周，$q$接近$1$，误差在$N$中衰减缓慢。此外，$f'/f$在零点附近很大，使得求和的各项精度下降。
:::

::: solution exr:argp-count-compute
方格中的零点是：当$h = 1$时为$-0.37$和$0.61$；当$h = 5$和$h = 8$时还有$4.71$；当$h = 9$时还有$6.26 \pm 8.11 i$。因此实际的零点是$2$、$3$、$3$和$5$。

1. 使用减半步长的规则时，函数对$h = 1, 5, 8$的$n = 1$和$n = 4$都返回$2$、$3$、$3$，经过$26$到$68$次计算。对于$h = 9$和$n = 1$，它返回$2$，这是错误的；当$n = 4$时，它返回$5$，经过$60$次计算。
2. 没有减半的情况下，$n = 1$对每个正方形给出$0$。对于$h = 1$，每一个$n \ge 2$产生$2$。对于$h = 5$，$n = 2$和$n = 4$给出$1$，而$n = 8$给出$3$。对于$h = 8$，$n = 2$给出$1$，$n = 4$给出$-1$，而$n = 8$给出$3$。对于$h = 9$，$n = 2$和$n = 4$给出$1$，而$n = 8$给出$5$。
3. 当$f(b)/f(a)$的自变量超过$\pi/4$时，该规则会将步长减半。如果两个端点值的幅角接近，规则无法察觉图像在步长内发生倍数为$2\pi$的旋转。在大正方形中，$e^z$的增长类似于右边缘上的$e^{h}$，且变化迅速，因为$\arg e^{z} = \operatorname{Im} z$。对于$h = 9$和$n = 1$，某些初始步长会因错误的幅角而通过该检验。更精细的起点，或对$|f'|$施加限制以控制步长，可消除此误差。
:::

::: solution exr:argp-lean
定理`AnalyticOnNhd.is_constant_or_isOpen`指出，在预连通开集上解析的函数要么在该集合上为常数，要么将开子集映为开集。整函数在每一点都是解析的。

```lean
example (f : ℂ → ℂ) (hf : Differentiable ℂ f) (h : ¬ ∃ w, ∀ z, f z = w) :
    IsOpen (Set.range f) := by
  have ha : AnalyticOnNhd ℂ f Set.univ := fun z _ => hf.analyticAt z
  rcases ha.is_constant_or_isOpen isPreconnected_univ with ⟨w, hw⟩ | h2
  · exact absurd ⟨w, fun z => hw z (Set.mem_univ z)⟩ h
  · simpa [Set.image_univ] using h2 Set.univ subset_rfl isOpen_univ
```
:::
