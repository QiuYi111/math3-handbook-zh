---
title: 超图与性质 B
---

图是以二元集为元素的集合族。许多问题需要更大的集合，例如有限几何中的直线，或列表着色中的列表。本节对这类集合族中的点着色，使集合族中没有任何一个集合是单色的，并求出需要多少个集合才能阻止所有着色。

## 超图

::: definition def:fmm-hypergraph (超图)
**超图** $H = (V, E)$ 由点的有限集 $V$（也称为顶点）和由 $V$ 的非空子集组成的集合 $E$（称为边）组成。设 $k \ge 1$。当每条边恰有 $k$ 个点时，超图 $H$ 是 **k-一致超图**。**一致超图**是某种 $k$ 一致的超图，这里的 $k$ 是某个正整数。
:::

::: lean def:fmm-hypergraph
:::

2-一致超图就是简单图。在@fig:fmm-fano中，过 7 个点的平面直线构成一个 3-一致超图，共有 7 条边。$n$ 个点的所有 $k$-子集构成完全 $k$-一致超图，共有 $\binom{n}{k}$ 条边。

::: definition def:fmm-property-b (性质 B)
如果可以用红色和蓝色给 $V$ 着色，使得没有一条边是单色的，则称超图 $H = (V, E)$ 具有**性质 B**。这样的着色对 $H$ 是好的。
:::

::: lean def:fmm-property-b
:::

这个名称纪念 F. Bernstein（1908）。一个图具有性质 B，当且仅当它是二部图。删除边仍保持性质 B，所以我们问：不具有性质 B 的 $k$-一致超图至少有多少条边？

::: definition def:fmm-m-k (这个数 $m(k)$)
对于$k \ge 2$，设$m(k)$为不具有性质 B 的$k$-一致超图的最少边数。
:::

::: lean def:fmm-m-k
:::

三角形顶点的任何二着色中，至少有一条边的两个端点同色；而最多有 2 条边的图都是森林，因而是二部图。所以$m(2) = 3$。$2k - 1$ 个点上的完全$k$-一致超图不具有性质 B：在任意着色中，至少一种颜色有$k$个点，这些点中包含一条边。所以$m(k) \le \binom{2k-1}{k} < 4^k$。

## 随机着色

::: theorem thm:fmm-property-b-lower (埃爾多斯)
设$k \ge 2$。每个边数少于$2^{k-1}$的$k$-一致超图都具有性质 B。因此$m(k) \ge 2^{k-1}$。
:::

::: proof
设$H = (V, E)$是$k$-一致的，且 $|E| < 2^{k-1}$。独立地掷一枚均匀硬币，把每个点染成红色或蓝色。当边$e$的$k$个点全红或全蓝时，它是单色的，这个概率为$2 \cdot 2^{-k} = 2^{1-k}$。设$X$为单色边的条数。由@eq:fmm-mean-count，
$$
\mathbb{E} X = |E| \, 2^{1-k} < 1.
$$
由@eq:fmm-first-moment得$\mathbb{P}(X = 0) > 0$。所以存在一种着色没有单色边，因此$H$具有性质 B。
:::

::: lean thm:fmm-property-b-lower
:::

证明不仅给出了一种着色方式。随机着色是良好的概率至少为$1 - |E| \, 2^{1-k}$。如果我们不断绘制着色直到得到一种良好的着色，所需的绘制次数服从几何分布，其期望值至多为$1/(1 - |E| \, 2^{1-k})$。

::: algorithm alg:fmm-random-coloring (不断随机着色，直到得到一种好的着色)
```go file=examples/D4/propertyb/propertyb.go region=randomcoloring
// RandomColoring colors each point red or blue by a fair coin, and tries
// again while some edge is monochromatic, at most tries times. It returns the
// set of red points and the number of colorings drawn; ok is false when all
// tries failed.
func RandomColoring(rng *rand.Rand, h Hypergraph, tries int) (red uint64, used int, ok bool) {
    for used = 1; used <= tries; used++ {
        red = rng.Uint64() >> uint(64-h.N)
        if h.Monochromatic(red) == 0 {
            return red, used, true
        }
    }
    return 0, tries, false
}
```
:::

该软件包的测试在 20 个点上随机取 15 条边组成 5-一致族，因此由该界可知，每次抽取为好的着色的概率至少为$1/16$。用生成器 PCG(2, 0) 运行$10\,000$次，平均抽取次数约为$2.27$。界$|E| \, 2^{1-k}$把有两��坏边的着色计算了两次，所以实际上抽到好着色的概率要大得多。

## 一个随机超图

::: theorem thm:fmm-property-b-upper (埃爾多斯) {lean="none: a random choice of edges and an optimization in `n`, with an asymptotic constant; the proof is long"}
对每个$k \ge 2$，都有$m(k) < k^2 2^k$。此外，当$k \to \infty$时，$m(k) \le (1 + o(1)) \frac{\sqrt e \ln 2}{2} k^2 2^k$。
:::

