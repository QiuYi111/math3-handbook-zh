---
title: 答案与解法
---

## 自我检测

::: answer chk:gdes-descent
梯度是$\nabla f(x, y) = (2x, 4y)$，所以$\nabla f(1, 1) = (2, 4)$和$\langle (2, 4), (1, -1) \rangle = -2 < 0$。因此$d$是下降方向。黑塞矩阵是$\operatorname{diag}(2, 4)$，所以$L = 4$。由@prop:gdes-one-step，当$0 < t < 2/L = \frac12$时$f$下降，最佳保证在$t = 1/L = \frac14$处，下降量至少为$\lVert \nabla f \rVert^2 / (2L) = 20/8 = 2.5$。事实上，步进使点从$(1, 1)$变到$(1, 1) - \frac14 (2, 4) = (\frac12, 0)$，$f$从$3$降到$\frac14$，下降了$2.75$。
:::

::: answer chk:gdes-convex
该定理给出$f(x_k) - f^* \le L \lVert x_0 - x^* \rVert^2 / (2k) = 2 \cdot 9 / (2k) = 9/k$。这至多为$10^{-2}$，对于$k \ge 900$而言。由@prop:gdes-monotone-distance可知，距离$\lVert x_k - x^* \rVert$永不增长，因此所有迭代点位于以$x^*$为中心、半径为$3$的闭球内。对于其他任意极小值点，同样以自身的距离作为半径，上述论证也成立。
:::

::: answer chk:gdes-strong
黑塞矩阵在每一点都是$\begin{pmatrix} 4 & 2 \\ 2 & 4 \end{pmatrix}$，其特征值为$2$和$6$。因此$\mu = 2$，$L = 6$和$\kappa = 3$。根据@prop:gdes-optimal-step，最佳固定步长是$2/(\mu + L) = \frac14$，每一步距离缩小为原来的$(\kappa - 1)/(\kappa + 1) = \frac12$倍。由于$2^{-20} < 10^{-6} < 2^{-19}$，二十步使距离缩小为原来的$10^{-6}$倍。@cor:gdes-iteration-count的第3部分给出界$2 \log 10^6 \approx 27.6$，所以需要$28$步，略多一些。
:::

::: answer chk:gdes-least-squares
$A$的奇异值为$2$和$\frac12$，因此$L = 4$、$\mu = \frac14$和$\kappa = 16$是$\kappa(A) = 4$的平方。最小化器为$A^{-1} b = (1, 2)$。在$t = \frac14$条件下，滤波因子为$1 - (1 - \frac14 \cdot 4)^k = 1$，对应于$k \ge 1$和$1 - (1 - \frac14 \cdot \frac14)^k = 1 - (\frac{15}{16})^k$。所以$x_k = \big( 1, \, 2 (1 - (\frac{15}{16})^k) \big)$适用于$k \ge 1$：第一个坐标一步后精确。第二个坐标在$(\frac{15}{16})^k \le \frac12$时至少为$1$，即$k \ge \log 2 / \log \frac{16}{15} \approx 10.7$，因此在$11$步之后。
:::

::: answer chk:gdes-line-search
这里$g = f'(1) = 2$且$\lVert g \rVert^2 = 4$。试探步长$t = 1$得到$f(1 - 2) = 1$，大于$1 - \frac12 \cdot 1 \cdot 4 = -1$，因此被拒绝。试探步长$t = \frac12$得到$f(0) = 0 \le 1 - \frac12 \cdot \frac12 \cdot 4 = 0$，因此被接受，且$x_1 = 0$即极小点。取$L = 2$时，界为$\min(t_0, 2\beta(1 - c)/L) = \min(1, \frac14) = \frac14$，被接受的步长$\frac12$高于它。步长$\frac12$也是该命题第1部分所保证的最大步长$2(1 - c)/L$。
:::

