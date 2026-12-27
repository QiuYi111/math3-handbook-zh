---
title: 禁止的二部图
---

若$H$是二部图，则当$n$足够大时，Turán图$T_2(n)$包含$H$，前几节的界限就说明不了什么了。本节说明，此时$\operatorname{ex}(n, H)$远小于$n^2$。对于4-圈，本节找到了精确的阶$n^{3/2}$，其构造来自有限几何中的一个图。

## Kővári-Sós-Turán界

每个二部图$H$都是某个$K_{s,t}$的子图，所以只需禁止$K_{s,t}$即可。证明用两种方法计算图中的星$K_{1,s}$，如@fig:tur-kst所示。

::: figure fig:tur-kst {fig=d3-tur-kst width=0.65}
$s = 2$和$t = 3$的双重计数。(a) 一个度数为4的顶点是$\binom{4}{2} = 6$个星$K_{1,2}$的中心。(b) 集合$\{x, y\}$是$x$和$y$的每个公共邻居所对应的一个星的叶集。若没有$K_{2,3}$，则这样的公共邻居至多有两个。
:::

::: theorem thm:tur-kst (Kővári-Sós-Turán界) {lean="none: Mathlib defines the Zarankiewicz numbers but does not have the Kővári-Sós-Turán bound; the proof is long"}
设 $1 \le s \le t$。则
$$ \operatorname{ex}(n, K_{s,t}) \le \frac{1}{2} (t - 1)^{1/s}\, n^{2 - 1/s} + \frac{(s - 1)\, n}{2} . $$
:::

