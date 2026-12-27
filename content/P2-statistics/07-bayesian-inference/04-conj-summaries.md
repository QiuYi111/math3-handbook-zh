---
title: 后验分布的总结
---

后验分布是一个完整的概率规律，而一份报告只需要几个数。常用的点概括是**后验均值**$E(\theta \mid x) = \int \theta \, \pi(\theta \mid x) \, d\theta$、后验中位数，以及后验众数，即让$\pi(\theta \mid x)$取到最大值的那个值。先验为平坦先验时，众数就是最大似然估计。对于只有一个峰值的对称分布，这三个数相等。后验偏斜时，它们会不同；@sec:conj-decision解释了损失函数如何在这三者之间进行选择。

::: example ex:conj-point-summaries (一个后验分布的三个总结)
对于明的后验分布$\operatorname{Beta}(16, 8)$，均值是$0.667$，中位数是$0.671$，众数是$0.682$。偏斜得更厉害的后验分布，这三者相差更大。肯吉在12次试验中有2次成功，均匀先验给出后验$\operatorname{Beta}(3, 11)$。其均值为$\frac{3}{14} = 0.214$，中位数为$0.200$，众数为$\frac{2}{12} = 0.167$。
:::

## 可信区间

::: definition def:conj-credible (可信集)
设 $0 < \alpha < 1$。如果 $P(\theta \in C(x) \mid x) = \int_{C(x)} \pi(\theta \mid x) \, d\theta \ge 1 - \alpha$，则集合 $C(x) \subseteq \Theta$ 是一个 $1 - \alpha$ **可信区间**（即可信集）。对于具有后验分位数函数 $Q(\cdot \mid x)$ 的实参数，等尾区间为 $[Q(\frac\alpha2 \mid x), Q(1 - \frac\alpha2 \mid x)]$。
:::

::: lean def:conj-credible
:::

等尾区间在两侧尾部各留下概率$\frac\alpha2$。对于贝塔分布和伽马分布的后验，分位数来自不完全贝塔函数和不完全伽马函数，与第2章计算包`dist`中的做法相同。

::: example ex:conj-equal-tailed (等尾区间)
对于$\operatorname{Beta}(16, 8)$，95%等尾区间是$[0.471, 0.836]$。明可以这样说：在给定数据和先验的条件下，该速率落在这个区间内的概率为0.95。对于@ex:conj-horse-kicks中的马踢数据，后验$\operatorname{Gamma}(124, 202)$给出的95%区间是$[0.511, 0.727]$人每军团年。
:::

当后验分布偏斜时，等尾区间并非最短的区间。给定概率下最短的区间包含密度最大的点。

::: definition def:conj-hpd (后验密度最高集)
一个$1 - \alpha$**最高后验密度区间**（HPD集）是一个$C = \{\theta : \pi(\theta \mid x) \ge c\}$，其中$c$是满足$P(\theta \in C \mid x) \ge 1 - \alpha$的最大数值。
:::

::: lean def:conj-hpd
:::

HPD集合内的每一点，其后验密度都高于集合外的每一点。对于连续的后验分布，在所有概率为$1 - \alpha$的集合中，HPD集合的长度最短（@exr:conj-compute-hpd）。如果密度只有一个峰值，HPD集合就是区间$[l, u]$，满足$\pi(l \mid x) = \pi(u \mid x)$。寻找时，在概率为$1 - \alpha$的区间中找最短的那个。

::: algorithm alg:conj-hpd (后验分布有一个峰值时的HPD区间)
输入：后验分位数函数$Q$和水平$1 - \alpha$。

1. 对于$u \in [0, \alpha]$，设$w(u) = Q(u + 1 - \alpha) - Q(u)$，即从分位数$u$开始、概率为$1 - \alpha$的区间长度。
2. 在$[0, \alpha]$上用黄金分割搜索使$w$最小：保留两个内点，比较两点处的$w$值，舍去区间中超过较大值的那部分。当区间短于容差时停止。
3. 返回由最终的$u^*$算出的$[Q(u^*), Q(u^* + 1 - \alpha)]$。
:::

对于单峰密度，$w$在$[0, \alpha]$上只有一个极小值。在极小值处$w'(u) = \frac{1}{\pi(Q(u + 1 - \alpha))} - \frac{1}{\pi(Q(u))} = 0$，因此两端的密度相等。Go 代码按这个算法执行。

