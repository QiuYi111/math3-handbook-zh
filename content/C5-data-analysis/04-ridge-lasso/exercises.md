---
title: 练习
---

::: exercise exr:rgl-one-variable {level=1}
设$X$有$x \ne 0$列。证明套索回归给出$\hat\beta_\lambda = x^{\mathsf T} y / (x^{\mathsf T} x + \lambda)$，且这等于最小二乘系数乘以$\operatorname{df}(\lambda)$。当$\lambda$为何值时，它等于最小二乘系数的一半？
:::

::: exercise exr:rgl-soft-numbers {level=1}
设$X^{\mathsf T} X = n I$为三列矩阵，最小二乘系数为$z = (3, -0.5, 1.2)$。给出$\lambda = 1$的套索（lasso）解、$\lambda = n$的岭回归（ridge）解，以及在阈值1下的硬阈值（hard thresholding）解。哪一个解的1范数最小？
:::

::: exercise exr:rgl-augmented {level=1}
证明岭估计量@eq:rgl-ridge是矩阵$X$的最小二乘估计量，该矩阵在其下方追加了$p$行$\sqrt{\lambda} I$，并追加了向量$y$，其中包含$p$个零。为何当$\lambda > 0$成立时，该矩阵对任意$X$均有线性无关的列？
:::

::: exercise exr:rgl-equal-columns {level=1}
设$X$有两个相等的列$x_1 = x_2 = x$。证明套索回归使其系数相等，均为$\frac12 x^{\mathsf T} y / (x^{\mathsf T} x + \lambda/2)$。与套索回归相比，后者可能以多种方式分割权重（@exr:rgl-unique）。
:::

::: exercise exr:rgl-lambda-max {level=1}
设 $n = 4$，设 $X$的列分别为 $(1, 1, -1, -1)$和 $(1, -1, 1, -1)$，且设 $y = (3, 1, -1, -3)$。计算 $\lambda_{\max}$，并求 $\lambda = \frac12$的套索解。检验你的解是否满足 @eq:rgl-kkt。
:::

::: exercise exr:rgl-wine-df {level=1 compute=true}
用二分法在训练葡萄酒数据上，求出正则化权重$\lambda$，使用$\operatorname{df}(\lambda) = 5$作为正则化参数，在@eq:rgl-df上进行二分搜索。其测试误差是多少？与进入套索路径前五项测量的最小二乘拟合结果相比如何？
:::

::: exercise exr:rgl-df-derivative {level=2}
再次证明@thm:rgl-effective-df，无需使用$X$的奇异值分解：利用$X^{\mathsf T} X$的特征值$\mu_j$以及恒等式$\operatorname{tr} H_\lambda = \operatorname{tr}\big( (X^{\mathsf T} X + \lambda I)^{-1} X^{\mathsf T} X \big)$。然后证明$\operatorname{df}'(\lambda) = -\sum_j \mu_j / (\mu_j + \lambda)^2$，并说明$\operatorname{df}$在$[0, \infty)$上是凸的。
:::

::: exercise exr:rgl-posterior-cov {level=2}
设$X$的秩为$p$，并具有薄的奇异值分解$X = UDV^{\mathsf T}$。在@prop:rgl-ridge-prior的第二部分中，将后验协方差$\sigma^2 (X^{\mathsf T} X + \lambda I)^{-1}$用$V$和$d_j$表示。证明对于每个单位向量$w$，$w^{\mathsf T} \beta$的后验方差小于$\sigma^2 w^{\mathsf T} (X^{\mathsf T} X)^{-1} w$。当$\tau \to \infty$趋于无穷时，后验均值的极限是什么？
:::

::: exercise exr:rgl-prior-lasso {level=2}
在@prop:rgl-ridge-prior的第二部分中，给每个$\beta_j$赋予独立的拉普拉斯先验，其密度为$\frac{1}{2\tau} e^{-\lvert b \rvert / \tau}$。证明后验模式满足@eq:rgl-lasso且具有$\lambda = \sigma^2 / (n\tau)$。在只有一个系数的模型$X = \mathbf{1}$和$n = 1$中，解释当$y \ne 0$时，后验均值不为0，而当$\lvert y \rvert$较小时，模式为0。
:::

::: exercise exr:rgl-orthonormal-net {level=2}
设 $X^{\mathsf T} X = nI$ 和 $z = X^{\mathsf T} y / n$。证明弹性网 @eq:rgl-elastic-net 的解为
$$ \hat b_j = \frac{S_{\lambda\alpha}(z_j)}{1 + \lambda(1 - \alpha)} . $$
与@thm:rgl-orthonormal比较：哪些系数为0，其他系数是如何被压缩的？
:::

::: exercise exr:rgl-elastic-update {level=2}
证明弹性网的坐标更新为
$$ b_j = \frac{S_{\lambda\alpha}\big( x_j^{\mathsf T} r_j / n \big)}{\lVert x_j \rVert^2 / n + \lambda(1 - \alpha)} , $$
依照@prop:rgl-coordinate-update的记号，当$\alpha < 1$成立时，证明在最优解处两个相等的列所对应的系数相等。
:::

::: exercise exr:rgl-wine-raw {level=2 compute=true}
用LARS方法拟合葡萄酒的lasso路径，使用其自身单位下的中心化测量值，不除以$s_j$。哪四个测量值最先进入模型？$\lambda_{\max}$是多少？与@fig:rgl-lasso-path比较，并用@pit:ols-ridge-scale解释两者的差异。
:::

