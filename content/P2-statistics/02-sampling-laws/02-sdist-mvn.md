---
title: 多元正态分布
---

一个样本$X_1, \ldots, X_n$是$\mathbb{R}^n$中的一个随机向量$\mathbf{X}$。要同时研究$\overline{X}$和$S^2$，我们需要$\mathbf{X}$及其线性变换的联合分布。对于正态样本，多元正态分布包含了所有这些内容。P1处理了两个变量的情况（@def:bivariate-normal）；本节从独立的标准正态变量出发，构建一般情况，正如P1将$\mathcal{N}(\mu, \sigma^2)$建立为$\mu + \sigma Z$。

## 均值向量与协方差矩阵

向量是列向量，用粗体表示，而$\mathbf{a}^{\mathsf T}$是转置。设$\mathbf{X} = (X_1, \ldots, X_p)^{\mathsf T}$是一个随机向量，其分量具有有限方差。它的均值是向量$\mathbb{E}[\mathbf{X}]$，其分量为$\mathbb{E}[X_i]$。它的**协方差矩阵**是$p \times p$矩阵。
$$ \operatorname{Cov}(\mathbf{X}) = \mathbb{E}\big[(\mathbf{X} - \mathbb{E}\mathbf{X})(\mathbf{X} - \mathbb{E}\mathbf{X})^{\mathsf T}\big] , $$
其元素$(i, j)$为$\operatorname{Cov}(X_i, X_j)$（@def:covariance）。对角线上的元素表示方差。该矩阵是对称的，因为$\operatorname{Cov}(X_i, X_j) = \operatorname{Cov}(X_j, X_i)$。