::: proof
当$k$为偶数时取$v = k^2$，当$k$为奇数时取$v = k^2 + 1$。则$v = 2u$为偶数，且$u \ge k$。设$V$为包含$v$个点的集合，且
$$
p = \frac{2 \binom{u}{k}}{\binom{v}{k}}.
$$
独立地选取$V$的$k$-子集$F_1, \dots, F_m$，每个都从全部$\binom{v}{k}$个这样的子集中等可能地选取。允许重复。

固定$V$的一个着色$\chi$，其中有$a$个红点和$v - a$个蓝点。一个均匀随机的$k$-子集在$\chi$下是单色的概率为$f(a)/\binom{v}{k}$，其中$f(a) = \binom{a}{k} + \binom{v-a}{k}$。由帕斯卡法则，$f(a + 1) - f(a) = \binom{a}{k-1} - \binom{v-a-1}{k-1}$。对$a < u$，有$a \le u - 1 < u \le v - a - 1$，所以$f(a + 1) \le f(a)$。因为$f(a) = f(v - a)$，$f$的最小值是$f(u) = 2\binom{u}{k}$。所以每个$F_i$在$\chi$下是单色的概率至少为$p$，并且
$$
\mathbb{P}(\text{no } F_i \text{ is monochromatic under } \chi) \le (1 - p)^m \le e^{-pm}.
$$
一共有$2^v$种着色。由并集界（@thm:union-bound），存在一种对所有$F_i$都好的着色的概率至多为$2^v e^{-pm}$。当$m > v \ln 2/p$时，这个概率小于 1。取$m = \lfloor v \ln 2/p \rfloor + 1$。那么存在某种选取的$F_1, \dots, F_m$，使得没有好的着色。其中互不相同的集合构成一个$k$-一致超图，至多有$m$条边，且不具有性质 B，所以$m(k) \le m$。

