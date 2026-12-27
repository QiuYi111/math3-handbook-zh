---
title: 练习
---

::: exercise exr:msel-mean-model {level=1}
模型通过$n$训练响应的均值$\bar y$来预测每个响应。证明其训练误差为$\frac{n-1}{n} s^2$，其中$s^2$是样本方差。若响应相互独立，均值为$\mu$，方差为$\tau^2$，则其期望测试误差为$\tau^2 (1 + 1/n)$。
:::

::: exercise exr:msel-df-ls {level=1}
设$X$为一个$n \times p$矩阵，秩为$p$，并设$H = X(X^{\mathsf T} X)^{-1} X^{\mathsf T}$。证明$\operatorname{tr} H = p$，因此有$p$列的最小二乘有$p$个自由度。@prop:msel-smoother-optimism在$p = 3$、$n = 50$和$\sigma^2 = 20$时的乐观值（偏差）是多少？
:::

::: exercise exr:msel-left-out {level=1}
求某一指定行被排除在大小为$n$的自助样本之外的概率。对$n = 50$计算该概率，并求从这个包含50辆训练汽车的样本中抽取的自助样本所排除的汽车数目的期望。
:::

::: exercise exr:msel-bias-variance-random {level=2}
证明随机点上的@thm:msel-bias-variance。设$X^0$与训练数据及$\varepsilon^0$都独立，并设$Y^0 = f(X^0) + \varepsilon^0$。证明期望测试误差为$\sigma^2 + E\big[b(X^0)^2\big] + E\big[v(X^0)\big]$，其中$b(x)$和$v(x)$分别是$\hat f(x)$的偏差和方差。这就是当$X^0$在这201个点上均匀取值时，对@fig:msel-bias-variance取平均。
:::

::: exercise exr:msel-knn-weights {level=2}
将@prop:msel-knn-bias-variance推广到带权拟合$\hat f(x_0) = \sum_{j \in N_k(x_0)} w_j y_j$，权重$w_j \ge 0$固定且总和为1。证明其方差为$\sigma^2 \sum_j w_j^2$，并说明在所有此类权重中，方差最小的情况为$w_j = 1/k$。
:::

::: exercise exr:msel-correlated {level=2}
证明当噪声的协方差矩阵是$\Sigma$而不是$\sigma^2 I$时的@prop:msel-smoother-optimism。证明$\omega = 2 \operatorname{tr}(S\Sigma)/n$。对重复行（两行具有相同的噪声），这给出什么结果？
:::

::: exercise exr:msel-distinct-once {level=2}
本题扩展了@prop:msel-bootstrap-distinct。

1. 证明某一指定行在大小为$n$的自助样本中恰好出现一次的概率为$(1 - 1/n)^{n-1}$，且这个概率趋于$1/e$。
2. 证明$(1 - 1/n)^n$随$n$增大而增大，因此@prop:msel-bootstrap-distinct的概率下降到0.632。对$1, 1 - 1/n, \dots, 1 - 1/n$这$n + 1$个数使用算术-几何平均不等式。
:::

::: exercise exr:msel-gcv-ls {level=2}
证明：对有$p$列的最小二乘，$\operatorname{GCV} = \frac{\operatorname{RSS}/n}{(1 - p/n)^2}$。在$p/n$较小时，将它和根据@eq:msel-cp得到的$C_p$作比较，其中$\hat\sigma^2 = \operatorname{RSS}/n$。
:::

::: exercise exr:msel-knn-shortcut {level=2}
设在设计点$x_i$处的 k-最近邻拟合使用$x_i$本身以及离它最近的另外$k - 1$个点，且没有距离相等的点。证明$S_{ii} = 1/k$，且$(y_i - \hat y_i)/(1 - S_{ii})$等于$y_i - m_i$，其中$m_i$是最近的另外$k - 1$个点处响应的均值。可见该捷径给出的是$(k-1)$-最近邻的留一残差，而不是$k$-最近邻的。测试`TestLOOShortcut`在50个模拟点上对$k = 5$检验这一点。
:::

::: exercise exr:msel-lean {level=2 lean=true}
用 Lean 和 Mathlib 证明@thm:msel-bias-variance的证明中所用的恒等式。

```lean
import Mathlib.Basic.Real.Basic
import Mathlib.Tactic.Ring

example (y c m : ℝ) :
    (y - c) ^ 2 = (y - m) ^ 2 + 2 * (y - m) * (m - c) + (m - c) ^ 2 := by
  sorry
```
:::

::: lean exr:msel-lean
:::

::: exercise exr:msel-ridge-cv {level=2 compute=true}
对1199个训练葡萄酒样本做岭回归，权重取$\lambda = 10^{k/20}$，$k = -40, \dots, 120$，截距不受惩罚，计算三个估计值：种子为6的10折交叉验证误差，其中每折用本折训练行自行标准化；由@alg:msel-loocv-smoother得到的留一误差；以及 GCV。各方法选择哪个权重（对应的$\operatorname{df}(\lambda)$是多少）？这三个选择的测试误差分别是多少？
:::

::: exercise exr:msel-cars-folds {level=2 compute=true}
对50辆训练汽车，把次数为1到12的多项式做10折交叉验证，折种子取1到10。每个种子选择哪个次数？这对每折5辆车说明了什么？
:::

