---
title: 练习
---

::: exercise exr:gelf-inverse-l1 {level=1}
1. 证明 $e_0 - \frac12 e_1$ 在 $\ell^1(\mathbb{N})$ 中可逆，并求出其逆元。
2. 证明$e_1 - \frac12 e_0$在$\ell^1(\mathbb{Z})$中可逆，但在$\ell^1(\mathbb{N})$中不可逆。求其在$\ell^1(\mathbb{Z})$中的逆元。
:::

::: exercise exr:gelf-c2 {level=1}
1. 给出$\mathbb{C}^2$的乘积$(a_1, a_2)(b_1, b_2) = (a_1 b_1, a_2 b_2)$和范数$\max(|a_1|, |a_2|)$。求出它的所有特征，求$(a_1, a_2)$的谱。
2. 证明复数$2 \times 2$矩阵构成的代数没有非零乘法线性泛函。
:::

::: exercise exr:gelf-c-star-ck {level=1}
1. 证明$C(K)$在$f^* = \overline{f}$下满足@eq:gelf-c-star。
2. 在$\ell^1(\mathbb{Z})$上定义$(x^*)_n = \overline{x_{-n}}$。证明这是一个对合，且满足$\lVert x^* \rVert_1 = \lVert x \rVert_1$；并对$x = e_0 + e_1 - e_2$计算$\lVert x^* x \rVert_1$和$\lVert x \rVert_1^2$。
:::

::: exercise exr:gelf-weighted {level=2}
设$\ell^1_\omega(\mathbb{Z})$为定义在$\mathbb{Z}$上的序列$x$的集合，满足$\lVert x \rVert_\omega = \sum_n |x_n| \, 2^{|n|} < \infty$，其上赋予乘积@eq:gelf-convolution。

1. 证明$\ell^1_\omega(\mathbb{Z})$是一个有单位元的交换 Banach 代数。
2. 证明它的特征是映射$x \mapsto \sum_n x_n w^n$，其中$\frac12 \le |w| \le 2$。求$\sigma(e_1)$。
3. $2 e_0 - e_1$在$\ell^1_\omega(\mathbb{Z})$中可逆吗？在$\ell^1(\mathbb{Z})$中可逆吗？
:::

::: exercise exr:gelf-bidisc {level=2}
设$\ell^1(\mathbb{N}^2)$为具有$\sum_{j, k} |x_{j k}| < \infty$的$(x_{j k})_{j, k \ge 0}$族所构成的空间，其上的乘积为$(x * y)_{j k} = \sum_{p \le j, \, q \le k} x_{p q} \, y_{j - p, \, k - q}$。

1. 证明它是有单位元的交换 Banach 代数。
2. 证明它的特征是映射$x \mapsto \sum_{j, k} x_{j k} w_1^j w_2^k$，其中$|w_1| \le 1$且$|w_2| \le 1$，并证明$\Delta(\ell^1(\mathbb{N}^2))$同胚于闭双圆盘。
3. 设$e_{j k}$是在$(j, k)$处取$1$、其余位置取$0$的族。$e_{0 0} - \frac12 e_{1 0} - \frac12 e_{0 1}$可逆吗？
:::

::: exercise exr:gelf-cos-squared {level=2}
设$f(t) = (2 + \cos t)^{-2}$，且$r = 2 - \sqrt3$。

1. 用两种方法证明$f \in W$：由@thm:gelf-wiener；由@eq:gelf-two-plus-cos结合@eq:gelf-product。
2. 证明$f$的系数为$c_n = (-r)^{|n|} \big( \frac{2}{3 \sqrt3} + \frac{|n|}{3} \big)$。
3. 求 $\lVert f \rVert_W$。
:::

::: exercise exr:gelf-not-dense {level=2}
通过@prop:gelf-disc把$\Delta(\ell^1(\mathbb{N}))$与$\overline{\mathbb{D}}$等同起来。设$g(w) = |w|^2$。

1. 证明对每个$p = \hat{x}$（其中$x \in \ell^1(\mathbb{N})$），都有$p(0) = \frac{1}{2 \pi} \int_0^{2 \pi} p(e^{i t}) \, dt$。
2. 证明对每个$x \in \ell^1(\mathbb{N})$，$\lVert \hat{x} - g \rVert_\infty \ge \frac12$。由此推出，Gelfand 变换的值域在$C(\overline{\mathbb{D}})$中不稠密。
:::

