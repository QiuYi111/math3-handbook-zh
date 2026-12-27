---
title: 使用正态近似
---

本节将定理转化为实用规则。第一条规则改进了整数变量的近似方法。第二条规则从数据中得出误差范围，且不对变量设定边界。两者均为近似方法，本节最后部分展示了它们失效的情形。

## 连续性校正

整数随机变量$S$的概率都落在整数上，而正态曲线把它摊到了整条数轴上。把概率$\mathbb{P}(S = k)$看作宽为1、底边为$[k - \frac12, k + \frac12]$的矩形的面积。那么$\mathbb{P}(S \le b)$就是截至$b + \frac12$的所有矩形的面积，正态曲线应在$b + \frac12$处切割，而不是在$b$处。**连续性校正**就是这个做法：把整数区间的两端各移动$\frac12$。@fig:clt-continuity-correction展示了这一点。

::: proposition prop:normal-approximation-binomial (正态近似配合连续性校正)
设$S_n$服从参数为$n$和$p \in (0, 1)$的二项分布，且设$q = 1 - p$。对整数$a \le b$定义
$$ N_n(a, b) = \Phi\Big(\frac{b + \frac12 - np}{\sqrt{npq}}\Big) - \Phi\Big(\frac{a - \frac12 - np}{\sqrt{npq}}\Big) . $$
那么当$n \to \infty$时，$\sup_{a \le b} \big| \mathbb{P}(a \le S_n \le b) - N_n(a, b) \big| \to 0$。
:::

::: proof
设$F_n$为$Z_n = \frac{S_n - np}{\sqrt{npq}}$的分布函数，且设$h = \frac{1}{\sqrt{npq}}$。在$x_k = (k - np)h$下，
$$ \mathbb{P}(a \le S_n \le b) = F_n(x_b) - F_n(x_{a-1}) . $$
由@thm:de-moivre-laplace和波利亚定理（@prop:clt-polya），得$\varepsilon_n = \sup_x |F_n(x) - \Phi(x)| \to 0$。$N_n(a, b)$中$\Phi$的两个自变量是$x_b + \frac h2$和$x_{a-1} + \frac h2$。$\Phi$的导数是$\varphi \le \frac{1}{\sqrt{2\pi}} < \frac12$，所以平移$\frac h2$使$\Phi$的改变量小于$\frac h4$。因此，对所有的$a \le b$，陈述中的差至多为$2\varepsilon_n + \frac h2$，它趋于0。
:::

::: lean prop:normal-approximation-binomial
:::

该命题证明这个校正不会带来坏处。它的价值在于误差的大小。当$p = \frac12$时，校正后的误差是$\frac1n$阶，不校正时是$\frac{1}{\sqrt n}$阶。对于其他的$p$，校正消去了来自矩形的$\frac{1}{\sqrt n}$阶误差，保留了来自偏斜的那个误差。同样的校正适用于所有取整数的随机变量，例如泊松计数或骰子点数之和。

::: figure fig:clt-continuity-correction {fig=p1-continuity-correction width=1}
二项变量$S$的连续性校正，参数为20和$\frac12$。每个概率$\mathbb{P}(S = k)$对应一个宽为1、以$k$为中心的矩形；$k \le 8$对应的矩形被涂色。正态曲线下的阴影区域止于$8.5$。精确值：$\mathbb{P}(S \le 8) = 0.2517$。不校正时，$\Phi\big(\frac{8 - 10}{\sqrt5}\big) = 0.1855$；校正后，$\Phi\big(\frac{8.5 - 10}{\sqrt5}\big) = 0.2512$。
:::

前面的例子也以同样的方式改进。对于@ex:clt-tosses中的10000次投掷，区间$[4949.5, 5050.5]$给出$\Phi(1.01) - \Phi(-1.01) = 0.6875$，前四位与精确值相同。对于@ex:clt-dice-600中的600个骰子，点数和以1为步长，$\mathbb{P}(S_{600} \ge 2150) \approx 1 - \Phi\big(\frac{2149.5 - 2100}{41.83}\big) = 0.11835$与精确值$0.11838$相比。

::: example ex:clt-airline (超订)
一家航空公司为一架有300个座位的航班售出320张票。每位乘客独立地以概率$0.9$登机。登机人数超过座位数的概率是多少？

乘客人数$S$服从二项分布，均值为288，标准差为$\sqrt{320 \cdot 0.9 \cdot 0.1} = 5.367$。采用连续性校正，
$$ \mathbb{P}(S \ge 301) \approx 1 - \Phi\Big(\frac{300.5 - 288}{5.367}\Big) = 1 - \Phi(2.329) \approx 0.0099 . $$
精确值是$0.0068$。绝对误差很小，为$0.003$，但相对误差是45%。参数为$p = 0.9$的二项分布向左偏斜，所以它的右尾比正态分布的尾巴更薄。在很远的尾部，正态近似给出的数量级是对的，但各位数字不对。要判断超售的风险，应计算精确的二项和。
:::

## 置信区间

该定理最重要的用途是给出样本均值的误差大小。弱大数定律说明$\overline{X}_n$接近$\mu$。中心极限定理说明了接近的程度：$\overline{X}_n - \mu$近似服从正态分布，标准差为$\frac{\sigma}{\sqrt n}$，所以
$$ \mathbb{P}\Big(|\overline{X}_n - \mu| \le 1.96 \frac{\sigma}{\sqrt n}\Big) = \mathbb{P}(|Z_n| \le 1.96) \to \Phi(1.96) - \Phi(-1.96) = 0.95 . $$
通常$\sigma$也未知。用样本标准差代替它。
$$ s_n = \sqrt{\frac{1}{n - 1} \sum_{i=1}^n (X_i - \overline{X}_n)^2} , $$
依强定律（@exr:clt-sample-sd），它几乎必然收敛于$\sigma$。量$\frac{s_n}{\sqrt n}$是**均值的标准误差**。

