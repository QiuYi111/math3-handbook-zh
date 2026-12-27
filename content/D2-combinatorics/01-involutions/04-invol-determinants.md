---
title: 行列式作为带符号的和
---

A1 的行列式公式是带符号的排列和，因此本章的方法适用于它。本节展示两种情形。第一种情形中，A1 已经使用了无需命名的对合。第二种情形是 Gessel 对范德蒙德行列式的证明，其中带符号的竞赛图集合经相互抵消后只剩下排列。

## 公式作为带符号的集合

由@thm:det-formula可知，$n \times n$阶矩阵$A = (a_{ij})$的行列式是
$$ \det A = \sum_{\sigma} \operatorname{sgn} \sigma \; a_{1\sigma(1)} a_{2\sigma(2)} \cdots a_{n\sigma(n)} , $$
其中$\operatorname{sgn} \sigma = (-1)^{N(\sigma)}$和$N(\sigma)$是逆序数（@def:permutation-sign）。所以$\det A$是$[n]$的所有排列的带符号和，每个排列的权重为$a_{1\sigma(1)} \cdots a_{n\sigma(n)}$，即元素的乘积。@thm:det-formula的证明表明，具有两行相等的矩阵$i$和$k$的行列式为0。它将$\sigma$与$\sigma'$配对，即交换了$\sigma(i)$和$\sigma(k)$的排列。这个映射是一个没有不动点的自反变换。它通过@lem:sign-exchange改变符号，但由于行相等，保持了权重。因此，该证明是@thm:invol-signed-sum的应用。

## 竞赛图

$x_1, \dots, x_n$的[范德蒙德矩阵]{.idx}的各行是$(1, x_i, x_i^2, \dots, x_i^{n-1})$。A1 要求你通过行变换和数学归纳法证明
$$ \det \bigl( x_i^{\,j-1} \bigr)_{i,j=1}^{n} = \prod_{1 \le i < j \le n} (x_j - x_i) $$ {#eq:invol-vandermonde}
（@exr:vandermonde）。Gessel 用对合给出了一个证明 [@gessel1979]。等式 @eq:invol-vandermonde 的两边都是有符号的和，我们先来描述右边。

$[n]$ 上的一个[锦标赛]{.idx}，是指对两名选手之间的 $\binom{n}{2}$ 场比赛各给出一个结果：对每一对 $i < j$，要么 $i$ 胜 $j$，要么 $j$ 胜 $i$。我们把它画成从胜者指向负者的箭头。选手 $k$ 的[得分]{.idx} $s_k$ 是 $k$ 赢得的比赛场数。$[n]$ 上共有 $2^{\binom{n}{2}}$ 个锦标赛。给锦标赛 $T$ 规定符号 $(-1)^{e(T)}$，其中 $e(T)$ 是编号较小的选手赢得的比赛场数，并规定权重 $x^{s(T)} = x_1^{s_1} x_2^{s_2} \cdots x_n^{s_n}$。

展开乘积$\prod_{i < j} (x_j - x_i)$。每一项从每个因式中选取$x_j$或$-x_i$。把选取$x_j$读作“$j$击败$i$”，把选取$-x_i$读作“$i$击败$j$”。于是每一项对应一个竞赛图。变量$x_k$在每一项中，每当选手$k$赢一局就出现一次；较小编号的选手每赢一局，就带来一个因子$-1$。所以
$$ \prod_{1 \le i < j \le n} (x_j - x_i) = \sum_{T} (-1)^{e(T)}\, x^{s(T)} , $$ {#eq:invol-tournament-sum}
即对$[n]$上所有竞赛图求和。当$n = 3$时，乘积有$2^3 = 8$项。其中两项是$x_1x_2x_3$和$-x_1x_2x_3$：它们来自两个 3-循环$1 \to 2 \to 3 \to 1$和$1 \to 3 \to 2 \to 1$，这两个循环都给每位选手带来一场胜利。对合所抵消的正是这样的成对项。

如果一个锦标赛的选手可以排成一个顺序，使每名选手都战胜排在他后面的所有选手，就称它是[传递的]{.idx}。这时，各个得分按某种顺序为 $0, 1, \dots, n - 1$。反过来也成立。

::: lemma lem:invol-distinct-scores (各不相同的得分) {lean="none: tournaments are not defined in D2 or Mathlib; the transitivity proof is long"}
$[n]$上得分各不相同的竞赛图是传递的。
:::

::: proof
这些得分取自$\{0, 1, \dots, n - 1\}$，且共有$n$个互不相同的数，所以它们恰好是$0, 1, \dots, n - 1$。得分为$n - 1$的选手击败了所有其他选手。去掉这名选手。其他每名选手都输给了它，所以其余选手的得分不变，仍然互不相同。对$n$作数学归纳法，剩下的部分是传递的，而被去掉的选手排在它排名的最上面。
:::

## Gessel 的对合

::: theorem thm:invol-vandermonde-tournaments (用竞赛图证明范德蒙德行列式) {lean="none: this library has only the Vandermonde determinant, not the involution on the tournaments"}
在 $[n]$ 上的锦标赛中，如下定义 $\iota(T)$。如果 $T$ 的各个得分互不相同，就令 $\iota(T) = T$。否则，按顺序 $(1, 2), (1, 3), \dots, (n-1, n)$ 找出第一对满足 $s_u = s_v$ 的 $u < v$。此时，$\iota(T)$ 是将 $T$ 中的 $u$ 和 $v$ 互换名字后得到的。这个 $\iota$ 是一个保持权重 $x^{s(T)}$ 不变的翻转符号的对合，它证明了 @eq:invol-vandermonde。
:::

::: proof
设$\tau$交换$u$和$v$。在$T' = \iota(T)$中，选手$\tau(i)$击败$\tau(j)$当且仅当在$T$中$i$击败$j$。所以$u$在$T'$中的得分等于$v$在$T$中的得分，反过来也成立，其余得分都不变。因为$s_u = s_v$，$T'$的得分就是$T$的得分。所以权重保持不变，$u < v$仍然是最先出现相等得分的那一对，并且$\iota(T') = T$。

现在统计较小编号的选手赢的局数。不含$u$和$v$的对局不变。$u$与$v$之间的对局更换了赢家，所以它使$e(T)$改变 1。取第三名选手$w$。若$w < u$或$w > v$，则$w$分别与$u$、$v$的两场对局的结果互换，而在这两场对局中$w$都处在同一侧，所以它们的计数不变。若$u < w < v$，令当$u$在$T$中击败$w$时$p = 1$，当$w$击败$v$时$q = 1$，否则为 0。这些对局给$e(T)$加上$p + q$。在$T'$中它们给$(1 - q) + (1 - p)$加上相应的量，这个量的奇偶性相同。所以$e(T') - e(T)$是奇数，$\iota$改变符号。

