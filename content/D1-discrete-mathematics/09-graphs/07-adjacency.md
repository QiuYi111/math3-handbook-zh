---
title: 电脑中的图
---

接下来五章的算法会读取一个图，查看某个顶点的邻居，并判断两个顶点是否相邻。本节介绍两种存储图的方法，并比较它们的开销。然后给出第9到第14章程序所共用的图类型。

## 列表与表格

我们像程序那样把顶点编号为$0, 1, \dots, n - 1$。第一种存储图的方法是为每个顶点保存其邻点的列表。

::: definition def:adjacency-list (邻接表)
顶点$v$的**邻接表**就是按某种顺序列出$v$的全部邻点。每个顶点都有这样一个列表时，这个图就是用邻接表存储的。
:::

::: lean def:adjacency-list
:::

每条边$uv$出现两次：一次在$u$的列表中，一次在$v$的列表中。由@thm:handshake，各列表共有$\sum_v \deg v = 2m$个条目。第二种方法是一个$n$行$n$列的表：当$uv$是边时，第$u$行第$v$列填1，否则填0。我们称它为 [邻接表]{.idx}。这个表是对称的，因为$uv$和$vu$是同一条边；它的对角线全是0，因为没有自环。第$v$行的和是$\deg v$。@fig:adjacency展示了图@ex:graph-small用这两种方法表示的结果。

::: figure fig:adjacency {fig=d1-adjacency width=1.0}
左：顶点为1到5、边为$12$、$13$、$23$、$34$、$45$的图。中：它的邻接表。右：它的邻接矩阵，每个1的格子着色。各行的和$2, 2, 3, 2, 1$就是各顶点的度数，也是对应列表的长度。
:::

这两种方法耗费的内存和时间不同。下表统计了有$n$个顶点和$m$条边的图所需的步数。

| 任务 | 邻接表 | 邻接矩阵 |
|---|---|---|
| 内存 | $n + 2m$ | $n^2$ |
| 是$uv$一条边吗？ | 最多$\deg u$步 | 1步 |
| 列出 $v$ 的邻点 | $\deg v$ 步 | $n$ 步 |
| 访问所有边 | $n + 2m$ 步骤 | $n^2$ 步骤 |

我们实际遇到的图往往是稀疏的：$m$远小于$n^2$。一个有100万个交叉点的国家道路地图大约有200万到300万条道路，因为很少有道路在同一个交叉点交汇。它的邻接表存几百万个条目，而邻接矩阵要存$10^{12}$个格子。第10到12章的算法对每个顶点和每条边都访问固定次数，所以用邻接表时，运行时间与$n + m$成正比。邻接矩阵更适合稠密图，即$m$接近$\binom{n}{2}$的图，也适合频繁询问“$uv$是不是边？”的程序。

## 图类型

第9至14章的程序共用一种图类型，定义在`examples/D1/graphs`中。它存储邻接表和边数。函数`AddEdge`会拒绝自环、已经存在的边和不存在的顶点，所以一个`Graph`总是简单图。

```go file=examples/D1/graphs/graphs.go region=type
// Graph is a simple graph: no loops and no multiple edges.
type Graph struct {
    adj [][]int // adj[v] lists the neighbours of v
    m   int     // the number of edges
}

// New returns the graph with the vertices 0, ..., n-1 and no edges.
func New(n int) *Graph {
    return &Graph{adj: make([][]int, n)}
}

// AddEdge adds the edge {u, v}. It refuses a loop, an edge that is already
// there and a vertex that does not exist, so the graph stays simple.
func (g *Graph) AddEdge(u, v int) error {
    switch {
    case u < 0 || v < 0 || u >= len(g.adj) || v >= len(g.adj):
        return fmt.Errorf("edge %d %d: no such vertex", u, v)
    case u == v:
        return fmt.Errorf("edge %d %d: a loop", u, v)
    case g.HasEdge(u, v):
        return fmt.Errorf("edge %d %d: already there", u, v)
    }
    g.adj[u] = append(g.adj[u], v) // the edge goes in both lists
    g.adj[v] = append(g.adj[v], u)
    g.m++
    return nil
}

```

检查一条边是否已经存在最多需要$\deg u$步，对本书中的图来说足够快。图从文本文件读入，格式很简单：第一行给出$n$，之后每行用两个数给出一条边。以`#`开头的行是注释。路径$0, 1, 2$的文件有三行：`3`、`0 1`和`1 2`。

::: algorithm alg:graph-type (读取图)
1. 读取第一条非空且非注释的行；它给出$n$
2. 制作$n$的空邻接表
3. 对后面每一条非空且非注释的行：
4. 读两个数 $\quad$、$u$ 和 $v$
5. $\quad$若$u$或$v$不在$\{0, \dots, n - 1\}$中，或$u = v$，或$uv$已经是边，就报错并停止
6. $\quad$把$v$加入$u$的列表，把$u$加入$v$的列表
:::

::: lean alg:graph-type
:::

函数`Read`按这些步骤执行。这个软件包还负责构造@sec:special-graphs中的图、补图、诱导子图和邻接矩阵，并且`String`能把图按文本格式写出。

::: pitfall pit:graph-zero-based (顶点编号从0开始。)
本书给顶点编号为$1, \dots, n$，程序则编号为$0, \dots, n - 1$。把本书中的图输入文件时，要把每个编号减1。文件里如果用了编号$n$，会报错“没有这个顶点”。
:::

::: check chk:graph-adjacency
1. 按这个顺序写出圈$C_4$（顶点为$1, 2, 3, 4$）的邻接表和邻接矩阵。
2. 一个图有1000个顶点和3000条边。它的邻接表共有多少个条目？邻接矩阵有多少个格子？
3. 如何从邻接表中读取边的数量？
:::

## 图的幂 {#sec:graph-walks-link link=A1}

本节使用A1中的矩阵。图的邻接表就是它的邻接矩阵$A$，$A$与自身的矩阵乘积给出图中路径的条数。$A^2$的第$(u, v)$个元素是
$$ (A^2)_{uv} = \sum_{w} a_{uw} a_{wv} , $$
当$w$同时与$u$和$v$相邻时，$w$的项为1，否则为0。所以$(A^2)_{uv}$是$u$和$v$的公共邻居数。当$u = v$时，它是$v$的邻居数，即$\deg v$。

更一般地，长度为$k$的[游走]{.idx}是顶点列表$v_0, v_1, \dots, v_k$，其中相邻的两项相邻。A1证明$(A^k)_{uv}$是从$u$到$v$的长度为$k$的游走条数，第10章不用矩阵研究游走。从$v$回到$v$的长度为3的游走是经过$v$的三角形，沿它的两个方向之一绕行。所以$(A^3)_{vv}$是$v$处三角形数的两倍。每个三角形有三个顶点，所以$A^3$的对角线之和是三角形数的$6$倍。对于@fig:adjacency的图，
$$ A^2 = \begin{bmatrix} 2 & 1 & 1 & 1 & 0 \\ 1 & 2 & 1 & 1 & 0 \\ 1 & 1 & 3 & 0 & 1 \\ 1 & 1 & 0 & 2 & 0 \\ 0 & 0 & 1 & 0 & 1 \end{bmatrix} , $$
对角线上是各顶点的度。$A^3$的对角线是$(2, 2, 2, 0, 0)$，和为$6$，对应唯一的三角形$\{1, 2, 3\}$。
