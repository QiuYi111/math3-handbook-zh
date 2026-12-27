---
title: 练习
---

::: exercise exr:ipm-penalty-numbers {level=1}
最小化 $x^2$，在约束条件 $x = 1$下，使用二次惩罚函数 @eq:ipm-penalty。求解 $P_\rho$的最小值点 $x_\rho$，并给出其在 $\rho = 1$和 $\rho = 100$处的取值。证明 $\rho \, h(x_\rho) \to \nu^*$。$\rho$必须多大才能满足 $\lvert x_\rho - 1 \rvert < 10^{-6}$？
:::

::: exercise exr:ipm-central-path-interval {level=1}
对于“在$[0, 1]$上最小化$x$”，验证@sec:ipm-barrier中关于$x^*(t)$的公式。在$t = 2$处，计算$x^*(2)$以及@thm:ipm-central-path-gap的乘子$\lambda^*(2)$，并验证$q(\lambda^*(2)) = x^*(2) - 1$。
:::

::: exercise exr:ipm-triangle-barrier {level=1}
设$T$是由$x \ge 0$、$y \ge 0$、$x + y \le 1$围成的三角形。求$T$的解析中心以及其障碍函数在该处的 Hessian 矩阵。求@sec:ipm-self-concordance在中心处的椭圆的主轴。
:::

::: exercise exr:ipm-penalty-multiplier-limit {level=2}
在约束$x_1^2 + x_2^2 = 2$下最小化$x_1 + x_2$。求出解和$\nu^*$。证明$P_\rho$的每个驻点都具有形式$(u, u)$，其中$4 \rho u (u^2 - 1) = -1$。对于接近$-1$的根$u$，证明$\rho \, h = -1/(2u)$，并证明当$\rho \to \infty$时，它趋于$\nu^*$。
:::

::: exercise exr:ipm-multipliers-error {level=2}
设$f(x) = \frac12 x^{\mathsf T} Q x$，其中$Q$是正定的；并设$h(x) = \langle a, x \rangle - 1$，其中$a \ne 0$。令$\beta = a^{\mathsf T} Q^{-1} a$。证明$\nu^* = -1/\beta$，且乘子法给出$\nu_{k+1} - \nu^* = (\nu_k - \nu^*)/(1 + \rho \beta)$。与@sec:ipm-augmented中的例子比较。
:::

::: exercise exr:ipm-log-self-concordant {level=2}
证明$-\log x$满足@eq:ipm-self-concordant，且等号成立。证明$e^x$在$\mathbb{R}$上不是自协调的，而$x \log x - \log x$在$(0, \infty)$上是自协调的。
:::

::: exercise exr:ipm-logdet-self-concordant {level=2}
设$X$是正定的，$V$是对称的，并设$\mu_1, \dots, \mu_n$是$X^{-1/2} V X^{-1/2}$的特征值。证明$-\log \det (X + sV) = -\log \det X - \sum_i \log (1 + s \mu_i)$。由此推出$-\log \det$在正定矩阵上是凸的且自协调的。
:::

::: exercise exr:ipm-lp-path-gap {level=2}
对于“在约束$Ax \le b$下最小化$\langle c, x \rangle$”，引入松弛变量$s_i = b_i - a_i^{\mathsf T} x$，证明在$x^*(t)$处向量$\lambda_i = 1/(t s_i)$满足$c + A^{\mathsf T} \lambda = 0$和$\lambda > 0$。证明它对偶问题“在约束$A^{\mathsf T} \lambda + c = 0$、$\lambda \ge 0$下最大化$-\langle b, \lambda \rangle$”可行，且对偶间隙为$\sum_i \lambda_i s_i = m/t$。
:::

::: exercise exr:ipm-lambda-max-dual {level=2}
设$A \in \mathbb{S}^n$。把“在约束$tI - A \succeq 0$下最小化$t$”写成形式@eq:ipm-sdp-dual，并证明其对偶问题@eq:ipm-sdp是“在约束$\operatorname{tr} X = 1$、$X \succeq 0$下最大化$\operatorname{tr}(AX)$”。证明两个值都是$A$的最大特征值，其中对单位特征向量$v$取$X = v v^{\mathsf T}$。
:::

::: exercise exr:ipm-penalty-convergence-proof {level=3}
证明@thm:ipm-penalty-convergence。写出$a_k = f(x_k)$和$b_k = \frac12 \lVert h(x_k) \rVert^2$，比较$x_k$和$x_{k+1}$在$P_{\rho_k}$和$P_{\rho_{k+1}}$中的取值，并把两个不等式相加。
:::

