---
title: 答案与解法
---

## 自我检测

::: answer chk:sgd-finite-sums
均值为$\bar a = 2$，方差为$\sigma^2 = \frac13 (4 + 1 + 9) = \frac{14}{3}$。在$x = 1$处，随机梯度$x - a_i$为$1$、$0$和$-4$。它们的均值为$-1 = x - \bar a = \nabla f(1)$，符合@prop:sgd-unbiased。它们平方的均值为$\frac{17}{3}$，且$\frac{17}{3} - (-1)^2 = \frac{14}{3}$，符合@eq:sgd-variance-shortcut。在$x = \bar a = 2$处，梯度为$2$、$1$和$-3$，均值为$0$。$a_i = 5$这一项拉得最有力，朝向$5$。
:::

::: answer chk:sgd-logistic
间隔为$m = y \langle a, x \rangle = -1$，损失为$\log(1 + e) = 1.3133$。由@eq:sgd-logistic-gradient，梯度为$-y\, a/(1 + e^{-1}) = 0.7311\, a = (0.7311, 1.4621)$。步长$-t \nabla f_1(x)$使间隔改变$-t y \langle a, \nabla f_1(x) \rangle = 0.7311\, t \lVert a \rVert^2 = 3.655\, t > 0$，因此间隔增大，朝正确标签方向移动。
:::

::: answer chk:sgd-method
取$\alpha_k = 1/(k + 1)$：$x_1 = 5$，$x_2 = \frac12 (5 + 0) = 2.5$，$x_3 = \frac13 (2 \cdot 2.5 + 5) = 3.3333$；它们是$5, 0, 5$的平均。取$\alpha = \frac12$：$x_1 = 7.5$，$x_2 = 3.75$，$x_3 = 4.375$。递减步长最后离$\bar a$更近，距离为$1.33$，而另一者“为”$2.38$。噪声下限为$F = \frac12 \cdot \frac{14}{3} / \frac32 = \frac{14}{9} = 1.556$。
:::

::: answer chk:sgd-rates
界限 $RG/\sqrt{K} = 10/\sqrt{K}$ 在 $K = 10^6$ 步内满足 $0.01$，经过步骤 $\alpha = R/(G\sqrt{K}) = 10^{-4}$。对于 $k_0 = 1$，@eq:sgd-strong-rate 得到 $G^2/(\mu^2 k) = 100/k$，其值最多为 $0.01$ 对于 $k \ge 10^4$。步骤 $\alpha = 1/(2\mu)$ 产生 $1 - 2\alpha\mu = 0$，因此 @eq:sgd-constant-step 在每个 $k \ge 1$ 下产生 $\mathbb{E} \lVert x_k - x^* \rVert^2 \le \alpha G^2/(2\mu) = G^2/(4\mu^2) = 25$。初始值在一步之后被遗忘，但底限很高。
:::

::: answer chk:sgd-minibatch
有放回时，方差为 $\sigma^2/b = 1$。无放回时，方差为 $1 \cdot \frac{5 - 2}{5 - 1} = 0.75$；取 $b = 5$ 时为 $0$，因为此时批次就是全部样本。取 $b = n = 1000$ 时只有一步，所以 $q = (1 - 0.1)^2 = 0.81$。噪声部分为 $\frac{0.1 \sigma^2}{1000 \cdot 1.9} \cdot 0.19 = 10^{-5} \sigma^2$，因此误差就是梯度下降一步的误差，为 $0.81 \cdot 9.2187 = 7.467$（见 @fig:sgd-minibatch）。
:::

