---
title: 练习
---

::: exercise exr:indep-two-events {level=1}
1. 设$A$和$B$为事件，且满足$\mathbb{P}(A \cap B) = \mathbb{P}(A) \, \mathbb{P}(B)$。证明σ-代数$\sigma(A) = \{\varnothing, A, A^c, \Omega\}$和$\sigma(B)$相互独立。
2. 对于@ex:indep-xor中的事件$E_1$、$E_2$和$E_3$，证明σ-代数$\sigma(E_1)$、$\sigma(E_2)$和$\sigma(E_3)$中任意两个相互独立，但三个不相互独立。
:::

::: exercise exr:indep-xor-family {level=1}
1. 对于$k = 2$，写出四个种子对应的三个比特$Y_S$@def:indep-pairwise-family，并通过计数验证@prop:indep-xor。
2. 对于$k = 3$，求由三个互不相同、满足$Y_U = Y_S \oplus Y_T$的掩码组成的集合$\{S, T, U\}$。证明这样的集合共有$7$个。
3. 证明三个互不相同的掩码若不构成这样的集合，则对应三个相互独立的比特。
:::

::: exercise exr:indep-tail-examples {level=1}
求每个序列的尾σ-代数。

1. $X_n = c_n$，其中$c_n$为常数。
2. $X_n = X$，对一切$n$成立，其中$X$是一个随机变量。
3. $X_n = \mathbf{1}\{X > n\}$，其中随机变量$X$取值于$(0, \infty)$。

这三个序列中哪些是独立的？第3部分说明了柯尔莫哥洛夫0-1律的逆命题的什么？
:::

::: exercise exr:indep-joint-cdf {level=2}
1. 使用@thm:indep-pi-system证明实值随机变量$X$和$Y$相互独立当且仅当$\mathbb{P}(X \le x, Y \le y) = \mathbb{P}(X \le x) \, \mathbb{P}(Y \le y)$对所有$x, y \in \mathbb{R}$成立。
2. 设$(X, Y)$在$\mathbb{R}^2$上的密度为$f(x, y)$。证明$X$与$Y$相互独立，当且仅当对几乎所有的$(x, y)$有$f(x, y) = g(x) h(y)$，其中$g$和$h$分别是$X$和$Y$的密度。
3. $[0, 1]^2$上的联合分布函数$F(x, y) = \min(x, y)$是否来自一对独立的随机变量？是哪一对？
:::

::: exercise exr:indep-pairwise-variance {level=2}
取$k = 10$，并取两两独立族中$n = 1023$个比特之和$Z$。

1. 用@prop:indep-variance-pairwise计算$\mathbb{E}[Z]$和$\operatorname{Var}(Z)$。
2. 用切比雪夫不等式给出$\mathbb{P}(|Z/n - \frac12| \ge 0.1)$的上界。
3. 求$Z$的精确分布，以及第2部分中概率的精确值。将其与上界比较，也与$1023$个相互独立的公平比特对应的值比较，该值小于$10^{-9}$。
:::

::: exercise exr:indep-positive-io {level=2}
设$S_n = X_1 + \cdots + X_n$，步长$X_n = \pm 1$。

1. 证明$\{S_n > 0 \text{ for infinitely many } n\}$是一个可交换事件。
2. 说明它不是一个尾事件。提示：找出两条仅在第一步不同的步骤序列，其中一条属于该事件，另一条不属于该事件。
3. 对于公平且独立的步长，使用@prop:indep-walk-return-01求其概率。
:::

::: exercise exr:indep-limsup-tail {level=2}
设$X_1, X_2, \ldots$为实值随机变量，满足$S_n = X_1 + \cdots + X_n$。

1. 证明$\limsup_n X_n$和$\limsup_n S_n / n$是尾变量。
2. 证明$\limsup_n S_n / \sqrt{n}$是尾变量。提示：对固定的$k$，$S_k / \sqrt{n} \to 0$。
3. 证明$\limsup_n S_n$并不总是尾变量，且对于可交换σ-代数而言是可测的。
4. 对于独立同分布的$X_n$，下列哪些变量几乎必然为常数？
:::

