---
title: 答案与解法
---

## 自我检测

::: answer chk:fub-rectangles
1. 当$0 \le x \le 1$时，$E_x = [0, x]$；其余$x$时，$E_x = \emptyset$。当$0 \le y \le 1$时，$E^y = [y, 1]$；其余$y$时，$E^y = \emptyset$。
2. 对角线是连续映射$(x, y) \mapsto x - y$的零点集，因此是闭集。由@prop:fub-borel-plane可知，它属于$\mathcal{B}(\mathbb{R}) \otimes \mathcal{B}(\mathbb{R})$。
3. 是。映射$(x, y) \mapsto x - y$连续，且$\mathbb{Q}$是博雷尔集，所以$\{f = 1\}$是博雷尔集。截面$f_x$是可数集$x + \mathbb{Q}$的示性函数。因此对每个$x$都有$\int f_x \, dm = 0$。
:::

::: answer chk:fub-product-measure
1. 每个点的质量是$\frac12 \cdot \frac12 = \frac14$，所以答案为$\frac34$。
2. 问题出在补集这一步。差$\nu(Y) - \nu(E_x)$要求$\nu(Y) < \infty$，而只有当积分有限时才能相减。因此$\mu$在那里也必须是有限的。
3. $\int_0^1 m(E_x) \, dx = \int_0^1 x \, dx = \frac12$，且$\int_0^1 m(E^y) \, dy = \int_0^1 (1 - y) \, dy = \frac12$。
:::

::: answer chk:fub-tonelli
1. $\int_0^1 (x + y)^2 \, dx = \frac{(1 + y)^3 - y^3}{3} = \frac13 + y + y^2$，其在$y$上的积分是$\frac13 + \frac12 + \frac13 = \frac76$。由对称性，另一种顺序也得到$\frac76$。
2. 被积函数为正且连续，因此可以应用托内利定理。内层积分是$\int_0^1 (x + y)^{-3/2} \, dx = 2 y^{-1/2} - 2 (1 + y)^{-1/2}$，其在$y$上的积分是$\big[ 4 \sqrt y - 4 \sqrt{1 + y} \big]_0^1 = 8 - 4 \sqrt 2 \approx 2.34$。
3. 证明用简单函数$\varphi_n \ge 0$递增到$f$，并用单调收敛定理。两者都要求$f \ge 0$。函数有正有负时，积分也可能出现$\infty - \infty$。
:::

::: answer chk:fub-fubini
1. $|f| \le (x + y) e^{-x - y}$，且由托内利定理$\int (x + y) e^{-x - y} = 2 \int_0^\infty x e^{-x} \, dx \int_0^\infty e^{-y} \, dy = 2$。所以$f$是可积的。然后$\int f = \int\!\!\int x e^{-x - y} - \int\!\!\int y e^{-x - y} = 1 - 1 = 0$。
2. 在$x$的$\mu$-零集上，$f_x$不一定可积。于是$\int f_x^+ \, d\nu$和$\int f_x^- \, d\nu$都可以是$\infty$，它们的差无意义。
3. 利用投影 $\pi_1(x, y) = x$ 和 $\pi_2(x, y) = y$，函数 $h$ 是 $f \circ \pi_1$ 与 $g \circ \pi_2$ 的乘积，因此是可测的。Tonelli 定理给出 $\int |h| = \int |f| \int |g| < \infty$。然后 @eq:fub-fubini 给出 $\int h = \int f(x) \big( \int g \big) dx = \int f \int g$。
:::

