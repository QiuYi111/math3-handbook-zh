---
title: 练习
---

::: exercise exr:gpr-min {level=1}
设 $0 = t_0 < t_1 < \cdots < t_n$，设 $M$为元素为 $\min(t_i, t_j)$、$i, j \ge 1$的矩阵。

1. 证明 $\sum_{i, j} a_i a_j \min(t_i, t_j) = \sum_{k=1}^{n} (t_k - t_{k-1}) (a_k + \cdots + a_n)^2$。推导出 $\min(s, t)$是定义在 $[0, \infty)$上的协方差函数，并且 $M$是正定的。
2. 求 $\det M$。
3. $\max(s, t)$是定义在$[0, \infty)$上的协方差函数吗？
:::

::: exercise exr:gpr-bridge-numbers {level=1}
设 $X_t = B_t - t B_1$，其中$B$是布朗运动。

1. 求$X_t$的方差，以及$X_{1/4}$与$X_{3/4}$的相关系数。
2. 求$\mathbb{P}(|X_{1/2}| > 1)$，并与$\mathbb{P}(|B_{1/2}| > 1)$比较。
:::

::: exercise exr:gpr-cosine {level=1}
1. 求一个在$\mathbb{R}$上的平稳高斯过程，其协方差为$r(t) = \cos t$。
2. 设$X$是任意中心高斯过程，其协方差为此协方差。证明：对每个$t$，都有$X_t = X_0 \cos t + X_{\pi/2} \sin t$几乎必然成立。
3. 对于第1部分的过程，求$\mathbb{P}(\sup_t X_t > x)$关于$x > 0$的表达式。
:::

::: exercise exr:gpr-closure {level=2}
设$K$是定义在$T$上的协方差函数。

1. 对所有 $t$，有 $K(t, t) > 0$。证明 $K(s, t) / \sqrt{K(s, s) K(t, t)}$ 是一个协方差函数。
2. 设 $|K(s, t)| < 1$ 对所有 $s, t$ 成立。证明 $1/(1 - K(s, t))$ 和 $-\ln(1 - K(s, t))$ 是协方差函数。
3. 函数$e^{-|s - t|} - \frac12$在对角线上对称且为正。证明它不是在$\mathbb{R}$上的协方差函数，因此@prop:gpr-closure没有差分规则。
:::

::: exercise exr:gpr-stationary {level=2}
1. 设$U$在$[0, 2\pi)$上均匀分布，并设$X_t = \sqrt2 \cos(t + U)$。证明$X$是平稳的，求其协方差，并证明$X$不是高斯的。
2. 设$\xi_n$（$n \in \mathbb{Z}$）相互独立，同分布，均值为$0$，方差为$1$。设$X_n = \xi_n + c \, \xi_{n-1}$。证明$X$是平稳的，并求$r$。
3. 第2部分中$r(1)/r(0)$可能取哪些值？对于满足$|h| \ge 2$时$r(h) = 0$的弱平稳序列，哪些值是可能的？
:::

::: exercise exr:gpr-ou-inverse {level=2}
设$X$是$\mathbb{R}$上路径连续的 Ornstein-Uhlenbeck 过程，具有$\sigma = 1$和速率$\lambda$。设$W_0 = 0$，且对$t > 0$有$W_t = \sqrt{t} \, X_{(\ln t)/(2 \lambda)}$。证明$W$是布朗运动。至于在$0$处的连续性，把有理数时刻的值与布朗运动的值进行比较。
:::

::: exercise exr:gpr-bridge-time {level=2}
设$B$是布朗运动，对$0 \le t < 1$有$Y_t = (1 - t) B_{t/(1-t)}$，且$Y_1 = 0$。证明$Y$是布朗桥。由此证明：对布朗桥$X$和$a, b > 0$，有$\mathbb{P}(X_t \le a (1 - t) + bt \text{ for all } t \in [0, 1]) = \mathbb{P}(B_u \le a + bu \text{ for all } u \ge 0)$。
:::

::: exercise exr:gpr-eigenvalues {level=2}
证明@eq:gpr-brownian-eigen对$[0, 1]$上的$K(s, t) = \min(s, t)$成立。哪些边界条件取代了@ex:gpr-bridge-expansion中的条件？@eq:gpr-trace说明了什么？
:::

::: exercise exr:gpr-hurst {level=2}
考虑 $K_H$ 在 @eq:gpr-fbm 中对于 $H \ge 1$ 的情形。

1. 对于$H = 1$，找出具有这种协方差的高斯过程。它的路径看起来是什么样子？
2. 对于$H > 1$，证明$K_H$不是协方差函数。使用时间$1$和$2$。
3. 在$H \ge 1$时，@prop:gpr-fbm的证明在哪里失效？
:::

::: exercise exr:gpr-existence {level=3}
在$m = 0$的情况下，分两种情况证明@thm:gpr-existence的第2部分，不使用柯尔莫哥洛夫扩展定理。设$Z_1, Z_2, \ldots$是独立的，且服从标准正态分布。

1. 设$T = \{t_1, t_2, \ldots\}$是可数的。求出数值$L_{nj}$，使得$X_{t_n} = \sum_{j \le n} L_{nj} Z_j$具有协方差$K$。矩阵可以是奇异的。
2. 设$T = \mathbb{R}$，并设$K$连续。通过均方极限，把第1部分的过程从有理数时刻延拓到$\mathbb{R}$。
:::

