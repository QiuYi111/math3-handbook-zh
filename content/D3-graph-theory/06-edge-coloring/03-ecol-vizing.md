---
title: Vizing 定理
---

V. G. Vizing 在1964年证明了每个简单图都满足$\chi'(G) \le \Delta(G) + 1$[@vizing1964]。D1 叙述过这个定理（@thm:col-vizing）。我们用 J. Misra 和 D. Gries 在1992年给出的论证[@misra1992]来证明它，这个论证也是一种算法。和@sec:ecol-konig中一样，我们逐条给边着色，现在用这$\Delta + 1$种颜色$1, \dots, \Delta + 1$。每个顶点至多有$\Delta$条边，所以任何时刻每个顶点都有一种自由颜色。困难在于：$u$处的自由颜色和$v$处的自由颜色不一定相同，而没有两边的划分，Kőnig 的路径论证就不成立。

## 扇

::: definition def:ecol-fan (Vizing 扇)
设$c$是$G$的一个部分边着色，设$uv_0$是一条还没有颜色的边。在$u$处的一个 **Vizing 扇**，是$u$的一列互不相同的邻点$v_0, v_1, \dots, v_k$，使得对每个$1 \le i \le k$，边$uv_i$有颜色，并且这个颜色在$v_{i-1}$处是自由的。如果$u$的任何邻点都不能加在末尾，就称这个扇是*极大的*。
:::

::: lean def:ecol-fan
:::

@fig:ecol-fan展示了一个带有$k = 2$的扇形图。最大扇形图很容易找到。从$v_0$开始。当某些边$uw$与尚未包含在扇形图中的顶点$w$在最后一个顶点处颜色自由时，添加$w$。

::: figure fig:ecol-fan {fig=d3-ecol-fan width=0.5}
一个扇形$v_0, v_1, v_2$在$u$处，有四种颜色和$\Delta = 3$。边$uv_0$是虚线：目前没有颜色。括号中的部分表示自由颜色。$uv_1$的颜色1在$v_0$处是自由的，$uv_2$的颜色2在$v_1$处是自由的。这个扇形是最大的，因为$v_2$处唯一自由的颜色是1，而$uv_1$已经包含在这个扇形中。
:::

扇形让我们可以沿着扇形传递缺少的颜色。扇形上的每条边都取得下一条边的颜色。

::: lemma lem:ecol-fan-rotation (扇形的轮换) {lean="none: Mathlib has no partial edge colorings and no fans; the proof is long"}
设$v_0, \dots, v_k$是顶点$u$处的一个扇形，设$d$是同时在$u$和$v_k$处可用的颜色。对$1 \le i \le k$中的每个 i，把$uv_i$原来的颜色赋给$uv_{i-1}$；再把颜色$d$赋给$uv_k$。结果是一个部分边着色：其中$uv_0$有了颜色，而其他边都没有增加或失去颜色。
:::

@fig:ecol-rotation展示了一个旋转。@exr:ecol-rotation要求你证明引理：检查$u$、$v_0, \dots, v_{k-1}$和$v_k$处的颜色。

::: figure fig:ecol-rotation {fig=d3-ecol-rotation width=0.85}
轮换。轮换前，颜色4在$u$和$v_2$处都可用。轮换后，$uv_0$取得$uv_1$原来的颜色1，$uv_1$取得$uv_2$原来的颜色2，而$uv_2$取得颜色4。
:::

## 定理

如果某种颜色在$u$处和极大扇形的最后一个顶点处都可用，引理就能给$uv_0$染色。否则，先用路径交换让某种这样的颜色变得可用。

::: theorem thm:ecol-misra-gries (米斯拉-格里斯（Misra-Gries）步骤) {lean="none: rests on the rotation of fans and the swap along alternating paths; the proof is long"}
设$G$是一个最大度为$\Delta$的图，设$c$是$G$使用$\Delta + 1$种颜色的部分边着色，设$uv_0$是一条没有着色的边。那么存在一个使用$\Delta + 1$种颜色的部分边着色，其中着色的边恰好是$c$中的边和边$uv_0$。
:::

::: proof
设$F = v_0, \dots, v_k$是顶点$u$处的极大扇形。设$c_0$是$u$处可用的颜色，$d$是$v_k$处可用的颜色。若$d$在$u$处可用，就对扇形$F$做颜色@lem:ecol-fan-rotation的轮换。

所以设$d$在$u$处不可用，设$uw$是带有颜色$d$的边。如果$w$不在$F$中，它就可以加到末端，因为$d$在$v_k$处可用。所以存在某个$j$满足$0 \le j < k$，使得$w = v_{j+1}$，因此$d$在$v_j$处可用。设$P$是从$u$出发的$c_0 d$路。它以边$uv_{j+1}$开头。在$P$上交换颜色$c_0$和$d$。现在$d$在$u$处可用了。

交换只改变$P$上的边，并且只改变颜色$c_0$和$d$。没有扇形边带有颜色$c_0$，而它在$u$处可用。所以唯一变化的扇形边是$uv_{j+1}$，它现在带有颜色$c_0$。除了$c_0$和$d$之外，其他颜色在顶点上是否可用都不变。在原来颜色$d$可用的顶点处，$P$路至多有一条边，所以该顶点是$P$的一个端点，或者不在$P$上。$P$的两个端点是$u$和另一个顶点。分两种情况。

