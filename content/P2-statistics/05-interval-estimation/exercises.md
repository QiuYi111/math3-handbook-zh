---
title: 练习
---

::: exercise exr:cint-t-data {level=1}
给出@ex:cint-batteries中安娜的10节品牌B电池的平均寿命的95%$t$区间。将其与品牌A的$t$区间比较。如果两个这样的区间重叠，能否推出均值可能相等？
:::

::: exercise exr:cint-variance {level=1}
由品牌A的8节电池（$s_1^2 = 3.945$），给出$\sigma^2$和$\sigma$的90%区间，其中$\chi^2_{7, 0.05} = 14.067$、$\chi^2_{7, 0.95} = 2.167$。
:::

::: exercise exr:cint-wilson-eight {level=1}
一项调查发现，20名学生中有8名步行上学。给出比例的95% Wald区间和Wilson区间，并比较它们的中心。
:::

::: exercise exr:cint-sleep-99 {level=2}
对于睡眠差值，给出平均增加睡眠的99%配对区间（用$t_{9, 0.005} = 3.250$），以及99%置信下界（用$t_{9, 0.01} = 2.821$）。在这个水平上，“第二种药物能增加睡眠”的结论还成立吗？
:::

::: exercise exr:cint-pooled {level=2}
两种教学方法在两个独立的学生组中试用。第1组有$m = 12$名学生，平均进步5.2分，$s_1 = 0.8$。第2组有$n = 15$名学生，平均进步4.6分，$s_2 = 0.9$。假设两组服从方差相同的正态分布。

1. 给出$\mu_1 - \mu_2$的合并95%区间。
2. 给出 Welch 区间，并作比较。
:::

::: exercise exr:cint-welch-df {level=2}
证明 Welch 的$\nu$（@prop:cint-welch）满足$\min(m, n) - 1 \le \nu \le m + n - 2$。何时有$\nu = m + n - 2$？
:::

::: exercise exr:cint-plan {level=2}
1. 一项调查需要对比例给出95%的置信区间，半宽度为2个百分点。需要多少人？对于99%的置信区间呢？
2. 工厂希望每袋质量的均值在95%水平下落在2 g以内，过去的数据给出$\sigma \approx 15$g。它必须称多少袋？
:::

::: exercise exr:cint-zero {level=2}
新工艺生产了10个零件，没有一个失效。给出失效率$p$的95% Wald、Wilson 和 Clopper-Pearson 区间。你会报告哪一个？
:::

::: exercise exr:cint-exponential-mean {level=2}
兰兰的5个等待时间之和为6.5分钟（@ex:cint-exponential-rate），给出平均等待时间$\frac1\lambda$的95%区间，以及它的95%置信下界（用$\chi^2_{10, 0.05} = 18.307$）。
:::

::: exercise exr:cint-coverage-curves {level=2 compute=true}
使用包 `examples/P2/interval`。

1. 用`Coverage`计算 Wald、Wilson 和 Clopper-Pearson 95%区间在$n = 30$、对$p = 0.01, 0.02, \ldots, 0.99$的精确覆盖率，并画出三条曲线。
2. 对$n = 100$和$n = 1000$重复上述计算。Wald 曲线是否处处接近0.95？
3. 把 Agresti-Coull 区间作为新的`Method`加入，并将其曲线与 Wilson 的曲线比较。
:::

::: exercise exr:cint-one-sided-exact {level=3}
设$X$服从参数为$n$和$p$的二项分布。对$x < n$，令$p_U^1(x)$满足$P_p(X \le x) = \alpha$，并令$p_U^1(n) = 1$。

1. 证明：对每个$p$，$P_p(p \le p_U^1(X)) \ge 1 - \alpha$成立。
2. 证明$p_U^1(0) = 1 - \alpha^{1/n}$，并且当$\alpha = 0.05$、$n$较大时，$p_U^1(0) \approx \frac3n$。这就是“三法则”。
:::

::: exercise exr:cint-arcsine {level=3}
1. 设$\hat p$是$n$次试验中的成功比例。证明当$0 < p < 1$时，$\sqrt n\,(\arcsin\sqrt{\hat p} - \arcsin\sqrt p) \to \mathcal N(0, \frac14)$依分布成立。
2. 求 8/20 的反正弦区间，并与@exr:cint-wilson-eight的区间进行比较。
:::

::: exercise exr:cint-wald-low {level=3}
对于每一个$n$，都存在一个$p \in (0, 1)$，使得比例的95%瓦尔德区间覆盖概率低于0.95。提示：考虑事件$X = 0$。
:::

::: exercise exr:cint-predict-exponential {level=3}
设$X_1, \ldots, X_{n+1}$是相互独立同分布的指数随机变量，速率参数为$\lambda$。

1. 证明$\frac{X_{n+1}}{\bar X_n}$服从分布$F(2, 2n)$，因此它是一个枢轴量。
2. 推导$X_{n+1}$的水平为$1 - \alpha$的预测区间。
3. 对兰兰的五次等待时间（$\bar x = 1.3$）计算它，用$F_{2,10,0.025} = 5.456$和$F_{2,10,0.975} = 0.0254$。
:::

::: exercise exr:cint-neyman {level=4 source=neyman1937}
阅读 Neyman 1937年论文中定义置信区间的部分。用@def:cint-confidence-set中的记号陈述他的定义，并解释他对置信系数的理解如何与@pit:cint-probability-of-mu一致。
:::

::: exercise exr:cint-brown {level=4 source=brown2001}
Brown、Cai 和 DasGupta 说，比例 Wald 区间的覆盖率既飘忽不定又持续偏低。用@alg:cint-coverage计算$p = 0.2$时每个$n$从10到100的覆盖率。找出覆盖率最低的$n$值，并解释曲线为何振荡。
:::

::: exercise exr:cint-wilson-1927 {level=4 source=wilson1927}
Wilson 1927年的笔记用对$p$解不等式来替代把$\hat p$代入标准误。按照他的论证，用他的记号推出@prop:cint-wilson-solves，并说明他区间的中心与他标题中提到的“继承法则”有何关系。
:::

## 讨论

- 一家报纸写道：“这项民意调查的误差范围是3个百分点，所以真实支持率在47%到53%之间。”这句话哪些地方正确？缺少了什么？
- Clopper-Pearson 区间的覆盖率从不低于95%，而 Wilson 区间的覆盖率有时会低于这个值。在医疗器械中你会用哪一个？在意见调查中呢？
- 一项研究报告了20个95%区间，其中一个不含零。你该如何解读？