::: proof
设$G$有$n$个顶点、$m$条边，且不含$K_{s,t}$。计数数对$(v, S)$，其中$S$是$v$的$s$个邻点组成的集合。顶点$v$出现在$\binom{\deg v}{s}$个数对中。由$s$个顶点组成的集合$S$至多出现在$t - 1$个数对中，因为若$S$有$t$个公共邻点，就会得到$K_{s,t}$。所以
$$ \sum_v \binom{\deg v}{s} \le (t - 1) \binom{n}{s} \le \frac{(t - 1)\, n^s}{s!} . $$ {#eq:tur-kst-count}
设$y_v = \max(\deg v - s + 1, 0)$。则$\binom{\deg v}{s} \ge y_v^s / s!$：当$\deg v < s$时，两边都为0；否则，$\deg v (\deg v - 1) \cdots (\deg v - s + 1)$的$s$个因子中每个都至少为$y_v$。设$\bar y$为各$y_v$的平均值。若$\bar y = 0$，则所有度数都小于$s$，该界成立。否则，对$h \ge -1$应用伯努利不等式$(1 + h)^s \ge 1 + sh$得到$y_v^s \ge \bar y^s + s \bar y^{s-1} (y_v - \bar y)$，再对$v$求和得$\sum_v y_v^s \ge n \bar y^s$。结合@eq:tur-kst-count，
$$ n \bar y^s \le (t - 1)\, n^s , \qquad \text{so} \qquad \bar y \le (t - 1)^{1/s}\, n^{1 - 1/s} . $$
每个顶点满足$\deg v \le y_v + s - 1$，所以$2m/n \le \bar y + s - 1$，由此得到该界。
:::

所以，当$s$和$t$固定时，$\operatorname{ex}(n, K_{s,t}) = O(n^{2 - 1/s})$；并且对每个二部图$H$，都有$\operatorname{ex}(n, H) = o(n^2)$。当$s = t = 2$时，该界为$\operatorname{ex}(n, C_4) \le \frac{1}{2} n^{3/2} + \frac{n}{2}$，因为$K_{2,2} = C_4$。

## 一个不含4圈的几何结构

好的下界需要一个图，其中任意两个顶点都没有两个公共邻点，但大多数顶点对恰好有一个公共邻点。有限几何可以给出这样的图。对于素数$p$，模$p$的整数构成域$\mathbb{F}_p$（@def:field）。只需验证逆元：若$a \not\equiv 0$，则映射$x \mapsto ax$在$p$个类上是一一对应的，因为$p \mid a(x - y)$推出$p \mid x - y$，所以存在某个$x$满足$ax \equiv 1$。

$\mathbb{F}_p$上的[射影平面]{.idx}以$\mathbb{F}_p^3$中过原点的直线为点。每个点是某个非零向量$x$的所有非零倍数$\lambda x$构成的集合。非零向量有$p^3 - 1$个，每个点包含$p - 1$个，所以共有$p^2 + p + 1$个点。向量$(1, y, z)$、$(0, 1, z)$和$(0, 0, 1)$使每个点恰好被命名一次。条件$x \cdot y = x_1 y_1 + x_2 y_2 + x_3 y_3 = 0$在$x$或$y$乘以非零标量时不变，因此它是点与点之间的关系。

::: definition def:tur-polarity-graph (极性图)
设$p$为素数。**极性图**$\operatorname{ER}_p$以$\mathbb{F}_p$上射影平面的$p^2 + p + 1$个点为顶点；两个不同的点$x$和$y$满足$x \cdot y = 0$时相邻。
:::

::: lean def:tur-polarity-graph
:::

满足$x \cdot x = 0$的点$x$会与自身相邻，我们略去这些自环。这样的点称为[绝对点]{.idx}。@fig:tur-polarity展示了$\operatorname{ER}_3$。

::: figure fig:tur-polarity {fig=d3-tur-polarity width=0.48}
极性图$\operatorname{ER}_3$，每个点用其坐标命名。它有13个顶点和24条边。四个空心顶点是绝对点，度数为3；其余顶点度数为4。任意两个顶点至多有一个公共邻点。
:::

::: theorem thm:tur-polarity (极性图) {lean="none: needs the projective plane over ZMod p and counts of its points; the proof is long"}
设$p$为素数。

1. $\operatorname{ER}_p$有$p + 1$个度数为$p$的顶点和$p^2$个度数为$p + 1$的顶点，所以它有$\frac{1}{2} p (p + 1)^2$条边。
2. $\operatorname{ER}_p$没有$C_4$。
:::

::: proof
我们证明第2部分；第1部分见@exr:tur-polarity。4-圈中有两个相对顶点，它们有两个公共邻点。设$x$和$y$为不同的点。公共邻点$z$满足$x \cdot z = 0$和$y \cdot z = 0$。向量$x$和$y$线性无关，所以这两个线性方程的解空间维数为$3 - 2 = 1$。这个解空间对应一个点。因此$x$和$y$至多有一个公共邻点。
:::

在`examples/D3/extremal`中，函数`Polarity`根据点的列表构建$\operatorname{ER}_p$：

```go file=examples/D3/extremal/extremal.go region=polarity
for i, x := range pts {
    for j := i + 1; j < len(pts); j++ {
        y := pts[j]
        if (x[0]*y[0]+x[1]*y[1]+x[2]*y[2])%p == 0 {
            mustAdd(g, i, j)
        }
    }
}
```

该测试对$p = 2, 3, 5, 7, 11, 13$，用所有顶点对的公共邻点计数来检查@thm:tur-polarity的两部分。

::: theorem thm:tur-c4 ($\operatorname{ex}(n, C_4)$的阶) {lean="none: an asymptotic result that needs the polarity graphs and primes in short intervals"}
当$n \to \infty$时，$\operatorname{ex}(n, C_4) = \left(\frac{1}{2} + o(1)\right) n^{3/2}$。
:::

::: proof
上界是@thm:tur-kst，其中$s = t = 2$。对于下界，设$p$是满足$p^2 + p + 1 \le n$的最大素数。图$\operatorname{ER}_p$添加$n - p^2 - p - 1$个孤立顶点后不含$C_4$，且至少有$\frac{1}{2} p (p+1)^2 > \frac{1}{2} p^3$条边。我们直接引用一个数论事实而不加证明：对任意$\varepsilon > 0$和所有足够大的$x$，在$(1 - \varepsilon) x$与$x$之间存在一个素数。因此$p \ge (1 - o(1)) \sqrt{n}$，该图至少有$(\frac{1}{2} - o(1))\, n^{3/2}$条边。
:::

布朗在$\mathbb{F}_p^3$[@brown1966]中利用球面构造了不含$K_{3,3}$且约有$\frac{1}{2} n^{5/3}$条边的图，因此@thm:tur-kst的指数对$s = 2$和$s = 3$是正确的。对于$K_{4,4}$以及圈$C_8$，极值数的阶尚不清楚。

::: check chk:tur-bipartite
1. @thm:tur-kst对$s = 1$给出什么结果？把它与不含$K_{1,t}$的图对照检验。
2. 列出域$\mathbb{F}_2$上射影平面的点，并画出$\operatorname{ER}_2$。
3. 解释为什么两个不同点的向量线性无关。
:::
