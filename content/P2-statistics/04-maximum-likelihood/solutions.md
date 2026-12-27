---
title: 答案与解法
---

## 自我检测

::: answer chk:mle-likelihood
1. $L_4(\lambda) = \prod_i e^{-\lambda} \frac{\lambda^{x_i}}{x_i!} \propto \lambda^6 e^{-4\lambda}$，因为计数之和为6。
2. $L_2(3) = 0$，因为当$\theta = 3$时，值5是不可能的。$L_2(6) = \frac{1}{6^2} = \frac{1}{36}$。
3. $\frac{L(0.2)}{L(0.5)} = 0.4^7 \cdot 1.6^{13} \approx 0.74$，所以$p = 0.5$的可能性大约高1.36倍。
:::

::: answer chk:mle-estimators
1. $\hat\lambda = \bar x = 1.5$，且由@prop:mle-invariance可知，$e^{-\lambda}$的最大似然估计为$e^{-1.5} \approx 0.22$。
2. $\ell_n(v) = -\frac n2 \ln v - \frac{1}{2v} \sum x_i^2$在$\hat v = \frac1n \sum_i x_i^2$处取得最大值。
3. 当 $\theta < \min_i x_i = 0.8$ 和 $2\theta > \max_i x_i = 4.7$ 时为 $L_5(\theta) = \theta^{-5}$，否则为 0。没有 $\theta$ 同时满足，因此 $L_5 = 0$ 处处成立：数据与模型矛盾，且不存在最大似然估计。
:::

::: answer chk:mle-information
1. $\ln f = \ln\lambda - \lambda x$，所以 $S(\lambda; x) = \frac1\lambda - x$，和 $I(\lambda) = \operatorname{Var} X = \frac{1}{\lambda^2}$。
2. $E\big(\frac X\lambda - 1\big)^2 = \frac{\operatorname{Var} X}{\lambda^2} = \frac{1}{\lambda}$，如示例所示。
3. $I_{40}(0.1) = \frac{40}{0.1 \cdot 0.9} \approx 444$，由@prop:mle-information-additive得出。
:::

::: answer chk:mle-cramer-rao
1. 这个上界是$\frac{p(1-p)}{n}$，且$\bar X$达到了它。
2. $\frac{\sigma^2}{n} = \frac{4}{25} = 0.16$.
3. 不是。$\operatorname{Var} X_1 = \lambda$是上界$\frac\lambda5$的五倍。
:::

::: answer chk:mle-consistency
1. $D = \frac12 \ln 2 + \frac12 \ln\frac23 \approx 0.144$。按另一种顺序计算，得$\frac14 \ln\frac12 + \frac34 \ln\frac32 \approx 0.131$。
2. 若$f_{\theta_j} = f_{\theta_0}$，则对每一个样本都有$\ell_n(\theta_j) = \ell_n(\theta_0)$，似然无法区分这两个值。
3. 是的：$\ell_n(\mu) = -\frac12 \sum_i (x_i - \mu)^2 + c$有$\ell_n'' = -n < 0$。
:::

::: answer chk:mle-asymptotic
1. $\frac{1}{I(p)} = p(1-p)$。对$g(p) = \ln\frac{p}{1-p}$，有$g'(p) = \frac{1}{p(1-p)}$，因此渐近方差是$\frac{g'(p)^2}{I(p)} = \frac{1}{p(1-p)}$。
2. 利用$g(\lambda) = e^{-\lambda}$和$I = \frac1\lambda$，极限为$\mathcal N(0, \lambda e^{-2\lambda})$。
3. 支撑集$(0, \theta)$依赖于$\theta$，因此正则性条件不成立。最大似然估计的收敛速度是$\frac1n$，不是$\frac{1}{\sqrt n}$。
:::

::: answer chk:mle-computing
1. $S_n = \frac T\lambda - n$和$\ell_n'' = -\frac{T}{\lambda^2}$，因此牛顿得到$\lambda_1 = 2\lambda_0 - \frac{n\lambda_0^2}{T}$，这在$\lambda_0 = \bar x$成立时仅当$\bar x$。使用$I_n = \frac n\lambda$评分可从任意起点得到$\lambda_1 = \frac Tn = \bar x$。
2. 在两个峰值之间，$\ell$是凸函数，且$\ell'' > 0$。因此牛顿步$-\frac{S}{\ell''}$指向下坡方向，即朝向最小值。评分步$\frac{S}{I_n}$与$S$同号，因此指向上坡方向。
3. 每个$r_i$接近1，所以无论$w_k$为何值，$w_{k+1}$都接近1。
:::

