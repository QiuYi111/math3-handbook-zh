---
title: 链接：混合时间
---

本节是P4概率过程读者的内容。后续章节不依赖于此节。

## 谱间隙限定了混合时间 {#sec:bppr-link-mixing-time link=P4}

@sec:bppr-walks中的行走是一个马尔可夫链。它的状态是$d$-正则图$G$的$n$个顶点，转移矩阵是$P = \frac1d A$。该矩阵对称，所以均匀分布$\pi$是平稳分布，链是可逆的。P4 所称的$\lambda_*$，即$P$除第一个外其他特征值绝对值的最大值，是谱扩张$\lambda(G)/d$。令$\Delta(t)$为对所有起点，$\pi$与走$t$步后的分布之间的总变差距离的最大值。混合时间$t_{\mathrm{mix}}(\varepsilon)$是满足$\Delta(t) \leq \varepsilon$的最小$t$（@def:mixt-mixing-time）。

::: proposition prop:bppr-mixing-time (每个连通图的一个上界) {lean="none: rests on the gap lemma, which is not in Mathlib"}
设$G$是一个连通的$d$-正则图，有$n \geq 2$个顶点且至少有一个环，设$0 < \varepsilon < \frac12$。则
$$ t_{\mathrm{mix}}(\varepsilon) \leq \Bigl\lceil d n^2 \ln \frac{\sqrt n}{2 \varepsilon} \Bigr\rceil . $$
若$\lambda(G) / d \leq \sigma < 1$，则$d n^2$可用$\frac{1}{1 - \sigma}$代替。
:::

::: proof
如同@lem:bppr-converge的证明，从$u$出发走$t$步后的分布是$\frac1n \mathbf{1} + W^t f$，其中$\|W^t f\| \leq \sigma^t$。总变差距离是$W^t f$各元素绝对值之和的一半。由柯西-施瓦茨不等式，它至多为$\frac12 \sqrt n \, \sigma^t \leq \frac12 \sqrt n \, e^{-(1 - \sigma) t}$。若$t \geq \frac{1}{1 - \sigma} \ln \frac{\sqrt n}{2 \varepsilon}$，则它至多为$\varepsilon$。由@lem:bppr-walk-gap，可取$\sigma = 1 - \frac{1}{d n^2}$。
:::

对于第$30$号房间这一行，有$d = 4$和$\sigma = \frac12 \bigl( 1 + \cos \frac{\pi}{30} \bigr) = 0.99726$。取$\varepsilon = \frac14$时，第一个界是$8618$步。使用真实间隙时，第二个界是$874$步。矩阵的幂给出真实值$341$。

在具有$n$个顶点的扩张图中，混合时间是$O(\log n)$。关于谱间隙给出的下界，见@thm:mixt-spectral-bounds。

::: check chk:bppr-link-mixing
1. 图$G$有两个顶点，它们之间有一条边，每个顶点上有一个环。$t_{\mathrm{mix}}(\frac14)$是什么？
2. 为什么这个命题需要一个环？
:::
