---
title: 练习
---

::: exercise exr:lind-growing-uniform {level=1}
设 $Y_k$ 在 $[-k, k]$ 上服从均匀分布，且相互独立，设 $S_n = Y_1 + \cdots + Y_n$。

1. 证明$s_n^2 = \operatorname{Var} S_n = n(n + 1)(2n + 1)/18$。
2. 利用@prop:lind-lyapunov-implies的第4部分证明$S_n / s_n \Rightarrow Z$。
3. $Y_k$在$[-2^k, 2^k]$上是否也成立？
:::

::: exercise exr:lind-cycle-moments {level=1}
设$K_n = I_1 + \cdots + I_n$为循环的个数，如@prop:lind-cycles所示。

1. 证明$\mathbb{E} K_n = H_n$和$\operatorname{Var} K_n = H_n - \sum_{k \le n} 1/k^2$，并验证$2.9290$和$1.3792$在$n = 10$中的值。
2. 证明$\log(n + 1) \le H_n \le 1 + \log n$，以及$\operatorname{Var} K_n / \log n \to 1$。
:::

::: exercise exr:lind-gaussian-linear {level=1}
设$X \sim N(0, \Sigma)$，其中$\Sigma = \begin{pmatrix} 1 & 0.8 \\ 0.8 & 1 \end{pmatrix}$，如@ex:lind-correlated-pair所示。设$U = X_1 + X_2$和$V = X_1 - X_2$。

1. 利用@prop:lind-gaussian-linear求$(U, V)$的分布。
2. 证明$U$与$V$相互独立，并计算$\mathbb{P}(U > 0, V > 0)$。
:::

::: exercise exr:lind-records {level=2}
设$R_n$为$1, \ldots, n$在均匀随机顺序中的记录数，如@ex:clt-records所示。

1. 证明$R_n / \log n \to 1$在概率中的情形，使用切比雪夫不等式。
2. 当$n = 1000$时，用正态分布估算$\mathbb{P}(R_n \ge 12)$，有三种方式：用均值$H_n$、离散度$s_n$以及格点修正$\frac12$，并作格点修正；不作修正；以及用$\log n$和$\sqrt{\log n}$。
3. 精确值为$0.05635$。哪个估计最好？用@alg:lind-cycles解释精确值是如何计算的。
:::

::: exercise exr:lind-cycles-lyapunov {level=2}
对于循环数组，设$\rho_n = \sum_{k \le n} \mathbb{E} \lvert I_k - 1/k \rvert^3 / s_n^3$，并设$\delta = 1$时利雅普诺夫和@def:lind-lyapunov。

1. 证明$\rho_n \le 1/s_n$，并得出李雅普诺夫条件成立。
2. 证明$\rho_n s_n \to 1$。$\rho_n$的Go值在$0.55918$和$0.29027$之间，分别对应$n = 10$和$n = 10^5$。将其与$1/s_n$比较。
:::

::: exercise exr:lind-binary-signs {level=2}
设$\varepsilon_1, \varepsilon_2, \ldots$为相互独立的公平符号，设$a_k = 2^k$，且设$S_n = \sum_{k \le n} a_k \varepsilon_k$满足$s_n^2 = \sum_{k \le n} 4^k$。

1. 最后一项在方差中的占比趋于$\frac34$，因此费勒条件不成立。
2. 证明$S_n / 2^n$服从$\sum_{j=0}^{n-1} 2^{-j} \varepsilon_{j+1}$的分布律，并且该分布律依分布收敛于$[-2, 2]$上的均匀分布。使用特征函数$\prod_j \cos(t/2^j)$及恒等式$\sin 2u = 2 \sin u \cos u$。
3. 可得$S_n / s_n$依分布收敛于$[-\sqrt{3}, \sqrt{3}]$上的均匀分布。
:::

::: exercise exr:lind-chi-squared {level=2}
设$Z$是$\mathbb{R}^k$中的标准正态向量，于是$Z \sim N(0, I)$。

1. 证明对$s < \frac12$有$\mathbb{E} e^{s Z_1^2} = (1 - 2s)^{-1/2}$。
2. 使用@thm:mgf-sum-independent和@thm:mgf-uniqueness证明$\lvert Z \rvert^2 \sim \chi^2(k)$，依据@def:cl-chi-squared。
3. 设$Q$为一个正交$k \times k$矩阵。证明$\lvert QZ \rvert^2$与$\lvert Z \rvert^2$具有相同的分布，有两种方法：从$\lvert QZ \rvert = \lvert Z \rvert$出发，以及从$QZ$的分布出发。
:::

