---
title: 答案与解法
---

## 自我检测

::: answer chk:prox-subgradient
这里 $R = G = \sqrt5$，所以 $\alpha_k = 1/\sqrt{k}$。由$x_0 = (2, 1)$结合$g_0 = (1, 2)$可得$x_1 = (1, -1)$和$f(x_1) = 3$。在$x_1$处，子梯度是$(1, -2)$和$\alpha_2 = 0.70711$，所以$x_2 = (0.29289, 0.41421)$和$f(x_2) = 1.12132$。在$x_2$处，子梯度是$(1, 2)$和$\alpha_3 = 0.57735$，所以$x_3 = (-0.28446, -0.74049)$和$f(x_3) = 1.76544$。各函数值为$4$、$3$、$1.121$和$1.765$：$f$在第$3$步上升。到$x^* = 0$的平方距离是$5$、$2$、$0.2574$和$0.6292$，所以距离也在第$3$步上升。在@eq:prox-subgradient-one-step中，当$f(x_{k-1}) - f^* > \alpha_k G^2/2$时距离必定下降。在第$1$步，$4 > 2.5$；在第$2$步，$3 > 1.768$。在第$3$步，$f(x_2) = 1.121$小于$\alpha_3 G^2/2 = 1.443$，所以不等式允许上升。点$x_2$已经离$x^*$很近，步长对它来说太长。
:::

::: answer chk:prox-operator
对于$v = -2$和$\lambda = \frac12$，试取点$p < 0$，此处$f(p) = -p$，且$\partial f(p) = \{-1\}$。条件$(v - p)/\lambda = -1$给出$p = v + \lambda = -1.5$，它是负的，所以$\operatorname{prox}_{\lambda f}(-2) = -1.5$。检验：$(-2 + 1.5)/\frac12 = -1 \in \partial f(-1.5)$。对1-范数且$\lambda = 1$，由@prop:prox-soft-thresholding得到$S_1(1.5, -0.2, -4) = (0.5, 0, -3)$。对$\frac12 \lVert x \rVert^2$，由@eq:prox-quadratic以及$A = I$和$b = 0$得到$v/(1 + \lambda) = (0.75, -0.1, -2)$。1-范数把每个分量移动$1$，并把小的那个设为$0$；平方项把每个分量除以$2$。
:::

::: answer chk:prox-moreau
由@eq:prox-soft得$\operatorname{prox}_f(3) = 2$，由$\operatorname{prox}_f(0.5) = 0$得$M_f(3) = \lvert 2 \rvert + \frac12 (3 - 2)^2 = 2.5$。所以$M_f(0.5) = 0 + \frac12 \cdot 0.25 = 0.125$成立。由@eq:prox-envelope-gradient，导数是$3 - 2 = 1$和$0.5 - 0 = 0.5$，与@eq:prox-huber一致。$\lvert x \rvert$的共轭是$[-1, 1]$的指示函数，它的近端算子是投影到$[-1, 1]$上。所以@eq:prox-moreau-decomposition写成$3 = 2 + 1$和$0.5 = 0 + 0.5$。在一维情形，映射的斜率在$[-1, 1]$内时，该映射非扩张；斜率在$[0, 1]$内时，该映射固非扩张。映射$2x$的斜率是$2$，两者都不是。映射$-x$非扩张但不是固非扩张，因为它的斜率是$-1$。映射$\frac12 x$是固非扩张的。
:::

::: answer chk:prox-gradient
这里$A^{\mathsf T} A = \operatorname{diag}(1, 4)$，所以$L = 4$，且$A^{\mathsf T} b = (3, 4)$，所以$\lambda_{\max} = 4$。步长取@eq:prox-ista时，一步是$x^+ = S_{1/4}\big( x - \frac14 A^{\mathsf T}(Ax - b) \big)$。由$x_0 = 0$，梯度步给出$(\frac34, 1)$和$x_1 = (0.5, 0.75)$。由$x_1$、$A^{\mathsf T}(Ax_1 - b) = (-2.5, -1)$，梯度步给出$(1.125, 1)$，以及$x_2 = (0.875, 0.75)$。该问题可分离。第一个分量最小化$\frac12 (x - 3)^2 + \lvert x \rvert$，所以它是$2$。第二个分量最小化$\frac12 (2x - 2)^2 + \lvert x \rvert$，所以$4x - 4 + 1 = 0$，它是$0.75$。在第二个分量中，对任意$x$，梯度步给出$x - (4x - 4)/4 = 1$，所以一步后就精确了。在第一个分量中，该步给出$x + (3 - x)/4$，对正值有$x^+ = \frac34 x + \frac12$。所以$x^+ - 2 = \frac34 (x - 2)$。
:::

