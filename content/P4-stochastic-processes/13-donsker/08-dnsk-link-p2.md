---
title: 链接：Kolmogorov-Smirnov 检验
---

本节说明了P2所使用的极限法则。其余章节并不依赖于此法则。

## 经验分布函数的最大间隙 {#sec:dnsk-largest-gap link=P2}

设$U_1, \ldots, U_n$相互独立且服从$[0, 1]$上的均匀分布，经验分布函数为$F_n(t) = \frac1n \#\{i : U_i \le t\}$。对固定的$t$，数$n F_n(t)$服从二项分布。因此$\sqrt n (F_n(t) - t)$依分布收敛到$N(0, t (1 - t))$，即布朗桥在时刻$t$的分布。在多个时刻，由指示向量$\mathbf{1}\{U_i \le t_j\}$的中心极限定理（其协方差为$\min(s, t) - st$），极限是布朗桥在这些时刻的向量。如@thm:dnsk-donsker中那样，整条路径收敛（@fig:dnsk-bridge）。

函数$F_n$存在跳跃，因此不属于$C[0, 1]$。设$U_{(1)} \le \cdots \le U_{(n)}$为按顺序排列的点，设$G_n$为经过$(0, 0)$、点$(U_{(i)}, \frac{i}{n+1})$和$(1, 1)$的多边形。几乎必然地，$U_{(i)}$互不相同，于是$\lvert F_n - G_n \rvert \le \frac1n$成立。所以$G_n$具有相同的极限。

::: proposition prop:dnsk-empirical (均匀经验过程) {lean="none: the proof rests on the Donsker invariance principle, which is not in Lean yet"}
设$X$为布朗桥。则$\sqrt n (G_n(t) - t)_{0 \le t \le 1} \Rightarrow X$在$C[0, 1]$上成立。因此对于柯尔莫哥洛夫-斯米尔诺夫统计量$D_n = \sup_t \lvert F_n(t) - t \rvert$，有$\sqrt n \, D_n \Rightarrow \max_t \lvert X_t \rvert$。
:::

我们不证明第一部分@billingsley1999。通常的证明在具有跳跃的路径空间$D[0, 1]$中成立。第二部分由映射定理推出，因为$\lvert \sqrt n D_n - \max_t \sqrt n \lvert G_n(t) - t \rvert \rvert \le \frac{1}{\sqrt n}$。它也可以通过@thm:dnsk-donsker对指数步长（@exr:dnsk-exponential-ks）的证明得到。

P2 表明 $\mathbb{P}(\sqrt n \, D_n \le a)$ 趋于柯尔莫哥洛夫函数 $K(a)$（@eq:perm-kolmogorov）。因此，现在可以说明 $K$ 是什么：它是布朗桥最大绝对值的分布函数，
$$ \mathbb{P}\big(\max_{t \le 1} \lvert X_t \rvert \le a\big) = K(a) = 1 - 2 \sum_{k \ge 1} (-1)^{k-1} e^{-2 k^2 a^2} , \qquad a > 0 . $$ {#eq:dnsk-kolmogorov}
一侧的空隙更简单。由@ex:ctm-bridge可知，$\mathbb{P}(\sqrt n \sup_t (F_n(t) - t) \ge a)$的极限是$e^{-2 a^2}$。当$a$很大时，第一项$2 e^{-2 a^2}$几乎等于$1 - K(a)$，每侧有一个$e^{-2 a^2}$。

::: figure fig:dnsk-bridge {fig=p4-dnsk-bridge width=1.0 panels=2}
(a) 对模拟 $n = 1000$ 个均匀点所得的过程 $\sqrt n (F_n(t) - t)$。(b) 在 $1000$ 步网格上模拟的布朗桥。numpy 随机种子为 $17$。虚线位于 $\pm 1.358$，桥路径离开它们之间的带状区域的概率为 $0.05$。
:::

::: example ex:dnsk-quakes (大地震的发生时间)
@ex:ppp-quiet-months的地震目录记录了从 $1990$ 年到 $2019$ 年这 $30$ 年间的 $457$ 次地震。如果这些地震构成齐次泊松过程，那么在已知次数的条件下，发生时间相互独立，且在 $30$ 年区间上服从均匀分布（@prop:ppp-conditional）。将 $30$ 年缩放到 $[0, 1]$。$F_n$ 与对角线之间的最大偏差为 $D_n = 0.03028$。所以 $\sqrt n \, D_n = 0.647$，且 $1 - K(0.647) = 0.80$。该检验没有拒绝恒定速率。它考察的是记录的长期情况。它没有发现部分地震在一天内成对出现，而第 5 章发现了这一点。
:::

## 来自同一数据的参数 {#sec:dnsk-fitted link=P2}

该极限适用于在看到数据之前就已确定的分布。如果我们根据数据拟合参数，那么路径 $F_n$ 所比较的曲线会跟随它。于是该过程有另一个极限，不是布朗桥，最大间隙的极限分布也不是 $K$。用路径的语言说，这就是 @pit:perm-ks-estimated。

兰兰进行$20000$次试验，每次抽取$100$个标准正态数，随机种子为$5$。在真实均值与方差下，$\sqrt n \, D_n$在样本中的取值高于$1.358$的比例为$0.0428$。在使用样本均值和方差时，该比例为$0.00015$，且有$95$%的数值低于$0.894$。因此，基于$K$表的检验几乎不会在此处拒绝原假设。
