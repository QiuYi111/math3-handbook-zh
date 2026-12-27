---
title: 答案与解法
---

## 自我检测

::: answer chk:nest-heavy-ball
这里 $f'(x) = \lambda x$、$x_{k+1} = (1 + \beta - \alpha \lambda) x_k - \beta x_{k-1}$，以及配对的 $(x_{k+1}, x_k)$ 是 $M (x_k, x_{k-1})$ 与 $M = \begin{pmatrix} 1 + \beta - \alpha \lambda & -\beta \\ 1 & 0 \end{pmatrix}$，构成块 @eq:nest-block。对于 $\lambda = 4$、$\alpha = \frac14$ 和 $\beta = \frac14$，我们得到 $M = \begin{pmatrix} \frac14 & -\frac14 \\ 1 & 0 \end{pmatrix}$，其特征多项式为 $z^2 - \frac14 z + \frac14$。其判别式 $\frac{1}{16} - 1$ 为负，因此特征值为 $\frac18 \pm \frac{\sqrt{15}}{8} i$。它们的模为 $\sqrt{\frac{1}{64} + \frac{15}{64}} = \frac12 = \sqrt{\beta}$，因此 $\rho(M) = \frac12$，误差每步约缩小 $\frac12$ 倍。采用步长为 $\frac14 = 1/\lambda$ 的梯度下降法，其收敛因子为 $1 - \alpha \lambda = 0$：一步即可达到 $x^* = 0$。当一个特征值被精心选择步长时，该方法是精确的，而动量仅会减缓收敛过程。当一步需服务于整个区间 $[\mu, L]$ 的特征值时，动量才发挥作用，如在 @thm:nest-heavy-ball-quadratic 中所示。
:::

::: answer chk:nest-lower-bounds
以$L = 4$为前提，因子$\frac{L}{4}$为$1$，因此$A_3 = \begin{pmatrix} 2 & -1 & 0 \\ -1 & 2 & -1 \\ 0 & -1 & 2 \end{pmatrix}$且$b = e_1 = (1, 0, 0)$。该公式得出$x^* = (\frac34, \frac12, \frac14)$，确实如此$A_3 x^* = (\frac32 - \frac12, -\frac34 + 1 - \frac14, -\frac12 + \frac12) = (1, 0, 0)$。其值为$f_3^* = -\frac12 b^{\mathsf T} x^* = -\frac38$，且公式$\frac{L}{8} (\frac{1}{n+1} - 1) = \frac12 (\frac14 - 1)$给出相同结果。此外$\lVert x^* \rVert^2 = \frac{9 + 4 + 1}{16} = \frac78$，即$\frac{n(2n+1)}{6(n+1)} = \frac{21}{24}$，且不超过$\frac{n+1}{3} = \frac43$。由$x_0 = 0$可知，第一个梯度为$\nabla f_3(0) = -b = -e_1$，所以$x_1$位于$e_1$的张成空间中，且仅其第一个分量可能非零（@prop:nest-krylov-zeros）。在这些向量$f_3(t, 0, 0) = t^2 - t = f_1(t)$上，其最小值为$f_1^* = -\frac14$，在$t = \frac12$处取得。因此，每种一阶方法一步之后都有$f_3(x_1) - f_3^* \ge -\frac14 + \frac38 = \frac18$。
:::

::: answer chk:nest-method
梯度是 $(x, 4y)$。由 $y_0 = x_0 = (1, 1)$可知，$x_1 = (1, 1) - \frac14 (1, 4) = (0.75, 0)$。由于 $m_0 = 0$，$y_1 = x_1$和$x_2 = (0.5625, 0)$。结合 $t_1 \approx 1.618$与$t_2 \approx 2.194$，动量为 $m_1 \approx 0.2818$，因此 $y_2 \approx 0.5625 - 0.2818 \cdot 0.1875 \approx (0.5097, 0)$和$x_3 = \frac34 y_2 \approx (0.3823, 0)$。然后 $f(x_3) \approx 0.0731$，远低于上界 $2 \cdot 4 \cdot 2/16 = 1$。梯度下降得到 $(0.75^3, 0) = (0.4219, 0)$，其步长为 $f \approx 0.0890$。
:::

::: answer chk:nest-strong
以$\sqrt{\kappa} = 20$、$\beta = 19/21 \approx 0.905$及因子$1 - 1/20 = 0.95$为依据。该界限需要$k \ge \log(10^6)/(-\log 0.95) \approx 269.3$，因此需$270$步；较粗糙的估计$\sqrt{\kappa} \log(10^6)$得出$277$。采用因子$1 - 1/400$的梯度下降法需要$\log(10^6)/(-\log(1 - 1/400)) \approx 5519.3$，因此需$5520$步，大约多出二十倍。
:::

::: answer chk:nest-restart
条件是$K + 1 \ge \sqrt{800} \approx 28.3$，所以$K = 28$。由于$2^{-19} > 10^{-6} \ge 2^{-20}$，该命题需要$20$个周期，即$560$步。这一保证弱于@alg:nest-agd-strong在已知$\mu$情况下的$84$步，但优于梯度下降的$653$步，且仅使用$\mu$来选择$K$。
:::

::: answer chk:nest-link-cg
这里 $\kappa = 4$、$y(\lambda) = (5 - 2\lambda)/3$ 和 $\sigma = \frac53$，所以 $T_2(\sigma) = 2 \cdot \frac{25}{9} - 1 = \frac{41}{9}$ 和
$$ c_2(\lambda) = \frac{2(5 - 2\lambda)^2/9 - 1}{41/9} = \frac{41 - 40\lambda + 8\lambda^2}{41} . $$
在$[1, 4]$上，它在$\lambda = 1$处取值$\frac{9}{41}$，在$\lambda = \frac52$处取值$-\frac{9}{41}$，在$\lambda = 4$处取值$\frac{9}{41}$，因此其最大模为$\frac{9}{41} \approx 0.220$。界@eq:nest-chebyshev-bound给出$2 (\frac13)^2 = \frac29 \approx 0.222$。两次步长为$\frac25$的梯度步骤得到$(1 - \frac{2\lambda}{5})^2$，两端的最大值均为$(\frac35)^2 = 0.36$。对于这些步长，写出$c_2(\lambda) = (1 - h_0 \lambda)(1 - h_1 \lambda)$。然后得到$h_0 + h_1 = \frac{40}{41}$和$h_0 h_1 = \frac{8}{41}$，所以有$h_{0,1} = (20 \pm 6\sqrt2)/41 \approx 0.695$和$0.281$。这些是方程$c_2$的根$\lambda = (5 \pm 3/\sqrt2)/2$的倒数。步长$0.695$大于$2/L = 0.5$。单独来看，它将$\lambda = 4$的分量乘以$\lvert 1 - 4 \cdot 0.695 \rvert \approx 1.78$，而另一步则予以补偿。
:::

