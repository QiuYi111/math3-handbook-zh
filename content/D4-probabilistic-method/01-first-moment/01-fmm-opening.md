---
title: 不含小支配集的竞赛图
---

一个有$n$名选手的竞赛图记录了一次单循环赛的结果：任意两名不同的选手$u \ne v$之间，恰有一人击败另一人（@def:dig-tournament）。在传递竞赛图中，选手排成一列，每个人都击败自己下方的所有人（@def:dig-transitive-tournament）。在那里，最上面的$k$名选手合起来击败其他所有人。我们要问的是相反的情形：是否存在这样的竞赛图，其中没有$k$名选手能声称自己是最好的那$k$名？

::: definition def:fmm-property-sk (性质 $S_k$)
设$1 \le k < n$。一个有$n$名选手的竞赛图$T$具有性质$S_k$，是指对任意由$k$名选手组成的集合$K$，在$K$之外都有一名选手击败$K$中的每一名选手。具有性质$S_k$的竞赛图称为**k-悖论竞赛图**。
:::

::: lean def:fmm-property-sk
:::

3名选手的循环竞赛图，其中$0$击败$1$，$1$击败$2$，$2$击败$0$，具有性质$S_1$：每名选手都输一场。由性质$S_k$可得，对每个$j < k$都有$S_j$：因为可以向一个$j$人集合中不断添加选手，直到它包含$k$人。

称选手集合$D$为支配集，是指$D$之外的每名选手都被$D$中的某名选手击败。因此，竞赛图具有性质$S_k$，当且仅当它没有$k$人或更少的支配集。

## 用计算机处理小情形

当$k = 2$时，我们可以搜索。一个有$n$名选手的竞赛图，是在$\binom{n}{2}$场比赛中各选一个胜者，因此固定选手时共有$2^{\binom{n}{2}}$个。检验性质$S_k$时，按顺序遍历所有$k$元集，并用位掩码记录那些击败目前已选所有选手的人。

::: algorithm alg:fmm-property-sk (检验性质$S_k$)
```go file=examples/D4/tournament/tournament.go region=propertysk
// HasSk reports whether every set of k players of t is beaten by one other
// player. If not, it also returns a set of k players with no common winner.
// The mask w holds the players that beat every player chosen so far.
func HasSk(t Tournament, k int) (bool, []int) {
    beatenBy := make([]uint64, t.N)
    for i := 0; i < t.N; i++ {
        for j := 0; j < t.N; j++ {
            if t.Wins(i, j) {
                beatenBy[j] |= 1 << uint(i)
            }
        }
    }
    set := make([]int, 0, k)
    var grow func(from int, w uint64) bool
    grow = func(from int, w uint64) bool {
        if len(set) == k {
            return w != 0
        }
        for v := from; v < t.N; v++ {
            set = append(set, v)
            if !grow(v+1, w&beatenBy[v]) {
                return false
            }
            set = set[:len(set)-1]
        }
        return true
    }
    if grow(0, ^uint64(0)>>uint(64-t.N)) {
        return true, nil
    }
    return false, set
}
```
:::

::: algorithm alg:fmm-tournament-search ($n$名选手的所有竞赛图)
```go file=examples/D4/tournament/tournament.go region=search
// Search goes through all 2^(n(n-1)/2) tournaments on the players
// 0, ..., n-1, for n <= 7. Bit g of the number code decides the g-th game
// {i, j}, i < j, in the order (0,1), (0,2), ..., (n-2,n-1): i beats j when the
// bit is 1. It returns how many tournaments have S_k, and the first of them.
func Search(n, k int) (int, *Tournament) {
    games := n * (n - 1) / 2
    count := 0
    var first *Tournament
    for code := uint64(0); code < 1<<uint(games); code++ {
        t := Tournament{N: n, Beats: make([]uint64, n)}
        g := 0
        for i := 0; i < n; i++ {
            for j := i + 1; j < n; j++ {
                if code>>uint(g)&1 == 1 {
                    t.set(i, j)
                } else {
                    t.set(j, i)
                }
                g++
            }
        }
        if ok, _ := HasSk(t, k); ok {
            if first == nil {
                first = &t
            }
            count++
        }
    }
    return count, first
}
```
:::

在6名选手的$2^{15}$锦标赛中，没有找到具有$S_2$的。在7名选手时，搜索在$2^{21} = 2\,097\,152$个锦标赛中找到了240个。由@fig:fmm-opening给出的锦标赛具有$S_2$，其自同构是满足$a \in \{1, 2, 4\}$的映射$x \mapsto ax + b$，共有21个。它有$7!/21 = 240$个带标记的副本，这些正是搜索找到的全部锦标赛。因此，实现$S_2$需要7名选手，且只需一个锦标赛@fig:fmm-tournament-search。在@exr:fmm-size-sk中作简要计数可知，$S_k$至少需要$2^{k+1} - 1$名选手。

::: figure fig:fmm-tournament-search {fig=d4-fmm-tournament-search width=0.95}
具有性质$S_2$的锦标赛。（a）@alg:fmm-tournament-search在7名选手上找到的第一个锦标赛；它是由@fig:fmm-opening给出的锦标赛经过重新标记得到的。（b）在$n$名选手的随机锦标赛中具有$S_2$的比例，对每个$n = 7, \dots, 25$取4000个样本（numpy种子为1），以及并界给出的下界$1 - \binom{n}{2} (3/4)^{n-2}$，从$n = 21$起为正。
:::

