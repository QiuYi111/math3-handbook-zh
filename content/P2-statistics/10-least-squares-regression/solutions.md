---
title: 答案与解法
---

## 自我检测

::: answer chk:ols-line
1. $\bar x = 1$、$\bar y = 2$、$S_{xx} = 2$和$S_{xy} = 1$，所以斜率是$0.5$，截距是$2 - 0.5 = 1.5$，直线是$y = 1.5 + 0.5x$。
2. 儿子被预测比儿子们的均值高$0.5 \cdot 14 = 7$厘米。
3. 截距是 $\bar y - \hat\beta_1\bar x$，因此该直线在 $\bar x$处取值为 $\bar y$。
:::

::: answer chk:ols-model
1. 各行是$(1, -1, 1)$、$(1, 0, 0)$、$(1, 1, 1)$和$(1, 2, 4)$。秩为3，因为三个不同的$x$值确定一个二次式。
2. 拟合值是各组的均值：5，5，5，8，8，8。
3. 第一个不是，因为它在$\beta_1$上不是线性的。第二个是，其中自变量为$e^{x_i}$。
:::

::: answer chk:ols-estimator
1. $X^{\mathsf T}X = \begin{bmatrix} 5 & 15 \\ 15 & 55 \end{bmatrix}$和$X^{\mathsf T}\mathbf{y} = (20, 69)$。逆是$\frac{1}{50}\begin{bmatrix} 55 & -15 \\ -15 & 5 \end{bmatrix}$，且$\hat{\boldsymbol{\beta}} = \frac{1}{50}(1100 - 1035, -300 + 345) = (1.3, 0.9)$。
2. $(I - H)^2 = I - 2H + H^2 = I - H$，因为 $H^2 = H$。
3. $\operatorname{tr} H = 4$，所以平均帽子值是$\frac{4}{20} = 0.2$。
:::

::: answer chk:ols-moments
1. $\hat\beta_0 = \bar Y$，方差为$\frac{\sigma^2}{n}$，而$s^2$是样本方差。
2. 五个负载为0 kg，五个为10 kg，这使$S_{xx} = 250$最大。这个设计无法检验响应在两者之间是否线性。
3. 在$x$处的拟合值的方差为$\sigma^2\big(\frac1n + \frac{(x - \bar x)^2}{S_{xx}}\big)$，在$\bar x = 5.5$处最小。
:::

::: answer chk:ols-inference
1. $t_2 = \frac{1.8}{0.6} = 3$，有 $25 - 3 = 22$ 个自由度。
2. 它的方差$\sigma^2(1 + q_0)$等于拟合值的方差$\sigma^2q_0$加上新误差的方差。
3. 第2问和第4问使用$s^2 = \frac{\operatorname{RSS}}{n - p}$。当$p = n$时，拟合经过每一个点，$\operatorname{RSS} = 0$，已经没有东西可以用来估计$\sigma^2$了。
:::

::: answer chk:ols-diagnostics
1. $\frac{2p}{n} = 0.2$，以及$0.45 > 0.2$，所以是的。
2. $D_i = \frac{4}{2} \cdot \frac{0.5}{0.5} = 2$.
3. 对于一条直线，$R^2 = r^2$，相关性在$x$和$y$之间是对称的。
:::

::: answer chk:ols-ridge
1. $\frac{1}{1 - 0.9} = 10$.
2. 当$\lambda \to \infty$时它趋于$\mathbf{0}$，当$\lambda \to 0$时它趋于$\hat{\boldsymbol{\beta}}$。
3. 由$\frac{d_j^2}{d_j^2 + \lambda} = \frac{0.01}{1.01} \approx 0.0099$可知：该分量几乎消失。
:::

::: answer chk:ols-model-choice
1. $\bar R^2 = 1 - 0.40 \cdot \frac{39}{35} = 0.554$.
2. $\frac{0.3}{1 - 0.9} = 3$.
3. 每一项$\frac{e_i^2}{(1 - h_{ii})^2}$至少为$e_i^2$，因为$0 \le h_{ii} < 1$。
:::

::: answer chk:ols-computing
1. 用正规方程时，由于$\kappa(X^{\mathsf T}X) = 10^{12}$，16位数字中约有12位会丢失，而用QR时约有6位。
2. $X^{\mathsf T}X = VD^2V^{\mathsf T}$，所以它的奇异值是$d_j^2$，最大奇异值与最小奇异值之比是平方的关系。
3. $\sum_i h_{ii}$是$Q_1$各元素平方之和，它等于$\operatorname{tr}(Q_1^{\mathsf T}Q_1) = \operatorname{tr} I_p = p$。
:::

## 练习题

