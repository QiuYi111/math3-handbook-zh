---
title: 答案与解法
---

## 自我检查

::: answer chk:hip-opening
1. $(\frac12, \frac16)$ 和 $(\frac14, \frac14)$ 的中点是 $(\frac38, \frac{5}{24})$。所以 $p = \frac83$，$q = \frac{24}{5}$。
2. 取 $p = \frac43$、$p_0 = 1$、$p_1 = 2$，有 $\frac34 = 1 - \frac{\theta}{2}$，所以 $\theta = \frac12$。因此 $\lVert f \rVert_{4/3} \le 4^{1/2} \cdot 1^{1/2} = 2$。
:::

::: answer chk:hip-three-lines
1. 在直线 $\operatorname{Re} z = x$ 上，数 $|1 + z|$ 在 $y = 0$ 处最小。所以 $M_x = \frac{1}{1 + x}$，$\log M_x = -\log(1 + x)$ 的二阶导数是 $\frac{1}{(1 + x)^2} > 0$。
2. 由 @eq:hip-three-lines，对 $0 < x < 1$ 有 $M_x = 0$。由连续性，在 $S$ 上有 $F = 0$。
3. 在 $S$ 上有 $|e^{z^2}| = e^{x^2 - y^2} \le e$，所以 $e^{z^2}$ 有界。函数 $e^{-z^2}$ 的模是 $e^{y^2 - x^2}$。它满足增长条件 @eq:hip-growth，但它在两侧都无界。所以不存在这样的数 $M_0$ 和 $M_1$，命题没有给出任何结论。
:::

::: answer chk:hip-riesz-thorin
1. $\frac1p = \frac23 + \frac13 \cdot \frac13 = \frac79$ 和 $\frac1q = \frac23 \cdot \frac12 + \frac13 \cdot \frac16 = \frac{7}{18}$。因此 $T$ 将 $L^{9/7}$ 映到 $L^{18/7}$，范数至多为 $8^{2/3} \cdot 1^{1/3} = 4$。
2. 在 $F(z)$ 的公式中，$T f_z$ 是固定函数 $T 1_{A_k}$ 的线性组合，系数关于 $z$ 解析。最后一步在 $T s_n = T g_n + T h_n$ 中又用了一次。
3. 由矩阵的对称性，只需取 $x = (1, a)$，其中 $0 \le a \le 1$。比值为 $R(a) = \big( (1 + a)^{4/3} + (1 - a)^{4/3} \big)^{3/4} (1 + a^4)^{-1/4}$。令 $u = (1 + a)^{1/3}$，$v = (1 - a)^{1/3}$。对 $0 < a < 1$，$\log R$ 的导数只在 $(u - v)(1 + a^4) = a^3 (u^4 + v^4)$ 时为零。由于 $u^4 + v^4 = (1 + a) u + (1 - a) v$，这等价于 $u - v = a^3 (u + v)$。令 $r = \frac vu$，则 $a = \frac{1 - r^3}{1 + r^3}$。于是 $(1 - r)(1 + r^3)^3 = (1 + r)(1 - r^3)^3$。两边除以 $(1 - r)(1 + r) r^4$，再令 $s = r + \frac1r$。结果是 $(s + 2)(s - 1)^3 = (s - 2)(s + 1)^3$，即 $s^2 = 5$。所以 $s = \sqrt5 = \varphi + \frac1\varphi$，又因 $0 < r < 1$ 有 $r = \frac1\varphi$。唯一的临界点是 $a = \frac1\varphi$：在这里 $1 + a = \varphi$，$1 - a = \varphi^{-2}$，所以 $r^3 = \varphi^{-3}$。由 @ex:hip-real-complex 得 $R = \sqrt3$ 在此点成立。在 $a = 0$ 和 $a = 1$ 处，比值为 $2^{3/4} < \sqrt3$。所以 $\sqrt3$ 是最大值。
:::

::: answer chk:hip-kernels
1. $\frac1q = \frac23 + \frac56 - 1 = \frac12$，所以 $q = 2$。
2. 范数至多为$2^{2/3} \cdot 8^{1/3} = 2^{5/3} = 3.1748$。
3. 它是$\frac{\pi}{\sin(\pi/4)} = \pi \sqrt2 = 4.4429$。
:::

