---
title: 练习
---

::: exercise exr:jll-mean-variance {level=1}
设$f(x) = Gx/\sqrt{k}$是高斯随机投影，$x \in \mathbb{R}^d$固定。用@eq:jll-chi证明$\operatorname{E} \lVert f(x) \rVert^2 = \lVert x \rVert^2$，以及$\lVert f(x) \rVert^2$的方差是$2 \lVert x \rVert^4 / k$。要使比值$\lVert f(x) \rVert^2 / \lVert x \rVert^2$的标准差不超过 0.1，需要多少行？
:::

::: exercise exr:jll-million {level=1}
验证当$n = 10^6$和$\varepsilon = 0.1$时，@eq:jll-bound要求 11842 行。当$n = 10^6$和$\varepsilon = 0.2$时它要求多少行？当$n = 10^9$和$\varepsilon = 0.1$时呢？哪一种改动需要更多行：样本点数增加一千倍，还是失真减半？
:::

::: exercise exr:jll-sign-proxy {level=1}
设$X$是随机符号。不用 Hoeffding 引理证明$X \in \operatorname{subG}(1)$：逐项比较$\cosh t$与$e^{t^2/2}$的幂级数。
:::

::: exercise exr:jll-uniform-proxy {level=1}
设$U$在$[-1, 1]$上服从均匀分布。

1. 证明当$t \ne 0$时$\operatorname{E} e^{tU} = \sinh(t)/t$。
2. 逐项比较$\sinh(t)/t$与$e^{t^2/6}$的幂级数，并证明$U \in \operatorname{subG}(\frac13)$。
3. 证明任何比$\frac13$小的代理都不行。
:::

::: exercise exr:jll-coins {level=1}
抛一枚均匀硬币 1000 次，设$S$为正面出现的次数。用@eq:jll-hoeffding来估计$P(\lvert S - 500 \rvert \ge 50)$。求最小的整数$s$，使得对$P(\lvert S - 500 \rvert \ge s)$的估计至多为 0.01。比较$s$与$S$的标准差。
:::

::: exercise exr:jll-variance-proxy {level=2}
设$X \in \operatorname{subG}(\sigma^2)$。把@eq:jll-subgaussian两边在$t = 0$附近按$t$的幂展开，并证明$\operatorname{E} X^2 \le \sigma^2$。再证明仅由不等式@eq:jll-subgaussian就能推出$\operatorname{E} X = 0$。
:::

::: exercise exr:jll-tail-moments {level=2}
设随机变量$X$对每个$s \ge 0$满足$P(\lvert X \rvert \ge s) \le 2 e^{-s^2/2}$。利用$\operatorname{E} X^2 = \int_0^\infty 2s \, P(\lvert X \rvert \ge s) \, ds$可证$\operatorname{E} X^2 \le 4$。由@prop:jll-subgaussian-tail可知这对每个$X \in \operatorname{subG}(1)$均成立。@exr:jll-variance-proxy给出更优的界是什么？
:::

::: exercise exr:jll-independence {level=2}
设$X$和$X'$是相互独立的随机符号。

1. 证明 $X + X'$ 属于 $\operatorname{subG}(2)$。
2. 证明 $X + X = 2X$ 包含 $\operatorname{E} e^{t \cdot 2X} = \cosh 2t$，且对小的 $t \ne 0$ 有 $\cosh 2t > e^{t^2}$。因此得出 $2X$ 不在 $\operatorname{subG}(2)$ 中。
3. $2X$的最小近似值是多少？
:::

::: exercise exr:jll-signs-mean {level=2}
设$R$为一个$k \times d$的独立随机符号矩阵，且设$x \in \mathbb{R}^d$。证明$\operatorname{E} \lVert Rx \rVert^2 / k = \lVert x \rVert^2$，并证明
$$ \operatorname{Var} \frac{\lVert Rx \rVert^2}{k} = \frac{2}{k} \Big( \lVert x \rVert^4 - \sum_{j=1}^d x_j^4 \Big) . $$
与@exr:jll-mean-variance的高斯方差进行比较。对于哪个$x$，符号投影能精确保持$\lVert x \rVert^2$？
:::

