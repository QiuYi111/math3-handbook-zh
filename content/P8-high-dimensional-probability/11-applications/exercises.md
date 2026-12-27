---
title: 练习
---

::: exercise exr:aps-halves {level=1}
计算 $\operatorname{diag}(1, \frac12, \frac14, \ldots, 2^{-(n-1)})$ 的有效秩。对于 $n \to \infty$，@eq:aps-effective-rank 给出了怎样的界？
:::

::: exercise exr:aps-accuracy {level=1}
用 $10{,}000$ 个点的样本估计 $\Sigma$，误差为 $\lVert \Sigma \rVert$ 的 $10$%。误差与 $1/\sqrt N$ 成正比。哪个 $N$ 给出 $1$%？
:::

::: exercise exr:aps-corner {level=1}
求 $\lVert \cdot \rVert_1$ 在 $(1, 1)$ 处、在 $\mathbb{R}^2$ 中的下降锥。哪些 $1 \times 2$ 矩阵能恢复 $(1, 1)$？
:::

::: exercise exr:aps-dependent {level=1}
设 $2s \le n$，并设 $A$ 是有 $2s$ 个线性相关列的矩阵。证明不存在任何方法能从 $Ax$ 中找出所有 $s$-稀疏向量 $x$。由此推出 $m \ge 2s$ 是必要的。
:::

::: exercise exr:aps-unknown-mean {level=2}
设$X$的协方差矩阵为$\Sigma$，且具有未知均值$\mu$。设$\bar X = \frac1N \sum_i X_i$和$\hat\Sigma = \frac1N \sum_i (X_i - \bar X)(X_i - \bar X)^{\mathsf T}$。

1. 证明 $\hat\Sigma = \frac1N \sum_i (X_i - \mu)(X_i - \mu)^{\mathsf T} - (\bar X - \mu)(\bar X - \mu)^{\mathsf T}$。
2. 证明最后一个矩阵的范数的期望至多为 $\frac nN \lVert \Sigma \rVert$。由此推出：若 $X - \mu$ 满足 @eq:aps-relative，则对另一个 $C$，@eq:aps-covariance 对 $\hat\Sigma$ 成立。
3. 在 $\frac1N$ 的位置上取哪个因子，才能使 $\hat\Sigma$ 的期望等于 $\Sigma$？
:::

::: exercise exr:aps-kernel {level=2}
证明 @prop:aps-kernel。别忘了说明解存在。
:::

::: exercise exr:aps-supports {level=2}
设 $A$ 是$m \times n$矩阵，其元素相互独立且服从 $N(0, 1)$，设 $1 \le s \le n$。对 $u \ge 0$，设
$$ \delta = \frac1{\sqrt m} \Big( \sqrt s + \sqrt{2s \log \frac{en}s} + u \Big) . $$
用 @thm:gcp-gaussian-matrix 证明：若 $\delta \le 1$，则 @eq:aps-isometry 以至少 $1 - 2e^{-u^2/2}$ 的概率成立。对于 $n = 1{,}000$、$s = 30$ 和 $\delta = \frac16$，各需要多少行？
:::

::: exercise exr:aps-few-samples {level=2}
设$\Sigma$可逆，且其最小特征值为$\lambda_n > 0$。

1. 证明：若 $\lVert \Sigma_N - \Sigma \rVert < \lambda_n$，则 $\Sigma_N$ 可逆。由此推出这需要 $N \ge n$。
2. 证明对每个$N < n$及每个样本，都有$\lVert \Sigma^{-1/2} \Sigma_N \Sigma^{-1/2} - I \rVert \ge 1$。
:::

::: exercise exr:aps-components {level=2}
证明 @prop:aps-components。然后设 $\Sigma = \operatorname{diag}(1 + \gamma, 1)$，$S = \operatorname{diag}(1, 1 + \gamma)$。$S - \Sigma$ 的范数是多少？前几个特征向量彼此相差多少？
:::

::: exercise exr:aps-width {level=3}
设 $1 \le s \le n$ 和 $\tau = \sqrt{2 \log(n/s)}$。

1. 证明 $\mathbb{E} (\lvert g_1 \rvert - \tau)_+^2 = \frac{2 e^{-\tau^2/2}}{\sqrt{2\pi}} \int_0^\infty v^2 e^{-\tau v - v^2/2} \, dv$。
2. 证明 $1 - \frac sn \le \frac{\tau}{\sqrt2}$ 和 $\tau e^{-\tau v} \le \frac1{ev}$ 对于 $v > 0$ 成立。
3. 证明 @eq:aps-descent-width。
:::

::: exercise exr:aps-lower {level=3}
设$X$为标准高斯向量，且$L = \lVert \Sigma_N - I \rVert$。分步证明@prop:aps-covariance-lower。

1. 对于$n \ge 2$，利用$X_1$的方向来证明$\mathbb{E} L \ge \frac{n-1}N$。
2. 对于$n \ge 2$，利用$\Sigma_N - I$的第一列来证明$\mathbb{E} L \ge \frac1N a_N a_{n-1} \ge \frac2\pi \sqrt{\frac{n-1}N}$。
3. 对于$n = 1$，用$\sum_i (X_i^2 - 1)$的二阶矩与四阶矩来证明$\mathbb{E} L \ge \frac{0.36}{\sqrt N}$。
:::

::: exercise exr:aps-low-rank {level=3}
设$X = U \operatorname{diag}(\sigma_k) V^{\mathsf T}$的秩为$r \ge 1$，如@sec:aps-low-rank所示。对于矩阵$G$，令$G_\perp = (I - UU^{\mathsf T}) G (I - VV^{\mathsf T})$和$G_1 = G - G_\perp$。

