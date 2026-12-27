---
title: 贝克与菲拉定理
---

目前的界都依赖于点的数量。有些系统是稀疏的：每个点只属于少数几个集合，虽然这些集合可以很大。一个点的度是包含它的集合数。Beck 和 Fiala 找到了一个只依赖于最大度$t$的界。证明在$[-1, 1]^n$中移动一个实向量，直到它到达立方体的一个顶点，并用线性代数代替概率方法。

::: theorem thm:dsc-beck-fiala (Beck 和 Fiala) {lean="none: iterative rounding with linear algebra; the proof is long"}
设 $t \ge 1$，且设 $\mathcal{S} = (S_1, \dots, S_m)$是定义在 $[n]$上的集合系统，其中每个点最多属于 $t$个集合。则 $\operatorname{disc}(\mathcal{S}) \le 2t - 1$。
:::

::: proof
浮动着色是一个向量$x \in [-1, 1]^n$，且$x(S) = \sum_{j \in S} x_j$。若点$j$满足$\lvert x_j \rvert < 1$，则称它是浮动的；若$x_j = \pm 1$，则称它是固定的。若一个集合有超过$t$个浮动点，则称它是活动的。我们从$x = 0$开始，并保持以下规则：每个活动集合都满足$x(S) = 0$。在开始时规则成立，因为$x = 0$。

假设有点在浮动。设$F$为浮动点的集合，$p = \lvert F \rvert \ge 1$，并设$a$为活动集合的个数。数一数浮动点与包含它的活动集合配成的对数。每个活动集合给出超过$t$对，每个浮动点至多给出$t$对。所以$a (t + 1) \le t p$，且$a < p$。考虑以$z_j$为未知数的齐次方程组，其中$j \in F$，每个活动集合$S$对应一个方程$\sum_{j \in S \cap F} z_j = 0$。它有$a$个方程和$p > a$个未知数，因此有解$z \ne 0$（@cor:more-unknowns）。令$z_j = 0$构成$j \notin F$。

沿$x$把$x + \tau z$移动，取最大的$\tau > 0$，使所有分量都留在$[-1, 1]$中。固定点不动，并且至少有一个浮动点变为固定点。移动前活动的每个集合都保持其和不变，因为$z(S) = 0$；所以移动后规则仍成立。集合可能不再活动，但再也不会重新变为活动，因为点不会再浮动。每次移动至少固定一个点，所以至多经过$n$次移动，所有点都固定，且$x$是一个$\chi$着色。

取一个集合$S$，看$S$首次不再活动的时刻。这是起点，或是某次移动结束后$S$的浮动点至多为$t$个的时刻。此时$x(S) = 0$：在起点时是因为$x = 0$，否则是因为$S$在这次移动期间是活动的。从那时起，只有$S$的至多$t$个浮动点会变化。每个点从$(-1, 1)$中的值变为$\pm 1$，所以变化小于2。因此$\lvert \chi(S) \rvert < 2t$。由于$\chi(S)$是整数，所以$\lvert \chi(S) \rvert \le 2t - 1$。
:::

@fig:dsc-beck-fiala展示了一个12点系统上的移动过程。在最初的几次移动中，许多集合是活动的，曲线一起变化，因为解$z$必须平衡许多和。

::: figure fig:dsc-beck-fiala {fig=d4-dsc-beck-fiala width=1}
12个点、8个集合（每个点恰好属于$t = 5$个集合）在@thm:dsc-beck-fiala中的浮动着色（种子为1）。每条曲线是一个坐标$x_j$随移动次数$k$的变化。每次移动使各坐标线性变化，直到又有一个点达到$+1$或$-1$。11次移动后，每个点都已固定，偏差为6，低于$2t - 1 = 9$。
:::

## 浮点着色作为程序

::: algorithm alg:dsc-beck-fiala (浮动着色算法)
1. 令$x = 0$属于$\mathbb{R}^n$，并令$t$为最大度
2. 当还有点在浮动时：令$F$为浮动点集，在$F$上找一个$z \ne 0$，使每个有超过$t$个浮动点的集合$S$都满足$\sum_{j \in S \cap F} z_j = 0$
3. 令$x \leftarrow x + \tau z$，其中$\tau > 0$取得最大，同时使$x$仍在$[-1, 1]^n$中；并把满足$x_j = \pm 1$的点标记为固定点
4. 返回$x$
:::

函数`BeckFiala`在`examples/D4/discrepancy`中用部分主元高斯消元法求$z$。当$\lvert x_j \rvert$与1的差不超过$10^{-9}$时，该点视为固定，其值精确设为$\pm 1$。

```go file=examples/D4/discrepancy/discrepancy.go region=beckfiala
var rows [][]float64
for _, set := range s.Sets {
    row := make([]float64, len(fl))
    k := 0
    for _, j := range set {
        if !fixed[j] {
            row[pos[j]] = 1
            k++
        }
    }
    if k > t {
        rows = append(rows, row)
    }
}
y := kernel(rows, len(fl))
step, hit := math.Inf(1), -1
for k, j := range fl {
    if y[k] > 1e-12 && (1-x[j])/y[k] < step {
        step, hit = (1-x[j])/y[k], j
    } else if y[k] < -1e-12 && (-1-x[j])/y[k] < step {
        step, hit = (-1-x[j])/y[k], j
    }
}
for k, j := range fl {
    x[j] += step * y[k]
}
```

测试抽取100个随机系统，每个系统是30个点上的30个集合，每对点与集合以概率$0.1$相连。对每个系统，测试检查结果是否为一个偏差至多为$2t - 1$的着色。

## 稀疏系统与密集系统

该定理最适合稀疏系统：当$t = 3$时，对任意$n$，界都是5。对于稠密系统，它就不够好了。在$n$个点上的$n$个集合组成的随机系统中，若$p = 1/2$，则$t$的度约为$n/2$，界$2t - 1$约为$n$，比随机着色还差。

::: remark rem:dsc-beck-fiala-conjecture (贝克与菲拉的猜想)
Beck 和 Fiala 猜想：对每个最大度为$t$的系统，都有$\operatorname{disc}(\mathcal{S}) \le C \sqrt{t}$，其中$C$是绝对常数。这个问题尚未解决。Banaszczyk 证明了$n$个点上的系统有量级为$\sqrt{t \log n}$的界[@banaszczyk1998]。目前仅以$t$表示的最佳已知界仍然只有量级$t$。
:::

::: check chk:dsc-beck-fiala
1. 在证明中，为什么当$t = 1$时$a < p$成立？定理对$t = 1$是怎么说的，为什么不用证明就清楚？
2. 至多含$t$个点的集合永远不会活动。证明给出它的和的什么界？由它的大小又能推出哪个更好的界？
3. 对于$t = 4$的系统，对恰有3个点的集合$S$，证明能给出$\lvert \chi(S) \rvert$的哪些值？
:::