## 练习题

::: solution exr:nest-t-values
从 $t_{k+1} = (1 + \sqrt{1 + 4t_k^2})/2$:
$$ t_1 = 1.6180 , \quad t_2 = 2.1935 , \quad t_3 = 2.7498 , \quad t_4 = 3.2949 , \quad t_5 = 3.8326 . $$
$t_1 = (1 + \sqrt5)/2$的值是黄金比例。$(t_k - 1)/t_{k+1}$对于$k = 0, \dots, 4$的动量为$0$、$0.2818$、$0.4340$、$0.5311$和$0.5988$，对抗$k/(k + 3) = 0$、$0.25$、$0.4$、$0.5$和$0.5714$。$(k + 2)/2$对于$k = 1, \dots, 5$的值为$1.5$、$2$、$2.5$、$3$和$3.5$，略低于$t_k$，且差距缓慢增长。由于在$k = 0$处的动量为$0$，我们得到$y_1 = x_1$。因此，$x_1$和$x_2$是带有步长$1/L$的梯度下降步骤，来源于$x_0$和$x_1$。从$x_3$开始，动量起作用。
:::

::: solution exr:nest-t-lower
对于$t \ge 0$我们有$\sqrt{1 + 4t^2} \ge \sqrt{4t^2} = 2t$，所以$t_{k+1} \ge (1 + 2t_k)/2 = t_k + \frac12$。由于$t_0 = 1 = (0 + 2)/2$，归纳法得到$t_k \ge 1 + k/2 = (k + 2)/2$。由@thm:nest-convex-rate可知，只需满足$2/(k + 1)^2 \le 10^{-6}$，即$(k + 1)^2 \ge 2 \cdot 10^6$，或$k + 1 \ge 1414.2$。因此$k = 1414$步足够。梯度下降的界$L \lVert x_0 - x^* \rVert^2/(2k)$需要$1/(2k) \le 10^{-6}$，即$k \ge 500000$步，约为$350$倍多。
:::

::: solution exr:nest-heavy-ball-step
这里 $\nabla f(x) = 2x$，所以重球是 $x_{k+1} = x_k - \frac12 x_k + \frac12 (x_k - x_{k-1}) = x_k - \frac12 x_{k-1}$。从 $x_0 = x_{-1} = 1$ 可得
$$ x_1 = 0.5 , \quad x_2 = 0 , \quad x_3 = -0.25 , \quad x_4 = -0.25 , \quad x_5 = -0.125 . $$
沿步长$\frac14$进行梯度下降，得到$x_{k+1} = \frac12 x_k$，具有$x_1 = 0.5$，$x_2 = 0.25$，$x_3 = 0.125$。当采用$\lambda = 2$时，多项式@eq:nest-char变为$z^2 - (1 + \frac12 - \frac12) z + \frac12 = z^2 - z + \frac12$，其根为$(1 \pm i)/2$，模长为$1/\sqrt2 \approx 0.707$。梯度下降具有因子$0.5$，因此动量会带来负面影响：重球法的误差会超过$0$，且衰减更缓慢。在一维情况下，有$\mu = L = 2$和$\kappa = 1$。随后@eq:nest-heavy-ball-parameters得出$\beta = 0$和$\alpha = \frac12$，沿步长$\frac12$进行梯度下降一步可达到$x^* = 0$。动量仅在$\kappa$较大时有效。
:::

::: solution exr:nest-heavy-ball-roots
重球的特征是 $x_{k+1} = c x_k - \beta x_{k-1}$ 与 $c = 1 + \beta - \alpha\lambda$，其特征多项式为 $p(z) = z^2 - cz + \beta$。由 $x_0 = x_{-1}$ 可得解为 $x_k = A z_1^k + B z_2^k$（或 $(A + Bk) z_1^k$ 当存在重根时），而 $A = 0$ 或 $B = 0$ 会迫使一个根等于 $1$，即 $\alpha\lambda = 0$。因此，当且仅当所有根的模小于 $1$ 时，$x_k \to 0$ 对每个 $x_0$ 成立。

若根为复数，则其乘积 $\beta$为 $\lvert z \rvert^2$，故 $\lvert z \rvert = \sqrt\beta < 1$。若根为实数，两者均位于 $(-1, 1)$当且仅当 $p(1) > 0$，$p(-1) > 0$，且顶点 $c/2$位于 $(-1, 1)$。此处 $p(1) = \alpha\lambda$与$p(-1) = 2(1 + \beta) - \alpha\lambda$。若两者均为正，则 $\lvert c \rvert < 1 + \beta < 2$，因此顶点条件成立。若 $\alpha\lambda \le 0$，则 $p(1) \le 0$，且至少存在一个实根在 $1$。若 $\alpha\lambda \ge 2(1 + \beta)$，则至多存在一个实根在 $-1$。这证明了条件 $0 < \alpha\lambda < 2(1 + \beta)$。

