---
title: 最大似然估计量
---

似然按参数值解释数据的好坏给它们排序。排在最前的值就是自然的估计值。R. A. Fisher于1922年提出这种方法[@fisher1922; @aldrich1997]，现在它是大多数统计领域默认的估计方法。

## 定义

::: definition def:mle-mle (最大似然估计量)
设$L_n$是参数空间为$\Theta$的模型的似然函数。一个**最大似然估计**是满足下式的值$\hat\theta \in \Theta$：
$$ L_n(\hat\theta) = \sup_{\theta \in \Theta} L_n(\theta) . $$
当对于每一个可能的样本都存在这样的值，并且由一个固定的规则 $\hat\theta = t(x)$ 选择时，估计量 $\hat\theta_n = t(X)$ 是 $\theta$ 的**最大似然估计量**，或简称 MLE。
:::

::: lean def:mle-mle
:::

定义要求的是全局最大值。但定义没说最大值存在，也没说它唯一。两者都可能不成立，@pit:mle-may-not-exist展示了这种情况。当$\Theta$是开集、$\ell_n$可微且最大值在内部点$\hat\theta$处取得时，$\ell_n$在$\hat\theta$处的梯度为零。由此得到似然方程$\nabla \ell_n(\theta) = 0$。方程的解是驻点。只有当它是全局最大值时，才是MLE，这需要另外验证。

::: example ex:mle-bernoulli
设$x_1, \dots, x_n$是伯努利观测，其中成功次数为$s = \sum x_i$，且$0 < s < n$。则$\ell_n(p) = s \ln p + (n - s)\ln(1 - p)$在$(0, 1)$上成立，且
$$ \ell_n'(p) = \frac{s}{p} - \frac{n - s}{1 - p} , \qquad \ell_n''(p) = -\frac{s}{p^2} - \frac{n - s}{(1-p)^2} < 0 . $$
导数在$\hat p = \frac sn$处为零。二阶导数处处为负，因此$\ell_n$严格凹，$\hat p$是其唯一的最大值点。当$s = 0$时，$L_n(p) = (1-p)^n$在$p = 0$处取得最大值；当$s = n$时，它在$p = 1$处取得最大值。所有情况下都满足$\hat p = \bar x$。对于种子而言，$\hat p = \frac{7}{20} = 0.35$。
:::

同样的步骤给出泊松模型和指数模型的MLE。对泊松计数，$\ell_n(\lambda) = \sum x_i \ln \lambda - n\lambda + c$，其中$c$与$\lambda$无关，且$\hat\lambda = \bar x$。对@ex:mle-exponential-likelihood的通话时间，$\ell_5(\lambda) = 5 \ln \lambda - 6.5 \lambda$的导数为$\frac{5}{\lambda} - 6.5$，所以每分钟有$\hat\lambda = \frac{5}{6.5} \approx 0.77$次通话。一般地，指数分布的速率的MLE为$\frac{1}{\bar t}$。

## 两个参数

::: example ex:mle-normal
萨拉从一家商店称了十袋大米，单位为千克：12.1，9.8，11.4，10.6，13.0，8.9，11.9，10.2，12.6 和 10.5。把它们看作来自$\mathcal N(\mu, \sigma^2)$（@def:normal-law）的样本，两个参数都未知。记$W = \sum_i (x_i - \bar x)^2$，利用恒等式$\sum_i (x_i - \mu)^2 = W + n(\bar x - \mu)^2$，
$$ \ell_n(\mu, \sigma) = -n \ln \sigma - \frac{W + n(\bar x - \mu)^2}{2\sigma^2} - \frac n2 \ln(2\pi) . $$
对每个固定的$\sigma$，项$n(\bar x - \mu)^2$在$\mu = \bar x$处最小，所以$\hat\mu = \bar x$。接下来，$-n\ln\sigma - \frac{W}{2\sigma^2}$的导数为$-\frac n\sigma + \frac{W}{\sigma^3}$，它在$\sigma^2 < \frac Wn$时为正，超过后为负。因此
$$ \hat\mu = \bar x , \qquad \hat\sigma^2 = \frac Wn = \frac1n \sum_{i=1}^n (x_i - \bar x)^2 . $$
对于萨拉的数据，$\bar x = 11.1$，$W = 15.54$，$\hat\sigma^2 = 1.554$和$\hat\sigma \approx 1.247$。
:::

@fig:mle-normal-surface以等高线图绘制对数似然函数。方差的最大似然估计是第3章中的有偏估计量$\hat\sigma_n^2$，而不是样本方差$S^2 = \frac{W}{n-1}$。最大似然估计无须是无偏的。在最大值处的海森矩阵是以坐标$(\mu, \sigma)$（@exr:mle-normal-hessian）中的元素$-\frac{n}{\hat\sigma^2}$和$-\frac{2n}{\hat\sigma^2}$构成的对角矩阵，因此二阶导数检验确认了严格的局部极大值（@thm:second-derivative-test-rn）。

::: figure fig:mle-normal-surface {fig=p2-mle-normal-surface width=1}
萨拉十个重量的正态对数似然$\ell(\mu, \sigma)$的等高线，分别位于最大值下方$0.5$、$2$和$4.5$处。最大值在$(\bar x, \hat\sigma) = (11.1, 1.247)$处。等高线在上方比下方宽，因为较大的$\sigma$比小的更能解释数据。
:::

## 边界上的最大值