::: answer chk:fub-counterexamples
1. 第$m$行的和是$b_{mm} = 1$+$b_{m, m+1} = -1$=$0$。第$1$列只有$b_{11} = 1$，第$n \ge 2$列是$b_{n-1, n} = -1$加$b_{nn} = 1$。所以按行求和得$0$，按列求和得$1$。该数组是$a_{mn}$的转置，两者结果互换。
2. 依商的法则，$\frac{\partial}{\partial y} \frac{y}{x^2 + y^2} = \frac{(x^2 + y^2) - 2 y^2}{(x^2 + y^2)^2} = \frac{x^2 - y^2}{(x^2 + y^2)^2}$。
3. 都不是。每个答案对一种积分次序都是对的，而两者不同。@thm:fub-product-measure的乘积测度要求两个测度都是σ-有限的，而$[0, 1]$上的计数测度不是。
:::

::: answer chk:fub-uses
1. 对于$0 \le t < 1$，$\{x \in [0, 1] : x^2 > t\} = (\sqrt t, 1]$，其测度为$1 - \sqrt t$。对于$t \ge 1$，该集合为空集。所以$\int_0^1 x^2 \, dx = \int_0^1 (1 - \sqrt t) \, dt = 1 - \frac23 = \frac13$。
2. $(\mathbf{1}_{[0, 1]} * \mathbf{1}_{[0, 2]})(x) = m\big([x - 1, x] \cap [0, 2]\big)$。它在$[0, 1]$上等于$x$，在$[1, 2]$上等于$1$，在$[2, 3]$上等于$3 - x$，在其余地方为$0$。其积分是$\frac12 + 1 + \frac12 = 2 = 1 \cdot 2$，正如@eq:fub-convolution所述。
3. 在交换$x$与$s$的顺序时，Tonelli定理允许这样做，无需检验可积性，因为被积函数是非负的。
:::

::: answer chk:fub-link-p1
1. $U_3$取数位$d_r$，其中$r = 8 (2j + 1)$，即$d_8, d_{24}, d_{40}, \dots$。
2. 各数位是$d_1 = 1$、$d_2 = 0$、$d_3 = 1$、$d_4 = 1$、$d_5 = 0$、$d_6 = 1$。$U_0$的前几位是$d_1, d_3 = 1, 1$，$U_1$的前几位是$d_2, d_6 = 0, 1$。
3. $\mathbb{E}[X] = 2$。并且$\mathbb{P}(X > t) = 1$在$[0, 1)$上，$\frac23$在$[1, 2)$上，$\frac13$在$[2, 3)$上，在这之后$0$。积分是$1 + \frac23 + \frac13 = 2$。
:::

::: answer chk:fub-strong-law
1. 所有$X_i$的分布相同，所以$\mathbb{P}(X_i > i) = \mathbb{P}(X_1 > i)$。
2. $1.5^n$的值为$1.5$、$2.25$、$3.375$、$5.06$、$7.59$，所以$k_1, \dots, k_5 = 1, 2, 3, 5, 7$。$k_n$按$\alpha^n$的规律增长，因此只有约$\log_\alpha N$个满足$\le N$。这使得在$k_n \ge i$上的和$\sum_n 1/k_n^2$小至$c / i^2$。
3. 第一步中，@prop:fub-tail-formula要求$X_1 \ge 0$。第二步中，$X_1 \mathbf{1}_{\{X_1 \le i\}}$只在$X_1 \ge 0$时随$i$增大。第三步中，估计$X_1^2 \cdot \frac{2}{\max(X_1, 1)} \le 2 X_1$用到$X_1 \ge 0$。第四步中，$T_m$在$Y_i \ge 0$时随$m$增大。
:::

## 练习题

::: solution exr:fub-disc
当$|x| \le 1$时，$E_x = \big[-\sqrt{1 - x^2}, \sqrt{1 - x^2}\big]$；其余$|x| > 1$时，$E_x = \emptyset$。同样，当$|y| \le 1$时，$E^y = \big[-\sqrt{1 - y^2}, \sqrt{1 - y^2}\big]$。所以
$$ m_2(E) = \int_{-1}^{1} 2 \sqrt{1 - x^2} \, dx = \pi , $$
因为$\int_{-1}^1 \sqrt{1 - x^2} \, dx$是半圆的面积，等于$\frac{\pi}{2}$。作代换$x = \sin \theta$，得到$\int_{-\pi/2}^{\pi/2} \cos^2 \theta \, d\theta = \frac{\pi}{2}$。
:::