::: definition def:confidence-interval (置信区间)
设$\theta$为一个未知数，设$L$和$U$为由数据计算出的随机变量，具有$L \le U$。区间$[L, U]$是$\theta$的**置信区间**，置信水平为$1 - \alpha$，当且仅当$\mathbb{P}(L \le \theta \le U) \ge 1 - \alpha$成立。一列区间$[L_n, U_n]$具有渐近水平$1 - \alpha$，当且仅当$\mathbb{P}(L_n \le \theta \le U_n) \to 1 - \alpha$成立。
:::

::: lean def:confidence-interval
:::

对于具有有限方差的独立同分布数据，区间
$$ \overline{X}_n \pm 1.96 \, \frac{s_n}{\sqrt n} $$ {#eq:clt-interval}
具有渐近水平$0.95$。用$\sigma$代替$s_n$，就是上面的计算。从$\sigma$换成$s_n$，是@prop:clt-affine的一个版本，其中的因子$\frac{\sigma}{s_n}$是随机的。这就是斯卢茨基定理，P3卷给出了证明。对于其他水平，把$1.96$换成满足$\Phi(z) = 1 - \frac\alpha2$的数$z$，例如90%时取$z = 1.645$，99%时取$z = 2.576$。

概率在于过程，而不在于一个区间。数据到来之前，区间是随机的，它以概率$0.95$包含$\mu$。数据到来之后，区间是固定的，它要么包含$\mu$，要么不包含。@fig:clt-confidence-interval展示了该过程的50次重复。

::: figure fig:clt-confidence-interval {fig=p1-confidence-interval width=1}
公平骰子均值的五十个95%置信区间。每个区间由50次投掷、按@eq:clt-interval算出。竖线是真实均值$3.5$。有三个区间（第21、28和29轮，用强调色标出）没有包含它；期望的个数是$2.5$。
:::

兰兰函数`Coverage`的`examples/P1/galton`重复该过程多次，并统计包含$\mu$的区间数量。

```go file=examples/P1/galton/galton.go region=interval
hits := 0
for r := 0; r < runs; r++ {
    sum, sumsq := 0.0, 0.0
    for i := 0; i < n; i++ {
        x := draw(rng)
        sum += x
        sumsq += x * x
    }
    mean := sum / float64(n)
    s := math.Sqrt((sumsq - float64(n)*mean*mean) / float64(n-1))
    if math.Abs(mean-mu) <= 1.96*s/math.Sqrt(float64(n)) {
        hits++
    }
}
return float64(hits) / float64(runs)
```

这个测验抽取均值为1的指数分布数据（一种偏斜很强的分布），对每个$n$构造10000个区间。覆盖率为：$n = 5$时是$0.813$，$n = 30$时是$0.919$，$n = 1000$时是$0.948$。水平$0.95$只在极限中成立，而对于偏斜的分布，这个极限来得很慢。

::: example ex:clt-poll (这项调查，第三次了)
对于@ex:lln-poll中的调查，样本比例$\hat p$的标准差是$\sqrt{p(1 - p)/n} \le \frac{1}{2\sqrt n}$。当$1.96 \cdot \frac{1}{2\sqrt n} \le 0.03$时，误差至多为3个百分点，概率约为95%，也就是
$$ n \ge \Big(\frac{1.96}{0.06}\Big)^2 = 1067.1 . $$
所以1068人就足够了，而根据霍夫丁不等式（@ex:lln-poll-hoeffding）为2050人，切比雪夫不等式为5556人。这是实际民意调查的规模。代价是，保证现在是近似的：它是一个极限，而不是一个不等式。
:::

::: example ex:clt-monte-carlo (蒙特卡洛方法的误差棒)
在@alg:monte-carlo中计算$\pi$时，每个样本$Y = 4 \cdot \mathbf{1}\{U^2 + V^2 \le 1\}$的标准差是$\sigma = 4\sqrt{\frac\pi4(1 - \frac\pi4)} \approx 1.642$。要使误差至多为$0.01$、概率约为95%，需要$1.96 \cdot \frac{1.642}{\sqrt n} \le 0.01$，所以$n \approx 103{,}600$。霍夫丁不等式只知道$Y$落在$[0, 4]$中，需要$295{,}111$个点。实际中$\sigma$是未知的，程序报告的是估计值加减$\pm 1.96$个标准误。@sec:lln-monte-carlo中表格的最后一列就是这个标准误。
:::

::: pitfall pit:clt-approximate-coverage (水平只是近似的)
对固定的$n$，区间@eq:clt-interval不包含$\mu$的概率是$0.95$。对于来自偏斜分布的小样本，它漏掉的次数要多得多，`Coverage`的测验显示了这一点。对于重尾分布，样本中可能根本没有大值，这时$s_n$远小于$\sigma$。方差为无穷大时，区间没有意义。此外，定理要求观测值独立：如果数据正相关，真实误差比$\frac{s_n}{\sqrt n}$大，区间就太短了。
:::

::: check chk:clt-uses
1. 用正态近似计算投掷公平硬币100次、正面至多出现40次的概率，分别作连续性校正和不作连续性校正。
2. 400个测量值的样本均值为$12.3$，标准差为$2.0$。求总体均值的95%置信区间。
3. 一个调查需要询问多少人，才能使误差最多为1个百分点，且概率约为95%？
:::