::: exercise exr:jll-inner-products {level=2}
设$f$为一个线性映射，对$v = x + y$和$v = x - y$满足$(1 - \varepsilon) \lVert v \rVert^2 \le \lVert f(v) \rVert^2 \le (1 + \varepsilon) \lVert v \rVert^2$。利用恒等式$4 x^{\mathsf T} y = \lVert x + y \rVert^2 - \lVert x - y \rVert^2$证明
$$ \lvert f(x)^{\mathsf T} f(y) - x^{\mathsf T} y \rvert \le \frac{\varepsilon}{2} \big( \lVert x \rVert^2 + \lVert y \rVert^2 \big) . $$
必须将@thm:jll-lemma应用于哪些点，使得该映射能保持$n$个单位向量之间的所有内积$x_i^{\mathsf T} x_j$在$\varepsilon$范围内？
:::

::: exercise exr:jll-lean-mgf {level=2 lean=true}
在 Lean 中使用 Mathlib，`gaussianReal μ v`是$\mathbb{R}$上均值为$\mu$、方差为$v \ge 0$的正态分布。项`mgf id P t`是分布$P$在$t$处的矩生成函数。以这种形式证明@prop:mgf-normal，然后推导标准正态分布的情况，即@prop:jll-gaussian-bounded的第一部分，且取等号。使用 Mathlib 中的引理`mgf_id_gaussianReal`。

```lean
import Mathlib.Probability.Distributions.Gaussian.Real

open ProbabilityTheory

theorem jll_mgf_normal (μ : ℝ) (v : NNReal) (t : ℝ) :
    mgf id (gaussianReal μ v) t = Real.exp (μ * t + v * t ^ 2 / 2) := by
  sorry

theorem jll_mgf_std_normal (t : ℝ) :
    mgf id (gaussianReal 0 1) t = Real.exp (t ^ 2 / 2) := by
  sorry
```
:::

::: lean exr:jll-lean-mgf
:::

::: exercise exr:jll-chi-best {level=3}
设 $Q \sim \chi^2(k)$ 和 $0 < \varepsilon < 1$。

1. 证明函数$\lambda \mapsto e^{-\lambda (1 + \varepsilon) k} (1 - 2\lambda)^{-k/2}$在$(0, \frac12)$上的最小值在$\lambda = \varepsilon / (2(1 + \varepsilon))$处取得。因此，@eq:jll-chi-upper是 Chernoff 方法给出的最佳界。
2. 对下尾也做同样的处理，并证明最佳界为$\exp\big( \frac{k}{2} (\varepsilon + \ln(1 - \varepsilon)) \big)$。
3. 证明下界是较小的那个，并解释为何@eq:jll-chi-tail中的三次项来自上尾。
:::

::: exercise exr:jll-beta {level=3}
设$\beta > 0$和$k \ge (4 + 2\beta) \ln n / (\varepsilon^2/2 - \varepsilon^3/3)$。修改@thm:jll-lemma的证明，以证明高斯随机投影以至少$1 - n^{-\beta}$的概率满足@eq:jll-keep，对所有配对成立。对于$\varepsilon = 0.5$和$\beta = 1$的位图，这要求多少行？
:::

::: exercise exr:jll-net-lower {level=3}
单位球$B$（在$\mathbb{R}^d$中）的一个$\rho$-网，是满足以下条件的有限集$T \subseteq B$：对每个$y \in B$，都存在某个$t \in T$，使得$\lVert y - t \rVert < \rho$。

1. 比较体积，证明$B$的每个$\rho$-网至少有$\rho^{-d}$个点。
2. 修改@thm:jll-net的证明，证明$B$有一个$\rho$-网，其点数至多为$(1 + 2/\rho)^d$。
3. 从而得出：对固定的$\rho < 1$，$B$的$\rho$-网的最小规模随$d$指数增长。
:::

::: exercise exr:jll-sketch-coefficients {level=3}
在@thm:jll-sketch的设定下，设$\hat r = X \hat b - y$。

1. 证明$X(\tilde b - \hat b)$与$\hat r$正交，且$\lVert X \tilde b - y \rVert^2 = \lVert X (\tilde b - \hat b) \rVert^2 + \lVert \hat r \rVert^2$。
2. 由此推出$\lVert X (\tilde b - \hat b) \rVert^2 \le \frac{2\varepsilon}{1 - \varepsilon} \lVert \hat r \rVert^2$。
3. 利用$X$的最小奇异值来界定$\lVert \tilde b - \hat b \rVert$。为什么当$X$病态时，即使残差接近最小残差，系数也可能大幅变动？
:::

