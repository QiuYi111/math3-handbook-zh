---
title: 流网络
---

网络中有节点和节点间的连接，每条连接都单向运送货物，且不超过一个上限。一个节点生产货物，另一个节点消耗货物，其余节点只转运货物而不保留。接下来两个定义把这一描述精确化。

::: definition def:flw-network (流网络)
**流网络**$N = (V, E, c, s, t)$是一个有向图$(V, E)$（@def:gra-digraph），每条弧$(u, v) \in E$有容量$c(u, v) \ge 0$，还有两个不同的顶点：源点$s$和汇点$t$。对每一对不是弧的$(u, v)$，我们设$c(u, v) = 0$。
:::

::: lean def:flw-network
:::

我们记$n = |V|$和$m = |E|$，如第6章所述。弧$(u, v)$和$(v, u)$可以同时存在，各有自己的容量。容量是实数，从@sec:flw-mfmc起通常是整数。对于两个集合$A, B \subseteq V$和顶点对上的函数$g$，我们记
$$g(A, B) = \sum_{u \in A} \sum_{v \in B} g(u, v).$$
对于一个顶点，我们写$g(v, B)$表示$g(\{v\}, B)$。

::: definition def:flw-flow (流)
$N$ 中的**流**是定义在顶点对上的函数 $f$，且满足以下两个性质。

1. 容量：$0 \le f(u, v) \le c(u, v)$适用于所有$u, v$。
2. 守恒：每个顶点$f(V, v) = f(v, V)$$v \ne s, t$。

**流量的值**是 $|f| = f(s, V) - f(V, s)$，即 $s$流出的流量减去 $s$流入的流量。
:::

::: lean def:flw-flow
:::

容量条件在$(u, v)$不是弧时给出$f(u, v) = 0$，因此流量是每条弧上的一个数值。守恒定律说明除$s$和$t$外，每个顶点会将其收到的所有流量全部传递出去。零流是指所有弧对上的流量均为$f(u, v) = 0$，其流量值为0。流量值表示$s$发出的净流量，即流出量减去流入到$s$的量。本章大多数网络都没有指向$s$的弧，因此$|f| = f(s, V)$成立。

sink 接收该值。要看到这一点，将所有顶点的流出量与流入量之差相加。每一对 $(u, v)$ 在 $u$ 处以正号出现，而在 $v$ 处以负号出现：
$$\sum_{v \in V} \bigl( f(v, V) - f(V, v) \bigr) = f(V, V) - f(V, V) = 0.$$
除$s$和$t$外，其余顶点的值为0，因此是$|f| + f(t, V) - f(V, t) = 0$和$f(V, t) - f(t, V) = |f|$。

流量@fig:flw-opening沿$sa$输送6单位，沿$sb$输送7单位，因此其值为13。在顶点$a$处，弧$sa$和$ba$输入$6 + 1 = 7$单位，弧$ac$和$ad$输出$4 + 3 = 7$单位。在$d$处，流入量为$3 + 6 = 9$，流出量为$3 + 6 = 9$。其他顶点的情况也类似。进入$t$的流量为$7 + 6 = 13$，这与总量一致。

## 网络从何而来

最早研究这个问题的来自铁路系统。1955年，T. E. 赫里斯和F. S. 罗斯为美国空军撰写了一份关于从苏联到东欧铁路网络的报告[@schrijver2002]。他们希望找出该网络能够承载的最大流量，以及一组最便宜的线路，其中断将切断交通。这两个方面正是@sec:flw-mfmc定理的两个侧面。A. 施里弗讲述了这一理论的发展历程。

## 围棋中的网络

兰兰包将网络表示为弧的列表，如同第六章所述，但有一个变化：每条网络弧都配有容量为0的反向弧，且这两条弧并列存储。反向弧上的流量始终等于该弧上流量的相反数。@sec:flw-residual说明了反向弧为何有帮助。

```go file=examples/D12/flow/network.go region=network
// Arc is an arc of the residual network, with its capacity and its flow.
type Arc struct {
    From, To  int
    Cap, Flow int
}

// Network is a flow network on the vertices 0, ..., n-1. The arcs come in pairs: arc 2k
// is an arc of the network, and arc 2k+1 is its reverse, with capacity 0. A push of d
// along one arc of a pair adds -d to the flow of the other, so the flow of arc 2k+1 is
// always minus the flow of arc 2k. The residual capacity of arc i is Cap - Flow.
type Network struct {
    Arcs []Arc
    Out  [][]int // the indices of the arcs that leave each vertex, reverse arcs included
}
```

方法`AddArc(u, v, c)`将弧作为数字$2k$与其反向弧作为数字$2k + 1$相加，因此弧$i$的伙伴是$i \oplus 1$，即其最后一位翻转的索引。方法`push(i, d)`将$d$加到弧$i$的流量上，并从其伙伴的流量中减去$d$。方法`Value(s)`返回$|f|$，即从离开和进入$s$的弧中得到的结果。

::: check chk:flw-networks
1. 在@fig:flw-opening中，检查$c$、$e$和$f$处的守恒性。
2. 将$sa$的流量改为5，其余保持不变。@def:flw-flow中的哪个条件不成立？在哪里不成立？
3. 一个网络有 $n$ 个顶点，每对不同的顶点之间都有一条有向边。$m$ 是多少？
:::
