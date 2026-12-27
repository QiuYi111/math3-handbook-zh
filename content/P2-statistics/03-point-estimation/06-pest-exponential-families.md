---
title: 指数族
---

在@ex:pest-factorization-cases中，伯努利、正态和指数模型都有固定维数的充分统计量：无论样本多大，都只有一个或两个和。在每种情形下，密度的对数都是形如（$\theta$的函数）×（$x$的函数）的各项之和。形如这样的模型称为指数族，P1中大多数经典分布都属于指数族。

## 定义

::: definition def:pest-exponential-family (指数族)
设模型$\{P_\theta : \theta \in \Theta\}$的概率质量函数或密度函数为$f(x; \theta)$。若满足下面的形式，则称它是$k$参数的**指数族**：
$$ f(x; \theta) = h(x) \exp\Big( \sum_{j=1}^k \eta_j(\theta) \, T_j(x) - B(\theta) \Big) $$
对所有$x$和$\theta$，存在函数$h \ge 0$、$T_1, \dots, T_k$关于$x$和$\eta_1, \dots, \eta_k$，以及$B$关于$\theta$。当我们将$\eta = (\eta_1, \dots, \eta_k)$本身作为参数时，这个族就处于其自然形式。
$$ f(x; \eta) = h(x) \exp\big( \eta \cdot T(x) - A(\eta) \big) , \qquad A(\eta) = \ln \int h(x) \, e^{\eta \cdot T(x)} \, dx , $$
对质量函数，把积分换成求和。这时$\eta$是**自然参数**，$A$是**对数归一化函数**。自然参数空间是所有满足$A(\eta) < \infty$的$\eta$组成的集合。
:::

::: lean def:pest-exponential-family
:::

函数$A$不是随意选的。它是使$f$成为概率质量函数或密度函数的那个常数的对数，所以由$h$和$T$决定。集合$h(x) > 0$对所有参数都相同。这是很强的限制，我们将在@pit:pest-expfam-support中再讨论。

::: example ex:pest-expfam-cases
1. 伯努利分布。对$x \in \{0, 1\}$和$0 < p < 1$，有$p^x (1 - p)^{1 - x} = \exp\big( x \ln \frac{p}{1 - p} + \ln(1 - p) \big)$。所以$T(x) = x$，$h = 1$，自然参数是对数几率$\eta = \ln \frac{p}{1-p}$。于是$1 - p = \frac{1}{1 + e^\eta}$，$A(\eta) = \ln(1 + e^\eta)$。
2. 泊松分布。$e^{-\lambda} \frac{\lambda^x}{x!} = \frac{1}{x!} \exp(x \ln \lambda - \lambda)$。所以$T(x) = x$，$h(x) = \frac{1}{x!}$，$\eta = \ln \lambda$，$A(\eta) = e^\eta$。
3. 指数分布。对$x > 0$有$\lambda e^{-\lambda x} = \exp(-\lambda x + \ln \lambda)$。所以$T(x) = x$，$\eta = -\lambda$，$A(\eta) = -\ln(-\eta)$，其中$\eta < 0$。
4. 正态分布。
$$ \frac{1}{\sqrt{2\pi}\sigma} e^{-(x - \mu)^2 / (2\sigma^2)} = \frac{1}{\sqrt{2\pi}} \exp\Big( \frac{\mu}{\sigma^2} x - \frac{1}{2\sigma^2} x^2 - \frac{\mu^2}{2\sigma^2} - \ln \sigma \Big) . $$
所以$k = 2$、$T(x) = (x, x^2)$和$\eta = \big( \frac{\mu}{\sigma^2}, -\frac{1}{2\sigma^2} \big)$。
5. 伽马分布。对$x > 0$有$\frac{\beta^\alpha}{\Gamma(\alpha)} x^{\alpha - 1} e^{-\beta x} = \frac1x \exp\big( \alpha \ln x - \beta x + \alpha \ln\beta - \ln \Gamma(\alpha) \big)$，其中$T(x) = (\ln x, x)$，$\eta = (\alpha, -\beta)$。
:::

贝塔分布是两参数族，其统计量为$T(x) = (\ln x, \ln(1 - x))$（@exr:pest-beta-family）。

## 充分统计量与矩

从指数族中抽取的样本仍然是一个指数族，因子分解定理可直接得出其充分统计量。

::: proposition prop:pest-expfam-sufficient (指数族的充分统计量) {lean="none: this library has only the joint function of the sample, not that the vector of sums is sufficient"}
设$X_1, \dots, X_n$是来自$k$参数指数族的样本，如@def:pest-exponential-family所述。那么该样本的联合分布函数为
$$ \prod_{i=1}^n f(x_i; \theta) = \Big( \prod_{i=1}^n h(x_i) \Big) \exp\Big( \sum_{j=1}^k \eta_j(\theta) \sum_{i=1}^n T_j(x_i) - n B(\theta) \Big) , $$
并且和向量$\big( \sum_i T_1(X_i), \dots, \sum_i T_k(X_i) \big)$对$\theta$是充分的。
:::

