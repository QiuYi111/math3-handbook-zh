---
title: 答案与解法
---

## 自我检测

::: answer chk:dgeo-opening
1. 我们有$12\sqrt2 = 16.970\ldots$和$12\sqrt3 = 20.784\ldots$，所以$E(12) = 0.215\ldots$。这大于$E(7) = 0.124\ldots$。
2. $q = 1, \dots, 6$的误差是$\frac12, \frac13, \frac12, \frac13, \frac12, 0$。因此最佳分母是$1$、$2$和$6$。
3. 设$a$和$b$分别为最接近$x$和$y$的整数。则$\lVert x + y \rVert \leq |x + y - a - b| \leq \lVert x \rVert + \lVert y \rVert$。且$\lVert kx \rVert \leq |kx - ka| = |k| \, \lVert x \rVert$。
:::

::: answer chk:dgeo-systems
1. 存在$q \in \mathbb{Z}^3$、$q \neq 0$和$p \in \mathbb{Z}^2$，满足$|q|_\infty \leq 8$和$|Aq - p|_\infty < 8^{-3/2} = 0.044\ldots$。
2. 它是$\infty$，因为$3 \cdot \sqrt2 - 1 \cdot 3\sqrt2 = 0$是一个关系。
3. 它是$q = 12$，且$\lVert 12\sqrt2 \rVert = 0.029\ldots$。当$q < 12$时，最小值为$\lVert 5\sqrt2 \rVert = 0.071\ldots$。取$Q = 20$的定理给出$q \leq 20$。
:::

::: answer chk:dgeo-bad
1. 如果所有坐标都是有理数，且公分母为$d$，则$\max_i\lVert d\alpha_i \rVert = 0$。这并不大于等于$cd^{-1/n}$。
2. $\sqrt2$的另一个共轭是$-\sqrt2$，所以$C = 1 + 2\sqrt2$。利用$d = 1$和$n = 1$得到$c = \frac1{1 + 2\sqrt2} = 0.261\ldots$。
3. 不对。$q = (1, 1)$的形式其值为$1$，因此它到最近整数的距离是$0$。
:::

::: answer chk:dgeo-minima
1. 该格是所有满足$|(x, y)|_\infty = 1$的点$(x, y) \in \mathbb{Z}^2$的集合，其中$x - y$能被$3$整除。这些点是$\pm(1, 1)$。由$(2, -1)$得到第二个方向。所以$\lambda_1 = 1$和$\lambda_2 = 2$。
2. 是的。在由$\mathbb{Z}(1, 0) + \mathbb{Z}(\frac12, \frac{\sqrt3}2)$生成的等边三角形格中，两个极小值都是$1$。
3. 向量$(\pm\frac12, \pm\frac12, \pm\frac12)$在格中，长度为$\frac{\sqrt3}2 < 1$。其中三个线性无关，例如至多有一个负号的那些，负号位置任意。其他非零向量都更长。所以三个极小值都是$\frac{\sqrt3}2$。
:::

::: answer chk:dgeo-second
1. 这里 $\lambda_1 = \frac1s$ 和 $\lambda_2 = s$，所以 $\lambda_1\lambda_2\operatorname{vol} K = \pi$。界限是 $2$ 和 $4$。
2. 由$\delta^{n-1}\lambda_n2^n \leq \lambda_1 \cdots \lambda_n\operatorname{vol} K \leq C_n$得$\lambda_n \leq C_n/(2^n\delta^{n-1})$。
3. 对$i = n$的计算给出$|Sx|_2 \geq |x|_2/\lambda_n$。这只有在$|x|_2 \geq \lambda_n$时才至少为$1$；而像$v_1$这样的短向量不满足它。
:::

::: answer chk:dgeo-transference
1. 椭圆$SB$是单位圆盘$B$经对角矩阵$S$变换（对角元为$2$和$1$）得到的。所以$K^* = S^{-1}B$是椭圆$4x^2 + y^2 \leq 1$。
2. $\Lambda^*$中的点$(y_1, y_2)$满足$2y_1 \in \mathbb{Z}$和$y_1 + y_2 \in \mathbb{Z}$。一个基是$(\frac12, -\frac12), (0, 1)$，余体积是$\frac12$。
3. 我们得到$\frac35 \leq \lambda(\alpha) \leq 1$。
:::

