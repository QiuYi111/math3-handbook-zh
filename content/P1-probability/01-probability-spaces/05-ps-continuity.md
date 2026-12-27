---
title: 从下方连续和从上方连续
---

反复抛一枚公平硬币。设$A_n$为事件“前$n$次抛掷中出现正面”。其补事件“前$n$次抛掷全为反面”的概率是$2^{-n}$，因此$\mathbb{P}(A_n) = 1 - 2^{-n}$。这些事件不断扩展：$A_1 \subseteq A_2 \subseteq A_3 \subseteq \cdots$，它们的并集是事件$A$“在某次抛掷中出现正面”。$\mathbb{P}(A)$是否是$\lim_{n \to \infty} (1 - 2^{-n}) = 1$？答案是肯定的，原因在于可数可加性。

## 定理

我们称事件$A_1, A_2, \ldots$在$A_1 \subseteq A_2 \subseteq A_3 \subseteq \cdots$时递增，在$A_1 \supseteq A_2 \supseteq A_3 \supseteq \cdots$时递减。@fig:ps-cont-below和@fig:ps-cont-above展示了点在$[0, 1]$上均匀分布的两种情形，其中区间的概率等于区间的长度。@sec:ps-uniform-interval给出了这种概率的构造。

::: figure fig:ps-cont-below {fig=p1-continuity-below width=0.9}
从下方连续。递增的区间$A_n = [0, \frac{n}{n+1}]$的概率为$\frac12, \frac23, \frac34, \ldots$。它们的并集是$A = [0, 1)$，且$\mathbb{P}(A_n)$递增到$\mathbb{P}(A) = 1$。空心端点表示$1$不属于$A$。
:::

::: theorem thm:continuity-of-probability (概率的连续性)
设$(\Omega, \mathcal{F}, \mathbb{P})$为一个概率空间。

1. （从下方）若$A_1 \subseteq A_2 \subseteq \cdots$是事件且$A = \bigcup_{n=1}^{\infty} A_n$，则当$n \to \infty$时$\mathbb{P}(A_n) \to \mathbb{P}(A)$。
2. （从上方）若$A_1 \supseteq A_2 \supseteq \cdots$是事件且$A = \bigcap_{n=1}^{\infty} A_n$，则当$n \to \infty$时$\mathbb{P}(A_n) \to \mathbb{P}(A)$。
:::

::: proof
1. 我们把并集分成一些环，做法和第@thm:union-bound个定理的证明一样。令$B_1 = A_1$，$B_k = A_k \setminus A_{k-1}$（$k \ge 2$）。由于事件递增，$B_k$是在第$k$步新加入的那些结果组成的集合。这些环两两不相交：若$j < k$，则$B_j \subseteq A_j \subseteq A_{k-1}$，并且$B_k$不含$A_{k-1}$中的任何点。前$n$个环的并集是$A_n$，即$A_n = B_1 \cup \cdots \cup B_n$，这一点可对$n$作归纳证明。所以所有环的并集是$A$。由可数可加性和有限可加性得到
$$ \mathbb{P}(A) = \sum_{k=1}^{\infty} \mathbb{P}(B_k) = \lim_{n \to \infty} \sum_{k=1}^{n} \mathbb{P}(B_k) = \lim_{n \to \infty} \mathbb{P}(A_n) . $$
中间一步是将级数的和定义为它的部分和的极限。
2. 转到补事件。事件$A_n^c$递增，由德摩根定律（@prop:sets-de-morgan-families）可知，它们的并集是$\left(\bigcap_n A_n\right)^c = A^c$。由第1部分知，$\mathbb{P}(A_n^c) \to \mathbb{P}(A^c)$。由补事件规则（@thm:probability-properties）可知，这就说明$1 - \mathbb{P}(A_n) \to 1 - \mathbb{P}(A)$，所以$\mathbb{P}(A_n) \to \mathbb{P}(A)$。
:::

::: lean thm:continuity-of-probability
:::