::: answer chk:gdes-projected
函数在$C$上递增，因为它的极小点$-1$在$C$之外，所以函数在$C$上的极小点是$x^* = 0$，此处$f'(0) = 1 \ne 0$。条件@eq:kkt-variational成立：对所有$y \ge 0$，都有$f'(0) (y - 0) \ge 0$。在$x = 0$处，$P_C(0 - 1) = 0$，所以$G_1(0) = 0$成立，尽管$f'(0) = 1$。在$x = 2$处，$f'(2) = 3$且$P_C(2 - 3) = 0$，所以$G_1(2) = 2 < 3 = f'(2)$。一次投影步就从$2$到$x^*$，两种情形下都有$\lvert G_1(x) \rvert \le \lvert f'(x) \rvert$。
:::

::: answer chk:gdes-practice
这里$\mu = 1$且$L = 100$。由@eq:gdes-stop-bounds，该检验保证$f(x_k) - f^* \le \frac12 (10^{-3})^2 = 5 \cdot 10^{-7}$和$\lVert x_k - x^* \rVert \le 10^{-3}$。黑塞矩阵是$\mathrm{diag}(1, 100)$，因此Jacobi缩放是$D = \mathrm{diag}(1, \frac{1}{10})$，且$DAD = I$。令$x = Dz$，即$z = (x, 10y)$，缩放后的函数是$h(z) = \frac12 (z_1^2 + z_2^2)$，其$\kappa = 1$。取$t = 1$的梯度下降法把每个$z$映到$z - z = 0$，所以一步就达到最小值。在变量$x$中，这就是@eq:gdes-scaled：$x - DD^{\mathsf T} \nabla f(x) = (x - x, \, y - 100y/100) = 0$。
:::

::: answer chk:gdes-link-c1
记$A = 0.1 I + 0.9 \, \mathbf{1} \mathbf{1}^{\mathsf T}$。向量$\mathbf{1}$是特征值为$0.1 + 0.9 \cdot 3 = 2.8$的特征向量，且每个与$\mathbf{1}$正交的向量都是特征值为$0.1$的特征向量。所有特征值都为正，所以$A$正定。$A$的对角线是$I$，所以$\mathrm{diag}(A)^{-1} A = A$，其特征值为$2.8$、$0.1$和$0.1$。最大特征值高于$2$，所以Jacobi迭代的迭代矩阵$I - A$有特征值$-1.8$。对任何初值，只要其误差在$\mathbf{1}$方向上的分量非零，迭代就发散。用本章的话说，步长$t = 1$大于$2/L = 2/2.8$。由@prop:itm-gauss-seidel-spd，Gauss-Seidel迭代对每个初值都收敛，因为$A$是对称正定的。
:::

## 练习题

::: solution exr:gdes-one-step
梯度是$\nabla f = (2x, 8y)$，在$(1, 1)$处为$(2, 8)$。该步得到$(1 - 0.2, \, 1 - 0.8) = (0.8, 0.2)$，$f$从$5$下降到$0.64 + 0.16 = 0.8$。黑塞矩阵为$\mathrm{diag}(2, 8)$，因此$L = 8$。@prop:gdes-one-step给出的界是$5 - 0.1 \, (1 - 0.4) \cdot 68 = 0.92$，确实有$0.8 \le 0.92$。取$g = (2, 8)$且黑塞矩阵为$H$时，精确线搜索给出$t = g^{\mathsf T} g / g^{\mathsf T} H g = 68/520 = 17/130 \approx 0.131$。它达到$f = 5 - 68^2/(2 \cdot 520) = 36/65 \approx 0.554$。
:::

::: solution exr:gdes-largest-step
梯度是$(x, 10y)$，所以$x_k = (1 - t)^k x_0$和$y_k = (1 - 10t)^k y_0$。对任意初值，两者都趋于$0$，当且仅当$\lvert 1 - t \rvert < 1$且$\lvert 1 - 10t \rvert < 1$，即$0 < t < 0.2 = 2/L$。取$t = 0.2$时，第一个坐标趋于$0$，但$y_k = (-1)^k y_0$在$y_0$和$-y_0$之间跳跃，且$f(x_k) \to 5 y_0^2$。从$(10, 1)$出发，函数值趋于$5$，如@fig:gdes-step-sizes所示。当$y_0 = 0$时，只有因子$1 - t$起作用，且每个$t \in (0, 2)$都收敛。
:::

