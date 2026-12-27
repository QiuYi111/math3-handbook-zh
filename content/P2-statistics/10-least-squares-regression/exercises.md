---
title: 练习
---

::: exercise exr:ols-five-points {level=1}
兰兰测量植物茎的长度$y$（单位：厘米），在第$x = 0, 1, 2, 3, 4$天得到的数值为$y = 2, 3, 5, 6, 9$。

1. 求最小二乘直线。
2. 求出拟合值和残差。检查残差之和为 0，并且$\sum_i x_i e_i = 0$。
3. 求$\operatorname{RSS}$和$s^2$。
:::

::: exercise exr:ols-design {level=1}
对每个模型，写出设计矩阵（每种类型各有两个观测值），并求其秩。

1. 三个组别$A$、$B$、$C$，模型包含截距项以及$B$和$C$的指示变量。
2. 同样是这三个组别，模型包含截距项以及对所有三个组别的指示变量。
3. 一条过原点的直线，$Y_i = \beta x_i + \varepsilon_i$，其中$x = 1, 2, 3, 4, 5, 6$。

哪个模型没有唯一的最小二乘估计？
:::

::: exercise exr:ols-r-squared {level=1}
使用@exr:ols-five-points中的数据。

1. 求 $\operatorname{TSS}$ 和 $R^2$，并验证 $R^2 = r^2$。
2. 求 $\bar R^2$。
3. 兰兰加上列$x^2$，$\operatorname{RSS}$变为$0.457$。求新的$R^2$和$\bar R^2$。按第二个指标衡量，新列有帮助吗？
:::

::: exercise exr:ols-hat-projection {level=2}
设$X$为$n \times p$的矩阵，秩为$p$，且$H = X(X^{\mathsf T}X)^{-1}X^{\mathsf T}$。

1. 证明 $H^{\mathsf T} = H$、$H^2 = H$、$HX = X$ 和 $\operatorname{tr} H = p$。
2. 证明$I - H$也具有同样的前两个性质，并且$\operatorname{tr}(I - H) = n - p$。
3. 证明 $X^{\mathsf T}\mathbf{e} = \mathbf{0}$。当 $X$ 包含截距列时，这说明了什么？
:::

::: exercise exr:ols-covariance {level=2}
假设模型@def:ols-linear-model。

1. 证明 $\operatorname{Cov}(\hat{\boldsymbol{\beta}}, \mathbf{e}) = 0$。
2. 对于一条直线，证明 $\operatorname{Cov}(\hat\beta_0, \hat\beta_1) = -\frac{\bar x \sigma^2}{S_{xx}}$。
3. $\hat\beta_0$ 和 $\hat\beta_1$ 在什么情况下不相关？请用 @fig:ols-sampling 解释原因。
:::

::: exercise exr:ols-rss-mean {level=2}
1. 证明当矩阵 $A$ 固定时，$E\big(\mathbf{Y}^{\mathsf T}A\mathbf{Y}\big) = \operatorname{tr}(A\Sigma) + \boldsymbol{\mu}^{\mathsf T}A\boldsymbol{\mu}$ 在 $\mathbf{Y}$ 的均值为 $\boldsymbol{\mu}$ 且协方差为 $\Sigma$ 的情况下成立。
2. 推导出$E \operatorname{RSS} = (n - p)\sigma^2$，无需假设正态性。
3. $s$是否是$\sigma$的无偏估计量？使用詹森不等式。
:::

::: exercise exr:ols-slope-interval {level=2}
使用@exr:ols-five-points中的数据，结合正态线性模型。

1. 求$\hat\beta_1$的标准误差。
2. 求 $\beta_1$ 的 95% 置信区间，使用 $t_{3, 0.025} = 3.182$。
3. 每天增长2厘米是否与数据一致？计算$\beta_1 = 2$的$t$统计量。
:::

