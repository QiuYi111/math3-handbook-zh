---
title: 练习
---

::: exercise exr:pexp-two-ways-exp {level=1}
设$X$服从均值为$1$的指数分布，它建立在$\Omega = (0, 1)$上，以均匀分布为$X(\omega) = -\log(1 - \omega)$。用两种方式计算$\mathbb{E}[e^{X/2}]$：一是对$\Omega$积分，二是关于$X$的分布积分。对于哪些$\theta$，$\mathbb{E}[e^{\theta X}]$有限？
:::

::: exercise exr:pexp-markov-poisson {level=1}
设$X$是均值为$2$的泊松随机变量。用马尔可夫不等式、切比雪夫不等式和切尔诺夫界$\mathbb{P}(X \ge a) \le e^{-\theta a} \mathbb{E}[e^{\theta X}]$在最佳$\theta > 0$处估计$\mathbb{P}(X \ge 6)$。将三个界与精确值比较。
:::

::: exercise exr:pexp-geometric-tail {level=1}
设$N$在$\{1, 2, \ldots\}$上服从几何分布，成功概率为$p$，因此$\mathbb{P}(N > k) = (1 - p)^k$。用尾和公式求$\mathbb{E}[N]$。再用$\mathbb{E}[N^2] = \sum_{k \ge 0} (2k + 1) \, \mathbb{P}(N > k)$求$\mathbb{E}[N^2]$和方差。从形式$\mathbb{E}[X^p] = \int_0^\infty p t^{p-1} \, \mathbb{P}(X > t) \, dt$出发证明$\mathbb{E}[N^2]$的公式。
:::

::: exercise exr:pexp-l2-l1 {level=2}
设$X_n \to X$在$L^2$中成立。

1. 证明$X_n \to X$在$L^1$中成立，并且$\mathbb{E}[X_n] \to \mathbb{E}[X]$。
2. 证明$\mathbb{E}[X_n^2] \to \mathbb{E}[X^2]$和$\operatorname{Var}(X_n) \to \operatorname{Var}(X)$。提示：在$L^2$中使用三角不等式。
3. 给出一个在$L^1$中收敛但在$L^2$中不收敛的序列。
:::

::: exercise exr:pexp-ui-sums {level=2}
1. 设$(X_i)_{i \in I}$和$(Y_i)_{i \in I}$都一致可积。证明$(X_i + Y_i)_{i \in I}$一致可积。
2. 设$X_1, X_2, \ldots$可积且同分布，并设$\bar X_n = (X_1 + \cdots + X_n)/n$。证明$(\bar X_n)$一致可积。提示：使用@prop:pexp-ui-forms的第二种形式。
3. 由维塔利定理推出：弱大数定律P1在$L^1$中也成立，即若$\bar X_n \to \mathbb{E}[X_1]$依概率成立，则$\mathbb{E}|\bar X_n - \mathbb{E}[X_1]| \to 0$。
:::

::: exercise exr:pexp-typewriter {level=2}
对于打字机@ex:pexp-four-sequences：

1. 对每个$p \ge 1$计算$\mathbb{E}|X_n|^p$，并证明在每个$L^p$中都有$X_n \to 0$。
2. 证明在每一点都有$\sup_n X_n = 1$。因此打字机序列被常数$1$控制。为什么控制收敛定理不能给出几乎必然收敛？
3. 证明子列$n_k = 2^{k + 1} - 1$在每个$\omega \in [0, 1)$处收敛于$0$。
:::

::: exercise exr:pexp-scheffe-normal {level=2}
设$f_\mu$为均值为$\mu > 0$、方差为$1$的正态分布的密度函数。

1. 证明$f_\mu(x) > f_0(x)$当且仅当$x > \mu/2$。
2. 推导出 $\int |f_\mu - f_0| \, dx = 2\big(2\Phi(\mu/2) - 1\big)$，并找出事件 $A$，其中 $|P_\mu(A) - P_0(A)|$最大。
3. @ex:pexp-scheffe-normal取$\mu = \frac1n$。用$\Phi$表或程序检验它在$n = 1$和$n = 16$处的值。
:::

::: exercise exr:pexp-wald-stopping {level=2}
设$X_1, X_2, \ldots$独立，都在$[0, 1]$上均匀分布；设$N$是第一个$n$，使得$X_1 + \cdots + X_n > 1$。

1. 证明当$n \ge 0$时$\mathbb{P}(N > n) = 1/n!$，并推出$\mathbb{E}[N] = e$。
2. 证明$X_i$与事件$\{N \ge i\}$独立，并利用@prop:pexp-random-sum求$\mathbb{E}[X_1 + \cdots + X_N]$。
3. 证明$\mathbb{E}[X_1 + \cdots + X_{N - 1}] = e - 2$，其中$s^{n-1}/(n-1)!$是$X_1 + \cdots + X_n$在$[0, 1]$上的密度。推出$\mathbb{E}[X_N]$。最后一项$X_N$在$[0, 1]$上是否均匀？
:::

::: exercise exr:pexp-tilt-laws {level=2}
用@eq:pexp-tilt在每种情况下求倾斜后的分布。

1. $X$服从均值为$0$、方差为$\sigma^2$的正态分布，并由$\theta$倾斜。
2. $X$是速率为$\lambda$的指数分布，并由$\theta < \lambda$倾斜。
3. $X$是均值为$\lambda$的泊松分布，经$\theta$倾斜。

每种情况都检查倾斜分布的均值是否为$M'(\theta)/M(\theta)$。
:::