::: solution exr:gdes-ls-constant
这里
$$ A^{\mathsf T} A = \begin{pmatrix} 1 & 1 \\ 1 & 2 \end{pmatrix} , $$
上式的迹为$3$，行列式为$1$，所以其特征值为$(3 \pm \sqrt5)/2 = \varphi^{\pm 2}$。由@prop:gdes-least-squares-constants，$L = \varphi^2 \approx 2.618$，$\mu = \varphi^{-2} \approx 0.382$，$\kappa = \varphi^4 \approx 6.854$。$A$的奇异值为$\varphi$和$\varphi^{-1}$，所以$\kappa(A) = \varphi^2$且$\kappa = \kappa(A)^2$。
:::

::: solution exr:gdes-quadratic-steps
由于 $b = A x^*$，梯度为 $\nabla f(x) = A(x - x^*)$，且 $x_{k+1} - x^* = x_k - x^* - tA(x_k - x^*) = (I - tA)(x_k - x^*)$。归纳法得到该公式。将 $x_0 - x^* = \sum_i c_i v_i$用特征向量组成的正交归一基底 $v_i$表示。然后
$$ x_k - x^* = \sum_{i=1}^n (1 - t\lambda_i)^k c_i v_i . $$
这在所有$c$情况下趋于$0$，当且仅当$\lvert 1 - t \lambda_i \rvert < 1$对所有$i$成立，即$0 < t\lambda_i < 2$。由于$0 < \lambda_i \le L$，这意味着$0 < t < 2/L$。若$t > 2/L$，则$1 - tL < -1$。当$x_0 - x^*$沿$L$的一个单位特征向量具有非零分量$c$时，范数$\lVert x_k - x^* \rVert \ge \lvert 1 - tL \rvert^k \lvert c \rvert$趋于$\infty$。
:::

::: solution exr:gdes-optimal-step
1. 设 $t_0 = 2/(\mu + L)$。对于 $0 < t \le t_0$，我们有 $t \le 1/\mu$，且 $1 - t\mu \ge 1 - tL$ 和 $1 - t\mu \ge tL - 1$。因此 $q(t) = 1 - t\mu$，它在减小。对于 $t \ge t_0$，相同的比较得到 $q(t) = tL - 1$，它在增加。所以 $q$ 在 $t_0$ 处取得最小值，其值为 $q(t_0) = 1 - 2\mu/(\mu + L) = (L - \mu)/(L + \mu) = (\kappa - 1)/(\kappa + 1)$。
2. 使用@exr:gdes-quadratic-steps和$q = q(t_0)$的记号，@prop:itm-quadratic给出
$$ f(x_k) - f^* = \frac12 \sum_i \lambda_i c_i^2 (1 - t_0 \lambda_i)^{2k} \le q^{2k} \cdot \frac12 \sum_i \lambda_i c_i^2 = q^{2k} \bigl( f(x_0) - f^* \bigr) . $$
3. 对于容差$\varepsilon$，计数约为$\log(1/\varepsilon) / \bigl( -2 \log(1 - 1/\kappa) \bigr)$和$\log(1/\varepsilon) / \bigl( 2 \log \frac{\kappa + 1}{\kappa - 1} \bigr)$。由于$\kappa \to \infty$、$-\log(1 - 1/\kappa) \sim 1/\kappa$和$\log \frac{\kappa + 1}{\kappa - 1} \sim 2/\kappa$，因此比值趋近于$2$。对于$\kappa = 10$，对数之比为$\log(11/9) / \log(10/9) \approx 1.90$，接近$52/28 \approx 1.86$。
:::