::: answer chk:prox-fista
取$t_0 = 1$、$t_1 = (1 + \sqrt5)/2 \approx 1.618$和$t_2 = (1 + \sqrt{1 + 4 t_1^2})/2 \approx 2.1935$。动量系数为$(t_0 - 1)/t_1 = 0$和$(t_1 - 1)/t_2 \approx 0.2818$。当$A = I$时，$L = 1$；从$y$出发的一步是$S_\lambda(y - (y - b)) = S_\lambda(b)$，由@prop:prox-soft-thresholding可知它是解$x^*$。所以对每个$x_0$，$x_1 = x^*$。由于$y_0 = x_0$且第一个动量系数为$0$，$y_1 = x_1 = x^*$。此后每一步都给出$x_{k+1} = S_\lambda(b) = x^*$，所以$x_{k+1} - x_k = 0$，且$y_{k+1} = x^*$。
:::

::: answer chk:prox-admm
这里$f(x) = \frac12 (x - 3)^2$和$g(z) = \lvert z \rvert$。第$x$步最小化$\frac12 (x - 3)^2 + \frac12 (x - z_k + u_k)^2$，因此得到$x_{k+1} = (3 + z_k - u_k)/2$。第$z$步是$z_{k+1} = S_1(x_{k+1} + u_k)$，并且$u_{k+1} = u_k + x_{k+1} - z_{k+1}$。第1步：$x_1 = 1.5$、$z_1 = S_1(1.5) = 0.5$和$u_1 = 1$。第2步：$x_2 = 1.25$、$z_2 = S_1(2.25) = 1.25$和$u_2 = 1$。第3步：$x_3 = 1.625$、$z_3 = 1.625$和$u_3 = 1$。从第2步起，$u_k = 1$和$z_k = x_k$，因此$x_{k+1} = 1 + x_k/2$和$x_{k+1} - 2 = (x_k - 2)/2$：误差在每一步都减半。极限为$x = z = 2$和$y = \rho u = 1$。$\frac12 (x - 3)^2 + \lvert x \rvert$的解为$2$，由@eq:prox-soft得出，并且在$z = 2$处为$1 \in \partial \lvert z \rvert$。条件$-B^{\mathsf T} y \in \partial g(z)$与“$B = -1$”表示同一件事。
:::

## 练习题

::: solution exr:prox-abs-values
由@eq:prox-soft与$\lambda = 1$可知，数值为$S_1(3) = 2$、$S_1(0.5) = 0$和$S_1(-2) = -1$。@eq:prox-characterization的测试结果为：$3 - 2 = 1 \in \partial \lvert x \rvert (2) = \{1\}$；$0.5 - 0 = 0.5 \in \partial \lvert x \rvert (0) = [-1, 1]$；$-2 - (-1) = -1 \in \partial \lvert x \rvert (-1) = \{-1\}$。
:::

::: solution exr:prox-max-subgradient
两条直线在$x = 1$处相交，交点处这两条直线的值都为$1$。若数$g$对所有$x$都满足$f(x) \ge 1 + g(x - 1)$，则它是函数在$1$处的次梯度。当$x > 1$时，$f(x) = 2x - 1$，条件为$2(x - 1) \ge g(x - 1)$，因此$g \le 2$。当$x < 1$时，$f(x) = x$，条件为$x - 1 \ge g(x - 1)$；除以$x - 1 < 0$得$g \ge 1$。因此$\partial f(1) = [1, 2]$。在$0$附近，函数是$x$，该函数可微，因此$\partial f(0) = \{1\}$。在$2$附近，函数是$2x - 1$，因此$\partial f(2) = \{2\}$。没有任何次微分包含$0$，所以由@prop:cvxf-optimality-subgradient可知，$f$没有极小值点。事实上，当$x \to -\infty$时，$f(x) = x \to -\infty$。
:::

