---
title: 答案与解法
---

## 自我检测

::: answer chk:sw-weierstrass
1. $\int_{-1}^{1} (1 - t^2) \, dt = \frac43$，所以 $c_1 = \frac34$。借助 $\int_0^1 u(1 - u) \, du = \frac16$ 和 $\int_0^1 u(1 - u)(u - x)^2 \, du = \frac1{20} - \frac x6 + \frac{x^2}6$，
$$ P_1(x) = \frac34 \Big( \frac16 - \frac1{20} + \frac x6 - \frac{x^2}6 \Big) = \frac7{80} + \frac x8 - \frac{x^2}8 . $$
2. 它给出$f(x) = \int_{-1}^{1} f(x) Q_n(t) \, dt$，因此$P_n(x) - f(x)$是$\big( f(x + t) - f(x) \big) Q_n(t)$的积分。这是@thm:sw-weierstrass证明中估计的第一步。
3. 满足$|k/n - x| \ge \delta$的点$k/n$的权重$b_{n,k}(x)$之和至多为$x(1 - x)/(n\delta^2)$，由@eq:fs-moments中的第三个和式得。这个界在$x$上一致趋于$0$。
:::

::: answer chk:sw-algebras
1. 函数$x^3$是单射，因此$x^3$中的多项式分离点。不含常数项时，它们都在$0$处为零。
2. 是的，和、倍数和乘积保持性质$f(0) = f(1)$。它们不能分离$0$与$1$。它们分离其他所有点对。
3. 取$g = h = k = x$、$x_1 = 1$和$x_2 = 2$：$u = x^2 - x$，且$u(2) = 2$，以及$v = x^2 - 2x$。取$c_1 = 0$和$c_2 = 1$，得到$f = \frac12 (x^2 - x)$，以及$f(1) = 0$、$f(2) = 1$。
:::

::: answer chk:sw-lattices
1. 由$p_2(t) = t - \frac{t^2}8$得$p_3(t) = \frac32 t - \frac58 t^2 + \frac18 t^3 - \frac1{128} t^4$。在$t = \frac14$处：$p_3(\frac14) = 0.33786$，误差为$0.5 - 0.33786 = 0.16214$。
2. $\max(f, g, h) = \max\big( \max(f, g), h \big)$。在每一点，$-\max(-a, -b)$是$-a$和$-b$中较大者的相反数，也就是$a$和$b$中较小者。
3. 两个递增函数的最大值和最小值仍递增，因此该集合是格。它不满足条件：对$x < y$，不存在递增的$h$满足$h(x) = 1$和$h(y) = 0$。它不是稠密的，因为它闭且不包含$1 - x$。
:::

::: answer chk:sw-theorem
1. 函数$e^x$是单射且为正。因此它生成的代数分离点，且不在任何地方为零，并在$C[0, 1]$中稠密。在$[0, \pi]$上，$\sin \frac\pi4 = \sin \frac{3\pi}4$，所以由$\sin x$生成的代数不能分离这些点，因而不稠密。
2. 圆在$\mathbb{R}^2$中闭且有界，因此是紧的（@thm:cpt-heine-borel）。$x$和$y$中的多项式包含$1$，且坐标分离点。
3. 所有元素在$0$处消失。它的闭包由@exr:sw-vanishing-point所$\{ f \in C[0, 1] : f(0) = 0 \}$。
:::

::: answer chk:sw-complex
1. $\cos^3 \theta = \frac18 (e^{i\theta} + e^{-i\theta})^3 = \frac34 \cos\theta + \frac14 \cos 3\theta$.
2. 是的，因为$\cos j\theta \cos k\theta = \frac12 \big( \cos (j + k)\theta + \cos (j - k)\theta \big)$。在$[0, \pi]$上，函数$\cos\theta$是单射的，因此该代数在那里分离点。在$[0, 2\pi]$上，每个元素在$\theta$和$2\pi - \theta$处取相同的值。
3. 若$P_n \to f$成立，则$f(\theta + 2\pi) - f(\theta) = \lim_n \big( P_n(\theta + 2\pi) - P_n(\theta) \big) = 0$成立。
:::

::: answer chk:sw-applications
1. 圆盘在$\mathbb{R}^2$中是闭且有界的，因此由@thm:cpt-heine-borel知它是紧集。$x$和$y$中的多项式由@cor:sw-several-variables知是稠密的。
2. 于是对每个偶多项式$p$都有$\int_0^1 g p = 0$。偶多项式在$C[0, 1]$中稠密（@ex:sw-weierstrass-again），并且@prop:sw-moments的证明对偶多项式$p_n \to g$同样适用。
3. $t^2 = e^{-2x}$.
:::

