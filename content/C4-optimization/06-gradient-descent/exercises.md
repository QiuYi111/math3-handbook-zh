---
title: 练习
---

::: exercise exr:gdes-one-step {level=1}
设 $f(x, y) = x^2 + 4y^2$。从 $(1, 1)$ 出发，取一步梯度步长 $t = 0.1$，计算 $f$ 在步前与步后的值，并检验 @prop:gdes-one-step 的界。然后从 $(1, 1)$ 中找出精确的线搜索步长，以及该步长对应的 $f$ 值。
:::

::: exercise exr:gdes-largest-step {level=1}
在@eq:gdes-valley上，以$\kappa = 10$为函数，用固定步长$t$的梯度下降法的迭代项写出闭式表达。对于哪些$t$，从任意初始点都能收敛？当$t = 0.2$时会发生什么？若初始点为$y_0 = 0$呢？
:::

::: exercise exr:gdes-ls-constant {level=1}
设 $f(x) = \frac12 \lVert Ax - b \rVert^2$ 与
$$ A = \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix} . $$
求$L$、$\mu$和$\kappa$的$f$，使用黄金比$\varphi$，并验证$\kappa = \kappa(A)^2$。
:::

::: exercise exr:gdes-quadratic-steps {level=2}
设$f(x) = \frac12 x^{\mathsf T} A x - b^{\mathsf T} x$中$A$为对称正定矩阵，设$\mu$和$L$分别为$A$的最小和最大特征值。证明固定步长$t$可得$x_k - x^* = (I - tA)^k (x_0 - x^*)$，因此该方法从任意初值出发均收敛当且仅当$0 < t < 2/L$。对于$t > 2/L$，证明当$x_0 - x^*$沿$L$的特征向量有分量时，其发散。
:::

::: exercise exr:gdes-optimal-step {level=2}
对于二次函数@exr:gdes-quadratic-steps，单步的最坏衰减因子为$q(t) = \max(\lvert 1 - t\mu \rvert, \lvert 1 - tL \rvert)$，见@eq:gdes-contraction-factor。

1. 证明$q$在$t = 2/(\mu + L)$处取得最小值，其值为$(\kappa - 1)/(\kappa + 1)$。
2. 证明采用该步长时$f(x_k) - f^* \le \bigl( (\kappa - 1)/(\kappa + 1) \bigr)^{2k} \bigl( f(x_0) - f^* \bigr)$成立。
3. 步长$1/L$对$f$的最坏衰减因子为$(1 - 1/\kappa)^2$。证明当$\kappa \to \infty$时，两种步长的步数之比趋于$2$。与@sec:gdes-strong中的步数$52$和$28$比较。
:::

::: exercise exr:gdes-exact-worst {level=2}
在@eq:gdes-valley上，从$(\kappa, 1)$开始精确线搜索。证明$x_1 = \frac{\kappa - 1}{\kappa + 1} (\kappa, -1)$，并推导出@prop:gdes-exact-line-search的界在每一步都取等。由$(1, 0)$或$(0, 1)$可知，该方法在一步内结束。
:::

::: exercise exr:gdes-box-two-steps {level=2}
在区域$C = [0, 1]^2$上最小化$f(x, y) = \frac12 (x - 2)^2 + 2 (y + \frac12)^2$，从$(0, 1)$出发用步长$t = 1/L$做投影梯度法。手工做两步（使用@alg:cvxs-project-box-ball），并给出每点处的$f$。证明第三步落到$x^* = (1, 0)$，并验证$G_t(x^*) = 0$。
:::

::: exercise exr:gdes-mapping-zero {level=2}
设$f$为凸且可微的函数，$C$为闭凸非空集，并设$t > 0$和$x \in C$。

1. 证明：当且仅当$x$在$C$上最小化$f$时，$G_t(x) = 0$成立，其中用到@thm:cvxs-projection和@thm:kkt-variational。
2. 证明$\lVert G_t(x) \rVert \le \lVert \nabla f(x) \rVert$。
:::

::: exercise exr:gdes-pl-nonconvex {level=2}
设$f(x) = x^2 + 3 \sin^2 x$定义在$\mathbb{R}$上。

1. 证明$f$不是凸函数，它是$8$-光滑的，且$0$是它唯一的临界点。
2. 证明存在某个$\mu > 0$使@eq:cvxf-pl成立，并数值估计最优的$\mu$。
3. 由@thm:gdes-strong-rate的证明推出：从任意初值出发，步长$1/8$都线性收敛@polyak1963。
:::

::: exercise exr:gdes-convex-rate-proof {level=3}
证明对任意固定的步长$t \in (0, 1/L]$，形式为@thm:gdes-convex-rate。
$$ f(x_k) - f^* \le \frac{\lVert x_0 - x^* \rVert^2}{2tk} . $$
首先用$\frac{1}{2t} \bigl( \lVert x_j - x^* \rVert^2 - \lVert x_{j+1} - x^* \rVert^2 \bigr)$来界定$f(x_{j+1}) - f^*$。
:::