当$k = 3$时，搜索空间难以企及：15名选手时有$2^{105}$个锦标赛。

## Erdős定理

Erdős让每场比赛都由一枚公平硬币决定，并给出概率上界：某些$k$-集合没有共同胜者。

::: theorem thm:fmm-erdos-tournament (埃爾多斯)
设 $1 \le k < n$。若
$$
\binom{n}{k} \left(1 - 2^{-k}\right)^{n-k} < 1,
$$ {#eq:fmm-tournament-bound}
则存在某个$n$名选手的锦标赛，具有性质$S_k$。当$k \ge 2$时，只要$n \ge 2k^2 2^k$，这个结论就成立。
:::

::: proof
在选手$1, \dots, n$上随机选取一个锦标赛：每场比赛由任意一方获胜的概率都是$1/2$，且各场相互独立。对于由$k$名选手组成的集合$K$，令$A_K$表示事件：在$K$之外没有选手能击败$K$中的每一位选手。

固定$K$和选手$v \notin K$。选手$v$击败$K$中所有选手的概率为$2^{-k}$，因为这一事件取决于$v$与$K$之间的$k$场比赛。对于不同的选手$v, w \notin K$，这些比赛集合互不相交，因此这些事件相互独立。故
$$
\mathbb{P}(A_K) = \prod_{v \notin K} \left(1 - 2^{-k}\right) = \left(1 - 2^{-k}\right)^{n-k}.
$$
共有$\binom{n}{k}$个集合$K$。由并界（@thm:union-bound），
$$
\mathbb{P}\Big(\bigcup_K A_K\Big) \le \sum_K \mathbb{P}(A_K) = \binom{n}{k} \left(1 - 2^{-k}\right)^{n-k} < 1.
$$
所以事件$A_K$一个也不发生的概率为正。由此，硬币的某种结果就是一个具有性质$S_k$的锦标赛。

第二部分使用$\binom{n}{k} \le n^k/k!$和$\ln(1 - x) \le -x$。式@eq:fmm-tournament-bound左边的自然对数至多为
$$
g(n) = k \ln n - \ln k! - (n - k) 2^{-k}.
$$
导数$k/n - 2^{-k}$在$n > k 2^k$时为负，所以$g$在$n \ge n_0 = 2k^2 2^k$上递减。在$n_0$处有$k \ln n_0 = k^2 \ln 2 + 2k \ln k + k \ln 2$和$n_0 2^{-k} = 2k^2$，所以
$$
g(n_0) = -(2 - \ln 2) k^2 + 2k \ln k + k \ln 2 + k 2^{-k} - \ln k!.
$$
现在有$\ln k \le k/e$，$\ln 2 < 0.694$，$2 - \ln 2 > 1.306$，以及$k 2^{-k} \le 1/2$。因此$g(n_0) \le -0.570 k^2 + 0.694 k + 0.5 - \ln k!$。二次部分在$k \ge 1$时递减，在$k = 2$处取值$-0.392$，所以对所有$k \ge 2$都有$g(n_0) < 0$。于是对所有$n \ge n_0$都有$g(n) < 0$，由此得到@eq:fmm-tournament-bound。
:::

::: lean thm:fmm-erdos-tournament
:::

所以$n = O(k^2 2^k)$名选手就足以保证性质$S_k$。@fig:fmm-union给出了$k = 2, 3, 4$时的界。

::: figure fig:fmm-union {fig=d4-fmm-union width=0.95}
$\binom{n}{k} (1 - 2^{-k})^{n-k}$对@eq:fmm-tournament-bound关于$n$的界，以10为底的对数刻度，其中$k = 2, 3, 4$。虚线是水平线1。该界起初上升，因为$\binom{n}{k}$在开始时增长更快，随后在$n = 21$、$91$和$311$处降到1以下。
:::

当$k = 2$时，该界需要21名选手，而7名就已足够：并界把有两个失败对的锦标赛计算了两次。

## 显式锦标赛

对于素数$p$与$p \equiv 3 \pmod 4$，数$-1$不是模$p$的平方（@exr:srg-minus-one）。因此，对于$i \ne j$而言，$j - i$和$i - j$中恰好有一个是非零平方。模$p$的二次剩余锦标赛$Q_p$中，当$j - i$是非零平方时，$i$击败$j$。@fig:fmm-opening的锦标赛是$Q_7$。@alg:fmm-property-sk的检验表明$Q_{11}$不满足$S_3$，而$Q_{19}$满足它。

::: remark rem:fmm-paley
兰兰和本证明了$Q_p$具有性质$S_k$，对每一个素数$p \equiv 3 \pmod 4$成立，且满足$p > k^2 4^{k-1}$[@grahamspencer1971]。他们的证明使用了韦尔关于特征和的界限，而本卷未证明该界限。这个显式界限$k^2 4^{k-1}$是界限$2k^2 2^k$的$2^{k-3}$倍，其中@thm:fmm-erdos-tournament给出的界限。两者在$k = 3$处相等，而对于每一个$k \ge 4$，随机界限更小。
:::

::: check chk:fmm-opening
1. $n \ge 2$名选手上的传递锦标赛具有性质$S_1$吗？
2. 在7名选手的随机锦标赛中，固定的一对选手没有共同胜者的概率是多少？
3. 对于不同的$v \notin K$，为什么事件“$v$击败$K$中所有选手”相互独立？
:::
