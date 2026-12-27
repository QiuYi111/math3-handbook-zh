---
title: 直方图与核密度估计
---

当$F$具有密度$f$时，$f$的图像比$F$的图像提供了更多信息：值的集中程度、是否存在一个或两个峰值，以及尾部衰减的速度。经验分布函数没有密度，因此我们必须对其进行平滑处理。本节研究两种常用方法：直方图和平滑核密度估计。每种方法都有一个数值来设定平滑程度，且每种方法都以偏差换取方差。

## 直方图作为估计

S13的直方图以等宽的区间统计数值。要使其成为$f$的估计值，需将计数除以$n$，再除以区间宽度$h$。设区间为$B_j = (a + (j-1)h, \, a + jh]$，对应整数$j$，令$N_j$为落在$B_j$中的样本值个数。直方图的估计值是
$$ \hat{f}(x) = \frac{N_j}{nh} \quad \text{for } x \in B_j . $$
它是一个分段常数函数，总面积为$\sum_j h \frac{N_j}{nh} = 1$，因此它是概率密度。

将 $x$ 放入 bin $B_j$ 中，设 $p_j = F(a + jh) - F(a + (j-1)h)$ 为该 bin 的概率。计数 $N_j$ 服从参数为 $n$ 和 $p_j$ 的二项分布，如 @prop:desc-ecdf-moments 所示。所以
$$ \mathbb{E}[\hat{f}(x)] = \frac{p_j}{h}, \qquad \operatorname{Var}(\hat{f}(x)) = \frac{p_j (1 - p_j)}{n h^2} . $$
$\frac{p_j}{h}$ 是 bin 内 $f$ 的平均值，而不是 $f(x)$。如果 $f$ 的导数有界，则它与 $f(x)$ 的差值最多为 $h \sup \lvert f' \rvert$。对于小的 $h$ 和 $p_j \approx f(x) h$，方差约为 $\frac{f(x)}{nh}$。

两个误差方向相反。窄区间具有较小的偏差且包含的数值较少，因此区间之间的高度会跳跃。宽区间包含许多数值且偏差较大，因此会使峰值变平。均方误差约为$C_1 h^2 + \frac{C_2}{nh}$，当$h$的数量级为$n^{-1/3}$时最小。@fig:desc-histogram-bins展示了一个模拟样本中的三种情况。

::: figure fig:desc-histogram-bins {fig=p2-desc-histogram-bins width=1}
三个直方图显示了一个包含200个值的模拟样本，该样本来自两个正态分布的混合。两个分布的权重分别为：0.6对应均值为0，0.4对应均值为2，且两者的标准差均为0.5。真实密度以虚线表示。（a）bin宽度为0.1时，图像显得嘈杂。（b）bin宽度为0.5时，能清晰看到两个峰值。（c）bin宽度为2时，两个峰值被隐藏了。
:::

直方图有两个缺陷。其数值取决于直方图区间的起始点$a$，移动$a$由$\frac{h}{2}$决定会改变形状。其阶梯状结构会在$f$中本不存在的地方产生跳跃。

## 核密度估计

核估计在每个数据值处放置一个小而平滑的峰，并将这些峰相加。这个峰是密度$K$，即核函数，按宽度$h$进行缩放。

::: definition def:desc-kde (核密度估计)
设$K$是$\mathbb{R}$上的概率密度，且$h > 0$。以$K$为核、$h$为**带宽**，样本$X_1, \ldots, X_n$的**核密度估计**为
$$ \hat{f}_h(x) = \frac{1}{nh} \sum_{i=1}^n K\Bigl( \frac{x - X_i}{h} \Bigr) , \qquad x \in \mathbb{R} . $$
:::

::: lean def:desc-kde
:::

通常的核是标准正态密度 $K(u) = \frac{1}{\sqrt{2\pi}} e^{-u^2/2}$。每个峰都是均值为 $X_i$、标准差为 $h$ 的正态密度，估计值是这些峰的平均。穆雷·罗森布拉特和伊曼纽尔·帕岑提出了这类估计，并证明了它们的首批性质 [@rosenblatt1956; @parzen1962]。

::: proposition prop:desc-kde-density (核估计是一种密度估计。)
函数$\hat{f}_h$是每一个样本的概率密度。如果$X_i$具有密度$f$，那么对于每一个$x$
$$ \mathbb{E}[\hat{f}_h(x)] = \int_{\mathbb{R}} K(u) \, f(x - hu) \, du . $$
:::