::: exercise exr:gdes-strong-rate-proof {level=3}
设$f$为$\mu$-强凸且$L$-光滑。你可以使用不等式
$$ \langle \nabla f(x) - \nabla f(y), x - y \rangle \ge \frac{\mu L}{\mu + L} \lVert x - y \rVert^2 + \frac{1}{\mu + L} \lVert \nabla f(x) - \nabla f(y) \rVert^2 . $$
证明步骤$2/(\mu + L)$得到$\lVert x_k - x^* \rVert \le \bigl( (\kappa - 1)/(\kappa + 1) \bigr)^k \lVert x_0 - x^* \rVert$，无需使用二阶导数。
:::

::: exercise exr:gdes-backtracking-proof {level=3}
设$f$为凸函数且$L$-光滑，运行@alg:gdes-backtracking并使用$c = \frac12$，令$t_{\min} = \min(t_0, \beta/L)$。证明
$$ f(x_k) - f^* \le \frac{\lVert x_0 - x^* \rVert^2}{2 t_{\min} k} . $$
解释为什么即使步长在变化，错位相加的求和仍然成立。
:::

::: exercise exr:gdes-projected-rate-proof {level=3}
设$f$为$\mu$-强凸且$L$-光滑，且$C$为闭、凸且非空。设$x \in C$、$t = 1/L$、$x^+ = P_C(x - t \nabla f(x))$和$G = (x - x^+)/t$。

1. 证明：对所有$z \in C$，
$$ f(x^+) \le f(z) + \langle G, x - z \rangle - \frac{t}{2} \lVert G \rVert^2 - \frac{\mu}{2} \lVert x - z \rVert^2 . $$
2. 推导@thm:gdes-projected-rate的速率$\lVert x_{k+1} - x^* \rVert^2 \le (1 - \mu/L) \lVert x_k - x^* \rVert^2$。
:::

::: exercise exr:gdes-cauchy {level=4 source=cauchy1847}
A. 柯西于1847年提出梯度下降法来解方程$F_1(x) = \dots = F_m(x) = 0$。他沿$-\nabla u$方向移动，这里$u = F_1^2 + \dots + F_m^2$。对于步长$\theta$，他令线性部分$u(x) - \theta \lVert \nabla u(x) \rVert^2$为零，或沿该直线最小化$u$。

1. 求这个$\theta$。它是否可能在$u > 0$处失效？给出一个例子。
2. 对于$x^2 - 2 = 0$，证明其步长是牛顿步长的一半，并且从每一个$x_0 > 0$线性收敛到$\sqrt2$，收敛因子为$\frac12$。
3. 对于$Mx = c$，当$M$可逆时，求$L$、$\mu$和$\kappa$关于$u$的表达式。@thm:gdes-strong-rate对在其上的精确线搜索说了什么？
:::

::: exercise exr:gdes-armijo-rule {level=4 source=armijo1966}
L. 阿米霍于1966年通过不断减半来选择步长。设$f$有下界且$L$-光滑。在$x_k$处，该规则依次尝试$t_0, t_0/2, t_0/4, \dots$，接受第一个满足$t$的$f(x_k - t g_k) \le f(x_k) - \frac12 t \lVert g_k \rVert^2$，其中$g_k = \nabla f(x_k)$。

1. 证明该规则会接受某个满足$t_k \ge \min(t_0, 1/(2L))$的步长。
2. 证明$\sum_k \lVert g_k \rVert^2 < \infty$，因此$(x_k)$的每个极限点都是临界点。
3. 若$f$是凸函数，有唯一最小值点$x^*$，且集合$\{ f \le f(x_0) \}$有界，证明$x_k \to x^*$。
:::

::: exercise exr:gdes-step-counts {level=2 compute=true}
在@eq:gdes-valley上从$(1, 1)$出发，对$\kappa = 10$、$100$和$1000$，分别用步长$1/L$和$2/(\mu + L)$计算把$f$降到$10^{-6}$以下所需的步数。将所得步数与@cor:gdes-iteration-count中的上界$\kappa \log \bigl( (f(x_0) - f^*)/\varepsilon \bigr)$比较，并解释差距。
:::

::: exercise exr:gdes-hilbert {level=2 compute=true}
设$H$为$10$阶希尔伯特矩阵，$\bar x = (1, \dots, 1)$，$b = H \bar x + e$中$e_i = 0.01 \, (-1)^{i + 1} \lVert H \bar x \rVert / \sqrt{10}$对$i = 1, \dots, 10$成立。在$\frac12 \lVert Hx - b \rVert^2$上从$0$出发用步长$t = 1/L$运行梯度下降法，对$k \le 10^6$作出$\lVert x_k - \bar x \rVert$关于$\log_{10} k$的图（用@eq:gdes-filter）。求出最小误差，并与$H^{-1} b$的误差比较。
:::

::: exercise exr:gdes-lean-step {level=2 lean=true}
沿斜率$g$的反方向取步长$g/L$，可将@prop:gdes-one-step的二次上界降低$g^2/(2L)$。用Lean中的`field_simp`和`ring`证明。

```lean
import Mathlib

theorem descent_step (f g L : ℝ) (hL : 0 < L) :
    f - g * (g / L) + L / 2 * (g / L) ^ 2 = f - g ^ 2 / (2 * L) := by
  sorry
```
:::

::: lean exr:gdes-lean-step
:::
