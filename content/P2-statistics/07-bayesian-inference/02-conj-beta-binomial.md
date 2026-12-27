---
title: 贝塔分布与二项分布
---

对于概率$p$，@def:beta-law中的贝塔分布是一族灵活的$[0, 1]$上的先验分布。我们记作$\operatorname{Beta}(a, b)$，其中$a, b > 0$，以保留$\alpha$表示层级。该分布有均值$\frac{a}{a+b}$和方差$\frac{ab}{(a+b)^2(a+b+1)}$。以贝塔分布为先验、二项分布为数据模型时，后验也是贝塔分布。

::: theorem thm:conj-beta-binomial (贝塔先验，二项数据)
设 $p \sim \operatorname{Beta}(a, b)$，且设 $K$ 在给定 $p$ 的条件下服从分布 $\operatorname{Bin}(n, p)$。在给定 $K = k$ 的情况下，$p$ 的后验分布为 $\operatorname{Beta}(a + k, b + n - k)$。同样的结论也适用于 $n$ 个独立的伯努利（$p$）试验，其中有 $k$ 次成功，且成功顺序任意。
:::

::: proof
由@eq:conj-proportional知，对$0 < p < 1$，
$$ \pi(p \mid k) \propto p^{a-1}(1-p)^{b-1} \cdot \binom{n}{k} p^k (1-p)^{n-k} \propto p^{a+k-1}(1-p)^{b+n-k-1} . $$
右边是参数为$a + k$和$b + n - k$的贝塔密度，差一个常数因子。两个成比例的密度相等，因为它们的积分都等于1。有$k$次成功的伯努利试验序列，其似然为$p^k(1-p)^{n-k}$，与二项分布的似然相差一个因子$\binom nk$。
:::

::: lean thm:conj-beta-binomial
:::

更新时，把成功次数加到$a$上，把失败次数加到$b$上。所以$a$和$b$相当于此前成功和失败的次数，$a + b$是先验以观测为单位的权重。先验$\operatorname{Beta}(1, 1)$是均匀分布，相当于两次观测，成功、失败各一次。

::: example ex:conj-seeds (明的种子)
明的先验是$\operatorname{Beta}(2, 2)$，其均值为$\frac12$。他认为接近$\frac12$的速率比接近0或1的速率更可能。20粒种子中有14粒发芽，后验为$\operatorname{Beta}(16, 8)$（@fig:conj-opening）。其均值为$\frac{16}{24} = 0.667$，众数为$\frac{15}{22} = 0.682$，标准差为$0.094$。先验的标准差是$0.224$。
:::

::: proposition prop:conj-posterior-mean-weights (后验均值是加权平均)
在@thm:conj-beta-binomial中，后验均值是
$$ E(p \mid k) = \frac{a + k}{a + b + n} = w_n \frac{k}{n} + (1 - w_n) \frac{a}{a + b} , \qquad w_n = \frac{n}{a + b + n} . $$
:::

::: proof
写出$a + k = n \cdot \frac{k}{n} + (a + b) \cdot \frac{a}{a+b}$并除以$a + b + n$。
:::

::: lean prop:conj-posterior-mean-weights
:::

后验均值位于最大似然估计$\frac kn$和先验均值之间，数据获得的权重为$w_n$。在@ex:conj-seeds中，$w_{20} = \frac{20}{24}$，且$0.667 = \frac{5}{6} \cdot 0.7 + \frac16 \cdot 0.5$。随着$n$增大，$w_n \to 1$，先验的作用越来越小（@fig:conj-weights）。后验方差至多为$\frac{1}{4(a + b + n + 1)}$，因此趋于0。@sec:conj-large-samples把这两点转化为一个证明：后验收敛到真实的$p$。

::: figure fig:conj-weights {fig=p2-conj-weights width=0.8}
用真实值$p = 0.3$和先验$\operatorname{Beta}(10, 10)$模拟抛掷。后验均值（实线）从先验均值0.5开始，向累计比例$\frac kn$（点）靠拢。数据的权重$w_n = \frac{n}{n + 20}$在$\frac12$时为$n = 20$，在$0.91$时为$n = 200$。带状区域表示后验均值加减两个后验标准差。
:::