::: proof
每一项至少为 0，所以 $\hat{f}_h \ge 0$。对于一项，代入 $u = \frac{x - X_i}{h}$，$dx = h \, du$ 得到 $\int \frac1h K(\frac{x - X_i}{h}) \, dx = \int K(u) \, du = 1$。$n$ 个积分的平均值为 1。对于平均值，所有项具有相同的分布，所以
$$ \mathbb{E}[\hat{f}_h(x)] = \frac1h \int K\Bigl(\frac{x - y}{h}\Bigr) f(y) \, dy = \int K(u) \, f(x - hu) \, du , $$
用代换$y = x - hu$。
:::

::: lean prop:desc-kde-density
:::

均值是关于$f$在$x$附近的加权平均，覆盖一个宽度约为$h$的窗口。因此，核估计与直方图有同样的权衡。设$K$是满足$\int u^2 K(u) \, du = 1$的对称核，正态核就是如此，并设$f$的二阶导数有界。把$f(x - hu)$作到二阶的泰勒展开，得到偏倚约为$\frac{h^2}{2} f''(x)$；一阶项相消，因为$K$是对称的。方差约为$\frac{f(x)}{nh} \int K^2$。均方误差约为$C_1 h^4 + \frac{C_2}{nh}$，当$h$的量级为$n^{-1/5}$时最小。

## 选择带宽

$n^{-1/5}$前面的最佳常数取决于$f''$，而这一点我们并不知道。经验法则按标准差为$\sigma$的正态分布$f$来计算它。对正态核，结果是$h = (\frac43)^{1/5} \sigma n^{-1/5} \approx 1.06 \, \sigma n^{-1/5}$。Bernard Silverman 提出了一个更小的版本，它还能防止数值出现在很远的远处[@silverman1986]：
$$ h = 0.9 \, \min\Bigl( s, \frac{Q_3 - Q_1}{1.34} \Bigr) \, n^{-1/5} . $$
这个法则对单峰分布是一个好的起点。对于双峰分布，它平滑过度；最好把该值减半和加倍各试一次。

::: algorithm alg:desc-kde (核密度估计)
输入数据 $x_1, \ldots, x_n$、带宽 $h > 0$ 和一组点 $z_1, \ldots, z_m$。输出：在这些点上 $\hat{f}_h$ 的取值。

1. 若未给出$h$，则计算$s$及四分位数，并令$h$为Silverman的值。
2. 对于每个网格点 $z$，设 $S = 0$。
3. 对于每个数据值 $x_i$，令 $u = \frac{z - x_i}{h}$，并将 $\frac{1}{\sqrt{2\pi}} e^{-u^2/2}$ 加到 $S$ 中。
4. 返回 $\hat{f}_h(z) = \frac{S}{nh}$。
:::

```go file=examples/P2/describe/describe.go region=kde
sum := 0.0
for _, xi := range xs {
    u := (x - xi) / h
    sum += math.Exp(-u*u/2) / math.Sqrt(2*math.Pi)
}
return sum / (float64(len(xs)) * h)
```

::: example ex:desc-kde-sleep (睡眠数据的核估计)
对于睡眠数据，$s = 1.23$和线性四分位数分别是1.05和1.7，因此$\frac{Q_3 - Q_1}{1.34} = 0.485$。最小值是0.485，且$h = 0.9 \cdot 0.485 \cdot 10^{-1/5} = 0.28$。@fig:desc-kde显示了十个峰，每个峰的高度为$\frac{1}{10 \cdot 0.28 \sqrt{2\pi}} = 0.14$，以及它们的总和。估计值在1.3附近有一个高耸的峰值，那里有六个数值聚集，还有一个单独的小峰在4.6处。
:::

::: figure fig:desc-kde {fig=p2-desc-kde width=1}
(a) 使用正态核函数对睡眠数据进行核估计，采用 $h = 0.28$：十个尖峰，细长，其总和即为估计结果。 (b) 使用不同带宽对 @fig:desc-histogram-bins 样本进行核估计：带宽为 0.09（细）、0.34（粗）和 1.4（虚线点划）。中间那个是 Silverman 的值；真实密度以虚线表示。
:::

::: pitfall pit:desc-kde-support (质量位于可能值之外)
等待时间是正数，但正态核在接近 0 处会给出一些 0 以下的质量。于是估计在 0 附近偏低，而在$f$为 0 的地方却出现正值。对于有下界的数据，先估计变换后的密度，例如对正数$X$取$\ln X$，再变换回来。
:::

::: check chk:desc-density
1. 一个包含500个值的直方图，有一个宽度为0.2的区间，其中有40个值。求该区间的估计高度。
2. 求$n = 1000$个正态值的西尔弗曼带宽，已知$s = 2$和$Q_3 - Q_1 = 2.7$。
3. 为什么@fig:desc-kde(a)的核估计有十个峰，总面积却是 1？
:::
