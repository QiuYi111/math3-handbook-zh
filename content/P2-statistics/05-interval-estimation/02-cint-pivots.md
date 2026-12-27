---
title: 主元
---

@ex:cint-uniform-max中的区间来自一个量$\frac{M}{\theta}$，它的分布不依赖于$\theta$。这是求精确区间的通用方法。

::: definition def:cint-pivot (枢轴量)
一个**枢轴量**是数据与参数的函数$Q(X, \theta)$，其在$P_\theta$下的分布规律对每一个$\theta \in \Theta$都相同且已知。
:::

::: lean def:cint-pivot
:::

枢轴量不是统计量，因为它含有$\theta$。对于$\sigma$已知的正态样本，$\frac{\sqrt n(\bar X_n - \mu)}{\sigma}$是枢轴量，服从$\mathcal N(0, 1)$。当$\sigma$未知时，用$S_n$代替它：由@cor:sdist-t-normal-sample可知，$\frac{\sqrt n(\bar X_n - \mu)}{S_n}$对每一个$\mu$和$\sigma$都服从$t(n - 1)$。

::: theorem thm:cint-pivot-interval (由枢轴量得到区间)
设$Q(X, \theta)$为枢轴量，其分布函数$G$连续。设$\alpha_1, \alpha_2 \ge 0$满足$\alpha_1 + \alpha_2 = \alpha$，并设$a$和$b$满足$G(a) = \alpha_1$和$G(b) = 1 - \alpha_2$。则集合
$$ C(X) = \{\theta \in \Theta : a \le Q(X, \theta) \le b\} $$
是一个精确水平为$1 - \alpha$的置信集。如果$\theta \mapsto Q(x, \theta)$对每个$x$都是连续且严格单调的，则$C(X)$是一个区间。
:::

::: proof
对每一个$\theta$，事件$\{\theta \in C(X)\}$与事件$\{a \le Q(X, \theta) \le b\}$相同。在$P_\theta$下，变量$Q(X, \theta)$的分布函数为$G$，它是连续的，因此$P(Q = a) = 0$和
$$ P_\theta(\theta \in C(X)) = G(b) - G(a) = 1 - \alpha_2 - \alpha_1 = 1 - \alpha . $$
若$Q(x, \cdot)$连续且严格递增，则满足$a \le Q(x, \theta) \le b$的$\theta$组成的集合，是方程$Q(x, \theta) = a$与$Q(x, \theta) = b$的解之间的区间，再截取到$\Theta$的范围之内。当$Q$递减时，做法相同，只需交换两端。
:::

::: lean thm:cint-pivot-interval
:::

通常取$\alpha_1 = \alpha_2 = \frac\alpha2$，即等尾。图@fig:cint-pivot展示了从枢轴量的分布到$t$枢轴量区间的步骤。

::: theorem thm:cint-t-interval ($t$区间)
设$X_1, \ldots, X_n$是来自$\mathcal N(\mu, \sigma^2)$的样本，且$n \ge 2$，两个参数都未知。则
$$ \bar X_n \pm t_{n-1, \alpha/2} \frac{S_n}{\sqrt n} $$
是$\mu$的置信区间，其精确水平为$1 - \alpha$。
:::

::: proof
枢轴量$T = \frac{\sqrt n(\bar X_n - \mu)}{S_n}$对每一个$(\mu, \sigma)$（@cor:sdist-t-normal-sample）都服从$t(n - 1)$，其分布函数连续。取$a = -t_{n-1,\alpha/2}$和$b = t_{n-1,\alpha/2}$；分布是对称的，因此两侧尾部的概率都是$\frac\alpha2$。映射$\mu \mapsto T$严格递减，且事件$-t_{n-1,\alpha/2} \le T \le t_{n-1,\alpha/2}$与事件$\bar X_n - t_{n-1,\alpha/2} \frac{S_n}{\sqrt n} \le \mu \le \bar X_n + t_{n-1,\alpha/2} \frac{S_n}{\sqrt n}$相同。由@thm:cint-pivot-interval可得该置信水平。
:::

::: lean thm:cint-t-interval
:::

这是**t区间**。点$t_{n-1, \alpha/2}$大于$z_{\alpha/2}$，额外的宽度用于补偿$\sigma$的估计。对于$\alpha = 0.05$、$t_{9, 0.025} = 2.262$、$t_{29, 0.025} = 2.045$，极限是$z_{0.025} = 1.960$。

::: example ex:cint-drug-one (第一种药物)
第一列睡眠数据（@ex:desc-sleep-pairs）包含$n = 10$、$\bar x = 0.75$和$s^2 = 3.201$，因此$s = 1.789$及标准误为$\frac{s}{\sqrt{10}} = 0.566$。利用$t_{9,0.025} = 2.262$，可得平均额外睡眠的95%置信区间是
$$ 0.75 \pm 2.262 \cdot 0.566 = 0.75 \pm 1.280 = [-0.53, 2.03] . $$
它包含 0：数据没有显示第一种药物能增加睡眠。
:::

::: figure fig:cint-pivot {fig=p2-cint-pivot width=1}
从枢轴量到区间的步骤。上图：$t(9)$的密度，其中央面积为0.95，介于$-2.262$与$2.262$之间。下图：使枢轴量$\frac{0.75 - \mu}{0.566}$落在该范围内的$\mu$的取值，即@ex:cint-drug-one的区间$[-0.53, 2.03]$。
:::

