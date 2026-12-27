---
title: 答案与解法
---

## 自我检测

::: answer chk:qvs-opening
1. 这四个增量相互独立，都服从$N(0, \frac14)$分布，因此$\mathbb{E}[Q] = 1$且$\operatorname{Var}(Q) = 4 \cdot 2 \cdot \frac1{16} = \frac12$。
2. $Q(f, \pi_n) = \sum_{k=1}^n \big(\frac{2k - 1}{n^2}\big)^2 = \frac{4n^2 - 1}{3n^3}$，它趋于$0$。
:::

::: answer chk:qvs-finite-variation
1. $\max_{s \le t} B_s$和$\int_0^t B_s^2 \, ds$连续、适应且递增，因此具有有限变差。$t^2 + B_t$不具有有限变差，因为否则$B_t = (t^2 + B_t) - t^2$就会有有限变差。
2. $\mathbb{E}[V_1] = \int_0^1 \mathbb{E} \lvert B_s \rvert \, ds = \int_0^1 \sqrt{2s/\pi} \, ds = \frac23 \sqrt{2/\pi} = 0.5319$.
:::

::: answer chk:qvs-local-martingales
1. 由@prop:qvs-supermartingale，$M$是鞅，因此$\mathbb{E}[M_7] = \mathbb{E}[M_0] = 0$。
2. $2\Phi(2) - 1 = 0.9545$.
:::

::: answer chk:qvs-bracket
1. $\langle 2B + 3 \rangle_t = 4t$，由@exr:qvs-scaling得出。
2. $(B^2 - t)^\tau = (B^\tau)^2 - \tau \wedge t$是鞅，依据@lem:qvs-stopped，所以$\langle B^\tau \rangle_t = \tau \wedge t$。
:::

::: answer chk:qvs-covariation
1. $\langle B, 3B + 2 \rangle_t = 3t$.
2. 由@thm:qvs-kunita-watanabe（取$H = K = 1$），至多为$\sqrt{4 \cdot 9} = 6$。取$N = \frac32 M$可以达到这个值$6$。
:::

::: answer chk:qvs-h2
1. 是的。它是从$0$开始的连续鞅，满足$\mathbb{E}[B_{t \wedge 1}^2] \le 1$，其范数为$(\mathbb{E}[B_1^2])^{1/2} = 1$。
2. 与@ex:qvs-exit-h2一样，$\mathbb{E}[\tau_a] = \mathbb{E}[B_{\tau_a}^2] = a^2$，并且$\lVert B^{\tau_a} \rVert_{\mathbb{H}^2} = a$。
:::

::: answer chk:qvs-semimartingales
1. $X_0 = 2$，$M = 3B$，$A_t = -t^2$，和$\langle X \rangle_t = 9t$。
2. $\langle M \rangle = \langle X \rangle = 0$，所以由@cor:qvs-bracket-zero得$M = 0$，且$X$是有限变差过程。
:::

::: answer chk:qvs-poisson
1. $\operatorname{Var}(M_1) = \operatorname{Var}(N_1) = 2$，且$\mathbb{E}[N_1^2] = 2 + 2^2 = 6$。
2. 极限是 $N_1 = 4$。
:::

## 习题解答

::: solution exr:qvs-smooth-sums
由中值定理，在第$k$段上有$f(t_k) - f(t_{k-1}) = f'(\xi_k) h_k$，其中取点为$\xi_k$，且$h_k = t_k - t_{k-1}$。因此$Q(f, \pi) = \sum_k f'(\xi_k)^2 h_k^2 \le \lvert \pi \rvert \max (f')^2 \sum_k h_k = t \lvert \pi \rvert \max (f')^2$。当$h_k = t/n$时，有$n \, Q(f, \pi_n) = t \sum_k f'(\xi_k)^2 \, \frac{t}{n}$，而这个和是连续函数$(f')^2$的黎曼和，它趋于$\int_0^t f'(s)^2 \, ds$。
:::

::: solution exr:qvs-scaling
$(cM)^2 - c^2 \langle M \rangle = c^2 (M^2 - \langle M \rangle)$是连续局部鞅，而$c^2 \langle M \rangle$连续、递增、适应，且在$0$处满足$0$，因此由@thm:qvs-bracket中的唯一性得$\langle cM \rangle = c^2 \langle M \rangle$。另外，$(M + c)^2 - \langle M \rangle = (M^2 - \langle M \rangle) + 2cM + c^2$，且$2cM$是连续局部鞅，其局部化序列取自$M$。因此$\langle M + c \rangle = \langle M \rangle$。
:::