::: answer chk:dgeo-kronecker
1. 整数$a$满足$\frac34a \in \mathbb{Z}$当且仅当$4$整除$a$。所以由@cor:dgeo-kronecker-relations可知，它们正是满足$4\beta \in \mathbb{Z}$的$\beta$。
2. 条件$a_1\sqrt2 + 2a_2\sqrt2 \in \mathbb{Z}$即$a_1 = -2a_2$。所以它们是满足$2\beta_1 - \beta_2 \in \mathbb{Z}$的点。
3. 在第1步中。数$\lVert a \cdot \alpha \rVert$为正，仅当$a \cdot \alpha$不是整数。$\alpha_1, \dots, \alpha_n$的线性无关性只能排除整数$0$。
:::

::: answer chk:dgeo-lll
1. 不。这里$\mu_{21} = \frac12$和$\hat b_2 = (0, 1)$。条件2要求$1 \geq (\frac34 - \frac14) \cdot 4 = 2$，这为假。
2. 因式是 $\sqrt2$。
3. 它们是关系的系数$a_1, \dots, a_n$。如果向量较短，则这些系数较小。
:::

::: answer chk:dgeo-link-lattices
1. 这里$\Lambda_A = \mathbb{Z}^2$，且$g_t(1, 0) = (e^{-t}, 0)$趋于$0$。这与@thm:dgeo-dani一致，因为$0$不是坏逼近的。
2. 这是@cor:dgeo-bad-transpose，连同@thm:dgeo-dani对$A$和对$A^{\mathsf T}$的情形。
:::

## 练习题

::: solution exr:dgeo-sqrt2-sqrt5
$q = 1, 3, 5, 12, 17$的误差是$0.4142\ldots$、$0.2917\ldots$、$0.1803\ldots$、$0.1671\ldots$和$0.0416\ldots$。对于每一个其他的$q \leq 50$，它之前的某个误差至多与之相等。因此这五个是最佳分母。对于$q = 17$，我们有$17\sqrt2 = 24.041\ldots$和$17\sqrt5 = 38.013\ldots$，对应的分数是$\frac{24}{17}$和$\frac{38}{17}$。
:::

::: solution exr:dgeo-ellipse
这里 $|(x, y)|_K^2 = \frac{x^2}9 + 4y^2$。在 $\mathbb{Z}^2$ 的非零点上，最小值是 $\frac19$，在 $\pm(1, 0)$ 处取得，所以 $\lambda_1 = \frac13$。第一轴以外的点有 $y \neq 0$，其值至少为 $4$；而 $(0, 1)$ 处的值为 $4$。所以 $\lambda_2 = 2$。$K$ 的各个半轴是 $3$ 和 $\frac12$，所以 $\operatorname{vol} K = \frac{3\pi}2$，且 $\lambda_1\lambda_2\operatorname{vol} K = \pi$。这些界是 $\frac{2^2}{2!} = 2$ 和 $2^2 = 4$。
:::

::: solution exr:dgeo-square-polar
$x_1y_1 + x_2y_2$ 在 $|x|_\infty \leq 1$ 上的最大值是 $|y_1| + |y_2|$，在 $x_i = \pm1$ 处取得。因此极体是正方形 $|y_1| + |y_2| \leq 1$。

$x_1y_1 + x_2y_2$ 作为 $y$ 的函数，在这个正方形上的值至多为 $\max(|x_1|, |x_2|)$，并且在顶点 $\pm e_1, \pm e_2$ 之一处取到这个值。因此，所得集合的极体就是第一个正方形 $|x|_\infty \leq 1$。
:::

::: solution exr:dgeo-independent
设 $a + b\sqrt2 + c\sqrt3 = 0$，其中 $a, b, c$ 是有理数。则 $(a + b\sqrt2)^2 = 3c^2$，所以 $a^2 + 2b^2 + 2ab\sqrt2$ 是有理数。由于 $\sqrt2$ 是无理数，故 $ab = 0$。若 $b = 0$，则 $a = -c\sqrt3$，所以 $c = 0$ 且 $a = 0$。若 $a = 0$，则 $2b = -c\sqrt6$。数 $\sqrt6$ 是无理数，所以 $c = 0$ 且 $b = 0$。
:::