::: solution exr:prox-ista-identity
由$A = I$得$L = 1$，从$x_0$出发的梯度步为$x_0 - (x_0 - b) = b$。因此对每个$x_0$都有$x_1 = S_\lambda(b) = (2, 0, -1)$。拉索（lasso）是$\sum_i \big( \frac12 (x_i - b_i)^2 + \lambda \lvert x_i \rvert \big)$，依据@prop:prox-soft-thresholding，其极小值点为$\operatorname{prox}_{\lambda \lVert \cdot \rVert_1}(b) = S_\lambda(b)$。因此一步即可求解。一维情形下，取$b = 3$和$\lambda = 1$，解为$S_1(3) = 2$。
:::

::: solution exr:prox-ball-box
由@prop:prox-indicator-projection可知，该算子是投影。盒子是若干区间的乘积，其指示函数是各区间指示函数之和。由@prop:prox-separable可知，投影逐项作用：$p_i = \max(l_i, \min(u_i, v_i))$。对于球，$p = v$当$\lVert v \rVert \le r$成立，否则$p = r v / \lVert v \rVert$。通过@eq:prox-characterization检验第二种情况。函数$\iota_C$在$p$处关于$\lVert p \rVert = r$的次梯度包含对每个$t \ge 0$的$t p$：对$x \in C$，由柯西-施瓦茨不等式得$\langle t p, x - p \rangle = t (\langle p, x \rangle - r^2) \le 0$。此处$(v - p)/\lambda = \frac{1}{\lambda} (\lVert v \rVert / r - 1) p$带有正因子，因此条件成立。函数$\lambda \iota_C$对每个$\lambda > 0$都等于$\iota_C$，因为$\lambda \cdot 0 = 0$且$\lambda \cdot \infty = \infty$。所以该算子与$\lambda$无关。
:::

::: solution exr:prox-quadratic-forms
1. 这里$A = \mu I$和$b = 0$在@eq:prox-quadratic中，所以$\operatorname{prox}_{\lambda f}(v) = v / (1 + \lambda \mu)$。
2. 这里$f(x) = \frac12 x^{\mathsf T} A^{\mathsf T} A x - (A^{\mathsf T} b)^{\mathsf T} x + \frac12 \lVert b \rVert^2$。常数项不影响极小值点，且由@eq:prox-quadratic得$\operatorname{prox}_{\lambda f}(v) = (I + \lambda A^{\mathsf T} A)^{-1} (v + \lambda A^{\mathsf T} b)$。矩阵$I + \lambda A^{\mathsf T} A$与$v$无关。对它做一次 Cholesky 分解，之后每个值只需两次三角求解即可得到，计算量为$O(n^2)$，而不是$O(n^3)$。拉索问题中的 ADMM 就用到这一点。
3. 由@eq:prox-characterization，当$v - p \in \lambda (\partial \lvert p \rvert + \mu p)$成立时，$p$就是$v - (1 + \lambda \mu) p \in \lambda \partial \lvert p \rvert$。取$q = (1 + \lambda \mu) p$。由于$\partial \lvert p \rvert = \partial \lvert q \rvert$，该条件写成$v - q \in \lambda \partial \lvert q \rvert$，所以$q = S_\lambda(v)$和$p = S_\lambda(v)/(1 + \lambda \mu)$。
:::

::: solution exr:prox-envelope-interval
设$h(x) = \lvert x \rvert + (x - v)^2/(2\lambda)$，它严格凸。当$x > 0$时，$h'(x) = 1 + (x - v)/\lambda$在$x = v - \lambda$处为零，且当$v > \lambda$时为正，此处$h = v - \lambda + \lambda/2 = v - \lambda/2$。当$x < 0$时，同理，当$v < -\lambda$时$x = v + \lambda$，且$h = -v - \lambda/2$。若$\lvert v \rvert \le \lambda$，则当$x > 0$时$h'(x) = 1 + (x - v)/\lambda > 0$，当$x < 0$时$h'(x) = -1 + (x - v)/\lambda < 0$，因此极小值点为$0$，最小值为$v^2/(2\lambda)$。这就是@eq:prox-huber。