::: solution exr:qvs-bounded-martingale
让$(T_n)$局部化$M$，并设$s < t$。由于$\lvert M_0 \rvert \le Y$，$M_0$可积，且$M^{T_n}$是鞅：$\mathbb{E}[M_{T_n \wedge t} \mid \mathcal{F}_s] = M_{T_n \wedge s}$。当$n \to \infty$时，有$M_{T_n \wedge t} \to M_t$和$M_{T_n \wedge s} \to M_s$，并且$\lvert M_{T_n \wedge t} \rvert \le Y$。由条件控制收敛定理（@prop:cexp-convergence），得$\mathbb{E}[M_t \mid \mathcal{F}_s] = M_s$；又因$\lvert M_t \rvert \le Y$，$M_t$可积。
:::

::: solution exr:qvs-independent
设$X = (B^1 + B^2)/\sqrt2$。它是连续的、适应的，且满足$X_0 = 0$；另外，$X_t - X_s$与$\mathcal{F}_s$独立，其分布为$N(0, \frac{t - s}{2} + \frac{t - s}{2}) = N(0, t - s)$。因此$X$是关于该滤子的布朗运动，而$\mathbb{E}[X_t^2 - X_s^2 \mid \mathcal{F}_s] = \mathbb{E}[(X_t - X_s)^2] = t - s$使$X^2 - t$成为鞅。从而$\langle X \rangle_t = t$，对$(B^1 - B^2)/\sqrt2$也同样成立。由@exr:qvs-scaling、$\langle B^1 + B^2 \rangle_t = \langle B^1 - B^2 \rangle_t = 2t$，再由@eq:qvs-polarization得到$\langle B^1, B^2 \rangle = \frac14 (2t - 2t) = 0$。
:::

::: solution exr:qvs-bounded-below
让$(T_n)$局部化$M$。由于$M_0$可积，$M^{T_n}$是鞅，因此$\mathbb{E}[M_{T_n \wedge t}] = \mathbb{E}[M_0]$。变量$M_{T_n \wedge t} + c \ge 0$趋于$M_t + c$，所以由 Fatou 引理得$\mathbb{E}[M_t + c] \le \mathbb{E}[M_0] + c$，且$M_t$可积。当$s < t$时，条件 Fatou 引理（@prop:cexp-convergence）给出
$$ \mathbb{E}[M_t + c \mid \mathcal{F}_s] \le \liminf_n \mathbb{E}[M_{T_n \wedge t} + c \mid \mathcal{F}_s] = \liminf_n M_{T_n \wedge s} + c = M_s + c . $$
对于$M = 1/\lvert B \rvert \ge 0$，上鞅满足$\mathbb{E}[M_t] \le \mathbb{E}[M_0] = 1$。
:::

::: solution exr:qvs-stopped-bracket
过程$(M^\tau)^2 - \langle M \rangle^\tau = (M^2 - \langle M \rangle)^\tau$是停止后的连续局部鞅，因此是连续局部鞅。过程$\langle M \rangle^\tau$连续、递增，且在$0$处满足$0$；它也是适应的，因为如@lem:qvs-stopped的证明中那样，$\langle M \rangle_{\tau \wedge t}$是$\mathcal{F}_t$-可测的。由@thm:qvs-bracket中的唯一性，得$\langle M^\tau \rangle = \langle M \rangle^\tau$。
:::

::: solution exr:qvs-polarization
过程$(aM + bM') N - (a \langle M, N \rangle + b \langle M', N \rangle) = a (MN - \langle M, N \rangle) + b (M'N - \langle M', N \rangle)$是连续局部鞅，而$a \langle M, N \rangle + b \langle M', N \rangle$连续、适应、具有有限变差，且在$0$处满足$0$。由第 1 部分中的唯一性，它就是$\langle aM + bM', N \rangle$。利用对称性，协变差对每个变量都是线性的，因此$\langle M + N \rangle = \langle M + N, M + N \rangle = \langle M \rangle + 2 \langle M, N \rangle + \langle N \rangle$。
:::