::: solution exr:gdes-exact-worst
这里$A = \mathrm{diag}(1, \kappa)$和$g = \nabla f(\kappa, 1) = (\kappa, \kappa)$。精确步骤是
$$ t = \frac{g^{\mathsf T} g}{g^{\mathsf T} A g} = \frac{2\kappa^2}{\kappa^2 + \kappa^3} = \frac{2}{\kappa + 1} . $$
然后 $x_1 = \bigl( \kappa - \frac{2\kappa}{\kappa + 1}, \, 1 - \frac{2\kappa}{\kappa + 1} \bigr) = \frac{\kappa - 1}{\kappa + 1} (\kappa, -1)$。映射 $(x, y) \mapsto (x, -y)$保持 $f$不变，且 $f$是度为 $2$的齐次函数。因此从 $(\kappa, -1)$的步骤是第一步的镜像，且得到 $x_k = q^k (\kappa, (-1)^k)$与 $q = (\kappa - 1)/(\kappa + 1)$。故有 $f(x_k) = q^{2k} f(x_0)$，结合 $f^* = 0$：每一步都达到 @prop:gdes-exact-line-search的上界。由 $(1, 0)$知梯度为 $(1, 0)$，步长为 $t = 1$，且 $x_1 = 0$。由 $(0, 1)$知梯度为 $(0, \kappa)$，步长为 $\kappa^2/\kappa^3 = 1/\kappa$，再次得到 $x_1 = 0$。在两种情况下，梯度都是 $A$的特征向量。
:::

::: solution exr:gdes-box-two-steps
梯度为$(x - 2, \, 4(y + \frac12))$，Hessian 矩阵为$\mathrm{diag}(1, 4)$，因此$L = 4$，而$t = \frac14$。向盒状区域投影时，每个坐标都会被截断到$[0, 1]$。

| $k$ | $x_k$ | $\nabla f(x_k)$ | $x_k - t \nabla f(x_k)$ | $f(x_k)$ |
| --- | --- | --- | --- | --- |
| $0$ | $(0, 1)$ | $(-2, 6)$ | $(0.5, -0.5)$ | $6.5$ |
| $1$ | $(0.5, 0)$ | $(-1.5, 2)$ | $(0.875, -0.5)$ | $1.625$ |
| $2$ | $(0.875, 0)$ | $(-1.125, 2)$ | $(1.15625, -0.5)$ | $1.1328$ |

第三次投影给出$x_3 = (1, 0)$，此时$f = 1$。在$x^* = (1, 0)$处，梯度为$(-1, 2)$，且$x^* - t \nabla f(x^*) = (1.25, -0.5)$投影后回到$(1, 0)$。所以$G_t(x^*) = 0$，且由@exr:gdes-mapping-zero知$x^*$是最小值点。在该点，负梯度在两个起作用的边界上都指向区域外，这正是@eq:kkt-variational所要求的。
:::

::: solution exr:gdes-mapping-zero
1. $G_t(x) = 0$即$x = P_C(y)$，其中$y = x - t \nabla f(x)$。由@thm:cvxs-projection的第 2 部分，点$x \in C$是$P_C(y)$，当且仅当对一切$z \in C$都有$\langle y - x, z - x \rangle \le 0$。这里$y - x = -t \nabla f(x)$且$t > 0$，所以条件写成：对一切$z \in C$有$\langle \nabla f(x), z - x \rangle \ge 0$。这就是@eq:kkt-variational。由@thm:kkt-variational的第 2、3 部分，它成立当且仅当$x$在$C$上使凸函数$f$最小。答案与$t$无关。
2. 由于 $x \in C$，我们有 $x = P_C(x)$。所以 $t G_t(x) = P_C(x) - P_C(x - t \nabla f(x))$，而 @prop:cvxs-nonexpansive给出 $t \lVert G_t(x) \rVert \le \lVert t \nabla f(x) \rVert$。
:::

