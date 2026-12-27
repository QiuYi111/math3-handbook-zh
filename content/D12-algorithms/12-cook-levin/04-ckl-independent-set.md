---
title: 独立集、团与覆盖
---

## 构件

从 3-SAT 到图问题的归约必须表达两种选择。每个变量在两种取值中选一个，每个子句选一个使它为真的文字。本章的归约为每个变量和每个子句构造目标实例的一小块，再把这些小块连起来，使它们的选择一致。这样的一小块叫**构件**（gadget）。归约的功夫在于构件，证明它确实有效则是逐个检验构件。

第一个归约只需要一个构件：每个子句一个三角形。

## 从 3-SAT 到独立集

设$\varphi$是 3-SAT 公式，子句为$C_1, \dots, C_m$。图$G_\varphi$为每个子句的每个文字设一个顶点，所以共有$3m$个顶点。它有两种边：

1. 每个子句的三个顶点构成一个三角形；
2. 两个文字互为否定（$x_i$和$\neg x_i$）且在不同子句中时，对应顶点相连。

该归约把$\varphi$映射到二元组$(G_\varphi, m)$。@fig:ckl-independent-set画出了贯穿全章的例子（@ex:ckl-running）的图。

::: figure fig:ckl-independent-set {fig=d12-ckl-independent-set width=0.85}
运行示例的图$G_\varphi$。每个子句是一个三角形，相反的文字相连。三个填色的顶点，$x_1$在$C_1$中，$x_2$在$C_2$中，以及$\neg x_3$在$C_3$中，构成一个独立集，它们来自赋值$x_1 = x_2 = 1$，$x_3 = 0$。
:::

::: proposition prop:ckl-independent-set (独立集问题是NP完全的) {lean="none: this library has only the equivalence with satisfiability, not that the problem is NP-complete"}
$\varphi$可满足当且仅当$G_\varphi$存在大小为$m$的独立集。因此，INDEPENDENT-SET 是 NP完全问题。
:::

::: proof
设赋值满足$\varphi$。在每个子句中选择一个它为真的文字，并令$I$为这$m$个所选顶点组成的集合。其中两个顶点来自不同的三角形。它们不是相反文字，因为两个文字都为真。所以$I$是独立的。

反过来，设$I$是$m$个顶点的独立集。一个三角形最多包含$I$的一个顶点，因此每个三角形恰好包含一个顶点。$I$中的文字不包含相反对。因此，使$I$中每个文字为真的赋值是明确定义的。给其他变量任意赋值。这样会使每个子句中至少有一个文字为真，从而满足$\varphi$。该图有$3m$个顶点和$O(m^2)$条边，并可在多项式时间内构造。根据第11章，独立集问题属于NP，因此由@thm:npc-complete-in-p可知它是NP完全问题。
:::

```go file=examples/D12/sat/reduce.go region=three-sat-to-independent-set
m := len(f.Clauses)
g := np.NewGraph(3*m, nil) // the vertex 3j+t is the literal t of the clause j
join := func(u, v int) { g[u][v], g[v][u] = true, true }
for j := range m {
    join(3*j, 3*j+1)
    join(3*j, 3*j+2)
    join(3*j+1, 3*j+2)
}
for u := range 3 * m {
    for v := range 3 * m {
        if f.Clauses[u/3][u%3] == f.Clauses[v/3][v%3]^1 {
            join(u, v) // opposite literals
        }
    }
}
return g, m
```

这个装置可以同时完成两个任务。三角形允许从每个子句中选择一个顶点，而连接相反文字的边则迫使选择保持一致。该构造来自R. M. Karp 1972年的论文@karp1972，其中可满足性问题被归约到团问题，使用的是该图的补图。

::: corollary cor:ckl-clique-cover (团与顶点覆盖) {lean="none: the proof needs the NP-completeness of 3-SAT, which this library has not stated yet"}
CLIQUE 和 VERTEX-COVER 是 NP-完全的。
:::

::: proof
两者都属于NP。独立集问题可通过@prop:npc-independent-clique归约到团问题，通过@prop:npc-cover-independent归约到顶点覆盖问题。@thm:npc-complete-in-p的第二部分完成了证明。
:::

三个问题在要求近似解时有所不同。从极大匹配出发，可在多项式时间内找到不超过最小规模两倍的顶点覆盖。对于团问题，除非$\mathrm{P} = \mathrm{NP}$，否则不存在常数因子的近似解，D25 概率可验证证明解释了原因。一个判定问题是NP完全的，并不能确定其优化形式能被多好地近似。

::: check chk:ckl-independent-set
1. 运行示例中，$G_\varphi$有多少个顶点和边？
2. 在@fig:ckl-independent-set中找出另一组三个顶点的独立集，并据此读出赋值。
3. 为什么在一个有$m$个顶点的独立集中，每个三角形恰好包含一个顶点？
:::
