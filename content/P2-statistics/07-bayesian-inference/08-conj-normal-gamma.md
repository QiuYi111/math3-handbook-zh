---
title: 均值、方差未知的正态模型
---

在实际中，正态数据的方差很少已知。当有两个未知参数时，先验是定义在半平面$\{(\mu, \sigma^2)\}$上的分布。在精度$\tau = \frac{1}{\sigma^2}$上，代数运算更简单。

## 正态—伽马先验

我们称$(\mu, \tau)$服从参数为$\operatorname{NG}(\mu_0, \kappa_0, a_0, b_0)$的正态—伽马分布，其中$\kappa_0, a_0, b_0 > 0$，如果$\tau \sim \operatorname{Gamma}(a_0, b_0)$，并且给定$\tau$时$\mu \sim \operatorname{N}(\mu_0, \frac{1}{\kappa_0 \tau})$。所以，$\mu$的先验方差是数据方差的倍数：$\kappa_0$相当于$\mu_0$背后的先前观测数。联合密度为
$$ \pi(\mu, \tau) \propto \tau^{a_0 - 1} e^{-b_0 \tau} \cdot \tau^{1/2} \exp\Big( -\frac{\kappa_0 \tau (\mu - \mu_0)^2}{2} \Big) . $$

::: theorem thm:conj-normal-gamma (正态-伽马后验) {lean="none: needs a posterior law in two variables and the Student law as a mixture of normal laws; the proof is long"}
设$(\mu, \tau) \sim \operatorname{NG}(\mu_0, \kappa_0, a_0, b_0)$，且给定$(\mu, \tau)$时，$X_1, \dots, X_n$是独立的$\operatorname{N}(\mu, \frac1\tau)$。记$q = \sum_i (x_i - \bar x)^2$。则：

1. 给定数据，$(\mu, \tau) \sim \operatorname{NG}(\mu_n, \kappa_n, a_n, b_n)$，其中
$$ \kappa_n = \kappa_0 + n , \quad \mu_n = \frac{\kappa_0 \mu_0 + n \bar x}{\kappa_n} , \quad a_n = a_0 + \frac n2 , \quad b_n = b_0 + \frac q2 + \frac{\kappa_0 n (\bar x - \mu_0)^2}{2 \kappa_n} . $$
2. $\mu$的边际后验是一个平移和缩放后的$t$分布：在数据给定的情况下为$\frac{\mu - \mu_n}{\sqrt{b_n / (a_n \kappa_n)}} \sim t(2a_n)$。
:::

第1部分的证明是@exr:conj-normal-gamma-proof。它把先验乘以似然$\tau^{n/2}\exp\big(-\frac\tau2 (q + n(\bar x - \mu)^2)\big)$，并在$\mu$中配方，与@thm:conj-normal-normal的证明相同。

::: proof
第2部分。给定数据，设$(\mu, \tau)$服从后验分布。那么给定$\tau$时，$Z = \sqrt{\kappa_n \tau}(\mu - \mu_n)$服从$\operatorname{N}(0, 1)$。它的条件分布不依赖于$\tau$，所以$Z$服从$\operatorname{N}(0, 1)$，并且与$\tau$独立。由于$\tau \sim \operatorname{Gamma}(a_n, b_n)$，变量$V = 2b_n\tau$服从分布$\operatorname{Gamma}(a_n, \frac12)$；由伽马分布的缩放规则，对任意$a_n > 0$，该分布是$\chi^2(2a_n)$。由@def:sdist-t，
$$ \frac{Z}{\sqrt{V / (2a_n)}} = \frac{\sqrt{\kappa_n \tau}(\mu - \mu_n)}{\sqrt{b_n \tau / a_n}} = \frac{\mu - \mu_n}{\sqrt{b_n/(a_n\kappa_n)}} $$
服从分布$t(2a_n)$。这里$2a_n$可以是任意正实数，且@def:sdist-t可延伸到它，并满足$\chi^2(k) = \operatorname{Gamma}(\frac k2, \frac12)$。
:::

更新的模式与之前相同。精度权重$\kappa$计算观测数；后验均值$\mu_n$是$\mu_0$和$\bar x$的加权平均；$b_n$汇集了样本内的平方偏差以及$\bar x$与$\mu_0$之间的差距。$t$分布的尾部比正态分布更厚，因为$\sigma$是不确定的。

`examples/P2/bayes`包用几行代码完成更新。`Update`按定理第1部分进行，`CredibleMu`则使用第2部分和`examples/P2/dist`包中的$t$分位数。