::: solution exr:gdes-pl-nonconvex
1. $f''(x) = 2 + 6 \cos 2x$的值在$[-4, 8]$中，且$f''(\pi/2) = -4 < 0$，所以$f$不是凸函数。由于$\lvert f'' \rvert \le 8$，中值定理表明$f'$是$8$-Lipschitz 的。令$s = 2x$，则$f'(x) = s + 3 \sin s$。对$0 < s \le \pi$，有$-3 \sin s \le 0 < s$；对$s > \pi$，有$\lvert 3 \sin s \rvert \le 3 < s$。所以当$x > 0$时$f'(x) > 0$，当$x < 0$时$f'(x) < 0$，因为$f'$是奇函数。唯一的临界点是$0$，其值为$f(0) = 0 = f^*$，因为$f \ge x^2$。
2. 设$r(x) = f'(x)^2 / (2 f(x))$，其中$x \ne 0$。由第 1 部分，它连续且为正。在$0$附近，$f'(x) = 8x + O(x^3)$且$f(x) = 4x^2 + O(x^4)$，所以$r(x) \to 8$。当$\lvert x \rvert \to \infty$时，$f'(x) \sim 2x$且$f(x) \sim x^2$，所以$r(x) \to 2$。在$\mathbb{R} \setminus \{0\}$上取值的连续正函数，在$0$和$\pm\infty$处的极限都为正，所以它的下确界$\mu$为正，从而@eq:cvxf-pl成立。在细网格上计算得到最小值$r \approx 0.1755$，在$x \approx \pm 2.20$处取得，因此$\mu = 0.175$可行。
3. @thm:gdes-strong-rate的证明只用到@eq:cvxf-sufficient-decrease（它需要$L$-光滑性）和@eq:cvxf-pl。这两条在这里都成立，所以$f(x_{k+1}) - f^* \le f(x_k) - f^* - \frac{1}{16} f'(x_k)^2 \le (1 - \mu/8) \bigl( f(x_k) - f^* \bigr)$。因此$f(x_k) \le (1 - 0.175/8)^k f(x_0) \approx 0.978^k f(x_0)$，而$\lvert x_k \rvert \le \sqrt{f(x_k)}$也线性地趋于$0$。实际运行时收敛更快。从$x_0 = 3$出发，最初几步使$f$缓慢下降，从$9.06$依次降到$7.05$、$6.71$和$6.39$。在$0$附近，$f''(0) = 8 = L$，所以步长$1/8$接近那里的牛顿步，且$\lvert x_{10} \rvert < 10^{-17}$。
:::

::: solution exr:gdes-convex-rate-proof
$g_j = \nabla f(x_j)$。由于$Lt \le 1$，@prop:gdes-one-step得出$f(x_{j+1}) \le f(x_j) - t(1 - Lt/2) \lVert g_j \rVert^2 \le f(x_j) - \frac{t}{2} \lVert g_j \rVert^2$。特别地，数值不会增加。凸性，结合@eq:cvxf-first-order与$y = x^*$，得到$f(x_j) \le f^* + \langle g_j, x_j - x^* \rangle$。所以
$$ f(x_{j+1}) \le f^* + \langle g_j, x_j - x^* \rangle - \frac{t}{2} \lVert g_j \rVert^2 = f^* + \frac{1}{2t} \bigl( \lVert x_j - x^* \rVert^2 - \lVert x_j - x^* - t g_j \rVert^2 \bigr) , $$
把平方展开即得。由于$x_j - t g_j = x_{j+1}$，这就是单步不等式。对$j = 0, \dots, k-1$求和。右边逐项相消：
$$ \sum_{j=1}^{k} \bigl( f(x_j) - f^* \bigr) \le \frac{1}{2t} \bigl( \lVert x_0 - x^* \rVert^2 - \lVert x_k - x^* \rVert^2 \bigr) \le \frac{\lVert x_0 - x^* \rVert^2}{2t} . $$
数值并未增加，因此左边至少为 $k \bigl( f(x_k) - f^* \bigr)$。结合 $t = 1/L$，可得 @thm:gdes-convex-rate。
:::