::: solution exr:fub-xy-triangle
在正方形上，两种顺序都得到$\int_0^1 x \, dx \int_0^1 y \, dy = \frac14$。在三角形上，
$$ \int_0^1 x \Big( \int_0^x y \, dy \Big) dx = \int_0^1 \frac{x^3}{2} \, dx = \frac18, \qquad \int_0^1 y \Big( \int_y^1 x \, dx \Big) dy = \int_0^1 \frac{y - y^3}{2} \, dy = \frac12 \Big( \frac12 - \frac14 \Big) = \frac18 . $$
:::

::: solution exr:fub-dirac-product
对于一个矩形，$(\delta_a \otimes \delta_b)(A \times B) = \delta_a(A) \delta_b(B)$，当$a \in A$和$b \in B$时为$1$，否则为$0$。这是$\delta_{(a, b)}(A \times B)$。两个有限测度在矩形的π系统上一致，该π系统包含$X \times Y$，并生成$\mathcal{A} \otimes \mathcal{B}$。因此，它们相等由@thm:salg-uniqueness。

第二部分中，对$\mu = \delta_a$应用托内利定理，得到$\int f \, d(\delta_a \otimes \nu) = \int_X g \, d\delta_a$，其中$g(x) = \int f(x, y) \, d\nu(y)$。对于可测的$g \ge 0$，有$\int g \, d\delta_a = g(a)$。这对简单$g$显然成立；对所有$g \ge 0$，由@thm:mct-monotone推出。因此，积分等于$g(a) = \int f(a, y) \, d\nu(y)$。
:::

::: solution exr:fub-rectangle-algebra
设$\mathcal{E}$为由有限个两两不相交的可测矩形之并构成的族。它包含$X \times Y$。

- 两个矩形相交形成一个矩形：$(A \times B) \cap (A' \times B') = (A \cap A') \times (B \cap B')$。所以如果$E = \bigcup_i R_i$和$F = \bigcup_j S_j$在$\mathcal{E}$中，则$E \cap F = \bigcup_{i, j} (R_i \cap S_j)$是有限个不相交矩形的并集，并且在$\mathcal{E}$中。
- 矩形的补集是$(A \times B)^c = (A^c \times Y) \cup (A \times B^c)$，它是两个不相交矩形的并。因此，对$\mathcal{E}$中的$E = \bigcup_i R_i$，$E^c = \bigcap_i R_i^c$是有限个$\mathcal{E}$中集合之交。由第一点，它属于$\mathcal{E}$。

一个包含$X \times Y$、且对补和有限交封闭的族，也对有限并封闭，因为$E \cup F = (E^c \cap F^c)^c$。所以$\mathcal{E}$是代数。
:::

::: solution exr:fub-bad-cube
对于固定的$x > 0$，
$$ \frac{\partial}{\partial y} \frac{y}{(x + y)^2} = \frac{(x + y) - 2y}{(x + y)^3} = \frac{x - y}{(x + y)^3} = f(x, y) . $$
所以 $\int_0^1 f(x, y) \, dy = \frac{1}{(1 + x)^2}$，且 $\int_0^1 \frac{dx}{(1 + x)^2} = 1 - \frac12 = \frac12$。由于 $f(y, x) = -f(x, y)$，另一种顺序得到 $-\frac12$。该函数是连续的，且勒贝格测度是 σ-有限的。因此不满足的条件是可积性：$\int |f| \, dm_2 = \infty$。如果 $f$是可积的，那么 @thm:fub-fubini将给出相同的结果。
:::

