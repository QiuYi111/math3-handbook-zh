---
title: UMP检验
---

奈曼-皮尔逊引理比较的是两个单一分布。实际的备择假设往往是复合的：第二种药物能增加一些睡眠，但增加多少不知道。在@ex:hyt-np-normal中，针对$\mu = \mu_1$的最佳检验不依赖于$\mu_1$，所以同一个检验对所有$\mu_1 > 0$同时都是最优的。本节给这一性质命名，并找出它成立的条件。

::: definition def:hyt-ump (UMP检验)
设$\phi$是$H_0 : \theta \in \Theta_0$的显著性水平为$\alpha$的检验。如果对每个$\theta \in \Theta_1$和每个显著性水平为$\alpha$的检验$\psi$，都有$E_\theta \phi(X) \ge E_\theta \psi(X)$，那么检验$\phi$是显著性水平为$\alpha$的**一致最优势检验**。
:::

::: lean def:hyt-ump
:::

我们简称为UMP检验。UMP检验在备择假设的每一点上，功效都不低于显著性水平为$\alpha$的任何检验。这样的检验不一定存在；一旦存在，该用哪个检验就确定了。

## 单调似然比

::: definition def:hyt-mlr (单调似然比)
设$\Theta \subseteq \mathbb R$。称分布族$\{f_\theta : \theta \in \Theta\}$关于统计量$T$具有**单调似然比**，如果对一切$\theta < \theta'$，都存在一个取值为$[0, \infty]$中的值的非减函数$g$，使得
$$ \frac{f_{\theta'}(x)}{f_\theta(x)} = g\bigl(T(x)\bigr) $$
对每个$x$，只要$f_\theta(x)$和$f_{\theta'}(x)$不同时为0。
:::

::: lean def:hyt-mlr
:::

该比值表示$\theta'$对数据的解释比$\theta$好多少。在具有单调似然比的分布族中，较大的$T$总是支持较大的参数。

第3章中的每个单参数指数族都具有这一性质。设$f_\theta(x) = h(x) \exp\bigl(\eta(\theta) T(x) - A(\theta)\bigr)$，其中$\eta$是递增的（@def:pest-exponential-family）。则
$$ \frac{f_{\theta'}(x)}{f_\theta(x)} = \exp\Bigl(\bigl(\eta(\theta') - \eta(\theta)\bigr) T(x) - A(\theta') + A(\theta)\Bigr) , $$
它随$T(x)$递增，因为$\eta(\theta') > \eta(\theta)$。对于$n$个独立观测，统计量是$\sum_i T(x_i)$，即该分布族的充分统计量。所以二项分布$p$、泊松分布$\lambda$和正态分布的均值，都以数据之和为统计量具有单调似然比（@fig:hyt-mlr）。对于指数分布的速率参数，$\eta(\lambda) = -\lambda$是递减的，统计量是$-\sum_i x_i$。

::: figure fig:hyt-mlr {fig=p2-hyt-mlr width=1}
二项分布（$n = 10$）的似然比$\frac{f_\theta(x)}{f_{1/2}(x)}$的对数，分别取$\theta = 0.6$、0.7和0.8时的情形。每个比值都随$x$递增；较大的$\theta$对应的直线更陡，当$\theta = 0.8$时，它在$x = 10$处达到110。
:::

一个分布族不必是指数族。对于来自$(0, \theta)$上均匀分布的样本，当$x_i$为正时，$f_\theta(x) = \theta^{-n} \mathbf 1\{\max_i x_i \le \theta\}$。对$\theta < \theta'$，当$\max_i x_i \le \theta$时比值为$(\frac{\theta}{\theta'})^n$，当$\theta < \max_i x_i \le \theta'$时比值为$\infty$。它关于$T = \max_i x_i$非减。

::: theorem thm:hyt-karlin-rubin (卡林-鲁宾)
设该分布族关于$T$具有单调似然比，在显著性水平$\alpha \in (0, 1)$下检验$H_0 : \theta \le \theta_0$对$H_1 : \theta > \theta_0$。令
$$ \phi^*(x) = \begin{cases} 1 & \text{if } T(x) > c , \\ \gamma & \text{if } T(x) = c , \\ 0 & \text{if } T(x) < c , \end{cases} $$
其中$c$和$\gamma$的选取使得$E_{\theta_0} \phi^*(X) = \alpha$成立。假设$g$作为@def:hyt-mlr的函数在$c$处取有限值。则$\phi^*$的功效函数非减，且$\phi^*$是显著性水平为$\alpha$的UMP检验。
:::

::: proof
$c$和$\gamma$的存在由@thm:hyt-neyman-pearson第1部分的论证得出，只需把它用于$\theta_0$下$T$的分布。

固定$\theta' < \theta''$，设$g$是满足$\frac{f_{\theta''}}{f_{\theta'}} = g(T)$的非减函数。把$g$延拓为整个$\mathbb R$上的非减函数，并令$k = g(c)$。若$g(T(x)) > k$，则$T(x) > c$，因为$T(x) \le c$会推出$g(T(x)) \le g(c)$；所以$\phi^*(x) = 1$。同样，$g(T(x)) < k$推出$T(x) < c$和$\phi^*(x) = 0$。因此，$\phi^*$对$\theta'$、$\theta''$这一对参数具有@thm:hyt-neyman-pearson第2部分的形式，显著性水平为$\alpha' = E_{\theta'} \phi^*$。

首先看功效函数。常数检验$\phi \equiv \alpha'$在$\theta'$下的显著性水平为$\alpha'$，在$\theta''$下的功效为$\alpha'$。引理的第2部分给出$E_{\theta''} \phi^* \ge \alpha' = E_{\theta'} \phi^*$。所以功效函数$\beta$非减，并且$\phi^*$对$H_0$的显著性水平为$\sup_{\theta \le \theta_0} \beta(\theta) = \beta(\theta_0) = \alpha$。

接下来是UMP性质。设$\psi$是$H_0$的显著性水平为$\alpha$的检验，并设$\theta_1 > \theta_0$。则$E_{\theta_0} \psi \le \alpha$，而关于$\theta_0$、$\theta_1$这一对参数的引理第2部分给出$E_{\theta_1} \phi^* \ge E_{\theta_1} \psi$。
:::

::: lean thm:hyt-karlin-rubin
:::

塞缪尔·卡林（Samuel Karlin）和赫尔曼·鲁宾（Herman Rubin）在1956年研究了具有单调似然比的分布族，该定理以他们的名字命名[@karlin1956]。假设$g$在$c$处取有限值，只排除了少数边缘情形，例如均匀分布族，这种情况由@exr:hyt-uniform-ump直接处理。

在指数族中，该定理给出单边假设的UMP检验：当充分统计量较大时拒绝。对于方差已知为$\sigma$的正态均值，它就是@prop:hyt-power-normal中的z检验，现在知道它是最优的。

::: example ex:hyt-kenji-ump (健二的汽车)
健二在十个一分钟时段里共数到12辆汽车（@ex:cint-poisson-likelihood）。市里称车流量每分钟至多0.8辆；健二认为实际更高。在泊松模型中，总数$T$服从$\text{Poisson}(10\lambda)$分布，该分布族关于$T$具有单调似然比。所以$H_0 : \lambda \le 0.8$的UMP检验在$T$较大时拒绝，p值为
$$ P_{0.8}(T \ge 12) = \sum_{t \ge 12} e^{-8} \frac{8^t}{t!} = 0.112 . $$
数据在5%水平下不拒绝市里的说法。显著性水平为0.05的非随机化检验在$T \ge 14$时拒绝，其显著性水平为$P_{0.8}(T \ge 14) = 0.034$，因为$P_{0.8}(T \ge 13) = 0.064$过大。它在$\lambda = 1.2$处的功效只有$P_{1.2}(T \ge 14) = 0.318$：计数十分钟不足以解决这个问题。
:::

## 双侧备择

对于$H_0 : \mu = 0$对$H_1 : \mu \ne 0$的检验，没有单一的最优检验。

::: proposition prop:hyt-no-two-sided-ump (对双侧备择假设不存在UMP检验)
设$X_1, \ldots, X_n$相互独立，都服从$\mathcal N(\mu, 1)$，且设$0 < \alpha < 1$。对于$H_0 : \mu = 0$对$H_1 : \mu \ne 0$的检验，不存在显著性水平为$\alpha$的UMP检验。
:::

::: proof
设$\phi^+$在$\sqrt n \bar X_n > z_\alpha$时拒绝。由@ex:hyt-np-normal，它是$\mu = 0$对$\mu = 1$的最佳检验，显著性水平为$\alpha$。假设$\phi$是UMP检验，则$E_1 \phi \ge E_1 \phi^+$，并且$\phi$也是最佳检验。

我们证明$\phi = \phi^+$几乎处处成立。设$f_0$，令$f_1$分别为$\mu = 0$和$\mu = 1$下的密度，并设$k$如引理中所述。函数$D = (\phi^+ - \phi)(f_1 - k f_0)$非负，其积分为
$$ E_1 \phi^+ - E_1 \phi - k\,(\alpha - E_0 \phi) \le 0 , $$
因为$E_1 \phi \ge E_1 \phi^+$和$E_0 \phi \le \alpha$。所以$D = 0$几乎处处成立。集合$\{f_1 = k f_0\}$是超平面$\{\bar x = c\}$，测度为0，所以$\phi = \phi^+$几乎处处成立。

现在在$\mu = -1$处比较。在那里，$\phi^+$的功效为$\Phi(-\sqrt n - z_\alpha) < \alpha$。在$\sqrt n \bar X_n < -z_\alpha$时拒绝的检验$\phi^-$显著性水平为$\alpha$，在$\mu = -1$处的功效为$\Phi(\sqrt n - z_\alpha) > \alpha$。所以$\phi = \phi^+$在$\mu = -1$处不是最佳的，因而$\phi$不是UMP检验。
:::

::: lean prop:hyt-no-two-sided-ump
:::

通常的双侧z检验在$\sqrt n |\bar X_n| > z_{\alpha/2}$时拒绝。@fig:hyt-two-sided把它与两个单侧检验作比较。在$\delta = \sqrt n \mu = 2.5$处，上侧检验的功效为$\Phi(2.5 - 1.645) = 0.804$，双侧检验为$\Phi(2.5 - 1.960) + \Phi(-2.5 - 1.960) = 0.705$。双侧检验在每个备择点上都为其对另一侧的保护付出代价。

::: figure fig:hyt-two-sided {fig=p2-hyt-two-sided width=1}
三个显著性水平为0.05的z检验对$\mu = 0$对$\delta = \sqrt n \mu$的功效：上侧检验、下侧检验和双侧检验。在每一侧，一个单侧检验都胜过双侧检验，另一个的功效低于0.05。双侧检验从不最优，但也从不差。
:::

双侧检验是无偏的：在每个备择假设处，它的功效至少为$\alpha$。P7证明了它是所有无偏检验中最优的。

::: check chk:hyt-ump
1. 证明参数为$\lambda$的指数分布族关于$T = -\sum_i x_i$具有单调似然比。$H_0 : \lambda \le 1$对$H_1 : \lambda > 1$的一致最优（UMP）检验是什么？
2. 位置参数为$\theta$的柯西分布族（$f_\theta(x) = \frac{1}{\pi(1 + (x - \theta)^2)}$）关于$x$是否具有单调似然比？计算$\theta = 0$和$\theta' = 1$在$x = 1$处的比值，以及$x \to \infty$时该比值的极限。
3. 在@ex:hyt-kenji-ump中，如果肯吉数到15辆车，p值是多少？
:::
