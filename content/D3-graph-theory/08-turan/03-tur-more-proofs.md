---
title: 另外两个证明
---

Turán定理说，一个缺少少数边的图包含一个大的团。取补图，它就变成：边数很少的图含有一个大的独立集。本节先用随机顺序证明这一补图形式，然后用二次型第四次证明该定理。

## 卡罗-魏界

::: theorem thm:tur-caro-wei (卡罗-魏界)
每张图$G$都满足
$$ \alpha(G) \ge \sum_{v} \frac{1}{\deg v + 1} . $$
:::

::: lean thm:tur-caro-wei
:::

右边的和是 **Caro-Wei界** $G$。对于 $K_n$它是 $n \cdot \frac{1}{n} = 1$，对于没有边的图它是 $n$；两者都是精确的。

::: proof
将顶点随机排列，所有$n!$种顺序等可能。设$S$为那些在所有邻居之前出现的顶点集合。如果$u$与$v$相邻，则其中必有一个先出现，因此它们不可能同时属于$S$。所以$S$是独立集。

固定一个顶点$v$。顶点$v$及其$\deg v$个邻居按照某种顺序出现在一个序列中，且这些$\deg v + 1$个顶点中每一个作为它们中的第一个的概率相等。因此，$v \in S$以概率$1/(\deg v + 1)$发生。令$X_v$为事件$v \in S$的指示变量。由期望的线性性质（@thm:linearity-expectation-finite），
$$ \mathbb{E}\,|S| = \sum_v \mathbb{E}\, X_v = \sum_v \frac{1}{\deg v + 1} . $$
由@prop:dp-first-moment可知，某顺序得到$|S| \ge \mathbb{E}\,|S|$，而此$S$是一个独立集。
:::

@fig:tur-caro-wei展示了一个实例。该证明是一个随机算法，其期望输出大小即为该界限。

::: figure fig:tur-caro-wei {fig=d3-tur-caro-wei width=0.62}
八个顶点的随机排列，用数字1到8表示。填充的顶点都排在它们所有邻点之前。它们构成一个大小为3的独立集，超过该图的Caro-Wei界$\frac{137}{60} \approx 2.28$。
:::

::: algorithm alg:tur-caro-wei (Caro-Wei随机顺序)
一个图 $G$。

1. 随机选择顶点的顺序 $v_1, \dots, v_n$
2. 返回集合 $S$中的 $v_i$，使得 $v_i$的每一个邻点都是 $v_j$且具有 $j > i$。
:::

在`examples/D3/extremal`中，函数`CaroWei`以顺序作为输入：

```go file=examples/D3/extremal/extremal.go region=carowei
var s []int
for _, v := range order {
    first := true
    for _, w := range g.Neighbors(v) {
        if pos[w] < pos[v] {
            first = false
            break
        }
    }
    if first {
        s = append(s, v)
    }
}
```

测试在$n \le 7$的所有随机图的$n!$种排列上运行它。每次输出都是独立集，并且$|S|$的均值恰好等于Caro-Wei界，正如证明所述。

::: corollary cor:tur-independence (平均度数)
一个具有$n$个顶点和平均度$d$的图有$\alpha(G) \ge \dfrac{n}{d + 1}$。
:::

::: proof
由向量$(\deg v + 1)^{-1/2}$和$(\deg v + 1)^{1/2}$的柯西-施瓦茨不等式得，
$$ n^2 \le \sum_v \frac{1}{\deg v + 1} \cdot \sum_v (\deg v + 1) = \sum_v \frac{1}{\deg v + 1} \cdot n(d + 1) . $$
除以$n(d+1)$，并使用@thm:tur-caro-wei。
:::

::: lean cor:tur-independence
:::

## 由Caro-Wei界推出Turán定理

设$G$有$n$个顶点，$m$条边且无$K_{r+1}$。其补图$\overline{G}$有$\alpha(\overline{G}) = \omega(G) \le r$。$\overline{G}$的平均度为$n - 1 - d$，其中$d = 2m/n$是$G$的平均度。由@cor:tur-independence，
$$ r \ge \alpha(\overline{G}) \ge \frac{n}{n - d} , $$
所以$n - d \ge n/r$，并且$m = nd/2 \le \left(1 - \frac{1}{r}\right) \frac{n^2}{2}$。当$r$整除$n$时，这就是Turán定理的界。对于其他$n$，它略弱于$t_r(n)$，但它来自一个关于所有图的命题，而不仅限于不含$K_{r+1}$的图。

## Motzkin-Straus 定理

第四种证明将图转化为一个函数。设$G$的顶点为$1, \dots, n$，邻接矩阵为$A$。在单纯形上
$$ \Delta = \{ x \in \mathbb{R}^n : x_v \ge 0 \text{ for all } v, \ x_1 + \dots + x_n = 1 \} $$
考虑二次型
$$ f(x) = \sum_{uv \in E} x_u x_v = \tfrac{1}{2}\, x^{\mathsf{T}} A x . $$
把$x$看作是把一个单位重量分配到各顶点上的方法；那么$f(x)$就是各条边所收集到的重量。

::: theorem thm:tur-motzkin-straus (Motzkin-Straus 定理) {lean="none: an optimization over the simplex; the proof is long"}
对于每一个具有至少一个顶点的图 $G$，
$$ \max_{x \in \Delta} f(x) = \frac{1}{2}\left(1 - \frac{1}{\omega(G)}\right) . $$
:::

下界很容易。在最大团$K$的每个顶点上放权重$1/\omega$，在其余顶点上放$0$。则$f(x) = \binom{\omega}{2} / \omega^2 = \frac{1}{2}(1 - 1/\omega)$。上界通过在两个不相邻的顶点之间转移权重，正如对称化操作移动边一样（@exr:tur-motzkin-straus）。

现在设$G$不含$K_{r+1}$，所以$\omega(G) \le r$。给每个顶点放权重$1/n$。则$f(x) = m/n^2$，定理给出$m/n^2 \le \frac{1}{2}(1 - 1/r)$。这又一次得到了Turán界$m \le (1 - 1/r)\, n^2/2$。第10章将借助$A$的特征值再次回到这一形式。

::: check chk:tur-more-proofs
1. 计算星图$K_{1,n}$的Caro-Wei界，并与$\alpha(K_{1,n})$比较。
2. 当$r$整除$n$时，计算$T_r(n)$的Caro-Wei界。$\alpha(T_r(n))$是多少？
3. 对于5-圈，找一个满足$f(x) = \frac{1}{4}$的点$x \in \Delta$。是否有点使值更大？
:::