::: solution exr:fub-power-log
对于$0 < x < 1$，$\frac{\partial}{\partial y} x^y = x^y \ln x$，所以
$$ \frac{x^b - x^a}{\ln x} = \int_a^b x^y \, dy . $$
函数$x^y$在$(0, 1) \times [a, b]$上连续且为正。根据托内利定理，
$$ \int_0^1 \frac{x^b - x^a}{\ln x} \, dx = \int_a^b \Big( \int_0^1 x^y \, dx \Big) dy = \int_a^b \frac{dy}{1 + y} = \ln \frac{1 + b}{1 + a} . $$
:::

::: solution exr:fub-sinc
对于$x > 0$，$\int_0^\infty e^{-xy} \, dy = \frac1x$。函数$e^{-xy} \sin x$连续。由托内利定理，
$$ \int_0^R \int_0^\infty e^{-xy} |\sin x| \, dy \, dx = \int_0^R \frac{|\sin x|}{x} \, dx \le R . $$
所以它在$(0, R) \times (0, \infty)$上可积，且弗比尼定理允许改变积分顺序。由$-e^{-yx} \frac{y \sin x + \cos x}{1 + y^2}$在$x$中的导数，即为$e^{-yx} \sin x$。
$$ \int_0^R e^{-xy} \sin x \, dx = \frac{1 - e^{-Ry} (y \sin R + \cos R)}{1 + y^2} . $$
对$y$积分，代入$\int_0^\infty \frac{dy}{1 + y^2} = \frac{\pi}{2}$，得到公式。对于极限，$|y \sin R + \cos R| \le 1 + y$和$\frac{1 + y}{1 + y^2} \le 1 + y$，因此最后一个积分至多为$\int_0^\infty e^{-Ry} (1 + y) \, dy = \frac1R + \frac{1}{R^2}$。它趋近于$0$。
:::

::: solution exr:fub-layer-exp
左边是 $\int_0^\infty e^{-x} \, dx = 1$。对于 $0 < t < 1$，$\{e^{-x} > t\} = [0, -\ln t)$，其测度为 $-\ln t$。对于 $t \ge 1$，该集合为空集。右边是 $\int_0^1 (-\ln t) \, dt = \big[ t - t \ln t \big]_0^1 = 1$。
:::

::: solution exr:fub-layer-powers
对于每一个$x$，
$$ |f(x)|^p = \int_0^{|f(x)|} p t^{p - 1} \, dt = \int_0^\infty p t^{p - 1} \mathbf{1}_{\{|f(x)| > t\}} \, dt . $$
集合$\{(x, t) : |f(x)| - t > 0\}$属于$\mathcal{A} \otimes \mathcal{B}(\mathbb{R})$，因为$|f(x)| - t$是$(x, t)$的两个可测函数之差。所以被积函数可测，且$\ge 0$，由托内利定理得
$$ \int |f|^p \, d\mu = \int_0^\infty p t^{p - 1} \mu\{|f| > t\} \, dt = \int_0^\infty p t^{p - 1} \lambda_f(t) \, dt . $$
当$p = 1$时，这对$|f|$就是@eq:fub-layer-cake。
:::

::: solution exr:fub-uniform-pair
由于$X$和$Y$相互独立，$(X, Y)$的联合分布律为$m \otimes m$在$[0, 1]^2$上。函数$|x - y|$是对称的，所以
$$ \mathbb{E}[|X - Y|] = 2 \int_0^1 \int_0^x (x - y) \, dy \, dx = 2 \int_0^1 \frac{x^2}{2} \, dx = \frac13 . $$
$X + Y$的密度是$(\mathbf{1}_{[0, 1]} * \mathbf{1}_{[0, 1]})(s) = m\big([0, 1] \cap [s - 1, s]\big)$。在$[0, 1]$上为$s$，在$[1, 2]$上为$2 - s$，其他处为$0$：这就是@sec:fub-uses的帐篷形。
:::