::: answer chk:mle-standard-errors
1. $I_4(\hat\lambda) = \frac{4}{1.5}$和$J_4(\hat\lambda) = \frac{T}{\hat\lambda^2} = \frac{6}{2.25} = \frac{4}{1.5}$，因此两者都得到$\operatorname{se} = \sqrt{0.375} \approx 0.61$。
2. $I^{-1} = \begin{pmatrix} 1 & -1 \\ -1 & 2 \end{pmatrix}$，因此渐近方差为1。若$\theta_2$已知，则渐近方差为$\frac{1}{2}$。
3. 当$\sigma$大时，项$-10\ln\sigma$减小得慢；当$\sigma$小时，项$-\frac{W}{2\sigma^2}$减小得快。曲线在左侧更陡。
:::

## 练习题

::: solution exr:mle-three-models
1. $\hat p = \frac{7}{20} = 0.35$，其中$\ell'' < 0$如@ex:mle-bernoulli所示。
2. $\ell_8(\lambda) = 16 \ln\lambda - 8\lambda + c$，所以$\hat\lambda = 2$，且$\ell_8'' = -\frac{16}{\lambda^2} < 0$。
3. 总和是15，所以$\ell_4(\lambda) = 4\ln\lambda - 15\lambda$，每年的估计为$\hat\lambda = \frac{4}{15} \approx 0.267$，且$\ell_4'' = -\frac{4}{\lambda^2} < 0$。
:::

::: solution exr:mle-uniform-max
1. $M \le t$当且仅当每一个$X_i \le t$，因此$P(M \le t) = (\frac t\theta)^n$。密度是$\frac{n t^{n-1}}{\theta^n}$，且$E M = \int_0^\theta \frac{n t^n}{\theta^n} \, dt = \frac{n}{n+1}\theta$。
2. 由不变性可知，$\frac\theta2$的最大似然估计为$\frac{4.7}{2} = 2.35$。样本均值是$2.94$，它是$\frac\theta2$的矩估计。
3. 它有偏，因为$E M < \theta$。它是一致的：$P(M \le \theta - \varepsilon) = (1 - \frac\varepsilon\theta)^n \to 0$。
:::

::: solution exr:mle-bernoulli-information
1. 见 @ex:mle-information-examples。
2. $p(1-p)$在$p = \frac12$处最大，因此该处信息最小，值为4。
3. 标准误是$\sqrt{\frac{p(1-p)}{n}} \le \frac{1}{2\sqrt n}$；当$n \ge 625$时，它不超过$0.02$。
:::

::: solution exr:mle-normal-hessian
1. $\ell_n = -\frac n2 \ln v - \frac{1}{2v}\sum_i (x_i - \mu)^2 + c$。方程$\frac1v \sum_i (x_i - \mu) = 0$和$-\frac{n}{2v} + \frac{1}{2v^2} \sum_i (x_i - \mu)^2 = 0$给出$\hat\mu = \bar x$和$\hat v = \frac Wn$。
2. 二阶导数是$-\frac nv$、$-\frac{1}{v^2}\sum_i(x_i - \mu)$和$\frac{n}{2v^2} - \frac{1}{v^3}\sum_i (x_i - \mu)^2$。在最大似然估计处，它们分别是$-\frac{n}{\hat v}$、$0$和$-\frac{n}{2\hat v^2}$。对角矩阵若其对角线元素均为负数，则为负定矩阵。
3. 在$(\mu, \sigma)$中，最大似然估计点处的Hessian矩阵是对角阵，对角线元素为$-\frac{n}{\hat\sigma^2}$和$-\frac{2n}{\hat\sigma^2}$。两者均为负值，如@ex:mle-normal所示。
:::

::: solution exr:mle-function
1. $\hat\lambda = \frac{4}{15}$，因此中位数的极大似然估计值为 $3.75 \ln 2 \approx 2.60$ 年。
2. $P(X > 5) = e^{-5\lambda}$，代入最大似然估计，得$e^{-5 \cdot 4/15} = e^{-4/3} \approx 0.264$。
3. 利用$g(\lambda) = e^{-5\lambda}$、$g'(\lambda) = -5e^{-5\lambda}$和$I(\lambda) = \frac{1}{\lambda^2}$，$\sqrt n(g(\hat\lambda) - g(\lambda))$的渐近方差为$25\lambda^2 e^{-10\lambda}$。$n = 4$的代入标准误约为$0.18$。
:::

::: solution exr:mle-normal-information
1. $\ln f$关于$\mu$的二阶导数是$-\frac{1}{\sigma^2}$，所以$I = \frac{1}{\sigma^2}$，而$\operatorname{Var}\bar X = \frac{\sigma^2}{n}$就是该下界。
2. $\ln f = -\frac12 \ln v - \frac{x^2}{2v} + c$的二阶导数为$\frac{1}{2v^2} - \frac{x^2}{v^3}$，均值为$-\frac{1}{2v^2}$。所以$I(v) = \frac{1}{2v^2}$。最大似然估计是$\hat v = \frac1n \sum_i X_i^2$，无偏，方差为$\frac{2v^2}{n}$，达到下界，因此是有效估计。
3. 由于$v = \sigma^2$和$\frac{dv}{d\sigma} = 2\sigma$，所以$I(\sigma) = \frac{4\sigma^2}{2\sigma^4} = \frac{2}{\sigma^2}$。
:::