当根为复数时，$c^2 < 4\beta$，即$\lvert 1 + \beta - \alpha\lambda \rvert < 2\sqrt\beta$，或
$$ (1 - \sqrt\beta)^2 < \alpha\lambda < (1 + \sqrt\beta)^2 . $$
然后两者模均为 $\sqrt\beta$。在两端处根是二重的，$\pm\sqrt\beta$，其模为 $\sqrt\beta$。在 $(\alpha\lambda, \beta)$ 的平面内，该区域位于两条抛物线 $\alpha\lambda = (1 \mp \sqrt\beta)^2$ 之间，这两条抛物线在 $(1, 0)$ 相交，处于三角形 $0 < \alpha\lambda < 2(1 + \beta)$ 内部，即收敛区域 $0 \le \beta < 1$。
:::

::: solution exr:nest-heavy-ball-optimal
重根$\sqrt\beta$在$\lambda = \mu$处表示$p(z) = (z - \sqrt\beta)^2$，即$1 + \beta - \alpha\mu = 2\sqrt\beta$，或$\alpha\mu = (1 - \sqrt\beta)^2$。重根$-\sqrt\beta$在$\lambda = L$处给出$1 + \beta - \alpha L = -2\sqrt\beta$，或$\alpha L = (1 + \sqrt\beta)^2$。相除：$\kappa = \bigl( (1 + \sqrt\beta)/(1 - \sqrt\beta) \bigr)^2$，所以$\sqrt\beta = (\sqrt\kappa - 1)/(\sqrt\kappa + 1) = (\sqrt L - \sqrt\mu)/(\sqrt L + \sqrt\mu)$。然后$1 + \sqrt\beta = 2\sqrt L/(\sqrt L + \sqrt\mu)$，且$\alpha = (1 + \sqrt\beta)^2/L = 4/(\sqrt L + \sqrt\mu)^2$。这些是@eq:nest-heavy-ball-parameters。

@eq:nest-chebyshev-step的权重满足$\omega_{k+1} = g(\omega_k)$和$g(\omega) = 1/(1 - \omega/(4\sigma^2))$。不动点解$\omega^2 - 4\sigma^2 \omega + 4\sigma^2 = 0$，因此$\omega = 2\sigma(\sigma \mp \sqrt{\sigma^2 - 1})$。映射$g$单调递增，$\omega_2 = g(2) < 2$，且该数列递减趋于较小的不动点。
$$ \omega_\infty = \frac{2\sigma}{\sigma + \sqrt{\sigma^2 - 1}} = \frac{2(\kappa + 1)}{\kappa - 1} \cdot \frac{\sqrt\kappa - 1}{\sqrt\kappa + 1} = \frac{2(\kappa + 1)}{(\sqrt\kappa + 1)^2} , $$
这里用到@thm:itm-cg-chebyshev的证明中的$\sigma + \sqrt{\sigma^2 - 1} = (\sqrt\kappa + 1)/(\sqrt\kappa - 1)$。所以$\beta_\infty = \omega_\infty - 1 = (\kappa - 2\sqrt\kappa + 1)/(\sqrt\kappa + 1)^2 = \bigl( (\sqrt\kappa - 1)/(\sqrt\kappa + 1) \bigr)^2$。取$\gamma = 2/(\mu + L) = 2/(\mu(\kappa + 1))$，得$\alpha_\infty = \omega_\infty \gamma = 4/(\mu(\sqrt\kappa + 1)^2) = 4/(\sqrt L + \sqrt\mu)^2$。
:::

::: solution exr:nest-one-variable
1. 这里$\nabla f(y) = y$，所以$x_{k+1} = y_k - y_k/L = \theta y_k$，其中$\theta = 1 - 1/\kappa$，并且$y_k = (1 + \beta) x_k - \beta x_{k-1}$。因此$x_{k+1} = \theta(1 + \beta) x_k - \theta\beta x_{k-1}$。
2. 令$r = 1 - 1/s$。则$\theta = (1 - 1/s)(1 + 1/s)$且$\beta = (1 - 1/s)/(1 + 1/s)$，所以$\theta\beta = r^2$且$\theta(1 + \beta) = (1 - 1/s)(1 + 1/s) \cdot 2/(1 + 1/s) = 2r$。特征多项式为$z^2 - 2rz + r^2 = (z - r)^2$，有二重根$r$。因此$x_k = (A + Bk) r^k$。由$x_0 = 1$得$A = 1$，由$x_1 = \theta x_0 = (1 - 1/s)(1 + 1/s)$得$(1 + B) r = r(1 + 1/s)$，所以$B = 1/s$且$x_k = (1 + k/s)(1 - 1/s)^k$。
3. 取$\kappa = 100$，则$f(x_k) = \frac12 \bigl( (1 + k/10) \, 0.9^k \bigr)^2$。在$k = 83$处该值为$1.10 \cdot 10^{-6}$，在$k = 84$处为$9.08 \cdot 10^{-7}$，所以最小$k$是$84$。在@eq:gdes-valley中，坐标$x$分量为$\mu = 1$，坐标$y$分量为$L = \kappa$。该方法分别作用于每个坐标。步长$1/L$把$y_k$的坐标$y$乘以$1 - L/L = 0$，所以每个满足$k \ge 1$的$x_k$的坐标$y$都变为$0$。因此，谷底处的$f(x_k)$等于该练习对$k \ge 1$的值。
:::

::: solution exr:nest-t-identity
由定义，$2t_{k+1} - 1 = \sqrt{1 + 4t_k^2}$。两边平方得$4t_{k+1}^2 - 4t_{k+1} + 1 = 1 + 4t_k^2$，再除以$4$。接下来，
$$ t_{k+1} - t_k = \frac12 + \frac{\sqrt{1 + 4t_k^2} - 2t_k}{2} = \frac12 + \frac{1}{2 \bigl( \sqrt{1 + 4t_k^2} + 2t_k \bigr)} . $$
由于$t_k \ge (k + 2)/2 \to \infty$，最后一项趋于$0$，所以$t_{k+1} - t_k \to \frac12$。前$k$个差值的平均值趋于同一极限，所以$(t_k - t_0)/k \to \frac12$且$t_k/k \to \frac12$。最后
$$ k(1 - m_k) = \frac{k}{t_{k+1}} \bigl( t_{k+1} - t_k + 1 \bigr) \to 2 \cdot \frac32 = 3 . $$
数值上，在$k = 10$处$k(1 - m_k)$为$2.18$，在$k = 100$处为$2.86$，在$k = 1000$处为$2.98$。动量$k/(k + 3)$给出$k(1 - m_k) = 3k/(k + 3)$，它也趋于$3$。因此两个动量在$1/k$的一阶近似下一致，且都趋于$1$。
:::

