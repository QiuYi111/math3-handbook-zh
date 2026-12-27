---
title: 一致性
---

为什么似然的最大值应接近真实参数？对数似然是$n$个独立项之和。除以$n$后，由大数定律，它收敛到依赖于$\theta$的平均值。本节说明：该极限在真值$\theta_0$处最大，且$\ell_n$的最大值趋近该极限的最大值。所用的工具是衡量两个分布之间距离的量。

## KL散度

::: definition def:mle-kl (Kullback-Leibler散度)
设$f$和$g$是同一空间上的两个密度函数或质量函数。$g$相对于$f$的**Kullback-Leibler散度**定义为
$$ D(f \,\|\, g) = E_f \Big[ \ln \frac{f(X)}{g(X)} \Big] = \int f(x) \ln \frac{f(x)}{g(x)} \, dx , $$
其中$X$服从分布$f$，积分在$f > 0$的区域上进行；当$g = 0$在$f$-概率为正的集合上成立时，$D(f \,\|\, g) = \infty$。
:::

::: lean def:mle-kl
:::

散度不是几何意义上的距离，一般$D(f \,\|\, g) \neq D(g \,\|\, f)$，且不满足三角不等式。Solomon Kullback和Richard Leibler在1951年的论文“On information and sufficiency”中研究了它[@kullback1951]。我们需要的正是它的第一个性质。

::: theorem thm:mle-gibbs (吉布斯不等式)
对任意两个密度函数或质量函数$f$和$g$，$D(f \,\|\, g) \ge 0$；等号成立当且仅当在$f > 0$的集合上几乎处处$g = f$。
:::

::: proof
若$D(f \,\|\, g) = \infty$，则无需证明。否则以$f$-概率1有$g > 0$，且$Y = \frac{g(X)}{f(X)}$是正随机变量，满足
$$ E_f Y = \int_{\{f > 0\}} f(x) \frac{g(x)}{f(x)} \, dx = \int_{\{f > 0\}} g(x) \, dx \le 1 . $$
对数是凹函数，所以由Jensen不等式（@thm:jensen）得
$$ -D(f \,\|\, g) = E_f \ln Y \le \ln E_f Y \le \ln 1 = 0 . $$
对数严格凹，因此第一个不等式取等号仅当$Y$为常数，即$Y = c$以概率1成立。第二个不等式取等号仅当$E_f Y = 1$，这迫使$c = 1$。因此$D = 0$蕴含$g = f$在$f > 0$时成立，除了在$f$-概率为0的集合上。反之显然成立。
:::

::: lean thm:mle-gibbs
:::

::: example ex:mle-kl-exponential
设$f$为速率1的指数分布密度，$g$为速率$\lambda$的指数分布密度。则$\ln \frac{f(x)}{g(x)} = -x - \ln\lambda + \lambda x$，且由$E_f X = 1$得
$$ D(f \,\|\, g) = \lambda - 1 - \ln\lambda . $$
在$\lambda = 1$处为0，其余地方为正，因为$\ln \lambda < \lambda - 1$成立于$\lambda \neq 1$。在另一种顺序下，$D(g \,\|\, f) = \frac1\lambda - 1 + \ln\lambda$，情况不同：在$\lambda = 2$处，两个值分别为$0.31$和$0.19$。
:::

## 为什么似然会指向真实值

设$X_1, X_2, \dots$是独立同分布的，其密度为$f(\cdot\,; \theta_0)$，定义
$$ M(\theta) = E_{\theta_0} \ln f(X; \theta) . $$
若$E_{\theta_0} |\ln f(X; \theta)| < \infty$，则对每个固定的$\theta$，强大数定律（@thm:strong-law）以概率1给出$\frac1n \ell_n(\theta) \to M(\theta)$。差值$M(\theta_0) - M(\theta)$恰好为$D(f_{\theta_0} \,\|\, f_\theta)$，其中$f_\theta = f(\cdot\,; \theta)$。由@thm:mle-gibbs，当$f_\theta \neq f_{\theta_0}$时它是正的；当模型可识别（@def:pest-identifiable）时，这对每个$\theta \neq \theta_0$都成立。因此极限$M$在真值处取得唯一最大值。

@fig:mle-kl展示了指数模型的情况。对于一个样本，$\frac1n \ell_n(\lambda) = \ln\lambda - \lambda \bar x$，其峰值位于$\frac{1}{\bar x}$。两个模拟样本具有$\bar x = 0.8355$和$\bar x = 1.0377$，因此峰值分别位于$1.197$和$0.964$。随着$n$的增长，随机曲线趋近于$M$，其峰值也趋近于$M$的峰值。在极限情况下，最大化似然等价于最小化与真实分布的偏离程度。

::: figure fig:mle-kl {fig=p2-mle-kl width=1}
真实速率为1的指数样本。实线是极限$M(\lambda) = \ln\lambda - \lambda$，在1处最大；它从顶部下降的距离是散度$\lambda - 1 - \ln\lambda$。其余曲线是大小分别为10和100的模拟样本的$\frac1n \ell_n(\lambda)$，峰值分别在$1.20$和$0.96$。
:::

## 两个一致性定理

对于有限参数空间，该论证很简短。