由@prop:prox-indicator-projection，@eq:prox-envelope中的极小值点为$P_C(v)$，此处$\iota_C = 0$。因此$M_{\lambda \iota_C}(v) = \frac{1}{2\lambda} \lvert v - P_C(v) \rvert^2 = \frac{1}{2\lambda} \operatorname{dist}(v, C)^2$。在$[-1, 1]$上这等于$0$，在外部为$\frac{1}{2\lambda} (\lvert v \rvert - 1)^2$。由@eq:prox-envelope-gradient，导数为$(v - P_C(v))/\lambda$，即在$[-1, 1]$上为$0$，在外部为$(v - \operatorname{sign}(v))/\lambda$。当$\lambda = 1$且$\lvert v \rvert \le 1$时，@eq:prox-huber给出$\frac12 v^2 + 0 = \frac12 v^2$。当$\lvert v \rvert > 1$时，它给出$\lvert v \rvert - \frac12 + \frac12 (\lvert v \rvert - 1)^2 = \frac12 v^2$。这一对为$f = \lvert \cdot \rvert$和$f^* = \iota_{[-1, 1]}$。@exr:prox-moreau-paper证明了一般情形下的恒等式$M_f + M_{f^*} = \frac12 \lVert v \rVert^2$。
:::

::: solution exr:prox-lasso-orthonormal
若$A^{\mathsf T} A = I$，则$\lVert Ax - b \rVert^2 = \lVert x \rVert^2 - 2 \langle x, A^{\mathsf T} b \rangle + \lVert b \rVert^2 = \lVert x - A^{\mathsf T} b \rVert^2 + \lVert b \rVert^2 - \lVert A^{\mathsf T} b \rVert^2$。所以拉索问题的极小值点为$\operatorname{prox}_{\lambda \lVert \cdot \rVert_1}(A^{\mathsf T} b) = S_\lambda(A^{\mathsf T} b)$。其第$j$个分量非零，当且仅当$\lvert a_j^{\mathsf T} b \rvert > \lambda$。因此$x = 0$当且仅当$\lambda \ge \max_j \lvert a_j^{\mathsf T} b \rvert = \lambda_{\max}$，且随着$\lambda$减小，第$j$个分量最先在$\lambda = \lvert a_j^{\mathsf T} b \rvert$*/处进入，排在最前面。在@fig:prox-lasso-path中，第一个进入的是$x_6$，即满足$\lvert a_j^{\mathsf T} b \rvert = \lambda_{\max} = 0.3463747$的指标。一般地，最优性条件$A^{\mathsf T}(b - Ax) \in \lambda \partial \lVert x \rVert_1$（@prop:cvxf-optimality-subgradient）只允许在$\lvert a_j^{\mathsf T} (b - Ax) \rvert = \lambda$时$x_j \ne 0$。当$x$很小时，左端接近$\lvert a_j^{\mathsf T} b \rvert$，当$\lambda$接近$\lambda_{\max}$时，它小于其他每个$j$对应的$\lambda$。后面的分量按的顺序与按数值$\lvert a_j^{\mathsf T} b \rvert$排序得到的顺序不同，因为$Ax$会改变相关性。

一般情形下$A$：函数$\frac12 \lVert Ax - b \rVert^2$可微，且$\lambda \lVert x \rVert_1$有限，因此由@prop:cvxf-subdifferential-rules和@prop:cvxf-optimality-subgradient，点$x$是拉索问题的解，当且仅当$A^{\mathsf T}(b - Ax) \in \lambda \partial \lVert x \rVert_1$。在$x = 0$处，次微分$\partial \lVert 0 \rVert_1$是盒$[-1, 1]^n$。所以$0$是解，当且仅当$A^{\mathsf T} b$的每个分量都在$[-\lambda, \lambda]$中，即当且仅当$\lVert A^{\mathsf T} b \rVert_\infty \le \lambda$。
:::

::: solution exr:prox-interval-firm
令$P(x) = \max(a, \min(b, x))$。映射$x \mapsto \min(b, x)$和$x \mapsto \max(a, x)$都是不减的，而且每个映射在$x$和$y$之间最多改变$\lvert x - y \rvert$。因此对$x > y$，复合映射满足$0 \le P(x) - P(y) \le x - y$。乘以$P(x) - P(y) \ge 0$得$(P(x) - P(y))^2 \le (P(x) - P(y))(x - y)$，即@eq:prox-firmly。情形$x < y$由对称性可得。由@eq:prox-firmly-sum可知，映射$I - P$也是 firmly nonexpansive 的。它在$[a, b]$之外的斜率为$1$，在内部为$0$，且两者都在$[0, 1]$中。
:::

