---
title: 尾事件与柯尔莫哥洛夫的0-1定律
---

在上一节中，每个问题的答案都是$0$或$1$：正面连串出现无穷多次，其概率为$1$或$0$；且$L_n / \log_2 n$以概率$1$趋近于$1$。前几次抛掷结果改变时，这些事件都不变。本节说明，这类事件的概率总是$0$或$1$。

::: example ex:indep-change-start (改变最初的几次抛掷结果)
取一列公平抛掷，种子为$3$，并通过翻转其前$8$次抛掷中的每一次（正面变反面，反面变正面）构造第二列。在$8$之后，两列序列一致。前$n$次抛掷中正面次数之差至多为$8$，因此正面频率之差至多为$8/n$。所以，第一列序列的频率趋于$\frac12$当且仅当第二列序列的频率也如此。

对序列末端的每个问题也是如此。是否存在无限多个$10$个正面？$\sum_n X_n / n$是否收敛，对于$X_n = \pm 1$由抛掷得到的结果？最长连续正面$L_n$是否满足$L_n / \log_2 n \to 1$？每个问题对两个序列的回答都相同。像“第一次抛掷是正面吗？”或“前$100$次抛掷中的正面数量是偶数吗？”这样的问题可能会有不同的答案。
:::

@fig:indep-tail展示了两个仅在前$8$次抛掷上不同的序列，以及它们出现正面的频率。

::: figure fig:indep-tail {fig=p3-indep-tail width=1.0 panels=2}
(a) 种子为$3$的两个抛掷序列的前 $40$ 位。第二行改了前 $8$ 次抛掷，从第 $8$ 位起与第一行相同。(b) 两个序列前 $n$ 次抛掷中正面的频率，其中 $n \le 2000$。两条曲线最多相差 $8/n$，且会相交。
:::

## 尾 σ-代数

设$X_1, X_2, \ldots$为随机变量。σ-代数$\sigma(X_{n+1}, X_{n+2}, \ldots)$由不依赖于$X_1, \ldots, X_n$的事件组成。同时属于所有这些σ-代数的事件，不依赖于序列的任何有限部分。

::: definition def:indep-tail (尾 σ-代数)
序列$X_1, X_2, \ldots$的**尾σ-代数**是
$$ \mathcal{T} = \bigcap_{n \ge 1} \sigma(X_{n+1}, X_{n+2}, \ldots) . $$
$\mathcal{T}$中的事件称为**尾事件**；取值于$[-\infty, \infty]$且对$\mathcal{T}$可测的随机变量称为尾随机变量。对于σ-代数序列$\mathcal{F}_1, \mathcal{F}_2, \ldots$，其尾σ-代数为$\bigcap_n \sigma\big( \bigcup_{k > n} \mathcal{F}_k \big)$。
:::

σ-代数的交集仍是σ-代数，因此$\mathcal{T}$是一个σ-代数。以下是实值随机变量序列的尾事件和尾变量：

1. $\{\lim_n X_n \text{ exists}\}$，以及$\limsup_n X_n$和$\liminf_n X_n$。对于每一个$n$，$\limsup_k X_k = \limsup_k X_{n+k}$是$X_{n+1}, X_{n+2}, \ldots$的函数。
2. $\{\sum_n X_n \text{ converges}\}$，因为收敛性与前$n$项无关。级数的和不是尾随机变量：当$X_1$改变时，它会改变。
3. $\{\frac1n (X_1 + \cdots + X_n) \to 0\}$和$\limsup_n \frac1n (X_1 + \cdots + X_n)$。前$k$项相加得$\frac1n (X_1 + \cdots + X_k)$，其趋于$0$。
4. $\limsup_n A_n = \{A_n \text{ infinitely often}\}$，其中事件$A_n \in \sigma(X_n)$；更一般地，对固定的$r$，有$A_n \in \sigma(X_n, \ldots, X_{n + r})$。

@ex:indep-run-events中的连串事件$A_n$使用从$n$开始的窗口$[n, n + r_n - 1]$。所以$\bigcup_{k \ge n} A_k$属于$\sigma(X_n, X_{n+1}, \ldots)$，并且$\limsup_k A_k = \bigcap_n \bigcup_{k \ge n} A_k$是关于抛掷的尾事件。

## 柯尔莫哥洛夫的0-1律

下一个定理是**柯尔莫哥洛夫的0-1律**。

