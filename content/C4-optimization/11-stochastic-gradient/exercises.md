---
title: 练习
---

::: exercise exr:sgd-mean-step {level=1}
取均值为$0, 1, 5$的均值示例和点$x = 4$。对三个索引分别计算取$\alpha = \frac12$时 SGD 的一步。证明三个新点的均值等于取相同$\alpha$时梯度下降的一步，且它们的方差为$\alpha^2 \sigma^2$。
:::

::: exercise exr:sgd-row-unbiased {level=1}
设$f(x) = \frac{1}{2n} \lVert Ax - b \rVert^2$，其中行分别为$a_1 = (1, 0)$、$a_2 = (0, 1)$、$a_3 = (1, 1)$和$b = (1, 1, 3)$。在$x = 0$处计算三个随机梯度和$\nabla f$，并验证@prop:sgd-unbiased。求极小值点$x^*$和$\sigma^2(x^*)$。为什么$\sigma^2(x^*)$不是$0$？
:::

::: exercise exr:sgd-robbins-monro-steps {level=1}
下列哪些步骤满足 Robbins-Monro 条件 @eq:sgd-robbins-monro：$1/(k + 1)$，$1/\sqrt{k + 1}$，$(k + 1)^{-0.6}$，$1/\big((k + 1) \log(k + 2)\big)$，常数 $0.01$，以及 $1/(k + 1)^2$？
:::

::: exercise exr:sgd-running-means {level=2}
在均值示例上用步长$\alpha_k = 2/(k + 2)$运行 SGD。

1. 证明：对$k \ge 1$，有$x_k = \sum_{j=0}^{k-1} w_j a_{i_j}$，其中权重为$w_j = 2(j + 1)/\big(k(k + 1)\big)$，它们之和为$1$。
2. 证明$\mathbb{E}(x_k - \bar a)^2 = \frac{2(2k + 1)}{3k(k + 1)} \sigma^2$，并与@prop:sgd-mean-example中步骤$1/(k + 1)$进行比较。
3. 后面的数字获得更大的权重。这在什么情况下会有帮助？
:::

::: exercise exr:sgd-minibatch-small {level=2}
取均值为$0, 1, 5$和$b = 2$的均值示例。列出所有有放回和无放回小批量及其在$x = \bar a$处的梯度，并计算每种情形下小批量梯度的方差。与@prop:sgd-minibatch-variance比较。
:::

::: exercise exr:sgd-logistic {level=2}
考虑逻辑回归 @eq:sgd-logistic。

1. 证明 $\lVert \nabla f_i(x) \rVert \le \lVert a_i \rVert + \lambda \lVert x \rVert$。
2. 设$\lambda = 0$，并设有某个$w$使每个样本具有正间隔$y_i \langle a_i, w \rangle > 0$。证明当$t \to \infty$时$f(tw) \to 0$，且$f$没有极小值点。
3. 设$\lambda > 0$。证明极小值点满足$\lVert x^* \rVert^2 \le 2 \log 2 / \lambda$。对$\lambda = 10^{-3}$的取值计算该界，并与@fig:sgd-svrg的问题中$\lVert x^* \rVert = 9.91$的情况比较。
:::

::: exercise exr:sgd-floor {level=2}
在@eq:sgd-mean-floor中，起点部分在$(1 - \alpha)^{2k} e_0 = F$时达到下限。

1. 解出$k$，并证明当$\alpha$较小时，成立$k \approx \frac{1}{2\alpha} \log(e_0/F)$。
2. 对@fig:sgd-mean的数据，分别取$\sigma^2 = 0.328754$和$e_0 = 9.21870$、以及$\alpha = 0.1$、$0.01$和$0.001$，计算$k$。
3. 步长小十倍，下限大约低十倍。到达下限需要多花多少时间？
:::

::: exercise exr:sgd-svrg-unbiased {level=2}
由@eq:sgd-svrg-gradient证明$\mathbb{E}\, v = \nabla f(x)$。然后证明：在均值示例中，对每个索引都有$v = x - \bar a$，因此 SVRG 的步长与梯度下降相同。对最小二乘问题，证明$v - \nabla f(x) = (a_i a_i^{\mathsf T} - H)(x - \tilde x)$成立，其中$H = A^{\mathsf T} A / n$。
:::

::: exercise exr:sgd-fragile-steps {level=2}
在均值示例上运行 SGD，其中$\mu = 1$，取步长$\alpha_k = \theta/(k + 1)$，迭代步数满足$0 < \theta < \frac12$。

1. 证明 $\mathbb{E}(x_k - \bar a)^2 \ge e_0 \prod_{j=0}^{k-1} \big( 1 - \frac{\theta}{j + 1} \big)^2$。
2. 利用$0 \le u \le \frac12$时的$\log(1 - u) \ge -u - u^2$，证明其值至少为$c\, e_0 k^{-2\theta}$，其中$c > 0$只依赖于$\theta$。
3. 对$\theta = 0.1$，大约多少步能把起点部分缩小为原来的$100$分之一？与$\theta = 1$比较。
:::

