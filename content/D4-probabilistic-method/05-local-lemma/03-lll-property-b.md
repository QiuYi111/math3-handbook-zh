---
title: 超图与 k-SAT（布尔可满足性问题）
---

第一章证明了，边数少于$2^{k - 1}$的$k$-一致超图具有性质 B（@thm:fmm-property-b-lower）。局部引理对边数没有限制。它只要求每条边与其他边相交的数量很少。

## 性质 B

::: theorem thm:lll-property-b (交集少就能得到性质 B) {lean="none: rests on cor:lll-symmetric"}
设$k \ge 2$，并设$H$是有限的$k$-一致超图，其中每条边至多与$d$条其他边相交。若
$$ e (d + 1) \le 2^{k - 1} , $$ {#eq:lll-property-b}
则$H$具有性质B。
:::

::: proof
为每个顶点独立且均匀地染上两种颜色之一。对每条边$E$，设$A_E$为事件“$E$是单色的”。则$\mathbb{P}(A_E) = 2 \cdot 2^{-k} = 2^{1 - k}$。事件$A_E$由$E$的顶点颜色决定。由@lem:lll-variables，把两条边相交的事件连起来的图是一个事件依赖图，其度至多为$d$。现在，@eq:lll-property-b是取$p = 2^{1 - k}$时的@eq:lll-symmetric，而@cor:lll-symmetric给出一种着色，其中没有单色边。
:::

当$k = 10$时，条件允许$d \le 2^9/e - 1 \approx 187.4$，所以每条边可以与其他 187 条边相交，而边数没有限制。若每个顶点至多属于$\Delta$条边，则每条边至多与其他$k(\Delta - 1)$条边相交。当$\Delta$约为$2^{k - 1}/(ek)$时，定理成立（@exr:lll-property-b-degree）。

当$k$很小时，即使存在好的着色，条件也可能不成立。在@ex:lll-ring中，$k = 4$且$d = 2$，并且$3e \approx 8.15 > 8$。用@ex:lll-ring-weights中的权重，一般引理可以处理它。@prop:fmm-m3（芬诺平面）中$k = 3$且$d = 6$，并且$7e \approx 19.0 > 4$；它没有性质 B，所以任何形式的引理都不能用于它。

这个证明没有给出找出着色的方法。下面的搜索会不断重新着色一条坏边，直到没有坏边为止。@thm:lll-moser-tardos表明，在@eq:lll-property-b下它会停止。对有$m$条边且$d \ge 1$的超图，它平均至多重采样$m/d$次。

::: algorithm alg:lll-hypergraph-coloring (通过重采样对超图进行着色)
1. 为每个顶点独立且均匀地着色 0 或 1
2. 当存在单色边时，按固定顺序取第一条这样的边，并独立且均匀地重新着色它的$k$个顶点
3. 返回这个着色
:::

程序`ColorHypergraph`为每条边创建一个事件，并把列表传给`Resample`，即@alg:lll-resample中的一般循环。每个事件的闭包保存它自己的边`f`。

```go file=examples/D4/locallemma/locallemma.go region=hypergraph
events := make([]Event, len(edges))
for i, f := range edges {
    events[i] = Event{Vars: f, Holds: func(x []int) bool { return Monochromatic(f, x) }}
}
return Resample(n, 2, events, maxSteps, rng)
```

## 满足公式

$k$-SAT 的公式有布尔变量$x_1, \dots, x_n$和一个子句列表。每个子句是$k$个文字的“或”，这些文字涉及$k$个不同的变量；文字是变量$x_j$或其否定$\neg x_j$。当每个子句都至少有一个真文字时，给变量赋 0 和 1 值的一种方式就满足该公式。对子句变量的$2^k$种赋值中，恰有一种会使该子句不成立。

::: theorem thm:lll-ksat (可满足公式) {lean="none: rests on cor:lll-symmetric"}
设$k \ge 2$。若$k$-SAT 公式的每个子句都至多与$d$个其他子句共享一个变量，并且
$$ e (d + 1) \le 2^{k} , $$ {#eq:lll-ksat}
那么这个公式是可满足的。
:::

::: proof
为每个变量独立且均匀地赋予 0 或 1 的值。对于一个子句 $C$，令 $A_C$ 表示 $C$ 被违反的事件。只有 $C$ 的 $k$ 变量的一个赋值会使其被违反，因此 $\mathbb{P}(A_C) = 2^{-k}$。事件 $A_C$ 由 $C$ 的变量决定。根据 @lem:lll-variables，当两个事件的子句共享一个变量时，连接它们的图是一个事件的依赖图。该图的度数最多为 $d$，且 @eq:lll-ksat 等于 @eq:lll-symmetric 与 $p = 2^{-k}$。根据 @cor:lll-symmetric，存在一种赋值不会违反任何子句。
:::

有$m < 2^k$个子句的公式可由并界法证明可满足，因为不成立子句的平均数为$m 2^{-k} < 1$。@thm:lll-ksat对子句数没有限制。当每个变量至多属于$2^k/(ek)$个子句时，它的条件成立（@exr:lll-ksat-variable-degree）。

::: example ex:lll-ksat-small (4-SAT 的公式)
公式@fig:lll-ksat有10个变量和6个四元子句。每个子句最多与$d = 4$个其他子句共享一个变量，且$e \cdot 5 = 13.6 \le 16$，因此@thm:lll-ksat适用。在权重$x_C = 1/5$、@eq:lll-general下，$2^{-4} = 0.0625 \le \frac{1}{5} (4/5)^4 \approx 0.082$成立。所以根据@eq:lll-product，至少有$0.8^6 \approx 0.262$个在1024种赋值中满足该公式，至少有269个。对所有赋值的统计得664个。
:::

::: figure fig:lll-ksat {fig=d4-lll-ksat width=1}
变量为$x_1, \dots, x_{10}$、含6个子句$C_1, \dots, C_6$的4-SAT公式，以二分图画出。每个子句与它的4个变量相连：文字$x_j$用实线，$\neg x_j$用虚线。每个子句最多与另外$d = 4$个子句共享一个变量，且$e \cdot 2^{-4} (d + 1) \approx 0.85 \le 1$。在$2^{10} = 1024$种赋值中，有664种满足该公式。
:::

搜寻@alg:lll-hypergraph-coloring也适用于公式。

::: algorithm alg:lll-ksat (通过重采样满足一个公式)
1. 给每个变量独立且均匀地赋值为 0 或 1。
2. 只要还有子句不满足，就取第一个不满足的子句，独立且均匀地给其$k$变量赋新值
3. 返回赋值
:::

在程序中，`Literal`是一个带符号的变量，而`Violated`用于测试一个子句中的所有文字是否都为假。

```go file=examples/D4/locallemma/locallemma.go region=ksat
events := make([]Event, len(clauses))
for i, c := range clauses {
    vars := make([]int, len(c))
    for j, l := range c {
        vars[j] = l.Var
    }
    events[i] = Event{Vars: vars, Holds: func(x []int) bool { return Violated(c, x) }}
}
return Resample(n, 2, events, maxSteps, rng)
```

## 逻辑中的可满足性 {#sec:lll-link-f2 link=F2}

F2 把合取范式公式写成子句的“与”，每个子句是文字的“或”。当某个真值赋值使公式为真时，公式可满足。@thm:lll-ksat是一种只检查子句如何重叠的可满足性检验，不检查文字的正负号。

## 难公式与易公式 {#sec:lll-link-d12 link=D12}

D12 证明了 CNF SAT 和 3-SAT 是 NP-完全问题，因此目前没有适用于所有公式的已知快速算法。@alg:lll-ksat在@thm:lll-ksat中的公式上很快：对于$m$个子句和$d \ge 1$，平均重采样次数至多为$m/d$。对于$k = 3$，该定理要求$d \le 1$，而这类公式本来就容易（@exr:lll-3sat-dependencies）。

::: check chk:lll-property-b
1. 对于$k = 6$，@thm:lll-property-b允许的最大$d$是多少？
2. 为什么一个包含不同变量的$k$个文字的子句被违反的概率恰好是$2^{-k}$？如果一个子句同时包含$x_1$和$\neg x_1$，情况会如何变化？
3. 一个$5$-均匀超图有1000条边，且每条边最多与另外4条边相交。下列@thm:fmm-property-b-lower和@thm:lll-property-b中哪一个表明它具有性质B？
:::