::: answer chk:hip-marcinkiewicz
1. 当 $1 < p < 3$ 时。
2. $\frac1p = \frac12 + \frac14 = \frac34$，$\frac1q = \frac14$，所以 $p = \frac43$，$q = 4$。这里 $r_0 = 2$，且略去 $q_1 = \infty$ 项。所以 $C = 2 \big( \frac{4 \cdot 2}{4 - 2} \big)^{1/4} = 2\sqrt2$。
3. 设 $s' \le p < \infty$，$\frac1r = \frac1p + \frac1s$，使 $r \ge 1$，并设 $\lVert f \rVert_p = 1$。若 $x^{-1/s} |f(x)| > \alpha$，则 $x^{-1/s} > t$ 或 $|f(x)| > \frac{\alpha}{t}$。因此，对每个 $t > 0$，这个集合的测度至多为 $t^{-s} + t^p \alpha^{-p}$。取 $t^{s+p} = \alpha^p$ 得 $2 \alpha^{-r}$。所以 $T$ 是弱 $(p, r)$ 型的。函数 $f(x) = x^{-1/p} (\log x)^{-1/r} 1_{\{x > e\}}$ 属于 $L^p$，因为 $\frac pr > 1$。但 $|Tf|^r = \frac{1}{x \log x}$ 对 $x > e$ 不可积。所以 $T$ 不是 $(p, r)$ 型的。
:::

::: answer chk:hip-lorentz
1. 在 $(0, 1)$ 上 $f^* = 3$，在 $[1, 3)$ 上 $f^* = 1$，之后再 $f^* = 0$。所以 $\lVert f \rVert_{1,\infty} = \max(3 \cdot 1, 1 \cdot 3) = 3$，$\lVert f \rVert_1 = 3 + 2 = 5$。
2. 这里 $f^* = f$，在 $(0, 1)$ 上 $t^{1/2} f^*(t) = 1$。所以只可能有 $q = \infty$。
3. 对于$2 < p < 4$，由@thm:hip-restricted结合$q_j = p_j$。
:::

::: answer chk:hip-fractional
1. 当 $1 < p < 2$ 时。当 $p = \frac32$ 时，有 $\frac1q = \frac23 - \frac12 = \frac16$，所以 $q = 6$。
2. 在远处，条件表明$(n - a) p' > n$，没有这个条件，$|y| \ge r$上的积分发散。
3. 不行。由@ex:hip-scaling可知，要得到界就需要$\frac1q = \frac1p - \frac an$，而它小于$\frac1p$。
:::

::: answer chk:hip-stein
1. 对于$z = iy$，该因子的模为$e^{-y^2} \le 1$；对于$z = 1 + iy$，模为$e^{1 - y^2} \le e$。所以$M_0 = 1$且$M_1 = e$。定理给出界$e^\theta$，而$T_\theta$的范数为$e^{\theta^2} < e^\theta$。
2. 由@eq:hip-bad-growth可知，该因子在带状区域两侧的模都为$1$，但在$z = \frac12$处模为$e$。增长条件不成立，因为它要求$a < \pi$，而此处是$a = \pi$。
:::

::: answer chk:hip-computing
1. 两列的$\ell^2$范数分别为$\sqrt{10}$和$\sqrt{20}$，所以第一个范数是$\sqrt{20} = 4.4721$。两行的$\ell^2$范数分别为$\sqrt5$和$5$，所以第二个范数是$5$。
2. 范数至少为$5$。再无其他结论。
3. 最后一条：$\sum_j x_j^p (f_j / x_j)^q \le \big( \sum_j x_j^p (f_j / x_j)^p \big)^{q/p}$需要$q \le p$。
:::

## 解法

::: solution exr:hip-diagram
我们有$g \in L^r$，对所有$1 \le r \le 2$成立；这由@eq:hip-log-convex得出。杨不等式给出满足$\frac1q = \frac1p + \frac1r - 1$和$\frac12 \le \frac1r \le 1$的点，这些点构成正方形的区域$\frac1p - \frac12 \le \frac1q \le \frac1p$。顶点是$(0, 0)$、$(1, 1)$、$(1, \frac12)$和$(\frac12, 0)$。
:::

::: solution exr:hip-identity
设$p \le q$，且$\lVert x \rVert_p = 1$。则$|x_j| \le 1$，所以当$q < \infty$时$\sum |x_j|^q \le \sum |x_j|^p = 1$，当$q = \infty$时$\lVert x \rVert_\infty \le 1$。所以范数至多为$1$，一个单位向量给出$1$。

设$p > q$。对$|x_j|^q \cdot 1$使用指数为$\frac pq$的赫尔德不等式，得到$\lVert x \rVert_q \le n^{\frac1q - \frac1p} \lVert x \rVert_p$。向量$(1, \dots, 1)$取到等号。所以范数是$n^{\frac1q - \frac1p}$。
:::

::: solution exr:hip-three-values
$d_f = 6$在$[0, 1)$上，$d_f = 4$在$[1, 2)$上，$d_f = 1$在$[2, 5)$上，$d_f = 0$在$[5, \infty)$上。所以$f^* = 5$在$(0, 1)$上，$f^* = 2$在$[1, 4)$上，$f^* = 1$在$[4, 6)$上，之后是$f^* = 0$。范数是$\lVert f \rVert_1 = 5 + 6 + 2 = 13$和$\lVert f \rVert_{1,\infty} = \sup_t t f^*(t) = \max(5, 8, 6) = 8$。
:::