::: solution exr:ols-five-points
1. $\bar x = 2$，$\bar y = 5$，$S_{xx} = 10$和$S_{xy} = 17$，所以$\hat\beta_1 = 1.7$，$\hat\beta_0 = 5 - 3.4 = 1.6$，直线为$y = 1.6 + 1.7x$。
2. 拟合值是 $1.6, 3.3, 5.0, 6.7, 8.4$，残差是 $0.4, -0.3, 0, -0.7, 0.6$。它们相加为 0，且 $\sum_i x_ie_i = 0 - 0.3 + 0 - 2.1 + 2.4 = 0$。
3. $\operatorname{RSS} = 0.16 + 0.09 + 0 + 0.49 + 0.36 = 1.10$ 和 $s^2 = \frac{1.10}{3} = 0.367$。
:::

::: solution exr:ols-design
1. 行向量$(1, 0, 0)$出现两次，$(1, 1, 0)$出现两次，$(1, 0, 1)$出现两次。秩为3。
2. 各行是$(1, 1, 0, 0)$、$(1, 0, 1, 0)$和$(1, 0, 0, 1)$，各出现两次。三个指示列相加等于第一列，所以秩为3，而不是4。
3. 一列 $(1, 2, 3, 4, 5, 6)$，秩为 1。

模型2存在@pit:ols-dummy-trap的虚拟变量陷阱，无法得到唯一估计。
:::

::: solution exr:ols-r-squared
1. $\operatorname{TSS} = 9 + 4 + 0 + 1 + 16 = 30$和$R^2 = 1 - \frac{1.1}{30} = 0.963$。另外$r = \frac{17}{\sqrt{10 \cdot 30}} = 0.981$和$r^2 = 0.963$。
2. $\bar R^2 = 1 - \frac{1.1/3}{30/4} = 0.951$.
3. $R^2 = 1 - \frac{0.457}{30} = 0.985$和$\bar R^2 = 1 - \frac{0.457/2}{30/4} = 0.970$。第二个指标也随之上升，因此它更支持曲线。只有五个数据点时，这只是薄弱的证据。
:::

::: solution exr:ols-hat-projection
1. $(X^{\mathsf T}X)^{-1}$是对称矩阵，因此$H^{\mathsf T} = H$。$H^2 = X(X^{\mathsf T}X)^{-1}X^{\mathsf T}X(X^{\mathsf T}X)^{-1}X^{\mathsf T} = H$，$HX = X$也可同理得到。$\operatorname{tr} H = \operatorname{tr}\big((X^{\mathsf T}X)^{-1}X^{\mathsf T}X\big) = \operatorname{tr} I_p = p$。
2. $(I - H)^{\mathsf T} = I - H$、$(I - H)^2 = I - 2H + H^2 = I - H$和$\operatorname{tr}(I - H) = n - p$。
3. $X^{\mathsf T}\mathbf{e} = X^{\mathsf T}(I - H)\mathbf{Y} = (X - HX)^{\mathsf T}\mathbf{Y} = \mathbf{0}$。有截距列时，残差之和为 0。
:::

::: solution exr:ols-covariance
1. $\operatorname{Cov}(\hat{\boldsymbol{\beta}}, \mathbf{e}) = (X^{\mathsf T}X)^{-1}X^{\mathsf T}(\sigma^2I)(I - H) = \sigma^2(X^{\mathsf T}X)^{-1}(X - HX)^{\mathsf T} = 0$.
2. 对于一条直线，$(X^{\mathsf T}X)^{-1} = \frac{1}{nS_{xx}}\begin{bmatrix} \sum x_i^2 & -\sum x_i \\ -\sum x_i & n \end{bmatrix}$，并且$(1, 2)$这一项乘以$\sigma^2$等于$-\frac{\bar x\sigma^2}{S_{xx}}$。
3. 恰好当$\bar x = 0$时。在@fig:ols-sampling中，$\bar x = 5.5 > 0$：直线绕靠近$x = 5.5$的一点转动，因此在$x = 0$处与更陡的直线相交，且交点更低。
:::

::: solution exr:ols-rss-mean
1. $\mathbf{Y}^{\mathsf T}A\mathbf{Y} = \operatorname{tr}(A\mathbf{Y}\mathbf{Y}^{\mathsf T})$和$E\,\mathbf{Y}\mathbf{Y}^{\mathsf T} = \Sigma + \boldsymbol{\mu}\boldsymbol{\mu}^{\mathsf T}$。
2. 取$A = I - H$、$\Sigma = \sigma^2I$和$\boldsymbol{\mu} = X\boldsymbol{\beta}$。于是得到$\operatorname{tr}(A\Sigma) = (n - p)\sigma^2$和$(I - H)X\boldsymbol{\beta} = \mathbf{0}$。
3. 不对。平方根函数是严格凹的，因此除非$s$为常数，否则$E s < \sqrt{E s^2} = \sigma$。
:::

