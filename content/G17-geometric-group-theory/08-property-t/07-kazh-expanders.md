---
title: 扩张图
---

在一个好的网络中，任取不超过一半节点的节点集，它与其余节点之间都有许多连线，尽管每个节点只有很少的连线。1973年，马古里斯找到了第一批这类明确的网络，性质（T）就是他的工具 [@margulis1973; @hoory2006]。

::: definition def:kazh-expander (扩张图族)
**扩张图族**是一列有限连通图$\Gamma_1, \Gamma_2, \dots$，具有以下性质：所有图中的每个顶点都有相同数目的边，即$d$；顶点数趋于无穷；并且存在$c > 0$，使得对所有$i$都有$\lambda_1(\Gamma_i) \geq c$。这里，$\lambda_1$是$1 - A$的最小正特征值，$A$是取$d$个邻居平均值的算子。
:::

允许有自环和多条边，每条都计算在内。数$\lambda_1$是图的*间隙*。有$n$个顶点的圈，其间隙为$1 - \cos\frac{2\pi}{n}$，它趋于$0$，所以这些圈不构成扩张子族。对顶点集$F$，记$\partial F$为介于$F$与其补集之间的边的集合。

::: proposition prop:kazh-boundary (间隙大则边界大)
设$\Gamma$是一个有限连通图，每个顶点有$d$条边；设$F$是至多占其一半顶点的集合。则$|\partial F| \geq \frac{d}{2}\lambda_1|F|$。
:::

::: proof
设$V$为顶点集，且$f = 1_F - \frac{|F|}{|V|}$。这个函数的和为$0$，所以$\langle (1 - A)f, f \rangle \geq \lambda_1\|f\|^2$。与@eq:kazh-link-energy中一样，左边是$\frac1d \sum |f(x) - f(y)|^2$在边上的和，它等于$\frac1d|\partial F|$。并且$\|f\|^2 = |F|\big( 1 - \frac{|F|}{|V|} \big) \geq \frac12|F|$。
:::

现在设$G$是一个群，有有限生成元集$S$，设$N$是一个有限指数的正规子群。设$\Gamma(G/N)$是以$G/N$为顶点集的图，其中每个$s \in S$对每个$x$给出一条从$x$到$xs$的边。因此每个顶点都有$2|S|$条边，即使某些生成元在$G/N$中变成相等也是如此。