::: solution exr:prox-l1-decomposition
由@def:cvxf-conjugate得$f^*(y) = \sup_x \sum_i (y_i x_i - \lvert x_i \rvert)$。若对所有$i$都有$\lvert y_i \rvert \le 1$，则每一项至多为$0$，再由$x = 0$得$0$，所以$f^*(y) = 0$。若$\lvert y_i \rvert > 1$，取$x_i = t \operatorname{sign}(y_i)$，其余分量为$0$：这时值$t (\lvert y_i \rvert - 1)$趋于$\infty$。所以$f^*$是盒$\lVert y \rVert_\infty \le 1$的指示函数，由@prop:prox-indicator-projection知其邻近算子是投影。逐分量看，@eq:prox-moreau-decomposition就是$v_i = S_1(v_i) + \max(-1, \min(1, v_i))$：当$v_i > 1$时为$(v_i - 1) + 1$，当$\lvert v_i \rvert \le 1$时为$0 + v_i$，当$v_i < -1$时为$(v_i + 1) - 1$。缩放：$S_\lambda(v) = \lambda S_1(v/\lambda)$，所以$v - S_\lambda(v) = \lambda \big( v/\lambda - S_1(v/\lambda) \big)$，即$\lambda$乘以$v/\lambda$在单位盒上的投影，也就是$v$在半径为$\lambda$的盒上的投影。
:::

::: solution exr:prox-subgradient-rate-proof
设$x^*$为极小值点。对每个$j \ge 1$，步骤@eq:prox-subgradient-one-step成立，且$\lVert g_{j-1} \rVert \le G$：
$$ \lVert x_j - x^* \rVert^2 \le \lVert x_{j-1} - x^* \rVert^2 - 2 \alpha_j \big( f(x_{j-1}) - f^* \big) + \alpha_j^2 G^2 . $$
对$j = 1, \dots, k$求和。距离项相消：
$$ \lVert x_k - x^* \rVert^2 \le \lVert x_0 - x^* \rVert^2 - 2 \sum_{j=1}^k \alpha_j \big( f(x_{j-1}) - f^* \big) + G^2 \sum_{j=1}^k \alpha_j^2 . $$
左边至少为$0$和$\lVert x_0 - x^* \rVert^2 \le R^2$，所以$2 \sum_j \alpha_j (f(x_{j-1}) - f^*) \le R^2 + G^2 \sum_j \alpha_j^2$。每个$f(x_{j-1}) - f^*$与$1 \le j \le k$的乘积至少为$m_k = \min_{0 \le i \le k} f(x_i) - f^*$，且$\alpha_j$为正数，所以$2 m_k \sum_j \alpha_j \le R^2 + G^2 \sum_j \alpha_j^2$。除以$2 \sum_j \alpha_j$得到@eq:prox-subgradient-rate。

对于固定步长$\alpha_j = R/(G\sqrt{k})$，分子是$R^2 + G^2 k R^2/(G^2 k) = 2R^2$，分母是$2k R/(G \sqrt{k}) = 2R\sqrt{k}/G$，商是$RG/\sqrt{k}$。对于$\alpha_j = R/(G\sqrt{j})$，分子是$R^2 (1 + \sum_{j=1}^k 1/j)$。由于$1/j \le \int_{j-1}^j dt/t$对$j \ge 2$成立，所以$\sum_{j=1}^k 1/j \le 1 + \ln k$，且分子至多为$R^2 (2 + \ln k)$。每个$1/\sqrt{j}$至少为$1/\sqrt{k}$，所以$\sum_{j=1}^k 1/\sqrt{j} \ge \sqrt{k}$，且分母至少为$2 R \sqrt{k}/G$。商至多为$RG (2 + \ln k)/(2\sqrt{k})$。
:::

::: solution exr:prox-firmly-nonexpansive-proof
设 $x, y \in \mathbb{R}^n$、$p = \operatorname{prox}_{\lambda f}(x)$ 和 $q = \operatorname{prox}_{\lambda f}(y)$。两个点都在 $\operatorname{dom} f$ 中，因为它们使取有限值的函数在某处达到最小。由 @prop:prox-characterization 得 $(x - p)/\lambda \in \partial f(p)$ 和 $(y - q)/\lambda \in \partial f(q)$。对 @def:cvxf-subgradient 应用次梯度不等式，得到
$$ f(q) \ge f(p) + \frac{1}{\lambda} \langle x - p, q - p \rangle , \qquad f(p) \ge f(q) + \frac{1}{\lambda} \langle y - q, p - q \rangle . $$
$f(p)$和$f(q)$都是有限值。把两个不等式相加，再乘以$\lambda > 0$：
$$ 0 \ge \langle x - p, q - p \rangle + \langle y - q, p - q \rangle = - \langle (x - y) - (p - q), p - q \rangle . $$
所以 $\langle x - y, p - q \rangle \ge \lVert p - q \rVert^2$，即 @eq:prox-firmly。由柯西-施瓦茨不等式得 $\lVert p - q \rVert^2 \le \lVert x - y \rVert \lVert p - q \rVert$，当 $p \ne q$ 时，两边除以 $\lVert p - q \rVert$ 得 $\lVert p - q \rVert \le \lVert x - y \rVert$。
:::