::: solution exr:nest-worst-smooth
由@prop:nest-worst-function的第1部分，$f_n(x) = \frac12 x^{\mathsf T} A_n x - b^{\mathsf T} x$，其中$A_n = \frac{L}{4} T_n$，所以其 Hessian 是常数矩阵$A_n$，且$\nabla f_n(x) = A_n x - b$。二次型$x^{\mathsf T} T_n x = x_1^2 + \sum_{i=1}^{n-1} (x_i - x_{i+1})^2 + x_n^2$是平方和，所以至少为$0$。由$(s - t)^2 \le 2s^2 + 2t^2$，每个平方$(x_i - x_{i+1})^2$至多为$2x_i^2 + 2x_{i+1}^2$。于是每个$x_i^2$得到的总系数至多为$4$：它出现在两个平方项中，各贡献2；若在端点，则为$2 + 1$。所以$0 \le x^{\mathsf T} T_n x \le 4 \lVert x \rVert^2$且$0 \le x^{\mathsf T} A_n x \le L \lVert x \rVert^2$，对称矩阵$A_n$的特征值位于$[0, L]$内。Hessian 半正定，所以$f_n$是凸函数。对于梯度，$\lVert \nabla f_n(x) - \nabla f_n(y) \rVert = \lVert A_n (x - y) \rVert \le L \lVert x - y \rVert$，因为对称矩阵的范数等于其特征值模的最大值。所以$f_n$是 L-光滑的（@def:cvxf-l-smooth）。
:::

::: solution exr:nest-chebyshev-steps
多项式$q(\lambda) = \prod_{j=1}^k (1 - \lambda/\lambda_j)$的次数为$k$，根为$\lambda_1, \dots, \lambda_k$，在$0$处的值为$1$。多项式$c_k$有相同的根，在$0$处的值也相同，所以$c_k / q$是常数，等于$1$。由@eq:nest-poly，步长为$t$的梯度步把误差乘以$I - tA$；这些矩阵两两可交换，所以在精确算术中顺序无关紧要。

对于$\mu = 1$、$L = 100$和$k = 8$，根为$\lambda_j = 50.5 - 49.5\cos\bigl( (2j - 1)\pi/16 \bigr)$：
$$ 1.951 , \quad 9.342 , \quad 23.00 , \quad 40.84 , \quad 60.16 , \quad 78.00 , \quad 91.66 , \quad 99.05 . $$
最大的步长是$1/1.951 \approx 0.513$，约为$51$倍的$1/L$，也是梯度下降法界$2/L$的$26$倍。它把$\lambda = 100$的分量乘以$\lvert 1 - 100/1.951 \rvert \approx 50.3$。其余步骤使乘积恢复到$1/T_8(\sigma) = 0.386$。

在浮点运算中，每一步都会引入舍入误差，后续步骤会将其乘以各自的因子。如果大步先进行，中间的误差就会不断增长。在$\lambda_j$递增的顺序下，经过一步到四步后，$[1, 100]$上的部分积的最大值分别为$50.3$、$488$、$1630$和$2360$。当$k$较大时，这些数值增长迅速，它们所乘的舍入误差可能超过最终误差。混合大步与小步的顺序可以保持部分积较小。切比雪夫迭代的三阶递推关系避免了这一问题，因为它从未形成这些因子。
:::

::: solution exr:nest-heavy-ball-proof
设$Q$正交，且$Q^{\mathsf T} A Q = \operatorname{diag}(\lambda_1, \dots, \lambda_n)$。用$\operatorname{diag}(Q, Q)$作共轭，再用一个置换把坐标$i$和$n + i$排在一起，可使$T$成为块对角矩阵，对角块为$M(\lambda_i)$的@eq:nest-block。所以$T$的特征值是@eq:nest-char的根，其中$\lambda = \lambda_1, \dots, \lambda_n$。

令$s = \sqrt{L} + \sqrt{\mu}$，$d = \sqrt{L} - \sqrt{\mu}$，于是$\alpha = 4/s^2$且$\beta = d^2/s^2$。由于$s^2 + d^2 = 2(L + \mu)$，中间系数为$c(\lambda) = 1 + \beta - \alpha \lambda = (2(L + \mu) - 4\lambda)/s^2$。它在$\lambda = \mu$处等于$2(L - \mu)/s^2 = 2d/s = 2\sqrt{\beta}$，在$\lambda = L$处等于$-2\sqrt{\beta}$。函数$c$是线性的，所以在$[\mu, L]$上$\lvert c(\lambda) \rvert \le 2\sqrt{\beta}$，于是判别式$c(\lambda)^2 - 4\beta$至多为零。若它为零，多项式有二重根$c(\lambda)/2 = \pm\sqrt{\beta}$。若它为负，根为$\frac12 \big( c(\lambda) \pm i \sqrt{4\beta - c(\lambda)^2} \big)$，其模的平方为$\frac14 \big( c(\lambda)^2 + 4\beta - c(\lambda)^2 \big) = \beta$。因此$T$的每个特征值的模都是$\sqrt{\beta}$，且把$d$和$s$除以$\sqrt{\mu}$后得$\rho(T) = d/s = (\sqrt{\kappa} - 1)/(\sqrt{\kappa} + 1)$。

为得到界，设$\varepsilon > 0$。由格尔福特公式（@thm:man-gelfand），$\lVert T^k \rVert^{1/k} \to \rho(T)$，所以存在$K$，使得$\lVert T^k \rVert \le (\rho(T) + \varepsilon)^k$对所有$k \ge K$成立。令$C$为$1$与所有数$\lVert T^k \rVert / (\rho(T) + \varepsilon)^k$中的最大者，其中$k < K$。则$\lVert T^k \rVert \le C (\rho(T) + \varepsilon)^k$对所有$k$成立。由$(e_k, e_{k-1}) = T^k (e_0, e_0)$和$\lVert (e_0, e_0) \rVert = \sqrt{2} \lVert e_0 \rVert$，得$\lVert e_k \rVert \le \sqrt{2} \, C (\rho(T) + \varepsilon)^k \lVert e_0 \rVert$。令$C_\varepsilon = \sqrt{2} \, C$。该常数只依赖于$T$，也就是依赖于$A$、$\alpha$和$\beta$，而不依赖于$x_0$。