::: exercise exr:ipm-central-path-gap-proof {level=3}
对增加了约束$Ax = b$的问题@eq:ipm-problem证明@thm:ipm-central-path-gap，其中$x^*(t)$在$\{ Ax = b \}$上最小化$t f + \varphi$。证明存在$\nu$，使得$(\lambda^*(t), \nu)$的对偶值为$f(x^*(t)) - m/t$。
:::

::: exercise exr:ipm-newton-stays-near-proof {level=3}
证明@prop:ipm-newton-stays-near。首先证明对于具有$\langle u, v \rangle \ge 0$的向量成立$\lVert UVe \rVert \le 2^{-3/2} \lVert u + v \rVert^2$：按$u_j v_j$的正负号划分索引，并使用$u_j v_j \le \frac14 (u_j + v_j)^2$。
:::

::: exercise exr:ipm-short-step-proof {level=3}
证明@thm:ipm-short-step。为了证明$x_+ > 0$和$s_+ > 0$，把步骤$\alpha \Delta$中的乘积$x_j(\alpha) s_j(\alpha)$写成关于$\alpha$的二次式（其中$\alpha \in [0, 1]$），并证明它保持为正。
:::

::: exercise exr:ipm-frisch {level=4 source=frisch1955}
1955年，R. 弗里斯提出用对数势函数求解线性规划：目标函数加上$\sum_i \log (b_i - a_i^{\mathsf T} x)$的倍数[@frisch1955]。

1. 在“最大化 $\langle c, x \rangle$，约束条件为 $Ax \le b$”的情况下，证明 $\langle c, x \rangle + \mu \sum_i \log (b_i - a_i^{\mathsf T} x)$ 的最优解是 “最小化 $-\langle c, x \rangle$” 的中心路径上的点 $x^*(1/\mu)$。
2. 兰兰沿着势函数的梯度移动。对于“在$[0, 1]$上最小化$x$”，证明当$t$很大时，$t x + \varphi(x)$在$x^*(t)$处的二阶导数约为$t^2$。此处梯度步需要多大的步长？为什么牛顿法不需要这样的选择？
3. 为何该方法在1955年未取代单纯形法？本章的哪一部分消除了这一障碍？
:::

::: exercise exr:ipm-fiacco-mccormick {level=4 source=fiacco1968}
A. 菲亚科和G. 麦卡洛克在他们1968年的著作[@fiacco1968]中研究了无约束问题的序列，同时使用了倒数障碍函数$B(x) = -\sum_i 1/g_i(x)$和对数。

1. 证明当每个 $g_i$ 是凸的时，$B$ 在 $\{ g_i < 0 \}$ 上是凸的。
2. 对于“在$[0, 1]$上最小化$x$”，令$x_r$最小化$x + r B(x)$。证明当$r \to 0$时$x_r \approx \sqrt r$，而$x + r \varphi(x)$的最小化点约为$r$。
3. 证明$r / g_i(x_r)^2$估计了乘数，并解释为什么用对数能得到更好的间隙上界。
:::

::: exercise exr:ipm-diet-compute {level=2 compute=true}
在第5章饮食问题的标准形式下，从$x = s = e$、$y = 0$开始运行@alg:ipm-primal-dual。在每一步打印$\mu$、$\lVert r_p \rVert$、$\lVert r_d \rVert$、$\sigma$、$\alpha_p$和$\alpha_d$。从$x = s = 10 e$重新开始，并在第7步把因子$0.99$改为$0.9$。计数有何变化？然后从中心点$\mu = 1$开始运行短步法，并进行比较。
:::

::: exercise exr:ipm-barrier-counts-compute {level=2 compute=true}
取一个随机线性规划问题“最小化 $\langle c, x \rangle$，满足 $Ax \le b$”，包含 $m = 100$ 个不等式约束和 $n = 50$ 个变量，并已知一个严格可行点。从 $t_0 = 1$ 开始运行障碍法 @alg:ipm-barrier，直至达到间隙 $10^{-6}$，使用参数 $\kappa = 2$、$10$、$50$ 和 $100$。统计中心化步骤和牛顿迭代步数，并绘制间隙 $m/t$ 随总牛顿步数的变化曲线。哪一个$\kappa$最优？与@thm:ipm-self-concordant-newton的理论上界相比如何？
:::

::: exercise exr:ipm-lean-neg-log {level=2 lean=true}
$(0, \infty)$上的障碍函数是严格凸的。利用对数的严格凹性`strictConcaveOn_log_Ioi`，在Lean中证明这一点。
```lean
import Mathlib
theorem ipm_neg_log_strictConvex :
    StrictConvexOn ℝ (Set.Ioi 0) (fun x : ℝ => -Real.log x) := by
  sorry
```
:::

::: lean exr:ipm-lean-neg-log
:::