::: solution exr:gdes-strong-rate-proof
设 $t = 2/(\mu + L)$、$x^+ = x - t \nabla f(x)$ 和 $g = \nabla f(x) - \nabla f(x^*) = \nabla f(x)$。则
$$ \lVert x^+ - x^* \rVert^2 = \lVert x - x^* \rVert^2 - 2t \langle g, x - x^* \rangle + t^2 \lVert g \rVert^2 . $$
在给定不等式中取$y = x^*$可控制中间项，并且
$$ \lVert x^+ - x^* \rVert^2 \le \Bigl( 1 - \frac{2t\mu L}{\mu + L} \Bigr) \lVert x - x^* \rVert^2 + t \Bigl( t - \frac{2}{\mu + L} \Bigr) \lVert g \rVert^2 . $$
最后一项为$0$：对于我们的$t$，有$1 - 4\mu L/(\mu + L)^2 = \bigl( (L - \mu)/(L + \mu) \bigr)^2$。所以$\lVert x^+ - x^* \rVert \le \frac{\kappa - 1}{\kappa + 1} \lVert x - x^* \rVert$，由归纳法得证。只用了一阶导数。
:::

::: solution exr:gdes-backtracking-proof
$g_j = \nabla f(x_j)$。由@thm:gdes-backtracking可知，每一步被接受的步长都有$t_j \ge t_{\min}$，且满足$c = \frac12$的Armijo条件可得$f(x_{j+1}) \le f(x_j) - \frac{t_j}{2} \lVert g_j \rVert^2$。因此函数值不会增加。如同@exr:gdes-convex-rate-proof所示，凸性给出
$$ f(x_{j+1}) - f^* \le \frac{1}{2 t_j} D_j , \qquad D_j = \lVert x_j - x^* \rVert^2 - \lVert x_{j+1} - x^* \rVert^2 . $$
这一步使用了Armijo条件，而非$t_j \le 1/L$。左边至少为$0$，所以$D_j \ge 0$。然后$t_j \ge t_{\min}$得出$\frac{1}{2t_j} D_j \le \frac{1}{2 t_{\min}} D_j$。现在$D_j$前面的因子对所有$j$都相同，而$D_j$的和构成望远镜和，化为$\lVert x_0 - x^* \rVert^2 - \lVert x_k - x^* \rVert^2$。如前所述，$k \bigl( f(x_k) - f^* \bigr) \le \lVert x_0 - x^* \rVert^2 / (2 t_{\min})$。
:::

::: solution exr:gdes-projected-rate-proof
1. 记$g = \nabla f(x)$，并令$y = x - tg$，于是$x^+ = P_C(y) = x - tG$。下面有三个不等式。下降引理@eq:cvxf-descent给出$f(x^+) \le f(x) + \langle g, x^+ - x \rangle + \frac{L}{2} \lVert x^+ - x \rVert^2$。强凸性@eq:cvxf-strong-lower给出$f(x) \le f(z) + \langle g, x - z \rangle - \frac{\mu}{2} \lVert x - z \rVert^2$。@thm:cvxs-projection的第 2 部分给出$\langle y - x^+, z - x^+ \rangle \le 0$。由于$y - x^+ = t(G - g)$，最后一个不等式就是$\langle g, x^+ - z \rangle \le \langle G, x^+ - z \rangle$。把前两个相加：
$$ f(x^+) \le f(z) + \langle g, x^+ - z \rangle + \frac{L}{2} \lVert x^+ - x \rVert^2 - \frac{\mu}{2} \lVert x - z \rVert^2 \le f(z) + \langle G, x^+ - z \rangle + \frac{L t^2}{2} \lVert G \rVert^2 - \frac{\mu}{2} \lVert x - z \rVert^2 . $$
现在 $\langle G, x^+ - z \rangle = \langle G, x - z \rangle - t \lVert G \rVert^2$ 和 $L t^2 / 2 = t/2$。这证明了结论。结合 $\mu = 0$ 得到 @prop:gdes-gradient-mapping。
2. 取$x = x_k$和$z = x^*$。由于$f(x_{k+1}) \ge f^*$，
$$ 0 \le \langle G, x_k - x^* \rangle - \frac{t}{2} \lVert G \rVert^2 - \frac{\mu}{2} \lVert x_k - x^* \rVert^2 = \frac{1}{2t} \bigl( \lVert x_k - x^* \rVert^2 - \lVert x_{k+1} - x^* \rVert^2 \bigr) - \frac{\mu}{2} \lVert x_k - x^* \rVert^2 , $$
用与@exr:gdes-convex-rate-proof相同的展开式。两边乘以$2t$：$\lVert x_{k+1} - x^* \rVert^2 \le (1 - \mu t) \lVert x_k - x^* \rVert^2 = (1 - \mu/L) \lVert x_k - x^* \rVert^2$。
:::

