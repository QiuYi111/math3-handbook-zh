---
title: 练习
---

::: exercise exr:gmm-resp-hand {level=1}
直线上的混合分布$\frac12 \mathcal{N}(0, 1) + \frac12 \mathcal{N}(2, 1)$在$x = 1.5$处有一点。求它的两个责任值。证明对于该混合分布$\gamma_1(x) = 1 / (1 + e^{2x - 2})$。
:::

::: exercise exr:gmm-density-hand {level=1}
求密度$0.3 \, \mathcal{N}(0, 1) + 0.7 \, \mathcal{N}(3, 4)$在$x = 1$处的值，其中4是方差。哪个分量对这一点的责任值更大？
:::

::: exercise exr:gmm-params-hand {level=1}
计算在$p$维空间中具有$k$个分量的高斯混合模型的自由参数个数；协方差分别为：(a) 完整型，(b) 对角型，(c) 形式为$\sigma_j^2 I$，(d) 所有分量都是相同的完整型。并对$k = 3$和$p = 4$这两种情形分别求值，即企鹅数据的情况。
:::

::: exercise exr:gmm-one-normal-bounded {level=2}
@thm:gmm-unbounded中的缺陷需要两个分量。设$x_1, \dots, x_n \in \mathbb{R}^p$的均值为$\bar x$，协方差为$S$（除数为$n$）。

1. 利用@thm:gmm-m-step在$k = 1$的情形，证明当$S$正定时，单个正态分布的对数似然至多为$-\frac{n}{2} \big( \log\det(2\pi S) + p \big)$。
2. 证明当各点位于一个超平面上时，该对数似然没有上界。
:::

::: exercise exr:gmm-elbo-kl {level=2}
设$Z$服从分布$q$，并令$Y = f(x, Z; \theta) / q(Z)$。将Jensen不等式（@thm:jensen）应用于$\log Y$，证明@prop:gmm-elbo中的不等式$F(q, \theta) \le \ell(\theta)$。要得到等号成立的情形，这条路线还需要什么条件？
:::

::: exercise exr:gmm-label-switching {level=2}
1. 在直线上，证明参数$(\pi, \mu, \sigma^2)$和$(1 - \pi, \mu, \sigma^2)$对每个$\pi$都给出相同的密度。参数取$k = 2$时，该模型是否可识别？
2. 设$\theta$为一个拟合，$k = 2$，$\sigma$为标签互换。证明$\theta$与$\theta^\sigma$逐项取平均后，得到两个相等分量的混合。对于@sec:gmm-opening中等待时间的拟合，求出该分量的均值和方差，并说明为什么在不同运行之间平均拟合结果需要谨慎。
:::

::: exercise exr:gmm-weights-lagrange {level=2}
用拉格朗日乘数法推导@eq:gmm-m-step中的权重。在约束$\sum_j \pi_j = 1$下最大化$\sum_j N_j \log \pi_j$，先忽略约束$\pi_j \ge 0$，然后再验证它们成立。为什么@thm:gmm-m-step的证明（使用了$\log u \le u - 1$）不需要二阶检验？
:::

::: exercise exr:gmm-fisher {level=3}
设$\theta$在$\mathbb{R}^d$的一个开子集中变化，且$f(x, z; \theta)$在$\theta$上可导。

1. 证明Fisher恒等式：$\ell$在$\theta'$处的梯度等于$Q(\cdot \mid \theta')$在$\theta'$处的梯度。
2. 由此推出：若$\theta'$使$Q(\cdot \mid \theta')$最大，则$\theta'$是$\ell$的驻点。
3. 广义EM算法的一步取一步梯度更新$\theta_{t+1} = \theta_t + s \nabla_\theta Q(\theta_t \mid \theta_t)$。这一步用$\ell$如何表示？
:::

::: exercise exr:gmm-m-step-calculus {level=3}
1. 令@eq:gmm-q-mixture的梯度为0，推导出@eq:gmm-m-step。利用$\partial \log\det\Sigma / \partial \Sigma = \Sigma^{-1}$，把迹项写成$P = \Sigma^{-1}$的函数。
2. 设$S$为半正定矩阵，其特征向量为$U$，特征值为$\lambda_l$，且设$\varepsilon > 0$。证明$\Sigma_\varepsilon = U \operatorname{diag}(\max(\lambda_l, \varepsilon)) U^{\mathsf T}$在所有特征值不小于$\varepsilon$的$\Sigma$中最小化$g(\Sigma) = \log\det\Sigma + \operatorname{tr}(\Sigma^{-1} S)$。提示：以$P = \Sigma^{-1}$表示时，$g$是凸函数，约束条件为$P \preceq \varepsilon^{-1} I$。
:::

::: exercise exr:gmm-hard-unequal {level=3}
取协方差为$\Sigma_j = \sigma^2 I$、权重$\pi_1, \dots, \pi_k > 0$固定且不全相等的混合模型。

