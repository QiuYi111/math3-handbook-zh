---
title: 国王与得分
---

比赛会排名选手，但往往没有公平的排名：在长度为3的有向环中，每位选手胜一场、负一场。本节探讨得分能说明什么问题。获胜场次最多的选手几乎战胜了所有人，可能的得分列表有一个简单的检验方法。

## 国王

::: definition def:dig-king (国王)
一个竞赛图 $T$ 的**国王**是指一个顶点 $v$，它可以通过长度至多为 2 的有向路径到达图中的每一个其他顶点。因此，对于每个顶点 $w \ne v$，要么存在一个顶点 $v \to w$，要么存在一个顶点 $v \to x \to w$，其中 $x$ 是某个顶点。
:::

::: lean def:dig-king
:::

兰兰在1953年研究了母鸡的啄食顺序[@landau1953]。他发现总是赢的母鸡是国王。

::: theorem thm:dig-landau-king (兰兰国王定理)
在每一场锦标赛中，度数最大的顶点是一个国王。
:::

::: proof
设$v$得分最高，设$w \ne v$是不被$v$击败的顶点，因此$w \to v$。假设没有被$v$击败的顶点能击败$w$。则$w$击败了每一个被$v$击败的顶点，也击败了$v$。所以$s(w) \ge s(v) + 1$，与$v$的选择矛盾。故$v \to x \to w$对某个$x$成立。
:::

::: lean thm:dig-landau-king
:::

@fig:dig-king展示了从一个国王出发的路径。一个竞赛图可能有多个国王：在长度为3的有向环中，所有三个顶点都是国王。一个能击败所有其他顶点的顶点是唯一的国王。如果没有任何一个顶点能击败所有其他顶点，则至少存在三个国王（@exr:dig-three-kings）。

::: figure fig:dig-king {fig=d3-dig-king width=0.62}
一个六个顶点的竞赛图。王$v$的得分最大，为 3。它沿粗弧击败$a$、$b$和$c$，并沿虚线路径$v \to a \to d$和$v \to b \to e$到达$d$和$e$，而这两者击败$v$。其余弧为细线。
:::

## 得分序列

::: definition def:dig-score-sequence (成绩序列)
**得分序列**是关于$n$个顶点的竞赛图中各得分按递增顺序排列的列表，$s_1 \le s_2 \le \dots \le s_n$。
:::

::: lean def:dig-score-sequence
:::

分数满足一个简单的必要条件。任意$k$个顶点彼此之间进行$\binom{k}{2}$场游戏，每场游戏会将一个积分分配给$k$中的某一人。因此，$k$个最小的分数之和至少为$\binom{k}{2}$。兰兰证明了这个条件是充分的。

::: theorem thm:dig-landau-scores (兰兰关于得分序列的定理) {lean="none: Mathlib has no tournaments and no score sequences; the proof is long"}
整数$0 \le s_1 \le s_2 \le \dots \le s_n$是某个单向锦标赛的得分序列当且仅当
$$ \sum_{i=1}^{k} s_i \ge \binom{k}{2} \quad \text{for } k = 1, \dots, n, \quad \text{with equality for } k = n . $$ {#eq:dig-landau}
:::

::: proof
我们上面已证明该条件是必要的。对于逆命题，设$s_i$满足@eq:dig-landau，并取顶点$1, \dots, n$。我们寻找一个$K_n$的定向，使得顶点$i$恰好赢得$s_i$场游戏。构造一个二部图$H$。其一侧$X$对应每一对顶点$\{u, v\}$（即一场游戏），每个配对对应一个顶点。另一侧$Y$包含每个顶点$v$的$s_v$个副本。游戏$\{u, v\}$与$u$的所有副本以及$v$的所有副本相邻。

我们检验霍尔条件（@thm:hall）对于$X$的情况。设$S$为一组游戏，设$U$为参与这些游戏的顶点集合，其中$\lvert U \rvert = k$成立。$S$的邻居都是$U$中顶点的复制，因此
$$ \lvert N(S) \rvert = \sum_{v \in U} s_v \ge s_1 + \dots + s_k \ge \binom{k}{2} \ge \lvert S \rvert . $$
第一个不等式成立，因为$s_1, \dots, s_k$是$k$最小的值，最后一个不等式成立，因为$S$的游戏是成对包含在$U$中的。所以$H$存在一个匹配，覆盖$X$。两边各有$\binom{n}{2}$个顶点，由$k = n$的等式可知，该匹配也覆盖了$Y$。设每场游戏的胜者是其匹配到的顶点的副本。那么顶点$v$恰好赢得$s_v$场与它的副本匹配的游戏。
:::

测验只需排序和一次遍历。函数`Landau`在`examples/D3/digraph`中实现了这一点，且该测验在所有顶点数不超过六个的锦标赛上运行它。

```go file=examples/D3/digraph/digraph.go region=landau
s = slices.Sorted(slices.Values(s))
sum := 0
for k, x := range s {
    sum += x
    if sum < (k+1)*k/2 { // the k+1 smallest scores
        return false
    }
}
n := len(s)
return sum == n*(n-1)/2
```

该条件说明，得分序列位于传递tournament的阶梯形$0, 1, \dots, n - 1$之上，以部分和的意义而言。@fig:dig-landau展示了四个顶点上的四个得分序列。一个tournament是强的，当且仅当每个部分和与$k < n$相比严格大于$\binom{k}{2}$（@exr:dig-strong-scores）。

::: figure fig:dig-landau {fig=d3-dig-landau width=0.9}
四个顶点的单向图的四组高度序列，以列的形式展示为$s_1, \dots, s_4$。虚线轮廓是传递单向图的阶梯形$0, 1, 2, 3$。每组序列的部分和均不小于阶梯形的对应值，总和均为6。
:::

## 循环三角形与传递性片段

得分也统计长度为3的有向环，即[循环三角形]{.idx}。三个顶点要么构成一个循环三角形，要么构成一个传递性单循环。传递性单循环中恰好有一个顶点击败另外两个顶点。一个顶点$v$击败恰好$\binom{s(v)}{2}$对顶点。因此，循环三角形的个数是
$$ \binom{n}{3} - \sum_{v} \binom{s(v)}{2} . $$ {#eq:dig-cyclic-triangles}
由凸性可知，当分数尽可能相等时，总和最小，因此分数序列决定了比赛结果与排名之间的偏离程度。

每个包含$n$个顶点的单向竞赛图都包含一个包含$1 + \lfloor \log_2 n \rfloor$个顶点的传递子图。确实，某个顶点$v$的得分至少为$(n - 1)/2$，即平均值，因此它击败了至少$\lfloor n/2 \rfloor$个顶点。取$v$，并由归纳法得到在$v$所击败的顶点中存在一个传递子图。这个界限具有正确的数量级。在一个随机的单向竞赛图中，每场比赛以公平硬币决定，平均而言包含
$$ \binom{n}{k} \, k! \, 2^{-\binom{k}{2}} < \left(n \, 2^{-(k-1)/2}\right)^{k} $$
关于$k$个顶点的传递性单向图。对于$k \ge 2 \log_2 n + 2$而言，其值小于1，因此根据第一阶原理（@prop:dp-first-moment），存在某个单向图不含此类结构。

::: check chk:dig-kings-scores
1. $(0, 2, 2, 2)$是一个成绩序列吗？$(0, 0, 3, 3)$呢？
2. 找出在$\{1, 2, 3, 4\}$中击败所有其他选手且满足$2 \to 3 \to 4 \to 2$的冠军。
3. 使用@eq:dig-cyclic-triangles计算一个五顶点比赛中所有得分均为2的循环三角形的数量。
:::