::: proof
指数之和就是和的指数，由此得到公式。它具有@thm:pest-factorization中$g(t(x); \theta) \, h_n(x)$的形式，其中$t(x)$是和向量，$h_n(x) = \prod_i h(x_i)$，$g(t; \theta) = \exp\big( \sum_j \eta_j(\theta) t_j - n B(\theta) \big)$。
:::

所以对任意$n$，数据可归结为$k$个数：$\sum_i X_i$（伯努利、泊松和指数模型），$(\sum_i X_i, \sum_i X_i^2)$（正态模型），$(\sum_i \ln X_i, \sum_i X_i)$（伽马模型）。

对数归一化函数包含了$T$的各阶矩。@fig:pest-expfam展示了泊松模型的情形。

::: proposition prop:pest-expfam-moments (由对数归一化函数求矩)
设$f(x; \eta) = h(x) \exp(\eta \, T(x) - A(\eta))$为自然形式的一参数族，设$\eta$为自然参数空间的内点。那么$T$在0附近有矩生成函数，且
$$ E_\eta T = A'(\eta) , \qquad \operatorname{Var}_\eta T = A''(\eta) . $$
特别地，$A$在自然参数空间的内部是凸的。
:::

::: proof
我们针对密度函数证明；对概率质量函数，把积分换成求和。取$s$足够小，使$\eta + s$仍在自然参数空间内，则
$$ E_\eta e^{sT} = \int h(x) \, e^{(\eta + s) T(x) - A(\eta)} \, dx = e^{A(\eta + s) - A(\eta)} \int h(x) \, e^{(\eta + s) T(x) - A(\eta + s)} \, dx = e^{A(\eta + s) - A(\eta)} , $$
因为最后一个积分是以$\eta + s$为参数的分布的总质量。所以$T$的矩生成函数$M(s) = e^{A(\eta + s) - A(\eta)}$在$s = 0$（@def:mgf）附近有限。因此$M$在0处各阶导数都存在，$A(\eta + s) = A(\eta) + \ln M(s)$也是如此。由@thm:mgf-moments得$E_\eta T = M'(0) = A'(\eta)$和$E_\eta T^2 = M''(0) = A''(\eta) + A'(\eta)^2$。所以$\operatorname{Var}_\eta T = A''(\eta) \ge 0$，且$A$是凸函数。
:::

::: lean prop:pest-expfam-moments
:::

::: figure fig:pest-expfam {fig=p2-pest-expfam width=0.75}
泊松模型在自然形式下的对数归一化函数为$A(\eta) = e^\eta$。在$\eta = \ln 2$处，即$\operatorname{Poisson}(2)$的参数处，切线斜率是分布的均值$A'(\ln 2) = 2$。曲率$A''(\ln 2) = 2$是方差。
:::

对于泊松模型，$A(\eta) = e^\eta$，所以$A'(\eta) = A''(\eta) = e^\eta = \lambda$：均值和方差都等于$\lambda$，与@thm:poisson-mean-variance一致。只用一个函数的导数，就得到均值和方差，不必求和或积分。

该命题还把指数族与矩估计法联系起来。在单参数族中，关于$T$的矩方程是
$$ A'(\hat\eta) = \frac1n \sum_{i=1}^n T(X_i) . $$
由于当$T$不是常数时$A'' > 0$，所以$A'$递增，而该方程至多有一个解。第四章表明，该解也是最大似然估计量，因此在指数族中，这两种方法一致。

::: pitfall pit:pest-expfam-support (一个会移动的支撑点不属于指数族。)
在$(0, \theta)$上的均匀分布具有密度$\frac1\theta 1\{0 < x < \theta\}$。指示函数依赖于$\theta$和$x$共同作用，无法写成$h(x) \exp(\eta(\theta) T(x) - B(\theta))$的形式。以这种形式表示时，密度为正的集合即为$h > 0$成立的集合，且该集合不随$\theta$变化。因此，均匀模型不是指数族，尽管它具有一维的充分统计量$M_n$。
:::

::: check chk:pest-exponential-families
1. 将几何分布律$(1 - p)^{k-1} p$、$k = 1, 2, \dots$写成指数族的形式，并给出$T$、$\eta$和$A(\eta)$。
2. 利用$A(\eta) = \ln(1 + e^\eta)$求伯努利变量的方差，将它表示成$p$的函数。
3. 模型$\{\mathcal{N}(\theta, \theta^2) : \theta > 0\}$是指数族吗？请给出$T$。
:::
