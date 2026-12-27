---
title: 支配集
---

::: definition def:altr-dominating-set (支配集)
一个顶点集合$D$是图$G$的**支配集**，如果$G$中的每个顶点要么在$D$中，要么与$D$中的某个顶点相邻。图$G$的[支配数]{.idx}$\gamma(G)$是其支配集的最小大小。
:::

::: lean def:altr-dominating-set
:::

所有顶点的集合是支配集，所以$\gamma(G) \le n$。设$\Delta$为最大度。每个顶点至多支配$\Delta + 1$个顶点，所以$\gamma(G) \ge n / (\Delta + 1)$。随机集合的顶点有很多邻居时，它能支配大多数顶点，而修复步骤会补上它漏掉的顶点。

::: theorem thm:altr-dominating (用随机集构造支配集）{lean="none: 一个具有实概率的随机集，以及估计 `(1 - p)^(δ + 1) ≤ exp(-p(δ + 1)`)`; the proof is long"}
设$G$是一个有$n$个顶点且最小度为$\delta$的图，则
$$ \gamma(G) \le \frac{n \bigl( 1 + \ln(\delta + 1) \bigr)}{\delta + 1} . $$ {#eq:altr-dominating}
:::

::: proof
设 $0 \le p \le 1$，并将每个顶点独立地以概率 $p$放入集合 $X$中。设 $Y$为那些不在 $X$中且在 $X$中没有邻接顶点的顶点集合。则 $X \cup Y$支配 $G$：位于 $X \cup Y$外部的顶点不在 $Y$中，因此它在 $X$中有邻接顶点。

$\lvert X \rvert$的平均值是$np$。顶点$v$属于$Y$，当且仅当$v$和它的$\deg(v)$个邻点都在$X$之外。这是$\deg(v) + 1 \ge \delta + 1$个不同的顶点，所以利用$1 - p \le e^{-p}$，
$$ \mathbb{P}(v \in Y) = (1 - p)^{\deg(v) + 1} \le (1 - p)^{\delta + 1} \le e^{-p (\delta + 1)} . $$
由期望的线性性，
$$ \mathbb{E} \lvert X \cup Y \rvert \le \mathbb{E} \lvert X \rvert + \mathbb{E} \lvert Y \rvert \le np + n e^{-p (\delta + 1)} . $$
取$p = \ln(\delta + 1) / (\delta + 1)$，它属于$[0, 1]$，因为$\ln x \le x$。于是$e^{-p(\delta + 1)} = 1/(\delta + 1)$，右边是界@eq:altr-dominating。存在某个结果使$\lvert X \cup Y \rvert$不超过均值，而它是一个支配集，大小不超过这个数。
:::

$p$的值来自$np + n e^{-p (\delta + 1)}$的导数，该导数在这个$p$处为零。这里的修正过程是添加顶点，而不是删去顶点。@fig:altr-dominating展示了这两步。

::: figure fig:altr-dominating {fig=d4-altr-dominating width=1}
在$7 \times 7$网格上应用随机方法，其中$\delta = 2$，$p = \ln 3 / 3 \approx 0.37$。(a) 随机集$X$用强调色标出，漏掉的顶点画成空心。(b) 修复步骤补上漏掉的顶点，$X \cup Y$支配整个网格。
:::

::: example ex:altr-cube (立方体图)
立方体图$Q_7$的顶点是$n = 128$个$\{0, 1\}^7$中的词，两个词只差一个位置时相邻。它是 7-正则的，所以由@thm:altr-dominating得
$$ \gamma(Q_7) \le \frac{128 (1 + \ln 8)}{8} \approx 49.3 , $$
以及$\gamma(Q_7) \le 49$。下界是$n / (\Delta + 1) = 16$，而真实值是 16。长度为 7 的汉明码有 16 个码字，$\{0, 1\}^7$中每个词与其中恰好一个码字的汉明距离至多为 1。所以在这个图上，随机方法损失了大约 3 倍的因子，而这个图的结构比一般图丰富得多。
:::

证明本身也是一种算法。

::: algorithm alg:altr-dominating (随机支配集)
1. 将每个顶点以概率$p = \ln(\delta + 1)/(\delta + 1)$放入$X$，彼此独立
2. 设$Y$为位于$X$外部且在$X$中无邻点的顶点集合。
3. 返回 $X \cup Y$
:::

```go file=examples/D4/deletion/deletion.go region=dominating
in := make([]bool, g.N)
for v := 0; v < g.N; v++ {
    if rng.Float64() < p {
        in[v] = true
        x = append(x, v)
    }
}
for v := 0; v < g.N; v++ {
    if in[v] {
        continue
    }
    covered := false
    for _, w := range g.Neighbors(v) {
        if in[w] {
            covered = true
            break
        }
    }
    if !covered {
        y = append(y, v)
    }
}
return x, y
```

输出的平均大小不超过这个界，如果某次运行得到更大的集合，可以重复运行。

## 贪心法

贪心法不需要随机选择。它在每一步添加一个能支配最多尚未被支配顶点的顶点。

::: algorithm alg:altr-greedy-dominating (贪心支配集)
1. 设$D$为空，称所有顶点为未被支配的。
2. 当存在未被支配的顶点时：选一个顶点$v$，使得$v$成立，并且它和它的邻点合起来包含最多未被支配的顶点；把$v$加入$D$，并称$v$及其邻点为已支配
3. 返回 $D$
:::

```go file=examples/D4/deletion/deletion.go region=greedy-dominating
dominated := make([]bool, g.N)
left := g.N
var d []int
for left > 0 {
    best, gain := -1, -1
    for v := 0; v < g.N; v++ {
        c := 0
        if !dominated[v] {
            c++
        }
        for _, w := range g.Neighbors(v) {
            if !dominated[w] {
                c++
            }
        }
        if c > gain {
            best, gain = v, c
        }
    }
    d = append(d, best)
    for _, w := range append([]int{best}, g.Neighbors(best)...) {
        if !dominated[w] {
            dominated[w] = true
            left--
        }
    }
}
return d
```

::: proposition prop:altr-greedy-dominating (贪心界) {lean="none: an algorithm and its analysis; algorithms are not modeled"}
设$G$有$n$个顶点，最小度为$\delta$。@alg:altr-greedy-dominating返回一个支配集，其大小小于
$$ 1 + \frac{n \bigl( 1 + \ln(\delta + 1) \bigr)}{\delta + 1} $$
个顶点
:::

::: proof
设$u_i$为经过$i$步后尚未被支配的顶点数，因此$u_0 = n$。对于顶点$v$，设$c(v)$为$v$及其邻点中尚未被支配的顶点数。一个尚未被支配的顶点$w$会在$v = w$中计入$c(v)$，也会在$v$（$w$的每个邻点）处被计入，因此至少被计$\delta + 1$次。所以，对所有$n$个顶点求$c(v)$之和，结果至少为$u_i (\delta + 1)$，于是贪心选择满足$c(v) \ge u_i (\delta + 1)/n$。因此
$$ u_{i + 1} \le u_i \left( 1 - \frac{\delta + 1}{n} \right) , \qquad u_i \le n \left( 1 - \frac{\delta + 1}{n} \right)^i \le n e^{-i (\delta + 1)/n} . $$
在第$i$步之后，每一步至少新支配一个顶点，所以该方法至多经过$i + u_i$步就会停止。取$i = \lceil n \ln(\delta + 1)/(\delta + 1) \rceil$。于是$u_i \le n/(\delta + 1)$，并且$D$的大小至多为$i + u_i < 1 + n \ln(\delta + 1)/(\delta + 1) + n/(\delta + 1)$。
:::

因此，贪心法结果的大小比@thm:altr-dominating的界多至多一个顶点，而且它的证明与随机方法的证明相近。@fig:altr-dominating-greedy在随机图上比较了这两种方法。实际应用中，贪心法得到的集合更小。

::: figure fig:altr-dominating-greedy {fig=d4-altr-dominating-greedy width=1}
图$G(400, q)$的支配集大小（以$n$表示），与最小度$\delta$的关系。曲线是@thm:altr-dominating的界。空心点表示对随机方法运行20次所得结果的平均大小，实心点表示贪心法所得集合的大小。图中程序使用了固定的随机种子。
:::

## 这个界是紧的。

对于固定的$\delta$，@thm:altr-dominating的界对某些图是接近实际的。N. Alon 用随机构造证明了这一点[@alon1990]。

::: proposition prop:altr-dominating-sharp (阿隆) {lean="none: a random construction with an asymptotic bound; the proof is long"}
对每个$\delta \ge 1$，都存在最小度为$\delta$、顶点数$n$可以任意大的图$G$，使得
$$ \gamma(G) \ge (1 + o(1)) \frac{n \ln(\delta + 1)}{\delta + 1} , $$
其中$o(1)$在$\delta \to \infty$时趋于0。
:::

我们不证明它。因此因子$\ln(\delta + 1)$是必需的，随机方法和贪心法在相差因子$1 + o(1)$的意义下都是最优的。

::: check chk:altr-dominating
1. 对圈$C_{30}$计算@thm:altr-dominating给出的界，并与$\gamma(C_{30}) = 10$比较。
2. 为什么证明中要加入集合$Y$，而不像@sec:altr-independent那样移除顶点？
3. 在@prop:altr-greedy-dominating的证明中，为什么每一步至少新支配一个顶点？
:::