## 方差与速率

::: proposition prop:cint-variance-interval (正态方差的置信区间)
设样本来自$\mathcal N(\mu, \sigma^2)$，且$n \ge 2$，则
$$ \Bigl[ \frac{(n-1) S_n^2}{\chi^2_{n-1, \alpha/2}}, \; \frac{(n-1) S_n^2}{\chi^2_{n-1, 1 - \alpha/2}} \Bigr] $$
是$\sigma^2$的置信区间，其精确水平为$1 - \alpha$。对其端点取平方根，就得到$\sigma$的置信区间。
:::

::: proof
由@thm:sdist-normal-sample可知，$Q = \frac{(n-1) S_n^2}{\sigma^2}$对每一个$(\mu, \sigma)$都服从$\chi^2(n - 1)$，因此它是枢轴量，且分布函数连续。它关于$\sigma^2$递减，由$\chi^2_{n-1,1-\alpha/2} \le Q \le \chi^2_{n-1,\alpha/2}$可得该区间。映射$\sigma^2 \mapsto \sigma$递增，因此事件$\sigma^2$与事件$\sigma$相同。
:::

::: lean prop:cint-variance-interval
:::

::: example ex:cint-sleep-variance (睡眠时间增加的范围)
十个睡眠差值满足$s^2 = 1.513$。由$\chi^2_{9, 0.025} = 19.023$和$\chi^2_{9, 0.975} = 2.700$，$\sigma^2$的置信区间是
$$ \Bigl[ \frac{9 \cdot 1.513}{19.023}, \frac{9 \cdot 1.513}{2.700} \Bigr] = [0.716, 5.042] , $$
而$\sigma$的置信区间是$[0.846, 2.245]$小时。它关于$s = 1.230$不对称，因为卡方分布是偏斜的（@fig:cint-chi-squared）。只有十个数据时，数据只能把$\sigma$确定在约2.7倍的范围内。
:::

::: figure fig:cint-chi-squared {fig=p2-cint-chi-squared width=1}
左图：$\chi^2(9)$的密度，两侧尾部各截去概率0.025的区间，截点为 2.700 和 19.023。这些截点关于均值 9 不对称。右图：由睡眠差值得到的、关于$\sigma^2$的置信区间$[0.716, 5.042]$，估计值$s^2 = 1.513$靠近它的左端。
:::

同样的方法也适用于非正态模型。若$X_1, \ldots, X_n$服从速率为$\lambda$的指数分布，则$\lambda X_i$服从速率为1的指数分布，且$2\lambda X_i$服从$\chi^2(2)$的分布，因为$\chi^2(2)$是均值为2的指数分布。由@prop:sdist-chi-squared-additive可知，枢轴量$2 \lambda \sum_i X_i$服从$\chi^2(2n)$。

::: example ex:cint-exponential-rate (兰兰的等待时间)
兰兰第4章中的五个等待时间合计为$\sum x_i = 6.5$分钟（@ex:mle-exponential-likelihood），最大似然估计为$\hat\lambda = \frac{5}{6.5} = 0.769$。由$\chi^2_{10, 0.975} = 3.247$和$\chi^2_{10, 0.025} = 20.483$，事件$3.247 \le 2\lambda \cdot 6.5 \le 20.483$给出95%置信区间
$$ \Bigl[ \frac{3.247}{13}, \frac{20.483}{13} \Bigr] = [0.250, 1.576] $$
这是每分钟速率的置信区间。五个数据使速率的不确定性超过六倍。
:::

## 单侧界限

有时只关心一侧：药物至少要增加一些睡眠，零件至少要能使用一段时间。把全部$\alpha$放在同一侧尾部。用$t$枢轴量，$\bar X_n - t_{n-1,\alpha} \frac{S_n}{\sqrt n}$是$\mu$的置信水平为$1 - \alpha$的置信下限，因为$P(T \le t_{n-1,\alpha}) = 1 - \alpha$。对于睡眠差值，由$t_{9, 0.05} = 1.833$得95%置信下限$1.58 - 1.833 \cdot 0.389 = 0.87$小时。它高于双侧区间的左端点0.70，因为它把全部5%都放在一侧。

::: pitfall pit:cint-normality (精确水平需要模型)
$t$区间和$\sigma^2$的置信区间只在正态数据下才有精确的置信水平。对于$n = 10$的指数数据，20万次模拟得到95%$t$区间的覆盖率为0.900，而$\sigma^2$置信区间的覆盖率为0.764。当$n = 100$时，由中心极限定理和Slutsky定理可知，$t$区间的覆盖率回升到0.942。而$\sigma^2$置信区间的覆盖率更差，为0.691，因为$S_n^2$的方差依赖于四阶矩，而卡方分布假设数据服从正态分布。使用方差区间之前，请先检查数据的分布形态。
:::

::: check chk:cint-pivots
1. 一个样本量为16的正态样本，$\bar x = 20.3$，$s = 2.4$。求$\mu$的95%$t$置信区间。
2. 证明在正态模型中，$\frac{\bar X_n - \mu}{S_n}$是枢轴量，而$\bar X_n - \mu$不是。
3. 利用睡眠差值，并结合$\chi^2_{9, 0.90} = 4.168$，求$\sigma^2$的90%置信上限。
:::