::: exercise exr:lind-sqrt-array {level=3}
兰兰以概率$1/(2k)$取值$Y_k = \pm \sqrt{k}$，以概率$Y_k = 0$取其他值，彼此独立，且令$S_n = Y_1 + \cdots + Y_n$。

1. 证明$\operatorname{Var} Y_k = 1$，费勒条件成立，并且对$0 < \varepsilon < 1$有$L_n(\varepsilon) \to 1 - \varepsilon^2$。
2. 由@thm:lind-lindeberg-feller得出结论：$S_n / \sqrt{n}$不依分布收敛于$N(0, 1)$。
3. 证明 $\varphi_{S_n/\sqrt{n}}(t) \to \exp\big( -\int_0^1 (1 - \cos t\sqrt{u}) \, u^{-1} \, du \big)$，并计算在 $t = 1$ 和 $t = 2$ 处的极限。与 $e^{-t^2/2}$ 比较。
:::

::: exercise exr:lind-vector-lindeberg {level=3}
设$X_{n,1}, \ldots, X_{n,k_n}$为$\mathbb{R}^d$中的独立随机向量，对每个$n$，其均值为$0$，协方差矩阵为$C_{n,k}$。假设$\sum_k C_{n,k} \to \Sigma$，且对每个$\varepsilon > 0$有$\sum_k \mathbb{E}\big[\lvert X_{n,k} \rvert^2 \mathbf{1}\{\lvert X_{n,k} \rvert > \varepsilon\}\big] \to 0$。

1. 固定$a \in \mathbb{R}^d$，其中$\langle a, \Sigma a \rangle > 0$。证明，将实数列$\langle a, X_{n,k} \rangle$除以行和的标准差后，它满足林德伯格条件。
2. 证明$\sum_k X_{n,k} \Rightarrow N(0, \Sigma)$。对满足$\langle a, \Sigma a \rangle = 0$的方向，用切比雪夫不等式处理。
:::

::: exercise exr:lind-gaussian-density {level=3}
设$\Sigma$是对称正定矩阵，且设$X \sim N(\mu, \Sigma)$。

1. 写出 $\Sigma = A A^{\mathsf T}$，使得 $A$可逆，并利用 $X = \mu + AZ$ 和变量替换公式，证明 $X$具有该密度。
$$ f(x) = \frac{1}{(2\pi)^{d/2} \sqrt{\det \Sigma}} \exp\Big( -\frac12 \langle x - \mu, \Sigma^{-1} (x - \mu) \rangle \Big) . $$
2. 对于$d = 2$，验证这是否为@def:bivariate-normal的二元正态密度。
3. 证明$f$为常数的集合是椭圆，如@fig:lind-gaussian-vector所示，并求出矩阵@ex:lind-correlated-pair的椭圆的主轴。
:::

::: exercise exr:lind-sample-mean {level=3}
设$X_1, \ldots, X_n$相互独立且$N(\mu, \sigma^2)$，均值为$\bar X$。

1. 证明向量$(\bar X, X_1 - \bar X, \ldots, X_n - \bar X)$是$\mathbb{R}^{n+1}$中的高斯向量。
2. 证明$\bar X$与每一个$X_i - \bar X$不相关，并由@prop:lind-uncorrelated-independent推得$\bar X$与样本方差$\frac{1}{n-1} \sum_i (X_i - \bar X)^2$相互独立。
3. 用@prop:lind-pearson的证明方法，证明$\sum_i (X_i - \bar X)^2 / \sigma^2 \sim \chi^2(n - 1)$。
:::

::: exercise exr:lind-berry-esseen-bounded {level=3}
设$X$的均值为$\mu$，方差为$\sigma^2 > 0$。

1. 若$\lvert X - \mu \rvert \le M$，证明$\rho/\sigma^3 \le M/\sigma$。
2. 对于具有$p = 0.1$的伯努利定律，求出最小的$n$，使得@thm:lind-berry-esseen的界不超过$0.01$，并求出@prop:berry-esseen的界同样满足此条件。
3. @ex:lind-binomial-error中的表格给出了$n$很大时的$\sqrt{n} \, d_n \approx 0.842$。要使$d_n \le 0.01$成立，$n$大约需要多大？
:::

::: exercise exr:lind-one-sided-pareto {level=3}
设 $X \ge 1$ 以 $\mathbb{P}(X > x) = x^{-\alpha}$ 对 $x \ge 1$，其中 $1 < \alpha < 2$，因此 $\mathbb{E} X = \alpha/(\alpha - 1)$。

