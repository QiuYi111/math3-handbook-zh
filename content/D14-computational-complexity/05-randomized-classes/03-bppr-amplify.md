---
title: 较小的误差
---

为什么 $\mathrm{BPP}$ 的定义中要用数字 $\frac23$？其实用什么数都无所谓。我们把机器运行多次，取多数结果。这种**降错**把略高于一半的成功概率变成几乎确定的正确结果。

::: theorem thm:bppr-amplification (多数投票) {lean="none: Mathlib has no classes defined by coins; @exr:bppr-lean states the bound for the vote"}
设 $c, d \geq 1$ 为整数，设 $M$ 为一台多项式时间的概率型机器。假设对每个长度为 $n \geq 2$ 的输入 $x$，$M$ 对“$x \in A$”的回答出错的概率至多为 $\frac12 - n^{-c}$。那么存在一台多项式时间的概率型机器，它在每个这样的 $x$ 上出错的概率小于 $2^{-n^d}$。它把 $M$ 恰好运行 $n^{2c + d}$ 次。
:::

::: proof
*机器。* 对于 $x$，设 $n = |x| \geq 2$，它用新的硬币把 $M$ 在 $x$ 上运行 $k = n^{2c + d}$ 次，并统计接受次数。如果接受次数超过 $\frac{k}{2}$，就接受；否则拒绝。一个计数器记录运行次数，另一个记录接受次数。运行时间是 $n$ 的多项式。

*误差。* 如果第 $i$ 次运行给出错误答案，令 $X_i = 1$，否则令 $X_i = 0$。令 $S = X_1 + \dots + X_k$。如果机器出错，那么 $S \geq \frac{k}{2}$，平局时也是如此。$X_i$ 相互独立，且 $\mathbb{E}[S] \leq k \bigl( \frac12 - n^{-c} \bigr)$。所以 $S - \mathbb{E}[S] \geq k n^{-c}$。由霍夫丁不等式（@thm:hoeffding），由于所有 $X_i$ 都在 $0$ 和 $1$ 之间，
$$ \Pr[\text{error}] \leq \exp \Bigl( - \frac{2 (k n^{-c})^2}{k} \Bigr) = \exp \bigl( -2 k n^{-2c} \bigr) = e^{-2 n^d} < 2^{-n^d} . $$
:::

长度小于 $2$ 的词只有三个，机器可以把它们的答案列在一张表里。

因此在 $\mathrm{BPP}$ 的定义中，可以用 $\frac12 - n^{-c}$ 或 $2^{-n^d}$ 代替 $\frac13$，而类不变。误差 $2^{-100}$ 比计算机运行期间出故障的概率还小。

::: example ex:bppr-vote (一百零一次运行)
设一次运行的出错概率恰好为 $\frac13$。当 $101$ 次运行中至少有 $51$ 次出错时，多数投票出错：
$$ \sum_{i = 51}^{101} \binom{101}{i} \Bigl( \frac13 \Bigr)^i \Bigl( \frac23 \Bigr)^{101 - i} = 0.000272\ldots $$
霍夫丁不等式给出$\exp(-2 \cdot 101 \cdot \frac{1}{36}) = 0.00366$。这个数值大了十倍以上，但同样以指数速率下降（@fig:bppr-majority）。
:::

::: figure fig:bppr-majority {fig=d14-bppr-majority width=0.9}
当 $k$ 为奇数时，用 $k$ 次运行做多数投票的误差，假设每次运行出错的概率为 $\frac13$。纵轴为对数刻度。圆点是精确值，线是霍夫丁界 $e^{-k/18}$。
:::

精确值由这个函数用大整数的分式算出。

```go file=examples/D14/random/random.go region=vote
// VoteError is the exact probability that at least half of k independent runs are
// wrong, if each run is wrong with probability p.
func VoteError(k int, p *big.Rat) *big.Rat {
    q := new(big.Rat).Sub(big.NewRat(1, 1), p)
    sum := new(big.Rat)
    for i := (k + 1) / 2; i <= k; i++ {
        term := new(big.Rat).SetInt(new(big.Int).Binomial(int64(k), int64(i)))
        term.Mul(term, power(p, i))
        sum.Add(sum, term.Mul(term, power(q, k-i)))
    }
    return sum
}
```

