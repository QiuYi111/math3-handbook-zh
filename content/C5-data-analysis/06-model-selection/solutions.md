---
title: 答案与解法
---

## 自测题

::: answer chk:msel-opening
1. 更大。均值拟合是0次拟合，它的列在直线的列之中，所以直线的训练误差至多等于均值的训练误差。
2. 11次最小二乘拟合也是次数不超过12的多项式。12次拟合在包含它的集合上使RSS最小。
3. 不对。在马力不超过200的332辆测试汽车上，2次拟合的测试误差为19.6，12次拟合为1786。12次拟合的曲线还在训练汽车之间来回摆动。
:::

::: answer chk:msel-bias-variance
1. 偏差是 $-f(x_0)$，方差是 0。
2. $\sigma^2 p / n$，因为$x_i$处的方差为$\sigma^2 \lVert s(x_i) \rVert^2$。这里$s(x_i)$是帽子矩阵$H$的第$i$行，并且$\sum_i \lVert s(x_i) \rVert^2 = \operatorname{tr}(H^{\mathsf T} H) = \operatorname{tr} H = p$。
3. 当$k = n$时，集合$N_n(x_0)$包含所有行，因此拟合在每一点上都是$\bar y$，也就是对常数列做最小二乘拟合。
:::

::: answer chk:msel-optimism
1. 训练误差为0，$S = I$的迹为$n$，乐观性为$2\sigma^2$：样本内误差为$E(y^0_i - y_i)^2 = 2\sigma^2$。
2. 非零系数的集合取决于$y$，因此当$S$固定时，lasso不是$Sy$的。所以@prop:msel-smoother-optimism不适用。@exr:msel-stein表明，对于$X = I$，平均值中的计数仍然正确。
3. 并不只是因为这个原因。$\operatorname{tr} S$增加1，会使$C_p$增加$2\hat\sigma^2/n = 0.00069$，而两个相似模型之间$C_p$的噪声大于0.001。
:::

::: answer chk:msel-criteria
1. 对于AIC，$-2\ell$必须下降超过2。对于BIC，必须下降超过$\log 100 = 4.61$。
2. @eq:msel-gauss-loglik中其余各项对同一批行上的所有模型都相同。所以一个模型只能通过$n \log \operatorname{RSS}$凭RSS获胜，起作用的是RSS的比值，而不是它们的差。
3. 不对。$\log \text{mpg}$的密度与mpg的密度相差雅可比因子$1/\text{mpg}$，所以两者的对数似然不在同一尺度上。比较之前，先给$\log \text{mpg}$模型的AIC加上$2\sum_i \log y_i$。
:::

::: answer chk:msel-cv
1. $9 \cdot 100 = 900$行。
2. $\operatorname{tr}(H)/n = p/n$.
3. 标准化时，均值和尺度用到了每一行的测量值。如果留出的行也参与其中，一个折叠的拟合就依赖于这些行，这是在@pit:msel-select-outside中所述选择的一种轻微形式。
:::

::: answer chk:msel-pitfalls
1. 第一折留出的120款葡萄酒。
2. 在每个折叠中，无论$m$是什么，选出的特征对被留出的行来说都是噪声。被留出行的标签与筛选规则看到的一切都独立。
3. 每个外层折叠运行$10 \cdot 20 = 200$次拟合和1次重新拟合，共$5 \cdot 201 = 1005$次拟合。在所有行上确定最终模型还需201次。
:::

::: answer chk:msel-bootstrap
1. 约$50(1 - 0.364) = 31.8$辆不同的汽车。
2. 在简单估计中，样本中的一行就是它自己的最近邻，所以它的损失为0，约63%的行的得分为0。在$\widehat{\operatorname{Err}}^{(1)}$中，每一行都由不包含它的样本预测，所以它永远不会预测自己。
3. 不对。训练误差为0，所以$\widehat{\operatorname{Err}}^{(.632)} = 0.632\,\widehat{\operatorname{Err}}^{(1)}$，而这个拟合的诚实估计值接近$\widehat{\operatorname{Err}}^{(1)}$或更大。当拟合严重过拟合时，.632估计量会偏小。
:::

## 练习题

::: solution exr:msel-mean-model
训练误差为$\frac1n\sum_i (y_i - \bar y)^2 = \frac{n-1}{n} s^2$。对于与数据独立的新的$Y^0$，$Y^0 - \bar y$的均值为0，方差为$\tau^2 + \tau^2/n$。因此期望测试误差为$\tau^2(1 + 1/n)$，期望训练误差为$\tau^2 (n-1)/n$。
:::