为看出为什么需要$\varepsilon$，令$A v = L v$，$\lVert v \rVert = 1$且$e_0 = v$。则$e_k = a_k v$，其中$a_{k+1} = c(L) a_k - \beta a_{k-1}$，$c(L) = -2r$，$\beta = r^2$，$r = \sqrt\beta$。特征多项式$(z + r)^2$有二重根$-r$，所以$a_k = (A' + B'k)(-r)^k$。由$a_0 = 1$得$A' = 1$，由$a_{-1} = 1$得$(1 - B')/(-r) = 1$，所以$B' = 1 + r$。因此
$$ a_k = \bigl( 1 + (1 + r) k \bigr) (-r)^k . $$
当$\kappa = 100$时，这是$(1 + 20k/11)(-9/11)^k$，即@sec:nest-link-c1中的多项式。比值$\lVert e_k \rVert / (r^k \lVert e_0 \rVert) = 1 + (1 + r)k$无界，所以不存在形如$C \rho(T)^k$的界。
:::

::: solution exr:nest-lower-convex-proof
令$m = 2k + 1$，令$P : \mathbb{R}^n \to \mathbb{R}^m$保留前$m$个坐标，并令$f(x) = f_m(P(x - x_0))$。其 Hessian 左上角为$A_m$，其余为零，所以由@prop:nest-worst-function的第2部分，$f$是凸函数且 L-光滑。其最小值为$f^* = f_m^*$，在$x^* = x_0 + (x^*_1, \dots, x^*_m, 0, \dots, 0)$处取到，其中$x^*_i = 1 - i/(m+1)$是第3部分中$f_m$的最小点。

1. 零点。在$x_0 + z$处$f$的梯度是$\nabla f_m(Pz)$，后面跟$n - m$个零。平移后的点$y_j - x_0$和$x_k - x_0$位于这些梯度的张成空间内，所以@prop:nest-krylov-zeros的证明可逐字适用于它们。因此$x_k - x_0$在坐标$k + 1, \dots, n$上为零。
2. $x_k$的值。设$u = P(x_k - x_0)$。由步骤1及$k < m$，$u$中坐标$k$之后的项均为零。@prop:nest-worst-function的第5部分给出$f(x_k) = f_m(u) \ge f_k^* = \frac{L}{8} \big( \frac{1}{k+1} - 1 \big)$。
3. 比较。由第3部分，$f^* = f_m^* = \frac{L}{8} \big( \frac{1}{2k+2} - 1 \big)$，所以$f(x_k) - f^* \ge \frac{L}{8} \big( \frac{1}{k+1} - \frac{1}{2(k+1)} \big) = \frac{L}{16 (k+1)}$。由第4部分，$\lVert x_0 - x^* \rVert^2 = \sum_{i=1}^m (x^*_i)^2 \le \frac{m+1}{3} = \frac{2(k+1)}{3}$。所以$\frac{3L \lVert x_0 - x^* \rVert^2}{32 (k+1)^2} \le \frac{3L}{32 (k+1)^2} \cdot \frac{2(k+1)}{3} = \frac{L}{16 (k+1)} \le f(x_k) - f^*$，即@eq:nest-lower-convex。
:::

::: solution exr:nest-convex-rate-proof
首先，完整地列出@prop:nest-lyapunov的证明步骤。

第1步。令$g = \nabla f(y)$，$y^+ = y - g/L$。充分下降@eq:cvxf-sufficient-decrease给出$f(y^+) \le f(y) - \frac{1}{2L} \lVert g \rVert^2$，而@eq:cvxf-first-order给出$f(x) \ge f(y) + \langle g, x - y \rangle$。两式相减得$f(x) - f(y^+) \ge \langle g, x - y \rangle + \frac{1}{2L} \lVert g \rVert^2$。由于$g = -L(y^+ - y)$，又有$\langle g, x - y \rangle = L \langle y^+ - y, y - x \rangle$和$\frac{1}{2L} \lVert g \rVert^2 = \frac L2 \lVert y^+ - y \rVert^2$。这就是@eq:nest-basic。

步骤2：用$y = y_k$和$y^+ = x_{k+1}$，将@eq:nest-basic对$x_k$和对$x^*$的式子写为
$$ v_k - v_{k+1} \ge \frac L2 \lVert d \rVert^2 + L \langle d, y_k - x_k \rangle , \qquad -v_{k+1} \ge \frac L2 \lVert d \rVert^2 + L \langle d, y_k - x^* \rangle . $$
第一次乘以$s - 1 \ge 0$，再加上第二次，就得到步骤2中的不等式。

第3步。乘以$s$后，右边变为$\frac L2 (s^2 \lVert d \rVert^2 + 2s \langle d, b \rangle) = \frac L2 (\lVert a \rVert^2 + 2 \langle a, b \rangle) = \frac L2 (\lVert a + b \rVert^2 - \lVert b \rVert^2)$。在@eq:nest-agd中用$k - 1$代替$k$更新$y$，得到$t_k y_k = t_k x_k + (t_{k-1} - 1)(x_k - x_{k-1})$。所以
$$ b = t_k x_k + (t_{k-1} - 1)(x_k - x_{k-1}) - (t_k - 1) x_k - x^* = t_{k-1} x_k - (t_{k-1} - 1) x_{k-1} - x^* = u_k , $$
和 $a + b = s x_{k+1} - s y_k + s y_k - (s - 1) x_k - x^* = u_{k+1}$。

