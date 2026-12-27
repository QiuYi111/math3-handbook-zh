---
title: 停时
---

玩家必须在时刻$n$根据她在时刻$n$所知道的信息，决定是否停止。“首次财富达到$5$时停止”就是这样的规则。“在最高财富时停止”则不是。

::: definition def:mart-stopping-time (停时)
**停时**（关于$(\mathcal{F}_n)$）是一个映射$\tau \colon \Omega \to \{0, 1, 2, \ldots\} \cup \{\infty\}$，使得对每个$n \ge 0$有$\{\tau = n\} \in \mathcal{F}_n$。
:::

等价条件是，对每个$n$有$\{\tau \le n\} \in \mathcal{F}_n$，因为$\{\tau \le n\} = \bigcup_{k \le n} \{\tau = k\}$。于是$\{\tau \ge n\} = \{\tau \le n - 1\}^c \in \mathcal{F}_{n-1}$：玩家在第$n$轮是否仍在游戏中，在第$n$轮开始前就知道。

主要的例子是击中时间。设$(X_n)$是适应过程，设$B$是Borel集，并设$\tau_B = \min\{n \ge 0 : X_n \in B\}$，其中$\min \emptyset = \infty$。则
$$ \{\tau_B = n\} = \{X_0 \notin B\} \cap \cdots \cap \{X_{n-1} \notin B\} \cap \{X_n \in B\} \in \mathcal{F}_n , $$
所以$\tau_B$是停时。常数也是停时。随机游走取到最大值的时间$\nu \le 60$不是停时，因为$\{\nu = n\}$依赖于时刻$n$之后的步。

## 在停时处的过去

事件$A$在时刻$\tau$已知：在每个$\{\tau = n\}$上，它在时刻$n$已知。

::: definition def:mart-past-at-stopping (停时的σ-代数)
对于停时$\tau$，关于$\tau$的**过去σ-代数**是
$$ \mathcal{F}_\tau = \big\{ A \in \mathcal{F} : A \cap \{\tau = n\} \in \mathcal{F}_n \text{ for each } n \ge 0 \big\} . $$
对于适应过程$(X_n)$，变量$X_\tau$在$\{\tau < \infty\}$上取$X_{\tau(\omega)}(\omega)$。**停过程**是$X^\tau_n = X_{\tau \wedge n}$，其中$\tau \wedge n = \min(\tau, n)$。
:::

::: proposition prop:mart-stopping-rules (停时的规则)
设$\tau$和$\sigma$是停时，且$(X_n)$是适应过程。

1. $\tau \wedge \sigma$和$\tau \vee \sigma = \max(\tau, \sigma)$是停时。
2. $\mathcal{F}_\tau$是一个σ-代数，且$\tau$是$\mathcal{F}_\tau$-可测的。如果$\tau = m$是常数，则$\mathcal{F}_\tau = \mathcal{F}_m$。
3. 如果 $\tau \le \sigma$，那么 $\mathcal{F}_\tau \subseteq \mathcal{F}_\sigma$。
4. 如果 $\tau < \infty$，则 $X_\tau$是 $\mathcal{F}_\tau$-可测的。
:::

::: proof
1. $\{\tau \wedge \sigma \le n\} = \{\tau \le n\} \cup \{\sigma \le n\}$和$\{\tau \vee \sigma \le n\} = \{\tau \le n\} \cap \{\sigma \le n\}$在$\mathcal{F}_n$中。

2. $\Omega \in \mathcal{F}_\tau$，因为$\{\tau = n\} \in \mathcal{F}_n$。如果$A \in \mathcal{F}_\tau$，则$A^c \cap \{\tau = n\} = \{\tau = n\} \setminus (A \cap \{\tau = n\}) \in \mathcal{F}_n$。可数并集对与$\{\tau = n\}$的交集封闭。对每个$m$，$\{\tau = m\} \cap \{\tau = n\}$是$\emptyset$或$\{\tau = n\}$，所以$\{\tau = m\} \in \mathcal{F}_\tau$。如果$\tau = m$，则当$n = m$时$A \cap \{\tau = n\}$是$A$，否则是$\emptyset$。

3. 设 $A \in \mathcal{F}_\tau$。则
$$ A \cap \{\sigma = n\} = \bigcup_{k \le n} \big(A \cap \{\tau = k\}\big) \cap \{\sigma = n\} , $$
因为$\tau \le \sigma$。对$k \le n$，每个集合$A \cap \{\tau = k\}$都属于$\mathcal{F}_k \subseteq \mathcal{F}_n$，所以并集属于$\mathcal{F}_n$。

4. 对于 Borel 集$B$，$\{X_\tau \in B\} \cap \{\tau = n\} = \{X_n \in B\} \cap \{\tau = n\} \in \mathcal{F}_n$。
:::

## 停过程

停止一个过程是一种下注策略：游戏进行时每轮下注$1$，之后下注$0$。

::: proposition prop:mart-stopped (停鞅)
设$\tau$是停时，$(X_n)$是适应过程，并设$H_k = \mathbf{1}\{\tau \ge k\}$。则$H$可预测，且$X_{\tau \wedge n} = X_0 + (H \cdot X)_n$。因此，若$(X_n)$是鞅，则$(X_{\tau \wedge n})$是$(\mathcal{F}_n)$中的鞅，且对每个$n$有$\mathbb{E}[X_{\tau \wedge n}] = \mathbb{E}[X_0]$。对子鞅和超鞅也有同样结论，只是不等式分别为$\mathbb{E}[X_{\tau \wedge n}] \ge \mathbb{E}[X_0]$和$\le$。
:::

::: proof
$\{\tau \ge k\} \in \mathcal{F}_{k-1}$，所以$H$是可预测的，且$0 \le H_k \le 1$。和$\sum_{k=1}^n \mathbf{1}\{\tau \ge k\} (X_k - X_{k-1})$累加后消去中间项，得$X_{\tau \wedge n} - X_0$。现在应用@thm:mart-transform。加上常数$X_0$等于再加上一个鞅。
:::

对于公平随机游走和$\tau = \min\{n : S_n = 1\}$，停随机游走$S_{\tau \wedge n}$是鞅，其均值为$0$。它几乎必然收敛到$S_\tau = 1$。以很小概率出现的大负值使均值保持在$0$。下一节给出防止这种情况的条件。

::: check chk:mart-stopping
1. 设$\tau$是停时。$\tau + 1$是停时吗？如果$\tau \ge 1$，$\tau - 1$是停时吗？
2. 最后时刻$\max\{n \le 10 : X_n \in B\}$是停时吗？
3. 证明：对停时$\tau$和$\sigma$，有$\{\tau \le \sigma\} \in \mathcal{F}_\tau$。
:::