::: solution exr:qvs-correlated
$W$连续，且$W_0 = 0$；另外$W_t - W_s = \rho (B^1_t - B^1_s) + \sqrt{1 - \rho^2} \, (B^2_t - B^2_s)$与$\mathcal{F}_s$独立，服从均值为$0$、方差为$\rho^2 (t - s) + (1 - \rho^2)(t - s) = t - s$的正态分布。因此$W$是关于该滤子的布朗运动。由@exr:qvs-polarization和@exr:qvs-independent，得$\langle W, B^1 \rangle_t = \rho t$和$\langle W - \rho B^1 \rangle_t = (1 - \rho^2) \langle B^2 \rangle_t = (1 - \rho^2) t$。由于$\mathbb{E}[W_t B^1_t] = \rho t$，且两个方差都等于$t$，所以相关系数为$\rho$。
:::

::: solution exr:qvs-stopped-h2
1. $M^\tau$是从$0$开始的连续局部鞅，由@exr:qvs-stopped-bracket得$\langle M^\tau \rangle_\infty = \lim_t \langle M \rangle_{\tau \wedge t} = \langle M \rangle_\tau$。对$M^\tau$应用@prop:qvs-h2-bracket。
2. 由@prop:ctm-recurrence的第 2 部分，路径几乎必然进入$(1, \infty)$，因此由连续性，它到达$1$，并且$\tau < \infty$。从而$B^\tau_t \to B_\tau = 1$。如果$B^\tau$属于$\mathbb{H}^2$，那么$0 = B^\tau_0 = \mathbb{E}[B^\tau_\infty \mid \mathcal{F}_0] = 1$。所以$B^\tau \notin \mathbb{H}^2$，再由第 1 部分得$\mathbb{E}[\tau] = \mathbb{E}[\langle B \rangle_\tau] = \infty$。
:::

::: solution exr:qvs-poisson-rate-three
1. $\langle M \rangle_1 = 3$，且$[M]_1 = N_1$服从均值为$3$的泊松分布。均值为$3$时，方差为$3$。在$100000$条路径上，Go 程序给出的均值为$3.0011$，方差为$2.9948$。
2. 由$h = 1/n$，证明@prop:qvs-poisson-brackets中的公式得到$Q(M, \pi_n) = 6 - 2 \cdot 3 \cdot 6 h + 9 n h^2 = 6 - 27/n$，即$3.3$，$5.73$和$5.973$对于$n = 10$，$100$和$1000$成立。
:::

::: solution exr:qvs-progressive
固定$t$，并令$X^n_0 = X_0$和$X^n_s = X_{kt/n}$（对于$(k - 1)t/n < s \le kt/n$）。对于一个博雷尔集$A$，
$$ \{(s, \omega) \in [0, t] \times \Omega : X^n_s(\omega) \in A\} = \big(\{0\} \times \{X_0 \in A\}\big) \cup \bigcup_{k=1}^n \big( ((k - 1)t/n, kt/n] \times \{X_{kt/n} \in A\} \big) , $$
这在$\mathcal{B}([0, t]) \otimes \mathcal{F}_t$中成立，因为$X_{kt/n}$是$\mathcal{F}_t$-可测的。由连续性可知$X^n_s(\omega) \to X_s(\omega)$对每一个$(s, \omega)$成立，且可测函数列的逐点极限仍是可测的。
:::

::: solution exr:qvs-square-plus-t
1. 由$X = (B^2 - t) + 2t$，可知$M = B^2 - t$和$A_t = 2t$。如果$X$是局部鞅，那么$A = X - M$将是一个有限变差的连续局部鞅。由@thm:qvs-fv-constant可知它是常数。但事实并非如此，所以$X$不是局部鞅。
2. 写出$B_t = B_s + Z$，其中$Z \sim N(0, t - s)$与$\mathcal{F}_s$独立。于是$\mathbb{E}[B_t^3 \mid \mathcal{F}_s] = B_s^3 + 3(t - s) B_s$，因此$\mathbb{E}[B_t^3 - 3t B_t \mid \mathcal{F}_s] = B_s^3 - 3s B_s$。另外还有$\mathbb{E}\big[t B_t - \int_0^t B_u \, du \bigm| \mathcal{F}_s\big] = t B_s - \int_0^s B_u \, du - (t - s) B_s = s B_s - \int_0^s B_u \, du$。现在
$$ (B_t^2 - t) B_t - 2 \int_0^t B_s \, ds = (B_t^3 - 3t B_t) + 2 \Big( t B_t - \int_0^t B_s \, ds \Big) $$
是一个鞅，且$2 \int_0^t B_s \, ds$是有限变差的，所以$\langle X, B \rangle = \langle B^2 - t, B \rangle = 2 \int_0^t B_s \, ds$由@prop:qvs-covariation-properties的第一部分得出。
:::

