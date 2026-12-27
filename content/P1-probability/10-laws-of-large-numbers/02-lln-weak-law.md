---
title: 弱大数定律
---

一家工厂装大米袋。每袋重量是随机的，平均值为$\mu$，标准差为4克。一名检验员称100袋的重量，并计算它们的平均重量。这个平均值可能偏离$\mu$多远？100袋重量的平均值也是随机的。它的期望值是$\mu$，波动却远小于一袋的重量：不同袋子的误差会部分相互抵消。本节测量平均值的波动，并证明它趋于0。

## 独立同分布变量的均值

本章大部分内容讨论一个同分布的独立随机变量序列$X_1, X_2, \ldots$（@def:independent-random-variables）。我们说$X_i$是 i.i.d.，这是“独立同分布”的英文缩写。可以把$X_i$看作同一个实验第$i$次试验的结果，每次试验条件相同。我们记
$$ S_n = X_1 + X_2 + \cdots + X_n , \qquad \overline{X}_n = \frac{S_n}{n} . $$
**样本均值** $\overline{X}_n$是前$n$个结果的平均值。若$\mathbb{E}[X_1^2] < \infty$，令$\mu = \mathbb{E}[X_1]$和$\sigma^2 = \operatorname{Var}(X_1)$。由期望的线性性（@thm:linearity-expectation），得$\mathbb{E}[S_n] = n\mu$。独立变量的方差相加（@thm:variance-of-sum），因此$\operatorname{Var}(S_n) = n\sigma^2$。再由方差的公式（@prop:variance-formula），得
$$ \mathbb{E}[\overline{X}_n] = \mu , \qquad \operatorname{Var}(\overline{X}_n) = \frac{n\sigma^2}{n^2} = \frac{\sigma^2}{n} . $$
样本均值的标准差是 $\frac{\sigma}{\sqrt n}$。对于大米袋，100袋重量的平均值的标准差是 $\frac{4}{10} = 0.4$克。

## 定理

::: theorem thm:weak-law (弱大数定律)
设$X_1, X_2, \ldots$为独立同分布的随机变量，且$\mathbb{E}[X_1^2] < \infty$，均值为$\mu$，方差为$\sigma^2$。那么对每个$\varepsilon > 0$和每个$n \ge 1$，
$$ \mathbb{P}\big(|\overline{X}_n - \mu| \ge \varepsilon\big) \le \frac{\sigma^2}{n \varepsilon^2} . $$
特别地，$\overline{X}_n \xrightarrow{\mathbb{P}} \mu$。
:::

::: proof
将切比雪夫不等式（@thm:chebyshev-inequality）应用于$\overline{X}_n$，其均值为$\mu$，方差为$\frac{\sigma^2}{n}$。当$n \to \infty$趋近于无穷大时，该界趋于0。
:::

::: lean thm:weak-law
:::

证明只用了两个事实：每个$X_i$的均值都是$\mu$，且$\operatorname{Var}(S_n) \le n\sigma^2$。所以当$X_i$只是两两不相关，并且均值相同、方差都不超过$\sigma^2$（@exr:lln-uncorrelated）时，同样的证明也成立。亚历山大·辛钦在1929年证明：对于独立同分布的随机变量，弱大数定律只需要有限的均值，不需要方差[@khinchin1929]。这个证明把每个$X_i$在一个随$n$增长的界限处截断，证明见@exr:lln-truncation。

对于伯努利试验，这个定理就是1713年的伯努利定理。设$X_i$在第$i$次试验成功时取1，否则取0，且$\mathbb{P}(X_i = 1) = p$。那么$\overline{X}_n$是成功的比例，$\mu = p$，$\sigma^2 = p(1 - p) \le \frac14$。所以
$$ \mathbb{P}\big(|\overline{X}_n - p| \ge \varepsilon\big) \le \frac{p(1-p)}{n\varepsilon^2} \le \frac{1}{4n\varepsilon^2} . $$
成功的比例以很大的概率接近$p$。@fig:lln-many-paths显示了40次抛硬币实验，每次抛$n$次公平硬币。大多数路径都留在该界给出的漏斗内，而漏斗的宽度像$\frac{1}{\sqrt n}$一样变窄。

