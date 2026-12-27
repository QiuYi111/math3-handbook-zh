---
title: 练习
---

::: exercise exr:lint-three-values {level=1}
设 $\varphi = \mathbf{1}_{[0, 2)} + 3 \cdot \mathbf{1}_{[2, 3)} + \frac12 \mathbf{1}_{[3, 7)}$ 在 $\mathbb{R}$ 上。计算 $\int \varphi \, d\mu$ 对勒贝格测度、对测度 $\mu(E) = \#(E \cap \mathbb{Z})$ 在博雷尔集上的值，以及对 $\delta_{5/2}$ 的值。
:::

::: exercise exr:lint-counting-finite {level=1}
设$X = \{1, \dots, n\}$，赋予计数测度。由@def:lint-simple-integral证明：每个$f : X \to [0, \infty)$都是简单函数，且满足$\int f \, d\mu = \sum_{k=1}^n f(k)$；每个$f : X \to \mathbb{R}$都可积。计算$\int k^2 \, d\mu(k)$。
:::

::: exercise exr:lint-parts-sine {level=1}
在$[0, 2\pi]$上求$f(x) = \sin x$的$f^+$和$f^-$，并计算$\int f^+$、$\int f^-$、$\int f$和$\int |f|$。在$[0, \frac{3\pi}{2}]$上也照此计算。
:::

::: exercise exr:lint-form-independent {level=2}
设$\sum_{i=1}^k a_i \mathbf{1}_{A_i} = \sum_{j=1}^l b_j \mathbf{1}_{B_j}$，其中$A_i$两两不相交，并集为$X$；$B_j$两两不相交，并集为$X$；且所有$a_i, b_j \ge 0$成立。不借助@prop:lint-well-defined证明$\sum_i a_i \mu(A_i) = \sum_j b_j \mu(B_j)$。
:::

::: exercise exr:lint-markov-square {level=2}
设$f(x) = x^2$在$[0, 2]$上，取勒贝格测度。

1. 当$t = 1$和$t = 3$分别取下列值时，将@prop:lint-markov的界与$m\{f \ge t\}$的精确值比较。
2. 设$g \ge 0$可测，且$\int g \, d\mu < \infty$；设$t > 0$。证明：在关于$g$的马尔可夫不等式中，等号成立当且仅当$g \in \{0, t\}$几乎处处成立。
:::

::: exercise exr:lint-inverse-sqrt {level=2}
设$s_n$为N3中@ex:leb-unbounded的阶梯函数，它们在$(0, 1]$上递增趋于$f(x) = x^{-1/2}$。证明$s_n$都是简单函数，并利用@thm:lint-simple-increasing和界$2\sqrt{N + 1} - 2 \le \sum_{k=1}^N k^{-1/2} \le 2\sqrt{N} - 1$证明$\int_{(0, 1]} f \, dm = 2$。
:::

::: exercise exr:lint-dirichlet {level=2}
设$q_1, q_2, \dots$是$[0, 1]$中的有理数构成的数列，并设$f_n = \mathbf{1}_{\{q_1, \dots, q_n\}}$。证明：每个$f_n$都黎曼可积，且积分为$0$；$f_n$递增趋于$\mathbf{1}_{\mathbb{Q} \cap [0, 1]}$，而后者不是黎曼可积的；同时证明确实表明勒贝格积分性质良好。那么，$\int_0^1 \mathbf{1}_{[0, 1] \setminus \mathbb{Q}} \, dx$是什么？
:::

::: exercise exr:lint-dirac-sum {level=2}
设$\mu = \sum_{k=1}^\infty 2^{-k} \delta_{1/k}$定义在$[0, 1]$的博雷尔集上。计算$\mu([0, 1])$、$\int x \, d\mu$和$\int x^{-1} \, d\mu$，其中$x^{-1} = \infty$，当$0$。对于$\mu$，$x^{-1}$可积吗？$\mu$在无理数上是否等于$0$？
:::

::: exercise exr:lint-dilation {level=2}
利用$\int_{\mathbb{R}} e^{-x^2/2} \, dx = \sqrt{2\pi}$和@prop:lint-translation，对$a \in \mathbb{R}$和$\sigma > 0$计算$\int_{\mathbb{R}} e^{-(x - a)^2/(2\sigma^2)} \, dx$。为什么第一个积分是勒贝格积分？
:::