::: solution exr:hip-hls-exponent
$\frac1q = \frac56 - \frac23 = \frac16$，所以$q = 6$。二重积分是$\int |f| \, T_2 |f| \, dx$。指数$\frac65$和$6$互为共轭，所以赫尔德不等式和@thm:hip-hls给出界$\lVert f \rVert_{6/5} \lVert T_2 |f| \rVert_6 \le C \lVert f \rVert_{6/5}^2$。
:::

::: solution exr:hip-log-convex
对于$p_0 = p_1$无需证明。设$p_0 < p_1$；否则交换端点。

*赫尔德不等式。* 若$p_1 = \infty$，则$1 - \theta = \frac{p_0}{p}$。由$|f|^p \le \lVert f \rVert_\infty^{p - p_0} |f|^{p_0}$得$\lVert f \rVert_p \le \lVert f \rVert_{p_0}^{p_0/p} \lVert f \rVert_\infty^{1 - p_0/p}$，这就是要证的。若$p_1 < \infty$，写成$|f|^p = |f|^{(1-\theta) p} \cdot |f|^{\theta p}$。指数$\frac{p_0}{(1 - \theta) p}$和$\frac{p_1}{\theta p}$由@eq:hip-theta互为共轭。赫尔德不等式给出
$$ \int |f|^p \, d\mu \le \Big( \int |f|^{p_0} \, d\mu \Big)^{\frac{(1-\theta) p}{p_0}} \Big( \int |f|^{p_1} \, d\mu \Big)^{\frac{\theta p}{p_1}} , $$
再取$p$次方根，得到@eq:hip-log-convex。

*三段。* 可设$\lVert f \rVert_{p_0} > 0$。设$F(z) = \int_{\{f \ne 0\}} |f|^{(1-z) p_0 + z p_1} \, d\mu$，其中$z \in S$。被积函数的模为$|f|^{(1-x) p_0 + x p_1} \le |f|^{p_0} + |f|^{p_1}$。所以$F$有界，再由控制收敛定理可知它连续。由富比尼定理和@thm:cif-morera，它在$S$内全纯。（集合$\{f \ne 0\}$是可数个有限测度集合之并，所以富比尼定理适用。）这里$M_x = F(x)$。再由@thm:hip-three-lines得$F(\lambda) \le F(0)^{1-\lambda} F(1)^\lambda$，对$0 < \lambda < 1$成立。取$\lambda = \frac{\theta p}{p_1}$。由@eq:hip-theta得$1 - \lambda = \frac{(1-\theta) p}{p_0}$，所以$(1 - \lambda) p_0 + \lambda p_1 = p$。这与前面的不等式相同。
:::

::: solution exr:hip-schur
设$f \in L^p(\mu)$。由赫尔德不等式和第一个条件，对几乎每个$y$，
$$ \int |K(y, x)| |f(x)| \, d\mu(x) = \int |K|^{1/p'} u \cdot |K|^{1/p} u^{-1} |f| \, d\mu \le A \, v(y) \Big( \int |K(y, x)| \, u(x)^{-p} |f(x)|^p \, d\mu(x) \Big)^{1/p} . $$
将上式取$p$次幂并在$y$上积分。由托内利定理和第二个条件，结果至多为
$$ A^p \int u(x)^{-p} |f(x)|^p \int |K(y, x)| \, v(y)^p \, d\nu(y) \, d\mu(x) \le A^p B^p \int |f|^p \, d\mu . $$
所以第一个式子的左边对几乎每个$y$有限。它至少为$|Tf(y)|$，结论得证。
:::

::: solution exr:hip-hardy
核为$K(y, x) = \frac1y 1_{\{x < y\}}$。设$u(x) = x^{-1/(pp')}$和$v(y) = y^{-1/(pp')}$。则
$$ \int_0^y \frac1y \, x^{-1/p} \, dx = p' \, y^{-1/p} , \qquad \int_x^\infty \frac1y \, y^{-1/p'} \, dy = p' \, x^{-1/p'} . $$
所以$A^{p'} = B^p = p'$，且$AB = (p')^{1/p' + 1/p} = p'$。

为证下界，设$f(x) = x^{-1/p} 1_{(1,N)}(x)$，则$\lVert f \rVert_p^p = \log N$。当$1 < y < N$时，有$Hf(y) = \frac1y \, p' (y^{1/p'} - 1) = p' y^{-1/p} (1 - y^{-1/p'})$。因此
$$ \frac{\lVert Hf \rVert_p^p}{\lVert f \rVert_p^p} \ge \frac{(p')^p}{\log N} \int_1^N (1 - y^{-1/p'})^p \, \frac{dy}{y} . $$
当$y \to \infty$时，因子$(1 - y^{-1/p'})^p$趋于$1$，所以当$N \to \infty$时右边趋于$(p')^p$。
:::

::: solution exr:hip-maximal
设$g = f$，其中$|f| > \lambda\alpha$，在别处$g = 0$，且$h = f - g$。则$Mh \le \lambda\alpha$，所以$Mf > \alpha$推出$Mg > (1 - \lambda)\alpha$。由弱界，集合$\{Mf > \alpha\}$的测度至多为$\frac{3^n}{(1-\lambda)\alpha} \int_{\{|f| > \lambda\alpha\}} |f| \, dx$。层饼公式和托内利定理给出
$$ \lVert Mf \rVert_p^p \le \frac{3^n p}{1 - \lambda} \int |f| \int_0^{|f|/\lambda} \alpha^{p-2} \, d\alpha \, dx = \frac{3^n p}{(p - 1)(1 - \lambda) \lambda^{p-1}} \lVert f \rVert_p^p . $$
乘积$(1 - \lambda) \lambda^{p-1}$在$\lambda = \frac{p-1}{p} = \frac{1}{p'}$处最大，值为$\frac1p (p')^{1-p}$。由于$\frac{p}{p-1} = p'$，常数为$3^n p \, (p')^p$，它的$p$次方根为$p' (3^n p)^{1/p}$。

