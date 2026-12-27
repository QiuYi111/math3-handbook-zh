---
title: 洗牌
---

洗牌把牌堆分成两组，再让它们交错落下。我们需要一个模型来说明每种结果有多可能。现在使用的模型由埃德加·吉尔伯特和克劳德·香农提出，吉姆·里德斯也独立提出了同一模型[@levin2017]。

::: definition def:mixt-riffle (洗牌)
$n$张牌的**洗牌**给新牌堆的每个位置一个公平比特，彼此独立。如果$M$个比特中有$0$个取某值，旧牌堆顶部的$M$张牌就是第一组。它们被放到比特为$0$的位置，其余$n - M$张牌放到比特为$1$的位置。每组内部的顺序不变。
:::

::: lean def:mixt-riffle
:::

所以顶层牌组的大小服从参数为$n$、概率为$\frac12$的二项分布；给定这个大小，两组交错的所有方式都是等可能的（@fig:mixt-riffle）。每个$2^n$个比特的列表都有概率$2^{-n}$。$n!$种顺序上的链是不可约的，因为一次洗牌可以交换任意两张相邻的牌而保持其余不变。它是非周期的，因为比特序列$0 \cdots 0 1 \cdots 1$不改变任何东西。它是置换群上的随机游走，所以均匀分布是平稳分布。

::: figure fig:mixt-riffle {fig=p4-mixt-riffle width=1.0}
一次由兰兰完成的8张牌洗牌，比特为$0, 1, 0, 0, 1, 1, 0, 1$。编号为1到4的牌去比特为$0$的位置，编号为5到8的牌去比特为$1$的位置。从下往上读，这张图就是逆洗牌。
:::

## 逆洗牌

洗牌的逆操作更容易理解。给每张牌一个公平比特，把比特为$0$的牌移到顶部，并保持两组内部的顺序。用相同的比特列表，这样就能撤销一次洗牌。逆洗牌是另一个链，但混合速度相同。

::: lemma lem:mixt-inverse (洗牌及其逆操作) {lean="none: this library has not stated the law of the inverse of a product of steps yet"}
设$g_1, g_2, \ldots$是具有相同分布的独立随机排列。那么对每个$t$，乘积$g_1 g_2 \cdots g_t$和$g_1^{-1} g_2^{-1} \cdots g_t^{-1}$到排列上均匀分布的总变差距离相同，分离距离也相同。
:::

::: proof
第二个乘积是$h = g_t \cdots g_2 g_1$的逆。由于$g_i$独立且同分布，$h$与$g_1 g_2 \cdots g_t$同分布。所以第二个乘积与$(g_1 \cdots g_t)^{-1}$同分布。映射$g \mapsto g^{-1}$是$n!$个排列上的双射。它置换总变差距离中的项$|\mu(g) - \frac{1}{n!}|$，以及分离距离的比值$n! \, \mu(g)$。所以两个距离都不变。
:::

洗牌对牌堆施加一个位置的随机排列。经过$t$次洗牌后，牌堆就是初始牌堆经$t$个同分布的独立排列之积移动后的结果。相乘的顺序不影响乘积的分布。从另一个起点出发，乘积会再乘以一个固定排列，这仍是一个双射。所以$d(t)$和$s(t)$分别是洗牌及其逆洗牌在引理中的距离。

::: proposition prop:mixt-riffle-sst ($n$张牌的洗牌) {lean="none: the proof needs the full mixing bound by a strong stationary time, which is not in Lean yet"}
把一张牌在逆洗牌$1, \ldots, t$中得到的比特写成长度为$t$的字符串。设$\tau$为$n$个字符串首次互不相同的时刻。那么$\tau$是逆洗牌的强平稳时间。对洗牌及其逆洗牌，以及对$n \ge 2$，均有
$$ d(t) \le s(t) = \mathbb{P}(\tau > t) = 1 - \prod_{k = 1}^{n - 1} \Big( 1 - \frac{k}{2^t} \Big)^+ \le \binom n2 2^{-t} . $$
:::

::: proof
计划：逆向洗牌按字符串对卡片进行排序，而随机字符串则使整副牌随机排列。

*牌组已排序。* 经过$t$次逆向洗牌后，卡片按其字符串排序，先比较最后一位，再比较倒数第二位，依此类推。字符串相同的卡片保持原始顺序。这可通过归纳法证明：洗牌$t$将最后一位为$0$的卡片置于最前，并保持每组内更早位元所确定的原有顺序。