::: theorem thm:indep-kolmogorov-01 (柯尔莫哥洛夫的0-1律)
设$X_1, X_2, \ldots$为相互独立的随机元素。则每个尾事件$A$满足$\mathbb{P}(A) = 0$或$\mathbb{P}(A) = 1$。对于相互独立的σ-代数$\mathcal{F}_1, \mathcal{F}_2, \ldots$，其尾σ-代数也同样满足这一点。
:::

::: proof
思路是证明$\mathcal{T}$与自身独立。于是尾事件$A$满足$\mathbb{P}(A) = \mathbb{P}(A \cap A) = \mathbb{P}(A)^2$，所以$\mathbb{P}(A)$等于$0$或$1$。

1. 固定$n$。由@thm:indep-grouping取区块$\{1, \ldots, n\}$和$\{n + 1, n + 2, \ldots\}$，可知σ-代数$\mathcal{G}_n = \sigma(X_1, \ldots, X_n)$与$\sigma(X_{n+1}, X_{n+2}, \ldots)$独立。后者包含$\mathcal{T}$，所以$\mathcal{G}_n$与$\mathcal{T}$独立。
2. 并集$\mathcal{P} = \bigcup_n \mathcal{G}_n$是 π-系，因为$\mathcal{G}_n$递增：属于$\mathcal{P}$的两个事件都落在同一个$\mathcal{G}_n$中，它们的交也在其中。由步骤 1，类$\mathcal{P}$和$\mathcal{T}$相互独立。由@thm:indep-pi-system，$\sigma(\mathcal{P}) = \sigma(X_1, X_2, \ldots)$与$\mathcal{T}$相互独立。
3. $\mathcal{T} \subseteq \sigma(X_1, X_2, \ldots)$。所以每个$A \in \mathcal{T}$都与自身独立。

对于σ-代数$\mathcal{F}_k$，相同的证明成立，其中$\sigma(\mathcal{F}_1 \cup \cdots \cup \mathcal{F}_n)$为$\mathcal{G}_n$。
:::

::: proposition prop:indep-tail-constant (尾变量是常量)
设$Y$是独立序列的一个尾变量，其取值在$[-\infty, \infty]$中。则存在常数$c \in [-\infty, \infty]$，使得$Y = c$几乎必然成立。
:::

::: proof
对每个$y \in \mathbb{R}$，事件$\{Y \le y\}$是尾事件，因此$F(y) = \mathbb{P}(Y \le y)$是$0$或$1$。函数$F$是非减函数。令$c = \inf\{y \in \mathbb{R} : F(y) = 1\}$，其中$\inf \varnothing = \infty$。若$c$有限，则$F(y) = 0$对$y < c$成立，且$F(y) = 1$对$y > c$成立。因此，对每个$k$，有$\mathbb{P}(Y \le c - 1/k) = 0$和$\mathbb{P}(Y \le c + 1/k) = 1$，由连续性得$\mathbb{P}(Y < c) = 0$和$\mathbb{P}(Y \le c) = 1$。所以$Y = c$几乎必然成立。若$c = \infty$，则对每个$k$，有$\mathbb{P}(Y \le k) = 0$，且$Y = \infty$几乎必然成立。若$c = -\infty$，则对每个$k$，有$\mathbb{P}(Y \le -k) = 1$，且$Y = -\infty$几乎必然成立。
:::

对于独立序列，$\limsup_n X_n$和$\limsup_n \frac1n (X_1 + \cdots + X_n)$是常数，可能是$\pm \infty$。对于@prop:indep-longest-run的尾变量$\lim_n L_n / \log_2 n$，其中极限存在，@prop:indep-tail-constant仅说明它是常数，而引理说明它是$1$。

## 一个随机幂级数的半径

幂级数$\sum_n a_n z^n$的收敛半径为$R = 1 / \limsup_n |a_n|^{1/n}$，根据柯西与阿达马公式（收敛半径公式）。对于随机系数$X_n$，该收敛半径是序列的尾部变量，如上列表中第1项所述。因此，若$X_n$相互独立，则所有样本都给出相同的收敛半径。模拟与计算可展示出这一结果。

::: example ex:indep-radius (正态系数)
设$X_1, X_2, \ldots$为相互独立的标准正态变量。程序通过$R_N = 1 / \max_{N/2 < j \le N} |X_j|^{1/j}$估算半径，即最后一半项中的最大值。对于$N = 10^4$及二十个种子$101$到$120$，估算值介于$0.9997$与$0.9998$之间。
:::

