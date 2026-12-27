---
title: 计算
---

## 图的指纹

Kleitman 和 Winston 的算法很简短。程序把一个顶点集存成一个字（word）的各个二进制位。字`g[v]`存放`v`的邻居，`in`是独立集，`a`是未定顶点的集合。

```go file=examples/D7/containers/containers.go region=split
a = 1<<len(g) - 1 // all vertices are open
for bits.OnesCount32(a) > r {
    best, most := -1, -1
    for v := range g { // the first open vertex with the most open neighbors
        if d := bits.OnesCount32(g[v] & a); a>>v&1 == 1 && d > most {
            best, most = v, d
        }
    }
    a &^= 1 << best
    if in>>best&1 == 1 {
        s |= 1 << best
        a &^= g[best]
    }
}
```

测试`d > most`是严格不等式，因此取首次出现的最大度顶点。该程序包的测试对所有六顶点的$32\,768$图，检验@lem:hcon-graph-container的前两部分，包括极限$R = 0, \dots, 5$和所有独立集。指纹相同的两个集合，其余部分也总是相同。

极限$R$如何改变列表？圈$C_{20}$有$15\,127$个独立集。下表统计了一些极限下的指纹数。

| $R$ | 指纹数 | 最大指纹 | 最大容器 |
| --- | --- | --- | --- |
| 14 | 13 | 2 | 16 |
| 10 | 60 | 4 | 13 |
| 6 | 308 | 5 | 10 |
| 4 | 978 | 6 | 10 |

极限越小，指纹越多，容器越小。每一行中，不同指纹对应不同容器。当$R = 10$时，60个至多含13个顶点的容器可以容纳全部$15\,127$个集合。从$R = 6$到$R = 4$，容器数量变为三倍，而最大容器保持不变。因此，较小的极限并不总是有用。

## 计数

无三角形图和无二分图的个数是在循环遍历所有图时得到的（@sec:hcon-opening）。当$n = 7$时共有$2^{21}$个。对于无和集，搜索更好。它按$1, 2, \dots, n$的顺序逐一决定，并保留所有两元素之和构成的集合。

```go file=examples/D7/containers/containers.go region=sumfree
count := 0
var try func(z int, set, sums uint64)
try = func(z int, set, sums uint64) { // bit x of set: x is a member; bit x of sums: x is a sum of two members
    if z > n {
        count++
        return
    }
    try(z+1, set, sums) // the sets without z
    if sums>>z&1 == 0 {
        with := set | 1<<z
        try(z+1, with, sums|with<<z) // the sets with z
    }
}
try(1, 0, 0)
```

平移`with<<z`把每个元素$x$移到$x + z$，把$z$本身移到$2z$。当进行到$z$时，所有能等于$z$的和都已生成，因为各项都小于$z$。因此每个和无集恰好被计数一次。程序给出的结果是：当$n = 3$时得$6$，当$n = 10$时得$151$，当$n = 20$时得$9583$（@exr:hcon-count-sum-free）。

## 其他形式与证明

本章的引理有多种形式。Balogh、Morris 和 Samotij 的论文[@baloghmorris2015]以及 Saxton 和 Thomason 的论文[@saxtonthomason2015]使用了不同的算法和不同的条件。条件@eq:hcon-condition来自综述[@baloghmorris2018]；以这种形式给出的完整证明见 Morris、Samotij 和 Saxton 的论文[@morrissamotij2024]。他们证明了一个适用于两类顶点的更一般的引理，并将其用于不含诱导4圈的图。A. Bernshteyn、M. Delcourt、H. Towsner 和 A. Tserunyan 找到了一种不用算法的简短证明[@bernshteyn2019]。

常数$\delta = 2^{-k(k+1)}$在$k$随$n$增长时会有影响。M. Campos 和 W. Samotij 对两个容器引理给出了简短证明，其中容器个数对$k$的依赖更好[@campossamotij2026]。2026年12月4日，M. Campos 和 X. Cheng 发布了题为“Containers meets Park-Pham”的手稿，其中的容器引理对参数的依赖是对数级的[@camposcheng2026]。这只是一个声称，本章写作时尚未经过同行评审。标题中的名字来自 J. Park 和 H. T. Pham 关于阈值的定理（@thm:kkc-park-pham）。

::: check chk:hcon-computing
1. 在和自由集的列举中，我们如何看出$\{1, 2\}$没有被计数？
2. 表格显示，对于$C_{20}$和$R = 10$，最大指纹有4个顶点。证明：只要未定部分的最大度为2，每回答一次“是”就至少去掉3个顶点。
3. 使$C_{20}$的指纹只有$\emptyset$的最小$R$是多少？
:::