::: answer chk:sw-chebyshev
1. 在$[-1, 2]$上，$x^2$的最大值是$4$，最小值是$0$。最佳常数是$2$，误差为$2$，误差$x^2 - 2$在$0$处取值为$-2$，在$2$处取值为$2$。
2. $T_4 = 2x T_3 - T_2 = 8x^4 - 8x^2 + 1$。在$x = \cos \frac\pi4$处，$x^2 = \frac12$，所以$T_4 = 2 - 4 + 1 = -1 = \cos \pi$。
3. 由@prop:sw-chebyshev-minimal可知，最小值为$2^{-2} = \frac14$，因为$x^3 - \frac34 x = \frac14 T_3$。
:::

## 练习题

::: solution exr:sw-separate
1. 一个包含$1$的代数，不会在任何点上消失。它不能将$-\frac12$与$\frac12$分开。
2. 在$[0, \pi]$上，代数不能将$\frac\pi4$与$\frac{3\pi}4$区分开。在$[-\frac\pi2, \frac\pi2]$上，函数$\sin x$是单射的，因此代数可以区分点。两个代数都包含$1$。
3. 一个代数。函数$x - \frac12$是单射的，因此能分离点。它的所有元素在$\frac12$处都消失。
4. 一个包含$1$的代数。它不能将$(x, 0)$与$(x, 1)$分开。
:::

::: solution exr:sw-chebyshev-small
1. $T_4 = 8x^4 - 8x^2 + 1$和$T_5 = 2x T_4 - T_3 = 16x^5 - 20x^3 + 5x$。$T_4$的零点为$\cos\frac{(2k - 1)\pi}8$，即$\pm 0.9239$和$\pm 0.3827$。极值点为$\cos\frac{k\pi}4$：$1$、$0.7071$、$0$、$-0.7071$、$-1$，对应的值为$1, -1, 1, -1, 1$。
2. 恒等式$T_n(\cos\theta) = \cos n\theta$对所有实数$\theta$成立，因为该递推关系源自一个对所有$\theta$都成立的公式。所以$T_m(T_n(\cos\theta)) = T_m(\cos n\theta) = \cos mn\theta = T_{mn}(\cos\theta)$，每一个$x \in [-1, 1]$都是某个$\cos\theta$。
3. $T_n(1) = T_n(\cos 0) = 1$。由于$-\cos\theta = \cos(\pi - \theta)$，所以$T_n(-\cos\theta) = \cos(n\pi - n\theta) = (-1)^n \cos n\theta$。
:::

::: solution exr:sw-square-root-line
1. 最大值是 $1$，最小值是 $0$，因此最佳常数是 $\frac12$，误差为 $\frac12$。
2. 设$e(x) = \sqrt x - x - \frac18$。它是凹函数，且$e'(x) = \frac1{2\sqrt x} - 1$在$x = \frac14$处为零。因此其最大值为$e(\frac14) = \frac18$，最小值为$e(0) = e(1) = -\frac18$。在$0$$\frac14$$1$处的值$-\frac18$$\frac18$$-\frac18$交替出现，且$n + 2 = 3$。由@thm:sw-equioscillation知，$x + \frac18$是最佳逼近。
:::

::: solution exr:sw-even
1. 在$[0, 1]$上使用@ex:sw-weierstrass-again。在$[-1, 1]$上，假设偶多项式$p$满足$\lVert x - p \rVert < 1$。则$p(1) > 0$且$p(-1) < 0$，但$p(1) = p(-1)$。
2. 偶函数的一致极限是偶函数，所以闭包包含在偶函数之中。反之，设$f$为偶函数且$\varepsilon > 0$。选取偶多项式$p$，它在$[0, 1]$上满足$|f - p| < \varepsilon$。对$x \in [-1, 0]$，有$|f(x) - p(x)| = |f(-x) - p(-x)| < \varepsilon$。
3. $x^3$中不含常数项的多项式能分离点，且都在$0$处为零。由@exr:sw-vanishing-point知，它们的闭包是$\{ f : f(0) = 0 \}$。加上$1$后，该代数在$C[-1, 1]$中稠密。
:::