::: solution exr:ols-slope-interval
1. $s = \sqrt{0.367} = 0.606$和$\operatorname{se}_1 = \frac{s}{\sqrt{S_{xx}}} = \frac{0.606}{\sqrt{10}} = 0.192$。
2. $1.7 \pm 3.182 \cdot 0.192 = 1.7 \pm 0.61$，或$[1.09, 2.31]$。
3. $t = \frac{1.7 - 2}{0.192} = -1.57$，并且$|t| < 3.182$。2 位于该区间内，因此与数据一致。
:::

::: solution exr:ols-line-hat-values
1. 使用@exr:ols-covariance的逆矩阵，得到$h_{ii} = \frac{\sum_j x_j^2 - 2x_i\sum_j x_j + nx_i^2}{nS_{xx}}$。代入$\sum_j x_j^2 = S_{xx} + n\bar x^2$即可得到公式。
2. $h_{ii} = 0.2 + \frac{(x_i - 2)^2}{10}$给出$0.6, 0.3, 0.2, 0.3, 0.6$，其和为 2。
3. $C(X)$包含$\mathbf{1}$，因此$H - \frac1n\mathbf{1}\mathbf{1}^{\mathsf T}$是将$C(X)$投影到与$\mathbf{1}$正交部分上的正交投影。其对角元素$h_{ii} - \frac1n$是平方长度，因此都不小于 0。
:::

::: hint exr:ols-compute
1. 使用`Fit`时，预期相对误差接近$10^{-6}$；使用`NormalEquations`时，预期相对误差大于 1，如@ex:ols-ill-conditioned所示。
2. 两种方法都得到约14位正确数字，因为$\kappa = 14.7$。
3. 两个 CV 列在四舍五入后一致。在我们的运行中，三次项通常有最小的 CV，而不是真正的四次项：在$[10, 11]$中，三次多项式在$x^4$处与$0.008$相符，远低于噪声水平。
:::

::: solution exr:ols-delete-one-sm
1. 用右边乘以$A - \mathbf{x}\mathbf{x}^{\mathsf T}$，并利用$\mathbf{x}^{\mathsf T}A^{-1}\mathbf{x}$是一个数。
2. 设$h = \mathbf{x}_i^{\mathsf T}A^{-1}\mathbf{x}_i$，并利用$X^{\mathsf T}\mathbf{Y} = A\hat{\boldsymbol{\beta}}$。乘积为$\hat{\boldsymbol{\beta}} - A^{-1}\mathbf{x}_iY_i + \frac{A^{-1}\mathbf{x}_i(\hat Y_i - hY_i)}{1 - h} = \hat{\boldsymbol{\beta}} - \frac{A^{-1}\mathbf{x}_i(Y_i - \hat Y_i)}{1 - h}$。
3. 乘以$\mathbf{x}_i^{\mathsf T}$：$Y_i - \hat y_{(i)} = e_i + \frac{h_{ii}e_i}{1 - h_{ii}} = \frac{e_i}{1 - h_{ii}}$。平方，相加，再除以$n$。
:::

::: solution exr:ols-inference-rotation
1. $\mathbf{W} \sim \mathcal{N}_n(Q^{\mathsf T}X\boldsymbol{\beta}, \sigma^2Q^{\mathsf T}Q) = \mathcal{N}_n(Q^{\mathsf T}X\boldsymbol{\beta}, \sigma^2I)$由@thm:sdist-mvn-affine得出。由于$Q_1^{\mathsf T}X = R$和$Q_2^{\mathsf T}X = 0$，均值为$R\boldsymbol{\beta}$，然后是$n - p$个零。
2. $X^{\mathsf T}X = R^{\mathsf T}R$和$X^{\mathsf T}\mathbf{Y} = R^{\mathsf T}Q_1^{\mathsf T}\mathbf{Y}$。又有$H = Q_1Q_1^{\mathsf T}$，因此$I - H = Q_2Q_2^{\mathsf T}$，且$\lVert(I - H)\mathbf{Y}\rVert = \lVert Q_2^{\mathsf T}\mathbf{Y}\rVert$。
3. $\hat{\boldsymbol{\beta}}$依赖于$p$的前几个项，$\mathbf{W}$和$\operatorname{RSS}$依赖于最后$n - p$项，这些项相互独立。$\frac{\operatorname{RSS}}{\sigma^2}$是$n - p$个平方的标准正态变量的和。
:::

