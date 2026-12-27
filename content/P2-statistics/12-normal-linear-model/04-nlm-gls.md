---
title: 广义最小二乘法
---

高斯-马尔可夫定理要求误差具有相等的方差且不相关。许多数据集都违背了这一条件。大量量的测量值往往比小量的测量值具有更大的离散程度。在时间上连续取的读数通常存在相关性。不同大小样本的平均值具有不同的方差。本节讨论具有任意已知方差模式和相关性的误差。

## 模型与估计量

设$V$为已知的$n \times n$正定矩阵，且假设
$$ \mathbf{Y} = X\boldsymbol{\beta} + \boldsymbol{\varepsilon} , \qquad E\boldsymbol{\varepsilon} = \mathbf{0} , \qquad \operatorname{Cov}\boldsymbol{\varepsilon} = \sigma^2 V , $$
其中$\operatorname{rank} X = p$。尺度$\sigma^2$未知，$V$决定了协方差的形状。普通最小二乘法估计量仍然是无偏的，因为$E\hat{\boldsymbol{\beta}} = (X^{\mathsf T}X)^{-1}X^{\mathsf T}X\boldsymbol{\beta} = \boldsymbol{\beta}$。但它的协方差现在是
$$ \operatorname{Cov}\hat{\boldsymbol{\beta}} = \sigma^2 (X^{\mathsf T}X)^{-1}X^{\mathsf T}VX(X^{\mathsf T}X)^{-1} , $$ {#eq:nlm-ols-wrong-cov}
不是$\sigma^2(X^{\mathsf T}X)^{-1}$，第10章的标准误因此不对。

::: definition def:nlm-gls (广义最小二乘法)
在$\operatorname{Cov}\boldsymbol{\varepsilon} = \sigma^2 V$的模型中，**广义最小二乘法**估计量是使$(\mathbf{y} - X\mathbf{b})^{\mathsf T}V^{-1}(\mathbf{y} - X\mathbf{b})$最小的向量$\hat{\boldsymbol{\beta}}_{\mathrm{GLS}}$，即
$$ \hat{\boldsymbol{\beta}}_{\mathrm{GLS}} = (X^{\mathsf T}V^{-1}X)^{-1}X^{\mathsf T}V^{-1}\mathbf{Y} . $$ {#eq:nlm-gls}
当$V = \operatorname{diag}(v_1, \dots, v_n)$时，它最小化以$w_i = \frac{1}{v_i}$为权重的$\sum_i w_i(y_i - \mathbf{x}_i^{\mathsf T}\mathbf{b})^2$，称为**加权最小二乘法**。
:::

::: lean def:nlm-gls
:::

加权最小二乘法的权重是方差的倒数。方差为两倍的读数，权重只有一半。公式@eq:nlm-gls由下面的定理得出，该定理把问题化为普通最小二乘问题。

## 白化

矩阵$V$是正定的，因此有一个正定的平方根$V^{1/2}$，满足$V^{1/2}V^{1/2} = V$（@thm:spec-square-root）。逆矩阵$V^{-1/2} = (V^{1/2})^{-1}$也是对称的。在模型左边乘以$V^{-1/2}$：
$$ \mathbf{Y}^* = X^*\boldsymbol{\beta} + \boldsymbol{\varepsilon}^* , \qquad \mathbf{Y}^* = V^{-1/2}\mathbf{Y} , \quad X^* = V^{-1/2}X , \quad \boldsymbol{\varepsilon}^* = V^{-1/2}\boldsymbol{\varepsilon} . $$
新误差的均值为$\mathbf{0}$，协方差为$\sigma^2 V^{-1/2}VV^{-1/2} = \sigma^2 I_n$。这一步叫白化，因为协方差为$\sigma^2 I_n$的误差称为白噪声。新模型满足第10章的条件。

::: theorem thm:nlm-aitken (艾特肯定理)
假设$\mathbf{Y} = X\boldsymbol{\beta} + \boldsymbol{\varepsilon}$，其中$\operatorname{rank} X = p$、$E\boldsymbol{\varepsilon} = \mathbf{0}$和$\operatorname{Cov}\boldsymbol{\varepsilon} = \sigma^2 V$，且$V$已知并且是正定的。

1. 对于每一个$\mathbf{a} \in \mathbb{R}^p$，$\mathbf{a}^{\mathsf T}\hat{\boldsymbol{\beta}}_{\mathrm{GLS}}$是$\mathbf{a}^{\mathsf T}\boldsymbol{\beta}$的最佳线性无偏估计量。
2. $\operatorname{Cov}\hat{\boldsymbol{\beta}}_{\mathrm{GLS}} = \sigma^2(X^{\mathsf T}V^{-1}X)^{-1}$.
3. 统计量$s_V^2 = \frac{1}{n - p}(\mathbf{Y} - X\hat{\boldsymbol{\beta}}_{\mathrm{GLS}})^{\mathsf T}V^{-1}(\mathbf{Y} - X\hat{\boldsymbol{\beta}}_{\mathrm{GLS}})$是$\sigma^2$的无偏估计。
4. 如果误差服从正态分布，则@thm:ols-normal-inference的结果成立，其中$\hat{\boldsymbol{\beta}}_{\mathrm{GLS}}$、$s_V^2$和$(X^{\mathsf T}V^{-1}X)^{-1}$代替$\hat{\boldsymbol{\beta}}$、$s^2$和$(X^{\mathsf T}X)^{-1}$。
:::

::: proof
矩阵$X^* = V^{-1/2}X$的秩为$p$，因为$V^{-1/2}$是可逆的。它的最小二乘估计量是
$$ (X^{*\mathsf T}X^*)^{-1}X^{*\mathsf T}\mathbf{Y}^* = (X^{\mathsf T}V^{-1/2}V^{-1/2}X)^{-1}X^{\mathsf T}V^{-1/2}V^{-1/2}\mathbf{Y} = \hat{\boldsymbol{\beta}}_{\mathrm{GLS}} , $$
因为$V^{-1/2}V^{-1/2} = V^{-1}$。它最小化了$\lVert \mathbf{y}^* - X^*\mathbf{b} \rVert^2 = (\mathbf{y} - X\mathbf{b})^{\mathsf T}V^{-1}(\mathbf{y} - X\mathbf{b})$，这证明了@eq:nlm-gls。

1. 一个线性估计量$\mathbf{c}^{\mathsf T}\mathbf{Y}$等于$(V^{1/2}\mathbf{c})^{\mathsf T}\mathbf{Y}^*$，且$\mathbf{c} \mapsto V^{1/2}\mathbf{c}$是$\mathbb{R}^n$的双射。因此，从$\mathbf{Y}$和从$\mathbf{Y}^*$对$\mathbf{a}^{\mathsf T}\boldsymbol{\beta}$的线性无偏估计量是相同的随机变量。在白化模型中，@thm:nlm-gauss-markov成立。
2. 根据白化模型中的@thm:ols-moments，协方差为$\sigma^2(X^{*\mathsf T}X^*)^{-1} = \sigma^2(X^{\mathsf T}V^{-1}X)^{-1}$。
3. 该统计量是白化模型的残差平方和除以$n - p$，由@prop:ols-rss-expectation可知它是无偏的。
4. 若$\boldsymbol{\varepsilon}$服从正态分布，则$\boldsymbol{\varepsilon}^* = V^{-1/2}\boldsymbol{\varepsilon}$（@thm:sdist-mvn-affine）也服从正态分布，协方差为$\sigma^2 I_n$。将@thm:ols-normal-inference用于白化模型。
:::

::: lean thm:nlm-aitken
:::

任意可逆的$L$，只要满足$LL^{\mathsf T} = V$，也一样能白化：$L^{-1}\boldsymbol{\varepsilon}$的协方差为$\sigma^2 L^{-1}VL^{-\mathsf T} = \sigma^2 I_n$，证明同样成立。程序中使用@thm:cholesky的Cholesky因子，它是对称平方根之外的另一种选择，是三角矩阵，计算成本低。

::: example ex:nlm-spring-wls (伸长量随负载增大的弹簧)
假设弹簧在负载$x_i$时的读数误差的方差为$\sigma^2 x_i$，则$V = \operatorname{diag}(1, 2, 3, 4, 5)$，权重为$w_i = \frac{1}{x_i}$。于是
$$ X^{\mathsf T}V^{-1}X = \begin{pmatrix} 2.2833 & 5 \\ 5 & 15 \end{pmatrix} , \qquad X^{\mathsf T}V^{-1}\mathbf{y} = \begin{pmatrix} 7.3667 \\ 20 \end{pmatrix} , $$
并且@eq:nlm-gls给出$\hat{\boldsymbol{\beta}}_{\mathrm{GLS}} = (1.135, 0.955)$。它的协方差是$\sigma^2\begin{pmatrix} 1.622 & -0.541 \\ -0.541 & 0.247 \end{pmatrix}$。在相同的$V$下，@eq:nlm-ols-wrong-cov给出了普通最小二乘法的协方差$\sigma^2\begin{pmatrix} 2.1 & -0.7 \\ -0.7 & 0.3 \end{pmatrix}$，且差值是半正定的，正如定理所述。从数据$s_V^2 = 0.191$可知，截距的标准误是$0.556$，斜率的标准误是$0.217$。
:::

@fig:nlm-gls展示了权重的作用。右侧的点噪声较大，普通最小二乘法会让它们推动直线。加权最小二乘法主要依据左侧噪声较小的点。两种估计量都是无偏的，但加权斜率的离散程度更小，正如@thm:nlm-aitken所预测的。

::: figure fig:nlm-gls {fig=p2-nlm-gls width=1}
四十个模拟数据点，满足$Y_i = 2 + 0.5x_i + \varepsilon_i$和$\operatorname{sd}\varepsilon_i = 0.25x_i$，所以离散程度随$x$增大（种子为7）。图（a）给出了数据、真实直线、普通最小二乘直线和权重为$x_i^{-2}$的加权最小二乘直线。图（b）给出了两个斜率估计量在2000组模拟数据上的抽样分布：两者都以$0.5$为中心，加权估计量的分布更窄。
:::

## 计算

::: algorithm alg:nlm-gls (白化法求广义最小二乘估计)
输入：秩为$p$的$n \times p$矩阵$X$，$\mathbf{y} \in \mathbb{R}^n$，以及正定矩阵$V$。输出：$\hat{\boldsymbol{\beta}}_{\mathrm{GLS}}$及其标准误。

1. 计算$V$的Cholesky因子$L$，为下三角矩阵，且满足$LL^{\mathsf T} = V$。若某个主元非正，停止：$V$不是正定矩阵。
2. 按列逐列求解$L X^* = X$，按前向代入法求解$L\mathbf{y}^* = \mathbf{y}$。
3. 用普通最小二乘法在$X^*$上拟合$\mathbf{y}^*$，使用@alg:ols-qr。
4. 报告白化拟合的系数$s_V^2$及标准误。
:::

第二步永远不会形成$V^{-1}$。这里它出现在`GLS`包的`linmodel`中，随后调用第10章的`regress.Fit`：

```go file=examples/P2/linmodel/linmodel.go region=whiten
    p := len(X[0])
    Xw := make([][]float64, n)
    for i := range Xw {
        Xw[i] = make([]float64, p)
    }
    col := make([]float64, n)
    for j := 0; j < p; j++ { // solve L x* = x for each column x of X
        for i := range col {
            col[i] = X[i][j]
        }
        for i, v := range forward(L, col) {
            Xw[i][j] = v
        }
    }
    yw := forward(L, y) // Cov(L^{-1} Y) = sigma^2 L^{-1} V L^{-T} = sigma^2 I
```

对于加权最小二乘法，$L = \operatorname{diag}(\sqrt{v_i})$，第二步将矩阵$X$的第$i$行乘以$\sqrt{w_i}$，再乘以$y_i$。函数`WLS`无需通用求解器即可完成此操作。测试验证了当`GLS`结合$V = I$时得到普通最小二乘拟合，且当`GLS`使用对角阵$V$时，其结果与`WLS`相同。

::: pitfall pit:nlm-estimated-v (估计的V不是已知的V)
实际上，$V$很少是已知的。常见的做法是：先拟合普通最小二乘，用残差对各方差建模，再用估计的权重重新拟合。结果有用，但@thm:nlm-aitken对它不成立：权重依赖数据，估计量不再是线性的，标准误也忽略了权重中的误差。如果方差模型错了，标准误可能小得多。第@sec:nlm-robustness节的夹心标准误不需要为方差建模。
:::

亚历山大·艾特肯在1936年的一篇论文中给出了估计量@eq:nlm-gls，并证明了它的最优性[@aitken1936]。

::: check chk:nlm-gls
1. 三个观测值的方差分别为$\sigma^2$、$4\sigma^2$和$4\sigma^2$，均值同为$\mu$。求$\mu$的最佳线性无偏估计量的权重。
2. 为什么白化模型中会出现$\operatorname{Cov}\boldsymbol{\varepsilon}^* = \sigma^2 I_n$？
3. 在@ex:nlm-spring-wls中，哪个斜率估计量的方差更小？小多少倍？
:::