::: exercise exr:ols-line-hat-values {level=2}
1. 对于一条有截距的直线，证明 $h_{ii} = \frac1n + \frac{(x_i - \bar x)^2}{S_{xx}}$。
2. 求设计矩阵$x = 0, 1, 2, 3, 4$的杠杆值，并验证它们的和为2。
3. 证明：对于每一个包含截距列的设计，都有$h_{ii} \ge \frac1n$。
:::

::: exercise exr:ols-compute {level=2 compute=true}
使用包 `examples/P2/regress`。

1. 用`Poly`构建@ex:ols-ill-conditioned的设计矩阵，设$\mathbf{y} = X\mathbf{1}$，并将`Fit`和`NormalEquations`的估计值与真值$\mathbf{1}$进行比较。
2. 用$t = \frac{x - \bar x}{s_x}$的幂代替$x$的幂，并对新设计$X_t$设$\mathbf{y} = X_t\mathbf{1}$。
3. 加入方差为$\sigma = 0.1$的正态噪声并使用固定种子，对1到6次多项式比较`LOOCV`与`BruteLOOCV`。哪一阶的CV最小？
:::

::: exercise exr:ols-delete-one-sm {level=3}
本题以另一种方式证明@lem:ols-delete-one。设$A = X^{\mathsf T}X$。

1. 证明Sherman-Morrison公式：若$A$可逆且$1 - \mathbf{x}^{\mathsf T}A^{-1}\mathbf{x} \ne 0$，则$(A - \mathbf{x}\mathbf{x}^{\mathsf T})^{-1} = A^{-1} + \frac{A^{-1}\mathbf{x}\mathbf{x}^{\mathsf T}A^{-1}}{1 - \mathbf{x}^{\mathsf T}A^{-1}\mathbf{x}}$。
2. 使用$\hat{\boldsymbol{\beta}}_{(i)} = (A - \mathbf{x}_i\mathbf{x}_i^{\mathsf T})^{-1}(X^{\mathsf T}\mathbf{Y} - \mathbf{x}_iY_i)$得到引理的第一个公式。
3. 推导 @thm:ols-loocv-shortcut。
:::

::: exercise exr:ols-inference-rotation {level=3}
本题通过旋转证明@thm:ols-normal-inference。设$X = Q_1R$，并把$Q_1$补全为正交矩阵$Q = [Q_1 \ Q_2]$。假设误差服从正态分布，设$\mathbf{W} = Q^{\mathsf T}\mathbf{Y}$。

1. 证明$\mathbf{W}$中的各项相互独立且服从正态分布，方差为$\sigma^2$，并求出它们的均值。
2. 证明 $\hat{\boldsymbol{\beta}} = R^{-1}Q_1^{\mathsf T}\mathbf{Y}$ 和 $\operatorname{RSS} = \lVert Q_2^{\mathsf T}\mathbf{Y}\rVert^2$。
3. 推导定理的第1至第3部分。
:::

::: exercise exr:ols-indicator-t {level=3}
取两组，样本量分别为$n_1$和$n_2$，设计矩阵包含截距列和第2组的指示变量。

1. 证明 $\hat\beta_0 = \bar y_1$ 和 $\hat\beta_1 = \bar y_2 - \bar y_1$。
2. 证明$s^2$是合并方差$\frac{(n_1 - 1)s_1^2 + (n_2 - 1)s_2^2}{n_1 + n_2 - 2}$。
3. 证明$t_1$是两样本$t$统计量$\frac{\bar y_2 - \bar y_1}{s\sqrt{1/n_1 + 1/n_2}}$。用@ex:ols-indicator验证。
:::

::: exercise exr:ols-ridge-svd {level=3}
设$X = UDV^{\mathsf T}$为一个薄奇异值分解（thin SVD），其中$d_1 \ge \dots \ge d_p > 0$。

1. 证明$\hat{\boldsymbol{\beta}}_\lambda$是设计$\begin{bmatrix} X \\ \sqrt\lambda I \end{bmatrix}$与响应$(\mathbf{Y}, \mathbf{0})$的最小二乘估计。
2. 岭拟合值为$S_\lambda\mathbf{Y}$，其中$S_\lambda = X(X^{\mathsf T}X + \lambda I)^{-1}X^{\mathsf T}$。证明$\operatorname{tr} S_\lambda = \sum_j \frac{d_j^2}{d_j^2 + \lambda}$，并求当$\lambda \to 0$和$\lambda \to \infty$时的极限。
:::