$E_1$的界。由于$t_0 = 1$，$u_1 = x_1 - x^*$，且$E_1 = \frac2L v_1 + \lVert x_1 - x^* \rVert^2$。在@eq:nest-basic中取$y = y_0 = x_0$和$x = x^*$，得到
$$ -v_1 \ge \frac L2 \lVert x_1 - x_0 \rVert^2 + L \langle x_1 - x_0, x_0 - x^* \rangle = \frac L2 \bigl( \lVert x_1 - x^* \rVert^2 - \lVert x_0 - x^* \rVert^2 \bigr) . $$
乘以$2/L$并整理得：$E_1 \le \lVert x_0 - x^* \rVert^2$。

现在考虑一般的序列。用新序列重复上述证明。第一步不依赖于序列。第二步仅使用$s = t_k \ge 1$，因此权重$s - 1$非负。在第三步中，乘以$s$后的左边是$s(s - 1) v_k - s^2 v_{k+1}$。现在有$s(s - 1) = t_k^2 - t_k \le t_{k-1}^2$和$v_k \ge 0$，所以
$$ t_{k-1}^2 v_k - t_k^2 v_{k+1} \ge s(s - 1) v_k - s^2 v_{k+1} \ge \frac L2 \bigl( \lVert u_{k+1} \rVert^2 - \lVert u_k \rVert^2 \bigr) . $$
$a + b$和$b$的记名推导只用了@eq:nest-agd中$y_k$的更新，二者的形式相同。因此$E_{k+1} \le E_k$也成立；由$t_0 = 1$还可得$E_1 \le \lVert x_0 - x^* \rVert^2$。再由$\frac2L t_{k-1}^2 v_k \le E_k \le \lVert x_0 - x^* \rVert^2$得$f(x_k) - f^* \le L \lVert x_0 - x^* \rVert^2/(2 t_{k-1}^2)$。

对于$t_k = (k + 2)/2$：$t_0 = 1$，$t_k \ge 1$，且
$$ t_{k+1}^2 - t_{k+1} = \frac{(k + 3)^2}{4} - \frac{k + 3}{2} = \frac{(k + 3)(k + 1)}{4} = \frac{(k + 2)^2 - 1}{4} \le t_k^2 . $$
动量是$(t_k - 1)/t_{k+1} = (k/2)/((k + 3)/2) = k/(k + 3)$。取$t_{k-1} = (k + 1)/2$时，界为$L \lVert x_0 - x^* \rVert^2 \cdot 4/(2(k + 1)^2) = 2L \lVert x_0 - x^* \rVert^2/(k + 1)^2$，这正是@thm:nest-convex-rate的界。
:::

::: solution exr:nest-strong-rate-proof
1. 记$s = \sqrt\kappa = 1/q$，则$\beta = (1 - q)/(1 + q)$，$z_k = x_k + (s - 1)(x_k - x_{k-1})$。于是$(1 + q) y_k = (1 + q) x_k + (1 - q)(x_k - x_{k-1})$，且$x_k + q z_k = (1 + q) x_k + q(s - 1)(x_k - x_{k-1})$。由于$q(s - 1) = 1 - q$，两者相等。这是第一个恒等式，由此得$z_k = (s + 1) y_k - s x_k$。对于第二个，由$z_{k+1} = s x_{k+1} - (s - 1) x_k$和$x_{k+1} = y_k - \nabla f(y_k)/L$，得$z_{k+1} = s y_k - (s/L) \nabla f(y_k) - (s - 1) x_k$。另一方面，$(1 - q) z_k + q y_k = (1 - q)(s + 1) y_k - (1 - q) s x_k + q y_k = s y_k - (s - 1) x_k$，因为$(1 - q)(s + 1) = s - q$且$(1 - q)s = s - 1$。最后，$q/\mu = 1/(\sqrt\kappa \, \mu) = \sqrt\kappa/L = s/L$。
2. 展开得$\lVert (1 - q) a + q b \rVert^2 = (1 - q)^2 \lVert a \rVert^2 + 2q(1 - q) \langle a, b \rangle + q^2 \lVert b \rVert^2$。代入$2\langle a, b \rangle = \lVert a \rVert^2 + \lVert b \rVert^2 - \lVert a - b \rVert^2$。$\lVert a \rVert^2$的系数变为$(1 - q)^2 + q(1 - q) = 1 - q$，$\lVert b \rVert^2$的系数变为$q(1 - q) + q^2 = q$，而$-q(1 - q) \lVert a - b \rVert^2$保持不变。
3. 写出$y = y_k$、$z = z_k$和$g = \nabla f(y)$。由第二个恒等式，将$z_{k+1} - x^* = w - \frac{q}{\mu} g$代入$w = (1 - q)(z - x^*) + q (y - x^*) = (y - x^*) + (1 - q)(z - y)$。由于$\frac{q^2}{2\mu} = \frac{1}{2L}$，且由第2项可知，
$$ \frac{\mu}{2} \lVert z_{k+1} - x^* \rVert^2 = \frac{\mu}{2} \Bigl( (1 - q) \lVert z - x^* \rVert^2 + q \lVert y - x^* \rVert^2 - q (1 - q) \lVert z - y \rVert^2 \Bigr) - q \langle g, w \rangle + \frac{1}{2L} \lVert g \rVert^2 . $$
强凸性在 @eq:cvxf-strong-lower 处从 $y$ 指向 $x^*$ 得到 $-q \langle g, y - x^* \rangle \le q (f^* - f(y)) - \frac{q\mu}{2} \lVert y - x^* \rVert^2$。第一个恒等式给出 $z - y = (y - x_k)/q$，因此在 $y$ 处从 $x_k$ 指向得到 $-q (1 - q) \langle g, z - y \rangle = (1 - q) \langle g, x_k - y \rangle \le (1 - q)(f(x_k) - f(y))$。将这些界限加到 $f(x_{k+1}) - f^* \le f(y) - f^* - \frac{1}{2L} \lVert g \rVert^2$ 上：
$$ \Phi_{k+1} \le \bigl( 1 - q - (1 - q) \bigr) f(y) - (1 - q) f^* + (1 - q) f(x_k) + (1 - q) \frac{\mu}{2} \lVert z - x^* \rVert^2 - \frac{\mu}{2} q (1 - q) \lVert z - y \rVert^2 . $$
$\lVert g \rVert^2$与$\lVert y - x^* \rVert^2$中的项相互抵消，$f(y)$的系数为$0$。剩下的结果是$(1 - q) \Phi_k - \frac{\mu}{2} q (1 - q) \lVert z - y \rVert^2 \le (1 - q) \Phi_k$。
4. 在$x^*$处的强凸性（其中$\nabla f(x^*) = 0$）给出$f(x_0) \ge f^* + \frac{\mu}{2} \lVert x_0 - x^* \rVert^2$。因此$\Phi_0 \le 2(f(x_0) - f^*)$，由$1 - q \le e^{-q}$，只要$k \ge \sqrt\kappa \log(2(f(x_0) - f^*)/\varepsilon)$，界就低于$\varepsilon$。在$\kappa = 100$情形下的谷底区域，从$(1, 1)$出发，$f(x_0) - f^* = 50.5$，因此$10 \log(1.01 \cdot 10^8) \approx 184.3$，$185$步即可。精确的$\Phi_0 = 51.5$给出$178$。该方法需要$84$。在这一二次函数上，由@exr:nest-one-variable，慢坐标的误差为$(1 + k/10) \, 0.9^k$，所以$f$每步以因子$0.81 = (1 - q)^2$下降，最多差一个多项式因子。这一界含有因子$1 - q$，它对该类中的每个函数都成立。
:::

