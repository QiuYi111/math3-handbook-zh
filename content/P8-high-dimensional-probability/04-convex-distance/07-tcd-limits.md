---
title: 中位数掩盖了什么
---

本章的结果说明$f(X)$接近它的中位数。这些结果并未说明中位数在哪里，而且这个窗口不一定是最好的。

## 中位数在哪里？

@cor:tcd-increasing的证明需要对$M$另外给出一个界，而界$3 \sqrt n$来自对链的计数。真实大小是$M/\sqrt n \to 2$。Anatoly Vershik 和 Sergei Kerov 证明了这一点；Benjamin Logan 和 Larry Shepp 证明了下界[@vershik1977；@logan1977]。

## 窗口有多宽？

对于$n$个均匀点组成的最长递增链，我们现在有三个答案。

| 方法 | 窗口的阶数 | $n = 10^4$的区间 |
| --- | --- | --- |
| 差分有界 | $n^{1/2}$ | 平均值 $\pm 135.9$ |
| 凸距离 | $n^{1/4}$ | 中位数 $-58.1$、$+67.5$ |
| 法律本身 | $n^{1/6}$ | 从 $185$ 到 $201$ |

前两个区间各自的概率至少为$0.95$，第三个区间包含@ex:tcd-lis的样本中至少$95$%。对于第一行，改变一个点$(U_i, V_i)$会使$L_n$的变化至多为$1$。@exr:mart-mcdiarmid的第二部分适用于取值有限的变量。因此，把两个坐标都向上取整到$1/m$的倍数，并令$m \to \infty$。当$s = 135.9$时，界$2e^{-2s^2/n}$小于$0.05$。对于第二行，@eq:tcd-increasing中每个满足$M = 192$的界都小于$0.025$。

阶$n^{1/6}$是一个定理，并且它伴随着极限分布。

::: theorem thm:tcd-bdj (Baik、Deift 和 Johansson 的分布律) {lean="none: far from Mathlib; the statement is quoted"}
在$\mathbb{R}$上存在一个连续的分布函数$F$
$$ \lim_{n \to \infty} \mathbb{P}\Big( \frac{L_n - 2 \sqrt n}{n^{1/6}} \le s \Big) = F(s) \qquad \text{for each } s \in \mathbb{R} . $$ {#eq:tcd-bdj}
:::

函数$F$是Tracy-Widom分布函数。它也是具有高斯元素的随机厄米矩阵的最大特征值的极限分布。证明使用了$\mathbb{P}(L_n \le k)$的精确公式，相关内容超出本书范围[@baikdeiftjohansson1999]。

@cor:tcd-increasing的证明只用到权重为$0$或$1$，且它们的和为$f(x)$。$n$个独立比特的和也具有这样的权重，即$\alpha_i(x) = x_i$。如果这些比特为$1$，以很小的概率$p$出现，则标准差为$\sqrt{np(1 - p)}$，近似于均值的平方根。因此，仅凭这些权重无法得到更好的阶。

矩阵范数的情况类似。如果一个元素在$[-1, 1]$上均匀分布，其余元素都为$0$，那么对于每个尺寸，范数都在$[0, 1]$上均匀分布。因此，对于元素的一般分布律，@cor:tcd-matrix-norm中的窗口具有正确的阶。

::: check chk:tcd-limits
1. 为什么有界差分给出的是关于均值的结论，而凸距离给出的是关于中位数的结论？
2. 对于哪个$n$，$n^{1/4}$大于两倍的$n^{1/6}$？
:::