::: solution exr:prox-moreau-smooth-proof
由@prop:prox-well-defined可知，对每个$v$，@eq:prox-envelope中的最小值存在，因此$M = M_{\lambda f}$有有限值。写出$T = \operatorname{prox}_{\lambda f}$。

*凸性。* 函数 $\phi(x, v) = f(x) + \frac{1}{2\lambda} \lVert x - v \rVert^2$ 关于 $(x, v)$ 是凸的：$f(x)$ 是凸函数，且 $\lVert x - v \rVert^2$ 是 $(x, v)$ 的线性映射的凸函数。由 @prop:cvxf-partial-min 可知，它在 $x$ 上的最小值，即 $M$，是凸的。

*梯度。* 设 $v, w \in \mathbb{R}^n$，$p = T(v)$，$q = T(w)$，$g = (v - p)/\lambda$ 和 $h = (w - q)/\lambda$。点 $p$ 是 $M(w)$ 定义中的一个候选点，所以
$$ M(w) \le f(p) + \frac{1}{2\lambda} \lVert (p - v) + (v - w) \rVert^2 = M(v) + \langle g, w - v \rangle + \frac{1}{2\lambda} \lVert w - v \rVert^2 . $$
同样，交换$v$和$w$的位置，得到$M(v) \le M(w) + \langle h, v - w \rangle + \frac{1}{2\lambda} \lVert w - v \rVert^2$。所以
$$ M(w) \ge M(v) + \langle g, w - v \rangle + \langle h - g, w - v \rangle - \frac{1}{2\lambda} \lVert w - v \rVert^2 . $$
由@thm:prox-firmly-nonexpansive和@eq:prox-firmly-sum可知，映射$I - T$是严格非扩张的，因此$\langle (w - q) - (v - p), w - v \rangle \ge 0$，即$\langle h - g, w - v \rangle \ge 0$。综上，
$$ \big\lvert M(w) - M(v) - \langle g, w - v \rangle \big\rvert \le \frac{1}{2\lambda} \lVert w - v \rVert^2 . $$
当 $w \to v$ 时，右端除以$\lVert w - v \rVert$趋于$0$。所以$M$在$v$处可微，且$\nabla M(v) = g$，即@eq:prox-envelope-gradient。

*常数。* $\lVert \nabla M(v) - \nabla M(w) \rVert = \frac{1}{\lambda} \lVert (v - T v) - (w - T w) \rVert \le \frac{1}{\lambda} \lVert v - w \rVert$，因为 $I - T$ 是非扩张的。

*极小值点。* $M$是凸且可微的，所以$v$是$M$的极小值点，当且仅当$\nabla M(v) = 0$（@prop:cvxf-optimality-subgradient），即当且仅当$T v = v$。由@prop:prox-fixed-points可知，这当且仅当$v$是$f$的极小值点。再看函数值：取$x = v$得到$M(v) \le f(v)$，且$M(v) = f(Tv) + \frac{1}{2\lambda} \lVert Tv - v \rVert^2 \ge f(Tv) \ge \inf f$。所以$\inf M = \inf f$。在$f$的极小值点$v$处，$Tv = v$且$M(v) = f(v) = f^*$。
:::

::: solution exr:prox-gradient-rate-proof
记 $d_j = x_{j+1} - x_j$。对 $y = x_j$ 应用 @eq:prox-basic，得到 $y^+ = x_{j+1}$。

*函数值不增加。* 取 $x = x_j$ 时，内积为零，且 $F(x_j) - F(x_{j+1}) \ge \frac{L}{2} \lVert d_j \rVert^2 \ge 0$。