::: exercise exr:msel-stein {level=3}
设$y = \mu + \varepsilon$。当$\varepsilon \sim N(0, \sigma^2 I)$时，设$\hat y = g(y)$，其中每个$g_i$可微，且偏导数有界。

1. 证明形式为$\operatorname{Cov}(\hat y_i, y_i) = \sigma^2 E\big[\partial g_i / \partial y_i\big]$的斯坦因引理，通过在$y_i$中进行分部积分。
2. 由@thm:msel-optimism推出$g$的自由度为$E \sum_i \partial g_i / \partial y_i$。
3. 设$g_i(y) = S_\lambda(y_i)$为软阈值化，即$X = I$时的套索。证明其自由度等于期望的非零系数个数。软阈值化在$\pm\lambda$处不可导，但它是利普希茨连续的，该引理对它仍成立。
:::

::: exercise exr:msel-cp-sigma {level=3}
本题讨论@thm:msel-cp-unbiased的$\hat\sigma^2$。

1. 设最大模型有$p$列，且$\mathbf f$位于其列空间中。证明最大模型的$\hat\sigma^2 = \operatorname{RSS}/(n - p)$具有均值$\sigma^2$，因此每个较小线性平滑器的$C_p$无偏。
2. 如果$\mathbf f$不在该列空间中，证明$E\hat\sigma^2 > \sigma^2$。这时$C_p$朝哪个方向出错？它偏向较小的模型还是较大的模型？
:::

::: exercise exr:msel-sherman-morrison {level=3}
用第二种方法证明@thm:msel-smoother-loocv。用 Sherman-Morrison 公式$(A - x x^{\mathsf T})^{-1} = A^{-1} + \frac{A^{-1} x x^{\mathsf T} A^{-1}}{1 - x^{\mathsf T} A^{-1} x}$把$\hat b_{-i} = A_{-i}^{-1}(X^{\mathsf T} y - y_i x_i)$用$\hat b$表示，并计算$y_i - x_i^{\mathsf T} \hat b_{-i}$。
:::

::: exercise exr:msel-gcv-rotation {level=3}
设$S$为对称平滑矩阵，其中$S = U D U^{\mathsf T}$的$U$正交。设$F$为$n \times n$酉傅里叶矩阵，当$j, k = 0, \dots, n-1$时其元素为$F_{jk} = e^{2\pi \mathrm{i} jk/n}/\sqrt n$，并设$W = F U^{\mathsf T}$。

1. 证明$\tilde S = W S W^{*} = F D F^{*}$是一个循环矩阵，因此其所有对角线元素都等于$\operatorname{tr}(S)/n$。
2. 设$\tilde y = W y$。证明$\lVert \tilde y - \tilde S \tilde y \rVert = \lVert y - S y \rVert$。
3. 把捷径@eq:msel-loocv-shortcut用于$\tilde y$和$\tilde S$，其中用$\lvert \cdot \rvert^2$代替平方项，证明结果为 GCV [@golub1979]。
:::

::: exercise exr:msel-aic {level=4 source=akaike1974}
在@thm:msel-aic之后完成草图，如同赤池所做。

1. 在$\hat\theta - \theta_0 \approx (nI)^{-1} \nabla\ell(\theta_0)$下，证明$-2\ell(\theta_0) + 2\ell(\hat\theta) \approx n(\hat\theta - \theta_0)^{\mathsf T} I (\hat\theta - \theta_0)$。
2. 证明$T(\hat\theta) - T(\theta_0) \approx n(\hat\theta - \theta_0)^{\mathsf T} I (\hat\theta - \theta_0)$，利用$T$在$\theta_0$处梯度为零，且其海森矩阵为$2nI$。
3. 对@sec:mle-asymptotic使用@thm:mle-asymptotic-normal的多参数形式的极限定理，证明两个差值都依分布趋于$\chi^2_p$。再利用@thm:msel-aic中关于均值的假设得出结论。
4. 当$g$不属于该模型族时，证明惩罚项变为$2\operatorname{tr}(J^{-1} K)$，其中$J$是平均 Hessian，$K$是在最佳$\theta$处单个观测的得分的协方差。
:::

::: exercise exr:msel-ambroise {level=4 source=ambroise2002}
Ambroise 和 McLachlan 研究了含有几十种组织和数千个基因的基因表达数据，其中基因被挑选出来用于分类器。

1. 结合@fig:msel-pitfall说明：即使标签与基因无关，在全部组织上做完选择后才估计的规则，其误差也可能接近0。
2. 他们提出两种补救方法：交叉验证的每一折内都进行选择；以及在每个自助样本内部进行选择、使用 Efron 和 Tibshirani 1997年论文[@efron1997]中的 .632+ 自助法。把两种方法都描述成算法，并说明每一步可以使用哪些行。
3. 证明：对没有信号且两类数量相等的数据，任何规则在一个留出行上的期望错误率都是1/2，无论该规则对其他行做了什么。
:::

## 谈谈它

- 测试集和交叉验证都选二次多项式用于汽车数据，而 AIC 选了七次多项式。你会报告哪一个？其他结果你会怎么说明？
- 一份报告称，一个分类器在40名患者和20000个基因的数据上得到了3%的交叉验证误差。在相信这一结果之前，我会问哪些问题？
- 一个标准误差法则倾向于选择更简单的模型。这是统计学上的规则，还是个人偏好？
