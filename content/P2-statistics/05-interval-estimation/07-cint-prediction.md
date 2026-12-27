---
title: 预测与样本量
---

置信区间是关于参数的。考虑第二种药物的患者关心的是对一个人的收益，那是一个新的随机变量。本节先给出新观测值的区间，再把区间的宽度转化为确定研究样本量的规则。

::: definition def:cint-prediction-interval (预测区间)
设 $X_1, \ldots, X_n, X_{n+1}$ 独立同分布，分布为 $P_\theta$，其中 $X_{n+1}$ 是我们尚未看到的未来值。水平为 $1 - \alpha$ 的**预测区间**是由 $X_1, \ldots, X_n$ 算出的随机区间 $[L, U]$，满足
$$ P_\theta(L \le X_{n+1} \le U) \ge 1 - \alpha \quad \text{for every } \theta . $$
:::

::: lean def:cint-prediction-interval
:::

$[L, U]$ 和 $X_{n+1}$ 都是随机的。概率包含两种误差来源：对分布估计的误差，以及新值围绕其均值的离散。

::: proposition prop:cint-prediction (正态预测区间)
对于来自 $\mathcal N(\mu, \sigma^2)$ 的独立同分布样本，若 $n \ge 2$，则
$$ \bar X_n \pm t_{n-1, \alpha/2} \, S_n \sqrt{1 + \frac1n} $$
是 $X_{n+1}$ 的预测区间，其水平恰好为 $1 - \alpha$。
:::

::: proof
新值 $X_{n+1}$ 与 $(\bar X_n, S_n^2)$ 独立，且 $\bar X_n$ 与 $S_n^2$ 独立（@thm:sdist-normal-sample）。所以 $X_{n+1} - \bar X_n$ 服从正态分布，均值为 0，方差为 $\sigma^2 (1 + \frac1n)$，且与 $\frac{(n-1)S_n^2}{\sigma^2} \sim \chi^2(n - 1)$ 独立。由 @def:sdist-t，
$$ \frac{X_{n+1} - \bar X_n}{S_n \sqrt{1 + 1/n}} \sim t(n - 1) , $$
对所有的 $\mu$ 和 $\sigma$ 都成立。事件 $|\,\cdot\,| \le t_{n-1,\alpha/2}$ 就是命题中的事件，其概率为 $1 - \alpha$。
:::

::: lean prop:cint-prediction
:::

::: example ex:cint-sleep-prediction (一位新患者)
对于睡眠差值，$\bar x = 1.58$，$s = 1.230$，$t_{9,0.025} = 2.262$。新患者的增益的 95% 预测区间为
$$ 1.58 \pm 2.262 \cdot 1.230 \cdot \sqrt{1.1} = 1.58 \pm 2.918 = [-1.34, 4.50] \text{ hours} . $$
均值增益的置信区间是 $[0.70, 2.46]$。均值增益肯定是正的，但单个患者用第二种药后可能睡得更少。
:::

随着 $n$ 增大，$\mu$ 的置信区间收缩到点 $\mu$，而预测区间趋于 $\mu \pm z_{\alpha/2} \sigma$，即单个观测值分布的中心部分（@fig:cint-prediction）。更多数据让我们更了解该分布，但无法让一个新的观测值变得不那么随机。

::: figure fig:cint-prediction {fig=p2-cint-prediction width=1}
95% 置信区间的半宽 $t_{n-1,0.025} \frac{\sigma}{\sqrt n}$（实线）和预测区间的半宽 $t_{n-1,0.025} \, \sigma \sqrt{1 + \frac1n}$（深色）随 $n$ 的变化，以 $\sigma$ 为单位，其中 $S_n$ 换成 $\sigma$。前者趋于 0，后者趋于 $z_{0.025} = 1.96$（虚线）。
:::

::: pitfall pit:cint-prediction-normality (预测区间依赖分布的形状)
中心极限定理使大样本下非正态分布的 $t$ 区间仍然可用，但它救不了预测区间。该区间针对的是单个值 $X_{n+1}$，其分布不会随 $n$ 增大而变成正态。对于偏态分布（如等待时间），正态区间在两侧分配相同的误差，而真正的遗漏几乎全在一侧。应改用拟合模型的分位数，或样本的次序统计量，来代替 $\pm t S$。
:::

## 样本量

在研究开始前，我们可以选择 $n$，使区间的半宽为选定的 $E$。S22 把这个半宽称为误差范围。

::: proposition prop:cint-sample-size (给定宽度所需的样本量)
1. 对于 $\sigma$ 已知的正态均值，区间 $\bar X_n \pm z_{\alpha/2} \frac{\sigma}{\sqrt n}$ 的半宽不超过 $E$ 当且仅当 $n \ge \bigl( \frac{z_{\alpha/2} \sigma}{E} \bigr)^2$。
2. 对于比例，如果 $n \ge \bigl( \frac{z_{\alpha/2}}{2E} \bigr)^2$，则无论 $\hat p$ 取何值，Wald 区间的半宽都不超过 $E$。
:::

::: proof
第1部分是不等式 $z_{\alpha/2} \frac{\sigma}{\sqrt n} \le E$ 解出 $n$ 所得。第2部分中，对每个 $\hat p \in [0, 1]$ 都有 $\hat p(1 - \hat p) \le \frac14$，在 $\frac12$ 处取等号，所以半宽不超过 $\frac{z_{\alpha/2}}{2\sqrt n}$，于是第1部分取 $\sigma = \frac12$ 即可适用。
:::

::: lean prop:cint-sample-size
:::

::: example ex:cint-poll (一项民意调查和一次电池测试)
一项民意调查希望 95% 误差范围为 3 个百分点。第2部分给出 $n \ge \bigl(\frac{1.96}{0.06}\bigr)^2 = 1067.1$，即 1068 人。这就是许多民意调查访问约一千人的原因。把误差范围减半到 1.5 个百分点，需要四倍的人数，即 4269 人。

Ana 希望把品牌 B 的平均寿命的误差控制在半小时以内。她的第一个样本显示 $\sigma \approx 1.3$ 小时，但小样本的估计可能偏低，所以她按 $\sigma = 2$ 来规划。第1部分给出 $n \ge \bigl(\frac{1.96 \cdot 2}{0.5}\bigr)^2 = 61.5$，即 62 节电池。由于 $\sigma$ 未知，她将使用 $t$ 区间。当 $n$ 接近 64 时，$t_{n-1, 0.025}$ 约为 2.00，且 $\bigl(\frac{2.00 \cdot 2}{0.5}\bigr)^2 = 64$，所以她取 64 节电池。
:::

规则 $n \propto \frac{1}{E^2}$ 是样本量的要点：每多一位精度，所需的数据量就增加到一百倍。民意调查的误差范围只涵盖抽样的随机误差。拒绝回答的人，或漏掉部分人群的名单，会造成任何样本量都无法消除的误差。

::: check chk:cint-prediction
1. 一个容量为 25 的正态样本有 $\bar x = 50$ 和 $s = 4$。给出 $\mu$ 的 95% 置信区间，以及新值的 95% 预测区间，其中 $t_{24, 0.025} = 2.064$。
2. 掷多少次硬币，才能使 $p$ 的 95% 置信区间的半宽不超过 0.01？
3. 在 @prop:cint-sample-size 的第1部分中，如果 $\sigma$ 和 $E$ 都加倍，$n$ 如何变化？
:::