::: exercise exr:gelf-c1 {level=2}
设$A = C^1[0, 1]$，具有连续导数的函数，其范数为$\lVert f \rVert = \lVert f \rVert_\infty + \lVert f' \rVert_\infty$。

1. 证明$A$是一个具有单位的交换Banach代数。
2. 证明$A$的特征是$\delta_s$在$s \in [0, 1]$处的取值。
3. 设 $u(x) = x$。求 $r(u)$ 和 $\lVert u \rVert$，并证明 $A$ 的格尔福德变换不保持范数。
:::

::: exercise exr:gelf-exponential {level=2}
设$A$是有单位元的交换 Banach 代数，并设对$a \in A$，$e^a = \sum_{n \ge 0} a^n / n!$。

1. 证明该级数收敛，且$e^{a + b} = e^a e^b$成立，以及$e^a$可逆。
2. 证明 $\sigma(e^a) = \{ e^z : z \in \sigma(a) \}$。
3. 设$h$是 C*-代数中的自伴元。证明$e^{i h}$是酉元。
:::

::: exercise exr:gelf-polar {level=2}
1. 求矩阵$T$的行$(0, 1)$和$(0, 0)$对应的@prop:gelf-square-root中的$|T|$和$U$。
2. 对$M_g$作用在$L^2[0, 1]$上的情形做同样的计算，其中$g \in C[0, 1]$。
3. 设$T \in B(H)$可逆。证明$T$是正规的，当且仅当$U |T| = |T| U$。
:::

::: exercise exr:gelf-real-mazur {level=3}
设$A$是有单位元的交换实 Banach 代数，定义如@def:gelf-banach-algebra，但用实标量，且每个$a \ne 0$都可逆。本题证明：$A$同构于$\mathbb{R}$或$\mathbb{C}$。

1. 设$B$为所有对$(x, y) \in A \times A$组成的集合，记作$x + i y$，其中满足$(x + i y)(u + i v) = (x u - y v) + i (x v + y u)$。定义$\lVert x + i y \rVert_1 = \sup_\theta \big( \lVert x \cos \theta - y \sin \theta \rVert + \lVert x \sin \theta + y \cos \theta \rVert \big)$。证明$B$是复代数，且$\lVert \cdot \rVert_1$是完备范数，满足$\lVert z w \rVert_1 \le \lVert z \rVert_1 \lVert w \rVert_1$。在$B$上找到一个等价范数，使其成为巴拿赫代数。
2. 设$a \in A$，且设$\alpha + i \beta \in \sigma_B(a)$，其中$\alpha, \beta$为实数。证明$a^2 - 2 \alpha a + \alpha^2 + \beta^2 = 0$。
3. 推导出$A = \mathbb{R} 1$，或推导出$A = \mathbb{R} 1 + \mathbb{R} j$，其中$j^2 = -1$。
:::

::: exercise exr:gelf-isometric-transform {level=3}
设$A$是具有单位的交换Banach代数。

1. 证明：对每一个$a \in A$，$\lVert \hat{a} \rVert_\infty = \lVert a \rVert$成立当且仅当对每一个$a \in A$，$\lVert a^2 \rVert = \lVert a \rVert^2$成立。
2. 验证@exr:gelf-c1的代数不满足第二个条件。
:::

::: exercise exr:gelf-wiener-two {level=3}
设$f(s, t) = \sum_{m, n \in \mathbb{Z}} c_{m n} e^{i (m s + n t)}$，其中$\sum_{m, n} |c_{m n}| < \infty$，并假设$f$在$\mathbb{R}^2$上不为零。证明$1 / f$具有相同形式。描述你所用的代数及其特征。
:::

::: exercise exr:gelf-c-star-norm {level=3}
设$A$和$B$为带单位元的C*-代数，设$\pi \colon A \to B$是线性且乘法的映射，满足$\pi(1) = 1$和$\pi(a^*) = \pi(a)^*$。不假设$\pi$连续。

1. 证明对每个$a \in A$成立$\sigma(\pi(a)) \subseteq \sigma(a)$。
2. 证明 $\lVert \pi(a) \rVert \le \lVert a \rVert$。
3. 推导出：一个带对合的代数，至多有一个范数使它成为C*-代数。
:::

::: exercise exr:gelf-gelfand1941 {level=4 source=gelfand1941}
格尔丰德（Gelfand）的论文定义了交换赋范环的根。设$A$为一个带单位元的交换巴拿赫代数。它的根是其所有极大理想的交。