::: answer chk:sgd-svrg
这里 $\mu \eta (1 - 2L\eta) m = 0.01 \cdot 0.1 \cdot 0.8 \cdot 5000 = 4$，且 $2L\eta/(1 - 2L\eta) = 0.2/0.8$，所以 $\rho = \frac14 + \frac14 = \frac12$。由于 $2^{-20} = 9.5 \cdot 10^{-7}$，SVRG 需要 $20$ 轮、每轮计算 $n + 2m = 1.1 \cdot 10^5$ 个梯度，共计算 $2.2 \cdot 10^6$ 个单项梯度。梯度下降需要 $(0.99)^k \le 10^{-6}$，即 $k \ge 1375$ 步，每步计算 $10^5$ 个梯度，共 $1.4 \cdot 10^8$ 个单项梯度：大约多 $60$ 倍。
:::

::: answer chk:sgd-adaptive
对于 AdaGrad，$G_{0,j} = g_{0,j}^2$，因此步长为 $-\eta\, g_{0,j}/\lvert g_{0,j} \rvert = -\eta \operatorname{sign}(g_{0,j})$。对于 Adam，$m_{1,j} = (1 - \beta_1) g_{1,j}$，且 $v_{1,j} = (1 - \beta_2) g_{1,j}^2$，所以修正后为 $g_{1,j}$ 和 $g_{1,j}^2$。步长为 $-\alpha\, g_{1,j}/\lvert g_{1,j} \rvert = -\alpha \operatorname{sign}(g_{1,j})$。在这两种方法中，无论梯度大小如何，第一步在所有坐标上的长度都相同。
:::

## 习题

::: solution exr:sgd-mean-step
步长为 $4 - \frac12 (4 - a_i)$，取 $a_i = 0, 1, 5$ 时得到 $2$、$2.5$ 和 $4.5$。它们的平均值为 $3$，梯度下降的步长为 $4 - \frac12 (4 - \bar a) = 3$。与 $3$ 的偏差分别为 $-1$、$-0.5$ 和 $1.5$，因此方差为 $\frac13 (1 + 0.25 + 2.25) = \frac76$。这等于 $\alpha^2 \sigma^2 = \frac14 \cdot \frac{14}{3}$。
:::

::: solution exr:sgd-row-unbiased
在 $x = 0$ 处，残差 $\langle a_i, x \rangle - b_i$ 分别为 $-1$、$-1$ 和 $-3$，所以随机梯度分别为 $(-1, 0)$、$(0, -1)$ 和 $(-3, -3)$，均值为 $(-\frac43, -\frac43)$。另外 $\nabla f(0) = -A^{\mathsf T} b/3 = -\frac13 (4, 4)$，与此一致。正规方程 $A^{\mathsf T} A x = A^{\mathsf T} b$ 为 $2x_1 + x_2 = 4$ 和 $x_1 + 2x_2 = 4$，所以 $x^* = (\frac43, \frac43)$。在该处，残差分别为 $\frac13$、$\frac13$ 和 $-\frac13$，各单项梯度分别为 $(\frac13, 0)$、$(0, \frac13)$ 和 $(-\frac13, -\frac13)$，均值为 $0$，且 $\sigma^2(x^*) = \frac13 (\frac19 + \frac19 + \frac29) = \frac{4}{27}$。它不等于 $0$，因为没有 $x$ 能同时满足三个方程 $x_1 = 1$、$x_2 = 1$ 和 $x_1 + x_2 = 3$。
:::

::: solution exr:sgd-robbins-monro-steps
步长 $1/(k + 1)$ 满足两个条件。步长 $1/\sqrt{k + 1}$ 不满足第二个条件，因为 $\sum 1/(k + 1) = \infty$。步长 $(k + 1)^{-0.6}$ 满足两个条件：指数 $0.6 \le 1$ 给出的级数发散，而 $1.2 > 1$ 给出的级数收敛。步长 $1/\big((k + 1) \log(k + 2)\big)$ 满足两个条件：与 $\int dx/(x \log x)$ 比较可知，该级数像 $\log \log k$ 一样发散；其平方项至多为 $1/\big((k + 1)^2 (\log 2)^2\big)$。常数 $0.01$ 不满足第二个条件，$1/(k + 1)^2$ 不满足第一个条件。
:::

