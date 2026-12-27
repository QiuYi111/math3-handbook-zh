---
title: 答案与解法
---

## 自我检测

::: answer chk:rgl-opening
1. 中心化后，$X$的每一列和向量$y$的均值都是0。加入常数列时，正规方程给出截距$\bar y - \bar x^{\mathsf T} b$，其中$\bar x$是各列均值构成的向量。两个均值都是0，所以截距是0。拟合不需要常数列，预测时再加上$\bar y$。
2. 不对。毫克列是克列的1000倍，因此其刻度$s_j$也是1000倍。标准列相同，所以其系数也相同。
3. 拟合是针对新葡萄酒的固定规则，不能使用测试数据。用测试集自身的均值和尺度计算，会改变这个规则；而单独一款新葡萄酒根本没有尺度可言。
:::

::: answer chk:rgl-ridge
1. 然后 $H_\lambda = X (nI + \lambda I)^{-1} X^{\mathsf T} = X X^{\mathsf T} / (n + \lambda)$，和 $\operatorname{df}(\lambda) = \operatorname{tr}(X^{\mathsf T} X)/(n + \lambda) = pn/(n + \lambda)$。
2. 最后一个主方向，对应最小的奇异值。其因子为 0.243。
3. 权重是$\lambda = \sigma^2/\tau^2$，所以它加倍。噪声越大，与先验相比，数据应得的信任越少。
:::

::: answer chk:rgl-lasso
1. 结果是 $(2, 0, 0)$。
2. 它是0。由@eq:rgl-kkt，非零系数需要满足$x_j^{\mathsf T} r / n = \pm 0.1$。
3. 平方和随$n$增长，惩罚项却不随之增长。没有因子$1/n$时，同样的$\lambda$对行数更多的数据惩罚更弱。有了这个因子，第一项是平均值，$\lambda$对每个$n$的含义相同。
:::

::: answer chk:rgl-coordinate
1. 这里 $a_j = 1$ 和 $r = y$，所以更新是 $S_{0.1}(0.3) = 0.2$。
2. 更新需要去掉第$j$列的残差$r_j = r + x_j b_j$。然后$x_j^{\mathsf T} r_j / n = x_j^{\mathsf T} r / n + a_j b_j$。
3. 在细网格上，邻近权重处的解彼此接近，因此预热启动值接近新解，只需少量迭代。在粗网格上，初始值相距较远。
:::

::: answer chk:rgl-path
1. 这里$x_j^{\mathsf T} y / n$是测量$j$与质量的协方差，除以$n$。该列的尺度为1，因此这是相关性乘以$y$的尺度。所以$\lambda_{\max}$是$y$的尺度乘以最大的绝对相关性。
2. 设$x_1 = x_2$，并设$c$是单列$x_1$上套索回归的最小化结果。则$(c, 0)$与$(0, c)$给出相同的拟合值和相同的1-范数，且两者都是最小化点。$(tc, (1-t)c)$在每个$0 \le t \le 1$下也一样。
3. 七：酒精、挥发酸、硫酸盐、总二氧化硫、氯化物、固定酸和pH值。固定酸进入时为0.0624，离开时为0.0418，因此它在0.05。
:::

::: answer chk:rgl-choose
1. 路径上的测试误差是带有噪声的估计值，我们取其中最小的一个。这些误差的最小值往往低于所选拟合的真实误差。测试集也参与了权重的选择，因此它不再与拟合独立。
2. 不对。提升约为0.6个标准误差，这样的提升幅度通常来自测试集的噪声。
3. 拟合值为$\hat y = (\mathbf{1}\mathbf{1}^{\mathsf T}/n) y$，$\mathbf{1}\mathbf{1}^{\mathsf T}/n$的迹为1。在本章中，$y$已中心化，均值不计入自由度，该拟合值在均值之外的自由度为0。
:::

::: answer chk:rgl-recovery
1. 这个上界是 0，所以 $X\hat\beta_\lambda = 0$。事实上 $y = \varepsilon$，且对 $\lambda$ 的条件给出 $\lambda \ge 2\lambda_{\max}$。由 @prop:rgl-lambda-max 可知，lasso 返回 0。
2. 然后 $X_S^{\mathsf T} x_j = 0$ 对应每个 $j \notin S$，因此定义中的每个向量都是 0。它的 1-范数是 $0 = 1 - 1$。
3. $2 \cdot 10 \cdot \ln 190 \approx 105$行。
:::