::: solution exr:sw-landau-constants
1. 对$1 \cdot (1 - t^2)^n$分部积分：
$$ I_n = \big[ t(1 - t^2)^n \big]_{-1}^{1} + 2n \int_{-1}^{1} t^2 (1 - t^2)^{n-1} \, dt = 2n (I_{n-1} - I_n) , $$
因为$t^2 = 1 - (1 - t^2)$。所以$(2n + 1) I_n = 2n I_{n-1}$。取$I_0 = 2$，
$$ I_n = 2 \prod_{k=1}^{n} \frac{2k}{2k + 1} = \frac{2 \, (2^n n!)^2}{(2n + 1)!} , $$
因为 $\prod_{k=1}^{n} (2k + 1) = (2n + 1)!/(2^n n!)$。
2. $I_1 = \frac43$、$I_2 = \frac{16}{15}$和$I_3 = \frac{32}{35}$，所以$c_1 = 0.75 < 1$、$c_2 = 0.9375 < \sqrt2$和$c_3 = 1.09375 < \sqrt3$。
3. 取$\int_0^1 \sin \pi u \, du = \frac2\pi$、$\int_0^1 u \sin \pi u \, du = \frac1\pi$和$\int_0^1 u^2 \sin \pi u \, du = \frac1\pi - \frac4{\pi^3}$，
$$ P_1(x) = \frac34 \int_0^1 \sin(\pi u) \big( 1 - (u - x)^2 \big) \, du = \frac3{4\pi} + \frac3{\pi^3} + \frac3{2\pi} (x - x^2) . $$
它在$\frac12$处的值为$0.455$，与$1$相差很远：核函数$Q_1$很宽。
:::

::: solution exr:sw-exponentials
1. 在代换中，$f(\infty) = 0$表示$g(0) = 0$，而和式$\sum_{k \ge 1} c_k e^{-kx}$是关于$t$的不含常数项的多项式。由@exr:sw-vanishing-point知，这些和在$\{ g \in C[0, 1] : g(0) = 0 \}$中稠密，且代换保持范数。
2. 对于$R > 0$，@thm:substitution与$t = e^{-x}$相乘得$\int_0^R f(x) e^{-kx} \, dx = \int_{e^{-R}}^{1} g(t) t^{k-1} \, dt$。令$R \to \infty$：$\int_0^1 g(t) t^{k-1} \, dt = 0$对所有$k \ge 1$成立。由@prop:sw-moments，$g = 0$，因此$f = 0$。
3. 不成立。假设对所有$|\sin x - s(x)| < \frac12$，这样的和$x \ge 0$在$s$处有极限$c$于$\infty$。当$x$很大时，$|s(x) - c| < \frac14$，因此$|\sin x - c| < \frac34$。在大的点处，当$\sin x = 1$且当$\sin x = -1$时，得到$|1 - c| < \frac34$和$|1 + c| < \frac34$，所以$2 < \frac32$。
:::

::: solution exr:sw-vanishing-point
1. $A + \mathbb{R}$是线性子空间，且$(f + c)(g + d) = fg + dg + cf + cd$位于其中。它包含$1$，并且能分离点，因为$A$可以做到。
2. 集合$\{ f : f(x_0) = 0 \}$是闭的且包含$A$，所以它包含$\overline A$。反之，设$f(x_0) = 0$且$\varepsilon > 0$。由第1部分和@thm:sw-stone-weierstrass，存在$g + c$，其中$g \in A$，使得$\lVert f - g - c \rVert_\infty < \varepsilon$。在$x_0$处，这给出$|c| < \varepsilon$，因此$\lVert f - g \rVert_\infty < 2\varepsilon$。
3. 不含常数项的多项式只在$0$处为零，且$x$能分离点。它们的闭包是$\{ f \in C[0, 1] : f(0) = 0 \}$。
:::

::: solution exr:sw-cosines
1. 这是$0 \le \theta \le \pi$上的@def:sw-chebyshev-polynomial。
2. 第一种方法：这些和构成一个代数（根据@chk:sw-complex的第2部分），包含$1$，且$\cos\theta$在$[0, \pi]$上是单射的。第二种方法：设$F(x) = f(\arccos x)$，在$[-1, 1]$上连续。选取一个多项式$p$，满足$\lVert F - p \rVert < \varepsilon$，并将其写成$p = \sum a_k T_k$，这是可能的，因为$T_k$的次数为$k$。然后有$\sum a_k \cos k\theta = p(\cos\theta)$，以及$|f(\theta) - p(\cos\theta)| = |F(\cos\theta) - p(\cos\theta)| < \varepsilon$。
3. 全部这些和在$0$和$\pi$处都为零。
:::