::: exercise exr:rgl-wine-seed {level=2 compute=true}
用种子为5的相同规则从测试集中重复@fig:rgl-test-error。哪些权重的测试误差最小？所选的lasso保留了哪些测量值？前四个lasso路径的测量值会发生变化吗？
:::

::: exercise exr:rgl-wine-path {level=2 compute=true}
对@sec:rgl-coordinate中的100个权重使用带热启动的坐标下降法。记录每个系数离开0的顺序以及每次更新权重时的测试误差，并将该顺序与@sec:rgl-path中的结点进行对比。每个权重需要多少轮迭代？
:::

::: exercise exr:rgl-lean {level=2 lean=true}
在 Lean 中，使用 Mathlib 证明：对任意实矩阵 $X$ 和任意 $t > 0$，$X^{\mathsf T} X + t I$是正定的。因此，岭估计量 @eq:rgl-ridge存在。使用 `Matrix.posSemidef_conjTranspose_mul_self` 和 `Matrix.PosDef.posSemidef_add`。

```lean
import Mathlib.LinearAlgebra.Matrix.PosDef
import Mathlib.Algebra.Order.Star.Real

open Matrix

example {n p : ℕ} (X : Matrix (Fin n) (Fin p) ℝ) {t : ℝ} (ht : 0 < t) :
    (Xᵀ * X + t • (1 : Matrix (Fin p) (Fin p) ℝ)).PosDef := by
  sorry
```
:::

::: lean exr:rgl-lean
:::

::: exercise exr:rgl-kkt-direct {level=3}
证明@thm:rgl-lasso-kkt无需使用次微分。对于“仅当”方向，将$F(\hat b + t e_j)$与$F(\hat b)$在$t$为正负小量时进行比较。对于“当且仅当”方向，由@eq:rgl-kkt可知对每一个$b$都有$F(b) - F(\hat b) \ge \frac{1}{2n} \lVert X(b - \hat b) \rVert^2$。
:::

::: exercise exr:rgl-unique {level=3}
设$E$为@prop:rgl-fit-unique的集合，且假设矩阵$X_E$的列向量线性无关。证明套索回归有唯一最小化解，且该解是向量@eq:rgl-piece，其中包含$A = E$，并具有符号$s_j = x_j^{\mathsf T} r / (n\lambda)$。给出一个两列的例子，其中矩阵$X_E$的列向量线性相关，此时最小化解不唯一。
:::

::: exercise exr:rgl-path-two {level=3}
令$X^{\mathsf T} X / n = \begin{bmatrix} 1 & \rho \\ \rho & 1 \end{bmatrix}$与$0 < \rho < 1$相联，且$X^{\mathsf T} y / n = (c_1, c_2)$与$c_1 > c_2 > 0$相联。通过@eq:rgl-piece计算整个套索路径：即第二个系数进入的结点以及两段曲线。证明当$c_2 > \rho c_1$成立时，第二个系数以正号进入，当$c_2 < \rho c_1$成立时以负号进入，尽管其列与$y$具有正的协方差。
:::

::: exercise exr:rgl-fast-rate {level=3}
证明@prop:rgl-fast-rate。由@eq:rgl-basic和$\lVert \beta^* \rVert_1 - \lVert \hat\beta_\lambda \rVert_1 \le \sum_{j \in S} \lvert \Delta_j \rvert - \sum_{j \notin S} \lvert \Delta_j \rvert$可知，$\Delta$位于@def:rgl-restricted-eigenvalue的锥内。然后使用$\sum_{j \in S} \lvert \Delta_j \rvert \le \sqrt{k} \lVert \Delta \rVert$。
:::

::: exercise exr:rgl-tibshirani {level=4 source=tibshirani1996}
R. Tibshirani 将套索回归（lasso）定义为在约束条件$\lVert b \rVert_1 \le t$下的最小二乘法。

1. 证明：对每一个$\lambda > 0$，都存在一个$t$，使两者的解集相同；并且对每一个小于最小二乘解的最小1-范数的$t > 0$，都存在这样的$\lambda$。使用@thm:rgl-lasso-kkt及KKT条件。
2. 证明：$\lVert b \rVert_1 \le t$成立当且仅当对所有$2^p$个符号向量$s$，都有$s^{\mathsf T} b \le t$成立，因此该问题是一个二次规划问题。
3. 对于正交列向量，求$\lambda$作为$t$的函数。
:::

::: exercise exr:rgl-lars {level=4 source=efron2004}
没有使用套索修正时，最小角度回归永远不会剔除一个变量。

1. 证明：沿@alg:rgl-lars的方向$d_A$移动时，所有有效协方差以相同速率下降，因此它们的绝对值保持相等。
2. 推导第4行的步骤：由$C = \lambda$可知，下一个变量在$\gamma = \min^+ \{ (C - c_k)/(1 - a_k), (C + c_k)/(1 + a_k) \}$处进入，其中$k \notin A$，$\min^+$取最小正值。
3. 说明若没有第9行，某段上的系数可能改变符号，且此时结果将违反@eq:rgl-kkt。因此，两条路径在首次出现符号变化前保持一致。
:::

## 谈谈它

- 在400款测试葡萄酒上，套索回归和岭回归的预测效果都不比最小二乘法好，差别在噪声范围内。一个只用六项测量值的更简单模型，预测效果不相上下，是否值得报告？为什么？
- 套索回归在一种划分下选出了六项测量值，在另一种划分下选出了十项。这对把所选测量值看作葡萄酒质量的原因有何启示？
- @sec:rgl-recovery的定理假设了真实的稀疏$\beta^*$。这是否是对葡萄酒化学的一种合理信念？