1. $P$的另一端不是$v_j$。那么$d$在$v_j$处仍然自由，且$v_0, \dots, v_j$仍然是一个扇形，因为它的边保持了原有颜色。将其绕@lem:ecol-fan-rotation旋转，颜色为$d$。
2. $P$的另一端是$v_j$。由于$k \ne j$，$v_k$不是$P$的端点，所以$d$在$v_k$处仍然可用。由于颜色$d$在$v_j$处可用，路径经一条颜色$c_0$的边到达$v_j$。交换后，这条边的颜色为$d$，所以$c_0$在$v_j$处可用。于是$uv_{j+1}$的新颜色$c_0$在$v_j$处可用，$v_0, \dots, v_k$仍是扇形。对它做颜色$d$的轮换。
:::

@fig:ecol-path-swap展示了$j = 0$时的情形1：从$u$出发的路径终止于$z$，扇形缩小为$v_0$，轮换后$uv_0$染上颜色$d$。

::: figure fig:ecol-path-swap {fig=d3-ecol-path-swap width=0.85}
扇形@fig:ecol-fan的路径交换。颜色$c_0 = 3$在$u$处可用，颜色$d = 1$在$v_2$处可用，但$d$在$u$处不可用。在路径$u v_1 y z$上交换后，$d$在$u$处变得可用。现在$d$在$v_0$处可用，$uv_0$取得颜色1。
:::

::: theorem thm:ecol-vizing (维津（Vizing）定理) {lean="none: this library has only the lower bound, not the upper bound of the theorem"}
每个简单图$G$都有$\Delta(G) \le \chi'(G) \le \Delta(G) + 1$。
:::

::: proof
下界是@eq:col-index-lower。为了得到上界，从没有着色的边开始，对每条边各应用一次@thm:ecol-misra-gries。
:::

证明需要一个简单图：扇形使用$u$的不同邻点，每个邻点一条边。@sec:ecol-multigraphs说明多重图可能需要更多颜色。

## 算法

::: algorithm alg:ecol-misra-gries (米斯拉-格里斯算法)
1. 对每条边$uv$依次处理：在$u$处构造一个极大扇形$v_0 = v, v_1, \dots, v_k$
2. 设$c_0$为$u$处可用的颜色，$d$为$v_k$处可用的颜色；若$d$在$u$处不可用，则在从$u$出发的$c_0 d$路上交换颜色$c_0$和$d$
3. 设$v_w$是第一个扇形顶点，使得$d$在此处可用，并且$v_0, \dots, v_w$仍是扇形
4. 对$v_0, \dots, v_w$做轮换，并给$uv_w$涂上颜色$d$
:::

证明表明步骤3总能找到顶点。在`examples/D3/edgecolor`中，程序分别用名字`a`和`b`调用$c_0$和$d$。

```go file=examples/D3/edgecolor/edgecolor.go region=misragries
u := e[0]
fan := []int{e[1]} // a maximal fan at u that starts with the uncolored edge uv
for grown := true; grown; {
    grown = false
    last := fan[len(fan)-1]
    for _, w := range g.Neighbors(u) {
        if x := c[u][w]; x != 0 && free(g, c, last, x) && !contains(fan, w) {
            fan, grown = append(fan, w), true
            break
        }
    }
}
a := freeColor(g, c, u, k)               // free at u
b := freeColor(g, c, fan[len(fan)-1], k) // free at the last vertex of the fan
if !free(g, c, u, b) {
    swapPath(g, c, u, b, a) // now b is free at u
}
w := -1 // the first fan vertex with b free that ends a fan
for i := range fan {
    if i > 0 && !free(g, c, fan[i-1], c[u][fan[i]]) {
        break // the edge colors of the fan were changed by the swap
    }
    if free(g, c, fan[i], b) {
        w = i
        break
    }
}
if w < 0 {
    panic("no fan vertex with the color free") // the proof of Vizing's theorem excludes this
}
for i := 0; i < w; i++ { // rotate: each fan edge takes the color of the next
    x := c[u][fan[i+1]]
    c[u][fan[i]], c[fan[i]][u] = x, x
}
c[u][fan[w]], c[fan[w]][u] = b, b
```

扇形至多有$\Delta$个顶点，路径至多有$n$个顶点。米斯拉和格里斯表明，使用合适的表时，一步需要时间$O(n)$，因此整个算法需要时间$O(mn)$。测试在60个至多200个顶点的随机图上运行`MisraGries`，还在彼得森图、$K_9$、$K_{10}$和立方体图$Q_5$上运行。每次`Proper`都检查结果是否是使用$\Delta + 1$种颜色的边着色。

该算法不能判定$\Delta$种颜色是否足够。在二部图上，它可能使用$\Delta + 1$种颜色，而@alg:ecol-bipartite使用$\Delta$种。@sec:ecol-classes表明这个判定问题是困难的。

::: check chk:ecol-vizing
1. 在@fig:ecol-fan中，为什么$v_2$不能是扇形中$v_0$之后的第一个顶点？
2. 在@thm:ecol-misra-gries的证明中，为什么从$u$出发的$c_0 d$路以一条颜色为$d$的边开头？
3. 用手在路径$P_3$（它只有两条边）和$K_3$上运行@alg:ecol-misra-gries。
:::