## 习题

::: solution exr:rgl-one-variable
一列时，@eq:rgl-ridge是$(x^{\mathsf T} x + \lambda) b = x^{\mathsf T} y$。最小二乘系数是$x^{\mathsf T} y / x^{\mathsf T} x$，所以$\hat\beta_\lambda$是这个系数乘以$x^{\mathsf T} x / (x^{\mathsf T} x + \lambda)$。单个奇异值是$d = \lVert x \rVert$，而@eq:rgl-df给出$\operatorname{df}(\lambda) = d^2/(d^2 + \lambda)$，是同一个因子。当$\lambda = x^{\mathsf T} x$时，它是$\frac12$。
:::

::: solution exr:rgl-soft-numbers
由@thm:rgl-orthonormal可知，套索回归给出$S_1(z) = (2, 0, 0.2)$。岭回归给出$nz/(n + n) = z/2 = (1.5, -0.25, 0.6)$。在1处做硬阈值，保留满足$\lvert z_j \rvert > 1$的项，得到$(3, 0, 1.2)$。三个1-范数分别是2.2、2.35和4.2，所以套索回归的最小。岭回归保留全部三项，硬阈值把大项完整保留。
:::

::: solution exr:rgl-augmented
设$\tilde X$和$\tilde y$为堆叠矩阵和向量。则$\tilde X^{\mathsf T} \tilde X = X^{\mathsf T} X + \lambda I$和$\tilde X^{\mathsf T} \tilde y = X^{\mathsf T} y$，因此$\tilde X$的正规方程为@eq:rgl-ridge。若$\tilde X v = 0$，最后$p$行给出$\sqrt{\lambda} v = 0$，所以$v = 0$。任何最小二乘求解器均可用于计算岭回归。
:::

::: solution exr:rgl-equal-columns
拟合只依赖于$s = b_1 + b_2$。对固定的$s$，$b_1^2 + b_2^2$在$b_1 = b_2 = s/2$处最小，最小值为$s^2/2$。所以$s$使$\lVert y - xs \rVert^2 + \frac{\lambda}{2} s^2$最小，由此得到$s = x^{\mathsf T} y / (x^{\mathsf T} x + \lambda/2)$。岭回归把权重平分。套索回归的拟合相同，但把$s$分成两个同号部分的每一种分法都是最小化点，所以它没有理由同时保留两列。
:::

::: solution exr:rgl-lambda-max
两列正交，每列的平方长度都是4，所以$X^{\mathsf T} X / n = I$。又$X^{\mathsf T} y / n = (8, 4)/4 = (2, 1)$，因此$\lambda_{\max} = 2$。由@thm:rgl-orthonormal可知，在$\frac12$处套索回归为$(S_{1/2}(2), S_{1/2}(1)) = (1.5, 0.5)$。残差为$r = y - 1.5 x_1 - 0.5 x_2 = (1, 0, 0, -1)$。然后$x_1^{\mathsf T} r / 4 = \frac12$和$x_2^{\mathsf T} r / 4 = \frac12$，它们是两个正系数的符号的$\lambda$倍，这正是@eq:rgl-kkt所要求的。
:::

::: solution exr:rgl-wine-df
函数$\operatorname{df}$从11降到0，因此对$\log \lambda$做二分，可找到唯一权重。它是$\lambda \approx 997$，测试误差为0.447。套索路径上最先进入的五项是酒精、挥发酸、硫酸盐、总二氧化硫和氯化物。只用这五项做最小二乘，测试误差为0.435。所以这五项选出的测量值，预测效果优于把五个自由度分散到全部十一项上的岭回归。在$\lambda = 997$处，岭回归还把强测量值的系数大幅收缩。
:::

::: solution exr:rgl-df-derivative
设$X^{\mathsf T} X = W M W^{\mathsf T}$，其中$W$正交且$M = \operatorname{diag}(\mu_1, \dots, \mu_p)$。迹在循环移位下不变，因此$\operatorname{tr} H_\lambda = \operatorname{tr}\big( (X^{\mathsf T} X + \lambda I)^{-1} X^{\mathsf T} X \big)$。迹中的矩阵是$W (M + \lambda I)^{-1} M W^{\mathsf T}$，其迹为$\sum_j \mu_j / (\mu_j + \lambda)$。这等于@eq:rgl-df与$\mu_j = d_j^2$。每一项的导数为$-\mu_j/(\mu_j + \lambda)^2$，二阶导数为$2\mu_j/(\mu_j + \lambda)^3 \ge 0$。所以$\operatorname{df}$递减且是凸函数。
:::

