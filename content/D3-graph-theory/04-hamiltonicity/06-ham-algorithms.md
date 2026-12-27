---
title: 算法
---

目前还没有高效的哈密顿回路检测算法。该问题是NP完全问题，也是Karp的21个问题之一@karp1972。D12算法和D14计算复杂性解释了这意味着什么。因此，本章的充分条件不可能有容易检验的逆命题，除非P = NP。本节给出一个精确算法，比遍历所有排列快得多；还给出一个适用于稠密图的快速启发式方法。

## 子集上的动态规划

遍历所有顶点顺序需要的时间与$n!$成正比。贝尔曼，以及同年的赫尔德和卡普，提出了一种基于集合的方法[@bellman1962; @held1962]。固定一个顶点$0$。对包含$0$的集合$S$和一个顶点$v \in S$，令$R(S, v)$表示：存在从$0$到$v$且顶点集合恰为$S$的路径。

::: theorem thm:ham-held-karp (贝尔曼、赫尔德与卡普) {lean="none: a statement about the running time of an algorithm"}
$R(\{0\}, 0)$的值为真，对于$\lvert S \rvert \ge 2$和$v \in S - \{0\}$，
$$ R(S, v) = \bigvee_{w \in S - \{v\},\ wv \in E} R(S - \{v\}, w) . $$
图$G$在$n \ge 3$时是哈密顿图，当且仅当对$0$的某个邻点$v$有$R(V, v)$。该检验需要的时间与$2^n n^2$成正比。
:::

::: proof
从$0$到$v \ne 0$且顶点集为$S$的路径，由一条从$0$到$v$的邻点$w$且顶点集为$S - \{v\}$的路径，再接上边$wv$组成。由此得到递推式。经过$0$的哈密顿回路，是从$0$到$0$的一个邻点$v$且经过所有顶点的路径，再加上边$v0$。共有$2^{n-1}$个集合$S$、至多$n$种$v$的选择，每个值的计算至多需要$n$步。
:::

该程序按顺序计算各值。它对每个作为位掩码的集合$S$，把满足$R(S, v)$的端点$v$组成的集合存为第二个位掩码。

::: algorithm alg:ham-held-karp (赫尔德—卡普)
1. 初始化$R(\{0\}) = \{0\}$
2. 对包含$0$的集合$S$，按掩码从小到大依次处理：对每个$v \in R(S)$和$v$的每个邻点$w \notin S$，把$w$加入$R(S \cup \{w\})$
3. 当$R(V)$包含$0$的邻点时返回 true
:::

```go file=examples/D3/hamilton/hamilton.go region=heldkarp
reach := make([]uint32, 1<<n)
reach[1] = 1 // the path with the vertex 0 only
// the sets s that contain 0, in increasing order
for s := 1; s < 1<<n; s += 2 {
    for v := 0; v < n; v++ {
        if reach[s]>>v&1 == 0 {
            continue
        }
        for _, w := range g.Neighbors(v) {
            if s>>w&1 == 0 {
                reach[s|1<<w] |= 1 << w
            }
        }
    }
}
all := 1<<n - 1
end := -1
for _, v := range g.Neighbors(0) {
    if reach[all]>>v&1 == 1 {
        end = v // a Hamiltonian path from 0 to a neighbour of 0
    }
}
```

掩码的顺序是正确的，因为$S \cup \{w\}$比$S$大。@fig:ham-held-karp给出了一个小图的表格。函数`HeldKarp`随后沿表格回溯，恢复出一个环。测试在顶点数至多11的随机图上，将其结果与回溯搜索作比较。把真值换成长度的同一递推式，可以在与$2^n n^2$成正比的时间内解决[旅行商问题]{.idx}。对于该问题，目前还不知道是否存在时间复杂度为$c^n$的算法，其中$c < 2$为常数。

::: figure fig:ham-held-karp {fig=d3-ham-held-karp width=0.75}
表$R$对应带弦$13$和$24$的5-圈$0 1 2 3 4$。每一行是一个包含$0$的集合$S$，第$v$列中的点表示$R(S, v)$成立。最后一行包含$0$的邻点$1$和$4$，所以该图是哈密顿图。
:::

## 波萨旋转

对于大规模稠密图，随机搜索效果良好。设$P = x_0 x_1 \dots x_k$是一条端点为$v = x_k$的路径。若$v$有一个邻点$x_i$满足$i < k - 1$，则
$$ x_0 \dots x_i \, x_k x_{k-1} \dots x_{i+1} $$
是一条顶点相同的路径，但终点为新的终点$x_{i+1}$。这是一次[旋转]{.idx}，如同D1中狄拉克定理的证明所示@fig:dirac-rotation。波萨利用旋转证明了具有约$c\, n \log n$条边的随机图几乎必然存在哈密顿回路@posa1976。

::: algorithm alg:ham-posa (波萨启发式方法)
1. 从一个随机顶点开始路径
2. 设$v$为路径的终点。若该路径包含所有$n$个顶点，且$v$与起点相邻，则返回该环。
3. 随机选择$v$的一个邻点$w$。如果$w$不在路径上，就用$w$延长路径。如果$w$在路径上，且不是$v$的前一个顶点，就在$w$处做旋转。
4. 在固定步数后停止
:::

```go file=examples/D3/hamilton/hamilton.go region=posa
path := []int{rng.IntN(n)}
pos := make([]int, n) // pos[v] is the place of v on the path, or -1
for v := range pos {
    pos[v] = -1
}
pos[path[0]] = 0
for ; steps > 0; steps-- {
    v := path[len(path)-1]
    if len(path) == n && g.HasEdge(v, path[0]) {
        return path // the path closes to a Hamiltonian cycle
    }
    nb := g.Neighbors(v)
    if len(nb) == 0 {
        return nil
    }
    w := nb[rng.IntN(len(nb))]
    switch {
    case pos[w] < 0: // extend the path by w
        pos[w] = len(path)
        path = append(path, w)
    case pos[w] < len(path)-2: // rotate: reverse the part after w
        slices.Reverse(path[pos[w]+1:])
        for i := pos[w] + 1; i < len(path); i++ {
            pos[path[i]] = i
        }
    }
}
return nil
```

该启发式方法可能失效，因此返回 nil 并不能证明任何结论。当它返回一个环时，该环是正确的，测试会对其进行验证。在 200 个随机图上，这些图的 $n$ 在 20 到 99 之间，边概率为 $0.3$，测试要求在 $100 n^2$ 步内至少找到 190 个环。在彼得森图上，它必须失效，由 @thm:ham-petersen 所保证。

旋转为什么有帮助？固定一条最长路径的起点$x_0$，令$R$为通过旋转可以到达的终点集合。波萨引理指出$\lvert N(R) \rvert \le 2 \lvert R \rvert - 1$（@exr:ham-posa-lemma）。在每个小集合都有很多邻点的图中，$R$一定很大。于是众多终点对中很可能有一对相邻，从而把路径闭合成回路。

::: check chk:ham-algorithms
1. @thm:ham-held-karp 使用多少个 $R(S, v)$ 的值来计算 $n = 20$？与 $19!$ 比较。
2. 将路径$1 2 3 4 5 6$沿边$6 3$旋转。新路径是什么？
3. 为何这个启发式方法会跳过$w$是$v$前一个顶点的情况？
:::