1. 设 $\psi(s) = \mathbb{E}\big[e^{is(X - \mathbb{E} X)}\big]$。证明 $n \big( \psi(t/n^{1/\alpha}) - 1 \big) \to \int_0^\infty (e^{itx} - 1 - itx) \, \alpha x^{-\alpha - 1} \, dx$。
2. 接受这个积分等于 $\alpha \Gamma(-\alpha) \lvert t \rvert^\alpha (\cos(\pi\alpha/2) - i \operatorname{sgn}(t) \sin(\pi\alpha/2))$。对于 $\alpha = 3/2$，证明它等于 $-\sqrt{2\pi} \lvert t \rvert^{3/2} (1 + i \operatorname{sgn} t)$。
3. 可得$(S_n - n \mathbb{E} X)/n^{1/\alpha}$依分布收敛，且极限指数的实部与$c_\alpha$中的@thm:lind-stable一致。
:::

::: exercise exr:lind-cauchy-limit {level=2}
在@thm:lind-stable中取$\alpha = 1$。

1. 分部积分，并利用@lem:chf-sine-integral证明$c_1 = \int_0^\infty (1 - \cos u)/u^2 \, du = \pi/2$。
2. 得出$S_n/n$依分布趋于柯西律，并求其四分位数。
3. 与@ex:lind-symmetric-pareto中$n = 1000$时$\mathbb{E} \cos(S_n/n)$的模拟值$0.2058$比较。
:::

::: exercise exr:lind-lindeberg-1922 {level=4 source=lindeberg1922}
阅读林德伯格1922年的论文。找出他提出的条件以及他在替换过程中使用的测试函数。将他对于一次替换的界与@thm:lind-replacement证明中的界进行比较，并解释为何他需要三次有界的导数。
:::

::: exercise exr:lind-feller-1936 {level=4 source=feller1936}
阅读费勒关于中心极限定理的论文。找出他关于每一项较小的条件形式，以及他证明林德伯格条件必要性的证明。将其与@thm:lind-lindeberg-feller的第2部分进行比较，该部分使用了$1 - \varphi_{n,k}(t)$的实部。
:::

::: exercise exr:lind-cycle-distance {level=2 compute=true}
使用来自@alg:lind-cycles的$K_n$定律以及Go包中的`KolmogorovLattice`函数。

1. 对 $n = 10, 10^2, \ldots, 10^4$，计算 $d_n = \sup_x \lvert \mathbb{P}(K_n \le x) - \Phi((x - H_n)/s_n) \rvert$，并检验 @ex:lind-cycles-clt 的值。
2. 计算 $d_n \sqrt{n}$ 和 $d_n s_n$。其中哪一个保持有界？这说明了收敛速率如何？
3. 计算比值 $d_n/\rho_n$，并与@thm:lind-berry-esseen中的常数 $3$进行比较。
:::

::: exercise exr:lind-lean {level=2 lean=true}
Mathlib 证明了同分布独立实值变量的中心极限定理，极限分布为 `ProbabilityTheory.tendstoInDistribution_inv_sqrt_mul_sum`。其假设包括：极限服从分布 `HasLaw Y (gaussianReal 0 1)`、均值为 $0$、二阶矩为 $1$、独立性 `iIndepFun X P`、同分布 `IdentDistrib (X i) (X 0) P P`。把它用于一列公平符号时，你必须证明二阶矩为 $1$。

```lean
open MeasureTheory ProbabilityTheory Filter
open scoped Real Topology

example {Ω Ω' : Type*} {mΩ : MeasurableSpace Ω} {mΩ' : MeasurableSpace Ω'}
    {P : Measure Ω} [IsProbabilityMeasure P] {P' : Measure Ω'} [IsProbabilityMeasure P']
    {X : ℕ → Ω → ℝ} {Y : Ω' → ℝ} (hY : HasLaw Y (gaussianReal 0 1) P')
    (hsign : ∀ i ω, X i ω = 1 ∨ X i ω = -1) (h0 : P[X 0] = 0)
    (hindep : iIndepFun X P) (hident : ∀ i, IdentDistrib (X i) (X 0) P P) :
    TendstoInDistribution (fun (n : ℕ) ω ↦ (√n)⁻¹ * ∑ k ∈ Finset.range n, X k ω) atTop Y
      (fun _ ↦ P) P' := by
  sorry
```
:::
