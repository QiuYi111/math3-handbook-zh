---
title: 强凸性与线性收敛
---

本节中，$f$是强凸的，凸性模为$\mu$，且是L-光滑的，满足$0 < \mu \le L$。比值$\kappa = L / \mu \ge 1$是$f$的条件数；对二次函数，它就是 Hessian 的条件数。它恰好有一个最小值点$x^*$（@sec:cvxf-strong-smooth）。我们证明梯度下降法线性收敛，每多得到一位小数大约需要$\kappa$步。

## 线性速率

::: theorem thm:gdes-strong-rate (梯度下降的线性速率)
设$f$具有强凸性，凸性模为$\mu$，且L-光滑。采用固定步长$t = 1/L$的梯度下降法，对每个$k \ge 0$，有
$$ f(x_k) - f^* \le \Big( 1 - \frac{\mu}{L} \Big)^k \big( f(x_0) - f^* \big) $$ {#eq:gdes-strong-rate}
并且
$$ \lVert x_k - x^* \rVert^2 \le \frac{2}{\mu} \Big( 1 - \frac{\mu}{L} \Big)^k \big( f(x_0) - f^* \big) . $$
:::

::: proof
证明只有一步。由充分下降@eq:cvxf-sufficient-decrease和@eq:cvxf-pl——它表明$\lVert \nabla f(x_k) \rVert^2 \ge 2\mu (f(x_k) - f^*)$——
$$ f(x_{k+1}) - f^* \le f(x_k) - f^* - \frac{1}{2L} \lVert \nabla f(x_k) \rVert^2 \le \Big( 1 - \frac{\mu}{L} \Big) \big( f(x_k) - f^* \big) . $$
把这个式子用$k$次。至于距离，在点$x^*$处取@eq:cvxf-strong-lower（此处$\nabla f(x^*) = 0$），得到$f(x_k) - f^* \ge \frac{\mu}{2} \lVert x_k - x^* \rVert^2$。
:::

::: lean thm:gdes-strong-rate
:::

这一步的不等式把差距缩小为原来的$1 - 1/\kappa$，所以在$\log(f(x_k) - f^*)$对$k$的图上，这个界是一条斜率为$\log(1 - 1/\kappa)$的直线。

证明中只是通过@eq:cvxf-pl使用了强凸性。因此同样的推导对每个L-光滑且满足@eq:cvxf-pl的函数都给出线性速率，不论是否凸，正如 Polyak 所观察到的 [@polyak1963]。这就是 [Polyak-Łojasiewicz 不等式]{.idx}；@exr:gdes-pl-nonconvex给出了一个例子。

@fig:gdes-linear展示了山谷@eq:gdes-valley上的速率。取$t = 1/L = 1/\kappa$时，映射@eq:gdes-valley-step第一步就消去$y$，并把$x$乘以$1 - 1/\kappa$，所以差距每步缩小为原来的$(1 - 1/\kappa)^2$。下一个命题解释了为什么是平方：距离缩小为原来的$1 - 1/\kappa$，而二次函数的差距是距离的平方。

::: figure fig:gdes-linear {fig=c4-gdes-linear width=0.8}
取$t = 1/L$的梯度下降法在$\frac12 (x^2 + \kappa y^2)$上从$(1, 1)$出发，差距$f(x_k) - f^*$对$\kappa = 10$、$100$和$1000$的对数图，从$k = 1$开始。三条直线的斜率分别为每步$2 \log_{10}(1 - 1/\kappa)$、约$-0.092$、$-0.0087$和$-0.00087$。条件数增到十倍，每多得到一位数字所需的步数也大约增至十倍。对于$\kappa = 100$，当$k = 653$时差距降到$10^{-6}$以下。
:::

## 一步就是一个压缩映射

对$C^2$类的函数，梯度下降的一步是$\mathbb{R}^n$上的压缩映射，而 Banach 不动点定理（@thm:cmap-banach）给出了距离的收敛速率。

::: proposition prop:gdes-contraction (梯度下降的一步是压缩映射) {lean="none: Mathlib has no Hessian bounds for functions of several variables"}
设$f$属于$C^2$类，对所有$x$有$\mu I \preceq \nabla^2 f(x) \preceq L I$，其中$0 < \mu \le L$。对$t > 0$，令$T(x) = x - t \nabla f(x)$。那么$T$是 Lipschitz 的，常数为
$$ q(t) = \max \big( \lvert 1 - t\mu \rvert , \lvert 1 - tL \rvert \big) . $$ {#eq:gdes-contraction-factor}
当$0 < t < 2/L$时有$q(t) < 1$，而步长为$t$的梯度下降法的迭代满足
$$ \lVert x_k - x^* \rVert \le q(t)^k \lVert x_0 - x^* \rVert . $$
:::

::: proof
$T$的导数是$DT(x) = I - t \nabla^2 f(x)$。它是对称矩阵，其特征值是对应于$\nabla^2 f(x)$的特征值$\lambda$的$1 - t\lambda$，这些特征值落在$[\mu, L]$内。函数$\lambda \mapsto \lvert 1 - t\lambda \rvert$是凸函数，所以在$[\mu, L]$上它在端点处取得最大值。因此，$DT(x)$的算子范数，即最大的$\lvert 1 - t\lambda \rvert$，至多为$q(t)$。由中值不等式（@thm:mean-value-inequality）得$\lVert T(x) - T(y) \rVert \le q(t) \lVert x - y \rVert$。

当$0 < t < 2/L$时，有$-1 < 1 - tL \le 1 - t\mu < 1$，所以$q(t) < 1$。于是映射$T$是完备度量空间$\mathbb{R}^n$上的压缩映射。点$x^*$是$T$的不动点，因为$\nabla f(x^*) = 0$。所以$\lVert x_{k+1} - x^* \rVert = \lVert T(x_k) - T(x^*) \rVert \le q(t) \lVert x_k - x^* \rVert$，并将此重复$k$次。由@thm:cmap-banach可知，$x^*$是唯一的不动点，且从任意起点出发的迭代都收敛到它。
:::

常数$q(t)$无法改进：在山谷处，映射@eq:gdes-valley-step将坐标乘以$1 - t$和$1 - \kappa t$，因此沿坐标轴达到$q(t)$。对于最大特征值为$L$和$t > 2/L$的二次函数，迭代从几乎每一个初始点出发都会发散，如@fig:gdes-step-sizes所示；@exr:gdes-quadratic-steps证明了这一点。

## 最佳固定步长

::: proposition prop:gdes-optimal-step (最佳固定步长)
$q(t)$在@eq:gdes-contraction-factor中于$t = 2/(\mu + L)$处最小，此时
$$ q \Big( \frac{2}{\mu + L} \Big) = \frac{L - \mu}{L + \mu} = \frac{\kappa - 1}{\kappa + 1} . $$
在@prop:gdes-contraction的假设下，采用步长$2/(\mu + L)$的梯度下降法满足$\lVert x_k - x^* \rVert \le \big( \frac{\kappa - 1}{\kappa + 1} \big)^k \lVert x_0 - x^* \rVert$。
:::

::: proof
当$t \le 1/L$时，因子是$q(t) = 1 - t\mu$，它随$t$增大而减小。当$t \ge 1/\mu$时，因子是$q(t) = tL - 1$，它随$t$增大而增大。在$1/L$与$1/\mu$之间，项$1 - t\mu$减小，项$tL - 1$增大，而$q(t)$是两者中较大的。因此最小值在两者相等处取得：$1 - t\mu = tL - 1$，即$t = 2/(\mu + L)$。此时$q = 1 - 2\mu/(\mu + L) = (L - \mu)/(L + \mu)$。两边除以$\mu$。
:::

::: lean prop:gdes-optimal-step
:::

最佳步长平衡了平坦方向和陡峭方向，两者以相反的符号按相同因子收缩。当$\kappa = 10$时，步长为$2/11$，从$(10, 1)$出发的迭代为$(\frac{9}{11})^k (10, (-1)^k)$，所以$f(x_k) = 55 \, (\frac{81}{121})^k$。该值在$k = 28$处降到$10^{-3}$以下，而步长$1/L$需要$52$步。当$\kappa$较大时，其因子约为$1 - 2/\kappa$，所以比步长$1/L$约快一倍，但阶数上并不更快（`TestOptimalStep`）。

最佳步长需要$\mu$，这通常是未知的；精确线搜索可以避免这个问题（@sec:gdes-line-search）。在没有$C^2$假设的情况下，相同的收敛速度依然成立，正如@exr:gdes-strong-rate-proof所示。

## 达到给定精度所需的步数

::: corollary cor:gdes-iteration-count (达到给定精度所需的步数) {lean="none: the proof needs the convergence rates of gradient descent, which Mathlib does not have"}
设$\varepsilon > 0$，$\delta > 0$。

1. 若$f$是凸函数且为 L-光滑，并有极小值点$x^*$，则取步长$t = 1/L$的梯度下降法对所有$k \ge L \lVert x_0 - x^* \rVert^2 / (2\varepsilon)$都满足$f(x_k) - f^* \le \varepsilon$。
2. 若$f$还以$\mu$为模强凸，则步长$t = 1/L$对所有$k \ge \kappa \log \big( (f(x_0) - f^*)/\varepsilon \big)$都给出$f(x_k) - f^* \le \varepsilon$。
3. 在@prop:gdes-contraction的假设下，步长$t = 2/(\mu + L)$对所有$k \ge \frac{\kappa + 1}{2} \log \big( \lVert x_0 - x^* \rVert / \delta \big)$都给出$\lVert x_k - x^* \rVert \le \delta$。
:::

::: proof
第一部分是@eq:gdes-convex-rate。对于第二部分和第三部分，我们使用$1 - s \le e^{-s}$表示实数$s$。在第二部分中，$(1 - 1/\kappa)^k \le e^{-k/\kappa} \le \varepsilon / (f(x_0) - f^*)$适用于给定的$k$，而@eq:gdes-strong-rate得出结论。在第三部分中，$\frac{\kappa - 1}{\kappa + 1} = 1 - \frac{2}{\kappa + 1}$，因此在$k$步之后的因子至多为$e^{-2k/(\kappa + 1)} \le \delta / \lVert x_0 - x^* \rVert$，而@prop:gdes-optimal-step得出结论。
:::

所以差距每增加一位十进制数字，至多需要$\kappa \log 10 \approx 2.3 \kappa$步；距离每增加一位，约需$1.15 (\kappa + 1)$步。这些界可能偏保守，偏大的倍数不大。在$\kappa = 10$、起点为$(10, 1)$的山谷中，第 2 部分需要$10 \log(55 / 10^{-3}) \approx 109$步，而$52$步就够。对$\kappa = 100$，起点为$(1, 1)$且$\varepsilon = 10^{-6}$时，第 2 部分约需$1774$步，而$653$步就够。二次函数的差距按定理中因子的平方下降；@exr:gdes-step-counts比较了这些步数。

变量替换可以减小$\kappa$（@sec:gdes-practice），而第 7 章的动量方法每位数只需约$\sqrt{\kappa}$步。

::: check chk:gdes-strong
设$f(x, y) = 2x^2 + 2xy + 2y^2$。求$\mu$、$L$和$\kappa$。最佳固定步长是多少？用它时，每步到极小值点的距离缩小多少倍？要使距离缩小为原来的$10^{-6}$倍，大约需要多少步？
:::
