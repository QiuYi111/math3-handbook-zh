---
title: 引理
---

几个随机顶点的公共邻域$A$仍可能包含一些由$r$个顶点组成的集合，它们的公共邻居很少。我们统计这些集合，并从每个集合中删去一个顶点。下面的引理对每个图都成立，无论是否为二部图。这是该方法的基本形式，见 Fox 与 Sudakov 的综述［@foxsudakov2011，引理 2.1］。

::: theorem thm:drch-lemma (依赖随机选择)
设$a, m, n, r, t$为正整数，设$G$是有$n$个顶点、平均度为$d$的图。假设
$$ \frac{d^t}{n^{t-1}} - \binom{n}{r} \left( \frac{m}{n} \right)^t \ge a . $$ {#eq:drch-condition}
则$G$有一个至少含$a$个顶点的集合$U$，使得$U$中每$r$个顶点都至少有$m$个公共邻居。
:::

::: proof
独立、均匀地随机选取$G$中的$t$个顶点，每次选取允许重复，记为$v_1, \dots, v_t$。令$T = (v_1, \dots, v_t)$，令$A = N(T)$。如同@eq:drch-mean-a所述，顶点$v$属于$A$的概率为$(d(v)/n)^t$。函数$\varphi(z) = \max(z, 0)^t$在$\mathbb{R}$上是凸函数。令$W$为均匀随机顶点，于是$\mathbb{E}[d(W)] = d$。由期望的线性性质和 Jensen 不等式（@thm:jensen），
$$ \mathbb{E} \lvert A \rvert = \sum_{v} \left( \frac{d(v)}{n} \right)^t = n \, \mathbb{E} \left[ \varphi \left( \frac{d(W)}{n} \right) \right] \ge n \left( \frac{d}{n} \right)^t = \frac{d^t}{n^{t-1}} . $$
称由$r$个顶点组成的集合$S$是*坏*的，如果$\lvert N(S) \rvert < m$；设$Z$是满足$S \subseteq A$的坏集合的个数。由@eq:drch-subset，一个坏集合包含在$A$中的概率为$(\lvert N(S) \rvert / n)^t \le (m/n)^t$。坏集合至多有$\binom{n}{r}$个，所以$\mathbb{E}[Z] \le \binom{n}{r} (m/n)^t$。由@eq:drch-condition，
$$ \mathbb{E} \bigl[ \lvert A \rvert - Z \bigr] \ge \frac{d^t}{n^{t-1}} - \binom{n}{r} \left( \frac{m}{n} \right)^t \ge a . $$
随机变量以正概率取到至少等于其均值的值。因此，可以固定一个$T$的选取，使得$\lvert A \rvert - Z \ge a$。

从$A$中的每个坏集合里删去一个顶点，记剩下的集合为$U$。至多删去$Z$个顶点，所以$\lvert U \rvert \ge \lvert A \rvert - Z \ge a$。$A$中的每个坏集合都少了一个顶点，因此$U$中不存在由$r$个顶点组成的坏集合。于是$U$中每$r$个顶点都至少有$m$个公共邻居。
:::

::: lean thm:drch-lemma
:::

数$\lvert A \rvert - Z$是整数。因此证明给出一个集合$U$，其大小至少是@eq:drch-condition左端向上取整的值，而这个值可以是$a + 1$。

::: pitfall pit:drch-small-u (顶点少于$r$个的集合)
若$\lvert U \rvert < r$，则$U$中没有$r$个顶点，@thm:drch-lemma的结论无需理由便成立。@sec:drch-embedding中的嵌入需要$\lvert U \rvert \ge r$。因此下面每个应用都取$a \ge r$。
:::

@fig:drch-bad-sets展示了证明中使用@eq:drch-subset的那一步：公共邻居很少的顶点对几乎不会包含在$A$中。

::: figure fig:drch-bad-sets {fig=d4-drch-bad-sets width=1}
两组顶点对$S = \{u, v\}$，共12个顶点，公共邻居用斜体颜色标出。对于$t = 2$个随机顶点行中的顶点，$S$位于它们公共邻域内的概率为$(\lvert N(S) \rvert / 12)^2$。（a）$\lvert N(S) \rvert = 6$，因此概率为$1/4$。（b）$\lvert N(S) \rvert = 2$，因此概率为$1/36$。
:::

## $t$的选择

@eq:drch-condition 的第一项是 $n (d/n)^t$，当 $d$ 是 $n$ 的固定部分时，它随着 $t$ 缓慢下降。第二项下降速度类似于 $(m/n)^t$，当 $m$ 较小时，下降得更快。因此，较小的 $t$ 会留下过多的坏集合，而较大的 $t$ 则会留下过少的顶点。@fig:drch-lemma 展示了一个图的两项情况。

::: figure fig:drch-lemma {fig=d4-drch-lemma width=1}
@eq:drch-condition的两项在$n = 1000$$d = 300$$r = 2$和$m = 20$处，相对于$t$，以对数尺度表示。对于$t = 1$和$t = 2$，差值为负。在$t = 3$处差值最大，为$27 - 3.996 = 23.004$。
:::

::: example ex:drch-million (一个拥有百万个顶点的图)
设 $n = 10^6$, $d = 10^5$, $r = 3$ 和 $m = 100$。对于 $t = 3$，第一项是 $1000$，第二项是 $\binom{10^6}{3} 10^{-12} \approx 166\,666$。对于 $t = 4$，各项为
$$ \frac{10^{20}}{10^{18}} = 100 \qquad \text{and} \qquad \binom{10^6}{3} 10^{-16} \approx 16.67 , $$
差值是$83.33$。对于$t = 5$，差值是$10 - 0.0017 = 9.998$。因此$t = 4$最优，而@thm:drch-lemma与$a = 83$组合构成至少包含83个顶点的集合，其中任意三个顶点都有至少100个公共邻居。证明给出的是84。
:::

对于二部图，我们能比所陈述的引理做得更好。设$G$的两部分为$X$和$Y$，每部分各有$n$个顶点，共有$e$条边。选择$T$在$Y$中，并仅统计$X$中的坏$r$-集。证明与之前相同，只是将@eq:drch-mean-bound代替了詹森步骤，且仅需
$$ n \left( \frac{e}{n^2} \right)^t - \binom{n}{r} \left( \frac{m}{n} \right)^t \ge a . $$ {#eq:drch-bipartite}
然后 $X$ 包含至少 $a$ 个顶点的集合 $U$，其中每 $r$ 个顶点在 $Y$ 中至少有 $m$ 个公共邻居。

## 这个方法作为一个程序

证明是一个包含两个随机步骤和一个修复步骤的算法。

::: algorithm alg:drch-choose (依赖随机选择)
1. 随机且有放回地选择池的$t$个顶点，令$A$为其公共邻域。
2. 按字典序对$A$的每个$r$-子集$S$：若$S$中没有顶点被移除，且$\lvert N(S) \rvert < m$，则移除$S$中最大的顶点。
3. 返回 $T$、$A$以及未被移除的 $A$ 的顶点集合 $U$
:::

这个池是$T$的抽取来源：对于@thm:drch-lemma，是所有顶点；对于@eq:drch-bipartite，是部分$Y$。函数`Choose`在`examples/D4/dependent`中遵循这些步骤。它检验$A$的每个$r$-子集，因此适用于较小的$r$和只有几百个顶点的$A$。

```go file=examples/D4/dependent/dependent.go region=choose
tset = make([]int, t)
for i := range tset {
    tset[i] = pool[rng.IntN(len(pool))]
}
a = g.CommonNeighbors(tset)
gone := make([]bool, len(a))
s := make([]int, r)
Subsets(len(a), r, func(pos []int) bool {
    for i, p := range pos {
        if gone[p] {
            return true
        }
        s[i] = a[p]
    }
    if len(g.CommonNeighbors(s)) < m {
        gone[pos[r-1]] = true
    }
    return true
})
for i, v := range a {
    if !gone[i] {
        u = append(u, v)
    }
}
```

这些测试使用每部分有100个顶点的随机二部图和十个种子。它们检查：$A = N(T)$；$U \subseteq A$；并且$U$中每一对都至少有$m$个公共邻居。第二个测试检查$\lvert U \rvert$在40个种子上的平均值至少为@eq:drch-bipartite。

@fig:drch-sizes将`Choose`的Python版本与@eq:drch-bipartite在一系列密度下进行比较。$\lvert U \rvert$的平均值始终高于该界限。该界限减去$\binom{n}{2} (m/n)^t$，仿佛每一对都是不良的。在这些图表中，不良的配对很少，因此删除步骤几乎没有任何作用。

::: figure fig:drch-sizes {fig=d4-drch-sizes width=1}
随机二部图，每部分有$n = 200$个顶点，边的概率为$p$，在$r = 2$、$m = 10$和$t = 3$条件下，此处对每个$p$的最佳$t$。曲线是带$e = p n^2$的界限@eq:drch-bipartite。点表示在20次运行（种子1至20）中$\lvert U \rvert$的平均值，从$6.85$在$p = 0.3$到$104$在$p = 0.8$。
:::

::: check chk:drch-lemma
1. 在证明中，为什么$U$的任意$r$个顶点都不会少于$m$个公共邻居？
2. 对于$n = 1000$、$d = 300$、$r = 2$和$m = 20$，@thm:drch-lemma及其证明在$t = 3$处给出了什么？
3. 为何较大的$t$并不总是对应更大的集合？
:::