::: solution exr:rgl-posterior-cov
这里$V$是正交的，且$X^{\mathsf T} X + \lambda I = V (D^2 + \lambda I) V^{\mathsf T}$。因此后验协方差是$\sigma^2 \sum_j v_j v_j^{\mathsf T} / (d_j^2 + \lambda)$。对于单位向量$w$，$w^{\mathsf T} \beta$的后验方差是$\sigma^2 \sum_j (v_j^{\mathsf T} w)^2 / (d_j^2 + \lambda)$。每一项最多为$\sigma^2 (v_j^{\mathsf T} w)^2 / d_j^2$，且某些$v_j^{\mathsf T} w$不为零，所以总和小于$\sigma^2 w^{\mathsf T} (X^{\mathsf T} X)^{-1} w$。当$\tau \to \infty$、$\lambda = \sigma^2/\tau^2 \to 0$以及均值$\hat\beta_\lambda = \sum_j d_j (u_j^{\mathsf T} y) v_j / (d_j^2 + \lambda)$趋近于最小二乘估计$\sum_j (u_j^{\mathsf T} y) v_j / d_j$时。
:::

::: solution exr:rgl-prior-lasso
后验密度的对数，除一个常数外，是
$$ -\frac{1}{2\sigma^2} \lVert y - Xb \rVert^2 - \frac{1}{\tau} \lVert b \rVert_1 = -\frac{n}{\sigma^2} \Big( \frac{1}{2n} \lVert y - Xb \rVert^2 + \frac{\sigma^2}{n\tau} \lVert b \rVert_1 \Big) . $$
众数使该对数最大，因此最小化@eq:rgl-lasso，其中$\lambda = \sigma^2/(n\tau)$。在只有一个系数的模型中，众数是$S_\lambda(y)$，其中$\lambda = \sigma^2/\tau$；当$\lvert y \rvert \le \sigma^2/\tau$时，众数为0。后验密度$\pi(b)$处处为正。当$y > 0$且$b > 0$时，$\pi(b)/\pi(-b) = e^{2yb/\sigma^2} > 1$。所以正侧的概率质量大于负侧，均值为正。情况$y < 0$是镜像情形。均值是对整个后验分布取平均，没有理由恰好为0。
:::

::: solution exr:rgl-orthonormal-net
当$X^{\mathsf T} X = nI$时，第一项是$\frac{1}{2n}\lVert y \rVert^2 - z^{\mathsf T} b + \frac12 \lVert b \rVert^2$。所以弹性网等于一个常数加上对$j$求和的
$$ \frac{1 + \lambda(1 - \alpha)}{2} b_j^2 - z_j b_j + \lambda\alpha \lvert b_j \rvert . $$
除以$1 + \lambda(1 - \alpha)$。每一项就变成@eq:prox-soft，其中阈值$\lambda\alpha / (1 + \lambda(1 - \alpha))$，作用点为$z_j / (1 + \lambda(1 - \alpha))$。结果就是该公式。一个系数为0，当且仅当$\lvert z_j \rvert \le \lambda\alpha$，与权重为$\lambda\alpha$的套索回归相同。其他系数先做软阈值，再除以$1 + \lambda(1 - \alpha)$，与岭回归相同。
:::

::: solution exr:rgl-elastic-update
固定除$b_j$外的所有系数。如同@prop:rgl-coordinate-update的证明，$b_j$中的目标函数除去一个常数，等于
$$ \frac{1}{2} \Big( \frac{\lVert x_j \rVert^2}{n} + \lambda(1 - \alpha) \Big) b_j^2 - \frac{x_j^{\mathsf T} r_j}{n} b_j + \lambda\alpha \lvert b_j \rvert . $$
@exr:rgl-orthonormal-net中只变一个坐标求得的解，给出该公式。列相等时，$x_j = x_k$，把最小化点$\hat b$中的$b_j$与$b_k$互换。拟合和两个惩罚项都不变，所以互换后的点仍是最小化点。当$\alpha < 1$时，因为$\lambda(1 - \alpha) \lVert b \rVert^2/2$这一项是严格凸的，目标函数严格凸。所以最小化点唯一，于是$\hat b_j = \hat b_k$。
:::