当$p \to 1$时，它增长如$\frac{3^n}{p - 1}$，而@ex:hip-maximal的常数$2 (3^n p')^{1/p}$增长如$\frac{2 \cdot 3^n}{p - 1}$。所以阶相同。当$p \to \infty$时，新常数趋于$1$，旧常数趋于$2$。极限$1$最好，因为$Mf \ge |f|$几乎处处成立。
:::

::: solution exr:hip-finite
*这个界。* 由@eq:uncp-dft可读出$\lVert \hat f \rVert_\infty \le \frac1N \lVert f \rVert_1$。普朗歇尔定理说明$\lVert \hat f \rVert_2 = N^{-1/2} \lVert f \rVert_2$。由$\frac1p = 1 - \frac\theta2$，在@thm:hip-riesz-thorin中取【?】得常数$N^{-(1-\theta)} N^{-\theta/2} = N^{-1/p}$。

*这些函数。* 设$f = c \, e^{2\pi i jm/N} 1_{a+H}$。由@prop:uncp-subgroups的证明，$|\hat f|$在$\frac{N}{|H|}$个点上为$\frac{|c| |H|}{N}$，在别处为$0$。所以$\lVert \hat f \rVert_{p'} = |c| \frac{|H|}{N} \big( \frac{N}{|H|} \big)^{1/p'} = |c| \big( \frac{|H|}{N} \big)^{1/p} = N^{-1/p} \lVert f \rVert_p$。

*没有别的。* 设$\lVert f \rVert_p = 1$和$\lVert \hat f \rVert_{p'} = N^{-1/p}$。由赫尔德不等式的等号情形，存在$h$，满足$\lVert h \rVert_p = 1$和$\sum_k \hat f(k) h(k) = N^{-1/p}$。在@thm:hip-riesz-thorin的证明中，此时有$P(z) = Q(z) = p(1 - \frac z2)$。设$f_z, h_z$和$F$同前，并设$G(z) = N^{1 - z/2} F(z)$。则两边$|G| \le 1$，所以$|G| \le 1$在$S$上，且$G(\theta) = 1$。由最大模原理，$G = 1$在$S$上。

设$A = \operatorname{supp} f$和$B = \operatorname{supp} h$。它们也是$f_0, f_1$和$h_0, h_1$的支撑。由$G(0) = 1$得$\sum_k \widehat{f_0}(k) h_0(k) = \frac1N$，其中$\lVert f_0 \rVert_1 = \lVert h_0 \rVert_1 = 1$和$|\widehat{f_0}| \le \frac1N$。所以对每个$k \in B$有$|\widehat{f_0}(k)| = \frac1N$。这说明对$k \in B$，数$f_0(j) e^{-2\pi i jk/N}$和$j \in A$有相同的辐角。比较$k$与$k' \in B$：数$e^{-2\pi i j (k - k')/N}$对所有$j \in A$都一样。所以对$j, j' \in A$和$k, k' \in B$，$N$整除$(j - j')(k - k')$。

设$H$是由差$j - j'$生成的子群。则对每个$a \in A$有$A \subseteq a + H$。若$b \in B$，则对所有$h \in H$和$k \in B$有$e^{2\pi i h (k - b)/N} = 1$。

由$G(1) = 1$得$\sum_k \widehat{f_1}(k) h_1(k) = N^{-1/2}$，其中$\lVert h_1 \rVert_2 = 1$和$\lVert \widehat{f_1} \rVert_2 = N^{-1/2}$。这是柯西–施瓦茨不等式的等号情形，所以$\widehat{f_1} = N^{-1/2} \, \overline{h_1}$，其支撑为$B$。由反演公式，对$h \in H$，
$$ f_1(j + h) = \sum_{k \in B} \widehat{f_1}(k) \, e^{2\pi i (j + h) k/N} = e^{2\pi i h b/N} f_1(j) . $$
所以$A = a + H$，且在$A$上$f_1(j) = c_1 e^{2\pi i j b/N}$。由于$f$与$f_1$和$|f| = |f_1|^{2/p}$有相同的辐角，它有相同的形式。
:::