::: solution exr:mle-poisson-cr
1. $\lambda$的渐近方差是$\frac\lambda n$，$e^{-\lambda}$的渐近方差是$\frac{\lambda e^{-2\lambda}}{n}$。
2. $E(1 - \frac1n)^T = e^{n\lambda(-1/n)} = e^{-\lambda}$.
3. $E(1 - \frac1n)^{2T} = e^{n\lambda((1 - 1/n)^2 - 1)} = e^{-2\lambda + \lambda/n}$，所以方差是$e^{-2\lambda}(e^{\lambda/n} - 1)$。因为当$u > 0$时$e^u - 1 > u$，所以它高于$e^{-2\lambda}\frac\lambda n$。
:::

::: solution exr:mle-kl-normal
1. $\ln\frac{f_1}{f_2} = \ln\frac{\sigma_2}{\sigma_1} - \frac{(x - \mu_1)^2}{2\sigma_1^2} + \frac{(x - \mu_2)^2}{2\sigma_2^2}$。在$f_1$下，$E(X - \mu_1)^2 = \sigma_1^2$且$E(X - \mu_2)^2 = \sigma_1^2 + (\mu_1 - \mu_2)^2$。取期望。
2. $\frac{(\mu_1 - \mu_2)^2}{2\sigma^2}$.
3. $D(\mathcal N(0, 1) \,\|\, \mathcal N(0, 4)) = \ln 2 + \frac18 - \frac12 \approx 0.318$，按另一种顺序则得$-\ln 2 + 2 - \frac12 \approx 0.807$。
:::

::: solution exr:mle-hardy-weinberg
1. $\ell = (2n_1 + n_2)\ln\theta + (n_2 + 2n_3)\ln(1 - \theta) + c$是$2n$次试验中$2n_1 + n_2$次成功的对数似然。所以$\hat\theta = \frac{2n_1 + n_2}{2n}$。
2. 一个人给出的得分为$\frac{Y}{\theta} - \frac{2 - Y}{1 - \theta}$，其中$Y$是A基因的个数，服从$\operatorname{Bin}(2, \theta)$。它的方差为$\frac{2}{\theta(1 - \theta)}$。
3. $\hat\theta = \frac{596 + 489}{2000} = 0.5425$ 和 $\operatorname{se} = \sqrt{\frac{0.5425 \cdot 0.4575}{2000}} \approx 0.011$。
:::

::: solution exr:mle-gamma-compute
1. 在`GammaProfile`上用牛顿法和用信息$\psi'(a) - \frac1a$进行评分迭代，步长相同，因为轮廓的曲率对数据的依赖只通过$a$。从矩估计的初值开始，几步就能达到容差$10^{-10}$。
2. 取$\psi'(2.5) \approx 0.490$，公式给出$n = 100$时的方差$0.111$，标准差为$0.33$。模拟方差应接近它，并略大一些，因为$\hat a$有$\frac1n$阶的偏差。
3. 该公式给出矩估计量的值$\frac{2 \cdot 2.5 \cdot 3.5}{100} = 0.175$。比值$\frac{0.111}{0.175} \approx 0.63$是矩估计量的渐近效率：要达到相同精度，它需要的观测数约是最大似然估计的$1.6$倍。
:::

::: solution exr:mle-biased-bound
1. 在@thm:mle-cramer-rao的证明中，将$g'(\theta)$替换为$\frac{d}{d\theta} E_\theta T = g'(\theta) + b'(\theta)$，将$T - g(\theta)$替换为$T - E_\theta T$。
2. $T$存在偏差$-\frac{\lambda}{n+1}$，因此$g' + b' = \frac{n}{n+1}$，且界限为$\frac{n\lambda}{(n+1)^2}$。$T$的方差为$\frac{n^2}{(n+1)^2} \cdot \frac\lambda n$，相同。两者均低于$\frac\lambda n$。
3. 均方误差是$\frac{n\lambda + \lambda^2}{(n+1)^2}$，当$n^2 + n\lambda < (n+1)^2$时它低于$\frac\lambda n$，即当$\lambda < 2 + \frac1n$时。下界$\frac\lambda n$只适用于无偏估计量。
:::