::: exercise exr:jll-random-subspace {level=4 source=dasgupta2003}
Johnson 和 Lindenstrauss 将向量投影到随机子空间上。取一个固定的单位向量和一个$k$维的均匀随机子空间。由对称性，该向量在子空间上的正交投影的平方长度与$L = y_1^2 + \dots + y_k^2$同分布，其中$y = g / \lVert g \rVert$，且$g \in \mathbb{R}^d$的各分量是独立的标准正态随机变量。将此视为已知。

1. 证明 $L = Q_1 / (Q_1 + Q_2)$，其中 $Q_1 \sim \chi^2(k)$ 和 $Q_2 \sim \chi^2(d - k)$ 互相独立，且 $\operatorname{E} L = k/d$。
2. 设 $0 < a < 1$。证明 $Q_1 \le (1 + a) k$ 和 $Q_1 + Q_2 \ge (1 - a) d$ 联立可得 $L \le \frac{1 + a}{1 - a} \cdot \frac{k}{d}$。
3. 选择满足$\frac{1 + a}{1 - a} = 1 + \varepsilon$的$a$，并利用@thm:jll-chi-squared来界定$P\big( L > (1 + \varepsilon) k/d \big)$。下尾同理处理。
4. 推导出适用于映射$x \mapsto \sqrt{d/k} \, Px$的@thm:jll-lemma式版本，其中$P$是投影到一个维度为$k$的随机子空间上的正交投影。
:::

::: exercise exr:jll-achlioptas {level=4 source=achlioptas2003}
设$r \in \mathbb{R}^d$的各个元素是独立的随机符号，设$g \in \mathbb{R}^d$的各个元素是独立的标准正态随机变量，并设$\lVert x \rVert = 1$。设$Y = (r^{\mathsf T} x)^2$。

1. 用多项式定理展开$(r^{\mathsf T} x)^{2q}$和$(g^{\mathsf T} x)^{2q}$。利用$\operatorname{E} r_j^{2a} = 1 \le \operatorname{E} g_j^{2a}$及奇数阶矩为零，证明对每个$q \ge 1$都有$\operatorname{E} Y^q \le \operatorname{E} (g^{\mathsf T} x)^{2q}$。
2. 推导出对$0 \le t < \frac12$有$\operatorname{E} e^{tY} \le (1 - 2t)^{-1/2}$。从而得出：对$\lVert Rx \rVert^2$，@thm:jll-chi-squared的上尾成立，其中$R$是$k \times d$的符号矩阵。
3. 证明$\operatorname{E} Y = 1$和$\operatorname{E} Y^2 \le 3$。利用对$u \ge 0$成立的$e^{-u} \le 1 - u + u^2/2$，证明对每个$\lambda > 0$都有$P(\lVert Rx \rVert^2 \le (1 - \varepsilon) k) \le \big( e^{\lambda (1 - \varepsilon)} (1 - \lambda + \frac32 \lambda^2) \big)^k$。
4. Achlioptas 证明，选择$\lambda = \varepsilon / (2(1 + \varepsilon))$可使该值至多为$e^{-k(\varepsilon^2/2 - \varepsilon^3/3)/2}$。将此视为已知，并证明对符号情形有@prop:jll-signs。
:::

::: exercise exr:jll-bitmaps-draws {level=2 compute=true}
在 $k = 40, 80, \dots, 400$ 中，对 20 个高斯矩阵和 20 个符号矩阵（使用不同的随机种子）重复执行 @fig:jll-distortion。对于每个 $k$ 和每种类型，绘制 20 次抽样的最小、中位数和最大失真，并与 @thm:jll-lemma 的曲线进行对比。是否有任意一个包含 360 行的抽样其失真超过 0.5？哪种矩阵类型表现更好？
:::

## 谈谈它

- 该引理对任意$n$个点在任何维数下都成立，但在位图上，主成分能更好地保持距离。什么时候你会选择忽略数据的映射，而不是从数据中学习的映射？
- 随机投影对每次种子会给出不同的结果。报告中是否可以接受依赖于随机抽样的结果？报告应如何说明这一随机抽样过程？
- 这个引理的界限远大于位图实际需要的行数。当数据远离最坏情况时，对最坏点集的保证还有用吗？