*速率。* 取 $x = x^*$ 时，
$$ F^* - F(x_{j+1}) \ge \frac{L}{2} \lVert d_j \rVert^2 + L \langle d_j, x_j - x^* \rangle = \frac{L}{2} \big( \lVert x_{j+1} - x^* \rVert^2 - \lVert x_j - x^* \rVert^2 \big) , $$
因为 $\lVert d_j + (x_j - x^*) \rVert^2 = \lVert d_j \rVert^2 + 2 \langle d_j, x_j - x^* \rangle + \lVert x_j - x^* \rVert^2$。所以 $F(x_{j+1}) - F^* \le \frac{L}{2} ( \lVert x_j - x^* \rVert^2 - \lVert x_{j+1} - x^* \rVert^2 )$。对 $j = 0, \dots, k - 1$ 求和。右端逐项相消后至多为 $\frac{L}{2} \lVert x_0 - x^* \rVert^2$。左边每个满足 $1 \le j \le k$ 的 $F(x_j) - F^*$ 至少为 $F(x_k) - F^*$，因为函数值不增加。所以 $k (F(x_k) - F^*) \le \frac{L}{2} \lVert x_0 - x^* \rVert^2$，即 @eq:prox-gradient-rate。

*强凸性。* 现在 @eq:prox-basic 在右端多了 $\frac{\mu}{2} \lVert x - y \rVert^2$ 这一项。取 $x = x^*$ 和 $y = x_j$，
$$ F^* - F(x_{j+1}) \ge \frac{L}{2} \big( \lVert x_{j+1} - x^* \rVert^2 - \lVert x_j - x^* \rVert^2 \big) + \frac{\mu}{2} \lVert x_j - x^* \rVert^2 . $$
左端至多为 $0$。所以 $L \lVert x_{j+1} - x^* \rVert^2 \le (L - \mu) \lVert x_j - x^* \rVert^2$，做 $k$ 步这样的迭代，就得到含 $(1 - \mu/L)^k$ 的界。
:::

::: solution exr:prox-moreau-paper
1. $\iota_K^*(y) = \sup_{x \in K} \langle y, x \rangle$。若 $y \in K^\circ$，则每一项至多为 $0$，由 $x = 0$ 得 $0$。若对某个 $x \in K$ 有 $\langle y, x \rangle > 0$，则点 $t x \in K$ 对应的函数值趋于 $\infty$。所以 $\iota_K^* = \iota_{K^\circ}$，且由 @prop:prox-indicator-projection，@eq:prox-moreau-decomposition 可写成 $v = P_K(v) + P_{K^\circ}(v)$。设 $p = P_K(v)$ 和 $q = v - p = P_{K^\circ}(v)$。在点 $p$ 处，对 $K$ 中的点 $0$ 和 $2p$ 应用钝角条件 @eq:cvxs-obtuse，得到 $\langle q, -p \rangle \le 0$ 和 $\langle q, p \rangle \le 0$。所以 $\langle p, q \rangle = 0$。
2. 设 $p = \operatorname{prox}_f(v)$ 和 $q = v - p = \operatorname{prox}_{f^*}(v)$。由 @eq:prox-characterization、$q \in \partial f(p)$，可知芬歇-杨不等式 @eq:cvxf-fenchel-young 成立且取等号：$f(p) + f^*(q) = \langle p, q \rangle$。则 $M_f(v) + M_{f^*}(v) = f(p) + \frac12 \lVert q \rVert^2 + f^*(q) + \frac12 \lVert p \rVert^2 = \frac12 \lVert p + q \rVert^2 = \frac12 \lVert v \rVert^2$。步骤 $f^*(q) + \frac12 \lVert v - q \rVert^2 = M_{f^*}(v)$ 利用了 $q = \operatorname{prox}_{f^*}(v)$。
3. 对 $K = \{ x : x \ge 0 \}$，其极锥是 $\{ y : y \le 0 \}$。分解 $v = \max(v, 0) + \min(v, 0)$ 是逐分量进行的，分为正部和负部，且这两部分正交。
:::

