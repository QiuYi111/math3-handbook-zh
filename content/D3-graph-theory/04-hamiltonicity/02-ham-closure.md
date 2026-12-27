---
title: 闭包
---

Ore定理的证明是不断添加边，直到图即将成为哈密顿图为止。Bondy和Chvátal反过来做了这件事 [@bondy1976]。他们添加那些不会改变答案的边，并考察最终的图。

## 一次一条边

交叉引理给出的结论比Ore定理更多。它说明，如果两个顶点的度数之和很大，那么它们之间多一条边并不影响结果。

::: theorem thm:ham-closure (Bondy与Chvátal) {lean="none: rests on the crossing lemma"}
设$G$有$n \ge 3$个顶点，设$u$和$v$为两个不相邻的顶点，且满足$\deg(u) + \deg(v) \ge n$。则$G$是哈密顿图当且仅当$G + uv$是哈密顿图。
:::

::: proof
如果$G$是哈密顿图，则$G + uv$也是哈密顿图。反之，设$C$是$G + uv$的一个哈密顿环。如果$C$不包含$uv$，则它是$G$的一个哈密顿环。否则，$C - uv$是$G$从$u$到$v$的一条哈密顿路径，而@lem:ham-crossing给出$G$的一个哈密顿环。
:::

因此，我们可以添加这样的边，然后根据新的度数再添加更多边，只要还有这样的情况即可。

::: definition def:ham-closure (封闭性)
设$G$有$n$个顶点。只要存在不相邻的两个顶点在当前图中的度数满足$\deg(u) + \deg(v) \ge n$，就在它们之间添加边$uv$。这样做的最终结果是$G$的**闭包**，记作$\operatorname{cl}(G)$。
:::

::: lean def:ham-closure
:::

定义依赖于边的顺序选择。下一个命题表明结果并不依赖于此。

::: proposition prop:ham-closure-unique (闭包是良好定义的。) {lean="none: Mathlib has no Hamiltonian closure; the proof that it is unique is long"}
每次添加边的顺序都会得到相同的图 $\operatorname{cl}(G)$。
:::

::: proof
让两个顺序添加边$e_1, \dots, e_r$和$f_1, \dots, f_s$，并设$G_1 = G + \{e_1, \dots, e_r\}$和$G_2 = G + \{f_1, \dots, f_s\}$为最终的图。我们证明每一个$e_i$都包含在$G_2$中。若不然，设$e_i = uv$是第一个不包含在其中的。那么$G + \{e_1, \dots, e_{i-1}\}$是$G_2$的子图。在第一个图$\deg(u) + \deg(v) \ge n$中，由于第一个顺序添加了$uv$。在$G_2$中的度数至少相同，因此$u$和$v$在$G_2$中不相邻，且度数之和至少为$n$。于是第二个顺序本可以添加$uv$，但并未停止。这产生矛盾。所以$G_1 \subseteq G_2$，同理$G_2 \subseteq G_1$也成立。
:::

每一步都在满足@thm:ham-closure的条件下添加一条边，所以定理在整条链上都适用。

::: corollary cor:ham-dirac-again (闭包判定准则) {lean="none: rests on thm:ham-closure"}
有$n \ge 3$个顶点的图$G$是哈密顿图，当且仅当$\operatorname{cl}(G)$是哈密顿图。特别地，若$\operatorname{cl}(G) = K_n$，则$G$是哈密顿图。
:::

在奥尔条件下，每一对不相邻的顶点都可以一次性全部加入，所以$\operatorname{cl}(G) = K_n$。奥尔定理和狄拉克定理都是它的特例。@fig:ham-closure给出了一个两者都不适用的图，但它的闭包仍完全图。

::: figure fig:ham-closure {fig=d3-ham-closure width=1.0}
一个有7个顶点的图的闭包$G$。每个点标注了它的度数。（a）图$G$，有11条边。（b）、（c）、（d）每一轮以颜色标出上一阶段中不相邻且度数之和至少为7的每一对顶点。各轮分别添加3、4和3条边，闭包是$K_7$。因此$G$是哈密顿图。
:::

## 算法

闭包容易计算。`examples/D3/hamilton`中的函数`Closure`直接按定义实现。

::: algorithm alg:ham-closure (闭包)
1. 复制 $G$
2. 重复：对每一对不相邻的$u, v$，若$\deg(u) + \deg(v) \ge n$，则添加$uv$
3. 若某一遍没有添加任何边就停止，并返回该图
:::

```go file=examples/D3/hamilton/hamilton.go region=closure
n := g.N()
c := graphs.New(n)
for _, e := range g.Edges() {
    _ = c.AddEdge(e[0], e[1])
}
for added := true; added; {
    added = false
    for u := 0; u < n; u++ {
        for v := u + 1; v < n; v++ {
            if !c.HasEdge(u, v) && c.Degree(u)+c.Degree(v) >= n {
                _ = c.AddEdge(u, v)
                added = true
            }
        }
    }
}
return c
```

