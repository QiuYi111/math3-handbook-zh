---
title: 典型词
---

该定理描述了一个随机词。现在我们考察所有符合定理所述行为的词的集合。我们给这个集合命名并进行计数。

::: definition def:aepr-typical (典型集) {lean="none: not in Mathlib"}
设$p$是$\mathcal{X}$上的分布律，$n \ge 1$且$\varepsilon > 0$。**典型集**$T_\varepsilon^n$是所有满足$p(x^n) > 0$且满足……的词$x^n \in \mathcal{X}^n$的集合
$$ \Bigl\lvert \frac1n \log \frac1{p(x^n)} - H(p) \Bigr\rvert \le \varepsilon . $$ {#eq:aepr-typical}
换句话说，$2^{-n(H(p) + \varepsilon)} \le p(x^n) \le 2^{-n(H(p) - \varepsilon)}$。
:::

对于概率为$0.1$的硬币和$n = 1000$，集合$T_{0.05}^{1000}$是@sec:aepr-opening的带：所有含$85$到$115$个1的词。当$n = 100$且$\varepsilon$相同时，它只包含含$9$、$10$或$11$个1的词，其概率为$0.382$。当$n = 5000$时，它包含含$422$到$578$个1的词，其概率为$0.9998$。

::: theorem thm:aepr-typical-set (典型集的大小与概率) {lean="none: not in Mathlib"}
设$p$是$\mathcal{X}$上的分布，满足$H = H(p)$和$V = V(p)$，并设$\varepsilon > 0$。

1. 对所有$n \ge 1$，$p^n(T_\varepsilon^n) \ge 1 - \frac V{n \varepsilon^2}$。所以概率趋于$1$。
2. 对所有$n \ge 1$，$T_\varepsilon^n$至多有$2^{n(H + \varepsilon)}$个词。
3. 设$0 < \delta < 1$。若$n \ge \frac V{\delta \varepsilon^2}$，则$T_\varepsilon^n$至少有$(1 - \delta) \, 2^{n(H - \varepsilon)}$个词。
:::

::: proof
第一部分由@eq:aepr-chebyshev得出，因为$T_\varepsilon^n$之外的词，要么概率是$0$，要么与$H$相差超过$\varepsilon$。

对于第二部分，典型集中的每个词概率至少为$2^{-n(H + \varepsilon)}$，它们合起来的概率至多为$1$。所以词的个数乘以$2^{-n(H + \varepsilon)}$至多为$1$。

对于第三部分，关于$n$的条件说明$\frac V{n \varepsilon^2} \le \delta$。由第一部分，集合中的词合起来的概率至少为$1 - \delta$。每个词的概率至多为$2^{-n(H - \varepsilon)}$。所以词的个数乘以$2^{-n(H - \varepsilon)}$至少为$1 - \delta$。
:::

对于$n = 1000$和$\varepsilon = 0.05$的硬币，第二部分至多给出$2^{519.0}$个词。实际数量是$2^{510.4}$。界中的指数$H + \varepsilon$不能换成$H$，因为该集合中的大多数词含$115$个1。

@fig:aepr-typical比较了看待单词的两种方式。如果每个词算得一样多，那么几乎所有词都约有$500$个1。如果每个词按其概率计权，那么概率质量集中在约$100$个1处。典型集在第一幅图中几乎看不到，在第二幅图中则几乎包含全部。

::: figure fig:aepr-typical {fig=p5-aepr-typical width=1.0 panels=2}
长度为$1000$位的词，按1的个数排列。左图：每个词算得一样多，对应公平硬币的分布。右图：每个词按其概率计权，对应概率为$0.1$的硬币。从$85$到$115$个1的带就是典型集$T_{0.05}^{1000}$。它占全部词的$2^{-489.6}$，占总概率的$0.898$。
:::

## 最少的词数

典型集是个好集合：它既小，概率又大。有没有小得多的集合？对$0 < \delta < 1$，令
$$ N_n(\delta) = \min \{ \lvert A \rvert : A \subseteq \mathcal{X}^n, \ p^n(A) \ge 1 - \delta \} $$ {#eq:aepr-least}
为合起来概率至少为$1 - \delta$的词的最少个数。

这个数对存储有直接意义。假设我们把每个长度为$n$的词存成$M$个数中的一个，再从该数读回一个词。不管用什么方法，至多有$M$个词能无误地读回，因为每个数对应一个词。所以，错误概率不超过$\delta$的方法需要$M \ge N_n(\delta)$。而$M = N_n(\delta)$就够了：给一个最优集合中的每个词分配一个数。这个数需要$\lceil \log N_n(\delta) \rceil$位。

::: theorem thm:aepr-source-coding (分块源编码定理) {lean="none: not in Mathlib"}
设$p$是$\mathcal{X}$上的分布，满足$H = H(p)$和$V = V(p)$。对任意$n \ge 1$和$0 < \delta < 1$，
$$ nH - \sqrt{\frac{2nV}{1 - \delta}} - \log \frac2{1 - \delta} \ \le \ \log N_n(\delta) \ \le \ nH + \sqrt{\frac{nV}\delta} . $$ {#eq:aepr-source-coding}
所以对$(0, 1)$中每个固定的$\delta$，都有$\frac1n \log N_n(\delta) \to H(p)$。
:::

::: proof
*一个好集合。*取$s = \sqrt{nV/\delta}$。设$A$为满足$p(x^n) > 0$和$\log \frac1{p(x^n)} \le nH + s$的词组成的集合。若$V > 0$，则由@eq:aepr-chebyshev和$\varepsilon = s/n$得$p^n(A) \ge 1 - \frac{nV}{s^2} = 1 - \delta$。若$V = 0$，则$\log \frac1{p(X^n)} = nH$以概率1成立，且$p^n(A) = 1$。$A$中每个词的概率至少为$2^{-(nH + s)}$，所以$A$至多有$2^{nH + s}$个词。

*没有小得多的集合。*取$t = \sqrt{2nV/(1 - \delta)}$。设$B$为满足$p(x^n) > 0$和$\log \frac1{p(x^n)} \ge nH - t$的词组成的集合。同样地，若$V > 0$，则$p^n(B) \ge 1 - \frac{nV}{t^2} = 1 - \frac{1 - \delta}2$；若$V = 0$，则$p^n(B) = 1$。现在设$A$是任一满足$p^n(A) \ge 1 - \delta$的集合。那么
$$ p^n(A \cap B) \ge (1 - \delta) - \frac{1 - \delta}2 = \frac{1 - \delta}2 . $$
$B$中每个词的概率至多为$2^{-(nH - t)}$。所以$A \cap B$至少有$\frac{1 - \delta}2 \, 2^{nH - t}$个词，$A$也至少有这么多个。这对最小的$A$也成立。

除以$n$。两个界都趋于$H$。
:::

极限与$\delta$无关。所以只要$n$足够大，每字母$H + 0.01$比特的码率就能让误差任意小。用$H - 0.01$比特时，误差不只是正的，还趋于$1$，因为对每个固定的$\delta < 1$和所有足够大的$n$，$2^{n(H - 0.01)}$都小于$N_n(\delta)$。

这个定理是一个已知结论的新形式。设$q$为$\mathcal{X}$上的均匀分布。则$q^n(A) = \lvert A \rvert/\lvert \mathcal{X} \rvert^n$，所以最小的词集合是检验$p$与$q$的最佳方法。Stein引理（@thm:mutu-stein）给出的指数是$D(p \,\Vert\, q) = \log \lvert \mathcal{X} \rvert - H(p)$，这与本定理是同一陈述。

对于$n = 1000$与$\delta = 0.01$的硬币，界限是$425.2$和$769.7$。$\log N$的精确值是$531.5$。程序这样求它：最优集合按概率从大到小取词，所以当$a < \frac12$时，先取不含1的词，再取所有含一个$1$的词，依此类推。

```go file=examples/P5/typical/typical.go region=least
// LogLeast returns log N, where N is the least number of words of n bits that
// have the probability 1 - da/db together. A bit is 1 with the chance
// a/b < 1/2. It also returns the number of ones in the last words of the set.
func LogLeast(n, a, b, da, db int64) (float64, int64) {
    // The set needs the weight ceil((db - da) b^n / db) in units of 1/b^n.
    need := ceilDiv(new(big.Int).Mul(big.NewInt(db-da), power(b, n)), big.NewInt(db))
    size := new(big.Int)
    for k := int64(0); ; k++ {
        c := new(big.Int).Binomial(n, k)
        one := wordWeight(n, k, a, b)
        all := new(big.Int).Mul(c, one)
        if all.Cmp(need) >= 0 {
            return Log2(size.Add(size, ceilDiv(need, one))), k
        }
        need.Sub(need, all)
        size.Add(size, c)
    }
}
```

所以，当$\delta = 0.01$时，最佳集合包含所有至多含$122$个1的词，以及部分含$123$个1的词。

::: pitfall pit:aepr-most-likely (典型集并不是最可能单词的集合。)
词$00 \ldots 0$是最可能的词，它属于每个最优集合。但它不属于$T_{0.05}^{1000}$，因为它每个字母的指数是$0.152$，不接近$0.469$。一般来说，典型集既排除概率太高的词，也排除概率太低的词。这样排除代价很小：含1少于$85$个的词，总概率为$0.049$。而且被排除的也很少：它们不到$2^{510}$个词中的$2^{412}$个。典型集的好处是，其中所有词的指数几乎相同。
:::

证明中用到源的一个性质：$\frac1n \log \frac1{p(X^n)}$依概率收敛到一个常数。

::: remark rem:aepr-transfer (其他源)
设$X_1, X_2, \ldots$为任意随机字母，设$p(x^n)$为单词$x^n$的概率，且设$\frac1n \log \frac1{p(X^n)} \to H$（对某个数$H$）依概率成立。如前所定义，以这个$p$和这个$H$来定义$T_\varepsilon^n$和$N_n(\delta)$。则$T_\varepsilon^n$的概率趋于$1$。对每个$\delta$和所有充分大的$n$，它至多有$2^{n(H + \varepsilon)}$个单词，至少有$(1 - \delta) 2^{n(H - \varepsilon)}$个单词，且$\frac1n \log N_n(\delta) \to H$。要看清这一点，可用“对充分大的$n$，其概率至少为$1 - \delta$”代替切比雪夫不等式，重复上述证明。第4.7节和第4.8节将这一结论用于具有记忆的信源。
:::

::: check chk:aepr-typical
1. 证明：对于$\mathcal{X}$上的均匀分布，典型集$T_\varepsilon^n$就是$\mathcal{X}^n$，对每个$\varepsilon > 0$成立。
2. 一个独立字母信源的熵为$2.1$比特。把$n$个字母作为一块存储，用$2n$比特。当$n \to \infty$时，误差会怎样？
3. 证明：满足$p^n(A) \ge 1 - \delta$的集合$A$与集合$T_\varepsilon^n$的交至少有概率$1 - \delta - \frac V{n \varepsilon^2}$。
:::