::: solution exr:sgd-running-means
1. 步长 $\alpha_0 = 1$ 得到 $x_1 = a_{i_0}$，其中 $w_0 = 1$。若命题对 $k$ 成立，则 $x_{k+1} = \frac{k}{k+2} x_k + \frac{2}{k+2} a_{i_k}$。旧权重变为 $\frac{k}{k+2} \cdot \frac{2(j + 1)}{k(k + 1)} = \frac{2(j + 1)}{(k + 1)(k + 2)}$，新权重 $\frac{2}{k+2}$ 就是公式在 $j = k$ 时的值。所有权重之和为 $\frac{2}{k(k + 1)} \cdot \frac{k(k + 1)}{2} = 1$。
2. 这些数相互独立，方差为 $\sigma^2$，因此 $x_k$ 的方差为 $\sigma^2 \sum_j w_j^2 = \frac{4 \sigma^2}{k^2 (k + 1)^2} \cdot \frac{k(k + 1)(2k + 1)}{6} = \frac{2(2k + 1)}{3k(k + 1)} \sigma^2$。它与 $\sigma^2/k$ 之比为 $\frac{2(2k + 1)}{3(k + 1)}$；当 $k = 1$ 时该比值为 $1$，并趋于 $\frac43$。所以这些步长在均值例子上稍差一些。
3. 在均值例子中，所有数都一样好，取相等权重最优。在一般问题中，早期迭代值远离 $x^*$，其误差的均值不为 $0$。权重随 $j$ 增大，会更快遗忘早期迭代值。
:::

::: solution exr:sgd-minibatch-small
在 $x = \bar a = 2$ 处，各单项梯度为 $2$、$1$ 和 $-3$，且 $\nabla f(2) = 0$。有放回时共有 $9$ 个有序批次。批次 $(1, 1)$、$(2, 2)$ 和 $(3, 3)$ 的梯度分别为 $2$、$1$ 和 $-3$；其余每一对各出现两次，梯度分别为 $1.5$、$-0.5$ 或 $-1$。均方为 $\frac19 (4 + 1 + 9 + 2 \cdot 2.25 + 2 \cdot 0.25 + 2 \cdot 1) = \frac{21}{9} = \frac73$，即 $\sigma^2/2$。无放回时共有 $6$ 个有序批次，每一对对应两个，梯度为 $1.5$、$-0.5$ 和 $-1$。均方为 $\frac13 (2.25 + 0.25 + 1) = \frac76$，即 $\frac{\sigma^2}{2} \cdot \frac{3 - 2}{3 - 1}$，正如 @eq:sgd-minibatch-without 所述。
:::

::: solution exr:sgd-logistic
1. 由 @eq:sgd-logistic-gradient、$\nabla f_i(x) = -\frac{y_i}{1 + e^{m_i}} a_i + \lambda x$ 和 $0 < 1/(1 + e^{m_i}) < 1$ 可得。
2. 取 $m_i = y_i \langle a_i, w \rangle > 0$，当 $t \to \infty$ 时 $f(tw) = \frac1n \sum_i \log(1 + e^{-t m_i}) \to 0$。每一项都为正，所以对任意 $x$，$f(x) > 0$ 成立。下确界 $0$ 取不到，且 $f$ 没有极小点。
3. 在 $x = 0$ 处，所有损失都为 $\log 2$，因此 $f(x^*) \le f(0) = \log 2$。损失非负，所以 $f(x^*) \ge \frac{\lambda}{2} \lVert x^* \rVert^2$。合起来，$\lVert x^* \rVert^2 \le 2 \log 2 / \lambda$。取 $\lambda = 10^{-3}$ 时，上界为 $1386$，因此 $\lVert x^* \rVert \le 37.2$。实际的 $9.91$ 大约只有它的四分之一。
:::

