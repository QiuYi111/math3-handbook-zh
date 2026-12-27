---
title: 本章小结
---

1. 伯努利试验有两种结果：成功，概率为$p$；失败，概率为$q = 1 - p$。伯努利试验是在固定的$n$次试验中，以相同概率$p$进行的$n$次独立重复。
2. 在$n$次伯努利试验中，无论成功出现在何处，每种有$k$次成功的结果序列的概率都是$p^k q^{n-k}$。
3. 成功的次数$X$服从二项分布$\operatorname{Bin}(n, p)$：对$k = 0, \dots, n$，$P(X = k) = \binom{n}{k} p^k q^{n-k}$。系数$\binom{n}{k}$计算有$k$次成功的序列个数。
4. 根据二项式定理，这些概率是$(q + p)^n = 1$中的各项，因此它们的和为1。
5. 两个相邻条形图的比值是$\frac{P(X = k + 1)}{P(X = k)} = \frac{n - k}{k + 1} \cdot \frac{p}{q}$。条形图先上升后下降。最可能的值是$\lfloor (n + 1)p \rfloor$，当$(n + 1)p$为整数时，有两个最可能的值。
6. $\operatorname{Bin}(n, \frac{1}{2})$的图像具有对称性。$\operatorname{Bin}(n, q)$的图像与$\operatorname{Bin}(n, p)$的图像互为镜像。
7. 作为$n$个独立指标的和，$X$具有$E(X) = np$、$\operatorname{Var}(X) = np(1 - p)$和$\sigma = \sqrt{np(1 - p)}$。比例$\frac{X}{n}$的均值为$p$，标准差为$\sqrt{\frac{p(1 - p)}{n}}$，当$n$增大时，其值变小。
8. 要判断像“硬币是公平的”这样的说法，需要在该说法成立的前提下，计算出现与均值相距至少和观察结果一样远的结果的概率。若该概率很小，就有理由怀疑该说法。但它不是该说法为真的概率。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\binom{.}{.}$ | 二项式系数，具有 $k$ 次成功的序列数量 | @sec:bdi-formula |
| $\operatorname{Bin}(.)$ | 二项分布 $\operatorname{Bin}(n, p)$ | @sec:bdi-formula |
| $\lfloor . \rfloor$ | 不超过一个数的最大整数 | @sec:bdi-shape |
| $\operatorname{Var}(.)$ | 方差，此处 $np(1 - p)$ | @sec:bdi-mean |