::: solution exr:nest-nesterov-1983
1. 搜索从$h_{k-1}$开始，仅进行减半，因此得到$h_k \le h_{k-1}$。根据下降引理，当$h \le 1/L$时，有$f(y - hg) \le f(y) - h \lVert g \rVert^2 + \frac{L h^2}{2} \lVert g \rVert^2 \le f(y) - \frac h2 \lVert g \rVert^2$。所以每一个$h \le 1/L$都被接受。若$h_{k-1} \le 1/L$，则有$h_k = h_{k-1}$。否则减半过程到达第一个$h \le 1/L$，该值大于$1/(2L)$，并在此处或之前停止。因此有$h_k \ge \min(h_{k-1}, 1/(2L))$，并且由归纳法得$h_k \ge \min(h_{-1}, 1/(2L))$。
2. 取$y^+ = y - hg$时，检验给出$f(y^+) \le f(y) - \frac{1}{2h} \lVert y^+ - y \rVert^2$，凸性给出$f(x) \ge f(y) + \langle g, x - y \rangle$，其中$g = -(y^+ - y)/h$。因此，把$L$换成$1/h$后，@eq:nest-basic成立：
$$ f(x) - f(y^+) \ge \frac{1}{2h} \lVert y^+ - y \rVert^2 + \frac1h \langle y^+ - y, y - x \rangle . $$
证明@prop:nest-lyapunov的第2步和第3步，结合$h = h_k$以及乘以$2h_k$，得到
$$ 2h_k t_{k-1}^2 v_k - 2h_k t_k^2 v_{k+1} \ge \lVert u_{k+1} \rVert^2 - \lVert u_k \rVert^2 . $$
要得到$E_{k+1} \le E_k$，需要$2h_k t_{k-1}^2 v_k \le 2h_{k-1} t_{k-1}^2 v_k$，即$h_k \le h_{k-1}$。这正是步骤不能增加的地方。如果$h_k$大于$h_{k-1}$，则$v_k$在能量中的权重会跃升，能量就会增加。第一步仍得到$E_1 = 2h_0 v_1 + \lVert x_1 - x^* \rVert^2 \le \lVert x_0 - x^* \rVert^2$。
3. 由$2h_{k-1} t_{k-1}^2 v_k \le \lVert x_0 - x^* \rVert^2$，结合$h_{k-1} \ge 1/(2L)$和$t_{k-1} \ge (k + 1)/2$，
$$ f(x_k) - f^* \le \frac{\lVert x_0 - x^* \rVert^2}{2 h_{k-1} t_{k-1}^2} \le \frac{4L \lVert x_0 - x^* \rVert^2}{(k + 1)^2} , $$
两次的@thm:nest-convex-rate界限。每一步至少测试一个试值点。每次额外测试都将步长减半，且所有步骤始终高于$1/(2L)$，因此整个运行过程中额外测试的次数最多为$\log_2(2L h_{-1})$。该方法每次消耗一个梯度和大约一个函数值。
:::