```go file=examples/P2/bayes/bayes.go region=hpd
// HPD returns the shortest interval [q(u), q(u+level)] with the posterior
// probability level, for a posterior with one peak and the quantile
// function q (alg:conj-hpd). It minimizes the length over u in
// [0, 1-level] by golden section search.
func HPD(q func(float64) float64, level float64) (lo, hi float64) {
    width := func(u float64) float64 { return q(u+level) - q(u) }
    g := (math.Sqrt(5) - 1) / 2
    a, b := 0.0, 1-level
    for b-a > 1e-12 {
        u1, u2 := b-g*(b-a), a+g*(b-a)
        if width(u1) < width(u2) {
            b = u2
        } else {
            a = u1
        }
    }
    u := (a + b) / 2
    return q(u), q(u + level)
}
```

::: example ex:conj-hpd (偏斜的后验分布)
对于肯吉的后验$\operatorname{Beta}(3, 11)$，95%等尾区间是$[0.050, 0.454]$，长度为$0.404$。HPD 区间是$[0.032, 0.421]$，长度为$0.389$。它向左移动，靠向峰值，并截掉了一部分长的右尾（@fig:conj-credible）。对于明的$\operatorname{Beta}(16, 8)$，HPD 区间是$[0.481, 0.845]$，两个区间只相差 0.01。
:::

::: figure fig:conj-credible {fig=p2-conj-credible width=0.8}
后验分布$\operatorname{Beta}(3, 11)$的两个95%区间。等尾区间$[0.050, 0.454]$在两侧各留下2.5%。HPD区间$[0.032, 0.421]$更短，且其两端的密度相同（水平线）。
:::

## 参数函数的区间

问题通常涉及 $\theta$ 的函数，例如 @ex:conj-bus 的成败比 $\frac{p}{1-p}$ 或平均间隔 $\frac1\lambda$。$g(\theta)$ 的后验分布可由 $\theta$ 的后验分布得到，无需新的数据或新的先验。对于递增的 $g$，$g(\theta)$ 的 $u$ 分位数是 $\theta$ 的 $u$ 分位数的 $g$。因此，$g(\theta)$ 的等尾区间是 $\theta$ 的等尾区间的像。对于递减的 $g$，两个端点互换位置。

HPD区间不具有这个性质。$g(\theta)$的密度含有因子$|\frac{d}{dy} g^{-1}(y)|$，这会改变两端的高度。因此，$\theta$的HPD区间的像通常不是$g(\theta)$的HPD区间。

::: example ex:conj-odds (发芽的成败比)
对于明的后验分布$\operatorname{Beta}(16, 8)$，$p$的95%等尾区间为$[0.471, 0.836]$。映射$p \mapsto \frac{p}{1-p}$是递增的，因此成败比的等尾区间为$[\frac{0.471}{0.529}, \frac{0.836}{0.164}] = [0.890, 5.11]$。$p$的HPD区间为$[0.481, 0.845]$，其像为$[0.927, 5.44]$。由@alg:conj-hpd通过分位数计算出的成败比自身的HPD区间为$[0.671, 4.46]$。成败比具有较长的右尾，最短区间向左移动。
:::

基于最大似然估计的置信区间需要对每个$g$采用delta方法计算新的标准误。贝叶斯方法只需后验分布的分位数即可。

## 可信区间与置信区间

置信区间和可信区间回答的是不同问题。第五章中的置信水平是对重复样本而言的概率，其中$\theta$固定（@def:cint-coverage）。可信水平则是对$\theta$而言的概率，数据固定。在20次试验中有14次发芽的情况下，均匀先验给出的95%可信区间为$[0.478, 0.854]$，Clopper-Pearson置信区间（@def:cint-clopper-pearson）为$[0.457, 0.881]$。两者接近但不相等。

可信区间本身也可以有覆盖率。对于$n = 20$，由均匀先验得到的等尾区间在$p = 0.3$处的覆盖概率为$0.975$，在$p = 0.05$处的覆盖概率为$0.925$。在先验下取平均，其覆盖概率恰好为$0.95$，因为由塔式法则可得$P(\theta \in C(X)) = E\big(P(\theta \in C(X) \mid X)\big) = 0.95$。但对于固定的$\theta$，则没有这样的保证。@sec:conj-normal-gamma找到了两个区间重合的情形。

::: pitfall pit:conj-credible-confidence (将置信区间读作可信区间)
“真实均值以概率0.95位于$[0.70, 2.46]$内”是关于后验分布的陈述。除非给出了一个先验，使该区间成为可信区间，否则置信区间不支持这一说法。可信区间也不支持关于在每一个$\theta$上长期覆盖率的断言。
:::

::: check chk:conj-summaries
1. 为什么单峰对称后验分布的HPD区间等于等尾区间？
2. 后验分布有两个独立的峰值。其最高密度区域（HPD）是否是一个区间？
:::