1. 证明@thm:gmm-hard-limit的第一部分仍然成立：在极限$\sigma \to 0$下，权重无关紧要。
2. 对于$k = 2$及固定的$\sigma$，证明$\gamma_1(x) = \frac12$位于一个垂直于$\mu_2 - \mu_1$的超平面内。求其到均值点中点的距离，并判断它朝向哪个均值移动。
:::

::: exercise exr:gmm-missing-factor {level=3}
在@thm:gmm-missing-normal的设定下，将观测数据的密度写成$\prod_{i} f(x_i) \prod_{i \in O} f(y_i \mid x_i)$，其中$f(x_i)$是$x_i$的正态密度，$f(y_i \mid x_i)$是条件密度。使用参数$\mu_x$、$\sigma_{xx}$、$\alpha = \mu_y - \beta\mu_x$、$\beta$和$\tau^2$。

1. 证明两个乘积分别具有独立的参数，并分别求其最大值。
2. 推导可知，EM在@thm:gmm-missing-normal中的极限是最大似然估计。
3. 对于Auto MPG数据，给出$\hat\mu_y$以及该估计值中马力与重量的相关系数。
:::

::: exercise exr:gmm-dlr-rate {level=4 source=dempster1977}
设$M$为EM映射，$\theta_{t+1} = M(\theta_t)$在内部存在不动点$\theta^*$，其中所有函数均为二阶可导。设$I_c = -\nabla^2_\theta Q(\theta^* \mid \theta^*)$和$I_o = -\nabla^2 \ell(\theta^*)$均为正定矩阵。证明$M$在$\theta^*$处的导数为$J = I - I_c^{-1} I_o$，且其特征值位于$[0, 1)$内。将$I_c - I_o$解释为潜变量所隐藏的信息。
:::

::: exercise exr:gmm-wu {level=4 source=wu1983}
证明@thm:gmm-wu。首先证明M步映射是闭合的：若$\theta_t \to \bar\theta$和$\theta_{t+1} \to \tilde\theta$沿一个子列收敛，则$\tilde\theta$最大化$Q(\cdot \mid \bar\theta)$。然后使用@thm:gmm-em-ascent和@exr:gmm-fisher。
:::

::: exercise exr:gmm-bic-faithful {level=2 compute=true}
用$k = 1, \dots, 5$拟合老忠实喷泉的221次测得的喷发数据，每次取从packages里的`NewRng(1)`出发的20次运行中的最佳结果，使用包`cluster`，并设下限$10^{-6}$。打印$\ell_k$和BIC，以及$k = 3$和$k = 4$时的权重与均值。当$k = 2$的拟合中$k$增大到3时，哪个分量会分裂？
:::

::: exercise exr:gmm-waits-bic {level=2 compute=true}
对直线上299个等待时间重复@exr:gmm-bic-faithful，使用$k = 1, \dots, 4$以及@alg:gmm-bic的规则。哪个$k$的BIC最小？打印在$k = 4$处被规则剔除的各次运行的权重、均值和方差，并用@thm:gmm-unbounded解释它们。然后从这样一次运行出发，以$10^{-7}$为下界重新运行EM，并将其BIC与最小的BIC比较。
:::

::: exercise exr:gmm-penguins-doubt {level=2 compute=true}
按@sec:gmm-hard中的方法，用$k = 3$拟合标准化后的企鹅数据，取从`NewRng(1)`出发的20次运行中的最佳结果。打印责任值低于0.9的8只鸟中责任值最大的8只，并附上它们的种类和责任值。然后如第7章那样用$k = 3$运行k均值聚类，并打印两种聚类结果的调整兰德指数。
:::

::: exercise exr:gmm-auto-rate {level=3 compute=true}
对于自动油耗，使用$x$的重量和$y$的马力，构造证明@thm:gmm-missing-normal中的矩阵$A$和$C$。打印$J = A^{-1} C$及其特征值，并与$m / n$进行比较。运行@alg:gmm-em-missing的均值填补法，每步后打印$\beta$的误差以及连续误差的比值。
:::

::: exercise exr:gmm-lean-log {level=2 lean=true}
在Lean与Mathlib中，对$x > 0$证明$\log x \le x - 1$，即Gibbs不等式和M步背后的不等式。Mathlib中已有该结论`Real.log_le_sub_one_of_pos`。另请从$y + 1 \le e^y$出发给出证明，该不等式即`Real.add_one_le_exp`，取$y = \log x$。

```lean
import Mathlib.Analysis.SpecialFunctions.Log.Basic
import Mathlib.Tactic.Linarith

theorem gmm_log_le_sub_one (x : ℝ) (hx : 0 < x) : Real.log x ≤ x - 1 := by
  sorry
```
:::

::: lean exr:gmm-lean-log
:::

## 讨论

- BIC为老忠实喷泉选出了四个分量。你会向地质学家报告有四种喷发类型吗？
- 高斯混合模型的概率是无界的，但期望最大化（EM）算法仍能给出合理的拟合结果。最大似然原理有错，还是数据模型的问题？
- 这份调查有30%的答案缺失。在什么情况下你可以信任EM估计值？