::: solution exr:gdes-cauchy
1. 线性部分$u - \theta \lVert \nabla u \rVert^2$在$\theta = u / \lVert \nabla u \rVert^2$时为零。若某点满足$\nabla u = 0$，公式中会除以零，方法就停止了。这样的点可以有$u > 0$：这时它是$u$的临界点，却不满足任何方程。对$\mathbb{R}$上的$F(x) = x^2 + 1$，$u = (x^2 + 1)^2$满足$u'(0) = 0$和$u(0) = 1$。对平方和做梯度下降，可能停在$u$的某个局部极小点，而该点并不是解。
2. 这里$u = (x^2 - 2)^2$，且$u' = 4x(x^2 - 2)$，所以$\theta u' = u/u' = (x^2 - 2)/(4x)$。这一步是$x - (x^2 - 2)/(4x)$，而求解$x^2 - 2 = 0$的牛顿法一步是$x - (x^2 - 2)/(2x)$。该映射为$g(x) = 3x/4 + 1/(2x)$，并且
$$ g(x) - \sqrt2 = \frac{(x - \sqrt2)(3x - \sqrt2)}{4x} . $$
对$x > 0$，由均值不等式得$g(x) \ge 2\sqrt{3/8} = \sqrt{3/2}$。所以对$k \ge 1$有$x_k \ge \sqrt{3/2}$。对这样的$x$，比值$(3x - \sqrt2)/(4x) = \frac34 - \sqrt2/(4x)$落在$(0.46, 0.75)$内。因此$\lvert x_{k+1} - \sqrt2 \rvert \le 0.75 \lvert x_k - \sqrt2 \rvert$，迭代收敛到$\sqrt2$，且比值趋于$\frac34 - \frac14 = \frac12$。
3. $\nabla u = 2M^{\mathsf T}(Mx - c)$且$\nabla^2 u = 2 M^{\mathsf T} M$。因此，如@prop:gdes-least-squares-constants所述，$L = 2\sigma_{\max}(M)^2$、$\mu = 2\sigma_{\min}(M)^2$且$\kappa = \kappa(M)^2$。沿同一条射线，精确线搜索使$u$的下降至少和取步长$1/L$时一样多。所以@thm:gdes-strong-rate的界成立，即$u(x_k) \le (1 - 1/\kappa(M)^2)^k u(x_0)$，因为$u^* = 0$。当$M$病态时，该方法会因$\kappa(M)$的平方而变慢。
:::