::: figure fig:lln-many-paths {fig=p1-many-paths width=1}
40次抛公平硬币实验中正面比例的路径，$n$最大到2000。灰色曲线为$\frac12 \pm \frac{1}{2\sqrt{0.1\, n}}$：由弱大数定律，对每个$n$，比例落在曲线之外的概率至多为0.1。随着$n$增大，路径的散布变小，速率为$\frac{1}{\sqrt n}$。
:::

## 样本量

@thm:weak-law给出的界回答了“我需要多少次试验？”这个问题。给定误差$\varepsilon$和风险$\delta$。如果$\frac{\sigma^2}{n\varepsilon^2} \le \delta$，那么$\overline{X}_n$与$\mu$的差距在$\varepsilon$以内的概率至少为$1 - \delta$。因此，$n \ge \frac{\sigma^2}{\delta \varepsilon^2}$次试验就足够了。

::: example ex:lln-poll (实例：民意调查)
一项民意调查随机询问$n$人是否支持某项计划。总体中支持者的比例$p$未知。要使样本中的支持比例与$p$的差距不超过3个百分点，且这个结论的概率至少为95%，$n$至少要多大？

每个人的回答都是一次伯努利试验，成功概率为$p$。我们不知道$p$，但对每个$p$都有$p(1-p) \le \frac14$。取$\varepsilon = 0.03$和$\delta = 0.05$，由该界得
$$ n \ge \frac{1}{4 \cdot 0.03^2 \cdot 0.05} = 5555.6 , $$
所以5556人就足够了。实际的民意调查通常询问1000到2000人。切比雪夫不等式较弱，而@sec:lln-exponential-bounds和第11章提供了相同保证下的更优样本量。
:::

::: example ex:lln-dice (600次掷骰子的平均值)
一枚公平骰子的均值为$\frac72$，方差为$\frac{35}{12}$。掷600次。取$\varepsilon = \frac12$，由弱大数定律得
$$ \mathbb{P}\big(|\overline{X}_{600} - 3.5| \ge 0.5\big) \le \frac{35/12}{600 \cdot 0.25} \approx 0.019 . $$
骰子点数的平均值以至少 $0.98$ 的概率落在 $(3, 4)$ 内。
:::

## 大数定律不说明什么

弱大数定律需要一个均值。第四章的柯西分布没有均值，而$n$个独立的标准柯西变量的均值仍服从标准柯西分布（@sec:exp-densities）。因此，它对每一个$n$以概率$\frac12$落在$[-1, 1]$之外，并不会收敛到任何数值（@fig:exp-cauchy）。

弱大数定律也需要独立性，或至少相关性很小。设$X_1$以概率$\frac12$分别取0或1，并且对每个$n$都有$X_n = X_1$。每个$X_n$的均值都是$\frac12$，但$\overline{X}_n = X_1$仍然只取0或1。同一个结果的重复副本不会带来新信息。

::: pitfall pit:lln-no-compensation (硬币不会“补回来”)
十次连续出现正面后，下次出现反面并不“应该发生”。每次抛掷相互独立，因此下一次出现正面的概率是$\frac12$，无论之前发生了什么。大数定律并不表示正面出现的次数$S_n$会回到$\frac{n}{2}$。事实上，$S_n - \frac{n}{2}$的标准差是$\frac{\sqrt n}{2}$，且会不断增大。分数$\frac{S_n}{n}$趋于稳定，是因为早期的偏差被一个不断增长的$n$所除，而不是因为被修正。十次额外的正面在一百万次抛掷之后会使该比例改变$10^{-5}$。
:::

::: check chk:lln-weak-law
1. 袋子重量的标准差为4克。检验员至少要称量多少个袋子，才能使平均重量与$\mu$的差距在1克以内的概率至少为0.99（用@thm:weak-law）？
2. 弱大数定律适用于独立同分布的泊松变量吗？适用于独立同分布的柯西变量吗？
3. 一个轮盘连续出现了8次红色。一位玩家说：“现在黑色更可能出现，这是大数定律。”这句话错在哪里？
:::