::: solution exr:rgl-wine-raw
在原始单位下，$\lambda_{\max} = 4.896$，由总二氧化硫决定。最先进入的四项是总二氧化硫、酒精、游离二氧化硫和固定酸度。在@fig:rgl-lasso-path中，它们是酒精、挥发酸、硫酸盐和总二氧化硫。原始列是标准化列的$s_j$倍，所以它与$y$的协方差也大$s_j$倍。两种二氧化硫的单位约为每升34和10毫克，而挥发酸的单位为每升0.18克。因此，单位大的列受惩罚较轻。这正是@pit:ols-ridge-scale所说的1-范数问题：单位的选择决定套索回归保留哪些测量值。
:::

::: solution exr:rgl-wine-seed
种子取5时，测试集变了，训练均值和尺度也随之改变。套索回归在$\lambda \approx 0.0062$处测试误差最小，为0.435。它保留十项测量值，除密度外全部保留。岭回归在$\lambda = 10^{2.45} \approx 282$处测试误差最小，为0.430。最小二乘的测试误差为0.437，取均值为0.617。套索路径上最先进入的四项和之前一样：酒精、挥发酸、硫酸盐和总二氧化硫。路径前段稳定，但所选的权重和保留的项数并不稳定。
:::

::: solution exr:rgl-wine-path
兰兰用`examples/C5/shrink/cd.go`中的`Path`方法做这一步，容差为$10^{-12}$。各系数离开0的顺序就是@sec:rgl-path中结点的顺序：酒精、挥发酸、硫酸盐、总二氧化硫、氯化物、固定酸度和pH，然后是游离二氧化硫、柠檬酸、残余糖和密度。固定酸度在0.042附近回到0，又在0.0068附近离开0。测试误差是@fig:rgl-test-error中的套索曲线，最小值为0.432，在0.0298处。整条路径共4938次迭代。最初的权重只需1或2次迭代，随着进入的列增多，迭代次数增加。密度进入后，最后19个权重每个约需140次。密度的方差膨胀因子很大，坐标下降在相关列之间前进得慢。
:::

::: solution exr:rgl-lean
Gram矩阵由`Matrix.posSemidef_conjTranspose_mul_self`可知是半正定的，如@exr:dmx-lean所示。矩阵$tI$在$t > 0$条件下由`Matrix.PosDef.one.smul`可知是正定的。正半定矩阵与正定矩阵之和是正定的。该证明通过手册中的Mathlib完成。

```lean
import Mathlib.LinearAlgebra.Matrix.PosDef
import Mathlib.Algebra.Order.Star.Real

open Matrix

example {n p : ℕ} (X : Matrix (Fin n) (Fin p) ℝ) {t : ℝ} (ht : 0 < t) :
    (Xᵀ * X + t • (1 : Matrix (Fin p) (Fin p) ℝ)).PosDef := by
  have h : (Xᵀ * X).PosSemidef := by
    simpa using Matrix.posSemidef_conjTranspose_mul_self X
  exact Matrix.PosDef.posSemidef_add h (Matrix.PosDef.one.smul ht)
```
:::

::: solution exr:rgl-kkt-direct
设 $r = y - X\hat b$ 和 $c_j = x_j^{\mathsf T} r / n$。则
$$ F(\hat b + t e_j) - F(\hat b) = -t c_j + \frac{t^2}{2n} \lVert x_j \rVert^2 + \lambda \big( \lvert \hat b_j + t \rvert - \lvert \hat b_j \rvert \big) . $$
令$\hat b$取最小值。若$\hat b_j \ne 0$，对于小的$t$，最后一项为$\lambda t \operatorname{sign} \hat b_j$。分别除以$t > 0$和$t < 0$，再令$t \to 0$：这就得到$c_j \le \lambda \operatorname{sign} \hat b_j$和$c_j \ge \lambda \operatorname{sign} \hat b_j$。若$\hat b_j = 0$，最后一项为$\lambda \lvert t \rvert$，同样的极限过程给出$c_j \le \lambda$和$c_j \ge -\lambda$。

