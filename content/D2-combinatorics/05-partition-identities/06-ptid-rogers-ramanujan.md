---
title: 罗杰斯-拉马努金恒等式
---

到目前为止，本章的恒等式一旦找到合适的双射或对合，几行就能证明。本节的两个恒等式看起来同样简单，但证明它们需要的工具超出了本章的范围。我们用两种形式陈述它们，把它们解释为关于分拆的命题，并用计算机验证。这里不给出证明，本章末尾的注记会指出证明在哪里。

## 恒等式的两种形式

::: theorem thm:ptid-rogers-ramanujan (罗杰斯-拉马努金恒等式) {lean="none: a long proof"}
作为$q$的形式幂级数，
$$ \sum_{k \ge 0} \frac{q^{k^2}}{(q)_k} = \prod_{n \ge 0} \frac{1}{(1 - q^{5n+1})(1 - q^{5n+4})} , $$ {#eq:ptid-rr-first}
$$ \sum_{k \ge 0} \frac{q^{k^2 + k}}{(q)_k} = \prod_{n \ge 0} \frac{1}{(1 - q^{5n+2})(1 - q^{5n+3})} . $$ {#eq:ptid-rr-second}
:::

这就是**罗杰斯-拉马努金恒等式**。用@def:ptid-q-pochhammer的记号，右边分别是$1/((q; q^5)_\infty (q^4; q^5)_\infty)$和$1/((q^2; q^5)_\infty (q^3; q^5)_\infty)$。第一个恒等式两边都从$1 + q + q^2 + q^3 + 2q^4$开始，第二个两边都从$1 + q^2 + q^3 + q^4 + q^5 + 2q^6$开始。左边看起来像@eq:qan-euler-distinct的级数，右边则计数各部分属于模5固定同余类的分拆。左边看不出任何与数字5有关的迹象。

@eq:ptid-rr-first的右边计数各部分模5同余于1或4的分拆，如@sec:ptid-generating-functions所述。左边也在计数分拆。由$k$个部分组成的$\lambda_1 > \lambda_2 > \dots > \lambda_k$分拆若满足$\lambda_i - \lambda_{i+1} \ge 2$，就包含楼梯$2k - 1, 2k - 3, \dots, 3, 1$，它有$k^2$个格子。去掉它：$\lambda_i - (2k - 2i + 1)$是一个至多有$k$个部分的分拆，用零补齐。这是一个双射，所以由@prop:ptid-at-most-k-parts，项$q^{k^2}/(q)_k$计数各部分之差至少为2的$k$部分分拆。对第二个恒等式，楼梯是$2k, 2k - 2, \dots, 2$，有$k^2 + k$个格子，且最小部分至少为2。

::: corollary cor:ptid-rr-partitions (用分拆来陈述这些恒等式) {lean="none: rests on Rogers-Ramanujan"}
对每个$n \ge 0$，

1. $n$的各部分之差至少为2的分拆个数，等于$n$的各部分模5同余于$\pm 1$的分拆个数；
2. $n$的每个部分至少为2且任意两部分之差至少为2的划分数，等于把$n$划分成模5同余于$\pm 2$的各部分的划分数。
:::

当$n = 9$时，第一个恒等式中的两种划分数都是5，如图@fig:ptid-rogers-ramanujan所示。第一种是任意两部分之差至少为2的划分，共五个：$9$、$8 + 1$、$7 + 2$、$6 + 3$和$5 + 3 + 1$。第二种是各部分来自$\{1, 4, 6, 9\}$的划分，共五个：$9$、$6 + 1 + 1 + 1$、$4 + 4 + 1$、$4 + 1 + 1 + 1 + 1 + 1$，以及九个1。不存在把两行一一对应的自然映射。

::: figure fig:ptid-rogers-ramanujan {fig=d2-ptid-rogers-ramanujan width=0.95}
9 在第一类罗格斯-拉马努金恒等式中的划分。上行：五个任意两部分之差至少为2的划分。下行：五个各部分模5余1或4的划分。每行用一种颜色标出。
:::

@eq:ptid-rr-first的左边还有第三种读法。项$q^{k^2}/(q)_k$也计数满足以下条件的划分：其 Durfee 正方形边长为$k$，且下方没有方格；也就是说，它恰好有$k$个部分，每个部分至少为$k$。这是 Durfee 恒等式@eq:ptid-durfee去掉两部分之一后的结果。

## 简要历史

L. J. 罗杰斯在1893年发表的一篇关于无穷乘积展开的长文中证明了这两个恒等式@rogers1893。这篇论文当时没有引起关注。S. 拉马努金在1913年前发现了这两个恒等式，但没有给出证明；P. A. 麦克马洪则在关于分拆的著作中写出了它们的形式，见@cor:ptid-rr-partitions@macmahon1916。麦克马洪也没有证明，他用人工核对了两边的系数。1917年，拉马努金发现了罗杰斯的论文；I. 舒尔则独立地用逼近这两个和式的多项式再次证明了这两个恒等式@schur1917。舒尔把这两个恒等式表述为两类分拆之间的等式，这正是我们采用的形式。

直到1981年，才出现用双射给出的证明。A. M. 加西亚和 S. C. 米尔恩利用第1章（@thm:invol-garsia-milne）中的对合原理构造了这样的双射[@garsiamilne1981]。他们的映射把若干个更简单恒等式的双射组合起来，因此很长。目前还不知道有哪个简单双射能联系这两族各形如@fig:ptid-rogers-ramanujan的分拆。

## 机器核对

每个恒等式两边都可以对所有$n \le N$的情形进行比较，所用时间是关于$N$的多项式；麦克马洪曾对小$n$人工核对过。函数`RogersRamanujan`（位于`examples/D2/partitions`）分别为$a = 0$和$a = 1$计算三个列表。第一个列表是$\sum_k q^{k^2 + ak}/(q)_k$的系数，按至多$k$个部分的分拆来计算。第二个列表计数任意两部分之差至少为2、且每个部分都大于$a$的分拆。它利用这样的数：$n$的此类分拆中，各部分至多为$m$的分拆数$g_m(n)$，以及下面这条规则：
$$ g_m(n) = g_{m-1}(n) + g_{m-2}(n - m) , $$ {#eq:ptid-gap-recurrence}
这里第二项计数最大部分为$m$的分拆，因为下一个部分至多为$m - 2$。第三个列表按@alg:partition-numbers中的方法，计数各部分模5同余于$a + 1$或$4 - a$的分拆。

```go file=examples/D2/partitions/partitions.go region=rogers-ramanujan
sum = make([]int64, N+1)
for k := 0; k*k+a*k <= N; k++ {
    // q^(k^2 + ak) times the partitions into at most k parts
    c := make([]int64, N+1)
    c[0] = 1
    for j := 1; j <= k; j++ {
        for m := j; m <= N; m++ {
            c[m] += c[m-j]
        }
    }
    for m := 0; m+k*k+a*k <= N; m++ {
        sum[m+k*k+a*k] += c[m]
    }
}
// g[m][n]: partitions of n, parts > a, at most m, differing by >= 2
g := make([][]int64, N+1)
for m := range g {
    g[m] = make([]int64, N+1)
    g[m][0] = 1
    for n := 1; n <= N; n++ {
        if m > 0 {
            g[m][n] = g[m-1][n]
        }
        if m > a && n >= m {
            g[m][n] += g[max(m-2, 0)][n-m]
        }
    }
}
gaps = g[N]
mod5 = make([]int64, N+1)
mod5[0] = 1
for j := 1; j <= N; j++ {
    if j%5 == a+1 || j%5 == 4-a {
        for m := j; m <= N; m++ {
            mod5[m] += mod5[m-j]
        }
    }
}
```

测试时，函数对$a$的两个取值都取$N = 200$，并检查三个列表是否一致。当$n = 200$时，第一个恒等式两边的计数都是$36751595$，第二个恒等式两边的计数都是$22958885$。这只验证了$n \le 200$时的@thm:ptid-rogers-ramanujan，远不是证明。但这是任何证明都必须通过的检验；若题述有印错，它也能查出来。

::: check chk:ptid-rogers-ramanujan
1. 列出 10 的任意两部分之差至少为2的分拆，以及 10 的各部分模5同余于$\pm 1$的分拆。
2. 对第二个恒等式以及$n = 10$做同样的练习。
3. 逐项求$\sum_k q^{k^2}/(q)_k$中$q^9$的系数。
:::