::: exercise exr:indep-max-cut {level=2}
1. 设图$G$有$m$条边和$v$个顶点，且满足$v < 2^k$。将顶点$j$用掩码$s = j + 1$中$k$位的第$Y_S$位进行着色。证明在$2^k$个种子上，割的平均值恰好为$m / 2$。
2. 对具有$5$个顶点和$k = 3$个边的循环图进行处理。找出$8$个种子的割，计算它们的平均值，并确定最佳割。该最佳割是否为循环图的最大割？
:::

::: exercise exr:indep-radius-laws {level=2}
求对于独立系数，每种以下分布，$\sum_n X_n z^n$几乎必然的收敛半径。

1. 柯西定律，伴随密度 $\frac{1}{\pi (1 + x^2)}$。
2. $\mathbb{P}(|X_1| > t) = 1 / \log t$关于$t \ge e$的定律。
3. $\mathbb{P}(X_1 = 0) = 1 - \frac1{100}$与$\mathbb{P}(X_1 = 1) = \frac1{100}$的定律。
:::

::: exercise exr:indep-infinite-mean {level=2}
设$X_1, X_2, \ldots$是独立同分布的，服从$\mathbb{E}|X_1| = \infty$。

1. 证明对每个$K > 0$成立$\sum_n \mathbb{P}(|X_n| > Kn) = \infty$。
2. 推得$\limsup_n |X_n| / n = \infty$几乎必然成立。
3. 推得$S_n / n$以概率$1$不收敛于有限极限。提示：$X_n / n = S_n / n - \frac{n - 1}{n} \cdot S_{n-1}/(n - 1)$。
:::

::: exercise exr:indep-grouping-proof {level=3}
1. 写出@thm:indep-grouping的完整证明。详细说明类$\mathcal{P}_k$是生成$\mathcal{G}_k$的π-系统，并且对该类成立乘积法则。
2. 设$X_1, X_2, \ldots$相互独立。证明对于Borel函数$f$、$g$以及对乘积σ-代数可测的函数$h$，$f(X_1, X_2)$、$g(X_3, X_4, X_5)$和$h(X_6, X_7, \ldots)$相互独立。
3. 以一个例子说明，当σ-代数$\mathcal{F}_i$仅成对独立时，该定理不成立，即使块是不相交的。
:::

::: exercise exr:indep-kochen-stone {level=3}
设$A_1, A_2, \ldots$为事件，$N_n = \sum_{k \le n} \mathbf{1}_{A_k}$和$m_n = \mathbb{E}[N_n] \to \infty$。

1. 证明对于每个随机变量 $Z \ge 0$，有 $\mathbb{P}(Z > 0) \ge \mathbb{E}[Z]^2 / \mathbb{E}[Z^2]$ 成立，其中 $0 < \mathbb{E}[Z^2] < \infty$。提示：将 Cauchy-Schwarz 不等式应用于 $Z = Z \mathbf{1}\{Z > 0\}$。
2. 推导得 $\mathbb{P}(\limsup_n A_n) \ge \limsup_n m_n^2 / \mathbb{E}[N_n^2]$。这是 Erdős 和 Rényi 第二个引理的形式，也是 Kochen 和 Stone 引理的形式。
3. 证明第2部分包含第1部分的@thm:indep-borel-cantelli-pairwise。
:::

::: exercise exr:indep-hewitt-savage-iid {level=3}
1. 设$X_1$为一个公平比特，$X_n = 0$对于$n \ge 2$。证明$X_n$相互独立，$\{X_n = 1 \text{ for some } n\}$是可交换的，其概率为$\frac12$。@thm:indep-hewitt-savage中的哪一个假设不成立？
2. 找出使用此假设证明@thm:indep-hewitt-savage的步骤。
3. 对于独立同分布的实值步长，证明$\{|S_n| \le 1 \text{ for infinitely many } n\}$的概率为$0$或$1$。
:::

