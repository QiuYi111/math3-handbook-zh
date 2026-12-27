---
title: 二部扩张图
---

对于位置集合$S$，设$N(S)$为至少与$S$中一个位置相连的校验组成的集合。如果所有位置的点度都是$c$，那么$|N(S)| \le c|S|$。我们希望这样的图：对所有小集合，它的边数都接近这个上界。

::: definition def:expc-expander (二部扩张图)
设$c \ge 1$、$0 < \gamma \le 1$和$0 < \alpha < 1$。如果有$n$个位置、每个位置的点度都是$c$的二部图满足下面的条件，就称它为$(c, \gamma, \alpha)$ **二部扩张图**：
$$ |N(S)| > \alpha c |S| \quad \text{for every nonempty set } S \text{ of at most } \gamma n \text{ positions.} $$ {#eq:expc-expansion}
:::

::: lean def:expc-expander
:::

对于单个位置，这个条件成立，因为$|N(S)| = c$。对于$\gamma n < 1$，这个条件是空的。它对大的集合不可能成立，因为$|N(S)| \le m$。如果$\alpha$接近1，小集合中几乎没有任何两条边会连到同一个校验。

## 唯一邻点

::: definition def:expc-unique-neighbour (唯一邻点)
设$S$为位置集合。$S$的**唯一邻点**是指只与$S$中一个位置相连的校验。
:::

::: lean def:expc-unique-neighbour
:::

::: theorem thm:expc-unique (扩张性给出唯一邻点)
设$G$是一个$(c, \gamma, \alpha)$二部扩张图，且$\alpha \ge 1/2$。那么每个元素不超过$\gamma n$个的非空位置集合$S$，都有超过$(2\alpha - 1)c|S|$个唯一邻点。特别地，它至少有一个唯一邻点。
:::

::: proof
设$u$为$S$的唯一邻点数（@fig:expc-expansion画出了一个满足$u = 6$的集合）。$N(S)$中其余$|N(S)| - u$个校验，每个都至少有两条边连到$S$。在$S$处共有$c|S|$条边，所以
$$ c|S| \ge u + 2(|N(S)| - u) = 2|N(S)| - u . $$
因此，由@eq:expc-expansion得$u \ge 2|N(S)| - c|S| > (2\alpha - 1)c|S|$。对于$\alpha \ge 1/2$，这至少为 0，所以$u > 0$。
:::

::: lean thm:expc-unique
:::

::: figure fig:expc-expansion {fig=d5-expc-expansion width=0.72}
四个三度位置（实心点）以及它们在校验中的九个邻点。六个邻点是唯一邻点（画成双圈），另有三个校验各与两条边相连。证明中计算了这12条边：$6 + 2 \cdot 3 = 12$。
:::

::: example ex:expc-lines (由点和线构成的图)
位置是平面$\mathbb{F}_{13}^2$中的169个点$(x, y)$。校验是143条直线$y + ix = b$，满足$0 \le i \le 10$和$b \in \mathbb{F}_{13}$。将每个点与包含它的直线相连。每个点对每个$i$都恰好位于一条直线上，所以$c = 11$，而每条直线上有13个点。

两个点至多位于同一条直线上。依次把集合$S$中的点加入。第$r$个点至少带来$11 - (r - 1)$条新直线，于是当$s = |S|$时
$$ |N(S)| \ge 11s - \frac{s(s - 1)}{2} . $$
这严格大于$\frac{3}{4} \cdot 11s$当且仅当$s - 1 < 11/2$，即当$s \le 6$时。因此该图是$(11, 6/169, 3/4)$二部扩张图。程序发现这143个校验的秩是133，所以这个码的维数是36。
:::

## 寻找邻点很少的集合

集合$S$的损失是$c|S| - |N(S)|$。要找出精确的扩张性，我们需要找出所有大小为$s$且损失大的集合。这样的集合共有$\binom{n}{s}$个，但我们不必全部检查。由@exr:expc-peel，含$r \ge 2$个位置且损失为$\ell$的集合，总有某个位置，去掉它后损失至少为$\ell - \lfloor 2\ell/r \rfloor$。因此，我们可以每次添加一个位置来构造集合。

::: algorithm alg:expc-expansion (所有损失较大的集合)
1. 输入：一个所有位置的点度都是$c$的图，一个大小$s \ge 1$和一个损失$\ell_s \ge 0$
2. 对于$r = s, \dots, 2$：$\ell_{r-1} = \ell_r - \lfloor 2\ell_r/r \rfloor$
3. 如果$\ell_1 \le 0$，列表包含所有集合$\{i\}$；如果$\ell_1 > 0$，列表为空
4. 对$r = 2, \dots, s$：把列表替换为所有这样的集合$S \cup \{i\}$：其中$S$属于原列表，$i \notin S$，且损失至少为$\ell_r$
5. 输出：列表
:::

在程序中，`shared[i]`是$i$在$N(S)$中的校验数，而`need[r]`是$\ell_r$。

```go file=examples/D5/expander/expander.go region=search
for r := 2; r <= s; r++ {
    var larger [][]int
    seen := map[string]bool{}
    for _, set := range sets {
        near := neighbours(g, set)
        shared := make([]int, len(g.Left)) // how many checks of i are in near
        for j := range near {
            for _, i := range g.Right[j] {
                shared[i]++
            }
        }
        for i := range g.Left {
            if c*(r-1)-len(near)+shared[i] < need[r] || slices.Contains(set, i) {
                continue
            }
            t := append(slices.Clone(set), i)
            slices.Sort(t)
            if k := key(t); !seen[k] {
                seen[k] = true
                larger = append(larger, t)
            }
        }
    }
    sets = larger
}
```

对于$G_{1000}$，这一搜索给出了$|N(S)|$在$|S| = 1, \dots, 6$时的精确最小值。它们依次是$5, 7, 10, 13, 16$和$19$。数值7来自一对位置，它们有三个共同的校验。这对位置在原比值$|N(S)|/(5|S|)$中为$0.7$，因此当$\alpha = 3/4$且$\gamma n \ge 2$时，$G_{1000}$不是扩张图。对更大的集合，搜索时间太长。改用贪心搜索能得到邻点很少的集合，但只能给出最小比值（@fig:expc-random）的上界。

::: figure fig:expc-random {fig=d5-expc-random width=0.9}
某个大小的集合中最小的比值$|N(S)|/(c|S|)$，在三个随机$(c, 2c)$-正则图中的上界，其中$n = 1000$。这些集合来自从全部1000个起点出发的贪心搜索。当$c = 5$且$|S| \le 6$时，这些值是精确的。
:::

## 随机图具有扩张性

小集合可能运气不好，正如$G_{1000}$中的那一对位置所示。当$n$较大且$c \ge 5$时，这种情况发生的概率很小，即使$\alpha = 3/4$也是如此。

::: theorem thm:expc-random (随机图是扩张图) {lean="none: a union bound over all sets of positions in a random bipartite graph with limits; the proof is long"}
设$c \ge 2$、$\beta > 0$和$0 < \alpha < 1 - 1/c$。存在一个$\gamma \in (0, 1]$，具有如下性质：设$m = \lceil \beta n \rceil$，并独立、均匀地将每个位置$n$连接到$m$个校验中的$c$个不同校验。当$n \to \infty$时，这个图是$(c, \gamma, \alpha)$二部扩张图的概率趋于1。
:::

::: proof
设 $\delta = (1 - \alpha)c - 1$，因此 $\delta > 0$。设 $n$足够大，使得 $m \ge c$。我们稍后选择 $\gamma$，满足 $\alpha c \gamma \le \beta$。

*固定大小。* 设$1 \le s \le \gamma n$和$t = \lfloor \alpha c s \rfloor$，于是$t \le \beta n \le m$。设$p_s$为存在某个大小为$s$的集合$S$满足$|N(S)| \le \alpha c s$的概率。那么$N(S)$包含在由$t$个校验组成的某个集合$T$中。当$t < c$时，这是不可能的。当$t \ge c$时，固定$S$和$T$。一个位置的校验全在$T$中的概率是$\binom{t}{c}/\binom{m}{c} \le (t/m)^c$，所以全部$s$个位置都满足这一点的概率至多为$(t/m)^{cs}$。对某一对$(S, T)$发生这种情况的概率，至多是这类对的期望个数（@eq:dp-count-mean），所以
$$ p_s \le \binom{n}{s} \binom{m}{t} \Bigl( \frac{t}{m} \Bigr)^{cs} . $$ {#eq:expc-union}
由于 $b^b/b! \le e^b$，我们有 $\binom{a}{b} \le (ea/b)^b$。则右边至多为
$$ \Bigl( \frac{en}{s} \Bigr)^{s} e^{t} \Bigl( \frac{t}{m} \Bigr)^{cs - t} . $$
这里$t \le \alpha c s$，所以$cs - t \ge (1 - \alpha)cs$。并且$t/m \le \alpha c s/(\beta n) \le 1$。所以
$$ p_s \le \Bigl[ K \Bigl( \frac{s}{n} \Bigr)^{\delta} \Bigr]^{s} , \qquad K = e^{1 + \alpha c} \Bigl( \frac{\alpha c}{\beta} \Bigr)^{(1 - \alpha)c} . $$ {#eq:expc-term}

*所有大小。* 选取$\gamma$足够小，使得也有$K \gamma^{\delta} \le 1/2$。当$s \le \sqrt{n}$时，括号内的量至多为$\varepsilon_n = K n^{-\delta/2}$。当$\varepsilon_n \le 1/2$时，这些$p_s$之和至多为$\varepsilon_n + \varepsilon_n^2 + \dots \le 2\varepsilon_n$。当$\sqrt{n} < s \le \gamma n$时，有$p_s \le 2^{-s}$，这些$p_s$之和至多为$2 \cdot 2^{-\sqrt{n}}$。两个界都趋于0。
:::

条件$\alpha < 1 - 1/c$是必要的，至少对正则图是如此（@exr:expc-cycles）。所以$\alpha \ge 3/4$需要$c \ge 5$，而$\alpha \ge 1/2$需要$c \ge 3$。证明中的$\gamma$很小。当$\beta = 1/2$和$\alpha = 3/4$时，对于$c = 10$和$2.2 \cdot 10^{-4}$，它分别约为$2.4 \cdot 10^{-5}$和$c = 20$。

该定理并不给出某一个特定的图，其中也不包含对性质@eq:expc-expansion的快速检验方法。已知有显式构造的图。下面一条陈述是M. Capalbo、O. Reingold、S. Vadhan和A. Wigderson的一个定理，这里不证明。

::: proposition prop:expc-capalbo (显式扩张图定理) {lean="none: the construction of Capalbo, Reingold, Vadhan and Wigderson is not in Mathlib; the book gives no proof"}
设$0 < \varepsilon < 1$和$0 < \beta \le 1$。存在$c$和$\gamma > 0$，以及一个算法：对无限多个$n$，它构造出一个$(c, \gamma, 1 - \varepsilon)$二部扩张图，有$n$个位置和至多$\beta n$个校验。它的运行时间是$n$的多项式。
:::

这可由[@capalbo2002, 定理7.1]推出，此时比值$n/m$为常数，且$\varepsilon$为常数。当$\alpha$接近1时，这类图称为无损耗扩张图。

::: check chk:expc-expanders
1. 在@ex:expc-lines中，设$S$有3个点。关于唯一邻居的个数，例子的界和@thm:expc-unique（需要$\alpha \ge 1/2$）说明了什么？
2. 一个图满足$c = 3$，且有两个位置具有相同的三个校验。对于哪些$\alpha$，它可以是一个满足$\gamma n \ge 2$的$(3, \gamma, \alpha)$双部扩张图？
3. 对于哪些$c$，需要$\alpha < 1 - 1/c$的@thm:expc-random能给出满足$\alpha = 0.9$的扩张图？
:::