::: proposition prop:mle-consistency-finite (有限参数空间下的一致性)
设$\Theta = \{\theta_0, \theta_1, \dots, \theta_k\}$为有限集，模型可识别，且对每个$j$，$E_{\theta_0} |\ln f(X; \theta_j)| < \infty$成立。则在$P_{\theta_0}$下以概率1，最大似然估计对充分大的$n$是唯一的，且等于$\theta_0$。
:::

::: proof
对每个$j \ge 1$，强大数定律以概率1给出$\frac1n \big(\ell_n(\theta_j) - \ell_n(\theta_0)\big) \to M(\theta_j) - M(\theta_0) = -D(f_{\theta_0} \,\|\, f_{\theta_j})$。由@thm:mle-gibbs和可识别性，该极限为负。因此对每个$j$，存在随机变量$N_j$以概率1有限，使得对所有$n \ge N_j$有$\ell_n(\theta_j) < \ell_n(\theta_0)$。当$n \ge \max_j N_j$时，$\theta_0$是唯一的最大值。
:::

::: lean prop:mle-consistency-finite
:::

在参数区间上，仅每个固定点$\theta$处的收敛还不够：随机曲线可能在远离$\theta_0$的地方出现尖峰。凹性排除了这种情况；许多模型具有凹性，例如伯努利、泊松和指数模型，以及自然参数形式（@prop:mle-expfam）下的所有指数族。

::: theorem thm:mle-consistency (最大似然估计的一致性)
设$\Theta$为开区间，模型可识别，对所有$x$和$\theta$有$f(x; \theta) > 0$，且对每个$\theta \in \Theta$有$E_{\theta_0} |\ln f(X; \theta)| < \infty$。假设对每个样本，$\theta \mapsto \ell_n(\theta)$是凹函数。若最大似然估计存在，令$\hat\theta_n$为最大似然估计；否则取$\Theta$中任意一点。那么在$P_{\theta_0}$下依赖$\hat\theta_n \to \theta_0$依概率收敛，因此最大似然估计是一致估计量。
:::

::: proof
固定$\varepsilon > 0$，满足$\theta_0 \pm \varepsilon \in \Theta$。由弱大数定律（@thm:weak-law），在三点$\theta_0 - \varepsilon$、$\theta_0$和$\theta_0 + \varepsilon$处，$\frac1n \ell_n(\theta) \to M(\theta)$依概率收敛。由于$M(\theta_0) > M(\theta_0 \pm \varepsilon)$，事件
$$ A_n = \{ \ell_n(\theta_0) > \ell_n(\theta_0 - \varepsilon) \text{ and } \ell_n(\theta_0) > \ell_n(\theta_0 + \varepsilon) \} $$
有 $P_{\theta_0}(A_n) \to 1$。在 $A_n$上，任取 $\theta > \theta_0 + \varepsilon$。将 $\theta_0 + \varepsilon = t\theta_0 + (1 - t)\theta$表示为 $0 < t < 1$。凹性给出 $\ell_n(\theta_0 + \varepsilon) \ge t\,\ell_n(\theta_0) + (1-t)\,\ell_n(\theta)$。若 $\ell_n(\theta) \ge \ell_n(\theta_0 + \varepsilon)$，则会得到 $\ell_n(\theta_0 + \varepsilon) \ge \ell_n(\theta_0)$，这在 $A_n$上是假的。所以 $\ell_n(\theta) < \ell_n(\theta_0 + \varepsilon) < \ell_n(\theta_0)$。同样的结论也适用于 $\theta < \theta_0 - \varepsilon$。凹函数在开区间上连续，因此 $\ell_n$在 $[\theta_0 - \varepsilon, \theta_0 + \varepsilon]$上有最大值。该最大值位于区间内部，故为局部最大值，而对于凹函数，它也是全局最大值。因此在 $A_n$上存在最大似然估计（MLE），且每一个MLE都位于 $(\theta_0 - \varepsilon, \theta_0 + \varepsilon)$内，并满足 $P_{\theta_0}(|\hat\theta_n - \theta_0| < \varepsilon) \ge P_{\theta_0}(A_n) \to 1$。
:::

::: lean thm:mle-consistency
:::

没有凹性时，一致性需要在整个参数空间上同时控制$\ell_n$。阿布拉罕·沃尔德于1949年在满足这类一般条件下证明了最大似然估计的一致性[@wald1949]。范德瓦特的著作给出了带完整证明的一般版本[@vandervaart1998]。

::: pitfall pit:mle-consistency-model (在什么意义下保持一致？)
所有这些结果都假设数据来自该模型。如果数据并非如此，最大似然估计（MLE）在许多情况下仍会收敛，但收敛到使$D(f_{\text{true}} \,\|\, f_\theta)$最小化的参数$\theta^*$，即在散度意义下最接近真实值的模型成员。用指数分布拟合均值为2的伽马分布数据，$\hat\lambda = \frac1{\bar X}$收敛到$\frac12$。拟合的分布具有正确的均值但形状错误，由此计算出的概率在尾部可能相差甚远。
:::

::: check chk:mle-consistency
1. 依次对$f = \operatorname{Bernoulli}(\frac12)$和$g = \operatorname{Bernoulli}(\frac14)$、以及按相反顺序计算$D(f \,\|\, g)$。
2. 在@prop:mle-consistency-finite中，为何需要可识别性条件？
3. 一个来自$\mathcal N(\mu, 1)$的样本的对数似然函数在$\mu$上是否是凹的？
:::