::: exercise exr:indep-longest-run-biased {level=3}
抛一枚出现正面的概率为$p \in (0, 1)$的硬币，设$L_n$为前$n$次投掷中最长的连续正面序列。证明$L_n / \log_{1/p} n \to 1$几乎必然成立。沿@prop:indep-longest-run的证明进行，将$2^{-r}$替换为$p^r$。
:::

::: exercise exr:indep-grundbegriffe {level=4 source=kolmogorov1933}
兰兰在1933年《概率论基础》一书的附录中证明了其0-1定律。阅读该附录，并用本章的语言表述他的定理。他将定理表述为关于序列函数的条件概率问题。将他的陈述与证明与使用$\mathcal{T}$和$\sigma(X_1, X_2, \ldots)$独立性的@thm:indep-kolmogorov-01的证明进行比较。然后证明：对于一个独立变量构成的级数$\sum_n X_n$，其收敛事件也满足0-1定律，正如兰兰所陈述的那样。
:::

::: exercise exr:indep-hewitt-savage-1955 {level=4 source=hewittsavage1955}
兰兰和萨维奇在1955年发表的《Cartesian products上的对称测度》一文中，介绍了0-1定律部分的内容。将该文中的证明与通过逼近方法得到的@thm:indep-hewitt-savage的证明进行比较。该论文的主要定理推广了德·菲尼蒂定理：可交换序列是独立同分布序列的混合。将其表述为比特序列的情形，并利用波利亚 urn 模型，或利用$X_n = B$中一个公平比特的$B$，说明可交换序列未必具有平凡的可交换σ-代数。
:::

::: exercise exr:indep-longest-run-compute {level=2 compute=true}
使用`LongestRunPrefixes`中的`examples/P3/zeroone`来计算$L_n$，针对$n = 10^3, 10^4, \ldots, 10^7$在十粒种子$2, \ldots, 11$上的结果，并求出差值$L_n - \log_2 n$。使用测试文件中的`newRNG`粒种子。用`MeanLongestRun`计算$n = 10^3, 10^4, 10^5$的精确均值$\mathbb{E}[L_n]$，并与$\log_2 n - \frac23$进行比较。$L_n - \log_2 n$在种子间的波动有多大？这种波动是否随$n$而增大？这说明了收敛速度$L_n / \log_2 n \to 1$的情况如何？
:::

::: exercise exr:indep-lean {level=2 lean=true}
在 Mathlib 中，`iIndep m μ`指出 σ-代数 `m n`在 `μ`下相互独立，且 `limsup m atTop`是它们的尾 σ-代数。`iIndepSet s μ`说明事件 `s n`相互独立。从尾 σ-代数与自身独立，以及无穷多个独立事件中至少有一个发生的 0-1 定律出发，证明 Kolmogorov 的 0-1 定律。

```lean
open MeasureTheory ProbabilityTheory Filter

example {Ω : Type*} {m0 : MeasurableSpace Ω} (μ : Measure Ω) [IsProbabilityMeasure μ]
    {m : ℕ → MeasurableSpace Ω} (h_le : ∀ n, m n ≤ m0) (h_indep : iIndep m μ)
    {t : Set Ω} (ht : MeasurableSet[limsup m atTop] t) :
    μ t = 0 ∨ μ t = 1 := by
  sorry

example {Ω : Type*} {m0 : MeasurableSpace Ω} (μ : Measure Ω) [IsProbabilityMeasure μ]
    {s : ℕ → Set Ω} (hs : ∀ n, MeasurableSet (s n)) (h : iIndepSet s μ) :
    μ (limsup s atTop) = 0 ∨ μ (limsup s atTop) = 1 := by
  sorry
```
:::