::: exercise exr:lint-finite-not-integrable {level=2}
证明@prop:lint-finite-ae的逆命题不成立：找一个可测函数$f : [0, 1] \to [0, \infty)$，使$\int f \, dm = \infty$。找一个序列$a$，使$a_n \to 0$，但该序列关于$\mathbb{N}$上的计数测度不可积。
:::

::: exercise exr:lint-simple-increasing-egorov {level=3}
当$\mu(X) < \infty$且$f$取有限值时，给出@thm:lint-simple-increasing的另一个证明。设$\psi \le f$为简单函数，$\varepsilon > 0$，并利用叶戈罗夫定理（@thm:mfn-egorov）证明$\lim_n \int \varphi_n \, d\mu \ge \int \psi \, d\mu - \varepsilon (M + \mu(X))$，其中$M = \max \psi$。
:::

::: exercise exr:lint-linear-ae {level=3}
设$f$和$g$可积，取值于$\overline{\mathbb{R}}$。那么$f + g$可能在某些点没有定义。令$h = f + g$，其中$f$和$g$都有限；在其余各点令$h = 0$。证明$h$可积，且$\int h \, d\mu = \int f \, d\mu + \int g \, d\mu$。
:::

::: exercise exr:lint-riemann-upper {level=3}
用上阶梯函数给出公式@thm:lint-riemann的另一个证明。设$S_n$在$P_n$的每个开段上取$f$的上确界，在$P_n$的点上取$f$。证明简单函数$S_1 - S_n$几乎处处递增趋于$S_1 - f$，并推出$\int f \, dm = \lim_n U(f, P_n)$。
:::

::: exercise exr:lint-absolute-continuity-sequences {level=3}
设$f$可积。

1. 证明：当$M \to \infty$时，$\int_{\{|f| > M\}} |f| \, d\mu \to 0$。利用@prop:lint-markov和@thm:lint-absolute-continuity。
2. 证明：当$f$在$\mathbb{R}$上可积时，$F(x) = \int_0^x f(t) \, dt$在$\mathbb{R}$上一致连续。
3. 对于$(0, 1]$上的$f(x) = 1/x$，证明第1部分和@thm:lint-absolute-continuity不成立。
:::

::: exercise exr:lint-lebesgue-1904 {level=4 source=lebesgue1904}
勒贝格1904年的讲座把有界函数的值域分成若干段 [@lebesgue1904]。设$f$在$[a, b]$上可测，且$l \le f < L$。对于$l = y_0 < y_1 < \dots < y_n = L$，令$E_i = \{y_{i-1} \le f < y_i\}$，并令
$$ s = \sum_{i=1}^n y_{i-1} \, m(E_i), \qquad S = \sum_{i=1}^n y_i \, m(E_i) . $$
证明$s \le \int_a^b f \, dx \le S$和$S - s \le (b - a) \max_i (y_i - y_{i-1})$。因此，当各段变小时，两个和都趋于积分，这就是勒贝格的定义。与@def:lint-nonnegative比较。
:::

::: exercise exr:lint-daniell-1918 {level=4 source=daniell1918}
丹尼尔基于函数空间上的线性映射$I$构造了积分，只附加了一个条件：如果$h_n \ge 0$且$h_n \downarrow 0$逐点成立，那么$I(h_n) \to 0$ [@daniell1918]。

1. 设$s_n \ge 0$是$[a, b]$上的阶梯函数，逐点满足$s_n \downarrow 0$。利用@thm:lint-simple-increasing证明$\int_a^b s_n \to 0$。
2. 对在$[a, b]$上连续且满足$h_n \downarrow 0$的$h_n \ge 0$，利用迪尼定理证明相同结论。
3. 解释：对于$(0, 1]$上有界连续函数中使该极限存在的那些函数，映射$I(h) = \lim_{x \to 0^+} h(x)$为何不满足该条件。
:::

::: exercise exr:lint-level-compute {level=2 compute=true}
对$[0, 1]$上的$f(x) = x \sin(1/x)$，用$M = 2^{20}$个小区间和$n = 2, 4, \dots, 16$运行@alg:lint-level-sum。列出勒贝格和的误差，以及两个和之差与$2^{-n}$的比值。解释该比值的极限。
:::

::: exercise exr:lint-lean {level=2 lean=true}
在 Lean 中，配合 Mathlib，函数$X \to [0, \infty]$的积分是`∫⁻ x, f x ∂μ`。证明可测集`s`的示性函数的积分是`μ s`，依据`lintegral_indicator_one`。然后对勒贝格测度`volume`证明`∫⁻ x, (Set.Icc (0 : ℝ) 2).indicator 1 x = 2`。
:::