::: solution exr:sgd-floor
1. 取对数：$k = \log(e_0/F) / \big( -2 \log(1 - \alpha) \big)$。当 $\alpha$ 很小时，$-\log(1 - \alpha) \approx \alpha$，且 $k \approx \frac{1}{2\alpha} \log(e_0/F)$。
2. 下限分别是 $F = 0.0173028$、$0.00165203$ 和 $0.000164459$，公式给出 $k = 29.8$、$429.2$ 和 $5464.3$。
3. 比值为 $429.2/29.8 = 14.4$ 和 $5464.3/429.2 = 12.7$。因子 $1/(2\alpha)$ 给出 $10$；由于下限更低，对数增加 $\log 10 = 2.3$。
:::

::: solution exr:sgd-svrg-unbiased
均匀抽取索引，因此由 @prop:sgd-unbiased 得 $\mathbb{E}\, \nabla f_i(x) = \nabla f(x)$ 和 $\mathbb{E}\, \nabla f_i(\tilde x) = \nabla f(\tilde x)$，且 $\mathbb{E}\, v = \nabla f(x) - \nabla f(\tilde x) + \nabla f(\tilde x)$。在均值例子中，对每个 $i$ 都有 $v = (x - a_i) - (\tilde x - a_i) + (\tilde x - \bar a) = x - \bar a = \nabla f(x)$。所以每个内层步都是一步梯度下降，代价是计算两个单项梯度。对于最小二乘，$\nabla f_i(x) = a_i (\langle a_i, x \rangle - b_i)$，所以 $\nabla f_i(x) - \nabla f_i(\tilde x) = a_i a_i^{\mathsf T} (x - \tilde x)$，且 $\nabla f(x) - \nabla f(\tilde x) = H(x - \tilde x)$。用 $v - \nabla f(\tilde x)$ 减去第二项。噪声关于 $x - \tilde x$ 是线性的，并在快照处为零。
:::

::: solution exr:sgd-fragile-steps
1. 这里 $\alpha_k \le \theta < 1$，且 @prop:sgd-mean-example 的证明给出 $\mathbb{E}\, d_{k+1}^2 = (1 - \alpha_k)^2 \mathbb{E}\, d_k^2 + \alpha_k^2 \sigma^2 \ge (1 - \alpha_k)^2 \mathbb{E}\, d_k^2$。由归纳法可得结论。
2. 取 $u = \theta/(j + 1) \le \theta < \frac12$ 时，$\sum_{j=0}^{k-1} \log\big( 1 - \frac{\theta}{j + 1} \big) \ge -\theta \sum_{j=1}^k \frac1j - \theta^2 \sum_{j=1}^k \frac{1}{j^2} \ge -\theta (1 + \log k) - \frac{\theta^2 \pi^2}{6}$。乘 2 并取指数，得平方之积至少为 $c\, k^{-2\theta}$，其中 $c = e^{-2\theta - \theta^2 \pi^2/3}$。
3. 当 $\theta = 0.1$ 时，来自起点的部分按 $k^{-0.2}$ 衰减，因此缩小 $100$ 倍约需 $k = 100^5 = 10^{10}$ 步。当 $\theta = 1$ 时，步长 $\alpha_0 = 1$ 立即遗忘起点，误差为 $\sigma^2/k$。
:::

::: solution exr:sgd-convex-rate-proof
对 @eq:sgd-one-step 在 $k = 0, \dots, K - 1$ 下求和，其中 $\alpha_k = \alpha$。距离逐项相消：
$$ \mathbb{E} \lVert x_K - x^* \rVert^2 \le \lVert x_0 - x^* \rVert^2 - 2\alpha \sum_{k=0}^{K-1} \big( \mathbb{E} f(x_k) - f^* \big) + K \alpha^2 G^2 . $$
左边非负且为 $\lVert x_0 - x^* \rVert \le R$，所以 $\frac1K \sum_k (\mathbb{E} f(x_k) - f^*) \le \frac{R^2}{2\alpha K} + \frac{\alpha G^2}{2}$。取 $\alpha = R/(G\sqrt{K})$ 时，两项都等于 $RG/(2\sqrt{K})$。函数 $f$ 是凸函数，所以由 Jensen 不等式 @eq:cvxf-jensen 得每次运行中 $f(\bar x_K) \le \frac1K \sum_k f(x_k)$。对各次运行取平均，再减去 $f^*$。
:::

