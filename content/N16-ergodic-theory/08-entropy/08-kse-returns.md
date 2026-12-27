---
title: 从一个序列中计算熵
---

假设我们不知道测度。我们看到平稳信源的一个长序列$x_0 x_1 \dots x_{N-1}$，例如一段文本。能否从中读出熵？我们可以统计词的出现频率，或者测量一个词需要多长时间才再次出现。

## 一个词的返回时间

本节中，$\mu$是字母表上由$k$个符号构成的单边序列上的平移不变遍历概率测度，$\xi$是按$x_0$划分的划分，且$h = h_\mu(\sigma)$。设$R_n(x)$为满足下式的最小$r \ge 1$：
$$ x_r x_{r+1} \dots x_{r+n-1} = x_0 x_1 \dots x_{n-1} . $$ {#eq:kse-return}
两个词可以重叠。由@thm:prc-poincare，对几乎每个$x$，对所有$n$都有$R_n(x) < \infty$。Kac定理说，$R_n$在柱集$C$上的平均值为$1 / \mu(C)$。对一个典型词，$\mu(C)$的量级约为$e^{-nh}$，所以该词约在$e^{nh}$之后返回。

::: theorem thm:kse-return-times (维纳与齐夫，奥尔斯坦与韦斯)
对于几乎每一个$x$，都有$\frac1n \log R_n(x) \to h$。
:::

::: proof
固定$\varepsilon > 0$，用$w(x) = \xi_0^{n-1}(x)$表示前$n$个符号的柱集。

*上界。* 在长度为$n$的柱集$C$上，函数$R_n$就是回到$C$的返回时间。因此由@thm:prc-kac，$\int_C R_n \, d\mu = 1$，再由马尔可夫不等式得
$$ \mu\Big( C \cap \Big\{ R_n > \frac{e^{n \varepsilon}}{\mu(C)} \Big\} \Big) \le e^{-n\varepsilon} \mu(C) . $$
对所有柱集$C$求和。$e^{-n\varepsilon}$对$n$求和有限，因此由@prop:mct-borel-cantelli，对几乎每个$x$，对所有大的$n$都有$\log R_n(x) \le n\varepsilon - \log \mu(w(x))$。由@thm:kse-smb，$\frac1n \log R_n(x)$的上极限至多为$h + \varepsilon$。

*下界。* 设$\mathcal{G}_n$是由后续符号$x_n, x_{n+1}, \dots$生成的 σ-代数。固定这些后续符号，让前$n$个符号取遍所有词。那么每个$r$至多是一个词的返回时间。事实上，若$R_n(x) = r$，则对$i = n - 1, n - 2, \dots, 0$有$x_i = x_{i+r}$。按这个次序，每个字母$x_i$都由它后面的字母决定。共有$k^n$个词，所以
$$ \sum_{C} \frac{1}{R_n} \le 1 + \frac12 + \dots + \frac{1}{k^n} \le 1 + n \log k , $$ {#eq:kse-one-word}
其中求和遍历前$n$个符号，后续符号固定。设$D_n$为满足$\mu(w(x) \mid \mathcal{G}_n)(x) \le e^{-n\varepsilon} / R_n(x)$的$x$组成的集合。$D_n$的测度是它关于$\mathcal{G}_n$的条件概率的积分。这是对所有满足以下条件的柱集$C$求$\mu(C \mid \mathcal{G}_n)$之和：具有给定后续符号的点落在$D_n$中。因此由@eq:kse-one-word
$$ \mu(D_n) \le e^{-n\varepsilon} (1 + n \log k) . $$
这些数之和有限。因此，对几乎每个$x$，对所有大的$n$都有$\log R_n(x) \ge -n\varepsilon + I(\xi_0^{n-1} \mid \mathcal{G}_n)(x)$。

设$g = I(\xi \mid \xi_1^\infty)$。它可积，由@prop:kse-rate的第2部分和@thm:kse-kolmogorov-sinai，其积分等于$h$。由@thm:kse-entropy-rules的第2和第6部分，使用$n$次，得
$$ I(\xi_0^{n-1} \mid \mathcal{G}_n) = \sum_{j=0}^{n-1} I(\sigma^{-j}\xi \mid \mathcal{G}_{j+1}) = \sum_{j=0}^{n-1} g \circ \sigma^j . $$ {#eq:kse-later}
由@thm:bkh-birkhoff可知，$\frac1n \log R_n(x)$的下限至少为$h - \varepsilon$。
:::

维纳和齐夫证明了依概率收敛[@wynerziv1989]，奥尔斯坦和韦斯证明了几乎处处收敛[@ornsteinweiss1993]。

## 三个估计

第一个估计用到词的频率。

::: algorithm alg:kse-block-entropy (由分块估计熵)
*输入：* 一个序列$x_0 \dots x_{N-1}$和一个长度$n$。*输出：*$h$的两个估计。

1. 对每个长度为$n$的词$w$，统计它在序列的$N - n + 1$个位置中出现的次数。除以$N - n + 1$，得到频率$f(w)$。
2. 令$\widehat{H}_n = -\sum_w f(w) \log f(w)$，并用同样方法计算$\widehat{H}_{n-1}$。
3. 返回$\frac1n \widehat{H}_n$和$\widehat{H}_n - \widehat{H}_{n-1}$。
:::

```go file=examples/N16/entropy/entropy.go region=block
// BlockEntropy returns the entropy of the frequencies of the words of
// length n in the sequence x.
func BlockEntropy(x []byte, n int) float64 {
    count := map[string]int{}
    total := len(x) - n + 1
    for i := range total {
        count[string(x[i:i+n])]++
    }
    h := 0.0
    for _, c := range count {
        h -= float64(c) * math.Log(float64(c)/float64(total))
    }
    return h / float64(total)
}
```

对固定的$n$，当$N \to \infty$时，遍历定理给出$\widehat{H}_n \to H(\xi_0^{n-1})$。由@prop:kse-rate，差值$\widehat{H}_n - \widehat{H}_{n-1}$是更好的估计。但长度$n$不能任意大。因为$\phi$是凹函数，$\phi(f(w))$的平均至多是$\phi$的平均。所以$\widehat{H}_n$的期望至多为$H(\xi_0^{n-1})$：该估计平均偏低。一旦多数词只出现一次或从未出现，误差就很大。位置至多有$N$个，所以$\widehat{H}_n \le \log N$。当$n > \frac{\log N}{h}$时，估计$\frac1n \widehat{H}_n$衡量的是序列长度，而不是熵。

第二个估计是$\frac1n \log R_n$在许多起始位置上的平均值。第三个来自数据压缩。把序列从左到右切成短语：每个短语是此前没有作为短语出现过的最短词。序列$0\,0\,1\,0\,1\,1\,0\,1\,0\,0$变为$0 \mid 01 \mid 011 \mid 010 \mid 0$，其中最后一个短语不完整。

::: algorithm alg:kse-lempel-ziv (由短语估计熵)
*输入：* 一个序列$x_0 \dots x_{N-1}$。*输出：*$h$的估计。

1. 从一个只含空词的列表开始，并令$w$为空词。
2. 依次对每个符号$s$：若词$ws$在列表中，就把$w$替换为$ws$；否则把$ws$加入列表，并令$w$为空词。
3. 设$c$为所加入词的数量；若$w$非空，再加$1$。返回$\frac{c \log c}{N}$。
:::

```go file=examples/N16/entropy/entropy.go region=phrases
// Phrases returns the number of phrases of x. Each phrase is the shortest
// word that was not a phrase before.
func Phrases(x []byte) int {
    type step struct {
        phrase int
        symbol byte
    }
    number := map[step]int{}
    at, count := 0, 0
    for _, s := range x {
        next := number[step{at, s}]
        if next == 0 {
            count++
            number[step{at, s}] = count
        }
        at = next
    }
    if at != 0 {
        count++
    }
    return count
}
```

计算机可以把一个短语存为某个较早短语的编号再加一个符号，约需$\log_2 c$比特。这是齐夫和伦佩尔1978年的压缩方法[@zivlempel1978]。对有限字母表的遍历信源，当$N \to \infty$时，$\frac{c \log c}{N} \to h$几乎处处成立。我们不加证明地陈述此结论；见[@shields1996]。

::: example ex:kse-estimates (一百万个符号)
我们取马尔可夫移位@ex:kse-rate的$N = 10^6$个符号，其熵为$0.5575$比特（@fig:kse-returns）。计算返回时间时用前$10^5$个位置作起点。

| $n$ | $\frac1n \widehat{H}_n$ | $\widehat{H}_n - \widehat{H}_{n-1}$ | $\frac1n \log_2 R_n$的平均值 |
| --- | --- | --- | --- |
| $4$ | $0.5799$ | $0.5567$ | $0.4569$ |
| $8$ | $0.5683$ | $0.5566$ | $0.4800$ |
| $12$ | $0.5642$ | $0.5552$ | $0.4933$ |
| $16$ | $0.5606$ | $0.5445$ | $0.4979$ |
| $24$ | $0.5419$ | $0.4611$ | $0.4671$ |

差值在小$n$时效果最好。对$n = 24$，序列太短：三个数都下降，且有$12$%的起点没有返回。对每个$n$，返回时间给出的值偏低。事实上，由Kac定理和Jensen不等式，$\log R_n$的均值至多为$H(\xi_0^{n-1})$。在这个序列中，$\log_2 R_n$的均值低于$H(\xi_0^{n-1}) / \log 2$：$n = 8$时低$0.71$比特，$n = 16$时低$1.05$比特。所以在$n = 16$时，普通均值仍比熵低$0.06$比特，尽管$\frac1{16}H(\xi_0^{15})$高于熵。差值在这里也有帮助：$\log_2 R_{16}$的均值减去$\log_2 R_8$的均值，再除以$8$，得到$0.5158$。前$10^3, 10^4, 10^5, 10^6$个符号切出的短语给出$0.7459$、$0.7328$、$0.6851$和$0.6556$比特。
:::

::: figure fig:kse-returns {fig=n16-kse-returns width=0.85}
马尔可夫移位中某个随机序列的起始位置$0, 1000, 2000, 3000, 4000$处的数值$\frac1n \log_2 R_n$，以及这些位置上的平均值$0, 100, \dots, 499900$（粗线）。水平线表示熵，为$0.5575$比特。一条曲线在$0$处，是因为其起始位置的前$n + 1$个符号相等，此时$R_n = 1$。
:::

::: check chk:kse-returns
1. 设符号是独立且公平的，取两个值。$R_{10}$的期望是多少？
2. 按@alg:kse-lempel-ziv的方式切分$1\,1\,1\,1\,1\,1\,1\,1\,1\,1$为短语。长度为$N$的常数序列的短语数如何增长？当$N$很大时，其增长量的估计值是多少？
3. 一个序列包含$10^4$个来自大小为$27$的字母表的符号。对于哪些$n$，界限$\widehat{H}_n \le \log N$小于$n \log 27$？
:::