::: solution exr:nest-polyak-1964
1. 该方法为$(x_{k+1}, x_k) = \Psi(x_k, x_{k-1})$，其中$\Psi(x, x') = \bigl( x - \alpha\nabla f(x) + \beta(x - x'), x \bigr)$。由于$f$二阶连续可微，$\Psi$在$(x^*, x^*)$附近连续可微，并保持该点不动，它在该点的导数为
$$ T = \begin{pmatrix} (1 + \beta) I - \alpha H & -\beta I \\ I & 0 \end{pmatrix} , \qquad H = \nabla^2 f(x^*) , $$
这是二次型的矩阵@eq:nest-pair，其中$A = H$。
2. 由@thm:nest-heavy-ball-quadratic，得$\rho(T) = r$。设$\varepsilon > 0$与$\rho' = r + \varepsilon/2$。由格尔福特公式，存在$K$满足$\lVert T^K \rVert \le \rho'^K$。范数$\lVert w \rVert_* = \sum_{j=0}^{K-1} \lVert T^j w \rVert / \rho'^j$满足$\lVert T w \rVert_* = \rho' \bigl( \lVert w \rVert_* - \lVert w \rVert + \lVert T^K w \rVert/\rho'^K \bigr) \le \rho' \lVert w \rVert_*$。记$w = (x, x') - (x^*, x^*)$。由导数的定义，有$\Psi(x, x') - (x^*, x^*) = T w + o(\lVert w \rVert)$。因此存在$\delta > 0$，当$\lVert w \rVert_* \le \delta$时，满足$\lVert \Psi(x, x') - (x^*, x^*) \rVert_* \le (r + \varepsilon) \lVert w \rVert_*$。该球映射到自身，且从其中起点出发的迭代满足$\lVert w_k \rVert_* \le (r + \varepsilon)^k \lVert w_0 \rVert_*$。由于$\mathbb{R}^{2n}$上的所有范数等价，故有$\lVert x_k - x^* \rVert \le C (r + \varepsilon)^k$。
3. 取$\alpha = h^2$得$h = 2/(\sqrt L + \sqrt\mu)$，且$1 - \beta = 4\sqrt{L\mu}/(\sqrt L + \sqrt\mu)^2$。所以
$$ a = \frac{1 - \beta}{h} = \frac{2\sqrt{L\mu}}{\sqrt L + \sqrt\mu} = 2\sqrt\mu \cdot \frac{\sqrt\kappa}{\sqrt\kappa + 1} . $$
运动 $\ddot x + a\dot x + \mu x = 0$ 的指数为 $s = \bigl( -a \pm \sqrt{a^2 - 4\mu} \bigr)/2$。对于 $a \le 2\sqrt\mu$，其实部是 $-a/2$，而对于 $a > 2\sqrt\mu$，较慢的那个大于 $-\sqrt\mu$。因此，临界摩擦 $a = 2\sqrt\mu$ 导致最快衰减，$e^{-\sqrt\mu \, t}$。最优参数几乎采用这种摩擦，略小一个因子 $\sqrt\kappa/(\sqrt\kappa + 1)$。每步的衰减约为 $e^{-\sqrt\mu \, h} \approx 1 - 2/\sqrt\kappa$，衰减因子为 $r$。
:::

::: solution exr:nest-counts-kappa
步数来自@sec:nest-strong（`TestCountsKappa`）：

| $\kappa$ | 梯度下降法 | 与$\kappa$之比 | @alg:nest-agd-strong | 与$\sqrt\kappa$之比 |
| --- | --- | --- | --- | --- |
| $10$ | $63$ | $6.30$ | $23$ | $7.27$ |
| $100$ | $653$ | $6.53$ | $84$ | $8.40$ |
| $1000$ | $6558$ | $6.558$ | $275$ | $8.70$ |
| $10^4$ | $65609$ | $6.561$ | $880$ | $8.80$ |

对两种方法，坐标$y$在一步之后都为$0$，如@exr:nest-one-variable所示，因此计数由坐标$x$得出。梯度下降法给出$f(x_k) = \frac12 (1 - 1/\kappa)^{2k}$，所以计数约为$\kappa \log(5 \cdot 10^5)/2 = 6.561\kappa$。Nesterov方法给出$f(x_k) = \frac12 (1 + k/s)^2 (1 - 1/s)^{2k}$，其中$s = \sqrt\kappa$。当$k = cs$且$s$很大时，这约为$\frac12 (1 + c)^2 e^{-2c}$，并在$c - \log(1 + c) = 6.561$时达到$10^{-6}$，即$c \approx 8.85$。两个比值趋于$6.561$和$8.85$。第二个比值大于第一个，是因为有因子$(1 + k/s)^2$。
:::

::: solution exr:nest-logistic-restart
我们使用 numpy，设置`default_rng(0)`：先$A$（$1000 \times 20$），再$w_0$，然后加入噪声。之后$L = 0.3162$，岭项给出$\mu = 10^{-3}$和$\kappa \approx 316$。在极小点处，Hessian 的最小特征值为$0.0035$。五十步牛顿法得到$f^* = 0.126439$，梯度范数低于$10^{-16}$。每种方法都从$w = 0$出发运行$3000$步。使$f - f^*$保持在$\varepsilon$以下的步数是：

| $\varepsilon$ | 梯度下降 | @eq:nest-agd | 重启 |
| --- | --- | --- | --- |
| $10^{-4}$ | $217$ | $50$ | $26$ |
| $10^{-8}$ | $625$ | $373$ | $62$ |
| $10^{-12}$ | $1037$ | $940$ | $106$ |

在$k = 100$处，间隙为$1.8 \cdot 10^{-3}$、$8.9 \cdot 10^{-6}$和$3.0 \cdot 10^{-14}$。朴素方法在$k = 59$处达到$1.65 \cdot 10^{-9}$，但随后在$k = 72$处间隙升至$3.6 \cdot 10^{-5}$。其值在$3000$步中有$878$步上升。其动量趋于$1$，因此在接近最小值点处，当$f$强凸时，其行为如同摩擦过小的质量块，发生振荡。这使得保持在$\varepsilon$以下的计数远大于首次低于它的时刻（当$10^{-8}$时首次低于，计数为$59$；当$10^{-12}$时，计数为$327$）。当$f$上升时，重启会重置$t = 1$和$y = x$。如同@sec:nest-restart，$k$记录了$f$上升的步数。它首次在步数$k = 28$、$64$和$100$处重启，此时$f(x_{k+1}) - f^*$的间隙分别为$6.2 \cdot 10^{-6}$、$2.5 \cdot 10^{-9}$和$1.1 \cdot 10^{-12}$：每$36$步约三位数字。后续重启发生在接近舍入水平$10^{-15}$处。梯度下降法每$100$步约获得一位数字。重启无需知道$\mu$就能达到线性速率。
:::

::: solution exr:nest-lean-t-sequence
设 $s = \sqrt{1 + 4t^2}$。则由 `Real.sq_sqrt`得 $s^2 = 1 + 4t^2$，因为 $1 + 4t^2 \ge 0$，且左边为 $(s^2 - 1)/4 = t^2$。`nlinarith`由假设 $s^2 = 1 + 4t^2$推出该结论。

```lean
import Mathlib

theorem nest_t_sequence (t : ℝ) :
    ((1 + Real.sqrt (1 + 4 * t ^ 2)) / 2) ^ 2
      - (1 + Real.sqrt (1 + 4 * t ^ 2)) / 2 = t ^ 2 := by
  have h := Real.sq_sqrt (show (0 : ℝ) ≤ 1 + 4 * t ^ 2 by positivity)
  nlinarith [h]
```
:::
