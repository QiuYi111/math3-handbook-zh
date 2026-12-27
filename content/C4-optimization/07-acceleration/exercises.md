---
title: 练习
---

::: exercise exr:nest-t-values {level=1}
计算 $t_1, \dots, t_5$ 的 @eq:nest-agd，从 $t_0 = 1$ 到四位数字，并求出 $(t_k - 1)/t_{k+1}$ 的动量 $k = 0, \dots, 4$。将其与 $(k + 2)/2$ 和 $k/(k + 3)$ 比较。方法中的哪些步骤是梯度下降法的步骤？
:::

::: exercise exr:nest-t-lower {level=1}
证明 $t_k \ge (k + 2)/2$ 对所有 $k$ 成立，由 $\sqrt{1 + 4t^2} \ge 2t$ 得出。利用 @thm:nest-convex-rate，找出一个 $k$ 使得 $f(x_k) - f^* \le 10^{-6} L \lVert x_0 - x^* \rVert^2$ 成立。@thm:gdes-convex-rate 的边界需要多少步才能达到相同的精度？
:::

::: exercise exr:nest-heavy-ball-step {level=1}
设 $f(x) = x^2$ 在 $\mathbb{R}$ 上。运行五步重球法 @eq:nest-heavy-ball，使用 $\alpha = \frac14$、$\beta = \frac12$ 和 $x_0 = x_{-1} = 1$，再运行三步梯度下降法，步长为 $\frac14$。求解此 $f$ 的方程 @eq:nest-char 的根。动量在这里是否有帮助？请用 $\kappa$ 解释。
:::

::: exercise exr:nest-heavy-ball-roots {level=2}
设 $f(x) = \frac{\lambda}{2} x^2$与 $\lambda > 0$，且设 $0 \le \beta < 1$和 $\alpha > 0$。证明重球法从任意初值收敛至 $0$当且仅当 $0 < \alpha \lambda < 2(1 + \beta)$。对于哪些 $\alpha \lambda$，方程 @eq:nest-char的根为复数？此时它们的模是多少？
:::

::: exercise exr:nest-heavy-ball-optimal {level=2}
由两个条件求出参数@eq:nest-heavy-ball-parameters：在$\lambda = \mu$处，多项式@eq:nest-char有重根$\sqrt\beta$；在$\lambda = L$处，有重根$-\sqrt\beta$。证明这些参数是@eq:nest-chebyshev-step的参数的极限。
:::

::: exercise exr:nest-one-variable {level=2}
运行 @alg:nest-agd-strong于 $f(x) = \frac12 x^2$，从 $x_0 = 1$开始，使用 $\mu = 1$和一些 $L \ge 1$。设 $\kappa = L$和 $s = \sqrt\kappa$。

1. 证明 $x_{k+1} = \theta(1 + \beta) x_k - \theta \beta x_{k-1}$ 与 $\theta = 1 - 1/\kappa$ 和 $\beta = (s - 1)/(s + 1)$。
2. 证明特征多项式有重根$1 - 1/s$，且$x_k = (1 + k/s)(1 - 1/s)^k$。
3. 对于$\kappa = 100$，找出最小的$k$满足$f(x_k) < 10^{-6}$。为什么它是从$(1, 1)$到@eq:gdes-valley上的计数$84$？
:::

::: exercise exr:nest-t-identity {level=2}
由$t_{k+1}$的定义证明@eq:nest-t-identity。然后证明$t_{k+1} - t_k \to \frac12$，证明$t_k / k \to \frac12$，并说明动量$m_k = (t_k - 1)/t_{k+1}$满足$k(1 - m_k) \to 3$。与动量$k/(k + 3)$比较。
:::

::: exercise exr:nest-worst-smooth {level=2}
证明@prop:nest-worst-function的第2部分：函数$f_n$的最坏情况@eq:nest-worst是凸函数且L-光滑。
:::

::: exercise exr:nest-chebyshev-steps {level=2}
设$\lambda_1 < \dots < \lambda_k$为$c_k$在@eq:nest-chebyshev中的根。证明：进行$k$次梯度步长为$1/\lambda_1, \dots, 1/\lambda_k$的迭代，无论顺序如何，均可得到多项式$c_k$。对于$\mu = 1$、$L = 100$和$k = 8$，求出最大的步长以及该步长乘以$\lambda = L$的误差分量的倍数。为何在浮点算术中步长的顺序会起作用？
:::

::: exercise exr:nest-heavy-ball-proof {level=3}
证明@thm:nest-heavy-ball-quadratic：说明$T$的每一个特征值的模均为$\sqrt\beta$，并利用Gelfand公式从$C_\varepsilon$导出该界限。然后证明当$L$是$A$的特征值时，$\varepsilon$不能被省略：求出$\lambda = L$的误差分量的闭式表达。
:::

::: exercise exr:nest-lower-convex-proof {level=3}
用函数$f_{2k+1}$ of @eq:nest-worst，平移至$x_0$，证明@thm:nest-lower-convex。填写证明中三个步骤的代数过程：$x_k - x_0$的零点、值$f(x_k)$，以及与$\lVert x_0 - x^* \rVert^2$的比较。
:::

::: exercise exr:nest-convex-rate-proof {level=3}
写出 @prop:nest-lyapunov 证明中第1步和第3步的完整内容，包括对 $E_1$ 的界。然后令 $(t_k)$ 为任意一个序列，其以 $t_0 = 1$、$t_k \ge 1$ 和 $t_{k+1}^2 - t_{k+1} \le t_k^2$ 替代方法中的序列，在 @eq:nest-agd 中使用。证明 $f(x_k) - f^* \le L \lVert x_0 - x^* \rVert^2 / (2 t_{k-1}^2)$。证明 $t_k = (k + 2)/2$ 是这样的一个序列，具有动量 $k/(k + 3)$，并且它给出与 @thm:nest-convex-rate 相同的界。
:::

