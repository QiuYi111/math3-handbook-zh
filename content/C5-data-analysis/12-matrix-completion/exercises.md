---
title: 练习
---

::: exercise exr:mcp-two-by-two {level=1}
证明每个$A \in \mathbb{R}^{2 \times 2}$都满足$\lVert A \rVert_*^2 = \lVert A \rVert_F^2 + 2 |\det A|$。求行分别为$(1, 2)$和$(3, 4)$的矩阵的核范数。
:::

::: exercise exr:mcp-threshold {level=1}
设$A = \operatorname{diag}(5, 2, 0.5)$。求$\mathcal{D}_1(A)$和$H_1(A)$，并给出它们的秩和核范数。当$\lambda = 1$时，分别在两者上计算@eq:mcp-prox，并验证$\mathcal{D}_1(A)$的值更小。
:::

::: exercise exr:mcp-degrees {level=1}
证明每个秩为 $r$ 的 $n \times p$ 矩阵都是 $A B^{\mathsf T}$，可分解为一个大小为 $n \times r$ 的 $A$ 和一个大小为 $p \times r$ 的 $B$，二者秩均为 $r$。证明当有两个这样的矩阵对时，$A B^{\mathsf T} = A' B'^{\mathsf T}$ 成立当且仅当 $A' = A R$ 和 $B' = B R^{-\mathsf T}$ 对于一个可逆的 $r \times r$ 矩阵 $R$ 成立。得出这些矩阵有 $r (n + p - r)$ 个自由参数，并求出 $n = p = 200$ 和 $r = 5$ 的自由参数个数。
:::

::: exercise exr:mcp-unrecoverable {level=2}
证明 @prop:mcp-unrecoverable。
:::

::: exercise exr:mcp-als-ridge {level=2}
证明 @prop:mcp-als-ridge。
:::

::: exercise exr:mcp-trace-subgradient {level=2}
设$X = U \Sigma V^{\mathsf T}$为紧凑奇异值分解。用迹不等式@eq:cond-trace-inequality证明$U V^{\mathsf T}$是核范数在$X$处的次梯度，并给出不使用@thm:mcp-subdifferential的证明。
:::

::: exercise exr:mcp-psd-trace {level=2}
证明半正定矩阵的核范数等于它的迹；并证明特征值为$\lambda_i$的对称矩阵，其核范数为$\sum_i |\lambda_i|$。证明对每个方阵$A$都有$|\operatorname{tr} A| \le \lVert A \rVert_*$。对于对称矩阵$A$，何时等号成立？
:::

::: exercise exr:mcp-norm-chain {level=2}
设$A$的秩为$r \ge 1$。证明$\lVert A \rVert_2 \le \lVert A \rVert_F \le \lVert A \rVert_* \le \sqrt r \, \lVert A \rVert_F \le r \lVert A \rVert_2$。在第三个不等式中，哪些矩阵取等号？
:::

::: exercise exr:mcp-diagonal-subdifferential {level=3}
给出@thm:mcp-subdifferential的第二个证明。(a) 设$\lVert \cdot \rVert$是$\mathbb{R}^d$上的范数，其对偶范数是@def:cond-dual-norm的$\lVert \cdot \rVert_D$。证明$\partial \lVert x \rVert = \{ g : \lVert g \rVert_D \le 1 , \ \langle g, x \rangle = \lVert x \rVert \}$，并求出 1-范数的次微分。(b) 设$\Sigma \in \mathbb{R}^{m \times n}$是对角矩阵，其中对$i \le r$有$\Sigma_{ii} = \sigma_i > 0$，其余元素均为 0。证明$\lVert \cdot \rVert_*$在$\Sigma$处的次梯度是满足以下条件的矩阵：对角线上有块$I_r$和块$W$，其他位置的块均为零，并且$\lVert W \rVert_2 \le 1$。(c) 由完全 SVD$A = \tilde U \Sigma \tilde V^{\mathsf T}$推出该定理。
:::

::: exercise exr:mcp-balanced {level=3}
设$Z \in \mathbb{R}^{m \times n}$且$k \ge \operatorname{rank} Z$。证明$\lVert Z \rVert_*$是$\lVert U \rVert_F \lVert V \rVert_F$在$Z = U V^{\mathsf T}$且具有$k$列的因子分解中的最小值。然后证明@eq:mcp-variational的每个极小值点都是平衡的：$U^{\mathsf T} U = V^{\mathsf T} V$。考虑小$t$时的因子$U (I + t E)$和$V (I + t E)^{-\mathsf T}$。
:::

