---
title: 方差缩减
---

SGD的噪声在极小点处不会消失，因为$\sigma^2(x^*) > 0$。这迫使步长很短，收敛速度只有$1/k$。梯度下降没有噪声，是线性收敛，但每步要算$n$个梯度。在有限和问题上，我们可以两者兼得：每步代价低，且噪声在$x^*$处消失。做到这一点的方法称为**方差缩减**方法。

## 随机方差缩减梯度法

保存一个快照$\tilde x$及其完整梯度$\nabla f(\tilde x)$，只算一次。在$\tilde x$附近，一项的误差$\nabla f_i(x) - \nabla f(x)$接近它在快照处的误差$\nabla f_i(\tilde x) - \nabla f(\tilde x)$，而后者是已知的。减去这个已知误差。

::: definition def:sgd-svrg (随机方差缩减梯度法)
设$f$是有限和@eq:sgd-finite-sum。对快照$\tilde x$和点$x$，下标为$i$的**SVRG**梯度是
$$ v = \nabla f_i(x) - \nabla f_i(\tilde x) + \nabla f(\tilde x) . $$ {#eq:sgd-svrg-gradient}
SVRG按轮运行。每轮计算$\nabla f(\tilde x)$，从$x_0 = \tilde x$开始，走$m$步$x_{t+1} = x_t - \eta v_t$，每步在$x_t$处取梯度@eq:sgd-svrg-gradient，并在每步重新均匀抽取下标$i_t$，然后设定新的快照。
:::

::: lean def:sgd-svrg
:::

::: algorithm alg:sgd-svrg (随机方差缩减梯度法) {lean="none: the routine draws random indices, so its output is random and has no exact value to prove"}
输入：各项$f_1, \dots, f_n$及其梯度的计算规则$\nabla f_i$，起点$\tilde x_0$，步长$\eta$，内层步数$m$，轮数$S$。
1. 令$\tilde x = \tilde x_0$
2. 对$s = 1, \dots, S$：
3. | 计算$\tilde g = \nabla f(\tilde x)$，代价为$n$个项的梯度
4. | 令$x = \tilde x$
5. | 对$t = 0, \dots, m - 1$：
6. | | 从$\{1, \dots, n\}$中均匀抽取$i$
7. | | 令$x = x - \eta \big( \nabla f_i(x) - \nabla f_i(\tilde x) + \tilde g \big)$
8. | 令$\tilde x = x$
9. 返回$\tilde x$
:::

一轮的代价是$n + 2m$个项的梯度。函数`SVRG`位于`examples/C4/stochastic/`中，其中的内层步骤为

```go file=examples/C4/stochastic/stochastic.go region=svrg
i := r.Intn(p.N())
p.GradI(i, x, g1)
p.GradI(i, xt, g2)
for j := range x { // v = ∇f_i(x) − ∇f_i(x̃) + ∇f(x̃)
    x[j] -= eta * (g1[j] - g2[j] + mu[j])
}
```

第8行取最后一个内层迭代值作为新的快照，这是实际中的通常做法。下面的证明用的是另一种变体：新快照取$x_t$，其中下标$t$从$\{0, \dots, m - 1\}$中均匀抽取。

::: proposition prop:sgd-svrg-variance (SVRG梯度) {lean="none: the variance bound needs the co coercivity of smooth convex functions, which Mathlib does not have"}
设每个$f_i$都是凸的且L-光滑，$x^*$最小化$f$。下标均匀抽取时，SVRG梯度@eq:sgd-svrg-gradient满足$\mathbb{E}\, v = \nabla f(x)$，并且
$$ \mathbb{E} \lVert v \rVert^2 \le 4L \big( f(x) - f^* + f(\tilde x) - f^* \big) . $$ {#eq:sgd-svrg-variance}
:::

::: proof
由@prop:sgd-unbiased，$\nabla f_i(x) - \nabla f_i(\tilde x)$的均值为$\nabla f(x) - \nabla f(\tilde x)$，所以$\mathbb{E}\, v = \nabla f(x)$。对于第二个结论，我们先证明对每个$y$，
$$ \frac1n \sum_{i=1}^n \lVert \nabla f_i(y) - \nabla f_i(x^*) \rVert^2 \le 2L \big( f(y) - f^* \big) . $$ {#eq:sgd-gradient-gap}
函数$\phi_i(z) = f_i(z) - f_i(x^*) - \langle \nabla f_i(x^*), z - x^* \rangle$是凸的且L-光滑，满足$\nabla \phi_i(x^*) = 0$，所以其最小值为$\phi_i(x^*) = 0$。由@eq:cvxf-sufficient-decrease得$0 \le \phi_i(y) - \frac{1}{2L} \lVert \nabla \phi_i(y) \rVert^2$，即$\lVert \nabla f_i(y) - \nabla f_i(x^*) \rVert^2 \le 2L \phi_i(y)$。$\phi_i(y)$的均值为$f(y) - f^* - \langle \nabla f(x^*), y - x^* \rangle = f(y) - f^*$，由此得到@eq:sgd-gradient-gap。

现在写出$v = p + q$，其中$p = \nabla f_i(x) - \nabla f_i(x^*)$，$q = -\big( \nabla f_i(\tilde x) - \nabla f_i(x^*) - \nabla f(\tilde x) \big)$，这里用了$\nabla f(x^*) = 0$。则$\lVert v \rVert^2 \le 2 \lVert p \rVert^2 + 2 \lVert q \rVert^2$。向量$-q$是随机向量$u = \nabla f_i(\tilde x) - \nabla f_i(x^*)$减去其均值$\nabla f(\tilde x)$。方差不超过均方，所以由@eq:sgd-variance-shortcut得$\mathbb{E} \lVert q \rVert^2 \le \mathbb{E} \lVert u \rVert^2$。把@eq:sgd-gradient-gap分别用于$\mathbb{E} \lVert p \rVert^2$（取$y = x$）和$\mathbb{E} \lVert u \rVert^2$（取$y = \tilde x$）。
:::

所以当$x$和$\tilde x$趋于$x^*$时，SVRG梯度的均方趋于零，常数步长也能收敛，不会出现@thm:sgd-constant-step中的误差下限。

## 线性收敛速度

::: theorem thm:sgd-svrg-rate (SVRG 的线性收敛速率) {lean="none: Mathlib has no convergence rates for variance reduced methods"}
设每个$f_i$为凸函数且L-光滑，设$f$为强凸函数，其强凸模为$\mu$。使用SVRG算法，步长为$\eta < 1/(2L)$，进行$m$次内层迭代，并从内层迭代中均匀随机选取一个新快照$x_0, \dots, x_{m-1}$。若
$$ \rho = \frac{1}{\mu \eta (1 - 2L\eta) m} + \frac{2L\eta}{1 - 2L\eta} < 1 , $$ {#eq:sgd-svrg-rho}
那么这些快照满足 $\mathbb{E} f(\tilde x_s) - f^* \le \rho^s \big( f(\tilde x_0) - f^* \big)$。
:::

证明思路（详见@exr:sgd-svrg-rate-proof）：

1. 在一个周期内，按@prop:sgd-one-step的方式展开$\lVert x_{t+1} - x^* \rVert^2$，用$v_t$代替随机梯度。使用$\mathbb{E}\, v_t = \nabla f(x_t)$、凸性和@eq:sgd-svrg-variance。由此得到$\mathbb{E} \lVert x_{t+1} - x^* \rVert^2 \le \mathbb{E} \lVert x_t - x^* \rVert^2 - 2\eta (1 - 2L\eta) \mathbb{E}(f(x_t) - f^*) + 4L\eta^2 (f(\tilde x) - f^*)$。
2. 对$t = 0, \dots, m - 1$求和，并利用$x_0 = \tilde x$。$f(x_t)$的均值是$f$在新快照处的期望值。用@eq:cvxf-strong-lower界定$\lVert \tilde x - x^* \rVert^2 \le \frac{2}{\mu} (f(\tilde x) - f^*)$，再除以$2\eta(1 - 2L\eta)m$。

选择$\eta = 1/(10L)$和$m = 50L/\mu$得到$\rho = \frac14 + \frac14 = \frac12$。比例$\kappa = L/\mu$起到条件数的作用，伴随项的常数$L$。

::: corollary cor:sgd-total-cost (SVRG 的成本) {lean="none: the proof needs the convergence rate of SVRG, which Mathlib does not have"}
在@thm:sgd-svrg-rate的条件下，设$\kappa = L/\mu$、$\eta = 1/(10L)$和$m \ge 50\kappa$。则经过$s = \lceil \log_2(1/\varepsilon) \rceil$个周期后，有$\mathbb{E} f(\tilde x_s) - f^* \le \varepsilon \big( f(\tilde x_0) - f^* \big)$，代价为$(n + 2m) s$个项的梯度。取$m = \lceil 50 \kappa \rceil$时，这就是$O\big( (n + \kappa) \log(1/\varepsilon) \big)$。
:::

::: proof
@eq:sgd-svrg-rho中的$\rho$随$m$的增大而减小，且$m = 50\kappa$给出$\rho = \frac12$。因此$\rho^s \le 2^{-s} \le \varepsilon$。每个周期的代价是$n + 2m \le n + 100\kappa + 2$个项的梯度。
:::

步长为$1/L$的梯度下降法每一步把差距缩小为原来的$1 - \mu/L$倍（@thm:gdes-strong-rate）。它需要大约$\kappa \log(1/\varepsilon)$步，每步计算$n$个梯度，即$O(n \kappa \log(1/\varepsilon))$个项的梯度。SVRG 把乘积$n\kappa$换成和$n + \kappa$。项的常数$L$可以大于$f$的项的常数$L_f$，但至多相差因子$n$。因此$n + \kappa \le n(1 + L_f/\mu)$，SVRG 在阶数上总不更差。

@fig:sgd-svrg在@sec:sgd-finite-sums的逻辑回归上运行三种方法。SVRG 使用$\eta = 1/(10 L_{\max})$和实用的$m = 2n$，所以每个周期花费五遍数据。达到差距$10^{-8}$需要$40$遍，而梯度下降需要$222$遍。

::: figure fig:sgd-svrg {fig=c4-sgd-svrg width=1}
在$\mathbb{R}^{10}$中，对$n = 1000$个样本、$\lambda = 10^{-3}$的逻辑回归，差距$f(x) - f^*$随数据遍历次数的变化（对数刻度）。步长为$0.1$的 SGD 几遍后就下降，之后在$2.0 \cdot 10^{-4}$和$8.1 \cdot 10^{-3}$之间波动。步长为$1/L$的梯度下降法在$87$遍后达到$10^{-4}$，在$222$遍后达到$10^{-8}$。SVRG 用$\eta = 1/(10 L_{\max})$，每个周期的$m = 2n$步以点标出：在$15$遍后达到$10^{-4}$，在$40$遍后达到$10^{-8}$（虚线），在$60$遍后达到$6.9 \cdot 10^{-13}$。
:::

SVRG 在每个快照处计算完整梯度。另外两种方法避免了这一点，代价是额外的内存。SAG 在一个表格中保存每个项上次计算的梯度，并沿表格的平均值迭代［@schmidt2017］。SAGA 对表格的使用类似于 SVRG 对快照的使用：给定表格$y_1, \dots, y_n$，其梯度$\nabla f_i(x) - y_i + \frac1n \sum_j y_j$是无偏的［@defazio2014］。两者通常都存储$n$个向量。对于线性模型，每个$\nabla f_i$都是$a_i$的倍数，所以表格只保存$n$个数。两者都具有线性收敛速率，代价为$(n + \kappa) \log(1/\varepsilon)$阶。

::: check chk:sgd-svrg
设$L = 1$和$\mu = 0.01$，并在@thm:sgd-svrg-rate中取$\eta = 0.1$和$m = 5000$。计算$\rho$。取$n = 10^5$时，SVRG 把差距缩小$10^{-6}$需要计算多少个项的梯度？梯度下降法每步把差距缩小为原来的$1 - \mu/L$倍，又需要多少个？
:::