每一遍用时与$n^2$成正比，除最后一遍外每遍都添加一条边，所以总用时至多与$n^4$成正比。测试在最多10个顶点的2000个随机图上检验@cor:ham-dirac-again：@sec:ham-algorithms的精确搜索在$G$中找到哈密顿回路，当且仅当它在$\operatorname{cl}(G)$中找到哈密顿回路。

## Chvátal条件

奥尔条件考察顶点对。Chvátal发现了一个只考察度数列表[@chvatal1972b]的条件。把$G$的度数排序为$d_1 \le d_2 \le \dots \le d_n$。

::: theorem thm:ham-chvatal-degree (Chvátal定理) {lean="none: rests on the closure theorem and a long count of degrees"}
设$G$有$n \ge 3$个顶点，度数为$d_1 \le \dots \le d_n$。假设对每个满足$1 \le i < n/2$的$i$，都有
$$ d_i \le i \implies d_{n-i} \ge n - i . $$
然后$G$是哈密顿图。
:::

::: proof
我们证明$H = \operatorname{cl}(G)$是完全图。首先，$G$没有孤立顶点。若$d_1 = 0$，则对$i = 1$的条件给出$d_{n-1} \ge n - 1$，于是有两个顶点与其余所有顶点都相邻，也与孤立顶点相邻。这不可能。

假设$H$不是完全图。在$H$中不相邻的顶点对中，取$u, v$，使$\deg_H(u) + \deg_H(v)$尽可能大，并取$\deg_H(u) \le \deg_H(v)$。由于$H$是闭包，$\deg_H(u) + \deg_H(v) \le n - 1$。令$i = \deg_H(u)$。则$1 \le i \le (n - 1)/2 < n/2$。

对每个不与$v$相邻的顶点$w \ne v$，由这一对顶点的选法，都有$\deg_H(w) \le \deg_H(u) = i$。这样的顶点有$n - 1 - \deg_H(v) \ge i$个。所以至少有$i$个顶点在$H$中度数至多为$i$；由于$G \subseteq H$，它们在$G$中也是如此。由此得到$d_i \le i$，而条件给出$d_{n-i} \ge n - i$。

同理，对每个不与$u$相邻的顶点$w \ne u$，都有$\deg_H(w) \le \deg_H(v) \le n - 1 - i$。这样的顶点有$n - 1 - i$个。加上$u$本身（其度数为$i \le n - 1 - i$），至少有$n - i$个顶点在$H$中度数至多为$n - 1 - i$，因此在$G$中也如此。这得到$d_{n-i} \le n - 1 - i$，矛盾。所以$H = K_n$，再由@cor:ham-dirac-again完成证明。
:::

在度数图@fig:ham-degree-sequence上可以直接看出该条件。若第$i$列不高于阶梯$d = i$，它就需要一个搭档：第$n - i$列必须达到高度$n - i$。

::: figure fig:ham-degree-sequence {fig=d3-ham-degree-sequence width=0.7}
一个有10个顶点的图的度数$2, 3, 3, 4, 6, 6, 7, 7, 8, 8$。第$3$列和第$4$列没有超过虚线阶梯，所以第$7$列和第$6$列必须分别达到高度$7$和$6$，而它们确实达到了。凡是具有这些度数的图都是哈密顿图。奥尔条件对这样的图都不成立：度数为2的顶点不与7个顶点相邻，而这些顶点中至少有一个的度数不超过7。
:::

函数`Chvatal`以与$n \log n$成正比的时间检验排序条件。

```go file=examples/D3/hamilton/hamilton.go region=chvatal
d := g.Degrees()
slices.Sort(d)
n := len(d)
for i := 1; 2*i < n; i++ {
    if d[i-1] <= i && d[n-i-1] < n-i {
        return false
    }
}
return true
```

测试证实，凡是满足`Chvatal`的图，其闭包都是完全图。逆命题不成立。@fig:ham-closure的图的度数为$2, 3, 3, 3, 3, 4, 4$。当$i = 3$时，$d_3 = 3$且$d_4 = 3 < 4$，所以Chvátal条件不满足，但它的闭包是完全图。

楚瓦塔尔条件是此类条件中最好的。如果一个序列不满足它，那么存在一个图，其度数至少在每一项上都不小于该序列，且该图不是哈密顿图 [@chvatal1972b]。波萨的早期条件 [@posa1962] 是其特例。

::: corollary cor:ham-posa (波萨定理) {lean="none: rests on Chvátal's theorem"}
设$G$有$n \ge 3$个顶点。假设对每个满足$1 \le k < (n - 1)/2$的$k$，度数不超过$k$的顶点少于$k$个，且度数不超过$(n - 1)/2$的顶点至多有$(n - 1)/2$个。则$G$是哈密顿图。
:::

@exr:ham-posa从中推导出@thm:ham-chvatal-degree。

::: check chk:ham-closure
1. 计算路径$P_4$和圈$C_5$的闭包。
2. 设$G$等于$K_{3,3}$减去一条边。计算$\operatorname{cl}(G)$。
3. 序列$2, 2, 4, 4, 4, 4$满足Chvátal条件吗？序列$3, 3, 3, 3, 3, 3, 3, 3$呢？
:::