::: solution exr:msel-df-ls
$\operatorname{tr} H = \operatorname{tr}\big((X^{\mathsf T} X)^{-1} X^{\mathsf T} X\big) = \operatorname{tr} I_p = p$，由$\operatorname{tr}(AB) = \operatorname{tr}(BA)$得出。乐观性为$2 \cdot 20 \cdot 3 / 50 = 2.4$。
:::

::: solution exr:msel-left-out
每次的抽样（共$n$次）都以概率$1 - 1/n$漏掉该行，因此该行被留出的概率为$(1 - 1/n)^n$。对于$n = 50$，这个概率是0.364，一个样本大约会留出$50 \cdot 0.364 = 18.2$辆汽车。
:::

::: solution exr:msel-bias-variance-random
在给定$X^0 = x$的条件下。@thm:msel-bias-variance在这里适用，取$x_0 = x$，因为$X^0$与训练数据和$\varepsilon^0$都独立。条件误差为$\sigma^2 + b(x)^2 + v(x)$。再对$X^0$取平均。由于$X^0$在201个点上均匀分布，平均值就是这些点上的平均。
:::

::: solution exr:msel-knn-weights
拟合是$N_k(x_0)$上带权重$s_j = w_j$的线性平滑器，所以由@eq:msel-smoother-bv，其方差为$\sigma^2 \sum_j w_j^2$。由柯西-施瓦茨不等式，$1 = (\sum_j w_j)^2 \le k \sum_j w_j^2$，当且仅当所有$w_j$相等时取等号。所以最小方差是$\sigma^2/k$。
:::

::: solution exr:msel-correlated
现在 $\operatorname{Cov}(\hat y_i, y_i) = \sum_j S_{ij} \Sigma_{ji} = (S\Sigma)_{ii}$。@thm:msel-optimism的证明只用了$E\varepsilon_i = 0$以及$y^0$对$y$的独立性；把$\sigma^2$换成$\operatorname{Var}\varepsilon_i = \Sigma_{ii}$后，证明仍成立。所以 $\omega = 2\operatorname{tr}(S\Sigma)/n$。若两行共享噪声，则对这一对有$\Sigma_{ij} = \sigma^2$，乐观度增加$2\sigma^2 (S_{ij} + S_{ji})/n$。用孪生行预测某一行的拟合，在训练数据上看起来比实际更好。
:::

::: solution exr:msel-distinct-once
1. 抽中该行的次数服从二项分布，共有$n$次试验，每次的概率为$1/n$。因此结果为 1 的概率是$n \cdot \frac1n (1 - 1/n)^{n-1} = (1 - 1/n)^{n-1}$。这等于$(1 - 1/n)^n / (1 - 1/n) \to e^{-1}$。
2. 这$n + 1$个数的几何平均是$(1 - 1/n)^{n/(n+1)}$，算术平均是$\frac{1 + n - 1}{n + 1} = \frac{n}{n+1} = 1 - \frac{1}{n+1}$。所以$(1 - 1/n)^{n/(n+1)} \le 1 - 1/(n+1)$，两边取$n + 1$次幂得$(1 - 1/n)^n \le (1 - 1/(n+1))^{n+1}$。
:::

::: solution exr:msel-gcv-ls
对最小二乘，$S = H$，且$\operatorname{tr} H = p$，所以$\operatorname{GCV} = \frac{\operatorname{RSS}/n}{(1 - p/n)^2}$。当$p/n$很小时，$(1 - p/n)^{-2} \approx 1 + 2p/n$，且$\operatorname{GCV} \approx \frac{\operatorname{RSS}}{n} + \frac{2p}{n} \cdot \frac{\operatorname{RSS}}{n}$。这就是$C_p$，其中$\hat\sigma^2 = \operatorname{RSS}/n$。
:::

::: solution exr:msel-knn-shortcut
第$x_i$行是$N_k(x_i)$中的$k$个点之一，权重为$1/k$，所以$S_{ii} = 1/k$。于是$\hat y_i = y_i/k + \frac{k-1}{k} m_i$，并且
$$ \frac{y_i - \hat y_i}{1 - 1/k} = \frac{\frac{k-1}{k}(y_i - m_i)}{\frac{k-1}{k}} = y_i - m_i . $$
在$x_i$处，$k$近邻的留一拟合使用最近的$k$个其他点并有差异，所以两者不同。
:::