::: theorem thm:kazh-margulis (马古里斯)
设$(S, \varepsilon)$是$G$的一个 Kazhdan 对。对每个有限指数的正规子群$N \neq G$
$$ \lambda_1(\Gamma(G/N)) \geq \frac{\varepsilon^2}{2|S|} . $$ {#eq:kazh-margulis}
所以，如果$G$有有限指数的正规子群$N_1, N_2, \dots$，且指数趋于无穷，那么图$\Gamma(G/N_i)$构成一个扩张图族。
:::

::: proof
由@thm:kazh-generated，集合$S$生成$G$，所以图是连通的。让$G$以$(\rho(g)f)(x) = f(xg)$的方式作用在满足和为$0$的函数$f \colon G/N \to \mathbb{C}$上。固定函数是常数，所以它是$0$。于是对每个$f$，都有某个$s_0 \in S$满足$\|\rho(s_0)f - f\| \geq \varepsilon\|f\|$。算子$A$是$2|S|$个算子$\rho(s)$和$\rho(s^{-1})$（$s \in S$）的平均值。与@eq:grow-energy中一样，
$$ \langle (1 - A)f, f \rangle = \frac{1}{4|S|} \sum_{s \in S} \big( \|\rho(s)f - f\|^2 + \|\rho(s^{-1})f - f\|^2 \big) \geq \frac{2\varepsilon^2}{4|S|}\|f\|^2 , $$
因为$s_0$和$s_0^{-1}$对$f$的移动距离相同。
:::

::: example ex:kazh-sl3-gaps (群 SL(3, Z/p))
模素数$p$的约化把$SL(3, \mathbb{Z})$映到$SL(3, \mathbb{Z}/p)$上，因为初等矩阵也生成这个群。它的阶为$p^3(p^3 - 1)(p^2 - 1)$。用六个初等矩阵时，每个顶点有$12$条边。当$p = 2$时，每个$e_{ij}$是自身的逆元，它的边是双重的。这些间隙来自一个程序，旁边列出的是顶点数相同的圈的间隙（@fig:kazh-gaps）。

| $p$ | 顶点数 | $SL(3, \mathbb{Z}/p)$的间隙 | 圈的间隙 |
|---|---|---|---|
| $2$ | $168$ | 0.264 | $7.0 \cdot 10^{-4}$ |
| $3$ | $5616$ | 0.226 | $6.3 \cdot 10^{-7}$ |
| $5$ | $372000$ | 0.147 | $1.4 \cdot 10^{-10}$ |
| $7$ | $5630688$ | 0.123 | $6.2 \cdot 10^{-13}$ |

取$\varepsilon = \frac{1}{480}$时，界@eq:kazh-margulis只有$3.6 \cdot 10^{-7}$，但它对所有$p$都成立。[@kalubanowak2018]中的计算机证明对所有$SL(3, \mathbb{Z})$的有限商都给出$0.0450$。
:::

::: figure fig:kazh-gaps {fig=g17-kazh-gaps width=0.85}
间隙随顶点数变化的关系，两者都取对数尺度。圈的间隙以斜率$-2$下降。当$p = 2, 3, 5, 7$时，群$SL(3, \mathbb{Z}/p)$的间隙始终保持在虚线$0.0450$之上。
:::

::: algorithm alg:kazh-gap (凯莱图的间隙)
输入：一个有限群，一个包含逆元的生成元列表，以及一个容差$\tau$。输出：从上方对$\lambda_1$的近似。

1. 通过与生成元相乘找出$1$的所有元素，并保存每个元素的邻居列表。
2. 从一个具有随机值的函数$f$开始。减去它的均值，再除以它的范数。
3. 计算$Af$和能量$E = \langle f, (1 - A)f \rangle$。如果上一步中$E$的下降量小于$\tau$，则返回$E$。
4. 把$f$替换为$\frac12(f + Af)$，按第2步归一化，然后转到第3步。
:::

$\frac12(1 + A)$的所有特征值都在$[0, 1]$中。在和为$0$的函数上，最大的特征值是$1 - \frac12\lambda_1$，其特征向量占优。始终有$E \geq \lambda_1$，所以除了舍入误差，输出绝不会太小。

```go file=examples/G17/property_t/gap.go region=gap
// Gap returns the least positive eigenvalue of 1 - A for a connected regular
// graph with a symmetric list of neighbours. It iterates (1 + A)/2 on the
// functions with sum 0.
func Gap(next [][]int32, tolerance float64) float64 {
    n := len(next)
    f, h := make([]float64, n), make([]float64, n)
    x := uint64(1)
    for i := range f { // a start with no symmetry
        x = x*6364136223846793005 + 1442695040888963407
        f[i] = float64(x>>40) / (1 << 24)
    }
    for old := math.Inf(1); ; {
        normalize(f)
        energy := 0.0
        for i, row := range next {
            mean := 0.0
            for _, j := range row {
                mean += f[j]
            }
            mean /= float64(len(row))
            energy += f[i] * (f[i] - mean)
            h[i] = (f[i] + mean) / 2
        }
        if old-energy < tolerance {
            return energy
        }
        old = energy
        f, h = h, f
    }
}
```

::: check chk:kazh-expanders
1. 对于哪些$n$，顶点数为$n$的循环的间隙小于$\frac{1}{100}$？
2. 一个每个顶点有$4$条边的图有$1000$个顶点，间隙为$0.1$。从一个有$500$个顶点的集合中至少有多少条边连向外面？
3. $\mathbb{Z}$有有限商$\mathbb{Z}/n$。对它们来说，@thm:kazh-margulis的证明在哪里失效？
:::