::: solution exr:ols-indicator-t
1. 设$n = n_1 + n_2$。$X^{\mathsf T}X = \begin{bmatrix} n & n_2 \\ n_2 & n_2 \end{bmatrix}$和$X^{\mathsf T}\mathbf{y} = (\sum_i y_i, \sum_{\text{group 2}} y_i)$。求解即得结果。
2. 拟合值就是各组均值，因此$\operatorname{RSS} = (n_1 - 1)s_1^2 + (n_2 - 1)s_2^2$，自由度为$n - 2$。
3. $(X^{\mathsf T}X)^{-1}$的$(2, 2)$项为$\frac{n}{n_1n_2} = \frac{1}{n_1} + \frac{1}{n_2}$。在@ex:ols-indicator中，$s = 1$和$t_1 = \frac{3}{\sqrt{2/3}} = 3.67$。
:::

::: solution exr:ols-ridge-svd
1. 堆叠设计矩阵的 Gram 矩阵为$X^{\mathsf T}X + \lambda I$，它与响应变量的乘积为$X^{\mathsf T}\mathbf{Y}$。
2. $S_\lambda = UD(D^2 + \lambda I)^{-1}DU^{\mathsf T}$，以及$\operatorname{tr}(UMU^{\mathsf T}) = \operatorname{tr} M$。极限为$p$和 0：该迹等于有效参数的个数。
:::

::: solution exr:ols-add-column
1. 每个$X_1\mathbf{b}$都等于$X_2(\mathbf{b}, 0)$，因此较大集合上的最小值不会更大。
2. 设$\tilde{\mathbf{z}} = (I - H_1)\mathbf{z} \ne \mathbf{0}$。则$C(X_2)$是$C(X_1)$加上垂直于它的$\tilde{\mathbf{z}}$所在直线，且$\operatorname{RSS}_2 = \operatorname{RSS}_1 - \frac{(\mathbf{e}_1^{\mathsf T}\tilde{\mathbf{z}})^2}{\lVert\tilde{\mathbf{z}}\rVert^2}$。
3. $R^2 = 1 - \frac{\operatorname{RSS}}{\operatorname{TSS}}$不会下降。$\bar R^2$可以下降，因为因子$\frac{n - 1}{n - p}$随$p$增大。
:::

::: solution exr:ols-legendre
1. $\sum_i(y_i - \mu)^2$的导数为$-2\sum_i(y_i - \mu)$，它在$\bar y$处等于 0。
2. $\mathbf{c}$处的梯度为$-2\sum_i(\mathbf{p}_i - \mathbf{c})$，在点的均值处等于$\mathbf{0}$。
3. $\ell(\boldsymbol{\beta}, \sigma^2) = -\frac n2\ln(2\pi\sigma^2) - \frac{\lVert\mathbf{y} - X\boldsymbol{\beta}\rVert^2}{2\sigma^2}$。对每个$\sigma^2$，它在$\hat{\boldsymbol{\beta}}$处最大。于是$\hat\sigma^2 = \frac{\operatorname{RSS}}{n} = \frac{n - p}{n}s^2$，这会使估计偏低。
:::

::: solution exr:ols-galton
1. 设$P$为中亲本值，$C$为后代值。$\operatorname{Var} P = \frac{\sigma^2}{2}$且$\operatorname{Cov}(C, P) = \rho\sigma^2$，因此斜率为$2\rho$，再由$\rho = \frac13$得$\frac23$。
2. $\frac{\operatorname{Cov}(C, P)}{\operatorname{Var} C} = \rho = \frac13$.
3. $\frac{\rho\sigma^2}{\sigma \cdot \sigma/\sqrt2} = \sqrt2\rho \approx 0.47$大于$\rho$：用两个亲本的平均值预测比用一个亲本更好。
:::

::: solution exr:ols-cook
1. 由@thm:ols-normal-inference的第 1 部分和@thm:sdist-projection-chi-squared，得$\frac{1}{\sigma^2}(\hat{\boldsymbol{\beta}} - \boldsymbol{\beta})^{\mathsf T}X^{\mathsf T}X(\hat{\boldsymbol{\beta}} - \boldsymbol{\beta}) \sim \chi^2(p)$。由第 2 和第 3 部分知，它与$\frac{(n - p)s^2}{\sigma^2} \sim \chi^2(n - p)$独立。两者之比再乘以$\frac{n - p}{p}$后，服从$F(p, n - p)$分布。
2. $D_i$是在$\mathbf{b} = \hat{\boldsymbol{\beta}}_{(i)}$处不等式左边的量除以$ps^2$。
3. 没有：最大的$D_i$为$0.39 < 0.881$。
:::