::: example ex:mle-uniform
汤姆从$(0, \theta)$（@def:uniform-law）上的均匀分布中抽取五个数：2.1，4.7，0.8，3.9 和 3.2。密度在$(0, \theta)$上为$\frac1\theta$，所以
$$ L_5(\theta) = \prod_{i=1}^5 \frac{1}{\theta} \, 1\{x_i < \theta\} = \theta^{-5} \, 1\{\theta > \max_i x_i\} . $$
$\theta \le 4.7$的概率为0，因为此时数值4.7是不可能的，且$\theta > 4.7$时概率减小。其上确界是$\theta = 4.7$的极限。如果我们取闭区间$[0, \theta]$上的密度，则上确界可以达到，且为$\hat\theta = \max_i x_i = 4.7$。
:::

@fig:mle-uniform说明了微积分在这里为何失效。$L_5$的导数从不为0，最大值出现在$L_5$发生跳跃的点上。MLE$\max_i X_i$偏低，因为它永远不能超过$\theta$。第3章把它修正为$\frac{n+1}{n} \max_i X_i$（@prop:pest-uniform-max）。

::: figure fig:mle-uniform {fig=p2-mle-uniform width=1}
从$(0, \theta)$上的均匀分布抽取五次时，参数$\theta$的似然（已乘以$10^3$）。它在最大值4.7的左侧为0，在4.7处跳升，然后下降。最大值出现在跳升处，那里导数不为0。
:::

## 参数的函数

我们常常需要参数的函数，例如泊松模型中没有事件发生的概率$e^{-\lambda}$，或标准差$\sigma$而不是方差。MLE处理这类问题不需要额外代价。对于不是一对一的映射$g$，定义值$\gamma$的诱导似然为$L^*(\gamma) = \sup\{ L_n(\theta) : g(\theta) = \gamma \}$，并把$L^*$的最大化点称为$\gamma = g(\theta)$的MLE。

::: proposition prop:mle-invariance (不变性)
如果$\hat\theta$是$\theta$的MLE，那么对$\Theta$上的任意函数$g$，$g(\hat\theta)$是$g(\theta)$的MLE。
:::

::: proof
设$\hat\gamma = g(\hat\theta)$。对任意值$\gamma$，每个满足$g(\theta) = \gamma$的$\theta$都有$L_n(\theta) \le L_n(\hat\theta)$，所以$L^*(\gamma) \le L_n(\hat\theta)$。又因为$\hat\theta$是满足$g(\theta) = \hat\gamma$的一个$\theta$，所以$L^*(\hat\gamma) \ge L_n(\hat\theta)$。因此，对每个$\gamma$，都有$L^*(\hat\gamma) = L_n(\hat\theta) \ge L^*(\gamma)$。
:::

::: lean prop:mle-invariance
:::

所以，$\sigma$在@ex:mle-normal中的MLE是$\sqrt{\hat\sigma^2} \approx 1.247$，@ex:mle-exponential-likelihood中一分钟内无来电概率的MLE是$e^{-\hat\lambda} = e^{-0.77} \approx 0.46$。无偏估计量没有这样的规则，这一点第3章对$S$和$\sigma$已有说明（@pit:pest-bias-not-invariant）。

## 指数族

在指数族中，似然方程具有简单形式。

::: proposition prop:mle-expfam (指数族中的最大似然估计（MLE）)
设$f(x; \eta) = h(x) \exp(\eta \, T(x) - A(\eta))$为自然形式的一参数指数族（@def:pest-exponential-family），其自然参数空间是开区间$N$。对样本$x_1, \dots, x_n$，对数似然$\ell_n$在$N$上是凹函数。点$\hat\eta \in N$是MLE，当且仅当
$$ A'(\hat\eta) = \frac1n \sum_{i=1}^n T(x_i) , $$
也就是说，在$\hat\eta$条件下$T$的均值等于$T$的样本均值。
:::

::: proof
差一个常数时，$\ell_n(\eta) = \eta \sum_i T(x_i) - n A(\eta)$。由@prop:pest-expfam-moments，$A''(\eta) = \operatorname{Var}_\eta T \ge 0$，所以$\ell_n'' = -nA'' \le 0$，且$\ell_n$是凹函数。开区间上的可微凹函数在$\hat\eta$处取得最大值，当且仅当它在该处的导数为0，且$\ell_n'(\eta) = \sum_i T(x_i) - nA'(\eta)$。再由@prop:pest-expfam-moments得$A'(\eta) = E_\eta T$。
:::

::: lean prop:mle-expfam
:::

方程$E_{\hat\eta} T = \bar T$是统计量$T$的矩法方程。因此，在指数族中，最大似然估计与基于$T$的矩估计相同。对于泊松分布，$T(x) = x$，方程是$\lambda = \bar x$。该方程可能无解，下面这个例子就说明了这一点。

::: pitfall pit:mle-may-not-exist (最大值可能不存在)
用$\mathbb R$中的自然参数$\eta = \ln \frac{p}{1-p}$写出伯努利模型。如果$n$次试验全部失败，那么$L_n = (1 + e^\eta)^{-n}$随$\eta \to -\infty$增大，在$\mathbb R$中没有最大值。方程$A'(\eta) = 0$无解，因为$A'(\eta) = \frac{e^\eta}{1 + e^\eta} > 0$。样本小且事件罕见时，这种情况经常出现。更糟的情况是方差未知的两个正态分布的混合模型：把其中一个分量的中心放在$x_1$，并让它的标准差趋于0。似然函数趋于$\infty$，所以最大似然估计不存在。在相信程序报告的最大值之前，先确认最大值确实存在。
:::

::: check chk:mle-estimators
1. 求Kenji的计数2、0、3、1对应的$\lambda$的最大似然估计，以及无车一分钟的概率$e^{-\lambda}$的最大似然估计。
2. 对于均值为 0 的正态样本，求 $\sigma^2$的最大似然估计。
3. Tom的五个数被设定为在$(\theta, 2\theta)$上均匀分布。写出似然函数，并求最大似然估计。
:::
