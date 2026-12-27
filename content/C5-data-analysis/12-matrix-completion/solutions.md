---
title: 答案与解法
---

## 自测

::: answer chk:mcp-opening
1. 隐藏了$115008 - 57646 = 57362$个条目。这样的像素其观测条目全为0，因此其列均值为0，隐藏条目也就得到了正确的值0。
2. $5 (1797 + 64 - 5) = 9280$.
3. 用户自己选择要评分的电影，而且会选择他们预计会喜欢的电影。因此，一个条目被观测到的概率取决于它的值。
:::

::: answer chk:mcp-nuclear
1. $\operatorname{diag}(3, -4)$的奇异值是4和3，所以核范数是7。全1矩阵是$2 u u^{\mathsf T}$，其中$u = (1, 1) / \sqrt2$，所以它的奇异值是2和0，核范数是2。
2. 这里$U_r = V_r = e_1$，并且$W$必须在$(2, 2)$处以外为零。所以只要$0 < |t| \le 1$，$e_1 e_1^{\mathsf T} + t \, e_2 e_2^{\mathsf T}$就行，例如取单位矩阵。
3. $Z = x x^{\mathsf T}$，其中$x = (1, 2)$，所以$\lVert Z \rVert_* = \lVert x \rVert^2 = 5$。因子$U = V = x$给出$\frac12 (5 + 5) = 5$。
:::

::: answer chk:mcp-svt
1. $\mathcal{D}_1(A) = \operatorname{diag}(2, 0)$ 和 $H_1(A) = \operatorname{diag}(3, 0)$。
2. 对于$\lambda \ge \sigma_1 = \lVert A \rVert_2$。
3. 证明把$(A - Z) / \lambda$写成$U_0 V_0^{\mathsf T} + W$，其中$W$正交于$Z$的两个子空间。第二个条件立即说明这样的矩阵是次梯度。对于第一个条件，我们仍需证明$\lVert U_0 V_0^{\mathsf T} + W \rVert_2 \le 1$。
:::

::: answer chk:mcp-problem
1. 投影是 $\frac12 (e_1 + e_2)(e_1 + e_2)^{\mathsf T}$，所以 $\lVert P_{\mathcal U} e_1 \rVert^2 = \lVert P_{\mathcal U} e_2 \rVert^2 = \frac12$和其他两个为 0。相干性是 $\frac41 \cdot \frac12 = 2$。
2. 由并集界，它至多为$100 \cdot 0.95^{100} \approx 0.59$。
3. 矩阵$x e_1^{\mathsf T}$取$x = (1, \dots, 1)$时，其列空间的相干性为1，但其行空间是由$e_1$张成的，相干性最大。它的所有非零元都在第1列。如果没有样本落在第1列，它就看起来像0，如@prop:mcp-unrecoverable的第1部分所示。转置会交换这两个空间，所以两者都需要满足该条件。
:::

::: answer chk:mcp-soft-impute
1. 从$Z = 0$出发的一步得到$\mathcal{D}_\lambda(P_\Omega(Y))$。$P_\Omega(Y)$的所有奇异值都不超过$\lambda$，所以这一步给出0。
2. 非负项级数$\lVert Z_{k+1} - Z_k \rVert_F^2$收敛，因此其各项趋于0。
3. 当$\lambda \to 0$时，罚项消失，解会精确拟合样本。隐藏条目仅由低秩性决定。这些数字不是低秩的，所以最小核范数拟合不能再现它们。
:::

::: answer chk:mcp-als
1. $V_i$没有行，所以 $u_i = (\lambda I)^{-1} 0 = 0$。
2. 由$Z = U V^{\mathsf T}$可知，@eq:mcp-variational得$\lVert U V^{\mathsf T} \rVert_* \le \frac12 (\lVert U \rVert_F^2 + \lVert V \rVert_F^2)$。乘以$\lambda$并加上$\frac12 \lVert P_\Omega(Y - U V^{\mathsf T}) \rVert_F^2$。
3. $(1797 + 64) \cdot 16 = 29776$，约占全部条目的四分之一。
:::

::: answer chk:mcp-beyond
1. 两组解都满足$L_0 + S_0 = e_1 e_1^{\mathsf T}$，并且都包含一个低秩部分和一个稀疏部分。矩阵$M$相同，所以没有方法能区分它们。
2. 它将$S$的值设为0。
3. $0.1 \cdot 900 = 90$预期出现，实际出现了86次。
:::

## 练习题