由@thm:invol-signed-sum和@eq:invol-tournament-sum可知，乘积等于固定点上的带符号和，这些固定点就是得分互不相同的竞赛图。由@lem:invol-distinct-scores可知，这些就是传递竞赛图。一个传递竞赛图的得分为$s_k = \sigma(k) - 1$，其中$\sigma$是$[n]$的一个排列，并且每个$\sigma$都对应一个传递竞赛图。选手$i$击败选手$j$当且仅当$\sigma(i) > \sigma(j)$。所以对$i < j$而言，较小编号的选手获胜当且仅当$(i, j)$是$\sigma$的逆序，并且$(-1)^{e(T)} = \operatorname{sgn} \sigma$。固定点之和为
$$ \sum_{\sigma} \operatorname{sgn} \sigma \; x_1^{\sigma(1) - 1} \cdots x_n^{\sigma(n) - 1} = \det \bigl( x_i^{\,j-1} \bigr) $$
由@thm:det-formula可得。
:::

@fig:invol-tournament展示了$n = 4$时对合中的一对。在$[4]$上的$2^6 = 64$个竞赛图中，$4! = 24$个传递竞赛图保留下来，其余 40 个分成 20 对相互抵消。

::: figure fig:invol-tournament {fig=d2-invol-tournament width=0.8}
四名选手的一个竞赛图，得分为$1, 2, 1, 2$（左），以及它的配对竞赛图（右）。最先出现相等得分的一对是$u = 1$、$v = 3$，配对时交换这两个选手。1、2、3 之间那三局有颜色的对局改变了方向。权重相同，符号相反。
:::

选择配对$u < v$并不是唯一可行的方法。任何只根据得分来选出一对得分相等的选手的规则，都会给出一个对合，因为得分不变。关键在于模式：我们改变$T$的地方，只依赖于这一改变所保留的数据。

`examples/D2/involution`中的函数`Swap`实现了这个对合。测试对所有满足$n \le 6$的竞赛图运行它，并用`Check`检查它是改变符号且保持得分的对合。测试还把传递竞赛图上的带符号和与展开后的乘积$\prod_{i<j}(x_j - x_i)$作比较。

```go file=examples/D2/involution/tournament.go region=swap
for u := 0; u < t.N; u++ {
    for v := u + 1; v < t.N; v++ {
        if s[u] != s[v] {
            continue
        }
        name := func(i int) int { // the transposition (u v)
            switch i {
            case u:
                return v
            case v:
                return u
            }
            return i
        }
        w := Tournament{N: t.N, Beats: make([][]bool, t.N)}
        for i := range w.Beats {
            w.Beats[i] = make([]bool, t.N)
        }
        for i := 0; i < t.N; i++ {
            for j := 0; j < t.N; j++ {
                w.Beats[name(i)][name(j)] = t.Beats[i][j]
            }
        }
        return w
    }
}
```

::: check chk:invol-determinants
1. 列出$[3]$上的 8 个竞赛图，写它们的符号和权重，并把它们相加。$\iota$把哪两对配在一起？
2. $[4]$上的一个竞赛图得分为$(2, 1, 2, 1)$。$\iota$交换哪两个选手？
:::