::: solution exr:qvs-converges
1. 由@prop:qvs-supermartingale，$M$是一个上鞅，因此$-M$是一个下鞅，且满足$(-M_t)^+ \le c$。由@prop:ctm-convergence，$-M_t$几乎必然收敛到一个可积的极限。
2. 由@prop:ctm-recurrence的第2部分可知，路径几乎必然进入$(-\infty, -1)$，因此由连续性可知它到达$-1$，并满足$\tau < \infty$。$B^\tau$由@lem:qvs-stopped和$B^\tau \ge -1$是鞅，故有$M \ge 0$、$M_0 = 1$和$M_t \to 1 + B_\tau = 0$。由于对所有$t$和$\mathbb{E}[M_\infty] = 0$均有$\mathbb{E}[M_t] = 1$，因此$M_t$在$L^1$中不收敛。
:::

::: solution exr:qvs-kw-holder
由于$H$和$K$是可测的，这三个积分都是随机变量。这就是@prop:qvs-continuous-progressive第二部分证明中的单调类论证：将其中的$\mathcal{F}_t$换成$\mathcal{F}$，并将$A^+$换成$\langle M, N \rangle$、$\langle M \rangle$或$\langle N \rangle$的变差过程。在@eq:qvs-kunita-watanabe中对$t = \infty$取期望，并对右边两个随机变量的乘积应用霍尔德不等式（@thm:lsp-holder）。对于$M, N \in \mathbb{H}^2$，当$H = K = 1$和$p = q = 2$时，由@prop:qvs-h2-bracket可知右边为$(\mathbb{E}[\langle M \rangle_\infty])^{1/2} (\mathbb{E}[\langle N \rangle_\infty])^{1/2} = \lVert M \rVert_{\mathbb{H}^2} \lVert N \rVert_{\mathbb{H}^2}$。
:::

::: solution exr:qvs-stopping-contraction
1. 由@thm:ctm-optional-stopping及塔式法则，得$M_{\tau \wedge t} = \mathbb{E}[M_t \mid \mathcal{F}_{\tau \wedge t}] = \mathbb{E}[M_\infty \mid \mathcal{F}_{\tau \wedge t}]$。由连续性及$M_t \to M_\infty$，得$M_{\tau \wedge t} \to M_\tau$几乎必然成立，且$\lvert M_{\tau \wedge t} \rvert \le \sup_s \lvert M_s \rvert$，这由@eq:qvs-doob-infinity可知属于$L^2$。控制收敛定理给出$L^2$中的收敛性。
2. $M^\tau$是连续鞅（@lem:qvs-stopped），从$0$出发，在$L^2$中由$\sup_s \lvert M_s \rvert$所界，终值为$M_\tau$。因此$M^\tau$和$M - M^\tau$属于$\mathbb{H}^2$，终值分别为$M_\tau$和$M_\infty - M_\tau$。由第 1 部分，$M_{\tau \wedge t}$是$\mathcal{F}_{\tau \wedge t}$-可测的，且满足$\mathbb{E}[M_{\tau \wedge t} (M_\infty - M_{\tau \wedge t})] = 0$。在$L^2$中令$t \to \infty$，得$\mathbb{E}[M_\tau (M_\infty - M_\tau)] = 0$。这就是正交性；由勾股定理可得该恒等式以及$\lVert M^\tau \rVert_{\mathbb{H}^2} \le \lVert M \rVert_{\mathbb{H}^2}$。
:::