::: solution exr:dgeo-pigeonhole
存在 $(M + 1)^m$ 个点 $q' \in \mathbb{Z}^m$，其坐标从 $0$ 到 $M$。对每个这样的点，把 $Aq'$ 的坐标模 $1$ 化为 $[0, 1)$。把立方体 $[0, 1)^n$ 切成 $k^n$ 个半开的小立方体，每个边长为 $\frac1k$。由于 $(M + 1)^m > k^n$，两个不同的点 $q'$ 和 $q''$ 会落进同一个小立方体。设 $q = q' - q''$，并设 $p$ 为 $Aq'$ 和 $Aq''$ 的整数部分之差。则 $q \neq 0$，$|q|_\infty \leq M$，且 $|Aq - p|_\infty < \frac1k$。
:::

::: solution exr:dgeo-plane-basis
由 @prop:dgeo-minima-rules 的规则2，可以假定 $K$ 是单位圆盘。设 $x \in \Lambda$，并把 $x = sv_1 + tv_2$ 写成 $s, t$ 为实数的形式。从 $x$ 中减去 $v_1$ 和 $v_2$ 的整数倍后，有 $|s| \leq \frac12$ 和 $|t| \leq \frac12$。我们要证明 $x = 0$。

假设 $t \neq 0$。若 $s = 0$，则 $|x|_2 = |t|\lambda_2 < \lambda_2$。若 $s \neq 0$，则 $sv_1$ 和 $tv_2$ 不平行，所以 $|x|_2 < |s|\lambda_1 + |t|\lambda_2 \leq \lambda_2$。但 $v_1$ 和 $x$ 线性无关，所以 $\max(\lambda_1, |x|_2) \geq \lambda_2$。对 $\lambda_1 < \lambda_2$，这给出 $|x|_2 \geq \lambda_2$。对 $\lambda_1 = \lambda_2$ 也一样成立，因为 $x \neq 0$。这是矛盾。所以 $t = 0$ 且 $|x|_2 = |s|\lambda_1 \leq \frac12\lambda_1$。因此 $x = 0$，且 $\Lambda = \mathbb{Z}v_1 + \mathbb{Z}v_2$。

令$K$为正方形$|x| + |y| \leq 1$以及$h = (\frac12, \frac12)$。范数$|x| + |y|$至少为$1$在$\mathbb{Z}^2$的每个非零点处取得，并且在$\mathbb{Z}^2 + h$处也成立，其中两个坐标的绝对值都至少为$\frac12$。因此$\lambda_1 = \lambda_2 = 1$。向量$e_1, e_2$达到最小值，并且它们生成$\mathbb{Z}^2$，而$h$不包含。该证明对圆盘不成立，因为对该范数而言，三角不等式可以对非平行向量取等号。
:::

::: solution exr:dgeo-four
设 $h = (\frac12, \frac12, \frac12, \frac12)$。$\mathbb{Z}^4$ 中非零向量的长度至少是 $1$，$\mathbb{Z}^4 + h$ 中向量的长度至少是 $(4 \cdot \frac14)^{1/2} = 1$，所以各个极小值都是 $1$。向量 $e_1, e_2, e_3, e_4$ 达到了这些极小值，但它们生成的是 $\mathbb{Z}^4$，它在 $\Lambda$ 中的指数为 $2$。向量 $h, e_1, e_2, e_3$ 的长度也是 $1$。它们生成 $e_4 = 2h - e_1 - e_2 - e_3$，因而是 $\Lambda$ 的一组基。
:::

::: solution exr:dgeo-double-dual
设 $\Lambda = B\mathbb{Z}^n$。由 @eq:dgeo-dual-lattice可知，$\Lambda^*$的矩阵为 $(B^{\mathsf T})^{-1}$。对这个矩阵施行相同的步骤得到矩阵 $B$，因此 $(\Lambda^*)^* = \Lambda$。

