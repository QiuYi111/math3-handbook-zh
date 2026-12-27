---
title: 算法
---

@thm:dsc-spencer的证明要考察全部$2^n$种着色，就像@alg:dsc-partial-search对$n \le 20$那样。所以它给不出快速算法。25 年来，已知的高效算法只达到$\sqrt{n \ln n}$的阶，与随机着色相同。

## Bansal 以及 Lovett 和 Meka 的算法

Bansal 给出了一个随机算法，在多项式时间内对$n$个点上的$n$个集合找到偏差为$O(\sqrt{n})$的着色 [@bansal2010]。他的算法让$[-1, 1]^n$中的向量作小幅随机移动。它通过求解半定规划来选择每一步的分布，部分着色引理说明该规划有解。Lovett 和 Meka 找到一种更简单的行走，不需要半定规划，也不需要关于着色存在性的定理 [@lovettmeka2015]。他们的主要步骤是分量为实数的部分着色。

::: proposition prop:dsc-lovett-meka (Lovett 和 Meka) {lean="none: a randomized algorithm with Gaussian walks; algorithms are not modeled"}
设$v_1, \dots, v_m$是$\mathbb{R}^n$中的向量，$x_0 \in [-1, 1]^n$，并设$c_1, \dots, c_m \ge 0$是满足下式的数：
$$ \sum_{i=1}^{m} \exp(-c_i^2/16) \le \frac{n}{16} . $$
设$\delta > 0$。存在随机算法，以至少$1/10$的概率找到点$x \in [-1, 1]^n$，使得对每个$i$都有$\lvert (x - x_0) \cdot v_i \rvert \le c_i \lVert v_i \rVert$，并且对至少$n/2$个指标$j$有$\lvert x_j \rvert \ge 1 - \delta$。它的运行时间关于$m$、$n$和$1/\delta$是多项式。
:::

我们陈述这一结果而不加证明 [@lovettmeka2015，定理 4]。对一个集合系统，令$v_i$为$S_i$的零一向量，于是$\lVert v_i \rVert = \sqrt{\lvert S_i \rvert} \le \sqrt{n}$。当$m = n$时，所有$c_i$都取$4 \sqrt{\ln 16} = 6.66$，条件成立。于是第一步使每个和的变化至多为$6.66 \sqrt{n}$，并使至少一半的坐标接近$\pm 1$。和@thm:dsc-spencer的证明一样，我们在剩余坐标上重复这一步，最后取整。各步中的$c_i$逐步缓慢增长，就像@thm:dsc-spencer的证明中$\lambda$的增长那样，各步的界加起来仍为$O(\sqrt{n})$。

## 行走

Lovett 和 Meka 的行走路径位于由点$x \in [-1, 1]^n$构成的多面体内，对每个$i$都有$\lvert (x - x_0) \cdot v_i \rvert \le c_i \lVert v_i \rVert$。它从$x_0$出发，每次迈一个小的高斯步。当某坐标到达$\pm 1$时，该坐标就冻结。当某集合的约束达到其界时，该集合就成为紧的。之后的每一步都垂直于已冻结的坐标和紧的集合，因此行走停留在已到达的面上。由于它沿多面体的面移动，所以称为边行走。$c_i$的条件保证只有少数集合变紧，从而使很多坐标冻结。

程序对集合系统运行这种行走的简化形式，取$x_0 = 0$，所有集合共用一个界$b$。完整的着色需要每个坐标都冻结。所以，如果行走在那之前就到达多面体的顶点，程序就提高这个界。

::: algorithm alg:dsc-walk (一种简单的边行走)
1. 设$x = 0$和$b = \delta$，没有点冻结，也没有集合紧
2. 如果每个点都已冻结，返回着色$x$和界$b$
3. 如果冻结的坐标和紧的集合张成$\mathbb{R}^n$，就令$b \leftarrow b + \delta$，并令没有集合是紧的
4. 抽取向量$u$，其分量是相互独立的标准正态随机变量；将它投影到与冻结坐标和紧集合都正交的空间上，再乘以$\gamma$
5. 令$x \leftarrow x + \tau u$，其中$\tau \le 1$取使$x$仍在$[-1, 1]^n$内、并且对每个$\lvert x(S_i) \rvert \le b$都成立的最大值
6. 冻结每个满足$x_j = \pm 1$的点，把每个满足$\lvert x(S_i) \rvert = b$的集合标为紧的，然后转到第 2 步
:::

界$b$只增不减，并且每一步对每个集合都保持$\lvert x(S_i) \rvert \le b$。所以行走返回的着色，其偏差至多等于最后的界。@fig:dsc-walk展示了正方形中的一条路径。

::: figure fig:dsc-walk {fig=d4-dsc-walk width=1}
@alg:dsc-walk在$n = 2$个点、集合$S = \{1, 2\}$上的行走，其中$\delta = 1/2$，步长为$\gamma = 0.1$（种子为 4）。行走从带形区域$\lvert x_1 + x_2 \rvert \le 1/2$中的 0 出发，游走到它的边缘，然后沿边缘移到边$x_1 = 1$。在这里它停在一个顶点上，于是界升到 1，变成颜色较浅的带形区域。然后它沿这条边向下走到角点$(1, -1)$。这条路径共 92 步，界上升一次。
:::

`examples/D4/discrepancy`中的函数`Walk`维护着冻结坐标和紧集合张成空间的一组标准正交基。它用 Gram-Schmidt 步骤逐个加入新约束，为准确起见做两遍；若某个值与界相差不超过$10^{-9}$，就把它当作在界上。一步的流程如下。

```go file=examples/D4/discrepancy/discrepancy.go region=walk
u := make([]float64, n)
for k := range u {
    u[k] = rng.NormFloat64()
}
for _, q := range basis {
    d := dot(q, u)
    for k := range u {
        u[k] -= d * q[k]
    }
}
tau := 1.0
for j := range u {
    u[j] *= gamma
    if !frozen[j] && u[j] != 0 {
        tau = min(tau, (math.Copysign(1, u[j])-x[j])/u[j])
    }
}
for i, set := range s.Sets {
    if d := sumF(set, u); !tight[i] && d != 0 {
        tau = min(tau, (math.Copysign(bound, d)-sumF(set, x))/d)
    }
}
for j := range x {
    x[j] += tau * u[j]
}
```

测试在十组随机系统上运行行走过程，每组包含50个集合、50个点，使用$\delta = \sqrt{50}$和$\gamma = 0.1$。它验证行走最终达到完全着色，每个集合的和不超过最后的界限，且该界限至少为$\delta$。我们未对$b$的上升次数给出任何限制。@exr:dsc-compute-walk将行走与其他着色进行比较。

## 本章未涉及的内容

几何偏差研究的是：$n$个点在单位正方形中，相对于所有矩形、圆盘或其他形状，分布得有多均匀；Matoušek 的书中有相关论述[@matousek1999]。Komlós 猜想要求存在符号$x_j$，使得$\sum_j x_j v_j$的所有分量都被一个绝对常数所界，对所有长度至多为 1 的向量$v_j$都成立。它蕴含了 Beck 和 Fiala 的猜想，并且至今未解。Banaszczyk 的定理给出了$O(\sqrt{\log n})$这样的界[@banaszczyk1998]。

::: check chk:dsc-algorithms
1. 验证$n \exp(-c^2/16) \le n/16$对$c = 4 \sqrt{\ln 16}$成立，并计算$c$。
2. 在@fig:dsc-walk中，当路径到达带状区域边缘的边$x_1 = 1$时，为何会停在顶点上？
3. 为什么每一步的@alg:dsc-walk都保持紧集的和不变？
:::
