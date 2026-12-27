---
title: 练习
---

::: exercise exr:dcsn-half {level=1}
计算比例 $\frac12$ 的常数估计值 $p$ 在平方损失下的风险。对于哪个 $p$，其风险小于 $X/n$ 的风险？
:::

::: exercise exr:dcsn-weighted {level=1}
设$X$服从二项分布，有$n$次试验，成功概率为$p \in (0, 1)$，设$A = [0, 1]$，损失为$\frac{(p - a)^2}{p(1 - p)}$。证明$X/n$是在均匀先验下的贝叶斯决策规则。分别处理$X = 0$和$X = n$。
:::

::: exercise exr:dcsn-plus-one {level=1}
设$X$服从分布$N(\theta, 1)$。对平方损失，找出一个比$X + 1$更好的规则，并比较两者的风险。
:::

::: exercise exr:dcsn-risk-set {level=1}
在三个点上，画出由两个概率分布$(\frac12, \frac12, 0)$和$(0, \frac12, \frac12)$以及损失$0$或$1$得到的风险集。求博弈的值、一个极小极大规则和一个最不利先验。
:::

::: exercise exr:dcsn-weighted-minimax {level=2}
证明$X/n$在@exr:dcsn-weighted中是极小极大规则。
:::

::: exercise exr:dcsn-constant-risk {level=2}
证明：风险为常数的容许规则是极小极大规则。
:::

::: exercise exr:dcsn-uniform-prior {level=2}
计算在平方损失和$p$上的均匀先验下，$X/n$与极小极大规则$\delta_n$的贝叶斯风险。证明$X/n$当且仅当$n \ge 20$时风险更小。对于这个先验，哪个规则最好？
:::

::: exercise exr:dcsn-linex {level=2}
设$X$服从分布$N(\theta, 1)$，损失取$e^{a - \theta} - (a - \theta) - 1$。证明$X - \frac12$是关于勒贝格测度的广义贝叶斯规则，其风险为$0.5$。计算$X$的风险。$X$是容许的吗？
:::

::: exercise exr:dcsn-affine {level=2}
设$X$服从分布$N(\theta, 1)$。证明：当$a > 1$或$a < 0$时，对平方损失而言$aX + b$不是容许的。当$a < 0$时，与常数估计比较。
:::

::: exercise exr:dcsn-quantile {level=2}
设 $0 < \alpha < 1$，实参数的损失在 $\theta \ge a$ 时为 $\alpha (\theta - a)$，在 $\theta < a$ 时为 $(1 - \alpha)(a - \theta)$。证明：若后验分布有均值，则它的每个 $\alpha$-分位数都使后验损失达到最小。
:::

::: exercise exr:dcsn-common-mean {level=3}
设$X$服从分布$N(\theta, \mathbf{1}_d)$，具有$d \ge 4$，设$\bar X$为坐标平均值，且设$Y = X - \bar X \mathbf{1}$。证明$\bar X \mathbf{1} + \big( 1 - \frac{d - 3}{\lvert Y \rvert^2} \big) Y$的风险为$d - (d - 3)^2 E_\theta \lvert Y \rvert^{-2} < d$。提示：将$\mathbf{1}$旋转至坐标轴上。
:::

::: exercise exr:dcsn-exponential {level=3}
设 $X_i = \theta + \varepsilon_i$，其中 $\varepsilon_i$相互独立，具有密度 $e^{-t}$，$t > 0$。求皮特曼估计量及其风险，并与 $\bar X - 1$比较。
:::

::: exercise exr:dcsn-not-closed {level=3}
找出一个有两个参数的决策问题，它既没有极小极大规则，也没有容许规则。提示：取行动集为$(0, 1]$，且数据不提供任何信息。
:::

::: exercise exr:dcsn-plane {level=4 source=brown1971a}
设$X$具有分布$N(\theta, \mathbf{1}_2)$，且满足$\theta \in \mathbb{R}^2$。利用@thm:dcsn-blyth证明$X$对平方损失是可接受的。

1. 设$\pi$的密度为$h^2$，其中$h \ge 0$是利普希茨函数，且在某个圆盘外满足$0$，设$m(x) = \int \varphi(x - \theta) h(\theta)^2 \, d\theta$，其密度为$\varphi$，属于$N(0, \mathbf{1}_2)$。证明$r(\pi, X) - r(\pi) = \int \lvert \nabla m \rvert^2/m \, dx \le 4 \int \lvert \nabla h \rvert^2 \, d\theta$。
2. 使用$h_j(\theta) = 1$代替$\lvert \theta \rvert \le 1$，使用$1 - \frac{\ln \lvert \theta \rvert}{\ln j}$代替$1 \le \lvert \theta \rvert \le j$，其他地方使用$0$。
:::

::: exercise exr:dcsn-three-points {level=2 compute=true}
设$X$服从分布$N(\theta, 1)$，且$\lvert \theta \rvert \le 1.5$。用包`examples/P7/risk`求一个先验，它在$0$处的质量为$w$，在$\pm 1.5$处的质量为$\frac{1 - w}{2}$，使其贝叶斯规则在$0$和$1.5$处的风险相等。在网格上检验风险处处不超过该值。由此能得出什么结论？
:::

::: exercise exr:dcsn-lean {level=2 lean=true}
在Lean中证明：当$\Theta$有限时，风险为常数的贝叶斯规则是极小极大规则。这里`R t d`是规则`d`在`t`处的风险，`p`是先验。有用的名称有`le_ciSup`和`Finset.sum_le_sum`。

```lean
example {Θ D : Type*} [Fintype Θ] [Nonempty Θ] (R : Θ → D → ℝ) (p : Θ → ℝ)
    (hp : ∀ t, 0 ≤ p t) (hsum : ∑ t, p t = 1) (d : D) (c : ℝ) (hc : ∀ t, R t d = c)
    (hd : ∀ e, ∑ t, p t * R t d ≤ ∑ t, p t * R t e) (e : D) :
    ⨆ t, R t d ≤ ⨆ t, R t e := by
  sorry
```
:::

## 讨论

- **和同学讨论。** 结合@fig:dcsn-risk-set说明为什么极小极大规则可能需要随机抽取。
- **讨论。** 一家医院有 $20$ 个科室，每个科室有一个错误率。如果把这些错误率向共同的平均值收缩，谁会受益，谁会受损？
- **项目。** 取某联赛各队打完五场比赛后的成绩，按@ex:dcsn-players加以收缩，再与赛季末的成绩比较。