1. 证明：若$\lVert W \rVert \le 1$、$U^{\mathsf T} W = 0$和$WV = 0$成立，则对下降锥闭包中的每个$H$，都有$\langle UV^{\mathsf T} + W, H \rangle \le 0$成立。
2. 设$G$的各元素相互独立，且服从$N(0, 1)$分布。证明$G_1$和$G_\perp$相互独立，并且$\mathbb{E} \lVert G_1 \rVert_F^2 = r(n_1 + n_2 - r)$。
3. 取满足$\tau = \lVert G_\perp \rVert$的$Z = \tau UV^{\mathsf T} + G_\perp$，并证明@eq:aps-low-rank。
:::

::: exercise exr:aps-coupons {level=3}
设$X = \sqrt n \, e_J$如@ex:aps-basis所述，并设$n \ge 10$和$N \le \frac12 n \log n$。证明$\mathbb{E} \lVert \Sigma_N - I \rVert \ge 0.6$。因此，在@thm:aps-covariance-general中，量级小于$n \log n$的样本不够用。
:::

::: exercise exr:aps-noise {level=3}
证明@cor:aps-noise。使用@eq:aps-long-directions中的集合$V$，取$\rho = 4 (w(T) + \eta \sqrt m)/a_m$，并对函数$A \mapsto \min_{v \in V} \lvert Av \rvert$使用@thm:lsi-herbst。
:::

::: exercise exr:aps-one-bit {level=3 source=planvershynin2013}
设$T \subseteq S^{n-1}$为紧集且$x \in T$。设$A_1, \ldots, A_m$为在$\mathbb{R}^n$中的独立标准高斯向量。我们仅观测到$b_i = \operatorname{sgn} \langle A_i, x \rangle$的符号。设$z = \sqrt{\frac\pi2} \, \frac1m \sum_i b_i A_i$，并设$\hat x$为$T$中具有最大$\langle z, \hat x \rangle$的任意一点。

1. 证明 $\mathbb{E} z = x$。
2. 证明 $\lvert \hat x - x \rvert^2 \le 2 \langle z - x, \hat x - x \rangle$。
3. 写出$A_i = \langle A_i, x \rangle x + A_i'$。证明$\frac{1}{\sqrt m} \sum_i b_i A_i'$是$x^\perp$中的标准高斯向量。
4. 证明：不论如何选取$\hat x$，最大的$\lvert \hat x - x \rvert^2$的期望值至多为$7 w(T)/\sqrt m$。
:::

::: exercise exr:aps-four-moments {level=4 source=srivastavavershynin2013}
设$X$为各向同性向量，且对每个单位向量$x$都有$\mathbb{E} \langle X, x \rangle^4 \le L$。证明$N \ge 1{,}700 L n$个样本对$\mathbb{E} \lambda_{\min}(\Sigma_N) \ge \frac12$已经足够。$X$的长度无需有界，也不需要出现对数项。

1. 设 $R > 0$ 和 $\psi(u) = \min(u^2, R^2)$。证明 $\mathbb{E} \psi(\langle X, x \rangle) \ge 1 - L/R^2$，且 $\psi$ 是 $2R$-Lipschitz。
2. 设$D = \sup_{\lvert x \rvert = 1} \big( \mathbb{E} \psi(\langle X, x \rangle) - \frac1N \sum_i \psi(\langle X_i, x \rangle) \big)$。利用样本的一个独立副本，证明$\mathbb{E} D \le \frac2N \sqrt{\frac\pi2} \, \mathbb{E} \sup_{\lvert x \rvert = 1} \sum_i g_i \psi(\langle X_i, x \rangle)$，其中$g_i$服从标准正态分布，且与样本相互独立。
3. 去掉$\psi$，并利用@thm:gcp-sudakov-fernique，完成证明。
:::

::: exercise exr:aps-table {level=2 compute=true}
取$n = 200$和$s = 5, 10, 20$。对每个$m = 10, 20, \ldots, 120$，统计@alg:aps-l1在$20$次运行中的成功次数。统计前$m$次运行，至少成功$10$次；也统计前$m$次运行，成功$20$次；两种情形都要求$2s \log(n/s) + \frac54 s$。
:::

::: exercise exr:aps-lean-unique {level=2 lean=true}
用 Lean 证明@prop:aps-kernel的一个方向。若对$A$的核中的每个$h \ne 0$，都有$\lVert x + h \rVert_1 > \lVert x \rVert_1$，则$x$是最小$\ell^1$范数的唯一解。

```lean
example {m n : ℕ} (A : Matrix (Fin m) (Fin n) ℝ) (x : Fin n → ℝ)
    (hx : ∀ h : Fin n → ℝ, A.mulVec h = 0 → h ≠ 0 →
      ∑ i, |x i| < ∑ i, |x i + h i|)
    (z : Fin n → ℝ) (hz : A.mulVec z = A.mulVec x) (hne : z ≠ x) :
    ∑ i, |x i| < ∑ i, |z i| := by
  sorry
```
:::

## 讨论

- **教一位同学。** 在平面上画出$\ell^1$的球，并解释为什么一条经过顶点的直线常常碰不到球的其余部分。然后解释$\mathbb{R}^{100}$中会有什么变化。
- **讨论。** 一家银行有$500$日的$1{,}000$只股票收益率。它关于协方差矩阵能说明什么？哪些额外信息会有帮助？
- **项目。** 在程序中将$A$的高斯元素换成随机符号，并重复@fig:aps-success。然后使用$\mathbb{R}^n$的基中的行。会出现什么情况？为什么？
