---
title: 凸性
---

两个罐子里装着不同种类的硬币。我们以概率$\lambda$从第一个罐子取出一枚硬币，否则从第二个罐子取出，且不查看是从哪个罐子取的。现在，判断真实硬币与关于它的信念相比，是更容易还是更难？混合会掩盖信息，因此应该更难。

对于定律$p_1, p_2$和$\lambda \in [0, 1]$，混合$\lambda p_1 + (1 - \lambda) p_2$仍然是一个定律。例如，设$(p_1, q_1)$为硬币$0.5$和$0.9$，设$(p_2, q_2)$为硬币$0.9$和$0.5$。两种分歧均为正，即$0.737$和$0.531$。对于$\lambda = \frac12$，两种混合都是硬币$0.7$，其分歧为$0$。

::: theorem thm:mutu-jointly-convex (散度在该数对中是凸的。) {lean="none: not in Mathlib in this form"}
设$p_1, p_2, q_1, q_2$为作用于$\mathcal{X}$和$\lambda \in [0, 1]$的法则。则
$$ D(\lambda p_1 + (1 - \lambda) p_2 \,\Vert\, \lambda q_1 + (1 - \lambda) q_2) \le \lambda D(p_1 \,\Vert\, q_1) + (1 - \lambda) D(p_2 \,\Vert\, q_2) , $$ {#eq:mutu-jointly-convex}
其中$0 \cdot \infty$等于$0$。如果右边是有限的，左边也是有限的。
:::

::: proof
对于$\lambda = 0$和$\lambda = 1$，两边相等。设$0 < \lambda < 1$并固定$x$。由@lem:mutu-log-sum对数字$\lambda p_1(x)$、$(1 - \lambda) p_2(x)$和$\lambda q_1(x)$、$(1 - \lambda) q_2(x)$，左边项在$x$处至多为
$$ \lambda p_1(x) \log \frac{\lambda p_1(x)}{\lambda q_1(x)} + (1 - \lambda) p_2(x) \log \frac{(1 - \lambda) p_2(x)}{(1 - \lambda) q_2(x)} . $$
商中的因子$\lambda$和$1 - \lambda$相互抵消。对所有$x$求和。
:::

根据$q_1 = q_2 = q$，该定理说明$D(p \,\Vert\, q)$在$p$中是凸的。对于在$m$字母上的均匀分布$u$，这是$\log m - H(p)$。因此，$H$是凹的。这是第一章一个事实的第二个证明。

## 信息作为定律与信道的函数

信道输入与输出之间的互信息取决于两件事。发送方选择输入的分布$p$，而自然给出信道的分布$W$。通过@prop:mutu-forms我们可以写出
$$ I(p, W) = H(pW) - \sum_{x \in \mathcal{X}} p(x) H(W_x) $$ {#eq:mutu-ipw}
输入与输出之间的信息。

::: theorem thm:mutu-concave-convex (在法律上是凹的，在渠道上是凸的) {lean="none: not in Mathlib"}
1. 对于固定信道$W$，函数$p \mapsto I(p, W)$在$\mathcal{X}$上的分布律上是凹的。
2. 对于固定的法则 $p$，函数 $W \mapsto I(p, W)$在从 $\mathcal{X}$ 到 $\mathcal{Y}$ 的通道上是凸的。$W$ 与 $V$ 的混合是具有法则 $\lambda W_x + (1 - \lambda) V_x$ 的通道。
:::

::: proof
1. 映射$p \mapsto pW$保持混合：$(\lambda p + (1 - \lambda) r)W = \lambda pW + (1 - \lambda) rW$。熵是凹函数，如上所述，因此$p \mapsto H(pW)$是凹函数。式@eq:mutu-ipw中的和关于$p$是线性的。凹函数减去一个线性函数仍是凹函数。

2. 设 $M = \lambda W + (1 - \lambda) V$。$M$的输入与输出的联合分布为 $p(x) M_x(y)$，它是$W$和$V$的联合分布的混合。边际分布的乘积为 $p(x) (pM)(y)$。由于 $pM = \lambda pW + (1 - \lambda) pV$，它也是两个乘积的混合。因此 @thm:mutu-jointly-convex给出 $I(p, M) \le \lambda I(p, W) + (1 - \lambda) I(p, V)$。
:::

::: example ex:mutu-mixtures (两种混合物)
考虑二元对称信道和@eq:mutu-noisy-bit。

一个公平的输入比特和噪声$0.1$产生$0.531$个比特，而噪声$0.3$产生$0.119$个比特。平均值是$0.325$。与$\lambda = \frac12$的混合构成具有噪声$0.2$的信道，产生$0.278$个比特。差异即是知道使用了哪个信道的值。

现在固定噪声 $0.1$。概率为 $0.1$ 和 $0.9$ 的规律各产生 $0.211$ 位。它们的混合构成公平比特，产生 $0.531$ 位。
:::

两部分有不同的用途。发送方在$p$上寻找最大值，凹函数没有虚假峰值。第七章会找到这个最大值。有人可能仅保留数据的粗略副本，则在$W$上寻找最小值，而凸性对此有帮助。第十一章将再次涉及这一点。

## 细微的变化会稍微改变信息。

::: proposition prop:mutu-continuous (互信息是连续的) {lean="none: not in Mathlib"}
设$p_k \to p$为$\mathcal{X}$上的概率分布，$W^{(k)} \to W$为从$\mathcal{X}$到$\mathcal{Y}$的通道，且对每个$x$和$y$都收敛。则$I(p_k, W^{(k)}) \to I(p, W)$。
:::

::: proof
函数$\varphi(t) = t \log \frac1t$（其中$\varphi(0) = 0$）在$[0, 1]$上连续。只需证明在点$0$处连续。对$t > 0$，有$\ln \frac1{\sqrt t} \le \frac1{\sqrt t}$，所以$0 \le \varphi(t) \le \frac{2 \sqrt t}{\ln 2}$，且其趋于$0$。

所以熵$H(r) = \sum_y \varphi(r(y))$是有限集上概率分布$r$的连续函数。数字$(p_k W^{(k)})(y)$是有限项乘积之和，且收敛于$(pW)(y)$。因此，@eq:mutu-ipw的两部分均收敛。
:::

这也包括含有零的概率分布。散度的表现就没这么好。对$k \ge 2$，令$q_k = (\frac1k, 1 - \frac1k)$，并令$p = (\frac12, \frac12)$。则所有数$D(p \,\Vert\, q_k)$都是有限的。它们趋于$\infty$，因为$q_k$的极限含有零。而$p_k = (\frac1k, 1 - \frac1k)$与$q = (0, 1)$在每个$k$处都有$D(p_k \,\Vert\, q) = \infty$，尽管两者的极限相等。信息从这里“逃脱”了：因为联合分布从不与这样的乘积比较——该乘积在联合分布为正的地方为$0$。

::: check chk:mutu-convexity
1. 设$p_1, p_2$为概率分布，$\lambda \in (0, 1)$，且$p = \lambda p_1 + (1 - \lambda) p_2$。用@eq:mutu-mean-divergence证明$\lambda D(p_1 \,\Vert\, p) + (1 - \lambda) D(p_2 \,\Vert\, p) \le h(\lambda)$。
2. 通道$W$和$V$把比特$x$送到$x$和$1 - x$。求公平输入下的$I(p, W)$、$I(p, V)$和$I(p, \frac12 W + \frac12 V)$。
:::