::: exercise exr:sgd-convex-rate-proof {level=3}
证明 @thm:sgd-convex-rate。
:::

::: exercise exr:sgd-strong-rate-proof {level=3}
证明 @thm:sgd-strong-rate。
:::

::: exercise exr:sgd-constant-step-proof {level=3}
证明 @thm:sgd-constant-step。
:::

::: exercise exr:sgd-svrg-rate-proof {level=3}
证明 @thm:sgd-svrg-rate。
:::

::: exercise exr:sgd-robbins-monro-paper {level=4 source=robbins1951}
H. Robbins 和 S. Monro 要找出点$\theta$，使递增函数$M$取到给定值$c$，而$M$只能带噪声测量 [@robbins1951]。他们的方法取$x_{k+1} = x_k + a_k (c - y_k)$，其中$y_k$是均值为$M(x_k)$的一次测量。

1. 证明：在均值示例上，SGD 就是他们取$M(x) = x - \bar a$、$c = 0$和$a_k = \alpha_k$时的方法。
2. 设$0 \le \alpha_k \le 1$满足@eq:sgd-robbins-monro，并设$u_k = \mathbb{E}(x_k - \bar a)^2$。证明$u_{k+1} \le (1 - \alpha_k) u_k + \alpha_k^2 \sigma^2$，并由此推出$u_k \to 0$。
3. 证明若$\sum_k \alpha_k < \infty$且所有$\alpha_k < 1$，则$u_k$在$e_0 > 0$时不趋于$0$。
:::

::: exercise exr:sgd-polyak-paper {level=4 source=polyak1992}
本和朱迪茨克证明了平均化使随机梯度下降（SGD）达到最优 [@polyak1992]。在二次函数上，即使使用恒定步长，该结果也成立。以恒定步长的均值例子$0 < \alpha < 1$为例，令$d_0 = x_0 - \bar a$和$z_s = a_{i_s} - \bar a$，并令$\bar x_k$为平均值@eq:sgd-average。

1. 证明$x_j - \bar a = (1 - \alpha)^j d_0 + \alpha \sum_{s=0}^{j-1} (1 - \alpha)^{j-1-s} z_s$。
2. 证明$\bar x_k - \bar a = \frac1k \sum_{j=1}^k (1 - \alpha)^j d_0 + \frac1k \sum_{s=0}^{k-1} \big( 1 - (1 - \alpha)^{k-s} \big) z_s$。
3. 由此推出$\mathbb{E}(\bar x_k - \bar a)^2 \le \Big( \frac{(1 - \alpha) \lvert d_0 \rvert}{\alpha k} \Big)^2 + \frac{\sigma^2}{k}$，且当$k \to \infty$时，两边之比趋于$1$。与最后一次迭代的$F$比较。
:::

::: exercise exr:sgd-compute-passes {level=2 compute=true}
用$n = 10000$个样本在$\mathbb{R}^{10}$中建立逻辑回归，并取$\lambda = 10^{-3}$。函数用`RandomLogistic`，取自`examples/C4/stochastic/`；列尺度为`Scales(10)`、$w^\circ = (1, \dots, 1)$；噪声为$0.5$；种子为$5$。计算$L$、$L_{\max}$和$f^*$。从$x_0 = 0$中统计：梯度下降以步长$1/L$、SVRG 以$\eta = 1/(10 L_{\max})$和$m = 2n$，达到差距$10^{-4}$和$10^{-8}$各需多少遍。SGD 以常数步长$0.1$和$0.01$运行$50$遍。与@fig:sgd-svrg比较，其中$n = 1000$。哪些计数依赖于$n$？
:::

::: exercise exr:sgd-compute-floor {level=2 compute=true}
取@fig:sgd-mean的$1000$个数，由`MeanData(1000, 1)`在`examples/C4/stochastic/`中生成。SGD 以常数步长$\alpha = 0.2$、$0.1$、$0.05$、$0.02$和$0.01$运行$200000$步，并计算一次运行中第$20000 \le k \le 200000$步的$(x_k - \bar a)^2$的平均值。与@eq:sgd-mean-floor的$F$比较。这里为什么可以用一次长运行代替多次短运行？
:::

::: exercise exr:sgd-lean-mean {level=2 lean=true}
随机梯度的均值是各梯度之和，每一项的权重为$1/n$。用`Finset.mul_sum`在 Lean 中证明。
```lean
import Mathlib
theorem sgd_mean_sum (n : ℕ) (g : Fin n → ℝ) :
    (1 / (n : ℝ)) * ∑ i, g i = ∑ i, (1 / (n : ℝ)) * g i := by
  sorry
```
:::

::: lean exr:sgd-lean-mean
:::
