---
title: 最大流最小割定理
---

当福特-富尔克森方法停止时，残差网络中从 $s$ 到 $t$ 不存在路径。$s$ 在 $N_f$ 中仍能到达的顶点构成割的一侧，该割是满割。这一观察证明了本章的主要定理。

## 定理

对于任意实数容量，都存在最大流。这些流在函数对的空间$\mathbb{R}^{n^2}$中构成一个闭合且有界的集合，因为@def:flw-flow的条件是有限个不等式和方程。值$|f|$是该集合上的连续函数，因此它会达到最大值。**最大流最小割定理**指出，这个值等于某个割的最小容量。

::: theorem thm:flw-max-flow-min-cut (最大流最小割) {lean="none: this library has only some of the implications, not that a maximum flow has a cut of the same value"}
在网络 $N$ 中，流动 $f$ 满足以下三个条件。

1. $f$是一个最大流。
2. 残差网络$N_f$中没有从$s$到$t$的路径。
3. 对于某个割$|f| = c(S, T)$$(S, T)$。

特别地，流量的最大值等于割的最小容量。
:::

::: proof
1 蕴含 2。如果$N_f$中存在从$s$到$t$的路径，那么沿该路径进行增广将使流量增大，依据@prop:flw-augment。因此$f$就不是最大流。

2 蕴含 3。设 $S$ 是 $s$ 在 $N_f$ 中所能到达的顶点集合，设 $T = V \setminus S$。则 $s \in S$ 成立，且由 2 可得 $t \in T$，因此 $(S, T)$ 是一个割集。设 $u \in S$ 和 $v \in T$。则 $(u, v)$ 不是 $N_f$ 的边，否则 $s$ 将能到达 $v$。
$$0 = c_f(u, v) = \bigl( c(u, v) - f(u, v) \bigr) + f(v, u).$$
求和中的两项均不少于0，因此两者皆为0：$f(u, v) = c(u, v)$和$f(v, u) = 0$。由@lem:flw-cut-flow得$|f| = f(S, T) - f(T, S) = c(S, T) - 0$。

3 推出 1。这是 @prop:flw-weak-duality。

对于最后一个结论，取一个最大流 $f$。由1和3可知某个割的容量为 $|f|$，且由 @prop:flw-weak-duality可知没有割的容量更小。
:::

「2 推出 3」的证明是一个算法。一旦一个流没有增广路径，一次对$N_f$的搜索即可得到一个最小割。

::: algorithm alg:flw-min-cut (从最大流中得到最小割)
一个网络 $N$ 和一个最大流 $f$。

1. 从$s$中搜索$N_f$，可通过广度或深度进行。
2. 设$S$为到达的顶点集合，且$T = V \setminus S$
3. 返回割线 $(S, T)$
:::

搜索需要 $O(n + m)$ 步。在国际象棋中，`MinCut` 调用 `Distances`，对具有正残余容量的弧进行广度优先搜索，并将每个具有有限距离的顶点放在 $s$ 的一侧。

```go file=examples/D12/flow/mincut.go region=min-cut
dist := g.Distances(s)
side := make([]bool, g.N())
for v, d := range dist {
    side[v] = d >= 0 // reachable from s in the residual network
}
return side
```

对于流量@fig:flw-opening，搜索从$s$到达$a$、$b$和$d$。在此停止，因为弧$ac$、$dc$和$df$已满，且没有流入$\{s, a, b, d\}$的外部流量。因此，割是图中阴影部分，容量为13。Go包的测试在500个随机网络上验证：该割的`CutCapacity`等于流量值，且通过所有子集搜索找到的割中，没有比它更小的。

## 积分流

对于整数容量，福特-福尔克森方法在@prop:flw-ford-fulkerson-integer处停止于一个整数流，且该定理表明此流是最大流。这便是**整数性定理**。正是这个原因使得流能够解决关于整体对象的问题，例如匹配和路径问题。

::: theorem thm:flw-integrality (整数性) {lean="none: the proof needs the integer case of the Ford-Fulkerson method, which this library has not stated yet"}
若$N$中的所有容量均为整数，则$N$存在一个最大流$f$，其中每个$f(u, v)$均为整数，且最大值为整数。福特-福尔克森方法可找到这样的流，无论选择哪条增广路径。
:::

::: proof
由@prop:flw-ford-fulkerson-integer可知，该方法在整数流$f$处停止。它停止是因为$N_f$中不存在从$s$到$t$的路径。因此，$f$是最大流，依据@thm:flw-max-flow-min-cut。
:::

该定理并未说明每一个最大流都是整数流。考虑弧$sa$、$ab$、$ac$、$bt$和$ct$，它们的容量均为1。在弧$sa$和$\frac12$上取流量为1，其余四条弧上也各取流量1时，总流量达到最大值1，但这个流并非整数流。定理仅说明存在一个整数最大流，且该方法能够找到这样的流。

有理容量可化为整数。将所有容量乘以一个公分母 $D$，求出最大流，再除以 $D$。因此该方法对有理容量也终止。但对于无理容量，该方法可能不终止。L. R. Ford 和 D. R. Fulkerson 提供了一个具有无理容量的网络以及一组增广路径的选择，使得该方法无限运行下去 [@ford1962]。更糟糕的是，流量值会收敛，但收敛到低于最大值的极限值。U. Zwick 找到了具有这种行为的最小网络 [@zwick1995]。规则 @sec:flw-edmonds-karp避免了这一问题：使用最短路径时，对于所有实数容量，该方法最多经过 $nm$ 次增广便终止。

## 证明的后果

由 @prop:flw-weak-duality 可知，每个最大流会填满每个最小割的前向弧，并使其后向弧为空。@alg:flw-min-cut 的割的最小一侧为 $S$，是所有最小割中最小的（@exr:flw-min-cut-from-flow）。一个与割容量相同的流构成一个短证明，任何人都可以在 $O(n + m)$ 步内验证。

::: check chk:flw-mfmc
1. 在“2 推出 3”的证明中，为什么$t \notin S$成立？
2. 一个网络具有整数容量，并且最大流的值为$7.5$。为什么这是不可能的？
3. 求网络@fig:flw-augment的所有最小割。
:::