::: solution exr:sw-abs-best
1. 设$e(x) = |x| - x^2 - \frac18$。它是偶函数，在$[0, 1]$上为$x - x^2 - \frac18$，在$\frac12$处取得最大值$\frac18$，在$0$和$1$处取得最小值$-\frac18$。在$-1$$-\frac12$$0$$\frac12$$1$处，它分别取值$-\frac18$$\frac18$$-\frac18$$\frac18$$-\frac18$。这些是$5 \ge 2 + 2$个交替的极值。
2. 同样的$5 = 3 + 2$点适用于$n = 3$。
3. 设$p$是偶函数$f$的最佳逼近，并设$q(x) = p(-x)$。则$|f(x) - q(x)| = |f(-x) - p(-x)|$，所以$\lVert f - q \rVert = \lVert f - p \rVert$，且$q$也是最佳逼近。由@exr:sw-unique知，$q = p$。
:::

::: solution exr:sw-abs-weierstrass
数$q_n(0)$趋于$|0| = 0$。所以$r_n = q_n - q_n(0)$仍一致趋于$|t|$，并且不含常数项。对$f \in A$，其中$M = \lVert f \rVert_\infty > 0$，函数$M r_n(f/M)$是关于$f$的不含常数项的多项式，因此它属于$A$，且$\lVert |f| - M r_n(f/M) \rVert_\infty \le M \lVert |t| - r_n \rVert_{[-1, 1]} \to 0$。这一步是必要的，因为$A$不一定包含常数。
:::

::: solution exr:sw-injective
1. $g_1, \dots, g_n$中的多项式构成一个含$1$的代数。若$x \ne y$，则$g(x) \ne g(y)$，所以有某个$g_j$把$x$与$y$分开。应用@thm:sw-stone-weierstrass。
2. 由@thm:mcont-compact-image知，$g(K)$是紧集。对闭集$C \subseteq K$，集合$g(C)$是紧集，因此是闭集。所以$g^{-1} \colon g(K) \to K$连续，且$F = f \circ g^{-1}$连续。若多项式$P$在$g(K)$上满足$|F - P| < \varepsilon$，则在$K$上有$|f - P \circ g| < \varepsilon$。
3. 第一个结论是$n = 1$时的第1部分。圆$S$上不存在连续单射$h \colon S \to \mathbb{R}$。圆是连通的，因为它是$[0, 2\pi]$的像，所以由@thm:mcon-image和@thm:mcon-intervals，$h(S)$是紧区间$[m, M]$，且$m < M$。取$c = h(s)$，满足$m < c < M$。集合$S \setminus \{s\}$是连通的，因为它是开区间的像，但它的像$[m, M] \setminus \{c\}$不是连通的。
:::

::: solution exr:sw-products
1. 两个这样的和式的乘积是形如$f_j f'_k(x) \, g_j g'_l(y)$的项的和，所以这些和式构成一个代数。它含$1$，且如@sec:sw-applications所示能分离点。由@prop:cpt-product-two知，空间$K \times L$是紧的。应用@thm:sw-stone-weierstrass。
2. 当$F = f(x) g(y)$时，两边都等于$\int_a^b f \cdot \int_c^d g$，由线性性，该公式对第1部分的和式也成立。函数$F$在紧矩形上一致连续，所以$\varphi(x) = \int_c^d F(x, y) \, dy$满足$|\varphi(x) - \varphi(x')| \le (d - c) \max_y |F(x, y) - F(x', y)|$且连续。另一个内积分也同样。选取和式$G$，满足$\lVert F - G \rVert_\infty < \varepsilon$。把$F$换成$G$时，两边变化都不超过$(b - a)(d - c)\varepsilon$。因此对每个$\varepsilon > 0$，公式两边对$F$之差不超过$2(b - a)(d - c)\varepsilon$。
:::