1. 证明根是格尔丰德（Gelfand）变换的核，并且它是所有满足$a$且$\lVert a^n \rVert^{1/n} \to 0$的元素组成的集合。
2. 在$L^1[0, 1]$上定义$(f * g)(x) = \int_0^x f(x - y) \, g(y) \, dy$。证明$f * g = g * f$，并证明$\lVert f * g \rVert_1 \le \lVert f \rVert_1 \lVert g \rVert_1$。
3. 设$f$有界，且$f^{* n}$是$n$个因子$f$的乘积。证明$\lVert f^{* n} \rVert_1 \le \lVert f \rVert_\infty^n / n!$。
4. 设$A_1 = L^1[0, 1] \times \mathbb{C}$，其中运算$(f, \lambda)(g, \mu) = (f * g + \lambda g + \mu f, \lambda \mu)$和范数$\lVert (f, \lambda) \rVert = \lVert f \rVert_1 + |\lambda|$。证明$A_1$是一个带单位元的交换巴拿赫代数，$(f, \lambda) \mapsto \lambda$是它唯一的特征，且它的根是$L^1[0, 1] \times \{0\}$。
:::

::: exercise exr:gelf-gelfandnaimark1943 {level=4 source=gelfandnaimark1943}
格尔丰德与奈马克（Gelfand and Naimark）在下面所设的这类额外假设下证明：C*-代数是某个$B(H)$的闭子代数，且该子代数在伴随运算下封闭。设$A$为一个带单位元的C*-代数，并假设对每个$a \in A$，$\sigma(a^* a) \subseteq [0, \infty)$成立。这在每个C*-代数中都成立，但证明更长。$A$的一个状态是线性映射$\omega \colon A \to \mathbb{C}$，满足$\omega(1) = 1 = \lVert \omega \rVert$。

1. 设$\omega$为一个状态。证明$\omega(h)$对$h = h^*$为实数，并证明$\omega(a^* a) \ge 0$。对于第二个结论，取$p = a^* a$，使得$\lVert p \rVert \le 1$，并求出$\lVert 1 - p \rVert$。
2. 证明$\langle a, b \rangle = \omega(a^* b)$是$A$上的一个半正定形式，并证明$N = \{ a : \omega(a^* a) = 0 \}$是一个子空间，且对$a \in N$和$b \in A$，有$b a \in N$。
3. 证明$\omega(b^* a^* a b) \le \lVert a \rVert^2 \omega(b^* b)$。在由$1$和$a^* a$生成的交换C*-代数中，使用$\lVert a \rVert^2 - a^* a$的平方根$c$。
4. 设$H_\omega$是$A / N$关于这个内积的完备化。证明$\pi_\omega(a) [b] = [a b]$可以延拓为$B(H_\omega)$中的一个算子，具有$\lVert \pi_\omega(a) \rVert \le \lVert a \rVert$，满足$\pi_\omega(a^*) = \pi_\omega(a)^*$，且满足$\langle [1], \pi_\omega(a) [1] \rangle = \omega(a)$。
5. 对$a \in A$，找出一个满足$\omega(a^* a) = \lVert a \rVert^2$的状态。推导出：所有状态上的$\pi_\omega$的直和保持范数。
:::

::: exercise exr:gelf-fft-aliasing {level=2 compute=true}
对满足$a > 1$的$f = a + \cos t$，使用@alg:gelf-inverse。

1. 如第11.1节所述，求$1/f$的系数。
2. 对$a = 2$，列出$d_0$在$N = 4$、$8$、$16$和$32$时的误差表，并与第11.4节的误差公式比较。
3. 对$a = 1.01$，求出使得$d_0$的误差低于$10^{-12}$的最小2的幂$N$，并解释它为什么远大于$a = 2$时的情形。
:::

::: exercise exr:gelf-lean {level=2 lean=true}
在 Lean 与 Mathlib 中，设`A`为一个复巴拿赫代数，且`a : A`。以`(‖a ^ n‖₊ : ℝ≥0∞) ^ (1 / n : ℝ)`趋于`spectralRadius ℂ a`的形式证明@prop:gelf-radius中的格尔丰德公式。使用`spectrum.pow_nnNorm_pow_one_div_tendsto_nhds_spectralRadius`。然后证明：当`‖1‖ = 1`时，`spectralRadius ℂ a`至多为`‖a ^ (n + 1)‖₊ ^ (1 / (n + 1))`。
:::