一个强平稳时间。在$t$步之后，这些字符串是$n$个独立的均匀元素，属于$\{0, 1\}^t$。我们通过一个固定的排列来交换卡片上的字符串。这不会改变它们的联合分布。它也不会改变事件$\{\tau = t\}$，该事件仅询问字符串在$t$时是否不同，而不关心之前的情况。在该事件发生时，字符串决定了牌组的顺序，而交换字符串也会以相同方式交换卡片。因此，在$\{\tau = t\}$上，所有$n!$种顺序具有相同的概率。这是@eq:mixt-sst，对于比特的滤波过程而言。由于$t \to \infty$中所有字符串互不相同以概率趋于1（由下述界限可知），所以$\tau$几乎必然为有限值。

*尾部。* 已知前 $k$ 个字符串互不相同，下一个字符串与它们不同的概率为 $1 - \frac{k}{2^t}$。这是 D1 中的生日问题，共有 $2^t$ 天（@prop:birthday）。该乘��是所有字符串互不相同的概率，当 $2^t < n$ 时，其值为 $0$。共有 $\binom n2$ 对卡片，每对卡片字符串相等的概率为 $2^{-t}$，因此由并集上界可得最后的不等式。

*分离中的相等性。* 由@thm:mixt-sst-bound，$s(t) \le \mathbb{P}(\tau > t)$。对于逆向情况，观察反向排列的牌组。具有相同字符串的卡片处于初始顺序，因此反向牌组需要$n$个不同的字符串。由@eq:mixt-after-tau可知，其概率为$\mathbb{P}(\tau \le t) \frac{1}{n!}$。因此，它与均匀分布的比值恰好是$\mathbb{P}(\tau \le t)$，且$s(t) \ge \mathbb{P}(\tau > t)$。两条链的距离相同，由@lem:mixt-inverse得证。
:::

当 $n = 52$ 时，共有 $1326$ 对。界限 $1326 \cdot 2^{-t}$ 在 $t = 12$ 时为 $0.324$，在 $t = 13$ 时为 $0.162$。所以洗牌 13 次就使距离降到 $\frac14$ 以下。精确乘积给出 $0.278$ 和 $0.150$，并未改变这个结论。一般情况下，当 $t \ge 2 \log_2 n + \log_2 \frac{1}{2 \varepsilon}$ 时，该界限至多为 $\varepsilon$。

由该命题，13 也是第一个满足$s(t) \le \frac14$的$t$。所以在分离意义下，这副牌需要全部 13 次洗牌：洗牌 10 次后，倒序牌的概率仍只有公平概率的$0.27$倍。在总变差意义下，第 4.1 节的表格给出的是 8。那些洗牌 8 次后概率极低的排列，合起来权重很小。

## 计数上升序列

为什么前四次洗牌似乎毫无作用？一副牌的上升序列，是指从上到下按顺序排列的若干张牌 $a, a + 1, \ldots, b$，它们不必相邻，且取最长的这种序列。牌堆 $1, 5, 2, 3, 6, 7, 4, 8$ 中（见@fig:mixt-riffle）有两个上升序列，分别是 $1, 2, 3, 4$ 和 $5, 6, 7, 8$。每种排列都有一个或多个上升序列，它们把整副牌分完。

一次洗牌至多使上升序列数加倍，因为每个上升序列至多被分成两段。所以洗牌 4 次后，上升序列至多有 16 个。但在 52 张牌的均匀牌堆中，$c$ 和 $c + 1$ 顺序颠倒的概率为 $\frac12$，所以平均有 $26.5$ 个上升序列。上升序列至多 16 个的排列所占比例为 $4.67 \cdot 10^{-7}$。因此 $d(4) > 0.999999$。上升序列的个数完整记录了洗牌所做的一切：

