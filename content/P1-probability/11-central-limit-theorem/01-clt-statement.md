---
title: 定理说明了什么
---

设$X_1, X_2, \ldots$为相互独立同分布的随机变量，其均值为$\mu$，方差为$\sigma^2$，其中$0 < \sigma^2 < \infty$，且设$S_n = X_1 + \cdots + X_n$。由线性性质以及独立随机变量和的方差规则（@thm:variance-of-sum），
$$ \mathbb{E}[S_n] = n\mu , \qquad \operatorname{Var}(S_n) = n\sigma^2 . $$
$S_n$的规律向右移动，如同$n\mu$，并像$\sigma\sqrt n$般扩散。要看到它的形状，我们必须消除这两种影响。

## 标准化的和

::: definition def:standardized-sum (标准化的和)
设 $X_1, X_2, \ldots$ 独立同分布，均值为 $\mu$，方差为 $\sigma^2 \in (0, \infty)$，并设 $S_n = X_1 + \cdots + X_n$。**标准化和**为
$$ Z_n = \frac{S_n - n\mu}{\sigma \sqrt n} = \frac{\sqrt n \, (\overline{X}_n - \mu)}{\sigma} . $$ {#eq:clt-standardized}
:::

::: lean def:standardized-sum
:::

两种形式相等，是因为 $S_n - n\mu = n(\overline{X}_n - \mu)$。由 $aX + b$ 的均值与方差的计算规则（@prop:variance-formula）可得
$$ \mathbb{E}[Z_n] = \frac{\mathbb{E}[S_n] - n\mu}{\sigma\sqrt n} = 0 , \qquad \operatorname{Var}(Z_n) = \frac{\operatorname{Var}(S_n)}{\sigma^2 n} = 1 . $$
所以每个 $Z_n$ 的均值为 0，方差为 1，与标准正态分布相同。中心极限定理说明，整个 $Z_n$ 的分布接近标准正态分布：
$$ \mathbb{P}(Z_n \le x) \to \Phi(x) \quad \text{for each real } x , $$ {#eq:clt-limit}
其中$\Phi$是标准正态分布函数（@def:standard-normal-cdf）。用第10章的语言来说，$Z_n$依分布收敛于一个标准正态变量。@sec:clt-mgf-proof在$X_1$在0附近具有矩生成函数（@thm:clt-mgf）时证明了这一点，而@sec:clt-general仅在方差有限的情况下陈述了这一结论（@thm:clt）。

条件很少。变量必须相互独立，服从同一分布，并具有有限方差。关于$X_1$的分布，其他一切都不重要：它可以是离散型或连续型，对称或偏斜。只有$\mu$和$\sigma$通过标准化进入表达式。

## 正态近似

实际应用中，我们倒过来使用 @eq:clt-limit。当 $n$ 很大时，对给定的数 $a < b$，
$$ \mathbb{P}(a < S_n \le b) = \mathbb{P}\Big(\frac{a - n\mu}{\sigma\sqrt n} < Z_n \le \frac{b - n\mu}{\sigma\sqrt n}\Big) \approx \Phi\Big(\frac{b - n\mu}{\sigma\sqrt n}\Big) - \Phi\Big(\frac{a - n\mu}{\sigma\sqrt n}\Big) . $$ {#eq:clt-approx}
这把一个关于 $n$ 个变量之和（其精确分布可能很难算）的问题，转化为求 $\Phi$ 的两个值。有三个数值值得记住：$\Phi(1) - \Phi(-1) \approx 0.683$、$\Phi(1.96) - \Phi(-1.96) \approx 0.95$ 和 $\Phi(3) - \Phi(-3) \approx 0.997$。和落在均值一个标准差以内的概率约为三分之二，落在三个标准差以内的概率几乎为 1。

::: example ex:clt-dice-600 (例题：600个骰子)
掷 600 个均匀的骰子。单个骰子的均值为 $\mu = 3.5$，方差为 $\sigma^2 = \frac{35}{12}$，所以总和的均值为 2100，标准差为 $\sqrt{600 \cdot 35/12} = \sqrt{1750} \approx 41.83$。总和至少为 2150 的概率是多少？

2150 这个值在平均数之上 $\frac{50}{41.83} \approx 1.195$ 个标准差。由 @eq:clt-approx 可知，
$$ \mathbb{P}(S_{600} \ge 2150) \approx 1 - \Phi(1.195) \approx 0.116 . $$
用反复卷积求出总和的分布，再精确计算，得到 $0.1184$。这个近似的误差约为 $0.002$，@sec:clt-uses 说明怎样把误差变得更小。

和弱大数定律比较。在 @ex:lln-dice 中，切比雪夫不等式给出 $\mathbb{P}(|S_{600} - 2100| \ge 300) \le 0.019$。数值 300 相当于 $7.17$ 个标准差，正态近似给出 $2(1 - \Phi(7.17)) \approx 7.4 \cdot 10^{-13}$。精确值为 $6.5 \cdot 10^{-13}$。切比雪夫不等式给出的界是正确的，但它比真实值大 $10^{10}$ 倍。
:::

## 形状与偏斜

@fig:clt-dice展示了骰子，其分布关于均值对称。偏态分布则需要更长时间。设$X_i$为均值为1的指数分布（@def:exponential-law），因此$\mu = \sigma = 1$。和$S_n$具有伽玛密度$\frac{x^{n-1} e^{-x}}{(n-1)!}$，当$x > 0$（@def:gamma-law）时成立，而$Z_n = \frac{S_n - n}{\sqrt n}$的密度为$\sqrt n \, g_n(n + \sqrt n z)$，其中$g_n$是该伽玛密度。@fig:clt-exponential绘制了它。$Z_n$的峰值位于$z = -\frac{1}{\sqrt n}$，在0的左侧，右尾比左尾更长。当$n$增大时，这两种缺陷会逐渐减弱，但速度很慢。

::: figure fig:clt-exponential {fig=p1-clt-exponential width=1}
均值为 1 的 $n$ 个指数随机变量之和 $Z_n$ 是标准化的，其密度（对 $n = 1, 3, 10, 50$）与标准正态密度 $\varphi$（虚线）作比较。当 $n = 1$ 时，密度在 $z = -1$ 处从 0 跳到 1。其余曲线向右偏斜，峰值在 $z = -\frac{1}{\sqrt n}$。它们与 $\varphi$ 的最大距离分别为 $0.161$、$0.070$ 和 $0.028$。
:::

第三阶矩衡量偏度。设 $Y_i = \frac{X_i - \mu}{\sigma}$，并设 $\gamma = \mathbb{E}[Y_1^3]$。则 $Z_n = \frac{1}{\sqrt n}(Y_1 + \cdots + Y_n)$。把和的立方展开。像 $Y_i Y_j Y_k$ 这样某个下标只出现一次的项，其均值为 0，因为各变量相互独立，且每个变量的均值都是 0（@thm:expectation-product-independent）。只剩下 $n$ 项 $Y_i^3$，所以
$$ \mathbb{E}[Z_n^3] = \frac{n\gamma}{n^{3/2}} = \frac{\gamma}{\sqrt n} . $$
标准正态分布的三阶矩为 0。对指数分布，$\gamma = 2$，而 $Z_n$ 的偏度为 $\frac{2}{\sqrt n}$。当 $n = 50$ 时，偏度为 $0.28$；当 $n = 10000$ 时，偏度为 $0.02$。若分布对称，即 $\gamma = 0$，则近似从一开始就比较好。@sec:clt-berry-esseen 把这一点转化为对误差的上界。

::: pitfall pit:clt-not-the-data (这个定理是关于总和的，而不是关于数据的。)
中心极限定理并没有说当数据量很大时，数据本身会变成正态分布。一个包含10000个指数型等待时间的样本，其直方图看起来仍是指数型的，而不是正态的。该定理是关于从样本中计算出的一个数值——比如总和或平均值——在重复进行整个抽样过程时的情况。它也没有说$S_n$会收敛：$S_n$的分布像$\sqrt n$一样扩散，并没有极限分布。只有标准化后的$Z_n$具有一个极限分布。
:::

::: check chk:clt-statement
1. 设$X_i$为1或0，其概率分别为$p$和$1 - p$。将$Z_n$用$S_n$、$n$和$p$表示。
2. 排队时间是独立同分布的，均值为 2 分钟，标准差为 2 分钟。近似计算 100 位顾客总等待时间超过 230 分钟的概率。
3. 为何定理需要$\sigma^2 > 0$？
:::