::: solution exr:sw-unique
1. 如果$p$和$q$在误差$E$和$0 \le s \le 1$下都是最佳的，则$\lVert f - sp - (1 - s)q \rVert \le s \lVert f - p \rVert + (1 - s) \lVert f - q \rVert = E$。
2. 由第1部分可知，$r$是最佳逼近，因此@thm:sw-equioscillation给出点$x_i$，满足$f(x_i) - r(x_i) = \sigma(-1)^i E$。这是$(f - p)(x_i)$与$(f - q)(x_i)$的平均值，而两者的绝对值都不超过$E$。所以两者都等于$\sigma(-1)^i E$，且在$n + 2$个点上都有$p(x_i) = q(x_i)$。多项式$p - q \in P_n$有$n + 2$个零点，因此$p = q$。
3. 对于$n = 0$在$[-1, 1]$上的情形，$f$的最佳常数是$(\max f + \min f)/2$。对于$|x|$，是$\frac12$；对于$x$，是$0$；对于$|x| + x$，其最大值为$2$，最小值为$0$，最佳常数是$1 \ne \frac12 + 0$。
:::

::: solution exr:sw-muntz
1. 对于$\lambda, m \ge 0$，有$|\lambda - m| < \lambda + m + 1$，所以$D_n$的每个因子都小于$1$。对于$\lambda_k > m$，该因子是$1 - \frac{2m + 1}{\lambda_k + m + 1}$，而当$k$很大时，$\lambda_k + m + 1 \le 2\lambda_k$。因此该因子的对数至多为$-\frac{2m + 1}{2\lambda_k}$。这些对数之和为$-\infty$，所以$D_n \to 0$。
2. 由于$m \ge 1$和$\lambda_k > 1$，函数$h$在$[0, 1]$和$h(0) = 0$上具有连续导数。因此$|h(x)| = \big| \int_0^x h' \big| \le \int_0^1 |h'|$。由$c = \int_0^1 |u|$可知$0 \le \int_0^1 (|u| - c)^2 = \int_0^1 u^2 - c^2$。
3. 只有有限个$\lambda_k$不超过$1$。把它们去掉：级数$\sum 1/\lambda_k$仍然发散，而张成的空间变小了。如果对某个$k$有$m = \lambda_k$，就没有什么要证明的。否则，对$\mu_k = \lambda_k - 1 > 0$应用第1部分（取$\sum 1/\mu_k = \infty$），并对$m - 1$应用第1部分。由此得到$b_1, \dots, b_n$，且满足$\int_0^1 \big( x^{m-1} - \sum b_k x^{\mu_k} \big)^2 < (\varepsilon/m)^2$。令$a_k = m b_k / \lambda_k$，并令$h = x^m - \sum a_k x^{\lambda_k}$。则$h' = m \big( x^{m-1} - \sum b_k x^{\mu_k} \big)$，由第2部分得$\lVert h \rVert_\infty < \varepsilon$。因此张成空间的闭包包含$1$和所有$x^m$，从而包含所有多项式；由魏尔斯特拉斯定理，它是$C[0, 1]$。
:::

::: solution exr:sw-c0
1. $p(x) e^{-jx^2} \cdot q(x) e^{-kx^2} = p(x) q(x) e^{-(j + k)x^2}$，并且当$x \to \pm\infty$时，对每个多项式$p$和$k \ge 1$都有$p(x) e^{-kx^2} \to 0$。
2. 令$x = \tan(\theta/2)$，其中$-\pi < \theta < \pi$，得$\phi(x) = (\cos\theta, \sin\theta)$。在弧$\{ (\cos\theta, \sin\theta) : |\theta| \le \pi - \delta \}$上，连续双射$\theta \mapsto (\cos\theta, \sin\theta)$的逆是连续的，依据@sec:sw-complex的论证。因此$F(\cos\theta, \sin\theta) = f(\tan(\theta/2))$在该弧上连续。在$s_0$附近，角度$\theta$接近$\pm\pi$，所以$|\tan(\theta/2)|$很大，而$|F|$很小。因此$F$在$s_0$处连续，且$F(s_0) = 0$。
3. 函数族$F$（其中$f \in A$）在$C(S)$中构成一个代数$B$，且所有这些函数都在$s_0$处为零。函数$e^{-x^2}$为正，因此$B$在其他任何点都不为零，并且它将$s_0$与其他点分开。若两点$\phi(x) \ne \phi(y)$满足$|x| \ne |y|$，则它们可由$e^{-x^2}$分开；而$x$与$-x$可由$x e^{-x^2}$分开。由@exr:sw-vanishing-point可知，$B$的闭包是$\{ F : F(s_0) = 0 \}$。若$f \in C_0(\mathbb{R})$且$G \in B$，则$\sup_{\mathbb{R}} |f - G \circ \phi| \le \lVert F - G \rVert_\infty$。
:::