若 $x \cdot y$ 对所有 $x \in \Lambda$ 都是整数，则它对所有 $x \in \Lambda'$ 也都是整数。所以 $\Lambda^* \subseteq \Lambda'^*$。子格的指数等于余体积之商（T2，@prop:geon-index）。所以 $\operatorname{covol}(\Lambda') = k\operatorname{covol}(\Lambda)$，而 $\Lambda^*$ 在 $\Lambda'^*$ 中的指数是
$$ \frac{\operatorname{covol}(\Lambda^*)}{\operatorname{covol}(\Lambda'^*)} = \frac{\operatorname{covol}(\Lambda')}{\operatorname{covol}(\Lambda)} = k . $$
:::

::: solution exr:dgeo-box
向量 $e_1, \dots, e_i$ 在 $\frac1{c_i}K$ 中，因为对 $j \leq i$ 有 $\frac{c_j}{c_i} \geq 1$。所以 $\lambda_i \leq \frac1{c_i}$。设 $t < \frac1{c_i}$。位于 $tK$ 中的整数点 $x$ 对 $j \geq i$ 满足 $|x_j| \leq tc_j \leq tc_i < 1$，所以这些坐标是 $0$。因此 $tK$ 至多有 $i - 1$ 个线性无关的整数点，且 $\lambda_i = \frac1{c_i}$。乘积为 $\frac{1}{c_1 \cdots c_n} \cdot 2^nc_1 \cdots c_n = 2^n$。
:::

::: solution exr:dgeo-digits
设 $\alpha = (\log_{10}2, \log_{10}3)$。假定 $a\log_{10}2 + b\log_{10}3 = c$，其中 $a, b, c$为整数。则 $2^a3^b = 10^c = 2^c5^c$。由唯一分解性质 $c = 0$，得 $a = 0$ 和 $b = 0$。因此 $1, \log_{10}2, \log_{10}3$相互独立。

这两个条件是说：$k\log_{10}2$ 模 $1$ 落在 $[\log_{10}3.1, \log_{10}3.2)$ 中，且 $k\log_{10}3$ 模 $1$ 落在 $[\log_{10}2.7, \log_{10}2.8)$ 中。设 $\beta$ 是这对区间的中点，$\varepsilon$ 是较短区间长度的一半。由 @thm:dgeo-kronecker 可知，在任意上界之上都存在这样的 $k$。用精确整数搜索，首次找到的解出现在 $k = 3390$，此时 $2^{3390} = 3102\ldots$ 且 $3^{3390} = 2760\ldots$。
:::

::: solution exr:dgeo-line
我们有 $a \cdot \alpha = (a_1 - a_2)\sqrt2 + a_2$。这恰好是整数，当且仅当 $a_1 = a_2$。由 @cor:dgeo-kronecker-relations 可知，被逼近的点正是那些对所有 $k \in \mathbb{Z}$ 都满足 $k(\beta_1 + \beta_2) \in \mathbb{Z}$ 的点，也就是满足 $\beta_1 + \beta_2 \in \mathbb{Z}$ 的点。
:::

::: solution exr:dgeo-equality
设$K$为八面体$|x_1| + \dots + |x_n| \leq 1$，其体积为$\frac{2^n}{n!}$。对于非零的$x \in \mathbb{Z}^n$，有$|x|_K = |x_1| + \dots + |x_n| \geq 1$，且对所有$i$都有$|e_i|_K = 1$。因此所有极小值均为$1$，其乘积为$\frac{2^n}{n!}$。
:::

::: solution exr:dgeo-lambda-one
*独立性。* 设 $a + b\sqrt2 + c\beta = 0$，其中 $a, b, c$ 是有理数。数 $\beta$ 是超越数（A5，@cor:aclo-liouville-transcendental），所以 $c = 0$。则 $a = b = 0$，因为 $\sqrt2$ 是无理数。

*指数 $\omega$。* 设 $w \geq 1$。对每个整数 $k \geq w + 1$，存在 $p$ 和 $q \geq 2$，使得 $|\beta - \frac pq| < q^{-k}$，所以 $\lVert q\beta \rVert < q^{1-k} \leq q^{-w}$。对固定的 $q$，数 $\lVert q\beta \rVert$ 是正数，且当 $k \to \infty$ 时 $q^{1-k} \to 0$。所以出现无穷多个不同的 $q$。向量 $(0, q)$ 表明，对每个 $w$ 都有 $\omega(\alpha) \geq w$。

*指数 $\lambda$.* 由 @thm:dgeo-khinchin-transference 及 $n = 2$ 和 $\omega = \infty$ 得到 $\lambda(\alpha) \geq 1$。若 $\max(\lVert q\sqrt2 \rVert, \lVert q\beta \rVert) \leq q^{-l}$ 对无穷多个 $q$ 成立，则 $\lVert q\sqrt2 \rVert \leq q^{-l}$ 对无穷多个 $q$ 成立。因此 $\lambda(\alpha) \leq \lambda(\sqrt2) = 1$。
:::

::: solution exr:dgeo-plane-second
若用 $\lambda_1K$ 替换 $K$，乘积不变，而第一个最小值变为 $1$。线性映射把 $v_1$ 映到 $e_1 = (1, 0)$。所以设 $\lambda_1 = 1 = |e_1|_K$，并设 $s = \lambda_2 \geq 1$。

*新凸体。* 设 $K$ 的高度为 $y$，其中 $|y| \leq H$。在高度 $y$ 处，它是一个线段，中心为 $c(y)$，半长为 $m(y)$。这两个函数都连续，因为两个端点分别是 $y$ 的凸函数和凹函数，而 $K$ 是紧的。由对称性，$c(-y) = -c(y)$ 且 $m(-y) = m(y)$。由凸性，$m(0) \geq \frac12(m(y) + m(-y)) = m(y)$。由于 $|e_1|_K = 1$，我们有 $m(0) = 1$，所以对所有 $y$ 有 $m(y) \leq 1$。设
$$ M = \{ (x, sy) : |y| \leq H, \ |x - s\,c(y)| \leq m(y) \} . $$
这是两条曲线之间的紧集，所以它有体积。它是对称的，面积为 $s\operatorname{vol} K$。它包含于 $sK$ 中：对于 $M$ 中的点 $(x, sy)$，从 $\frac xs$ 到 $c(y)$ 的距离至多为 $\frac1sm(y) \leq m(y)$，所以 $(\frac xs, y) \in K$。

*矛盾。* 假设 $s\operatorname{vol} K > 4\operatorname{covol}(\Lambda)$。选取 $t < 1$，使得 $\frac{t^2}4s\operatorname{vol} K > \operatorname{covol}(\Lambda)$。对集合 $\frac t2M$ 应用布利赫特引理，$\frac t2M$ 中有两个不同的点 $z, z'$，满足 $z - z' \in \Lambda$。它们都在凸对称体 $\frac{ts}2K$ 中，所以 $|z - z'|_K \leq ts < \lambda_2$。由 @prop:dgeo-minima-attained 可知，$z - z'$ 是 $e_1$ 的倍数。所以 $z$ 和 $z'$ 的第二个坐标相同，都是 $\frac t2sy$。两点都在 $\frac t2M$ 在这个高度处的线段上，该线段长为 $t\,m(y) \leq t$。所以 $|z - z'|_K \leq t < 1 = \lambda_1$。这对 $\Lambda$ 的非零向量是不可能的。
:::

::: solution exr:dgeo-quantitative
设 $N = n + 1$，并设 $\Lambda$ 为 @eq:dgeo-two-lattices 对应的格。对 $T \geq 1$，设 $K_T$ 为长方体 $|x_0| \leq T^n$，其中对 $i = 1, \dots, n$ 有 $|x_i| \leq \frac1T$，其体积为 $2^N$。对列 $\alpha$ 应用 @lem:dgeo-bad-box，存在 $\delta > 0$，使得对所有 $T \geq 1$ 有 $\lambda_1(K_T, \Lambda) \geq \delta$。由 @cor:dgeo-second-general
$$ \lambda_N(K_T, \Lambda) \leq M , \qquad M = \frac{C_N}{2^N\delta^n} . $$
设 $\kappa = \max(1, \frac N2M)$。对点 $(2\kappa T^n, \beta)$ 应用 @lem:dgeo-round，存在 $q$ 和 $p$，使得
$$ |2\kappa T^n - q| \leq \kappa T^n , \qquad |\beta - q\alpha + p|_\infty \leq \frac\kappa T . $$
所以 $\kappa T^n \leq q \leq 3\kappa T^n$。取 $T = \frac\kappa\varepsilon$，它至少为 $1$。于是 $q \geq 1$，误差至多为 $\varepsilon$，且 $q \leq C\varepsilon^{-n}$，其中 $C = 3\kappa^{n+1}$。这个常数只依赖于 $n$ 和 $\delta$。
:::

::: solution exr:dgeo-khinchin-ends
*第一部分。* 对 $\alpha = (\sqrt[3]2, \sqrt[3]4)$，由 @thm:dgeo-perron 得 $\omega = 2$，由 @cor:dgeo-bad-transpose 得 $\lambda = \frac12$。两端都是 $\frac12$。

对 $\omega = \infty$，左端是 $1$。点 $(\sqrt2, \beta)$ 含有一个刘维尔数 $\beta$，它的 $\lambda = 1$（见 @exr:dgeo-lambda-one）。

右端是$\infty$。有理点达到了它，但也存在$1, \alpha_1, \alpha_2$彼此独立的点。设$\alpha_1$为$10^{-k!}$对所有$k \geq 1$的求和，设$\alpha_2$为对所有偶数$k$的求和。对$q = 10^{K!}$，$q\alpha_1$和$q\alpha_2$中$k \leq K$之后的项至多为$2 \cdot 10^{K!-(K+1)!} = 2q^{-K}$，而其余项都是整数。因此$\lambda = \infty$，再由右不等式得$\omega = \infty$。

现在设有整数$a, b, c$满足$a + b\alpha_1 + c\alpha_2 = 0$。乘以$10^{K!}$，令$\eta_K$和$\eta'_K$为上文中的两部分。则$b\eta_K + c\eta'_K$是整数，且趋于$0$。因此，对所有充分大的$K$，它都是$0$。令$K$为偶数。则$\eta_K \geq 10^{K!-(K+1)!}$，且$\eta'_K \leq 2 \cdot 10^{K!-(K+2)!}$，所以$\eta'_K/\eta_K \to 0$。这就得到$b = 0$。当$\eta'_K > 0$时，也有$c = 0$，于是$a = 0$。

*第二部分，数$\alpha_1$。* 设$a_1 = 2$，并设$a_{k+1} = \lceil q_k^{w-1} \rceil$，其中$q_k$是收敛项的分母。则$q_k^w \leq q_{k+1} \leq (q_k^{w-1} + 1)q_k + q_{k-1} \leq 3q_k^w$。由误差公式（T1，@thm:cfr-error）
$$ \frac{1}{6q_k^w} \leq \frac{1}{2q_{k+1}} \leq \lVert q_k\alpha_1 \rVert \leq \frac{1}{q_{k+1}} \leq \frac{1}{q_k^w} . $$
设$q_k \leq q < q_{k+1}$，其中$k \geq 1$。因为收敛项是最佳逼近（T1，@thm:cfr-best-approximation），所以$\lVert q\alpha_1 \rVert \geq \lVert q_k\alpha_1 \rVert$。于是
$$ \lVert q\alpha_1 \rVert \geq \tfrac16q^{-w} \quad \text{for all } q \geq 1 . $$
对于$q = 1$，这是因为$\alpha_1$介于$\frac13$和$\frac12$之间。

*指数$\omega$。* 向量$(q_k, 0)$表明，对每个$\alpha_2$都有$\omega(\alpha) \geq w$成立。设$w' > w$。由上一个界可知，只有有限多个$a = (a_1, 0)$满足$\lVert a \cdot \alpha \rVert \leq |a|_\infty^{-w'}$。设$a_2 \neq 0$和$h = |a|_\infty$。所有满足$\lVert a_1\alpha_1 + a_2\alpha_2 \rVert \leq h^{-w'}$的$\alpha_2 \in [0, 1]$所成的集合，测度至多为$2h^{-w'}$。满足$|a|_\infty = h$的向量$a$至多有$8h$个，并且$16h^{1-w'}$对$h$的求和收敛，因为$w' > 2$。由博雷尔-坎特利引理（N6，@prop:mct-borel-cantelli），对几乎每个$\alpha_2$，只有有限多个不等式成立。取$w' = w + \frac1j$，其中$j = 1, 2, \dots$。因此，对几乎每个$\alpha_2$都有$\omega(\alpha) = w$。

*指数$\lambda$。* 设$\frac w{w+2} < l < 1$。对$H = 2^j$（其中$j \geq 1$），设$N(H)$为所有满足$H \leq q < 2H$且$\lVert q\alpha_1 \rVert \leq H^{-l}$的$q$的个数。如果对这样的$q$有$\max_i\lVert q\alpha_i \rVert \leq q^{-l}$，那么$q$被计入，并且$\lVert q\alpha_2 \rVert \leq H^{-l}$。使这种情况发生的所有$\alpha_2 \in [0, 1]$所成的集合，测度至多为$2N(H)H^{-l}$。我们证明$N(H)H^{-l}$对所有$H$求和收敛。于是由博雷尔-坎特利引理，对几乎每个$\alpha_2$都有$\lambda(\alpha) \leq l$。

设$\Lambda$为平面上所有$(q, q\alpha_1 - p)$构成的格，设$K$为盒子$|x| \leq 2H$，$|y| \leq H^{-l}$，其面积为$8H^{1-l}$。则$N(H)$至多是$\Lambda$在$K$中的点数。由于面积大于$4$，有$\lambda_1 \leq 1$。设$v_1, v_2$取到最小值。

- 若$\lambda_2 > 1$，则$\Lambda$在$K$中的所有点都是$v_1$的整数倍。它们的个数至多为$1 + 2/\lambda_1$。
- 若$\lambda_2 \leq 1$，设$r$为$\Lambda' = \mathbb{Z}v_1 + \mathbb{Z}v_2$在$\Lambda$中的指数。由所有满足$0 \leq s, t < 1$的$sv_1 + tv_2$构成的平行四边形面积为$r$，且位于$2K$内。用$\Lambda'$在$K$中的一个陪集内的点对它作平移，所得图形互不相交，且都位于$3K$内。因此，一个陪集在$K$中至多有$\frac9r\operatorname{vol} K$个点，$r$个陪集合起来至多有$72H^{1-l}$个。

还需要估计$\lambda_1$的下界。设$v_1 = (q, y)$。若$q = 0$，则$|y| \geq 1 > H^{-l}$，这与$\lambda_1 \leq 1$矛盾。所以$q \neq 0$，并且$|y| \geq \frac16|q|^{-w}$。于是$\lambda_1 \geq \frac{|q|}{2H}$，且$\lambda_1 \geq \frac16H^l|q|^{-w}$。把第一个界的$w$次幂与第二个界相乘。得到$\lambda_1^{w+1} \geq cH^{l-w}$，其中$c > 0$只依赖于$w$。因此存在一个只依赖于$w$的数$C$，使得
$$ N(H)H^{-l} \leq C\bigl(H^{-l} + H^{(w-l)/(w+1) - l} + H^{1-2l}\bigr) . $$
第二个指数是$\frac{w - l(w+2)}{w+1} < 0$。第三个为负，因为$l > \frac w{w+2} > \frac12$。因此对所有$H = 2^j$的求和收敛。

取这样的$l$构成序列，使其极限为$\frac w{w+2}$。对几乎每个$\alpha_2$，我们得到$\omega(\alpha) = w$和$\lambda(\alpha) \leq \frac w{w+2}$。由@thm:dgeo-khinchin-transference知等号成立。对于右端为有限$\omega > 2$的情形，参见 Jarník 的论文。
:::

::: solution exr:dgeo-cube-roots
`examples/T8/lattices`中的程序得到如下列表。

| $q$ | $1$ | $3$ | $7$ | $12$ | $46$ | $177$ | $681$ | $858$ | $2620$ | $5921$ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 错误 | $0.4126$ | $0.2378$ | $0.1806$ | $0.1191$ | $0.0436$ | $0.0300$ | $0.0201$ | $0.0123$ | $0.0092$ | $0.0075$ |
| $\sqrt q \cdot \text{error}$ | $0.413$ | $0.412$ | $0.478$ | $0.412$ | $0.296$ | $0.399$ | $0.525$ | $0.359$ | $0.473$ | $0.574$ |

最小的乘积是$0.2959\ldots$，在$q = 46$处取得。由@cor:dgeo-bad-transpose，所有$q$的乘积都大于一个正的下界。
:::

::: solution exr:dgeo-lean
记`Int.fract t`为$t$的小数部分。平方的编号是$N$的整数部分所成的数对乘以这个小数部分。引理`box_lt`说这样的数小于$N$。引理`close`说，两个落在同一个方框里的数相差一个整数，而且相差小于$\frac1N$。$k$的$N^2 + 1$个值落入$N^2$个平方中，所以其中两个落在同一个平方里。它们的差是$q$。

```lean
import Mathlib.Combinatorics.Pigeonhole
import Mathlib.Algebra.Order.Archimedean.Real.Basic
import Mathlib.Data.Finset.Prod
import Mathlib.Tactic

theorem box_lt {N : ℕ} (hN : 0 < N) (t : ℝ) :
    ⌊(N : ℝ) * Int.fract t⌋₊ < N := by
  have hN' : (0 : ℝ) < N := by exact_mod_cast hN
  have h0 := Int.fract_nonneg t
  rw [Nat.floor_lt (by positivity)]
  nlinarith [Int.fract_lt_one t]

theorem close {N : ℕ} (hN : 0 < N) (s t : ℝ)
    (h : ⌊(N : ℝ) * Int.fract s⌋₊ = ⌊(N : ℝ) * Int.fract t⌋₊) :
    |t - s - ((⌊t⌋ - ⌊s⌋ : ℤ) : ℝ)| < 1 / N := by
  have hN' : (0 : ℝ) < N := by exact_mod_cast hN
  have a := Nat.floor_le (mul_nonneg hN'.le (Int.fract_nonneg s))
  have b := Nat.lt_floor_add_one ((N : ℝ) * Int.fract s)
  have c := Nat.floor_le (mul_nonneg hN'.le (Int.fract_nonneg t))
  have d := Nat.lt_floor_add_one ((N : ℝ) * Int.fract t)
  rw [h] at a b
  have e : t - s - ((⌊t⌋ - ⌊s⌋ : ℤ) : ℝ) = Int.fract t - Int.fract s := by
    push_cast [Int.fract]; ring
  rw [e, abs_lt, neg_lt, lt_div_iff₀ hN', lt_div_iff₀ hN']
  constructor <;> linarith

theorem dirichlet_two (x y : ℝ) (N : ℕ) (hN : 0 < N) :
    ∃ q : ℕ, ∃ a b : ℤ, 0 < q ∧ q ≤ N ^ 2 ∧
      |q * x - a| < 1 / N ∧ |q * y - b| < 1 / N := by
  let f : ℕ → ℕ × ℕ := fun k =>
    (⌊(N : ℝ) * Int.fract (k * x)⌋₊, ⌊(N : ℝ) * Int.fract (k * y)⌋₊)
  have hc : (Finset.range N ×ˢ Finset.range N).card
      < (Finset.range (N ^ 2 + 1)).card := by
    simp [Finset.card_product, sq]
  have hm : ∀ k ∈ Finset.range (N ^ 2 + 1),
      f k ∈ Finset.range N ×ˢ Finset.range N := fun k _ => by
    simp only [f, Finset.mem_product, Finset.mem_range]
    exact ⟨box_lt hN _, box_lt hN _⟩
  obtain ⟨k, hk, l, hl, hne, he⟩ :=
    Finset.exists_ne_map_eq_of_card_lt_of_maps_to hc hm
  wlog hkl : k < l generalizing k l
  · exact this l hl k hk hne.symm he.symm (by omega)
  have h1 := close hN _ _ (congrArg Prod.fst he)
  have h2 := close hN _ _ (congrArg Prod.snd he)
  have hq : ((l - k : ℕ) : ℝ) = l - k := by
    rw [Nat.cast_sub hkl.le]
  have hl' := Finset.mem_range.mp hl
  refine ⟨l - k, ⌊(l : ℝ) * x⌋ - ⌊(k : ℝ) * x⌋,
    ⌊(l : ℝ) * y⌋ - ⌊(k : ℝ) * y⌋, by omega, by omega, ?_, ?_⟩
  · rw [hq, sub_mul]; exact h1
  · rw [hq, sub_mul]; exact h2
```
:::