::: solution exr:prox-point-paper
1. 步长为 @eq:prox-gradient 时，取 $F = f$，光滑部分为 $0$，且 $L = 1/\lambda_j$，所以 @eq:prox-basic 在 $L = 1/\lambda_j$ 下成立。如同 @exr:prox-gradient-rate-proof 中那样，$x = x_j$ 表明 $f(x_{j+1}) \le f(x_j)$，而 $x = x^*$ 给出 $\lambda_j (f(x_{j+1}) - f^*) \le \frac12 (\lVert x_j - x^* \rVert^2 - \lVert x_{j+1} - x^* \rVert^2)$。对 $j < k$ 求和并使用 $f(x_k) \le f(x_{j+1})$：$(\sum_{j<k} \lambda_j)(f(x_k) - f^*) \le \frac12 \lVert x_0 - x^* \rVert^2$。所以只要 $\sum_j \lambda_j = \infty$，该方法无论步长大小都收敛。
2. 设 $\hat x_{k+1} = \operatorname{prox}_{\lambda_k f}(x_k)$。最小值点 $x^*$ 是该算子的不动点（@prop:prox-fixed-points），且该算子是1-非扩张的（@thm:prox-firmly-nonexpansive）。所以 $\lVert x_{k+1} - x^* \rVert \le \lVert x_{k+1} - \hat x_{k+1} \rVert + \lVert \hat x_{k+1} - x^* \rVert \le \varepsilon_k + \lVert x_k - x^* \rVert$。由归纳法得 $\lVert x_k - x^* \rVert \le \lVert x_0 - x^* \rVert + \sum_j \varepsilon_j$。Rockafellar 证明了迭代序列也收敛。
3. 这是第 9 章的乘子法。在乘子 $y$ 处对偶函数做近端步，就是在 $x$ 上最小化增广拉格朗日函数，再用 $\rho$ 乘以残差来更新 $y$。Rockafellar 在同年的第二篇论文中推导了这一方法。
:::

::: solution exr:prox-lasso-counts
对于$\lambda = 0.1 \lambda_{\max}$，ISTA 需要$602$步，带回溯的 ISTA 需要$423$步（最后估计为$L = 2$），FISTA 需要$139$步，带重启的 FISTA 需要$80$步（`TestLassoCounts`）。对于$0.05 \lambda_{\max}$，ISTA、FISTA 和带重启的 FISTA 的步数分别为$880$、$155$和$97$。对于$0.2 \lambda_{\max}$，分别为$193$、$80$和$58$。$\lambda$越大，这里所有方法都越快。在解附近，各方法线性收敛，速率由$A$在支持集上的列决定。用同一组数据计算时，支持集分别有$23$、$25$和$20$个元素，$A_S^{\mathsf T} A_S$在支持集$S$上的最小特征值分别为$0.030$、$0.028$和$0.058$。所以$0.2$的情形条件数最好。$0.05$的情形和$0.1$的条件数相近，但更慢，因为迭代需要更多步才能找到支持集。三种情形下，带重启的 FISTA 都最快。
:::

::: solution exr:prox-consensus-rho
对于$\rho = 0.1$、$1$和$10$，残差都在$413$、$46$和$109$步后降到$10^{-6}$以下，且极限$z$与$50$个堆叠方程的最小二乘解在$10^{-12}$误差内一致（`TestConsensus`）。对于$\rho = 0.1$，从第$5$步到结束，每一步的原始残差都较大：罚参数较弱，各副本$x_i$各自拟合自己的数据，它们达成一致很慢。对于$\rho = 10$，所有这些步中对偶残差都较大：各副本立即一致，但$z$缓慢地接近数据的拟合结果。选择$\rho = 1$可使两者保持平衡。
:::

::: solution exr:prox-lean-projicc
`Set.coe_projIcc`把投影写成$\max(a, \min(b, x))$，`abs_le`把目标转化成两个线性界。按$x$和$y$的大小关系分情况，去掉右边的绝对值。然后展开`max`和`min`，并用`linarith`结束每种情况。

```lean
import Mathlib

theorem prox_projIcc_nonexpansive (a b : ℝ) (h : a ≤ b) (x y : ℝ) :
    |(Set.projIcc a b h x : ℝ) - Set.projIcc a b h y| ≤ |x - y| := by
  rw [Set.coe_projIcc, Set.coe_projIcc, abs_le]
  rcases le_total x y with hxy | hxy <;>
  [rw [abs_of_nonpos (by linarith)]; rw [abs_of_nonneg (by linarith)]] <;>
  constructor <;> simp only [max_def, min_def] <;> split_ifs <;> linarith
```

Mathlib 将此结论记为 `Set.abs_projIcc_sub_projIcc`，而 `LipschitzWith.projIcc` 以 Lipschitz 界的形式表述，其常数为 $1$。
:::