::: solution exr:msel-lean
该恒等式是关于三个实变量的多项式恒等式，因此`ring`证明了它。该证明通过了这本手册所用 Mathlib 的检查。

```lean
import Mathlib.Basic.Real.Basic
import Mathlib.Tactic.Ring

example (y c m : ℝ) :
    (y - c) ^ 2 = (y - m) ^ 2 + 2 * (y - m) * (m - c) + (m - c) ^ 2 := by
  ring
```
:::

::: solution exr:msel-ridge-cv
测试`TestRidgeCV`计算三条曲线。10折交叉验证选$\lambda = 39.8$，此时$\operatorname{df}(\lambda) = 10.12$，误差为0.4225。留一法选$\lambda = 44.7$，此时$\operatorname{df}(\lambda) = 10.03$，误差为0.4215。GCV 选$\lambda = 35.5$，此时$\operatorname{df}(\lambda) = 10.20$，误差为0.4199，与@sec:msel-optimism中的$C_p$权重相同。三种选择的测试误差都是0.433。留一法和 GCV 使用全部1199款葡萄酒的缩放，这种缩放只用到测量值；而10折交叉验证的选择在两种缩放下相同。有1199行时，三种估计很接近，它们选出的拟合几乎一样。
:::

::: solution exr:msel-cars-folds
种子1到6以及8到10选择2次多项式，种子7选择1次多项式。每折有五辆车，一辆残差较大的车就可能让某一折的误差变化很大，从而改变在两种相近次数之间的选择。测试`TestCarsCV`检查这十种选择。
:::

::: solution exr:msel-stein
1. 用$\varphi$表示方差为$\sigma^2$的正态密度。固定其他坐标时，$\operatorname{Cov}(g_i, y_i) = E[g_i(y)(y_i - \mu_i)]$，且$(y_i - \mu_i)\varphi(y_i - \mu_i) = -\sigma^2 \varphi'(y_i - \mu_i)$。在$y_i$中分部积分，把导数移到$g_i$上；由于$g_i$至多线性增长，边界项为 0。所以$\operatorname{Cov}(g_i, y_i) = \sigma^2 E[\partial g_i/\partial y_i]$。
2. 由@thm:msel-optimism，$\omega = \frac{2}{n}\sum_i \operatorname{Cov}(\hat y_i, y_i) = \frac{2\sigma^2}{n} E\sum_i \partial g_i/\partial y_i$。与$2\sigma^2 \operatorname{df}/n$比较。
3. $S_\lambda(t)$的导数在$\lvert t \rvert > \lambda$时为 1，在$\lvert t \rvert < \lambda$时为 0。因此，除一个概率为 0 的集合外，$\sum_i \partial g_i/\partial y_i$就是非零系数的个数。
:::

::: solution exr:msel-cp-sigma
1. 若$\mathbf f = X\beta$，则$y - Hy = (I - H)\varepsilon$，且$E\lVert (I - H)\varepsilon \rVert^2 = \sigma^2 \operatorname{tr}(I - H) = \sigma^2(n - p)$。于是该定理适用于每个平滑器，因为它只需要$E\hat\sigma^2 = \sigma^2$。
2. 现在$y - Hy = (I - H)\mathbf f + (I - H)\varepsilon$，且$E\operatorname{RSS} = \lVert (I - H)\mathbf f \rVert^2 + \sigma^2(n - p) > \sigma^2 (n-p)$。所以$E\hat\sigma^2 > \sigma^2$，而$C_p$比样本内误差高估了$2(E\hat\sigma^2 - \sigma^2)\operatorname{tr}(S)/n$。这个超出量随$\operatorname{tr} S$增大，所以$C_p$偏向更小的模型。
:::

::: solution exr:msel-sherman-morrison
令$h = S_{ii} = x_i^{\mathsf T} A^{-1} x_i$，并令$u = A^{-1} x_i$。由公式得$A_{-i}^{-1} = A^{-1} + u u^{\mathsf T}/(1 - h)$。所以
$$ \hat b_{-i} = \Big(A^{-1} + \frac{u u^{\mathsf T}}{1 - h}\Big)(X^{\mathsf T} y - y_i x_i) = \hat b - y_i u + \frac{u\,(\hat y_i - h y_i)}{1 - h} , $$
利用$u^{\mathsf T} X^{\mathsf T} y = x_i^{\mathsf T} \hat b = \hat y_i$和$u^{\mathsf T} x_i = h$。然后$x_i^{\mathsf T} \hat b_{-i} = \hat y_i - h y_i + \frac{h(\hat y_i - h y_i)}{1 - h} = \frac{\hat y_i - h y_i}{1 - h}$。因此$y_i - x_i^{\mathsf T}\hat b_{-i} = \frac{y_i - h y_i - \hat y_i + h y_i}{1 - h} = \frac{y_i - \hat y_i}{1 - h}$。
:::