::: hint exr:mle-gibbs-discrete
1. 将$\ln u \le u - 1$应用于$u = \frac{g(x)}{f(x)}$，乘以$f(x)$，再对$x$求和，其中$f(x) > 0$。2. 固定$p$，令$h(q) = D - 2(p - q)^2$。则$h(p) = 0$，且$h'(q) = (q - p)\big(\frac{1}{q(1-q)} - 4\big)$，其符号与$q - p$相同，因为$q(1 - q) \le \frac14$。
:::

::: solution exr:mle-exponential-asymptotic
1. $\sqrt n(\bar X_n - \frac1\lambda) \to \mathcal N(0, \frac{1}{\lambda^2})$，且$g(u) = \frac1u$的导数的平方为$g'(\frac1\lambda)^2 = \lambda^4$，所以极限是$\mathcal N(0, \lambda^2)$。该定理给出的$\frac{1}{I(\lambda)} = \lambda^2$与此相同。
2. 对于$G \sim \operatorname{Gamma}(n, \lambda)$，由伽马积分可得$E G^{-1} = \frac{\lambda}{n-1}$和$E G^{-2} = \frac{\lambda^2}{(n-1)(n-2)}$。乘以$n$和$n^2$，再减去均值的平方。
3. $E\frac{n-1}{G} = \lambda$，$\operatorname{Var}\frac{n-1}{G} = \frac{\lambda^2}{n-2}$，高于下界$\frac{\lambda^2}{n}$。所以它不是有效估计；但它的方差的$n$倍趋于$\lambda^2$，因此它是渐近有效的。
:::

::: solution exr:mle-cauchy-two
1. 得分是$\frac{2(-a - \theta)}{1 + (a + \theta)^2} + \frac{2(a - \theta)}{1 + (a - \theta)^2}$。令它为0并展开，得到$2\theta(a^2 - 1 - \theta^2) = 0$。
2. 似然关于0对称，因此$\pm\sqrt{a^2 - 1}$处的似然值相同。在$\theta = 0$处，$\ell$的二阶导数为$\frac{4(a^2 - 1)}{(1 + a^2)^2} > 0$，所以这是局部最小值。当$|\theta| \to \infty$时，似然趋于0，因此另外两个根是全局最大值。
3. 当$a \le 1$时，唯一的根是0，且它是唯一的最大似然估计。
:::

::: solution exr:mle-laplace-median
1. $\ell_n(\theta) = -\sum_i |x_i - \theta| + c$。$\sum_i |x_i - \theta|$的斜率等于$\theta$以下$x_i$的个数减去其以上的个数，所以该和在取中位数时最小。当$n$为奇数时，中位数是一个点。
2. $E\operatorname{sign}(X - \theta) = P(X > \theta) - P(X < \theta) = 0$，且$\operatorname{sign}^2 = 1$以概率1成立，所以$I = 1$。
3. $f(\theta) = \frac12$给出$\frac{1}{4f(\theta)^2} = 1 = \frac{1}{I}$。该定理失效是因为$\ln f$在$x = \theta$处不可导。
:::

::: solution exr:mle-fisher-likelihood
1. $\int_0^1 p^7(1-p)^{13} \, dp = \frac{7! \, 13!}{21!}$，以及$\binom{20}{7}\frac{7! \, 13!}{21!} = \frac{20!}{21!} = \frac{1}{21}$。
2. 后验密度是似然函数的常数倍，因此其模式是 $\hat p = 0.35$。
3. 由不变性，$\phi$的最大似然估计是$\ln\frac{0.35}{0.65} \approx -0.619$。取$p = \frac{e^\phi}{1 + e^\phi}$和$\frac{dp}{d\phi} = p(1-p)$，则$\phi$的密度与$p^8(1-p)^{14}$成正比。其众数在$p = \frac{8}{22}$处，即$\phi = \ln\frac{8}{14} \approx -0.560$。时密度随参数变化；似然函数不随参数变化。
:::

::: solution exr:mle-rao-cramer
1. $\operatorname{Cov}(T, S_{n,j}) = \frac{\partial}{\partial\theta_j} E_\theta T = u_j$，与单参数情形证明中的做法相同。取线性组合。
2. 柯西-施瓦茨不等式给出 $(c \cdot u)^2 \le \operatorname{Var} T \operatorname{Var}(c \cdot S_n) = \operatorname{Var} T \; c^\top I_n c$。选择 $c = I_n^{-1} u$：则 $c \cdot u = c^\top I_n c = u^\top I_n^{-1} u$。
3. $I_n = n \operatorname{diag}(\frac{1}{\sigma^2}, \frac{1}{2\sigma^4})$，因此$\mu$的界为$\frac{\sigma^2}{n}$，$\sigma^2$的界为$\frac{2\sigma^4}{n}$。$\bar X$达到其界。$S^2$的方差为$\frac{2\sigma^4}{n-1}$，虽然它是最小方差无偏估计量，却没有达到其界。
:::