::: proposition prop:mixt-bayer-diaconis (巴耶和迪亚康尼斯) {lean="none: the Bayer-Diaconis formula needs the count of orders by rising sequences, a long combinatorial proof that is not in Lean yet"}
对 $n$ 张牌做 $k$ 次洗牌后，每个有 $r$ 个上升序列的排列的概率为
$$ \frac{1}{2^{nk}} \binom{2^k + n - r}{n} . $$
如果$a(n, r)$是$n$张牌的排列数，且包含$r$个递增序列，则
$$ d(k) = \frac12 \sum_{r = 1}^{n} a(n, r) \, \Big| \frac{1}{2^{nk}} \binom{2^k + n - r}{n} - \frac{1}{n!} \Big| . $$ {#eq:mixt-bd-distance}
:::

我们不给出证明。这是 Bayer 和 Diaconis 论文中的主要定理[@bayerdiaconis1992]。Levin、Peres 和 Wilmer 的书中将其列为习题 8.10 和注记 8.14[@levin2017]。@exr:mixt-bayer-diaconis用逆洗牌给出了一个简短的证明。对于 $n = 3$ 和一次洗牌，公式给出第一个排列的概率为 $\frac{4}{8}$，而每个有两个上升序列的排列（共四个）的概率为 $\frac18$。倒序的概率为 $0$。它们加起来等于 1，且 $d(1) = \frac12 (\frac13 + 4 \cdot \frac1{24} + \frac16) = \frac13$。

这些数字$a(n, r)$遵循一个简单的递推关系。取一副$n - 1$张牌，将一张新牌放在底部，其数值为任意数$c$，范围从1到$n$。原有牌中数值至少为$c$的牌，其数值增加1。对于某些$c$的取值，会多出一个上升序列；而对于其他取值，序列数量保持不变。@exr:mixt-eulerian中的计数结果为
$$ a(n, r) = r \, a(n - 1, r) + (n - r + 1) \, a(n - 1, r - 1) . $$ {#eq:mixt-eulerian}

::: algorithm alg:mixt-riffle ($k$ 次洗牌后的精确距离)
和式 @eq:mixt-bd-distance 只有 $n$ 项。各项是巨大数与微小数的乘积，所以程序使用精确分数，只对最后结果取近似。

```go file=examples/P4/mixing/mixing.go region=riffle
// Eulerian returns a[r], the number of orders of n cards with exactly r rising sequences, for r = 1, ..., n.
func Eulerian(n int) []*big.Int {
    a := []*big.Int{big.NewInt(0), big.NewInt(1)}
    for m := 2; m <= n; m++ {
        b := make([]*big.Int, m+1)
        b[0] = big.NewInt(0)
        for r := 1; r <= m; r++ {
            b[r] = new(big.Int).Mul(big.NewInt(int64(m-r+1)), a[r-1])
            if r < m {
                b[r].Add(b[r], new(big.Int).Mul(big.NewInt(int64(r)), a[r]))
            }
        }
        a = b
    }
    return a
}

// RiffleTV returns the exact total variation distance between n cards after k riffle shuffles and the uniform law.
// Each order with r rising sequences has the probability C(2^k + n - r, n) / 2^(nk).
func RiffleTV(n, k int) *big.Rat {
    uniform := new(big.Rat).SetFrac(big.NewInt(1), new(big.Int).MulRange(1, int64(n)))
    all := new(big.Int).Lsh(big.NewInt(1), uint(n*k))
    sum := new(big.Rat)
    for r, count := range Eulerian(n) {
        if r == 0 {
            continue
        }
        ways := new(big.Int)
        if top := int64(1)<<k + int64(n-r); top >= int64(n) {
            ways.Binomial(top, int64(n))
        }
        q := new(big.Rat).SetFrac(ways, all)
        q.Sub(q, uniform).Abs(q)
        sum.Add(sum, q.Mul(q, new(big.Rat).SetInt(count)))
    }
    return sum.Mul(sum, big.NewRat(1, 2))
}
```
:::

::: lean alg:mixt-riffle
:::

取 $n = 52$ 即得第 4.1 节的表格。其检验把该函数与 4 张牌和 5 张牌的洗牌完整矩阵（正向洗牌和逆洗牌）相比较。论文摘要指出，$\frac32 \log_2 n + \theta$ 次洗牌是混合 $n$ 张牌所必需且充分的[@bayerdiaconis1992]。当 $n = 52$ 时，第一项为 $8.55$。所以当 $n$ 很大时，距离在这之前一直接近 1，并在其附近一个宽度有界的区间内降到接近 0。这种突然下降有其自身的理论，P14 将继续讨论。

::: check chk:mixt-riffle
1. 要让 52 张牌满足配对界限 $s(t) \le 0.01$，需要洗牌多少次？
2. 牌堆 $3, 1, 4, 2, 5$ 有几个上升序列？
3. 为什么一副 52 张牌至少要洗 6 次，才能使每种排列都成为可能？
:::