```go file=examples/P2/bayes/bayes.go region=normal-gamma
// Update returns the posterior after the data xs (thm:conj-normal-gamma).
func (d NormalGamma) Update(xs []float64) NormalGamma {
    n := float64(len(xs))
    xbar := mean(xs)
    q := 0.0
    for _, x := range xs {
        q += (x - xbar) * (x - xbar)
    }
    k := d.Kappa + n
    return NormalGamma{
        Mu:    (d.Kappa*d.Mu + n*xbar) / k,
        Kappa: k,
        A:     d.A + n/2,
        B:     d.B + q/2 + d.Kappa*n*(xbar-d.Mu)*(xbar-d.Mu)/(2*k),
    }
}

// MarginalMu returns the location, the scale and the degrees of freedom of
// the t law of mu: (mu - loc)/scale ~ t(df).
func (d NormalGamma) MarginalMu() (loc, scale, df float64) {
    return d.Mu, math.Sqrt(d.B / (d.A * d.Kappa)), 2 * d.A
}

// CredibleMu returns the equal-tailed credible interval for mu.
func (d NormalGamma) CredibleMu(level float64) (lo, hi float64) {
    loc, scale, df := d.MarginalMu()
    t := dist.UpperT((1-level)/2, df)
    return loc - t*scale, loc + t*scale
}
```

## 平坦先验与$t$区间

取非正常先验$\pi(\mu, \sigma^2) \propto \frac{1}{\sigma^2}$，它在$\mu$上和$\ln \sigma$上都是平坦的。在$\tau$中它是$\pi(\mu, \tau) \propto \frac1\tau$，因为$d\sigma^2 = \tau^{-2} d\tau$的绝对值。

::: corollary cor:conj-flat-t (可信区间是$t$区间) {lean="none: rests on thm:conj-normal-gamma"}
使用先验$\pi(\mu, \tau) \propto \frac1\tau$且$n \ge 2$时，给定数据，
$$ \frac{\mu - \bar x}{s / \sqrt n} \sim t(n - 1) , \qquad s^2 = \frac{q}{n - 1} . $$
所以$\mu$的$1 - \alpha$等尾可信区间是$\bar x \pm t_{n-1, \alpha/2} \frac{s}{\sqrt n}$，即@thm:cint-t-interval的$t$区间。
:::

::: proof
后验分布与$\tau^{-1} \cdot \tau^{n/2} \exp\big(-\frac\tau2(q + n(\mu - \bar x)^2)\big)$成正比。由于$\tau^{n/2 - 1} = \tau^{a_n - 1} \cdot \tau^{1/2}$，这是正态—伽马形式，参数为$\kappa_n = n$、$\mu_n = \bar x$、$a_n = \frac{n-1}{2}$和$b_n = \frac q2$。当$a_n > 0$和$b_n > 0$成立时，后验分布是正常的，因此在$n \ge 2$且数据不全相等时成立。此时$2a_n = n - 1$和$\frac{b_n}{a_n \kappa_n} = \frac{q}{(n-1) n} = \frac{s^2}{n}$，由@thm:conj-normal-gamma的第2部分可得结论。
:::

::: example ex:conj-sleep (Student的睡眠数据)
睡眠数据的十个差异为（@ex:desc-sleep-pairs），$\bar x = 1.58$小时和$s = 1.230$，因此得$\frac{s}{\sqrt{10}} = 0.389$。利用$t_{9, 0.025} = 2.262$，95%可信区间为$[0.70, 2.46]$小时，与第5章的$t$区间数值相同。这里贝叶斯派可说$\mu$落在$[0.70, 2.46]$内的概率为0.95。第二种药物有效的后验概率是$P(\mu > 0 \mid x) = P(T_9 > -\frac{1.58}{0.389}) = P(T_9 < 4.06) = 0.9986$。
:::

两种方法通过不同的推理得到相同的区间。置信区间把$\mu$看作固定、把区间看作随机；可信区间把区间看作固定、把$\mu$看作随机。对这个先验而言，两种解释同时成立。具有这一性质的先验称为概率匹配先验。

::: check chk:conj-normal-gamma
1. 在@thm:conj-normal-gamma中，当$\kappa_0 \to 0$时，$\mu_n$和$\kappa_n$如何变化？
2. 为什么$\mu$的边际后验分布是$t$分布而不是正态分布？
:::
