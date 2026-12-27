---
title: 巴苏定理
---

分布不依赖于$\theta$的统计量与充分统计量独立吗？若有界完备，则独立。

::: definition def:smod-ancillary (辅助统计量)
**辅助统计量**是取值于任意可测空间的统计量$V$，它在$P_\theta$下的分布对所有$\theta \in \Theta$都相同。
:::

::: theorem thm:smod-basu (巴苏) {lean="none: Mathlib has no sufficient statistics"}
设$T$对某模型是充分且有界完备的，且$V$是辅助统计量。则$T$与$V$在任何$P_\theta$下相互独立。
:::

::: proof
设$\kappa$为$T$的核，$D$为$V$的可测取值集，$q = P_\theta(V \in D)$，它对所有$\theta$都是同一个数。函数$g(t) = \kappa(t, \{x : V(x) \in D\}) - q$有界且可测，而@eq:smod-sufficient与$C = \mathcal{T}$给出
$$ E_\theta \, g(T) = P_\theta(V \in D) - q = 0 \qquad \text{for all } \theta . $$
所以几乎必然有$g(T) = 0$。对每个可测$C \subseteq \mathcal{T}$，我们得到
$$ P_\theta(V \in D, \, T \in C) = \int_C \kappa(t, \{V \in D\}) \, P_\theta^T(dt) = q \, P_\theta(T \in C) = P_\theta(V \in D) \, P_\theta(T \in C) . $$
:::

这是**巴苏定理**。

::: example ex:smod-basu-normal (正态样本的均值与方差)
固定$\sigma$。对来自$N(m, \sigma^2)$的样本，$m$未知时，由@thm:smod-full-rank-complete可知均值$\bar X$充分且完备。把$m$加到所有数值上时，和$\sum_i (X_i - \bar X)^2$不变，所以它是辅助统计量。由巴苏定理，它与$\bar X$独立。这对每个$\sigma$都成立，因此对所有正态规律都成立。P2用正交矩阵（@thm:sdist-normal-sample）证明了这一点。
:::

::: example ex:smod-basu-share (一个观测值的占比)
设$X_1, \ldots, X_n$是来自指数分布的样本，速率$b$未知。和$S$充分且完备。占比$V = X_1/S$在所有数值同乘一个常数时不变，所以它是辅助统计量，并与$S$独立。由$X_1 = V S$得$E X_1^2 = E V^2 \cdot E S^2$。这里$E X_1^2 = 2/b^2$，且$E S^2 = \operatorname{Var} S + (E S)^2 = n(n + 1)/b^2$。所以
$$ E \Big( \frac{X_1}{X_1 + \cdots + X_n} \Big)^2 = \frac{2}{n(n + 1)} . $$ {#eq:smod-share}
对于$n = 5$这是$\frac{1}{15}$。
:::

@fig:smod-basu把此模型与一个和并非充分的模型作比较。

::: figure fig:smod-basu {fig=p7-smod-basu width=0.9 panels=2}
总和$s = x_1 + x_2$与份额$x_1/s$，用于$400$个样本量为$2$的样本。（a）指数分布，均值为$1$：无论总和多大，份额的分散程度都相同。图中画出$396$个样本，其中$s < 6$。（b）在$(0, 1)$上取均匀分布，它属于$(0, \theta)$上的一族均匀分布：总和接近$2$时，份额必然接近$\frac12$。这里，总和不是充分统计量。
:::

## 当不存在完全统计量时

对$(\theta - \frac12, \theta + \frac12)$和$n \ge 2$上的均匀分布，$(X_{(1)}, X_{(n)})$这一对是最小充分统计量，但不是有界完全统计量，因为它的极差$R$是辅助统计量。

::: example ex:smod-range (范围说明估计的精确程度)
用中程$M = \frac12 (X_{(1)} + X_{(n)})$来估计$\theta$。$(X_{(1)}, X_{(n)})$这一对统计量的密度$n(n - 1)(x_{(n)} - x_{(1)})^{n-2}$定义在三角形$\theta - \frac12 < x_{(1)} < x_{(n)} < \theta + \frac12$上。该密度只依赖于极差，不依赖于其他量。因此给定$R = r$后，中程在区间$\theta \pm \frac{1 - r}{2}$上服从均匀分布。因此
$$ P_\theta\big( \lvert M - \theta \rvert \le 0.475 (1 - r) \mid R = r \big) = 0.95 , \qquad P_\theta( \lvert M - \theta \rvert > w ) = (1 - 2w)^n . $$ {#eq:smod-range}
第二个公式只对$0 \le w \le \frac12$成立，它忽略了极差。当$n = 5$时，它给出置信水平为$95$%的区间，其半宽为$w = 0.225$。给定极差后，半宽在$r = 0.8$时为$0.095$，在$r = 0.3$时为$0.333$。$R$的均值为$\frac{n-1}{n+1} = \frac23$，因此平均半宽为$\frac{0.475}{3} = 0.158$。

在$95$%的样本中，两种方法都正确。但$M \pm 0.225$在所有$r = 0.8$的样本中都正确；而当$r = 0.3$时，它只在$64$%的样本中正确。@fig:smod-range展示了两个这样的样本。
:::

::: figure fig:smod-range {fig=p7-smod-range width=0.85 panels=2}
两个样本量为$5$、中程为$0$的样本，其所属均匀分布族的似然函数。坐标轴上的刻度表示样本值。（a）当极差为$0.3$时，所有满足$\lvert \theta \rvert < 0.35$的$\theta$都是可能的。（b）当极差为$0.8$时，只有满足$\lvert \theta \rvert < 0.1$的取值才是可能的。
:::

::: check chk:smod-basu
1. 用 Basu 定理证明：对来自$(0, \theta)$上的均匀分布（$\theta > 0$）的样本，$X_{(n)}$与$X_{(1)}/X_{(n)}$相互独立。利用最大值是完备统计量这一点。
2. 一个常数是辅助统计量。是否存在另一个实值统计量，它与每一个统计量独立？
3. 对于$n = 5$和$r = 0.5$，$M \pm 0.225$包含$\theta$的频率是多少？
:::
