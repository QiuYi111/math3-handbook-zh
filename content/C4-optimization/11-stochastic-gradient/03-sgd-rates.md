---
title: 收敛速度
---

均值的例子有精确公式。对一般的凸有限和，我们证明界。用的工具和第10章的次梯度法相同：更新一步后，到$x^*$的平方距离变化量是可控的。

## 一步

我们假设在运行过程中随机梯度的均方有界，
$$ \mathbb{E} \lVert \nabla f_{i_k}(x_k) \rVert^2 \le G^2 \quad \text{for all } k . $$ {#eq:sgd-bounded}
由@eq:sgd-variance-shortcut可知，左边为$\mathbb{E} \lVert \nabla f(x_k) \rVert^2 + \mathbb{E}\, \sigma^2(x_k)$：该界涵盖了梯度和噪声。一个强凸的$f$具有$\lVert \nabla f(x) \rVert \ge \mu \lVert x - x^* \rVert$，因此@eq:sgd-bounded不能对$\mathbb{R}^d$中的所有点成立。当迭代点保持在有界集合内时，该式成立，例如当每个迭代点被投影到包含$x^*$的球内时。投影不会增加到$x^*$的距离（@prop:cvxs-nonexpansive），因此以下证明在此情况下依然成立。

::: proposition prop:sgd-one-step (SGD 的一步操作) {lean="none: the claim is about expected values over random index sequences, which needs probability that is long to set up in Lean"}
设$f$为一个有限和@eq:sgd-finite-sum，其最小化点为$x^*$，并运行SGD@eq:sgd-step。则
$$ \mathbb{E} \lVert x_{k+1} - x^* \rVert^2 = \mathbb{E} \lVert x_k - x^* \rVert^2 - 2 \alpha_k \mathbb{E} \langle \nabla f(x_k), x_k - x^* \rangle + \alpha_k^2 \mathbb{E} \lVert \nabla f_{i_k}(x_k) \rVert^2 . $$ {#eq:sgd-one-step-identity}
如果$f$是凸函数且@eq:sgd-bounded成立，则
$$ \mathbb{E} \lVert x_{k+1} - x^* \rVert^2 \le \mathbb{E} \lVert x_k - x^* \rVert^2 - 2 \alpha_k \big( \mathbb{E} f(x_k) - f^* \big) + \alpha_k^2 G^2 . $$ {#eq:sgd-one-step}
若$f$具有强凸性，凸性模为$\mu$，且@eq:sgd-bounded成立，则
$$ \mathbb{E} \lVert x_{k+1} - x^* \rVert^2 \le (1 - 2 \alpha_k \mu) \, \mathbb{E} \lVert x_k - x^* \rVert^2 + \alpha_k^2 G^2 . $$ {#eq:sgd-one-step-strong}
:::

::: proof
用$g_k = \nabla f_{i_k}(x_k)$展开$\lVert x_k - \alpha_k g_k - x^* \rVert^2$：
$$ \lVert x_{k+1} - x^* \rVert^2 = \lVert x_k - x^* \rVert^2 - 2 \alpha_k \langle g_k, x_k - x^* \rangle + \alpha_k^2 \lVert g_k \rVert^2 . $$
取平均。$x_k - x^*$只依赖$i_0, \dots, i_{k-1}$，所以在中间项中，@eq:sgd-last-index把$g_k$替换为$\nabla f(x_k)$。由此得到@eq:sgd-one-step-identity。若$f$是凸函数，在$x_k$处以$x^*$为参照点的一阶条件@eq:cvxf-first-order给出$\langle \nabla f(x_k), x_k - x^* \rangle \ge f(x_k) - f^*$，进而得到@eq:sgd-one-step。若$f$是强凸函数，分别在$x$（参照点$x^*$）和$x^*$（参照点$x$）处写出@eq:cvxf-strong-lower，再相加。由于$\nabla f(x^*) = 0$，得到$\langle \nabla f(x), x - x^* \rangle \ge \mu \lVert x - x^* \rVert^2$，从而推出@eq:sgd-one-step-strong。
:::

不等式@eq:sgd-one-step是亚梯度法中用均值代替数值的@eq:prox-subgradient-one-step。中间项使迭代点按$\alpha_k$的比例趋向于$x^*$，最后一项则按$\alpha_k^2$的比例将其推离。

## 凸函数

::: theorem thm:sgd-convex-rate (SGD 对凸函数的收敛速率) {lean="none: Mathlib has no convergence rates for stochastic gradient descent"}
设$f$为一个凸有限和，其最小化点为$x^*$，设$\lVert x_0 - x^* \rVert \le R$，且@eq:sgd-bounded成立。固定迭代步数$K$，运行步长为常数$\alpha = R/(G \sqrt{K})$的随机梯度下降法，并令$\bar x_K = \frac1K (x_0 + \dots + x_{K-1})$。则
$$ \mathbb{E} f(\bar x_K) - f^* \le \frac{RG}{\sqrt{K}} . $$ {#eq:sgd-convex-rate}
:::

证明分两步，细节见@exr:sgd-convex-rate-proof。

1. 对$k = 0, \dots, K - 1$求和@eq:sgd-one-step。距离项相互抵消，再利用$\mathbb{E} \lVert x_K - x^* \rVert^2 \ge 0$，求和得到$\frac1K \sum_k (\mathbb{E} f(x_k) - f^*) \le R^2/(2 \alpha K) + \alpha G^2/2$。步长$\alpha$使两项都等于$RG/(2\sqrt{K})$。
2. 由詹森不等式@eq:cvxf-jensen，$f(\bar x_K) \le \frac1K \sum_k f(x_k)$对每次运行成立。对所有运行取平均值。

这个上界是@thm:prox-subgradient-rate。该方法返回迭代值的平均值，而不是最优值，因为计算$f(x_k)$的代价与计算$f$的梯度相当。Nemirovski 和 Yudin 证明，任何仅观察随机梯度的方法在这一类问题上都无法突破$RG/\sqrt{K}$的量级 [@nemirovski1983]。

与第10章的不同之处在于成本。要达到差距$\varepsilon$，SGD需要$(RG/\varepsilon)^2$个项的梯度，这个数量与$n$无关。在L-光滑的$f$上进行梯度下降需要$LR^2/(2\varepsilon)$步（@thm:gdes-convex-rate），每步需要$n$个项的梯度。当$n$较大而$\varepsilon$适中时，SGD更便宜。这正是学习中的情形：经验风险是所有数据上平均损失的估计，其误差约为$1/\sqrt{n}$，而较小的$\varepsilon$带来的收益甚微@bottou2018。

## 强凸函数

对于强凸的 $f$，步长可以像 $1/k$ 一样缩小，如均值例子所示。

::: theorem thm:sgd-strong-rate (SGD 对强凸函数的收敛速率) {lean="none: Mathlib has no convergence rates for stochastic gradient descent"}
设$f$是强凸有限和，凸性模为$\mu$，最小化点是$x^*$，且@eq:sgd-bounded成立。以步长$\alpha_k = 1/\big(\mu (k + k_0)\big)$运行SGD，其中$k_0 \ge 1$。则对每个$k \ge 1$，
$$ \mathbb{E} \lVert x_k - x^* \rVert^2 \le \frac{C}{k + k_0 - 1} , \qquad C = \max\Big( (k_0 - 1) \lVert x_0 - x^* \rVert^2 , \frac{G^2}{\mu^2} \Big) . $$ {#eq:sgd-strong-rate}
取$k_0 = 1$时，界为$G^2/(\mu^2 k)$。若$f$还是L-光滑的，则$\mathbb{E} f(x_k) - f^* \le \frac{L}{2} \mathbb{E} \lVert x_k - x^* \rVert^2$。
:::

证明思路（详见@exr:sgd-strong-rate-proof）：

1. 设$E_k = \mathbb{E} \lVert x_k - x^* \rVert^2$，并令$t = k + k_0$。则@eq:sgd-one-step-strong可写为$E_{k+1} \le (1 - 2/t) E_k + G^2/(\mu^2 t^2)$。当$t < 2$时，第一项系数为负，界$E_{k+1} \le G^2/(\mu^2 t^2) \le C/t$成立。这涵盖了$k_0 < 2$时的第一步。
2. 对于$t \ge 2$，假设$E_k \le C/(t - 1)$，当$k = 0$成立时，$k_0 > 1$成立。则有$E_{k+1} \le C \big( \frac{t-2}{t(t-1)} + \frac{1}{t^2} \big)$，而$\frac{t-2}{t-1} + \frac1t \le 1$得出$E_{k+1} \le C/t$。间隙的上界由@eq:cvxf-descent在$x^*$处给出，其中$\nabla f(x^*) = 0$。

速率$1/k$优于凸情形的$1/\sqrt{k}$，但需要$\mu$。步长$\theta/(k + 1)$满足$\theta \mu < \frac12$时，误差可能只按$k^{-2\theta\mu}$衰减。采用平均的较大步长，见@sec:sgd-minibatch，可以避免这一点@nemirovski2009。@exr:sgd-fragile-steps在均值例子中计算了这一慢速率。

## 等步长

固定步长不会收敛，但在实践中却是常用选择。

::: theorem thm:sgd-constant-step (带有固定步长的随机梯度下降（SGD）) {lean="none: Mathlib has no convergence rates for stochastic gradient descent"}
设$f$为一个强凸有限和，其凸性模为$\mu$，最小值点为$x^*$，且@eq:sgd-bounded成立。运行步长为常数$0 < \alpha \le 1/(2\mu)$的随机梯度下降法（SGD）。则对每个$k \ge 0$
$$ \mathbb{E} \lVert x_k - x^* \rVert^2 \le (1 - 2 \alpha \mu)^k \lVert x_0 - x^* \rVert^2 + \frac{\alpha G^2}{2 \mu} . $$ {#eq:sgd-constant-step}
:::

证明思路（详见@exr:sgd-constant-step-proof）：

1. 数$\alpha G^2/(2\mu)$是映射$E \mapsto (1 - 2\alpha\mu) E + \alpha^2 G^2$的不动点。在@eq:sgd-one-step-strong两边都减去它。
2. 系数$1 - 2\alpha\mu$位于$[0, 1)$中，因此在每一步差值都会缩小这个倍数。归纳法得到@eq:sgd-constant-step。

这就是均值例子的图景：先是线性下降阶段，然后是与$\alpha$成正比的平台。@fig:sgd-rates在@fig:sgd-opening的最小二乘问题上展示了这一点。较小的常数步长约晚十倍达到平台。从$0.1$开始的步长$1/\big(\mu (k + 480)\big)$遵循@thm:sgd-strong-rate的速率$1/k$。

::: figure fig:sgd-rates {fig=c4-sgd-rates width=1}
在@fig:sgd-opening的最小二乘问题上，对$100$次SGD运行取$\mathbb{E} f(x_k) - f^*$的平均，结果对$k$作图，双对数坐标。常数步长$0.1$在$2.0 \cdot 10^{-3}$附近趋于平台，步长$0.01$在$2.0 \cdot 10^{-4}$附近趋于平台。步长$\alpha_k = 1/\big(\mu (k + 480)\big)$在$k = 10^3$、$10^4$和$10^5$处给出差距$3.8 \cdot 10^{-3}$、$1.34 \cdot 10^{-4}$和$1.19 \cdot 10^{-5}$。虚线的斜率为$-1$，对应速率$1/k$。
:::

要用常数步长达到$\mathbb{E} \lVert x_k - x^* \rVert^2 \le \varepsilon$，选$\alpha = \varepsilon \mu/G^2$，使平台值为$\varepsilon/2$。这约需$\frac{G^2}{2\mu^2 \varepsilon} \log \frac{2 \lVert x_0 - x^* \rVert^2}{\varepsilon}$步。梯度下降约需$\frac{L}{\mu} \log \frac{1}{\varepsilon}$步，每步计算$n$个梯度（@thm:gdes-strong-rate）。若$\varepsilon$很小，梯度下降中对数的优势会胜过SGD的$1/\varepsilon$，见@fig:sgd-opening。

::: check chk:sgd-rates
在@thm:sgd-convex-rate中，令$R = 1$，$G = 10$。要使界$0.01$成立，需要多少步？步长是多少？在@thm:sgd-strong-rate中取$k_0 = 1$，令$\mu = 0.1$，$G = 1$。经过多少步后$\mathbb{E} \lVert x_k - x^* \rVert^2 \le 0.01$成立？对步长$\alpha = 1/(2\mu)$，@thm:sgd-constant-step给出什么结果？
:::