::: exercise exr:mcp-svt-trace {level=3}
给出@thm:mcp-svt的另一种证明，且不使用@thm:mcp-subdifferential。利用@eq:cond-trace-inequality证明@eq:mcp-prox至少等于$\sum_i \big( \frac12 (\sigma_i(A) - \sigma_i(Z))^2 + \lambda \sigma_i(Z) \big)$，对$\sigma_i(Z) \ge 0$使这个下界最小，并验证$\mathcal{D}_\lambda(A)$能达到该下界。为什么最小值点是唯一的？
:::

::: exercise exr:mcp-soft-impute-rate {level=3}
设$Z^*$使@eq:mcp-objective最小。扩展@thm:mcp-soft-impute：证明软插值的迭代对$K \ge 1$满足$f(Z_K) - f^* \le \lVert Z_0 - Z^* \rVert_F^2 / (2K)$。使用$Z = Z^*$处定理证明中的不等式$Q_k(Z) \ge Q_k(Z_{k+1}) + \frac12 \lVert Z - Z_{k+1} \rVert_F^2$。
:::

::: exercise exr:mcp-certificate {level=4 source=candes2009}
设$M$的秩为$r$，紧凑奇异值分解为$U \Sigma V^{\mathsf T}$。设$T$是形如$U A^{\mathsf T} + B V^{\mathsf T}$的矩阵集合，并设$P_{T^\perp}(H) = (I - U U^{\mathsf T}) H (I - V V^{\mathsf T})$和$P_T = I - P_{T^\perp}$。假设 (a) 满足$P_\Omega(H) = 0$的$H \in T$只有$H = 0$，且 (b) 存在某个满足$P_\Omega(\Lambda) = \Lambda$的$\Lambda$，它满足$P_T(\Lambda) = U V^{\mathsf T}$和$\lVert P_{T^\perp}(\Lambda) \rVert_2 < 1$。证明$M$是@eq:mcp-nuclear-min的唯一解。
:::

::: exercise exr:mcp-tangent-bound {level=4 source=recht2011}
设$M \in \mathbb{R}^{n_1 \times n_2}$和$T$如@exr:mcp-certificate中所述，其列空间$\mathcal{U}$和行空间$\mathcal{V}$的相干性至多为$\mu_0$。证明在$\alpha = \lVert P_{\mathcal U} e_a \rVert^2$和$\beta = \lVert P_{\mathcal V} e_b \rVert^2$之下有$\lVert P_T(e_a e_b^{\mathsf T}) \rVert_F^2 = \alpha + \beta - \alpha \beta$，并由此得出它至多为$\mu_0 r (n_1 + n_2) / (n_1 n_2)$。对于概率为$q$的伯努利模型中的$\Omega$，证明$\mathbb{E} \, P_T P_\Omega P_T = q P_T$。说明第一个界对证明$q^{-1} P_T P_\Omega P_T$接近$P_T$为何很重要。
:::

::: exercise exr:mcp-fractions {level=2 compute=true}
用种子 12 的掩码@sec:mcp-opening，把各条目补全到 30%、50% 和 70%。沿路径@alg:mcp-soft-impute使用软插值法，并从种子 1 开始，用$k = 16$和$\lambda = \lambda_3$运行 ALS。输出两种方法以及列均值在隐藏条目上的相对误差@eq:mcp-test-error。
:::

::: exercise exr:mcp-phase {level=2 compute=true}
使用包`complete`重复@fig:mcp-phase，取秩为1到6、分数为0.1到0.9，并使用种子@sec:mcp-problem。若整个矩阵的相对误差低于$10^{-3}$，则该次试验算作恢复。然后用$60 \times 60$个矩阵重复，并比较边界。
:::

::: exercise exr:mcp-rpca-border {level=2 compute=true}
对@fig:mcp-rpca中的矩阵运行`RPCA`，秩取1到5，错误条目概率取0.05到0.3。记录轮数、$L$的相对误差，以及$S$是否得到$S_0$的支持。
:::

::: exercise exr:mcp-lean-rank {level=2 lean=true}
在 Lean 中使用 Mathlib，证明对实矩阵$X$有$\operatorname{rank}(X^{\mathsf T} X) = \operatorname{rank} X$。这就是$A^{\mathsf T} A$在@alg:mcp-svt中的特征值能数出非零奇异值的原因。Mathlib 中该事实的名字是`Matrix.rank_transpose_mul_self`。

```lean
import Mathlib

open Matrix

theorem mcp_rank_gram {m n : Type*} [Fintype m] [Fintype n] (X : Matrix m n ℝ) :
    (Xᵀ * X).rank = X.rank := by
  sorry
```
:::

::: lean exr:mcp-lean-rank
:::