::: solution exr:fub-graph-null
映射$(x, y) \mapsto y - f(x)$是$\pi_2$与$f \circ \pi_1$之差。对$\mathcal{B}(\mathbb{R}) \otimes \mathcal{B}(\mathbb{R})$而言，二者都可测，这是因为$\mathcal{B}(\mathbb{R}^2)$，由@prop:fub-borel-plane得出。图像$G$是该映射的零点集，因此是 Borel 集。每个截面$G_x = \{f(x)\}$都是一个点，具有$m(G_x) = 0$。由于在 Borel 集上$m_2 = m \otimes m$，@eq:fub-cavalieri给出$m_2(G) = \int m(G_x) \, dx = 0$。
:::

::: solution exr:fub-complete-proof
1. $\lambda$-零测集$E$包含于某个$N \in \mathcal{A} \otimes \mathcal{B}$中，且$(\mu \otimes \nu)(N) = 0$。由@eq:fub-cavalieri，$\int \nu(N_x) \, d\mu = 0$，所以对几乎每个$x$，$\nu(N_x) = 0$。对这样的$x$，$E_x \subseteq N_x$。由于$\nu$完备，$E_x$是$\nu$-可测的，且$\nu(E_x) = 0$。
2. 先求$g$。对$f = \mathbf{1}_F$，若$F = G \cup M$，且$G \in \mathcal{A} \otimes \mathcal{B}$、$M$都在某个零测集内，取$g = \mathbf{1}_G$。由线性性，这对简单$f$成立。一般的$f$是简单$\varphi_n$（@thm:mfn-simple-approx）的极限。对$\varphi_n$取$g_n$，其中$\varphi_n = g_n$在零测集$N_n$之外；令$g = \limsup_n g_n$。则在集合$\bigcup_n N_n$之外（它是零测集）有$f = g$。

   设$E$为使$f \ne g$成立的零测集。由第1部分，对几乎每个$x$，集合$E_x$是$\nu$-零测集。对这样的$x$，在$E_x$之外有$f_x = g_x$。截面$g_x$由@prop:fub-sections可测。由于$\nu$完备，由@prop:mfn-ae-change可知$f_x$是$\nu$-可测的，且$\int f_x \, d\nu = \int g_x \, d\nu$。

   现在对$g$使用@thm:fub-tonelli或@thm:fub-fubini。函数$x \mapsto \int g_x \, d\nu$是$\mathcal{A}$-可测的，且对几乎每个$x$它等于$\int f_x \, d\nu$。由于$\mu$完备，$x \mapsto \int f_x \, d\nu$在其有定义处可测。最后，$\int f \, d\lambda = \int g \, d(\mu \otimes \nu)$，因为在某个$\lambda$-零测集之外有$f = g$。这就对$f$给出@eq:fub-tonelli或@eq:fub-fubini。另一种顺序同理。
:::

::: solution exr:fub-lebesgue-completion
记$\mathcal{L}_2$为$\mathbb{R}^2$的勒贝格集族。

1. $\mathcal{L} \otimes \mathcal{L} \subseteq \mathcal{L}_2$. 由 $A \in \mathcal{L}$。根据 @thm:omeas-regularity 的第 3 和第 5 条，$A = B \cup M$ 与 $B$ 是一个 Borel 集合，且 $M \subseteq Z$、$Z$ 是一个 Borel 集合，满足 $m(Z) = 0$。于是有 $A \times \mathbb{R} = (B \times \mathbb{R}) \cup (M \times \mathbb{R})$。第一个集合是 Borel 集合。第二个集合包含于 $Z \times \mathbb{R}$，即 Borel 集合 $Z \times [-n, n]$ 的并集，每个集合的测度为 $(m \otimes m)(Z \times [-n, n]) = 0$。因此有 $m_2(Z \times \mathbb{R}) = 0$。由于 $m_2$ 是完备的，故有 $A \times \mathbb{R} \in \mathcal{L}_2$。同理可得 $\mathbb{R} \times A' \in \mathcal{L}_2$，因此每个矩形 $A \times A' \in \mathcal{L}_2$。
2. 在$\mathcal{L} \otimes \mathcal{L}$上，$m_2 = m \otimes m$。两者都使$A \times A'$具有测度$m(A) m(A')$：对$m_2$，该集合与博雷尔矩形$B \times B'$只差在某个零测集内。矩形构成π系，且方块$(-n, n]^2$的测度有限。所以@prop:salg-sigma-finite-uniqueness适用。
3. 完备化。再次由@thm:omeas-regularity可知，平面上的每个勒贝格集都是博雷尔集，且包含于某个博雷尔零测集中；正如@sec:omeas-rn所指出的，该证明在$\mathbb{R}^2$中也成立。博雷尔集属于$\mathcal{L} \otimes \mathcal{L}$。所以$\mathcal{L}_2$中的每个集合都属于$\mathcal{L} \otimes \mathcal{L}$的完备化。反之，完备化中的集合是一个$\mathcal{L} \otimes \mathcal{L} \subseteq \mathcal{L}_2$集与某个零测集的一部分之并，且由于$m_2$完备，它属于$\mathcal{L}_2$。由第2部分，测度一致。
:::