这个名称说明了定理的含义。如果事件从内部或外部趋近于$A$，那么它们的概率趋近于$\mathbb{P}(A)$。沿着单调事件族，概率是连续函数。由单调性可知，第1部分中的数$\mathbb{P}(A_n)$递增，第2部分中的数递减，因此极限分别是上确界和下确界。

::: figure fig:ps-cont-above {fig=p1-continuity-above width=0.9}
概率的上连续性。区间$A_n$的中心是$\frac12$，长度为$\frac1n$，所以它们不断缩小。它们的交集是单个点$\frac12$，且$\mathbb{P}(A_n) = \frac1n$递减到$\mathbb{P}(\{\frac12\}) = 0$。
:::

## 例

::: example ex:ps-head-eventually (一个正面出现，几乎必然)
对于开头那枚硬币，$A_n$递增到$A$“某一次抛掷出现正面”。由从下方连续可知，$\mathbb{P}(A) = \lim (1 - 2^{-n}) = 1$。所以事件$N = A^c$“永远不出现正面”的概率为0，这正是@ex:ps-never-head用上界得到的结果。同样的证明也适用于每次抛掷都出现$\mathbb{P}(\text{head}) = p > 0$的硬币：此时$\mathbb{P}(A_n) = 1 - (1 - p)^n \to 1$。
:::

::: example ex:ps-point-zero (一个点的概率为 0。)
在@fig:ps-cont-above中，$A_n = [\frac12 - \frac{1}{2n}, \frac12 + \frac{1}{2n}]$。这些区间递减，它们的交集是$\{\frac12\}$：点$\frac12$属于每个$A_n$，而只要$\frac{1}{2n} < |x - \frac12|$，点$x \ne \frac12$就在$A_n$之外。由从上方连续可知，$\mathbb{P}(\{\frac12\}) = \lim \frac1n = 0$。
:::

::: example ex:ps-worked-limit (概率的极限)
方法的例题。反复掷一枚均匀的骰子。求六点从不出现的概率。

第一步：命名单调事件。设$C_n$为“前$n$次掷骰中没有出现六点”。则$C_1 \supseteq C_2 \supseteq \cdots$，因为前$n + 1$次没有出现六点，就推出前$n$次也没有出现六点。

第二步：确定极限事件。交集$\bigcap_n C_n$是“任何一次掷骰都没有出现六点”，正是我们要求的事件。

第三步：计算并取极限。$\mathbb{P}(C_n) = (5/6)^n$，所以概率为$\lim (5/6)^n = 0$。
:::

::: pitfall pit:ps-continuity-needs-finite (从上方连续需要总质量有限)
第2部分的证明通过补事件规则用到了$\mathbb{P}(\Omega) = 1$。对于在$\Omega$上取值为$\infty$的可数可加集函数，这个结论不成立。设$\mu(A)$为$A \subseteq \mathbb{N}$中元素的个数。这个函数是可数可加的，但$\mu(\mathbb{N}) = \infty$。集合$A_n = \{n, n + 1, n + 2, \ldots\}$递减到$\varnothing$，然而对所有的$n$都有$\mu(A_n) = \infty$，并且$\mu(\varnothing) = 0$。此外，该定理要求事件单调：对于时增时减的事件，$\mathbb{P}(A_n)$不一定收敛。
:::

事实上，只要有限可加性成立，连续性就等价于可数可加性。@exr:ps-continuity-full要求你证明这一点。所以可数可加性公理与“概率是连续的”这一说法是同一个意思，而后者通常更容易让人相信。

::: check chk:ps-continuity
1. 对于在$[0, 1]$上均匀分布的点，区间$[\frac1n, 1]$递增。它们的并集是什么？从下方连续给出什么？
2. 在无限次抛一枚均匀硬币时，设$D_n$为“前$n$次抛掷依次交替为$H, T, H, T, \ldots$”。求$\mathbb{P}(D_n)$，以及所有抛掷都交替出现且从$H$开始的概率。
3. 为什么不能对奇数$n$的$A_n = [0, \frac12]$和偶数$n$的$A_n = [\frac12, 1]$应用连续性？
:::