::: exercise exr:nest-strong-rate-proof {level=3}
完成@thm:nest-strong-rate的证明。

1. 由@eq:nest-agd-strong和@eq:nest-strong-energy推导出@eq:nest-strong-identities。
2. 证明步骤2中使用的$\lVert (1 - q) a + q b \rVert^2$恒等式。
3. 写出证明的第2步和第3步，并验证在求和中$f(y_k)$的值以及$\lVert y_k - x^* \rVert^2$中的各项是否抵消。
4. 证明 $\Phi_0 \le 2 \bigl( f(x_0) - f^* \bigr)$，因此 $\sqrt\kappa \log \bigl( 2(f(x_0) - f^*)/\varepsilon \bigr)$ 步足矣。将此步数与 @eq:gdes-valley 中针对 $\kappa = 100$ 和 $\varepsilon = 10^{-6}$ 的步数 $84$ 相比较。
:::

::: exercise exr:nest-nesterov-1983 {level=4 source=nesterov1983}
涅斯捷罗夫1983年的方法不需要$L$。在第$k$步，它尝试从$y_k$中取步长$h_{k-1}, h_{k-1}/2, h_{k-1}/4, \dots$，并接受第一个满足$h$且具有$f(y_k - h g) \le f(y_k) - \frac{h}{2} \lVert g \rVert^2$的步长，其中$g = \nabla f(y_k)$。

1. 证明接受的步骤不会增加，且$h_k \ge \min(h_{-1}, 1/(2L))$。
2. 重复证明@prop:nest-lyapunov，将$1/L$替换为$h_k$和$E_k = 2 h_{k-1} t_{k-1}^2 v_k + \lVert u_k \rVert^2$。在哪一步需要步骤不增加？
3. 推导出$f(x_k) - f^* \le 4L \lVert x_0 - x^* \rVert^2/(k + 1)^2$当$h_{-1} \ge 1/(2L)$成立时。限定搜索所消耗的额外函数值。
:::

::: exercise exr:nest-polyak-1964 {level=4 source=polyak1964}
本在1964年证明了重球法在极小值点附近的局部收敛速率。设$f$在极小值点$x^*$附近二阶连续可微，且$\nabla^2 f(x^*)$的特征值位于$[\mu, L]$中，并满足$\mu > 0$。

1. 将重球法写成关于点对$(x_k, x_{k-1})$的映射，并求它在$(x^*, x^*)$处的导数。
2. 证明：取@eq:nest-heavy-ball-parameters时，从足够接近$x^*$的任意起点出发，迭代都收敛到$x^*$，且满足$\lVert x_k - x^* \rVert \le C (r + \varepsilon)^k$和$r = (\sqrt\kappa - 1)/(\sqrt\kappa + 1)$。
3. 设$\alpha = h^2$和$\beta = 1 - ah$如@eq:nest-heavy-ball-ode所示，求最佳参数对应的摩擦$a$。再把它与使运动$\ddot x + a \dot x + \mu x = 0$衰减最快的摩擦相比较。
:::

::: exercise exr:nest-counts-kappa {level=2 compute=true}
在@eq:gdes-valley上从$(1, 1)$出发，取$\kappa = 10$分别为$100$、$1000$和$10^4$，计算使$f$降到$10^{-6}$以下所需的步数：对步长为$1/L$的梯度下降法和@alg:nest-agd-strong分别计数。再分别将这两个步数除以$\kappa$和$\sqrt\kappa$。用@exr:nest-one-variable解释这些比值的极限。
:::

::: exercise exr:nest-logistic-restart {level=2 compute=true}
取$m = 1000$个样本$a_i \in \mathbb{R}^{20}$和一个向量$w_0$，它们的所有分量都服从标准正态分布，标签取$b_i = \operatorname{sign}(a_i^{\mathsf T} w_0 + 0.5 \, \xi_i)$，其中标准正态噪声为$\xi_i$。最小化
$$ f(w) = \frac1m \sum_{i=1}^m \log \bigl( 1 + e^{-b_i a_i^{\mathsf T} w} \bigr) + \frac{10^{-3}}{2} \lVert w \rVert^2 , $$
该式由$w = 0$以$L = \lVert A \rVert^2/(4m) + 10^{-3}$给出，其中$A$是以$a_i^{\mathsf T}$为各行的矩阵。比较梯度下降法、@eq:nest-agd和@alg:nest-restart。计算使$f - f^* < 10^{-4}$、$10^{-8}$和$10^{-12}$所需的步数，并解释该简单方法为何会出现起伏。
:::

::: exercise exr:nest-lean-t-sequence {level=2 lean=true}
@eq:nest-agd的步长$t \mapsto (1 + \sqrt{1 + 4t^2})/2$满足@eq:nest-t-identity。用`Real.sq_sqrt`和`nlinarith`在 Lean 中证明它。

```lean
import Mathlib

theorem nest_t_sequence (t : ℝ) :
    ((1 + Real.sqrt (1 + 4 * t ^ 2)) / 2) ^ 2
      - (1 + Real.sqrt (1 + 4 * t ^ 2)) / 2 = t ^ 2 := by
  sorry
```
:::

::: lean exr:nest-lean-t-sequence
:::