::: exercise exr:gpr-herglotz {level=3}
证明序列情形下@thm:gpr-spectral的形式。偶函数$r \colon \mathbb{Z} \to \mathbb{R}$是弱平稳序列的协方差函数，当且仅当对$[-\pi, \pi]$上的某个有限测度$\mu$有$r(n) = \int \cos(nx) \, \mu(dx)$。在较难的方向上，考虑
$$ f_N(x) = \frac{1}{2 \pi N} \sum_{j=1}^{N} \sum_{k=1}^{N} r(j - k) e^{-i(j - k)x} . $$
证明$f_N \ge 0$，计算$\int_{-\pi}^{\pi} e^{inx} f_N(x) \, dx$，并使用@thm:wconv-prokhorov。
:::

::: exercise exr:gpr-markov {level=3}
设$(X_t)_{t \in T}$是区间$T$上的中心高斯过程，协方差为$K$，且对所有$t \in T$有$K(t, t) > 0$。

1. 证明：$X$具有马尔可夫性，当且仅当对所有满足$s < t < u$的$T$中的时刻有$K(s, u) K(t, t) = K(s, t) K(t, u)$。
2. 对$(0, \infty)$上的布朗运动和$(0, 1)$上的布朗桥验证这一点。对连续的协方差，重新推出@prop:gpr-doob。
3. 证明：分数布朗运动在$(0, \infty)$上仅当$H = \frac12$时为马尔可夫过程。使用时间$1$、$2$、$3$。
:::

::: exercise exr:gpr-posterior {level=3}
将@thm:gpr-posterior扩展为奇异矩阵$A$，所以$\sigma^2 = 0$。

1. 证明对每一个$s$，系统$A w = k(s)$都有解$w(s)$。
2. 证明：$\hat m(s) = m(s) + \langle w(s), Y - m_n \rangle$几乎必然与所选的解无关，并且定理的第1部分在$\hat K(s, t) = K(s, t) - \langle w(s), k(t) \rangle$下依然成立。
3. 将此应用于$K(s, t) = \cos(s - t)$以及时刻$0$、$\frac{\pi}{2}$、$\pi$。
:::

::: exercise exr:gpr-bridge-square {level=3}
设$X$为布朗桥，且$U = \int_0^1 X_t^2 \, dt$。

1. 证明$U = \sum_{k \ge 1} Z_k^2 / (k^2 \pi^2)$几乎必然成立，其中$Z_k$来自@eq:gpr-coefficients。
2. 求$U$的期望与方差。你可以使用$\sum 1/k^4 = \pi^4/90$。
3. 证明 $\mathbb{E}[e^{-uU}] = \prod_{k \ge 1} \big( 1 + 2u/(k^2 \pi^2) \big)^{-1/2}$ 对于 $u \ge 0$。
:::

::: exercise exr:gpr-displacement {level=4 source=uhlenbeckornstein1930}
设粒子的速度$V$是路径连续的 Ornstein-Uhlenbeck 过程，$D_t = \int_0^t V_s \, ds$为其位移。

1. 证明$D_t$服从正态分布，均值为$0$，方差为$\frac{2 \sigma^2}{\lambda^2} (\lambda t - 1 + e^{-\lambda t})$。当$t$较小时和较大时，这分别是什么？
2. 设 $\lambda \to \infty$，其中 $2 \sigma^2 / \lambda = c$ 固定。证明 $D$ 的有限维分布收敛于 $\sqrt{c} \, B$ 的有限维分布。
3. 阅读论文。找出其中关于均方位移的公式，并判断该论文中速度的初值是固定还是随机。
:::

::: exercise exr:gpr-mercer {level=4 source=mercer1909}
证明@prop:gpr-mercer。设$\mathcal{K} f(s) = \int_0^1 K(s, t) f(t) \, dt$。可以用到$\mathcal{K}$是$L^2$上的紧自伴算子。因此，对特征函数构成的正交标准序列$(e_k)$，当$\lambda_k \ne 0$时有$L^2$中的$\mathcal{K} f = \sum_k \lambda_k \langle f, e_k \rangle e_k$。

1. 证明：对连续的$f$有$\langle \mathcal{K} f, f \rangle \ge 0$；$\lambda_k > 0$；并且每个$e_k$都可以取为连续函数。
2. 证明$K - \sum_{k \le n} \lambda_k e_k(s) e_k(t)$具有非负对角线。推导$\sum_k \lambda_k e_k(t)^2 \le K(t, t)$。
3. 对于固定的$s$，证明$\sum_k \lambda_k e_k(s) e_k(t)$在$t$中一致收敛于$K(s, t)$。
4. 最后在对角线上应用迪尼定理。
5. 阅读论文。它包含以下哪些步骤？在关于$K$的何种假设下？
:::

::: exercise exr:gpr-fit {level=3 compute=true}
用协方差函数@eq:gpr-mauna-loa（其中$\theta_8 = 1$）对`co2_mm_mlo.txt`到2015年12月的数据拟合高斯过程。至少使用$30$个起始点。

1. 报告两个最佳局部极大值的参数及其对数似然。
2. 对两者分别报告2016年至2025年的平均误差，以及落在$95$%带内的月份数。
3. 重复测试，使用到2005年12月及之后十年的数据。在查看后期月份之前，先确定选择最大值的规则。
:::

::: exercise exr:gpr-lean-min {level=2 lean=true}
Mathlib 中布朗运动在有限时间集合上的协方差矩阵是`ProbabilityTheory.BrownianReal.covMatrix`。证明它的所有二次型都非负。

```lean
open ProbabilityTheory

example (I : Finset NNReal) (a : I → ℝ) :
    0 ≤ a ⬝ᵥ (BrownianReal.covMatrix I).mulVec a := by
  sorry
```
:::