还需要给出$p$的下界。我们有
$$
\frac{\binom{u}{k}}{\binom{v}{k}} = \prod_{i=0}^{k-1} \frac{u - i}{2u - i} = 2^{-k} \prod_{i=0}^{k-1} (1 - x_i), \qquad x_i = \frac{i}{v - i}.
$$
由于$v - i \ge k^2 - k + 1$，每个$x_i \le (k - 1)/(k^2 - k + 1) < 1/k \le 1/2$。另外$\sum_i x_i \le \frac{k(k-1)/2}{k^2 - k + 1} < \frac12$和$\sum_i x_i^2 \le \frac1k \sum_i x_i < \frac{1}{2k}$。当$0 \le x \le 1/2$时，级数$\ln(1 - x) = -x - x^2/2 - x^3/3 - \cdots$至少为$-x - \frac{x^2}{2}(1 + x + x^2 + \cdots) = -x - \frac{x^2}{2(1-x)} \ge -x - x^2$。所以$1 - x \ge e^{-x - x^2}$，并且
$$
p \ge 2^{1-k} \exp\Big(-\sum_i x_i - \sum_i x_i^2\Big) \ge 2^{1-k} e^{-1/2 - 1/(2k)}.
$$
因此
$$
m \le \frac{v \ln 2}{p} + 1 \le (k^2 + 1) \ln 2 \cdot 2^{k-1} e^{1/2 + 1/(2k)} + 1.
$$ {#eq:fmm-property-b-upper}
除以$k^2 2^k$。当$k = 2$时，商为$\frac54 \cdot \frac{\ln 2}{2} e^{3/4} + \frac{1}{16} < 0.92 + 0.07 < 1$。当$k \ge 3$时，商至多为$\frac{10}{9} \cdot \frac{\ln 2}{2} e^{2/3} + \frac{1}{72} < 0.77$。所以$m(k) < k^2 2^k$。当$k \to \infty$时，$(k^2 + 1)/k^2 \to 1$且$e^{1/(2k)} \to 1$，这就得到了第二个结论。
:::

这个常数是$\sqrt e \ln 2/2 \approx 0.571$。所以$m(k)$的两个界的因子相差$k^2$的量级。@fig:fmm-property-b给出了$k$较小时的情况。

::: figure fig:fmm-property-b {fig=d4-fmm-property-b width=0.85}
在以 2 为底的对数尺度上，$k = 2, \dots, 14$时$m(k)/2^k$的界。虚线$1/2$是定理@thm:fmm-property-b-lower的下界。实心点表示定理@thm:fmm-property-b-upper证明中的数$m$，位于曲线$k^2$和$0.571 k^2$之间。空心圆点表示真实值$m(2) = 3$和$m(3) = 7$。
:::

该证明对每个$k$都成立，但当$k$较小时很粗糙：它给出$m(2) \le 9$、$m(3) \le 42$和$m(4) \le 145$。该软件包的测试用生成器 PCG(3, 0) 在$v = 10$个点上随机生成 3-集合族。在 1000 个有 42 条边的族中，有 944 个不具有性质 B。在 1000 个有 20 条边的族中，有 59 个不具有性质 B。

## 法诺平面

当$k = 3$时，有一个小而著名的例子。在模 7 的剩余类中，取七条直线$\{i, i + 1, i + 3\}$。$0, 1, 3$的差为$\pm 1$、$\pm 2$、$\pm 3$，它们正好是全部非零剩余类。所以任意两个点恰好在一条直线上，两条直线至多交于一个点。每个点都在 3 条直线上，因为过它的直线把其余 6 个点两两配对覆盖。

::: figure fig:fmm-fano {fig=d4-fmm-fano width=0.9}
7 个点、7 条线的平面，作为不具有性质 B 的 3-一致超图。（a）模 7 意义下的直线$\{i, i + 1, i + 3\}$：三条边、三条中线和圆。（b）一种只有一条单色线的着色，即蓝色的线$\{0, 1, 3\}$。在全部 128 种着色中，没有一种少于一条单色线。
:::

::: proposition prop:fmm-m3 ($m(3)$的值）{lean="none: `m(3) ≤ 7`是一个有限检查，但 m(3) ≥ 7` ranges over all vertex sets"}
@fig:fmm-fano的七条直线构成不具有性质 B 的 3-一致超图，且$m(3) = 7$。
:::

::: proof
把 7 个点染成红色和蓝色，设$C$是一个至少有 4 个点的颜色类。如果$|C| \ge 5$，另一类至多有 2 个点。至多有$3 + 3 - 1 = 5$条直线包含给定的两个点，所以有一条直线完全在$C$内。设$|C| = 4$，并假设$C$中不含直线。那么每条直线与$C$至多交于 2 个点，所以$C$的 6 对点落在 6 条不同的直线上，每条直线恰好包含$C$的 2 个点。这给出 12 个“$C$中的点与过它的直线”的对。因为每个点在 3 条直线上，这样的对恰好有$4 \cdot 3 = 12$个。所以第七条直线不经过$C$，它就是另一个颜色类。在每种情形下都有某条直线是单色的，所以$m(3) \le 7$。

对于$m(3) \ge 7$，设$H$是一个3-一致超图，最多有6条边且不具有性质B。我们可以假设去掉任意一条边后会具有性质B，并且去掉不在任何边中的点。那么每个点至少在两条边上。确实，设$v$仅位于一条边$e$上。对$H$去掉$e$后进行良好着色，要么对$H$是良好的，要么使$e$单色，此时改变$v$的颜色就使$e$良好且不改变其他边。因此$3|E| \ge 2|V|$，且$H$至多有9个点。添加边不会使性质B出现。于是我们得到在点$0, \dots, 8$上的6条不同的边，其中一条为$\{0, 1, 2\}$，不具有性质B。程序从其余83个三元组中尝试所有选择5条边的方案，共$\binom{83}{5} = 29\,034\,396$族，并为每种情况找到一个好的着色，使用@alg:fmm-property-b-search。这一矛盾证明了$m(3) \ge 7$。
:::

::: algorithm alg:fmm-property-b-search (寻找一种好的着色方式)
```go file=examples/D4/propertyb/propertyb.go region=search
// PropertyB goes through all 2^N colorings, N <= 30, and returns the set of
// red points of a coloring with no monochromatic edge; ok is false when there
// is none. The point N-1 stays blue, since swapping the colors keeps a good
// coloring good.
func PropertyB(h Hypergraph) (red uint64, ok bool) {
    for red = 0; red < 1<<uint(h.N-1); red++ {
        if h.Monochromatic(red) == 0 {
            return red, true
        }
    }
    return 0, false
}
```
:::

法诺平面在某种强意义下是一个最小例子。移除任意一条直线$L$，将$L$的点染成红色，其余四个点染成蓝色。每条其他直线恰好与$L$相交于一个点，因此它包含一个红点和两个蓝点。计算机搜索得到$m(4) = 23$，而$m(k)$在$k \ge 5$时仍未知。Radhakrishnan 和 Srinivasan 将下界提高到$c \sqrt{k/\ln k} \, 2^k$，上界$C k^2 2^k$仍是目前已知最好的。

::: check chk:fmm-property-b
1. 一个超图若包含一条仅含一个点的边，是否具有性质 B？
2. 用@thm:fmm-property-b-lower证明：每个有7条边的4-一致超图都具有性质B。
3. 在@thm:fmm-property-b-upper的证明中取$k = 2$，计算$v$、$u$和$p$。
:::