```go file=examples/P3/zeroone/zeroone.go region=radius
best := 0.0
for j := 1; j <= nmax; j++ {
    x := math.Abs(rng.NormFloat64())
    if 2*j > nmax {
        best = max(best, math.Log(x)/float64(j)) // log |X_j|^{1/j}
    }
}
return math.Exp(-best)
```

@fig:indep-radius绘制了20个样本的估计值$R_N$。

::: figure fig:indep-radius {fig=p3-indep-radius width=0.8}
独立标准正态系数幂级数$\sum_n X_n z^n$的收敛半径估计$R_N$，按$\log_{10} N$画出，共二十个样本。当$N$较小时，各样本分散；最终它们都趋近于半径$1$。
:::

::: proposition prop:indep-radius (一个随机幂级数的半径)
设$X_1, X_2, \ldots$相互独立且同分布，且不几乎必然为$0$。设$R$为$\sum_n X_n z^n$的收敛半径。

1. 若$\mathbb{E}[\log^+ |X_1|] < \infty$，则$R = 1$几乎必然成立。
2. 若$\mathbb{E}[\log^+ |X_1|] = \infty$，则$R = 0$几乎必然成立。

这里 $\log^+ t = \max(\log t, 0)$。
:::

::: proof
对于第1部分，我们证明$\limsup_n |X_n|^{1/n} = 1$几乎必然成立。固定$\varepsilon > 0$，令$Z = \log^+ |X_1| / \varepsilon$。当$t \le n$时，$\mathbb{P}(Z > n) \le \mathbb{P}(Z > t)$，因此均值的尾部公式（@prop:fub-tail-formula，见第2章）给出
$$ \sum_{n \ge 1} \mathbb{P}\big( |X_n| > e^{\varepsilon n} \big) = \sum_{n \ge 1} \mathbb{P}(Z > n) \le \int_0^\infty \mathbb{P}(Z > t) \, dt = \mathbb{E}[Z] < \infty . $$
由第一个引理，对所有足够大的$n$，几乎必然有$|X_n| \le e^{\varepsilon n}$成立，因此$\limsup_n |X_n|^{1/n} \le e^{\varepsilon}$。对所有$k$取$\varepsilon = 1/k$：上极限至多为$1$。对于另一边，存在$\delta > 0$使得$p = \mathbb{P}(|X_1| > \delta) > 0$，因为$X_1$不是几乎必然为$0$。事件$\{|X_n| > \delta\}$相互独立，其概率之和为$\infty$。由第二个引理，对无穷多个$n$有$|X_n| > \delta$成立，且对这些$n$，有$|X_n|^{1/n} > \delta^{1/n} \to 1$。因此上极限至少为$1$。

对于第二部分，固定$K > 0$并令$Z = \log^+ |X_1| / K$。则$\mathbb{E}[Z] = \infty$。现在对$t \ge n$，有$\mathbb{P}(Z > n) \ge \mathbb{P}(Z > t)$，所以$\sum_{n \ge 0} \mathbb{P}(Z > n) \ge \int_0^\infty \mathbb{P}(Z > t) \, dt = \infty$。由第二个引理，对无穷多个$n$，几乎必然有$|X_n| > e^{K n}$。因此对每个$K$都有$\limsup_n |X_n|^{1/n} \ge e^K$，从而$R = 0$。
:::

标准正态分布具有 $\mathbb{E}[\log^+ |X_1|] \le \mathbb{E}|X_1| < \infty$，因此 $R = 1$，如模拟所示。柯西分布也给出 $R = 1$，尽管它没有均值。尾部呈 $\mathbb{P}(|X_1| > t) = 1 / \log t$ 的分布，在 $t \ge e$ 上给出 $R = 0$（@exr:indep-radius-laws）。

::: check chk:indep-tail
1. 下列哪些是序列$X_1, X_2, \ldots$的尾事件：$\{X_n > 0 \text{ for all } n\}$；$\{X_n > 0 \text{ for all large } n\}$；$\{\sup_n X_n < 1\}$；$\{\sum_n X_n^2 < \infty\}$？
2. 设对所有$n$都有$X_n = X$，其中$X$是一个随机变量。尾 σ-代数是什么？为什么这不与 0-1 律矛盾？
3. 设$A_n$为独立事件。利用0-1律，且不借助引理，证明$\mathbb{P}(A_n \text{ infinitely often})$为$0$或$1$。
:::