反过来，设 $g = c/\lambda$。由 @eq:rgl-kkt，对每个 $j$ 和 $g^{\mathsf T} \hat b = \lVert \hat b \rVert_1$，有 $\lvert g_j \rvert \le 1$。因此对每一个 $b$，有 $g^{\mathsf T} b \le \lVert b \rVert_1$。展开平方：
$$ F(b) - F(\hat b) = \frac{1}{2n} \lVert X(b - \hat b) \rVert^2 - \lambda g^{\mathsf T} (b - \hat b) + \lambda \big( \lVert b \rVert_1 - \lVert \hat b \rVert_1 \big) . $$
后两项之和为$\lambda( \lVert b \rVert_1 - g^{\mathsf T} b ) \ge 0$。这就得到该不等式，且$\hat b$取最小值。
:::

::: solution exr:rgl-unique
由@prop:rgl-fit-unique可知，所有极小化解的拟合效果相同，因此残差$r$相同，且对应集合$E$相同。由@eq:rgl-kkt可知，非零系数具有$\lvert x_j^{\mathsf T} r \rvert / n = \lambda$，因此每个极小化解在$E$之外均为0。两个极小化解$b$和$b'$则满足$X_E b_E = X_E b'_E$，且独立列给出$b_E = b'_E$。在$E$上，@eq:rgl-kkt变为$X_E^{\mathsf T} (y - X_E b_E) = n\lambda s$，其中包含$s_j = x_j^{\mathsf T} r / (n\lambda)$，求解得@eq:rgl-piece，其中包含$A = E$。矩阵$b_E$的部分元素可能为0。以例题为例，设$x_1 = x_2 = x$，其中$\lVert x \rVert^2 = n$，且$y = x$。对于$0 < \lambda < 1$，$E = \{1, 2\}$，以及每一个$(t, 1 - \lambda - t)$，只要满足$0 \le t \le 1 - \lambda$，该解即为极小化解。
:::

::: solution exr:rgl-path-two
第一个系数在$\lambda_1 = c_1$处进入，在第一段上为$b = (c_1 - \lambda, 0)$。第二列与残差的协方差为$c_2 - \rho(c_1 - \lambda)$。它在$+\lambda$处达到$\lambda_2 = (c_2 - \rho c_1)/(1 - \rho)$，当$c_2 > \rho c_1$时，这个值属于$(0, c_1)$。它在$-\lambda$处达到$\lambda_2 = (\rho c_1 - c_2)/(1 + \rho)$，当$c_2 < \rho c_1$时为正。对于$c_2 = \rho c_1$，第二系数一直为0，直到$\lambda = 0$。低于$\lambda_2$时，由@eq:rgl-piece取符号$(1, s_2)$得到
$$ b_1 = \frac{c_1 - \rho c_2 - \lambda(1 - \rho s_2)}{1 - \rho^2} , \qquad b_2 = \frac{c_2 - \rho c_1 - \lambda(s_2 - \rho)}{1 - \rho^2} . $$
当$\lambda_2$时，这给出$b_2 = 0$；当$\lambda_2$时，$b_2$的符号为$s_2$。可以验证，在$[0, \lambda_2]$上有$b_1 > 0$，所以没有更多节点。当$c_2 < \rho c_1$时，第一列已经解释了比协方差$c_2$更多的内容，第二系数则用负号来修正。
:::

::: solution exr:rgl-fast-rate
记$\Delta = \hat\beta_\lambda - \beta^*$。在$S$上，$\lvert \hat\beta_j \rvert \ge \lvert \beta^*_j \rvert - \lvert \Delta_j \rvert$；在$S$之外，$\hat\beta_j = \Delta_j$。这就得到习题中的不等式。由 Hölder 不等式以及$\lambda$的条件，@eq:rgl-basic给出
$$ \frac{1}{2n} \lVert X\Delta \rVert^2 \le \frac{\lambda}{2} \lVert \Delta \rVert_1 + \lambda \Big( \sum_{j \in S} \lvert \Delta_j \rvert - \sum_{j \notin S} \lvert \Delta_j \rvert \Big) = \frac{3\lambda}{2} \sum_{j \in S} \lvert \Delta_j \rvert - \frac{\lambda}{2} \sum_{j \notin S} \lvert \Delta_j \rvert . $$
左边至少为 0，因此$\Delta$位于锥体内。去掉最后一项，并使用$\sum_{j \in S} \lvert \Delta_j \rvert \le \sqrt{k} \lVert \Delta \rVert$及该条件：
$$ \kappa \lVert \Delta \rVert^2 \le \frac{1}{n} \lVert X\Delta \rVert^2 \le 3\lambda\sqrt{k} \lVert \Delta \rVert . $$
所以$\lVert \Delta \rVert \le 3\sqrt{k}\lambda/\kappa$，进而$\frac1n \lVert X\Delta \rVert^2 \le 3\lambda\sqrt{k} \cdot 3\sqrt{k}\lambda/\kappa = 9k\lambda^2/\kappa$。
:::