::: exercise exr:ols-add-column {level=3}
设$X_1$为设计矩阵，$X_2 = [X_1 \ \mathbf{z}]$为多一列的设计矩阵。

1. 由最小二乘法的定义，证明$\operatorname{RSS}_2 \le \operatorname{RSS}_1$。
2. 证明等式成立当且仅当$X_1$的残差向量与$\mathbf{z}$中正交于$C(X_1)$的部分正交。
3. 推导出：添加一列时，$R^2$绝不会下降。$\bar R^2$会下降吗？
:::

::: exercise exr:ols-legendre {level=4 source=legendre1805}
安德烈-玛丽·勒让德于1805年在一本关于彗星轨道的书的附录中发表了最小二乘法[@legendre1805]。他指出，算术平均和重心是该方法的特例。1809年，卡尔·弗里德里希·高斯给出了该方法的概率论解释，并说自1795年起他就一直在使用它[@gauss1809;@stigler1981]。

1. 证明由$y_i = \mu + \varepsilon_i$式得到的$\mu$的最小二乘估计为$\bar y$。
2. 证明：使 $\sum_i \lVert\mathbf{p}_i - \mathbf{c}\rVert^2$ 在 $\mathbf{p}_1, \dots, \mathbf{p}_n$ 为 $\mathbb{R}^3$ 中各点时取得最小值的点 $\mathbf{c}$ 是它们的质心。
3. 证明在正态线性模型下，$\boldsymbol{\beta}$的最大似然估计量（@def:mle-mle）就是最小二乘估计量。求$\sigma^2$的最大似然估计量，并与$s^2$比较。
:::

::: exercise exr:ols-galton {level=4 source=galton1886}
高尔顿发现：“后代的身高偏差平均是双亲平均身高偏差的三分之二”[@galton1886]。双亲平均身高是父母二人身高的平均值。假设父亲、母亲和孩子有相同的标准差$\sigma$，父母相互独立，且孩子与每位父母的相关性为$\rho$。

1. 证明：孩子对双亲平均身高的回归斜率为$2\rho$。哪个$\rho$能得到高尔顿的三分之二？
2. 求中亲对后代的回归斜率。
3. 求孩子与中位父母之间的相关性。它是否大于$\rho$？
:::

::: exercise exr:ols-cook {level=4 source=cook1977}
R. Dennis Cook基于$\boldsymbol{\beta}$的置信椭球构建了他的度量[@cook1977]。假设正态线性模型成立。

1. 证明$\{\mathbf{b} : (\mathbf{b} - \hat{\boldsymbol{\beta}})^{\mathsf T}X^{\mathsf T}X(\mathbf{b} - \hat{\boldsymbol{\beta}}) \le p s^2 F_{p, n-p, \alpha}\}$是置信水平为$1 - \alpha$的置信集，其中$P(F > F_{p, n-p, \alpha}) = \alpha$对$F \sim F(p, n - p)$成立。使用@thm:ols-normal-inference。
2. 证明点$\hat{\boldsymbol{\beta}}_{(i)}$恰好当$D_i = F_{p, n-p, \alpha}$时位于水平$1 - \alpha$的椭球边界上。
3. 对于弹簧数据，$F_{2, 3, 0.5} = 0.881$。哪些点在$\hat{\boldsymbol{\beta}}$移动时超出了50%椭球？
:::

## 讨论

- 睡眠时间更长的孩子成绩更好。在相信睡眠有助于学习之前，你会添加哪些列？
- 岭回归以牺牲无偏性换取更小的均方误差。你什么时候会接受有偏估计量，什么时候不会？
- 一位同事用交叉验证选择多项式的阶数，然后报告所选拟合的置信区间。请向他们解释@pit:ols-select-then-test，并提出一个更好的方案。