::: solution exr:sgd-strong-rate-proof
设 $E_k = \mathbb{E} \lVert x_k - x^* \rVert^2$，$t = k + k_0 \ge 1$。取 $\alpha_k = 1/(\mu t)$ 时，@eq:sgd-one-step-strong 变为 $E_{k+1} \le (1 - 2/t) E_k + G^2/(\mu^2 t^2)$。我们证明对每个 $k \ge 0$ 都有 $E_{k+1} \le C/t$，即当 $k + 1$ 时为 @eq:sgd-strong-rate。

如果 $t < 2$，则 $k = 0$ 且 $1 - 2/t < 0$，所以 $E_1 \le G^2/(\mu^2 t^2) \le G^2/(\mu^2 t) \le C/t$，因为 $t \ge 1$。如果 $t \ge 2$，则 $E_k \le C/(t - 1)$：当 $k = 0$ 时这是 $(k_0 - 1) E_0 \le C$，当 $k \ge 1$ 时它就是关于 $k - 1$ 的结论。由于 $1 - 2/t \ge 0$ 和 $G^2/\mu^2 \le C$，
$$ E_{k+1} \le \frac{(t - 2) C}{t (t - 1)} + \frac{C}{t^2} = \frac{C}{t} \Big( \frac{t - 2}{t - 1} + \frac1t \Big) \le \frac{C}{t} , $$
因为 $\frac1t \le \frac{1}{t - 1}$。对 $k$ 归纳，即可完成证明。当 $k_0 = 1$ 时，$C = G^2/\mu^2$。若 $f$ 是 L-光滑的，在 $x^*$ 处取 $\nabla f(x^*) = 0$ 时，由 @eq:cvxf-descent 可得每次运行中 $f(x_k) - f^* \le \frac{L}{2} \lVert x_k - x^* \rVert^2$。再取平均。
:::

::: solution exr:sgd-constant-step-proof
设 $E_k = \mathbb{E} \lVert x_k - x^* \rVert^2$，$q = 1 - 2\alpha\mu$，$F = \alpha G^2/(2\mu)$。则 $qF + \alpha^2 G^2 = F - \alpha^2 G^2 + \alpha^2 G^2 = F$。用 @eq:sgd-one-step-strong 减去此式，得 $E_{k+1} - F \le q (E_k - F)$。步长满足 $0 < \alpha \le 1/(2\mu)$，所以 $0 \le q < 1$；乘以 $q$ 后，不等号方向不变。由归纳法得 $E_k - F \le q^k (E_0 - F) \le q^k E_0$，即 @eq:sgd-constant-step。
:::