对于 $\mathrm{RP}$ 不需要投票。把 $M$ 运行 $k$ 次，只要至少一次接受就接受。集合中的词被漏掉的概率至多为 $2^{-k}$，不属于集合的词永远不会被接受。同样的规则表明，在 $\mathrm{RP}$ 的定义中，可以用 $n^{-c}$ 代替 $\frac12$（@exr:bppr-weak-rp）。

对于 $\mathrm{PP}$，这个方法失效。那里的优势可以小到 $2^{-p(n)}$（其中 $p$ 是某个多项式），投票需要大约 $2^{2 p(n)}$ 次运行。

## 一个前提

用于 $\mathrm{NP}$ 的机器不需要任何特殊性质：*每台*带时钟的非确定性机器都能判定某个属于 $\mathrm{NP}$ 的集合。所以满足“$N$ 在 $x$ 步内接受 $t$”的词 $\langle N, x, 1^t \rangle$ 构成一个 $\mathrm{NP}$-完全集。对于 $\mathrm{BPP}$，这就不成立了。如果一台机器接受某个输入的概率是 $\frac12$，它就不是任何 $\mathrm{BPP}$ 集合的机器。$\frac13$ 和 $\frac23$ 之间的差距是关于机器在所有输入上的前提，而我们从机器的表格中看不出这个前提起否成立。这类问题需要单独的概念。

::: definition def:bppr-promise (前提问题) {lean="none: Mathlib has no such classes"}
一个**前提问题**是一对不相交的词集 $(Y, N)$。如果一台机器接受 $Y$ 中的词并拒绝 $N$ 中的词，就说它*解决*了这个问题。对其他的词，它可以任意行事。如果有一台多项式时间的概率型机器，它以至少 $\frac23$ 的概率接受每个 $x \in Y$，并以至多 $\frac13$ 的概率接受每个 $x \in N$，那么问题 $(Y, N)$ 属于 $\mathrm{prBPP}$。从 $(Y, N)$ 到 $(Y', N')$ 的一个*归约*是一个可在多项式时间内计算的函数 $f$，满足 $f(Y) \subseteq Y'$ 和 $f(N) \subseteq N'$。
:::

集合 $A$ 就是前提为空的 $(A, \overline{A})$ 这个前提问题。这时常规构造就行得通。

::: proposition prop:bppr-promise-complete (一个完全的前提问题) {lean="none: Mathlib has no such classes"}
设 $Y$ 是指那些满足概率机 $M$ 在 $t$ 步内以至少 $\frac23$ 概率接受 $x$ 的单词 $\langle M, x, 1^t \rangle$ 的集合，设 $N$ 为“最多 $\frac13$”情况下的相同集合。则 $(Y, N)$ 属于 $\mathrm{prBPP}$，且 $\mathrm{prBPP}$ 中的每个问题均可归约到它。
:::

证明见 @exr:bppr-promise。是否也存在一个在 $\leq_p$ 下对 $\mathrm{BPP}$ 完全的*集合*？如果 $\mathrm{BPP} = \mathrm{P}$，那么存在：$\mathrm{P}$ 中除 $\emptyset$ 和 $\{0, 1\}^*$ 之外的每个集合都是完全的。如果没有这个假设，截至 2026 年 12 月 25 日，还不知道有这样的集合。出于同样的原因，对有界误差机器运行时间的层级定理也还不知道。

::: check chk:bppr-amplify
1. 一次运行出错的概率至多为 $\frac14$。用霍夫丁不等式求出：需要多少次运行，才能使投票的误差小于 $e^{-10}$？
2. 为何定理的证明需要每次运行都使用新的硬币？
3. 设$A$是$\mathrm{BPP}$中的一个集合。如果我们把$A$看作一个承诺问题，那么集合$Y$和$N$是什么？
:::