::: exercise exr:pexp-vitali-converse {level=3}
证明@thm:pexp-vitali的逆命题：如果$X_n$和$X$可积且$\mathbb{E}|X_n - X| \to 0$，那么$(X_n)$一致可积。提示：对$\varepsilon > 0$，选$n_0$，使$\mathbb{E}|X_n - X| < \varepsilon$对$n > n_0$成立。对有限族$X_1, \ldots, X_{n_0}, X$使用@prop:pexp-bounded-lp-ui的第1部分，并使用@prop:pexp-ui-forms的第二种形式。
:::

::: exercise exr:pexp-vallee-poussin-converse {level=3}
证明@thm:pexp-vallee-poussin的“仅当”部分。设$(X_i)$一致可积。

1. 选$K_1 < K_2 < \cdots$，使$\sup_i \mathbb{E}\big[(|X_i| - K_j)^+\big] \le 2^{-j}$成立；这是可行的，因为$(x - K)^+ \le x \mathbf{1}\{x > K\}$。
2. 令$G(x) = \sum_j (x - K_j)^+$。证明$G$是凸的、不减的且有限的，并且$G(x)/x \to \infty$。
3. 证明 $\sup_i \mathbb{E}[G(|X_i|)] \le 1$。
:::

::: exercise exr:pexp-density-machine {level=3}
设$X$的密度为$f$，因此对每个博雷尔集$B$有$\mu_X(B) = \int_B f \, dx$。用标准方法证明：对每个博雷尔集$g \ge 0$及每个$g$满足$\int |g| f \, dx < \infty$，有$\mathbb{E}[g(X)] = \int g f \, dx$。在每一步中使用了N6中的哪些定理？推导出P1关于$\mathbb{E}[X]$和$\operatorname{Var}(X)$的公式。
:::

::: exercise exr:pexp-metric-probability {level=3}
设$d$为@prop:pexp-metric-probability的距离。

1. 证明一般有$d(cX, 0) \ne |c| \, d(X, 0)$，所以$d$不是来自一个范数。
2. 证明$d$的柯西序列在概率意义下收敛。提示：取一个具有$d(X_{n_{k+1}}, X_{n_k}) < 4^{-k}$的子列，并使用博雷尔-坎特利引理。
3. 证明随机变量上不存在距离$\rho$满足：$\rho(X_n, X) \to 0$当且仅当$X_n \to X$几乎必然成立。使用打字机序列和@prop:pexp-subsequence的第2部分。
:::

::: exercise exr:pexp-escape-ui {level=3}
设$X_n \ge 0$几乎必然满足$X_n \to X$，且$\mathbb{E}[X] < \infty$。使用@prop:pexp-escape而不使用维塔利定理，证明$\mathbb{E}[X_n] \to \mathbb{E}[X]$当且仅当族$(X_n)_{n \ge n_0}$对某个$n_0$一致可积。为什么陈述中需要指标$n_0$？如果每个$X_n$都可积，为什么可以去掉它？
:::

::: exercise exr:pexp-vallee-poussin-1915 {level=4 source=vallee1915}
在1915年关于勒贝格积分的论文中，查尔斯·德·拉·瓦尔·普桑研究了积分极限等于极限的积分的情形。阅读他关于“积分号下取极限”的部分，用本章的语言表述他的条件，并与@thm:pexp-vallee-poussin进行比较。然后证明：若一个函数族在奥尔利茨意义下有界，即满足$\sup_i \mathbb{E}[|X_i| \log^+ |X_i|] < \infty$，则该族是均匀可积的，并给出一个均匀可积但不满足此有界的例子。
:::

::: exercise exr:pexp-scheffe-1947 {level=4 source=scheffe1947}
亨利·谢费于1947年发表了引理，题为《概率分布的一个有用收敛定理》。阅读该论文并陈述他的定理，然后证明这些推论。

1. 如果密度$f_n$几乎处处趋近于$f$，则分布律收敛。
2. 逆命题为假：在$[0, 1]$上的密度$f_n(x) = 1 + \sin(2\pi n x)$的分布律收敛于均匀分布，且对每个$n$都有$\int_0^1 |f_n - 1| \, dx = 2/\pi$。
3. 用第2部分解释为什么依分布收敛不能同时控制所有事件$|P_n(A) - P(A)|$中的$A$。
:::

::: exercise exr:pexp-ui-compute {level=2 compute=true}
用`examples/P3/integrability`中的`SupTailMean`对三类@ex:pexp-ui-three-families在$K = 1, 4, 16, 64$处估计$\sup_n \mathbb{E}[|X_n| \mathbf{1}\{|X_n| > K\}]$上关于$n = 1, 2, 4, \ldots, 1024$的值。与精确值比较。然后将帕累托族的抽样次数从$2 \times 10^5$增加到$2 \times 10^6$，并解释估计为何几乎不变。
:::

::: exercise exr:pexp-lean {level=2 lean=true}
在 Mathlib 中，关于测度 `P` 下的 $X$ 定律是 `P.map X`，而 `P.real s` 是 `s` 的概率，以实数表示。证明实值函数 $X$ 与 $g$ 的变量替换公式 @thm:pexp-change-variables，以及形式为 $a \, \mathbb{P}(X \ge a) \le \mathbb{E}[X]$ 的马尔可夫不等式。

```lean
open MeasureTheory

example {Ω : Type*} [MeasurableSpace Ω] (P : Measure Ω) {X : Ω → ℝ} (hX : Measurable X)
    {g : ℝ → ℝ} (hg : Measurable g) :
    ∫ x, g x ∂(P.map X) = ∫ ω, g (X ω) ∂P := by
  sorry

example {Ω : Type*} [MeasurableSpace Ω] (P : Measure Ω) {X : Ω → ℝ}
    (hX0 : 0 ≤ᵐ[P] X) (hXi : Integrable X P) (a : ℝ) :
    a * P.real {ω | a ≤ X ω} ≤ ∫ ω, X ω ∂P := by
  sorry
```
:::