设$B$为一个$q \times p$矩阵，$\mathbf{c}$是$\mathbb{R}^q$中的一个向量。均值具有线性性质，因此$\mathbb{E}[B\mathbf{X} + \mathbf{c}] = B \, \mathbb{E}[\mathbf{X}] + \mathbf{c}$。向量$B\mathbf{X} + \mathbf{c}$减去其均值得到$B(\mathbf{X} - \mathbb{E}\mathbf{X})$，所以
$$ \operatorname{Cov}(B\mathbf{X} + \mathbf{c}) = \mathbb{E}\big[B(\mathbf{X} - \mathbb{E}\mathbf{X})(\mathbf{X} - \mathbb{E}\mathbf{X})^{\mathsf T} B^{\mathsf T}\big] = B \operatorname{Cov}(\mathbf{X}) \, B^{\mathsf T} . $$ {#eq:sdist-cov-rule}
当$B = \mathbf{a}^{\mathsf T}$，即只有一行时，该规则给出$\operatorname{Var}(\mathbf{a}^{\mathsf T}\mathbf{X}) = \mathbf{a}^{\mathsf T} \operatorname{Cov}(\mathbf{X}) \, \mathbf{a}$。方差永远不会为负，因此协方差矩阵是半正定的（@def:positive-semidefinite），A1的样本协方差矩阵也是如此（@thm:covariance-psd）。当某个组合$\mathbf{a}^{\mathsf T}\mathbf{X}$的方差为 0 时，即当$\mathbf{X}$以概率 1 落在一个超平面内时，该矩阵是奇异的。

## 定义

$\mathbb{R}^k$中的标准正态向量是由$\mathbf{Z} = (Z_1, \ldots, Z_k)^{\mathsf T}$个相互独立的标准正态变量构成的向量。它的均值为$\mathbf{0}$，协方差矩阵为单位矩阵$I_k$。

::: definition def:sdist-mvn (多元正态分布)
若$\mathbf{X} = \boldsymbol{\mu} + A\mathbf{Z}$，其中$\boldsymbol{\mu}$是$\mathbb{R}^p$中的向量，$A$是$p \times k$矩阵，$\mathbf{Z}$是$\mathbb{R}^k$中的标准正态向量，则称$\mathbb{R}^p$中的随机向量$\mathbf{X}$具有**多元正态分布**。当$\Sigma = AA^{\mathsf T}$时，记作$\mathbf{X} \sim \mathcal{N}_p(\boldsymbol{\mu}, \Sigma)$。
:::

::: lean def:sdist-mvn
:::

由@eq:sdist-cov-rule可知，$\boldsymbol{\mu}$是$\mathbf{X}$的均值，$\Sigma = A I_k A^{\mathsf T}$是它的协方差矩阵。许多矩阵$A$给出同一个$\Sigma$；矩母函数表明，分布只依赖于$\boldsymbol{\mu}$和$\Sigma$。对于随机向量，其矩母函数在$\mathbb{R}^p$上定义为$M_{\mathbf{X}}(\mathbf{t}) = \mathbb{E}[e^{\mathbf{t}^{\mathsf T}\mathbf{X}}]$，其中$\mathbf{t}$。令$\mathbf{s} = A^{\mathsf T}\mathbf{t}$，于是有$\mathbf{t}^{\mathsf T} A \mathbf{Z} = \mathbf{s}^{\mathsf T}\mathbf{Z} = \sum_j s_j Z_j$。$Z_j$相互独立，且$\mathbb{E}[e^{sZ_j}] = e^{s^2/2}$（@prop:mgf-normal），所以
$$ M_{\mathbf{X}}(\mathbf{t}) = e^{\mathbf{t}^{\mathsf T}\boldsymbol{\mu}} \prod_{j=1}^k e^{s_j^2 / 2} = \exp\Big(\mathbf{t}^{\mathsf T}\boldsymbol{\mu} + \frac12 \mathbf{t}^{\mathsf T}\Sigma\mathbf{t}\Big) , $$ {#eq:sdist-mvn-mgf}
因为 $\sum_j s_j^2 = \mathbf{s}^{\mathsf T}\mathbf{s} = \mathbf{t}^{\mathsf T}AA^{\mathsf T}\mathbf{t}$。矩生成函数仅依赖于 $\boldsymbol{\mu}$ 和 $\Sigma$。矩生成函数的唯一性定理（@thm:mgf-uniqueness）对随机向量成立：若两个随机向量在 $\mathbf{0}$ 附近具有有限且相等的矩生成函数，则它们的分布相同。我们不证明该定理；其证明可通过 $\mathbb{R}^p$ [@billingsley1995] 中的特征函数完成。因此，分布 $\mathcal{N}_p(\boldsymbol{\mu}, \Sigma)$ 是良定义的。

任意半正定矩阵$\Sigma$都是某个正态向量的协方差矩阵。谱定理（@thm:spectral-real）将$\Sigma = Q\Lambda Q^{\mathsf T}$写成如下形式：其中$Q$正交，$\Lambda$是对角矩阵，对角线元素为$\lambda_i \ge 0$。把矩阵$\Lambda^{1/2}$的对角线元素取为$\sqrt{\lambda_i}$，得到矩阵$A = Q\Lambda^{1/2}$，它具有$AA^{\mathsf T} = \Sigma$。

## 仿射映射

::: theorem thm:sdist-mvn-affine (正态向量的仿射像)
设$\mathbf{X} \sim \mathcal{N}_p(\boldsymbol{\mu}, \Sigma)$，设$B$为一个$q \times p$矩阵，设$\mathbf{c}$是$\mathbb{R}^q$中的一个向量。则
$$ B\mathbf{X} + \mathbf{c} \sim \mathcal{N}_q(B\boldsymbol{\mu} + \mathbf{c}, \, B\Sigma B^{\mathsf T}) . $$
特别地，每个分量$X_i$是$\mathcal{N}(\mu_i, \Sigma_{ii})$，每个组合$\mathbf{a}^{\mathsf T}\mathbf{X}$是$\mathcal{N}(\mathbf{a}^{\mathsf T}\boldsymbol{\mu}, \mathbf{a}^{\mathsf T}\Sigma\mathbf{a})$。
:::

::: proof
写出$\mathbf{X} = \boldsymbol{\mu} + A\mathbf{Z}$，其中$AA^{\mathsf T} = \Sigma$。那么$B\mathbf{X} + \mathbf{c} = (B\boldsymbol{\mu} + \mathbf{c}) + (BA)\mathbf{Z}$，它具有@def:sdist-mvn的形式，对应的矩阵是$BA$。它的协方差矩阵是$BA(BA)^{\mathsf T} = BAA^{\mathsf T}B^{\mathsf T} = B\Sigma B^{\mathsf T}$。对于特殊情况，取$B$为行$\mathbf{e}_i^{\mathsf T}$或行$\mathbf{a}^{\mathsf T}$，并取$\mathbf{c} = \mathbf{0}$。
:::

::: lean thm:sdist-mvn-affine
:::

该定理表明，这个分布族在仿射映射下封闭，且参数按照@eq:sdist-cov-rule的规则变化。当$p = 1$时，这一规则就是$a X + b$是正态的（@thm:normal-affine）。

::: example ex:sdist-two-tests (哪一科的成绩更高？)
一名学生在两次考试中的成绩为$(X_1, X_2) \sim \mathcal{N}_2(\boldsymbol{\mu}, \Sigma)$，其中$\boldsymbol{\mu} = (60, 65)^{\mathsf T}$；标准差分别为 10 和 12，相关系数为 0.6。因此$\Sigma$的行为$(100, 72)$和$(72, 144)$。随机选一名学生 Minh，他第二次考试成绩更高的概率是多少？两次成绩之差为$X_2 - X_1 = \mathbf{a}^{\mathsf T}\mathbf{X}$，其中$\mathbf{a} = (-1, 1)^{\mathsf T}$。由@thm:sdist-mvn-affine可知，该差值服从正态分布，均值为$65 - 60 = 5$，方差为
$$ \mathbf{a}^{\mathsf T}\Sigma\mathbf{a} = 100 - 2 \cdot 72 + 144 = 100 . $$
所以 $\mathbb{P}(X_2 > X_1) = \mathbb{P}(\mathcal{N}(5, 100) > 0) = \Phi(0.5) \approx 0.691$。
:::

## 密度

当$\Sigma$是奇异的时，$\mathbf{X}$位于$\mathbb{R}^p$的一个真仿射子空间上，且无密度。当$\Sigma$是正定的时，它有密度。

::: proposition prop:sdist-mvn-density (正态向量的密度) {lean="none: Mathlib has no density of the multivariate Gaussian law; the change of variables by a square root of the covariance matrix is long"}
设$\mathbf{X} \sim \mathcal{N}_p(\boldsymbol{\mu}, \Sigma)$中$\Sigma$为正定矩阵。则$\mathbf{X}$具有密度
$$ f(\mathbf{x}) = \frac{1}{(2\pi)^{p/2} \sqrt{\det \Sigma}} \exp\Big(-\frac12 (\mathbf{x} - \boldsymbol{\mu})^{\mathsf T}\Sigma^{-1}(\mathbf{x} - \boldsymbol{\mu})\Big) , \qquad \mathbf{x} \in \mathbb{R}^p . $$ {#eq:sdist-mvn-density}
:::

::: proof
由于分布仅依赖于$\boldsymbol{\mu}$和$\Sigma$，我们可以取$\mathbf{X} = \boldsymbol{\mu} + A\mathbf{Z}$，其中$A$是方阵且可逆，例如 Cholesky 因子，使得$k = p$成立。向量$\mathbf{Z}$的密度为$(2\pi)^{-p/2} e^{-\mathbf{z}^{\mathsf T}\mathbf{z}/2}$。映射$\mathbf{z} \mapsto \boldsymbol{\mu} + A\mathbf{z}$是$\mathbb{R}^p$到自身的双射，逆映射为$\mathbf{x} \mapsto A^{-1}(\mathbf{x} - \boldsymbol{\mu})$，其雅可比矩阵为$A^{-1}$。由变量替换公式（@thm:change-of-variables），即$p$个变量的@thm:jd-change-of-variables形式，$\mathbf{X}$的密度为
$$ f(\mathbf{x}) = (2\pi)^{-p/2} \exp\Big(-\frac12 \lVert A^{-1}(\mathbf{x} - \boldsymbol{\mu}) \rVert^2\Big) \, |\det A^{-1}| . $$
现在 $\lVert A^{-1}\mathbf{y} \rVert^2 = \mathbf{y}^{\mathsf T}(A^{-1})^{\mathsf T}A^{-1}\mathbf{y} = \mathbf{y}^{\mathsf T}(AA^{\mathsf T})^{-1}\mathbf{y} = \mathbf{y}^{\mathsf T}\Sigma^{-1}\mathbf{y}$，以及 $\det \Sigma = (\det A)^2$，所以 $|\det A^{-1}| = (\det \Sigma)^{-1/2}$。
:::

对于$p = 2$，@eq:sdist-mvn-density就是 P1 中的二元正态密度（@def:bivariate-normal）。该密度在满足二次型$(\mathbf{x} - \boldsymbol{\mu})^{\mathsf T}\Sigma^{-1}(\mathbf{x} - \boldsymbol{\mu})$为常数的集合上是常数。当$\Sigma = Q\Lambda Q^{\mathsf T}$时，这些集合是以$\boldsymbol{\mu}$为中心、轴沿$\Sigma$的特征向量方向、半轴长与$\sqrt{\lambda_i}$成比例的椭球面。@fig:sdist-mvn-contours在平面中画出了它们。

::: figure fig:sdist-mvn-contours {fig=p2-sdist-mvn-contours width=1}
平面内三个正态密度的等高线，分别在$(\mathbf{x} - \boldsymbol{\mu})^{\mathsf T}\Sigma^{-1}(\mathbf{x} - \boldsymbol{\mu}) = 1, 4, 9$处。线段是椭圆的轴：$\Sigma$的特征向量乘以$\sqrt{\lambda_i}$。左图：$\Sigma = I$，为圆。中图：$\Sigma$对角，元素为2和0.5。右图：$\Sigma$方差为1且相关系数为0.8，特征值为1.8和0.2，轴沿对角线方向。
:::

## 不相关的分量相互独立

对于任意随机变量，独立性意味着协方差为零，反之不一定成立。对于正态向量的分量，反之成立。

::: theorem thm:sdist-mvn-independence (正态向量的不相关块是相互独立的。)
设$\mathbf{X} \sim \mathcal{N}_p(\boldsymbol{\mu}, \Sigma)$，并把$\mathbf{X}$分成两个块：$\mathbb{R}^{p_1}$中的$\mathbf{X}_1$和$\mathbb{R}^{p_2}$中的$\mathbf{X}_2$，同时把$\Sigma$按同样方式分成块$\Sigma_{11}$、$\Sigma_{12}$、$\Sigma_{21}$、$\Sigma_{22}$。那么，$\mathbf{X}_1$与$\mathbf{X}_2$相互独立，当且仅当$\Sigma_{12} = 0$，即$\mathbf{X}_1$的每个分量都与$\mathbf{X}_2$的每个分量不相关。多于两个块时结论同样成立。
:::

::: proof
如果各块相互独立，那么一个块的分量与另一个块的分量的协方差为 0（@thm:expectation-product-independent）。反之，设$\Sigma_{12} = 0$；那么$\Sigma_{21} = \Sigma_{12}^{\mathsf T} = 0$。把$\mathbf{t}$分成$\mathbf{t}_1$和$\mathbf{t}_2$。@eq:sdist-mvn-mgf中的二次型没有交叉项：$\mathbf{t}^{\mathsf T}\Sigma\mathbf{t} = \mathbf{t}_1^{\mathsf T}\Sigma_{11}\mathbf{t}_1 + \mathbf{t}_2^{\mathsf T}\Sigma_{22}\mathbf{t}_2$。所以
$$ M_{\mathbf{X}}(\mathbf{t}) = \exp\Big(\mathbf{t}_1^{\mathsf T}\boldsymbol{\mu}_1 + \frac12 \mathbf{t}_1^{\mathsf T}\Sigma_{11}\mathbf{t}_1\Big) \exp\Big(\mathbf{t}_2^{\mathsf T}\boldsymbol{\mu}_2 + \frac12 \mathbf{t}_2^{\mathsf T}\Sigma_{22}\mathbf{t}_2\Big) . $$
由@thm:sdist-mvn-affine、$\mathbf{X}_1 \sim \mathcal{N}_{p_1}(\boldsymbol{\mu}_1, \Sigma_{11})$和$\mathbf{X}_2 \sim \mathcal{N}_{p_2}(\boldsymbol{\mu}_2, \Sigma_{22})$可知。设$\mathbf{Y}_1$与$\mathbf{Y}_2$是独立向量，各自服从这两种分布。$(\mathbf{Y}_1, \mathbf{Y}_2)$的矩生成函数是它们各自矩生成函数的乘积，即上文右边所示结果。由唯一性可知，$\mathbf{X}$的两个分块相互独立。
:::

::: lean thm:sdist-mvn-independence
:::

该定理需要联合分布为正态分布：两个协方差为0的正态变量不一定相互独立。

::: check chk:sdist-mvn
1. 设$\mathbf{X} \sim \mathcal{N}_3(\mathbf{0}, I_3)$。给出$X_1 + X_2 + X_3$的分布以及数对$(X_1 + X_2, X_1 - X_2)$的分布。这个数对的两个分量相互独立吗？
2. 行分别为$(1, 2)$和$(2, 1)$的矩阵能否是一个随机向量的协方差矩阵？
3. 设$\mathbf{X} \sim \mathcal{N}_2(\mathbf{0}, \Sigma)$的方差为4和9，协方差为3。求数$b$，使得$X_2 - bX_1$与$X_1$相互独立。
:::