::: solution exr:sgd-svrg-rate-proof
固定一个快照$\tilde x$的周期，令$\mathbb{E}$为其内部索引的平均值。内部步骤给出
$$ \lVert x_{t+1} - x^* \rVert^2 = \lVert x_t - x^* \rVert^2 - 2\eta \langle v_t, x_t - x^* \rangle + \eta^2 \lVert v_t \rVert^2 . $$
点$x_t$只依赖于前面的下标。先对最后一个下标求和，如@eq:sgd-last-index所述：由@prop:sgd-svrg-variance得中间项的平均值为$-2\eta\, \mathbb{E} \langle \nabla f(x_t), x_t - x^* \rangle$，最后一项至多为$4L\eta^2 \big( \mathbb{E} f(x_t) - f^* + f(\tilde x) - f^* \big)$。凸性给出$\langle \nabla f(x_t), x_t - x^* \rangle \ge f(x_t) - f^*$。所以
$$ \mathbb{E} \lVert x_{t+1} - x^* \rVert^2 \le \mathbb{E} \lVert x_t - x^* \rVert^2 - 2\eta (1 - 2L\eta) \big( \mathbb{E} f(x_t) - f^* \big) + 4L\eta^2 \big( f(\tilde x) - f^* \big) . $$
对$t = 0, \dots, m - 1$求和，使用$x_0 = \tilde x$，并舍去$\mathbb{E} \lVert x_m - x^* \rVert^2 \ge 0$：
$$ 2\eta (1 - 2L\eta) \sum_{t=0}^{m-1} \big( \mathbb{E} f(x_t) - f^* \big) \le \lVert \tilde x - x^* \rVert^2 + 4Lm\eta^2 \big( f(\tilde x) - f^* \big) . $$
对于均匀的$t$，新的快照$\tilde x^+$为$x_t$，所以左边的和为$m\, (\mathbb{E} f(\tilde x^+) - f^*)$。在$x^*$处应用@eq:cvxf-strong-lower，其中$\nabla f(x^*) = 0$，$\lVert \tilde x - x^* \rVert^2 \le \frac{2}{\mu} (f(\tilde x) - f^*)$。这一步满足$1 - 2L\eta > 0$，除以$2\eta (1 - 2L\eta) m$得$\mathbb{E} f(\tilde x^+) - f^* \le \rho\, (f(\tilde x) - f^*)$。对之前的周期取平均，并对$s$用归纳法。
:::

::: solution exr:sgd-robbins-monro-paper
1. 在均值例子上运行 SGD，设定$x_{k+1} = x_k + \alpha_k \big( 0 - (x_k - a_{i_k}) \big)$，测量值$y_k = x_k - a_{i_k}$的均值为$x_k - \bar a = M(x_k)$。$M(x) = 0$的根是$\bar a$。
2. @prop:sgd-mean-example的证明得到$u_{k+1} = (1 - \alpha_k)^2 u_k + \alpha_k^2 \sigma^2$，以及$(1 - \alpha_k)^2 \le 1 - \alpha_k$对于$0 \le \alpha_k \le 1$。设$\varepsilon > 0$，并选取$K$满足$\sigma^2 \sum_{k \ge K} \alpha_k^2 < \varepsilon$。对于$k > K$，展开不等式得$u_k \le u_K \prod_{j=K}^{k-1} (1 - \alpha_j) + \varepsilon$，因为所有因子均不超过$1$。乘积至多为$\exp\big( -\sum_{j=K}^{k-1} \alpha_j \big)$，它趋于$0$。因此$\limsup u_k \le \varepsilon$对每一个$\varepsilon > 0$成立，且$u_k \to 0$。
3. 去掉噪声项：$u_k \ge e_0 \prod_{j<k} (1 - \alpha_j)^2$。所有因子均为正数，且$\alpha_j \to 0$，因此当$\alpha_j \le \frac12$时，$\log(1 - \alpha_j) \ge -2\alpha_j$。由于$\sum \alpha_j < \infty$，该乘积有正的极限，且$u_k$始终大于一个正数。
:::