## 一次更新一个观测值

假设数据分为两部分，先$x$，后$y$，在给定$\theta$的条件下相互独立。我们可以一次性利用全部数据求出后验。也可以先求出$\pi(\theta \mid x)$，再把它作为$y$的先验。

::: proposition prop:conj-sequential (顺序更新)
若$X$和$Y$在给定$\theta$的条件下相互独立，则
$$ \pi(\theta \mid x, y) \propto \pi(\theta \mid x) \, f(y \mid \theta) . $$
因此，在$y$之后、以$\pi(\cdot \mid x)$为先验得到的后验，等于在$(x, y)$之后、以$\pi$为先验得到的后验。
:::

::: proof
由独立性得$f(x, y \mid \theta) = f(x \mid \theta) f(y \mid \theta)$。因此$\pi(\theta \mid x, y) \propto \pi(\theta) f(x \mid \theta) f(y \mid \theta) \propto \pi(\theta \mid x) f(y \mid \theta)$，因为$\pi(\theta \mid x)$是$\pi(\theta) f(x \mid \theta)$除以一个常数。
:::

::: lean prop:conj-sequential
:::

对于贝塔先验，每次成功会使$a$增加1，每次失败会使$b$增加1。在所有试验结束后，顺序不再重要。昨天的后验就是今天的先验，每天更新信念的学习者会达到与等待全部数据的学习者相同的信念。@fig:conj-sequential展示了0次、1次、5次、20次和100次抛掷后的后验结果。

::: figure fig:conj-sequential {fig=p2-conj-sequential width=0.8}
模拟一枚硬币，真实$p = 0.6$，先验为均匀分布。后验是关于正面概率$p$的分布。抛掷0、1、5、20、100次后，后验依次为$\operatorname{Beta}(1, 1)$、$\operatorname{Beta}(2, 1)$、$\operatorname{Beta}(4, 3)$、$\operatorname{Beta}(13, 9)$、$\operatorname{Beta}(61, 41)$。每条曲线都比前一条窄，最后一条的标准差为0.048。
:::

## 连续律

下一次试验成功的概率是多少？给定$p$时，它是$p$。在给定数据下，对后验求平均得$P(\text{success} \mid k) = E(p \mid k)$，这是由全概率公式得到的。

::: proposition prop:conj-rule-of-succession (拉普拉斯的连续律)
以均匀分布为先验，在$n$次独立试验中有$k$次成功后，第$n + 1$次试验成功的概率为$\frac{k + 1}{n + 2}$。
:::

::: proof
后验为$\operatorname{Beta}(k + 1, n - k + 1)$，其均值为$\frac{k+1}{n+2}$。给定$p$和数据，第$n + 1$次试验成功的概率为$p$，因此预测概率为$\int_0^1 p \, \pi(p \mid k) \, dp = E(p \mid k)$。
:::

::: lean prop:conj-rule-of-succession
:::

20次中有14次发芽时，该法则给出$\frac{15}{22} = 0.682$。$n$次试验中有$n$次成功时，它给出$\frac{n+1}{n+2}$，而不是1。拉普拉斯1774年的论文解决了从白球比例未知的罐中抽取签号的问题（@laplace1774；@stigler1986，第3章）。该法则假设先验是均匀的，其效果取决于这一假设。

::: pitfall pit:conj-succession-zero (零次成功不等于零概率)
一种新药在30名患者中都没有引起副作用。估计值$\hat p = 0$认为风险为0。连续律给出$\frac{1}{32}$，后验$\operatorname{Beta}(1, 31)$给出$P(p > 0.05 \mid \text{data}) = 0.95^{31} = 0.20$。30次都没有不良反应，并不能说明风险很小。
:::

::: check chk:conj-beta-binomial
1. 一个先验 $\operatorname{Beta}(3, 7)$ 在 10 次试验中获得 8 次成功。给出后验分布、其均值以及权重 $w_n$。
2. 为何成功与失败的顺序不影响后验分布？
:::
