---
title: 链接：期望的极限
---

P1 使用了多个期望的极限，并且仅对离散变量证明了其中一些。本节利用本章的定理一般性地证明了它们。后续章节不受此内容影响。

## 期望的收敛定理 {#sec:mct-probability link=P1}

### P1语言中的三个定理

P1 的期望（@def:expectation-general）是概率空间$(\Omega, \mathcal{F}, \mathbb{P})$上的积分，所以本章定理在$\mu = \mathbb{P}$时适用。设$X_1, X_2, \dots$和$X$是随机变量，且$X_n \to X$几乎必然成立。

- 若$0 \le X_1 \le X_2 \le \cdots$，则$\mathbb{E}[X_n] \to \mathbb{E}[X]$，取值为$[0, \infty]$（@thm:mct-monotone）。
- 若$X_n \ge 0$，则$\mathbb{E}[X] \le \liminf_n \mathbb{E}[X_n]$（@thm:mct-fatou）。
- 若$|X_n| \le Y$且$\mathbb{E}[Y] < \infty$，则$\mathbb{E}[X_n] \to \mathbb{E}[X]$（@thm:mct-dominated）。

由于$\mathbb{P}(\Omega) = 1$，常数可积。所以有界变量无需更多条件：若对所有$n$有$|X_n| \le c$，则$\mathbb{E}[X_n] \to \mathbb{E}[X]$（@cor:mct-bounded）。而 Vitali 定理（@thm:mct-vitali）对空间不加任何条件。例如，若对所有$n$有$\mathbb{E}[X_n^2] \le C$，则$X_n$一致可积，且$\mathbb{E}[X_n] \to \mathbb{E}[X]$。

### 尾数公式

设随机变量$N$取值于$\{0, 1, 2, \dots\}$。每个值$k$就是满足$i \le k$的$i \ge 1$的个数。所以$N = \sum_{i \ge 1} \mathbf{1}_{\{N \ge i\}}$，而由@prop:mct-series一行即可得@prop:tail-formula的第一部分：
$$ \mathbb{E}[N] = \sum_{i=1}^{\infty} \mathbb{P}(N \ge i) . $$

### Wald恒等式的一般形式

P1 对离散项证明了 Wald 恒等式（@thm:wald-identity），并陈述了 Wald 关于停时的版本。下面给出两者的证明，对项的分布不加任何条件。

::: example ex:mct-wald
设$X_1, X_2, \dots$与一个分布独立，且$\mathbb{E}[|X_1|] < \infty$具有均值$m = \mathbb{E}[X_1]$。设$N$在$\{0, 1, 2, \dots\}$中取值，其概率为$\mathbb{E}[N] < \infty$。假设对每个$i$，事件$\{N \ge i\}$与$X_i$相互独立。这成立当$N$与序列相互独立，也成立当$N$是停时，因为此时$\{N \ge i\}$由$X_1, \dots, X_{i-1}$决定。让
$$ S = X_1 + \cdots + X_N = \sum_{i=1}^{\infty} X_i \mathbf{1}_{\{N \ge i\}} . $$
对于每一个$\omega$，所有位于第一项之后的$N(\omega)$均为零。先取绝对值。令$T = \sum_i |X_i| \mathbf{1}_{\{N \ge i\}}$。由@prop:mct-series，独立性（@thm:expectation-product-independent）及尾部公式，
$$ \mathbb{E}[T] = \sum_{i=1}^{\infty} \mathbb{E}[|X_i|] \, \mathbb{P}(N \ge i) = \mathbb{E}[|X_1|] \, \mathbb{E}[N] < \infty . $$
所以$T$是部分和$\sum_{i \le n} X_i \mathbf{1}_{\{N \ge i\}}$的可积包络，这些部分和趋近于$S$。由@thm:mct-dominated，或直接由@cor:mct-series-signed，
$$ \mathbb{E}[S] = \sum_{i=1}^{\infty} \mathbb{E}[X_i] \, \mathbb{P}(N \ge i) = m \, \mathbb{E}[N] . $$
:::

这就完成了证明：P1留给@exr:ce-wald-proof的任务，无需对$N$设定界，也无需对$X_i$设定符号条件。

### 离散条件下的塔式规则

@thm:wald-identity的证明也使用了塔式法则（@thm:tower-rule），适用于离散的$N$以及不一定为离散的和$S$。对于广义积分而言，这又多了一个级数。设$N$取值于$n$，概率为$\mathbb{P}(N = n) > 0$，且设$\mathbb{E}[|S|] < \infty$。事件$\{N = n\}$互不相交，其并集为$\Omega$，因此$S = \sum_n S \mathbf{1}_{\{N = n\}}$，且$\sum_n \mathbb{E}[|S| \mathbf{1}_{\{N = n\}}] = \mathbb{E}[|S|] < \infty$。由@cor:mct-series-signed，
$$ \mathbb{E}[S] = \sum_n \mathbb{E}[S \mathbf{1}_{\{N = n\}}] = \sum_n \mathbb{E}[S \mid N = n] \, \mathbb{P}(N = n) , $$
其中$\mathbb{E}[S \mid N = n] = \mathbb{E}[S \mathbf{1}_{\{N = n\}}] / \mathbb{P}(N = n)$。这是塔式法则。

::: check chk:mct-link-p1
1. 设 $X_n = X \mathbf{1}_{\{|X| \le n\}}$为一个可积的 $X$。哪个定理给出 $\mathbb{E}[X_n] \to \mathbb{E}[X]$？
2. 掷一枚公平的骰子，直到首次出现点数6为止。使用@ex:mct-wald求出每次点数之和的期望值。
3. 在P1的反例中，$N$读取$X_2$来决定在$X_1$之后是否停止，为什么它不满足@ex:mct-wald的条件？
:::