::: solution exr:mcp-two-by-two
$\sigma_1^2 + \sigma_2^2 = \operatorname{tr}(A^{\mathsf T} A) = \lVert A \rVert_F^2$且$\sigma_1^2 \sigma_2^2 = \det(A^{\mathsf T} A) = (\det A)^2$，所以$\sigma_1 \sigma_2 = |\det A|$。因此$(\sigma_1 + \sigma_2)^2 = \lVert A \rVert_F^2 + 2 |\det A|$。对给定的矩阵有$\lVert A \rVert_F^2 = 30$和$\det A = -2$，所以$\lVert A \rVert_* = \sqrt{34} \approx 5.831$。
:::

::: solution exr:mcp-threshold
$\mathcal{D}_1(A) = \operatorname{diag}(4, 1, 0)$，秩为2，核范数为5。$H_1(A) = \operatorname{diag}(5, 2, 0)$，秩为2，核范数为7。@eq:mcp-prox的值在$\mathcal{D}_1(A)$处为$\frac12 (1 + 1 + 0.25) + 5 = 6.125$，在$H_1(A)$处为$\frac12 \cdot 0.25 + 7 = 7.125$。
:::

::: solution exr:mcp-degrees
设$A$的列向量是$X$的列空间的一组基。$X$的每一列都是系数向量的$A$倍，因此$X = A B^{\mathsf T}$，且$r = \operatorname{rank} X \le \operatorname{rank} B \le r$。若$A B^{\mathsf T} = A' B'^{\mathsf T}$，则$A$和$A'$都张成$X$的列空间，所以$A' = A R$，其中$R$可逆。于是$A (B^{\mathsf T} - R B'^{\mathsf T}) = 0$，且$A$的列向量线性无关，所以$B' = B R^{-\mathsf T}$。反之亦然。这些数对共有$(n + p) r$个数，而$R$有$r^2$，还剩$r (n + p - r)$。当$n = p = 200$且$r = 5$时，这等于$5 \cdot 395 = 1975$。
:::

::: solution exr:mcp-unrecoverable
1. 当$P_\Omega(M) = M$时$(1, 1) \in \Omega$，否则$P_\Omega(M) = 0$。第二种情况的概率为$1 - q$。对于$M$和$0$，规则$R$看到的样本相同，因此它对两者返回相同的矩阵$R(0)$，该矩阵不可能同时等于$M$和$0$。
2. $M' = (I + e_i e_i^{\mathsf T}) M$，且$I + e_i e_i^{\mathsf T}$是对角阵且可逆，所以$\operatorname{rank} M' = \operatorname{rank} M$。$M' - M = e_i e_i^{\mathsf T} M$是$M$的第$i$行，且不为零，所以$M' \ne M$。这个差值存在于第$i$行，其中$\Omega$没有位置，所以$P_\Omega(M' - M) = 0$。第$i$行在所有$n$个位置均未命中$\Omega$时为空，其概率为$(1 - q)^n$，由独立性得出。
:::

::: solution exr:mcp-als-ridge
固定$V$。
$$ F(U, V) = \sum_{i=1}^m \Big( \tfrac12 \lVert y_i - V_i u_i \rVert^2 + \tfrac{\lambda}{2} \lVert u_i \rVert^2 \Big) + \tfrac{\lambda}{2} \lVert V \rVert_F^2 , $$
各行$u_i$以独立项形式出现。第$i$项是关于$u_i$的二次式，其海森矩阵为$V_i^{\mathsf T} V_i + \lambda I$，且正定。因此它有唯一的极小值点，此时梯度$-V_i^{\mathsf T} (y_i - V_i u_i) + \lambda u_i$为0。这就是公式。它是@prop:ols-ridge-svd的岭回归。对于$V$，在$U$固定时，用$\lVert P_\Omega(Y - U V^{\mathsf T}) \rVert_F = \lVert P_{\Omega'}(Y^{\mathsf T} - V U^{\mathsf T}) \rVert_F$，其中$\Omega'$存放的是$(j, i)$在$(i, j) \in \Omega$处的位置。
:::

::: solution exr:mcp-trace-subgradient
$U V^{\mathsf T}$的所有非零奇异值均为1，因此对每个$B$，迹不等式给出$\langle U V^{\mathsf T}, B \rangle \le \sum_i \sigma_i(B) = \lVert B \rVert_*$。同时还有$\langle U V^{\mathsf T}, X \rangle = \operatorname{tr}(V U^{\mathsf T} U \Sigma V^{\mathsf T}) = \operatorname{tr} \Sigma = \lVert X \rVert_*$。所以对所有$B$，$\lVert X \rVert_* + \langle U V^{\mathsf T}, B - X \rangle = \langle U V^{\mathsf T}, B \rangle \le \lVert B \rVert_*$都成立。
:::

::: solution exr:mcp-psd-trace
设$A = Q \Lambda Q^{\mathsf T}$，其中$Q$为正交矩阵；设$D$为对角阵，当$\lambda_i \ge 0$时$D_{ii} = 1$为1，否则为$-1$。则$A = Q |\Lambda| (Q D)^{\mathsf T}$是奇异值分解，因此奇异值为$|\lambda_i|$，且$\lVert A \rVert_* = \sum_i |\lambda_i|$。当$A$半正定时，该值就是$\sum_i \lambda_i = \operatorname{tr} A$。对每个方阵$A$，$\pm I$的谱范数为1，所以由@eq:mcp-dual得$\pm \operatorname{tr} A = \langle \pm I, A \rangle \le \lVert A \rVert_*$。对于对称矩阵$A$，$|\sum_i \lambda_i| = \sum_i |\lambda_i|$当且仅当所有$\lambda_i$同号，即$A$或$-A$半正定。
:::

::: solution exr:mcp-norm-chain
设$s = (\sigma_1, \dots, \sigma_r)$，各分量均为正。则$\lVert A \rVert_2 = \max_i \sigma_i$，$\lVert A \rVert_F = \lVert s \rVert$和$\lVert A \rVert_* = \sum_i \sigma_i$。又$\max_i \sigma_i \le \lVert s \rVert$，且$\lVert s \rVert^2 \le (\sum_i \sigma_i)^2$，因为交叉项为正。对由$r$个1组成的向量应用 Cauchy-Schwarz 不等式，得$\sum_i \sigma_i \le \sqrt r \lVert s \rVert$，以及$\lVert s \rVert^2 \le r \max_i \sigma_i^2$。第三式取等当且仅当所有$\sigma_i$相等，即$A = c \, U_r V_r^{\mathsf T}$，其中$c > 0$。
:::

::: solution exr:mcp-diagonal-subdifferential
（a）若$\lVert g \rVert_D \le 1$且$\langle g, x \rangle = \lVert x \rVert$，则$\lVert x \rVert + \langle g, b - x \rangle = \langle g, b \rangle \le \lVert g \rVert_D \lVert b \rVert \le \lVert b \rVert$。反之，由$b = 0$和$b = 2x$得$\langle g, x \rangle = \lVert x \rVert$。于是对所有$b$有$\langle g, b \rangle \le \lVert b \rVert$，用$-b$时也有$|\langle g, b \rangle| \le \lVert b \rVert$，所以$\lVert g \rVert_D \le 1$。1-范数的对偶是$\infty$-范数，所以$g$满足$|g_i| \le 1$和$\sum_i g_i x_i = \sum_i |x_i|$。这恰好当：对$x_i \ne 0$有$g_i$等于$x_i$的符号，且对$x_i = 0$有$g_i \in [-1, 1]$时成立。

（b）核范数的对偶范数是谱范数。事实上，由@eq:mcp-dual得$\langle G, B \rangle \le \lVert G \rVert_2 \lVert B \rVert_*$，而$B = x y^{\mathsf T}$与$G$的单位首奇异向量$x, y$给出等号。因此由（a），当$\lVert G \rVert_2 \le 1$且$\sum_{i \le r} \sigma_i G_{ii} = \sum_{i \le r} \sigma_i$时，$G$是次梯度。每个$|G_{ii}| \le \lVert G \rVert_2 \le 1$，每个$\sigma_i > 0$，所以对$i \le r$，$G_{ii} = 1$成立。矩阵$G$的第$i$行范数至多为$\lVert G \rVert_2 \le 1$，且有一个元素为1，因此其余元素为0。第$i$列同理。所以$G$有块$I_r$和$W$，由$\lVert G \rVert_2 = \max(1, \lVert W \rVert_2)$得$\lVert W \rVert_2 \le 1$。反之，这样的$G$同时满足两个条件。

（c）$\lVert \tilde U^{\mathsf T} B \tilde V \rVert_* = \lVert B \rVert_*$和$\langle G, \tilde U B' \tilde V^{\mathsf T} \rangle = \langle \tilde U^{\mathsf T} G \tilde V, B' \rangle$。将$B = \tilde U B' \tilde V^{\mathsf T}$代入次梯度的定义。则$G \in \partial \lVert A \rVert_*$当且仅当$\tilde U^{\mathsf T} G \tilde V \in \partial \lVert \Sigma \rVert_*$。由（b），$G = U_r V_r^{\mathsf T} + \tilde U_2 W \tilde V_2^{\mathsf T}$，其中$\tilde U_2$和$\tilde V_2$分别是$\tilde U$和$\tilde V$的其余列。满足$\lVert W \rVert_2 \le 1$的矩阵$\tilde U_2 W \tilde V_2^{\mathsf T}$恰好是满足$U_r^{\mathsf T} W' = 0$、$W' V_r = 0$和$\lVert W' \rVert_2 \le 1$的$W'$。
:::

::: solution exr:mcp-balanced
@thm:mcp-variational的证明中的链式推导给出每个因式分解对应的$\lVert Z \rVert_* \le \lVert U \rVert_F \lVert V \rVert_F$，而因式$U_z \Sigma^{1/2}$和$V_z \Sigma^{1/2}$补上零列后得到$\lVert U \rVert_F \lVert V \rVert_F = \lVert Z \rVert_*$。

设$(U, V)$最小化@eq:mcp-variational，设$E$是一个$k \times k$矩阵。当$t$很小时，$I + t E$可逆，$U (I + t E)$和$V (I + t E)^{-\mathsf T}$都是$Z$的因式。当$(I + t E)^{-\mathsf T} = I - t E^{\mathsf T} + O(t^2)$时，这些因式的代价$g(t)$满足
$$ g'(0) = \langle U, U E \rangle - \langle V, V E^{\mathsf T} \rangle = \operatorname{tr} \big( (U^{\mathsf T} U - V^{\mathsf T} V) E \big) . $$
$t = 0$处的最小值给出对所有$E$有$g'(0) = 0$。矩阵$D = U^{\mathsf T} U - V^{\mathsf T} V$是对称的，取$E = D$就得$\lVert D \rVert_F^2 = 0$。
:::

::: solution exr:mcp-svt-trace
记$a_i = \sigma_i(A)$，$s_i = \sigma_i(Z)$。由迹不等式得$\langle A, Z \rangle \le \sum_i a_i s_i$，所以
$$ \tfrac12 \lVert A - Z \rVert_F^2 + \lambda \lVert Z \rVert_* = \tfrac12 \big( \lVert A \rVert_F^2 - 2 \langle A, Z \rangle + \lVert Z \rVert_F^2 \big) + \lambda \sum_i s_i \ge \sum_i \Big( \tfrac12 (a_i - s_i)^2 + \lambda s_i \Big) . $$
在$s_i \ge 0$上，第$i$项在$s_i = \max(a_i - \lambda, 0) = S_\lambda(a_i)$处最小。这些值随$i$递减，因此是某个矩阵的奇异值，且该上界对每个$Z$成立。$\mathcal{D}_\lambda(A)$具有$A$的奇异值和奇异向量，所以$\langle A, \mathcal{D}_\lambda(A) \rangle = \sum_i a_i S_\lambda(a_i)$，并且达到该上界。目标函数是严格凸函数与凸函数之和，因此其最小值点唯一。
:::

::: solution exr:mcp-soft-impute-rate
@thm:mcp-soft-impute的证明给出$Q_k(Z) \ge Q_k(Z_{k+1}) + \frac12 \lVert Z - Z_{k+1} \rVert_F^2$和$Q_k(Z_{k+1}) \ge f(Z_{k+1})$。还有$Q_k(Z) = f(Z) + \frac12 \lVert P_{\Omega^\perp}(Z_k - Z) \rVert_F^2 \le f(Z) + \frac12 \lVert Z_k - Z \rVert_F^2$。在$Z = Z^*$处，
$$ f(Z_{k+1}) - f^* \le \tfrac12 \lVert Z_k - Z^* \rVert_F^2 - \tfrac12 \lVert Z_{k+1} - Z^* \rVert_F^2 . $$
对$k = 0, \dots, K - 1$求和并望远镜消去，得$\sum_{k=1}^K (f(Z_k) - f^*) \le \frac12 \lVert Z_0 - Z^* \rVert_F^2$。由第1部分，$f(Z_k)$递减，所以该和至少为$K (f(Z_K) - f^*)$。
:::

::: solution exr:mcp-certificate
$P_{T^\perp}$是正交投影，因为$\langle (I - U U^{\mathsf T}) H (I - V V^{\mathsf T}), K \rangle = \langle H, (I - U U^{\mathsf T}) K (I - V V^{\mathsf T}) \rangle$，其零空间是$T$。问题@eq:mcp-nuclear-min的可行点是满足$P_\Omega(H) = 0$的$M + H$。设$P_{T^\perp}(H) = \tilde U S \tilde V^{\mathsf T}$为紧奇异值分解，设$W = \tilde U \tilde V^{\mathsf T}$。$\tilde U$的列与$U$的列正交，$\tilde V$的列与$V$的列正交。所以$U^{\mathsf T} W = 0$，$W V = 0$，$\lVert W \rVert_2 \le 1$，且$\langle W, P_{T^\perp}(H) \rangle = \lVert P_{T^\perp}(H) \rVert_*$。由@thm:mcp-subdifferential，$G = U V^{\mathsf T} + W$是$M$处的次梯度。

$\langle \Lambda, H \rangle = \langle P_\Omega(\Lambda), H \rangle = \langle \Lambda, P_\Omega(H) \rangle = 0$，且$G - \Lambda = W - P_{T^\perp}(\Lambda)$属于$P_{T^\perp}$的值域。所以
$$ \lVert M + H \rVert_* - \lVert M \rVert_* \ge \langle G - \Lambda, H \rangle = \langle W - P_{T^\perp}(\Lambda), P_{T^\perp}(H) \rangle \ge \big( 1 - \lVert P_{T^\perp}(\Lambda) \rVert_2 \big) \lVert P_{T^\perp}(H) \rVert_* , $$
由@eq:mcp-dual。若$H \ne 0$，则由（a）得$P_{T^\perp}(H) \ne 0$，且右边为正。所以$M$是唯一解。
:::

::: solution exr:mcp-tangent-bound
$P_{T^\perp}(e_a e_b^{\mathsf T}) = (I - P_{\mathcal U}) e_a \, e_b^{\mathsf T} (I - P_{\mathcal V})$的平方范数为$(1 - \alpha)(1 - \beta)$。$P_T$是互补的正交投影，所以$\lVert P_T(e_a e_b^{\mathsf T}) \rVert_F^2 = 1 - (1 - \alpha)(1 - \beta) = \alpha + \beta - \alpha \beta$。它至多为$\alpha + \beta$，而相干性给出$\alpha \le \mu_0 r / n_1$和$\beta \le \mu_0 r / n_2$。

$P_\Omega(A) = \sum_{a, b} \delta_{ab} A_{ab} e_a e_b^{\mathsf T}$，其中$\delta_{ab}$相互独立，均值为$q$，所以$\mathbb{E} P_\Omega = q I$且$\mathbb{E} P_T P_\Omega P_T = q P_T^2 = q P_T$。此外，$P_T P_\Omega P_T$是独立项$\delta_{ab} \langle P_T(e_a e_b^{\mathsf T}), \cdot \rangle P_T(e_a e_b^{\mathsf T})$之和。每一项的算子范数为$\delta_{ab} \lVert P_T(e_a e_b^{\mathsf T}) \rVert_F^2$。关于随机算子之和的 Bernstein 不等式，需要估计每一项的界。用第一个界可得：只要$q n_1 n_2$超过$\mu_0 r (n_1 + n_2) \log n_2$的某个常数倍，就以高概率成立$\lVert q^{-1} P_T P_\Omega P_T - P_T \rVert \le \frac12$。这蕴含@exr:mcp-certificate的条件（a）。
:::

::: hint exr:mcp-fractions
将每列按其观测值中心化，如@sec:mcp-soft-impute所示，然后在计算误差前把均值加回去。`complete`包中的函数`Mask`、`Centre`、`Grid`、`Path`、`ALS`和`RelErr`分别执行每一步。软填充应得到 0.458、0.406 和 0.366。
:::

::: hint exr:mcp-phase
图中沿$\lambda_{\max} 0.5^j$对$j = 1, \dots, 20$运行软填充，每个罚项最多进行200步，且$\varepsilon = 10^{-12}$。当分数低于$r (2n - r) / n^2$时，样本数少于@exr:mcp-degrees的自由度，预计没有任何尝试会成功。
:::

::: hint exr:mcp-rpca-border
使用种子为21的`LowRank`，以及种子为22的`SparseNoise`，并使用$\lambda = 1 / \sqrt{30}$。允许最多3000轮，因为该方法在边界附近会变慢。
:::

::: solution exr:mcp-lean-rank
Mathlib 的定理在每个有序域上成立，因此适用于 $\mathbb{R}$。

```lean
import Mathlib

open Matrix

theorem mcp_rank_gram {m n : Type*} [Fintype m] [Fintype n] (X : Matrix m n ℝ) :
    (Xᵀ * X).rank = X.rank :=
  Matrix.rank_transpose_mul_self X
```
:::