::: solution exr:hip-hls-ends
1. 设$f = 0$在$B_R(0)$外。对$|x| \ge R$和$|y| \le R$，有$|x - y| \le 2|x|$，所以$T_a f(x) \ge (2|x|)^{a-n} \int f \, dy$。因此对$|x| \ge R$有$(T_a f)^{n/(n-a)} \ge c |x|^{-n}$，其中$c > 0$。在极坐标下$\int_{\{|x| > R\}} |x|^{-n} \, dx = n \omega_n \int_R^\infty \frac{dr}{r} = \infty$。

2. 在极坐标下$\int |f|^{n/a} \, dx = n \omega_n \int_0^{1/2} (\log \frac1r)^{-n/a} \frac{dr}{r}$。令$s = \log \frac1r$，它等于$n \omega_n \int_{\log 2}^\infty s^{-n/a} \, ds$，由于$\frac na > 1$而有限。设$0 < |x| < \frac12$。若$|y| \ge |x|$，则$|x - y| \le 2|y|$。所以
$$ T_a f(x) \ge 2^{a-n} \int_{\{|x| < |y| < 1/2\}} \frac{|y|^{a-n} |y|^{-a}}{\log(1/|y|)} \, dy = 2^{a-n} n \omega_n \int_{\log 2}^{\log(1/|x|)} \frac{ds}{s} , $$
且当$x \to 0$时，它趋于$\infty$。
:::

::: solution exr:hip-paley
当$p = 2$时，这就是普朗歇尔定理。在$Y = \mathbb{R}^n \setminus \{0\}$上设$d\nu = |\xi|^{-2n} \, d\xi$，它是$\sigma$有限测度，并设$Tf(\xi) = |\xi|^n \hat f(\xi)$。这个算子在$L^1(\mathbb{R}^n) + L^2(\mathbb{R}^n)$上线性，且
$$ \int_Y |Tf|^p \, d\nu = \int_{\mathbb{R}^n} |\hat f(\xi)|^p \, |\xi|^{n(p-2)} \, d\xi . $$
当$p = 2$时，右边为$\lVert f \rVert_2^2$，所以$T$是$(2, 2)$型的，常数为$1$。设$f \in L^1$、$f \ne 0$和$\alpha > 0$。若$|Tf(\xi)| > \alpha$，则$|\xi|^n > s$，且$s = \alpha / \lVert f \rVert_1$。所以
$$ \nu\{ |Tf| > \alpha \} \le n \omega_n \int_{s^{1/n}}^\infty r^{-2n + n - 1} \, dr = \frac{\omega_n}{s} = \frac{\omega_n \lVert f \rVert_1}{\alpha} . $$
所以$T$是弱$(1, 1)$型的。由@thm:hip-marcinkiewicz取$p_j = q_j$，就得到对$1 < p < 2$的结论。
:::

::: solution exr:hip-dual
*不等式。* 由@prop:hip-rearrangement第4部分和$g^*(t) \le t^{-1/p'} \lVert g \rVert_{p',\infty}$，
$$ \int |fg| \, d\mu \le \int_0^\infty f^* g^* \, dt \le \lVert g \rVert_{p',\infty} \int_0^\infty t^{1/p - 1} f^*(t) \, dt = \lVert g \rVert_{p',\infty} \lVert f \rVert_{p,1} . $$

*函数 $g$.* 设 $X_1 \subseteq X_2 \subseteq \cdots$ 是有限测度的集合族，其并集为 $X$。由 @prop:hip-lorentz、$|\ell(1_E)| \le K p \, \mu(E)^{1/p}$ 对 $E \subseteq X_n$ 成立。若 $E$ 是 $E_1, E_2, \dots$ 的不交并，则有 $\mu(E \setminus (E_1 \cup \dots \cup E_m)) \to 0$。因此，$E \mapsto \ell(1_E)$ 在 $X_n$ 的子集上可数可加，且在零测集上为零。我们将 @thm:radn-radon-nikodym 应用于其实部和虚部。这得到 $X_n$ 上的一个可积函数，且由唯一性可知，这些函数拼接成一个函数 $g$ 在 $X$ 上。因此，$\ell(f) = \int fg \, d\mu$ 对每个在某个 $X_n$ 外部为零的简单函数 $f$ 成立。一个在 $X_n$ 外部为零的有界可测函数 $f$ 是这类函数 $s_k$ 的一致极限，且 $\lVert f - s_k \rVert_{p,1} \le p \, \mu(X_n)^{1/p} \sup |f - s_k|$。因此，该公式对 $f$ 也成立。