::: solution exr:qvs-morters2010
固定$K$和$\delta > 0$。对每个固定的$s$，由@cor:bpth-local-lil几乎必然有$\limsup_{h \downarrow 0} (B_{s+h} - B_s)^2 / h = \infty$，因为$2 \log \log (1/h) \to \infty$。使这一点成立的点对$(s, \omega)$的集合是可测的，因此由富比尼定理，几乎必然地，对几乎每个$s \in (0, 1)$都成立。固定这样一条路径，令$E$为满足条件的时间组成的集合，其测度为$1$。对$s \in E$，选取$h_s < \delta$，使$s + h_s < 1$且$(B_{s + h_s} - B_s)^2 \ge K h_s$。开区间$(s - h_s, s + h_s)$覆盖$E$，因此其中有限多个区间覆盖了一个测度至少为$\frac12$的集合。由@thm:ldiff-vitali-lemma，其中一些（中心为$s_1, \ldots, s_j$）互不相交，且满足$\sum_l 2 h_{s_l} \ge \frac16$。区间$[s_l, s_l + h_{s_l}]$互不相交。取它们的端点，即$0$、$1$以及位于这些区间之外的点$k\delta$，构成一个分划。其网格大小至多为$2\delta$，且$Q(B, \pi) \ge \sum_l (B_{s_l + h_{s_l}} - B_{s_l})^2 \ge K \sum_l h_{s_l} \ge K/12$。取$K = n$和$\delta = 1/n$，由此得$\pi_n$。
:::

::: solution exr:qvs-compute-sums
包中的测试 `TestSquareStats`，使用种子 $5000$ 到 $5999$，给出

| $n$ | $Q(B, \pi_n)$的平均值 | 标准差 | $\sqrt{2/n}$ |
| --- | --- | --- | --- |
| $10$ | $1.0225$ | $0.4440$ | $0.4472$ |
| $100$ | $0.9984$ | $0.1361$ | $0.1414$ |
| $1000$ | $1.0006$ | $0.0466$ | $0.0447$ |

均值与$1$的偏差在两个标准误差$\sqrt{2/n}/\sqrt{1000}$以内，标准差与$\sqrt{2/n}$的偏差在$5$% 以内。
:::

::: solution exr:qvs-lipschitz-lean
每一项至多为$L^2 (x_{k+1} - x_k)^2 \le L^2 \delta (x_{k+1} - x_k)$，各步求和可相消，由`Finset.sum_range_sub`得$x_n - x_0 = t$。

```lean
import Mathlib

open Finset

theorem sum_sq_le (f : ℝ → ℝ) (L t δ : ℝ) (n : ℕ) (x : ℕ → ℝ)
    (hf : ∀ y ∈ Set.Icc 0 t, ∀ z ∈ Set.Icc 0 t, |f y - f z| ≤ L * |y - z|)
    (hx : Monotone x) (h0 : x 0 = 0) (hn : x n = t)
    (hδ : ∀ k < n, x (k + 1) - x k ≤ δ) :
    ∑ k ∈ range n, (f (x (k + 1)) - f (x k)) ^ 2 ≤ L ^ 2 * t * δ := by
  have hmem : ∀ k ≤ n, x k ∈ Set.Icc 0 t := fun k hk =>
    ⟨by rw [← h0]; exact hx (Nat.zero_le k), by rw [← hn]; exact hx hk⟩
  have hterm : ∀ k ∈ range n,
      (f (x (k + 1)) - f (x k)) ^ 2 ≤ L ^ 2 * δ * (x (k + 1) - x k) := by
    intro k hk
    have hk' := mem_range.mp hk
    have hd : 0 ≤ x (k + 1) - x k := sub_nonneg.mpr (hx (Nat.le_succ k))
    have h1 := hf _ (hmem _ hk') _ (hmem _ hk'.le)
    rw [abs_of_nonneg hd] at h1
    calc (f (x (k + 1)) - f (x k)) ^ 2 = |f (x (k + 1)) - f (x k)| ^ 2 := (sq_abs _).symm
      _ ≤ (L * (x (k + 1) - x k)) ^ 2 := pow_le_pow_left₀ (abs_nonneg _) h1 2
      _ = L ^ 2 * (x (k + 1) - x k) * (x (k + 1) - x k) := by ring
      _ ≤ L ^ 2 * δ * (x (k + 1) - x k) :=
          mul_le_mul_of_nonneg_right (mul_le_mul_of_nonneg_left (hδ k hk') (sq_nonneg L)) hd
  calc ∑ k ∈ range n, (f (x (k + 1)) - f (x k)) ^ 2
      ≤ ∑ k ∈ range n, L ^ 2 * δ * (x (k + 1) - x k) := sum_le_sum hterm
    _ = L ^ 2 * δ * (x n - x 0) := by rw [← mul_sum, sum_range_sub]
    _ = L ^ 2 * t * δ := by rw [hn, h0]; ring
```

该代码使用 Lean 4.36.0 和 Mathlib 进行了检查。
:::