::: solution exr:sw-heat
1. 作代换$u = (t - x)/\sqrt s$可得$\frac1{\sqrt{\pi s}} \int e^{-(x - t)^2/s} \, dt = 1$。因此$W_s f(x) - f(x)$是$\big( f(t) - f(x) \big)$关于此核的积分。函数$f$在$\mathbb{R}$上一致连续，且$|f| \le M$。选取$\delta$，使得对$|t - x| < \delta$有$|f(t) - f(x)| < \varepsilon/2$。满足$|t - x| < \delta$的部分至多为$\varepsilon/2$。满足$|t - x| \ge \delta$的部分至多为$\frac{2M}{\sqrt\pi} \int_{|u| \ge \delta/\sqrt s} e^{-u^2} \, du$；当$s \to 0$时，这一部分趋于$0$，且与$x$无关。
2. 对于$x, t \in [0, 1]$，有$u = (x - t)^2/s \le 1/s$。设$S_N$为$e^{-u}$的级数的次数为$N$的部分和，其中$|e^{-u} - S_N(u)| \le \eta_N$对$0 \le u \le 1/s$成立，且$\eta_N \to 0$成立。则$\frac1{\sqrt{\pi s}} \int_0^1 f(t) S_N\big( (x - t)^2/s \big) \, dt$是$x$的多项式，并且对$x \in [0, 1]$，它与$W_s f(x)$的差至多为$M \eta_N / \sqrt{\pi s}$。
3. 选择$s$与$\lVert W_s f - f \rVert < \varepsilon/2$，然后选择$N$与$M \eta_N / \sqrt{\pi s} < \varepsilon/2$。一般情形的证明如同@thm:sw-weierstrass的证明一样。
:::

::: solution exr:sw-remez-compute
1. $E_n(e^x)$与$1/\big(2^n (n + 1)!\big)$之比在$n = 1, \dots, 6$时分别为$1.1152$、$1.0804$、$1.0614$、$1.0496$、$1.0415$和$1.0357$。这些比值趋于$1$。$e^x$的级数中，项$x^{n+1}/(n + 1)!$起主导作用；由@prop:sw-chebyshev-minimal可知，其最佳逼近的误差为$2^{-n}/(n + 1)!$。
2. 对于$n = 2$，程序给出的误差为$0.125000$，参考点为$-1$、$-0.5$、$0$、$0.5$；对于$n = 3$，程序给出的误差为$0.125000$，参考点为$-1$、$-0.5$、$0$、$0.5$、$1$。两者都与$x^2 + \frac18$一致。
3. 起点参考是对称的，具有$x_{5-i} = -x_i$。若$(p, E)$解出偶数$f = |x|$的水平方程，则$(p(-x), -E)$也解出，因为$(-1)^{5-i} = -(-1)^i$。解是唯一的，由@prop:sw-vallee-poussin的论证可知，因此$E = 0$，且$p$在六个点上插值$|x|$。第4步的两端给出少于$n + 2$个交替点，程序一轮后停止，得到边界$0 \le E_4(|x|) \le 0.2$。对于$n = 5$，程序给出$E_5(|x|) = 0.067621$，参考值为$0$、$\pm 0.28443$、$\pm 0.77708$、$\pm 1$。次数为$5$的最佳逼近是偶次的，由@exr:sw-abs-best可知，故其次数为$4$，且$E_4(|x|) = 0.067621$。
:::

::: solution exr:sw-lean
第1部分是 Mathlib 中的魏尔斯特拉斯定理，应用于连续函数$|x|$。第2部分是斯通-魏尔斯特拉斯定理，利用多项式分离点这一事实。

```lean
import Mathlib

open Set

theorem abs_near : ∃ p : Polynomial ℝ, ∀ x ∈ Icc (-1 : ℝ) 1, |p.eval x - abs x| < 1 / 100 :=
  exists_polynomial_near_of_continuousOn (-1) 1 (fun x => |x|) continuous_abs.continuousOn
    (1 / 100) (by norm_num)

theorem poly_dense :
    (polynomialFunctions (Icc (0 : ℝ) 1)).topologicalClosure = ⊤ :=
  ContinuousMap.subalgebra_topologicalClosure_eq_top_of_separatesPoints _
    (polynomialFunctions_separatesPoints _)
```
:::