*范数$g$.* 设$\alpha > 0$和$E = X_n \cap \{ |g| > \alpha \}$。对于$f = \overline{\operatorname{sgn} g} \, 1_E$，得到$\alpha \mu(E) \le \int_E |g| \, d\mu = \ell(f) \le K p \, \mu(E)^{1/p}$，因此$\alpha \mu(E)^{1/p'} \le pK$。设$n \to \infty$，则$\lVert g \rVert_{p',\infty} \le pK$。

*所有 $f$.* 设 $f \in L^{p,1}$ 和 $f_n = f$ 在 $X_n \cap \{ |f| \le n \}$ 上，其余地方为 $f_n = 0$。则 $|f - f_n| \le |f|$ 几乎处处递减至 $0$。由于 $d_f(\alpha) < \infty$ 对于 $\alpha > 0$ 成立，函数 $f - f_n$ 的分布函数在每个 $\alpha > 0$ 处趋于 $0$，因此 $(f - f_n)^* \to 0$ 在 $(0, \infty)$ 上成立。由控制收敛定理得 $\lVert f - f_n \rVert_{p,1} \to 0$。所以 $\ell(f_n) \to \ell(f)$，且由第一部分得 $\int f_n g \, d\mu \to \int fg \, d\mu$。
:::

::: solution exr:hip-fourier-lorentz
设 $t > 0$, $A = f^*(\frac1t)$, $g = f 1_{\{|f| > A\}}$ 和 $h = f - g$。由 @prop:hip-rearrangement的第一部分可知，$d_f(A) \le \frac1t$。因此，$g^* \le f^*$和$g^* = 0$在 $[\frac1t, \infty)$上，而 $h^* \le \min(f^*, A)$。故
$$ \lVert \hat g \rVert_\infty \le \int_0^{1/t} f^* \, ds , \qquad \lVert \hat h \rVert_2^2 = \lVert h \rVert_2^2 \le \frac{A^2}{t} + \int_{1/t}^\infty (f^*)^2 \, ds . $$
由$|\hat f| \le \lVert \hat g \rVert_\infty + |\hat h|$和$(\hat h)^*(t) \le t^{-1/2} \lVert \hat h \rVert_2$得$(\hat f)^*(t) \le \lVert \hat g \rVert_\infty + t^{-1/2} \lVert h \rVert_2$。将$t = \frac1s$代入并除以$s$。结合$\sqrt{a + b} \le \sqrt a + \sqrt b$可得
$$ \frac1s (\hat f)^*\Big( \frac1s \Big) \le \frac1s \int_0^s f^* \, dr + f^*(s) + \Big( \frac1s \int_s^\infty (f^*)^2 \, dr \Big)^{1/2} . $$
代换 $t = \frac1s$ 表明 $\lVert \hat f \rVert_{p',p}^p = \int_0^\infty t^{p-2} (\hat f)^*(t)^p \, dt$ 是左侧表达式的 $p$ 次幂的积分。因此，只需对 $L^p(0, \infty)$ 中的三项进行估计。第一项的范数至多为 $p' \lVert f \rVert_p$（由 @ex:hip-hardy 得出），第二项的范数为 $\lVert f \rVert_p$。对于第三项，其范数为 $\int_s^\infty (f^*)^2 \, dr \le \sum_{k \ge 0} 2^k s \, f^*(2^k s)^2$。由于 $\frac p2 < 1$，和的 $\frac p2$ 次幂不超过各项次幂的和。因此，第三项的 $p$ 次幂至多为 $\sum_{k \ge 0} 2^{kp/2} f^*(2^k s)^p$。在 $s$ 上的积分是
$$ \sum_{k \ge 0} 2^{kp/2} \, 2^{-k} \, \lVert f \rVert_p^p = \frac{\lVert f \rVert_p^p}{1 - 2^{p/2 - 1}} . $$
这比$\lVert \hat f \rVert_{p'}$的界更好：这里$p < p'$，因此由@prop:hip-lorentz的第2部分可知$L^{p',p}$包含于$L^{p',p'} = L^{p'}$，而该部分也对范数进行了界定。
:::

::: solution exr:hip-lorentz-holder
设 $t > 0$。若 $|f| \le f^*(t)$ 和 $|g| \le g^*(t)$ 在某点成立，则 $|fg| \le f^*(t) g^*(t)$ 也成立。由 @prop:hip-rearrangement 的第1部分可知，这两个条件各自在测度至多为 $t$ 的集合上不成立。因此 $d_{fg}(f^*(t) g^*(t)) \le 2t$，即 $(fg)^*(2t) \le f^*(t) g^*(t)$。我们将 $t \mapsto 2t$ 代入范数的定义中。对于 $q < \infty$
$$ \lVert fg \rVert_{p,q} = 2^{1/p} \Big( \int_0^\infty \big( t^{1/p} (fg)^*(2t) \big)^q \frac{dt}{t} \Big)^{1/q} \le 2^{1/p} \Big( \int_0^\infty \big( t^{1/p_1} f^*(t) \cdot t^{1/p_2} g^*(t) \big)^q \frac{dt}{t} \Big)^{1/q} . $$
对于测度 $\frac{dt}{t}$，利用 $\frac1q = \frac{1}{q_1} + \frac{1}{q_2}$ 可得该结论；对于 $q = \infty$，上确界直接给出该结论。
:::

::: solution exr:hip-beckner
至少。对于$f \in L^p(\mathbb{R}^m)$和$g \in L^p(\mathbb{R}^n)$，函数$f(x) g(y)$的变换为$\hat f(\xi) \hat g(\eta)$。此类乘积的范数是范数的乘积。所以$A_p(m + n) \ge A_p(m) A_p(n)$。

闵可夫斯基积分不等式。设 $r \ge 1$ 和 $\varphi(\xi, y) \ge 0$ 可测。则
$$ \Big( \int \Big( \int \varphi(\xi, y) \, dy \Big)^r d\xi \Big)^{1/r} \le \int \Big( \int \varphi(\xi, y)^r \, d\xi \Big)^{1/r} dy . $$
确实，设 $k \ge 0$ 与 $\lVert k \rVert_{r'} \le 1$。由托内利定理和霍尔德不等式可知，$\iint \varphi(\xi, y) k(\xi) \, dy \, d\xi$ 至多等于右边。证明@lem:hip-converse中所用的函数$k$表明，对$k$的上确界即为左边。

至多。只需取 $f \in L^1 \cap L^p$ 在 $\mathbb{R}^{m+n}$ 上，因为这些函数在 $L^p$ 中是稠密的。令 $G(\xi, y) = \int f(x, y) e^{-2\pi i x \cdot \xi} \, dx$，即第一个变量的变换。则 $\hat f(\xi, \cdot)$ 是 $G(\xi, \cdot)$ 的变换，且 $G(\xi, \cdot)$ 属于 $L^1(\mathbb{R}^n)$，因为 $|G(\xi, y)| \le \int |f(x, y)| \, dx$。所以 $\lVert \hat f(\xi, \cdot) \rVert_{p'} \le A_p(n) \lVert G(\xi, \cdot) \rVert_p$。我们在 $\xi$ 中取 $L^{p'}$ 范数，并对 $\varphi = |G|^p$ 使用闵可夫斯基积分不等式，指数为 $r = \frac{p'}{p} \ge 1$：
$$ \lVert \hat f \rVert_{p'} \le A_p(n) \Big( \int \Big( \int |G|^p \, dy \Big)^{p'/p} d\xi \Big)^{1/p'} \le A_p(n) \Big( \int \lVert G(\cdot, y) \rVert_{p'}^p \, dy \Big)^{1/p} . $$
由于$\lVert G(\cdot, y) \rVert_{p'} \le A_p(m) \lVert f(\cdot, y) \rVert_p$，右边至多为$A_p(n) A_p(m) \lVert f \rVert_p$。

*贝克纳定理*。它说明高斯函数在直线上达到范数：$A_p(1) = \big( p^{1/p} (p')^{-1/p'} \big)^{1/2}$ [@beckner1975]。下界为 @ex:hip-gaussian，我们不证明上界。由第一部分得 $A_p(n) = A_p(1)^n = \big( p^{1/p} (p')^{-1/p'} \big)^{n/2}$。这是在 $\mathbb{R}^n$ 上高斯函数的比值。
:::

::: solution exr:hip-zygmund
我们可以假设$\int |f| \, d\mu$和$\int |f| \log^+ |f| \, d\mu$是有限的。利用层 cake 公式并代入$2\alpha$得
$$ \int_Y |Tf| \, d\nu = 2 \int_0^\infty d_{Tf}(2\alpha) \, d\alpha \le 2 \nu(Y) + 2 \int_1^\infty d_{Tf}(2\alpha) \, d\alpha . $$
对于$\alpha > 1$设$g = f 1_{\{|f| > \alpha\}}$和$h = f - g$。则$g \in L^1$，且$h \in L^r$因为$|h|^r \le \alpha^{r-1} |f|$。如同@eq:hip-split
$$ d_{Tf}(2\alpha) \le \frac{M_0}{\alpha} \int_{\{|f| > \alpha\}} |f| \, d\mu + \frac{M_1^r}{\alpha^r} \int_{\{|f| \le \alpha\}} |f|^r \, d\mu . $$
我们对$\alpha > 1$进行积分，并使用托内利定理。第一项得到$M_0 \int |f| \int_1^{\max(1, |f|)} \frac{d\alpha}{\alpha} \, d\mu = M_0 \int |f| \log^+ |f| \, d\mu$。第二项得到
$$ M_1^r \int |f|^r \int_{\max(1, |f|)}^\infty \alpha^{-r} \, d\alpha \, d\mu = \frac{M_1^r}{r - 1} \int |f|^r \max(1, |f|)^{1 - r} \, d\mu \le \frac{M_1^r}{r - 1} \int |f| \, d\mu . $$
对于$|f| \ge 1$，最后一个被积函数是$|f|$，而对于$|f| < 1$，它是$|f|^r \le |f|$。两个项的和的两倍得到该结论。齐格蒙德的论文是关于具有这种类型的两个弱界的算子的[@zygmund1956]。
:::

::: solution exr:hip-hilbert-compute
1. 设 $K$ 是包含至少 $0$ 和 $\lVert x \rVert_p = 1$ 入值的 $x$ 的紧集。对于 $x \in K$，$Ax$ 的所有项均为正，因此步骤 $x \mapsto x^+$ 是将 $K$ 映射到具有正项的向量的连续映射。设 $x^{(k)}$ 为该方法的向量。它们的值收敛到一个极限 $\lambda$。$(x^{(k)})_{k \ge 1}$ 的一个子列收敛于 $x$，该点位于 $K$ 的紧像中，因此 $x$ 的各项为正。由连续性可知 $\lVert Ax \rVert_q = \lambda = \lVert Ax^+ \rVert_q$。因此 @eq:hip-power 的所有项相等，且 $\sum_j x_j z_j = \lVert z \rVert_{p'}$。由 Hölder 不等式中的唯一性可知 $x = D_{p'}(z)$。因此 $x^{p-1}$ 是 $z$ 的倍数，从而也是 $A^{T} (Ax)^{q-1}$ 的倍数。与 $x$ 相乘并求和于 $j$ 可得 $A^T (Ax)^{q-1} = \lambda^q x^{p-1}$。由第 2 部分可知 $\lambda = \lVert A \rVert$。

2. 包中的测试 `TestHilbert` 从向量 $(1, \dots, 1)$ 开始，共进行 40 步。

| $N$ | $p = 2$ | $p = 3$ |
| --- | --- | --- |
| $10$ | $1.7519$ | $1.8337$ |
| $100$ | $2.1827$ | $2.3538$ |
| $300$ | $2.3220$ | $2.5287$ |
| 极限 | $3.1416$ | $3.6276$ |

3. 设 $c = \frac{\pi}{\sin(\pi/p)}$。大小为 $N$ 的矩阵是大小为 $N + 1$ 的矩阵的一个块，因此范数增大。设 $a_j, b_i \ge 0$，并令 $f = \sum_j a_j 1_{(j-1, j]}$ 和 $h = \sum_i b_i 1_{(i-1, i]}$。函数 $(x, y) \mapsto \frac{1}{x + y}$ 是凸函数，因此由詹森不等式可知，其在单位正方形上的平均值至少等于其在中心点的取值。对于正方形 $(j-1, j] \times (i-1, i]$，该值为 $\frac{1}{i + j - 1}$。所以
$$ \sum_{i, j} \frac{a_j b_i}{i + j - 1} \le \int_0^\infty \! \int_0^\infty \frac{f(x) h(y)}{x + y} \, dx \, dy \le c \, \lVert a \rVert_p \lVert b \rVert_{p'} $$
由@prop:hip-hilbert-kernel可知，所有范数至多为$c$。对于另一个方向，设$a_j = j^{-1/p}$和$b_i = i^{-1/p'}$成立于$i, j \le N$。则$\lVert a \rVert_p \lVert b \rVert_{p'} = \sum_{j \le N} \frac1j \le 1 + \log N$成立。函数$\frac{x^{-1/p} y^{-1/p'}}{x + y}$在$x$和$y$上单调递减，因此
$$ \sum_{i, j \le N} \frac{a_j b_i}{i + j - 1} \ge \int_1^N \! \int_1^N \frac{x^{-1/p} y^{-1/p'}}{x + y} \, dx \, dy . $$
由@prop:hip-hilbert-kernel的证明可知，右边除以$\log N$趋近于$c$。因此范数趋近于$c$。收敛速度较慢，如表所示。
:::

::: solution exr:hip-lean
这是两个数的加权算术-几何平均不等式。

```lean
import Mathlib.Analysis.MeanInequalities

example (a b θ : ℝ) (ha : 0 ≤ a) (hb : 0 ≤ b) (h0 : 0 ≤ θ) (h1 : θ ≤ 1) :
    a ^ (1 - θ) * b ^ θ ≤ (1 - θ) * a + θ * b :=
  Real.geom_mean_le_arith_mean2_weighted (by linarith) h0 ha hb (by ring)
```

本章通过霍尔德不等式来使用它，其证明是在所有点上叠加这个不等式。它还表明$M_0^{1-\theta} M_1^\theta$对@thm:hip-riesz-thorin的界永远不会大于$(1 - \theta) M_0 + \theta M_1$。

该代码使用 Lean 4.36.0 和 Mathlib 进行了检查。
:::