::: solution exr:sgd-polyak-paper
1. 设 $d_j = x_j - \bar a$。该步骤得到 $d_{j+1} = (1 - \alpha) d_j + \alpha z_j$，对 $j$进行归纳可得该公式。
2. 对$j = 1, \dots, k$求和并除以$k$。噪声$z_s$出现在下标满足$j \ge s + 1$的项中，其总权重为$\alpha \sum_{r=0}^{k-s-1} (1 - \alpha)^r = 1 - (1 - \alpha)^{k-s}$。
3. 数值$z_s$彼此独立，均值为$0$，方差为$\sigma^2$，且$d_0$是固定的。因此交叉项的均值为$0$，并且
$$ \mathbb{E}(\bar x_k - \bar a)^2 = \Big( \frac{(1 - \alpha)(1 - (1 - \alpha)^k)}{\alpha k} d_0 \Big)^2 + \frac{\sigma^2}{k^2} \sum_{r=1}^{k} \big( 1 - (1 - \alpha)^r \big)^2 . $$
第一项不超过界限的第一项，且和中的每一项平方不超过$1$。该和至少为$k - 2 \sum_r (1 - \alpha)^r \ge k - 2/\alpha$，因此噪声部分介于$\frac{\sigma^2}{k} - \frac{2\sigma^2}{\alpha k^2}$与$\frac{\sigma^2}{k}$之间，且两边均为$\frac{\sigma^2}{k} + O(1/k^2)$。最后的迭代值接近地板$F = \alpha\sigma^2/(2 - \alpha)$，但平均值具有样本均值的误差$\sigma^2/k$，以及步长的误差$1/(k + 1)$。平均值无需递减步长即可达到该值。
:::

::: solution exr:sgd-compute-passes
这个问题的$L = 0.0844376$、$L_{\max} = 0.584083$和$f^* = 0.2883285$。梯度下降法在$86$个遍历后达到$10^{-4}$，在$221$个遍历后达到$10^{-8}$。SVRG 每周期做五个遍历，它在$15$个遍历后达到$10^{-4}$，在$25$个遍历后达到$10^{-8}$。步长为$0.1$的 SGD 在$50$个遍历内达不到$10^{-4}$：在第$10$个遍历后，它的差距介于$2.79 \cdot 10^{-4}$和$3.61 \cdot 10^{-3}$之间。步长为$0.01$时，在第$25$个遍历首次达到$10^{-4}$，在第$10$个遍历后差距介于$3.13 \cdot 10^{-5}$和$4.09 \cdot 10^{-4}$之间（`TestPassesExercise`）。对于$n = 1000$，梯度下降法的次数为$87$和$222$，SVRG 为$15$和$40$。梯度下降法的遍历数取决于$L/\mu$，而不取决于$n$。SVRG 需要的略少，因为每个周期有更多的内部步骤。SGD 的下限取决于步长和$\sigma^2$，而不取决于$n$；一个遍历包含$n$步，因此当$n$越大时，下限所需的遍历数越少。
:::

::: solution exr:sgd-compute-floor
时间平均值与下限$F = \alpha\sigma^2/(2 - \alpha)$在$\sigma^2 = 0.328754$时的数值是（`TestFloorExercise`）：

| $\alpha$ | 时间平均值 | $F$ |
| --- | --- | --- |
| $0.2$ | $0.036295$ | $0.036528$ |
| $0.1$ | $0.017152$ | $0.017303$ |
| $0.05$ | $0.0083213$ | $0.0084296$ |
| $0.02$ | $0.0032519$ | $0.0033207$ |
| $0.01$ | $0.0016048$ | $0.0016520$ |

两者相差在$3\%$以内。大约经过$1/(2\alpha)$步后，迭代会忘掉它的状态，因此起点的误差在$k = 20000$之前就消失了；从$20000$到$200000$的步骤中约有$180000 \cdot 2\alpha$个几乎独立的部分。它们的平均表现得像独立样本的平均，如大数定律所述。随着$\alpha$减小，独立部分变少，估计的误差就增大。
:::

::: solution exr:sgd-lean-mean
`Finset.mul_sum`指出$a \sum_i f(i) = \sum_i a f(i)$，这是目标。

```lean
import Mathlib

theorem sgd_mean_sum (n : ℕ) (g : Fin n → ℝ) :
    (1 / (n : ℝ)) * ∑ i, g i = ∑ i, (1 / (n : ℝ)) * g i := by
  rw [Finset.mul_sum]
```
:::