::: solution exr:rgl-tibshirani
1. 令$\hat b$最小化@eq:rgl-lasso，并令$t = \lVert \hat b \rVert_1$。对满足$\lVert b \rVert_1 \le t$的每个$b$，$F(b) \ge F(\hat b)$给出$\frac{1}{2n}\lVert y - Xb \rVert^2 \ge \frac{1}{2n}\lVert y - X\hat b \rVert^2 + \lambda(t - \lVert b \rVert_1) \ge \frac{1}{2n}\lVert y - X\hat b \rVert^2$。所以$\hat b$是约束问题的解。约束问题的每个解$b'$也使@eq:rgl-lasso最小：$\lVert y - Xb' \rVert^2 \le \lVert y - X\hat b \rVert^2$和$\lVert b' \rVert_1 \le t$给出$F(b') \le F(\hat b)$。所以两个问题的解相同。反过来，设$0 < t$，并令$\hat b$是约束问题的解。该约束集是凸的且有内点，所以 KKT 条件给出一个乘子$\lambda \ge 0$，使$\hat b$最小化$\frac{1}{2n}\lVert y - Xb \rVert^2 + \lambda \lVert b \rVert_1$。若$\lambda = 0$，则$\hat b$就是满足$\lVert \hat b \rVert_1 \le t$的最小二乘解，这不可能。所以$\lambda > 0$，互补松弛条件给出$\lVert \hat b \rVert_1 = t$。用这个$\lambda$套用前半部分，即知两个问题的解相同。
2. 对每个$s$，有$s^{\mathsf T} b \le \lVert b \rVert_1$，当$s_j = \operatorname{sign} b_j$时取等号。所以$\lVert b \rVert_1 = \max_s s^{\mathsf T} b$。该问题是在$2^p$个线性约束下最小化一个凸二次函数。
3. 由@thm:rgl-orthonormal，$\lVert \hat\beta_\lambda \rVert_1 = \sum_j (\lvert z_j \rvert - \lambda)_+$。它关于$\lambda$连续且分段线性，并严格递减，直到等于0。给定$t$，将$\lvert z_{(1)} \rvert \ge \dots \ge \lvert z_{(p)} \rvert$排序，令$z_{(p+1)} = 0$，取满足$\sum_{i \le m} (\lvert z_{(i)} \rvert - \lvert z_{(m+1)} \rvert) \ge t$的最小$m$。于是$\lambda = \big( \sum_{i \le m} \lvert z_{(i)} \rvert - t \big)/m$。
:::

::: solution exr:rgl-lars
1. 设$c = X^{\mathsf T} (y - Xb)/n$。一步$b_A \leftarrow b_A + \gamma d_A$使$c_A$改变$-\gamma X_A^{\mathsf T} X_A d_A / n = -\gamma s$。每个活跃的$c_j$具有符号$s_j$和大小$C$，因此每个大小变为$C - \gamma$。
2. 一个不活跃的协方差变为$c_k - \gamma a_k$，当其大小等于$C - \gamma$时，它加入活跃集。方程$c_k - \gamma a_k = C - \gamma$给出$\gamma = (C - c_k)/(1 - a_k)$，而$c_k - \gamma a_k = -(C - \gamma)$给出$\gamma = (C + c_k)/(1 + a_k)$。变量在这些正值中最早的那个处进入。
3. 没有第9行时，一个活跃系数可以在某一段上穿过0，而其协方差仍保持符号$s_j$。越过该点后，$b_j$的符号为$-s_j$，而$c_j = \lambda s_j$不等于$\lambda \operatorname{sign} b_j$，所以@eq:rgl-kkt不成立。在第一次这样的穿越之前，LARS 路径在每个$\lambda$处都满足@eq:rgl-kkt，所以它是 lasso 解。在 lasso 极小化解唯一的地方，两条路径一致。
:::