::: solution exr:fub-parts
记$\mu = \mu_F$，$\nu = \mu_G$，$S = (a, b]^2$。把$S$分成$S_1 = \{(x, y) \in S : y \le x\}$和$S_2 = \{(x, y) \in S : x < y\}$，二者都是博雷尔集。由于对$x > a$有$G(x) = G(a) + \nu((a, x])$，由托内利定理得
$$ \int_{(a, b]} G \, d\mu = G(a) \big( F(b) - F(a) \big) + \int_{(a, b]} \nu\big((S_1)_x\big) \, d\mu(x) = G(a) \big( F(b) - F(a) \big) + (\mu \otimes \nu)(S_1) . $$
集合$(a, y - \frac1n]$递增到$(a, y)$，所以$\mu((a, y)) = F(y-) - F(a)$。同理，
$$ \int_{(a, b]} F(y-) \, d\nu(y) = F(a) \big( G(b) - G(a) \big) + (\mu \otimes \nu)(S_2) . $$
将两条直线相加。由于$(\mu \otimes \nu)(S_1) + (\mu \otimes \nu)(S_2) = (\mu \otimes \nu)(S) = \big(F(b) - F(a)\big) \big(G(b) - G(a)\big)$，和为$F(b) G(b) - F(a) G(a)$。

对于$F = G = \mathbf{1}_{[0, \infty)}$，$\mu = \nu = \delta_0$。左边是$G(0) + F(0-) = 1 + 0 = 1$，右边是$1 \cdot 1 - 0 \cdot 0 = 1$。若用$F(y)$代替$F(y-)$，左边会是$2$：对角线上的点$(0, 0)$会被计算两次。
:::

::: solution exr:fub-normal
设$d_k(x) = \lfloor b^k x \rfloor - b \lfloor b^{k-1} x \rfloor$。与@thm:fub-binary-digits中一样，集合$\{d_1 = a_1, \dots, d_n = a_n\}$是长度为$b^{-n}$的区间。所以各位数字相互独立，且各自在$\{0, \dots, b - 1\}$上均匀分布。

固定由$j$位数字组成的块$w$和余数$r \in \{0, \dots, j - 1\}$。对$q = 0, 1, \dots$，当从第$qj + r + 1$位起的$j$位数字拼成$w$时令$Z_q = 1$，否则令$Z_q = 0$。各个$Z_q$使用互不相交的数字位，所以相互独立，且$\mathbb{P}(Z_q = 1) = b^{-j}$。由@thm:fub-strong-law，对几乎每个$x$，$\frac1Q \sum_{q < Q} Z_q \to b^{-j}$。满足$p \le n$且余数为$r$的位置有$\frac{n}{j} + O(1)$个。对$j$个余数求和：对几乎每个$x$，$w$开始出现的位置数$p \le n$为$j \cdot \frac{n}{j} b^{-j} + o(n) = n b^{-j} + o(n)$。底数和数字块都只有可数多个，可数多个零测集之并仍是零测集。
:::