::: solution exr:msel-gcv-rotation
1. $\tilde S = W S W^{*} = F U^{\mathsf T} U D U^{\mathsf T} U F^{*} = F D F^{*}$。$F D F^{*}$的第$(j, l)$项是$\frac1n \sum_k d_k e^{2\pi \mathrm{i} k(j - l)/n}$，它只取决于$j - l$模$n$的值。所以$\tilde S$是循环矩阵，其对角元都等于$\frac1n \sum_k d_k = \operatorname{tr}(S)/n$。
2. $\tilde y - \tilde S\tilde y = W(y - Sy)$，且$W$是酉矩阵。
3. 使用$\tilde S_{ii} = \operatorname{tr}(S)/n$可由第2部分得到$\frac1n\sum_i \lvert \tilde y_i - (\tilde S\tilde y)_i \rvert^2 / (1 - \operatorname{tr}(S)/n)^2 = \frac{\lVert y - Sy \rVert^2/n}{(1 - \operatorname{tr}(S)/n)^2}$，这是GCV。旋转使每行的影响均匀分布，因此没有一行具有异常大的$S_{ii}$。
:::

::: solution exr:msel-aic
1. 将$\ell$在$\hat\theta$处展开，其中$\nabla\ell(\hat\theta) = 0$：$\ell(\theta_0) \approx \ell(\hat\theta) - \frac12 (\hat\theta - \theta_0)^{\mathsf T} J_n (\hat\theta - \theta_0)$，并且由大数定律，$J_n = -\nabla^2 \ell \approx nI$。
2. $T(\theta) = -2n E\log f_\theta(Z)$在$\theta_0$处的梯度为0，因为$\theta_0$最小化了$D(g \,\|\, f_\theta)$，且Hessian矩阵为$2nI$。二次展开可得该结论。
3. 由@sec:mle-asymptotic中@thm:mle-asymptotic-normal的多参数形式，$\sqrt n(\hat\theta - \theta_0)$依分布收敛到$N(0, I^{-1})$，所以$n(\hat\theta - \theta_0)^{\mathsf T} I (\hat\theta - \theta_0)$收敛到$\chi^2_p$的分布，其均值为$p$。由第1部分和第2部分，$2\ell(\hat\theta) - 2\ell(\theta_0)$和$T(\hat\theta) - T(\theta_0)$与这种形式之差是依概率趋于 0 的项，所以它们有相同的极限分布。由@thm:msel-aic的假设，它们的均值收敛到$p$，所以$E[-2\ell(\hat\theta)] = T(\theta_0) - p + o(1)$且$E\,T(\hat\theta) = T(\theta_0) + p + o(1)$。两式相减。
4. 现在$\sqrt n(\hat\theta - \theta^*)$趋于$N(0, J^{-1} K J^{-1})$，而以矩阵$J$为矩阵的每个二次型的极限均值是$\operatorname{tr}(J \cdot J^{-1} K J^{-1}) = \operatorname{tr}(J^{-1} K)$。在正确模型中，$K = J = I$，惩罚项又是$2p$。
:::

::: solution exr:msel-ambroise
1. 在成千上万的噪声基因和少数组织的情况下，一些基因只是偶然地将给定组织分为两类。对所有组织进行选择会发现这些基因，它们也能将预留的组织区分开来，因为这些组织曾参与了选择过程。@fig:msel-pitfall显示，使用1000个特征中的100个时，误差降至0.010。
2. 在折内：对每一折，用其他组织来选择基因并拟合规则，再统计这一折上的错误。自助法（Bootstrap）：对每个样本，只用该样本来选择基因并拟合规则，再在被该样本遗漏的组织上测量。然后用 Efron 和 Tibshirani [@efron1997] 的 .632+ 权重与训练误差结合。两种方法中，留出的组织都只用来统计错误。
3. 留出的标签与基因及其他所有行无关，因此它与预测$\hat c$独立。然后$P(\text{error}) = P(\hat c = 0)P(\text{label} = 1) + P(\hat c = 1)P(\text{label} = 0) = \frac12$。
:::