::: solution exr:gdes-armijo-rule
1. 对于$t \le 1/L$，@prop:gdes-one-step给出$f(x_k - t g_k) \le f(x_k) - t(1 - Lt/2) \lVert g_k \rVert^2 \le f(x_k) - \frac{t}{2} \lVert g_k \rVert^2$，因此条件成立。试验将步长减半，所以第一个被接受的步长要么是$t_0$，要么大于一个失败的步长的一半，而一个失败的步长大于$1/L$。因此$t_k \ge \min(t_0, 1/(2L))$。仅有有限次减半能使$t_0$低于$1/L$。
2. 由$t_{\min} = \min(t_0, 1/(2L))$可知，条件给出$f(x_{k+1}) \le f(x_k) - \frac{t_{\min}}{2} \lVert g_k \rVert^2$。对$k = 0, \dots, N - 1$求和：$\frac{t_{\min}}{2} \sum_{k<N} \lVert g_k \rVert^2 \le f(x_0) - f(x_N) \le f(x_0) - \inf f$。因此级数收敛，且$g_k \to 0$。若$x_{k_j} \to \bar x$，则$\nabla f(\bar x) = \lim_j g_{k_j} = 0$，因为$\nabla f$连续。
3. 数值不增加，所以所有$x_k$都位于有界集合$\{ f \le f(x_0) \}$中。每个子列都有一个更进一步的子列收敛，且由第2部分，其极限点是临界点。对于凸函数$f$，临界点就是极小值点，因此极限是$x^*$。一个有界序列，如果它的所有收敛子列都以$x^*$为极限，那么它就收敛到$x^*$。
:::

::: solution exr:gdes-step-counts
由$(1, 1)$，$f(x_0) - f^* = (1 + \kappa)/2$。步长取$1/L$时，第一步消去$y$，且$f(x_k) = \frac12 (1 - 1/\kappa)^{2k}$。步长取$2/(\mu + L)$时，两个坐标都乘以$\pm q$，其中$q = (\kappa - 1)/(\kappa + 1)$，且$f(x_k) = q^{2k} (1 + \kappa)/2$。$f < 10^{-6}$的计数，以及含自然对数的界$\kappa \log \bigl( (f(x_0) - f^*)/\varepsilon \bigr)$：

| $\kappa$ | 步长 $1/L$ | 步长 $2/(\mu + L)$ | 界 |
| --- | --- | --- | --- |
| $10$ | $63$ | $39$ | $156$ |
| $100$ | $653$ | $444$ | $1774$ |
| $1000$ | $6558$ | $5008$ | $20\,032$ |

计数$653$就是`TestFixedKappa100`的计数。该界对$f$使用因子$1 - 1/\kappa$，这对每个强凸的$L$-光滑函数都成立。在二次函数上，步长$1/L$给出因子$(1 - 1/\kappa)^2$，因此约需一半的步数，并且它一次性消去$f(x_0)$中的部分$\kappa/2$。步长$2/(\mu + L)$给出因子$q^2 \approx 1 - 4/\kappa$，是界的速率的四倍，但它从完整的$f(x_0)$开始。
:::

::: solution exr:gdes-hilbert
$H$的最大和最小奇异值分别是$1.7519$和$1.09 \cdot 10^{-13}$。噪声的相对大小为$\lVert e \rVert / \lVert H \bar x \rVert = 0.01$。使用滤波因子@eq:gdes-filter，误差$\lVert x_k - \bar x \rVert$是
$$ \begin{gathered} \sqrt{10} \approx 3.16 \ (k = 0) , \quad 1.23 \ (10) , \quad 0.542 \ (100) , \quad 0.339 \ (1000) , \\ 0.321 \ (10^4) , \quad 1.16 \ (10^5) , \quad 4.77 \ (10^6) . \end{gathered} $$
最小误差是$0.191$，在$k = 2949$处；`TestSemiconvergence`验证了相同的数值。$\sigma_i$的滤波因子在$k \sigma_i^2 / L \gg 1$之后接近$1$，在此之前接近$k \sigma_i^2 / L$。随着$k$增大，迭代先拟合$\bar x$中沿大奇异值的分量。之后到达小奇异值，在那里噪声被除以$\sigma_i$。当$k \to \infty$时，极限是最小二乘解$H^{-1} b$，其误差约为$2.9 \cdot 10^{11}$。在$k = 3000$附近停止是一种正则化，步数就是它的参数。
:::

::: solution exr:gdes-lean-step
消去分母，由于$L > 0$，分母非零，然后比较多项式。

```lean
import Mathlib

theorem descent_step (f g L : ℝ) (hL : 0 < L) :
    f - g * (g / L) + L / 2 * (g / L) ^ 2 = f - g ^ 2 / (2 * L) := by
  field_simp
  ring
```
:::