::: solution exr:fub-fubini-1907
1. $[0, 1]$上的勒贝格测度完备且有限。由@exr:fub-lebesgue-completion，$m \otimes m$的完备化是$m_2$。所以@thm:fub-complete适用于$f$，并给出该公式。对几乎每个$x$，内积分存在。
2. 集合$\{\frac12\} \times V$包含于$\{\frac12\} \times [0, 1]$，后者具有$m_2$-测度$0 \cdot 1 = 0$。由于$m_2$是完备的，$f$是勒贝格可测的，其测度为$\int f \, dm_2 = 0$。但$f_{1/2} = \mathbf{1}_V$不是勒贝格可测的。在其他每一个$x$处，$f_x = 0$成立。因此该公式成立，但仅对几乎所有的$x$成立。
:::

::: solution exr:fub-tonelli-1909
由 Tonelli 定理应用于$|f| \ge 0$，得到$\int |f| \, d(\mu \otimes \nu) = \int_X \big( \int_Y |f| \, d\nu \big) d\mu < \infty$。所以$f$是可积的，再由@thm:fub-fubini得到@eq:fub-fubini。检验时只需对$|f|$计算一次迭代积分，两种顺序均可。

在本例中，$|f| \le \frac{e^{-y}}{1 + x^2}$，且$\int_0^\infty \int_0^\infty \frac{e^{-y}}{1 + x^2} \, dy \, dx = \frac{\pi}{2}$。所以$f$是可积的。先对$y$积分：$\int_0^\infty e^{-y} \sin(xy) \, dy = \frac{x}{1 + x^2}$。然后
$$ \int f = \int_0^\infty \frac{x}{(1 + x^2)^2} \, dx = \Big[ -\frac{1}{2 (1 + x^2)} \Big]_0^\infty = \frac12 . $$
:::

::: solution exr:fub-compute
每一个$X_i$都具有均值为$1$的指数分布，依据@prop:omeas-quantile。由于$X_0$与$X_1$相互独立，因此$\mathbb{E}[X_0 X_1] = 1$依据@thm:expectation-product-independent。它们的标准差分别为$1$和$\sqrt 3$，所以经过$10\,000$次抽样，样本均值应大致在$1$的$0.03$和$0.05$之间。一次实验使用了来自`Digits(n, s)`的数字，并以种子$s = 1, \dots, 10\,000$分别对应每次抽样的样本，且使用了`Split`，其中包含$k = 4$和$b = 30$。

它给出了$1.004$、$1.018$、$1.020$和$0.985$，以及$X_0 X_1$的$1.020$。抽取$10$、$100$、$1000$和$10\,000$个样本后，$X_0$的运行均值分别为$2.12$、$1.14$、$1.000$和$1.004$。用$b = 30$位数字时，$U_i \le 1 - 2^{-30}$，因此$X_i \le 30 \ln 2 \approx 20.8$总是有限的。
:::

::: solution exr:fub-lean
Mathlib 给出了 s-有限测度的 Tonelli 定理；这类测度包含 σ-有限测度。这里，`lintegral_lintegral_swap`给出的定理只要求二元函数几乎处处可测。

```lean
import Mathlib

open MeasureTheory

theorem swap_order {α β : Type*} [MeasurableSpace α] [MeasurableSpace β]
    {μ : Measure α} {ν : Measure β} [SFinite μ] [SFinite ν]
    (f : α → β → ENNReal) (hf : Measurable (Function.uncurry f)) :
    ∫⁻ x, ∫⁻ y, f x y ∂ν ∂μ = ∫⁻ y, ∫⁻ x, f x y ∂μ ∂ν :=
  lintegral_lintegral_swap hf.aemeasurable
```

代码已使用 Lean 4.36.0 与 Mathlib 检查过。
:::
