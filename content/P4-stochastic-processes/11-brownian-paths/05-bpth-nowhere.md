---
title: 处处不单调
---

P3证明了几乎每条路径在任何时刻都没有导数（@thm:brown-nowhere-differentiable）。单调函数在几乎所有时刻都有导数（@thm:ldiff-monotone），所以几乎没有路径在任何区间上单调。时间$0$附近的零点给出一个简短的直接证明，并确定了最大值。

::: proposition prop:bpth-nowhere-monotone (没有单调区间) {lean="none: the proof needs a countable union over intervals with rational ends and the signs of the increments, a long argument that is not in Lean yet"}
几乎必然地，路径不在任何正长度区间上单调。
:::

::: proof
设$r \ge 0$为有理数。由布朗运动$(B_{r+t} - B_r)_{t \ge 0}$的@cor:bpth-zeros-near-zero，几乎必然地，每个区间$(r, r + \varepsilon)$都包含满足$B_u > B_r$的时刻$u$和满足$B_v < B_r$的时刻$v$。几乎必然地，这对所有有理数$r \ge 0$成立。正长度区间内部含有一个有理数$r$。在$r$右侧，路径在$B_r$的两侧都取值，所以不单调。
:::

有理时刻是可数的，所以有一个零概率事件能涵盖它们全部，并且每个区间都会遇到其中一个。同样的想法也适用于局部最大值。一个时刻$t > 0$是路径的局部最大值，如果对$t$附近某个区间内的所有$u$，都有$B_u \le B_t$；它是严格的局部最大值，如果对$t$附近某个区间内的所有$u \ne t$，都有$B_u < B_t$。

::: proposition prop:bpth-local-maxima (局部最大值) {lean="none: the proof needs the laws of the maxima on disjoint intervals, which are not in Lean yet"}
几乎必然地，路径的每个局部最大值都是严格的，并且局部最大值出现的时刻是可数的，在$[0, \infty)$中稠密。局部最小值也是如此。
:::

::: proof
对于有理数$0 \le a < b$，令$M_{a,b}$为$B$在$[a, b]$上的最大值。

*密集的。* 几乎必然地，路径在$B_a$之后的时刻取值高于$a$，如同上一证明所示。对于右端点，观察$R_u = B_b - B_{b-u}$和$0 \le u \le b$。对于$u, v \le b$，其协方差为$b - (b - v) - (b - u) + \min(b - u, b - v) = \min(u, v)$，因此它在$[0, b]$上的联合分布与布朗运动相同。@cor:bpth-zeros-near-zero的证明仅使用了接近$0$的有理时刻的取值，因此几乎必然地，$R$在任意接近$0$的时刻取负值。这意味着$B$在$b$之前取值高于$B_b$。所以$M_{a,b}$在$(a, b)$内部被达到，并且在该处路径具有局部最大值。这几乎必然对所有有理数$a < b$同时成立。

*严格。* 设$a < b < c < d$是有理数，$a \ge 0$。那么
$$ M_{c,d} - M_{a,b} = (M_{c,d} - B_c) + (B_c - B_b) + (B_b - M_{a,b}) . $$
这三个项是关于$[c, d]$、$[b, c]$和$[a, b]$的增量的函数，因此彼此独立。中间一项服从正方差的正态分布。若其中一个变量无原子，则独立变量之和也无原子，所以$\mathbb{P}(M_{a,b} = M_{c,d}) = 0$。几乎必然地，对所有这样的有理时间，$M_{a,b} \ne M_{c,d}$成立。

取一条具有这一性质的路径，假设$t$是一个非严格的局部最大值。那么存在$\eta \in (0, t)$和$u \ne t$，满足$\lvert u - t \rvert < \eta$、$B_u = B_t$和$B_v \le B_t$，对$\lvert v - t \rvert < \eta$成立。选择位于$(t - \eta, t + \eta)$内的有理数$a < b < c < d$，使得$[a, b]$包含$u, t$与$[c, d]$中的较小者和较大者。则$M_{a,b} = B_t = M_{c,d}$，矛盾。

*可数。* 对严格局部最大值$t$，选取有理数$a < t < b$，使得对$[a, b]$中所有$u \ne t$都有$B_u < B_t$。数对$(a, b)$决定了$t$，而这样的数对有可数多个。过程$-B$对极小值给出同样的结论。
:::

在网格上，一个内部时刻是局部最大值，如果它前一步为正、后一步为负。这一事件的概率为$\frac14$，所以有$n$步的网格平均有$(n - 1)/4$个局部最大值。@fig:bpth-local-maxima显示了两个网格。

::: figure fig:bpth-local-maxima {fig=p4-bpth-local-maxima width=1.0 panels=2}
两个网格上模拟路径的局部最大值，numpy 随机种子为$4$。圆点标出取值大于其两个相邻网格点的网格时刻。（a）网格间距为$2^{-5}$时，有$8$个这样的点。（b）网格间距为$2^{-9}$时，有$134$个，约占其$511$个内部时刻的四分之一。
:::

::: example ex:bpth-exceptional (迭代对数失效的时刻)
固定一个时刻$s > 0$。由@cor:bpth-local-lil，几乎必然地，$(B_{s+h} - B_s) / \sqrt{2 h \log \log(1/h)}$的上极限是$1$。所以$s$几乎必然不是局部最大值。但几乎每条路径都有局部最大值，而在每个局部最大值处，当$h$很小时，该比值至多为$0$。所以存在使该规律失效的随机时刻，而且它们稠密。推论中的零概率事件依赖于$s$，而这些零概率事件对所有$s > 0$取并，包含几乎每条路径。
:::

这个例子说明了有理时刻能做什么，不能做什么。关于区间的性质可以从可数多个区间推广到所有区间。在每个单独时刻几乎必然成立的性质，不一定在所有时刻都成立。

::: check chk:bpth-nowhere
1. 几乎必然地，$B$在$[0, 1]$上的最大值是否只在一个时刻取到？
2. 如果其中一个变量服从$N(0, \sigma^2)$，其中$\sigma > 0$，为什么独立变量之和没有原子？
3. 在$[0, 1]$中，$B$的最小值几乎必然在多少个时刻取得？对$\lvert B \rvert$回答同一个问题。
:::
