---
title: 区间映射的熵
---

对于区间上的映射，其熵可以从迭代的图中读出。设$f$在$[0, 1]$上连续。若存在点$0 = c_0 < c_1 < \cdots < c_\ell = 1$，使得$f$在每个区间$[c_{i-1}, c_i]$上严格单调，则称它是分段单调的。这样的$\ell$中最小的称为**折数**$\ell(f)$，这些区间称为$f$的折。@fig:chao-laps展示了逻辑斯蒂映射在$\mu = 3.83$处的迭代，其折数为$2, 4, 8, 14$。

::: figure fig:chao-laps {fig=n10-chao-laps panels=4 width=1.0}
$f, f^2, f^3, f^4$在$[0, 1]$上的图像，其中$f(x) = 3.83\, x(1 - x)$，对角虚线，以及它们的折数。$f^4$的峰高度不等。$f^3$有些折的像不包含转折点$\frac12$，所以$f^4$不把它们折叠，它的折数为$14$而不是$16$。
:::

像$f_\mu$这样的单峰映射有两个折。如果$f^n$把一个折$J$映到区间$I$上，那么$f^{n+1} = f \circ f^n$在$J$上是单调的，除非$f$的转折点$c$位于$I$内。在这种情况下，$J$分裂成$f^{n+1}$的两个折。所以只有当所有折的像都包含$c$时，折数才会加倍。对$f \circ g$作同样的论证可得
$$ \ell(f \circ g) \le \ell(f) \, \ell(g) , \qquad \ell(f^{m + n}) \le \ell(f^m) \, \ell(f^n) . $$ {#eq:chao-laps-sub}
所以$a_n = \log \ell(f^n)$满足$a_{m+n} \le a_m + a_n$，且由@exr:chao-entropy-power中关于次可加序列的引理，$a_n / n$趋于$\inf_n a_n/n$。

::: theorem thm:chao-misiurewicz-szlenk (迈斯图雷维奇与斯伦克)
设$f$是$[0, 1]$上的连续、分段单调映射。则
$$ h(f) = \lim_{n \to \infty} \frac1n \log \ell(f^n) . $$ {#eq:chao-misiurewicz-szlenk}
:::

::: proof
我们证明$h(f)$不超过该极限；另一个不等式见[@misiurewicz1980]。设$E$是一个$(n, \varepsilon)$-分离集，设$J$是$f^n$的一个折。每个满足$i \le n$的$f^i$在$J$上都是单调的：若$f^i$在$J$内某点发生转折，则$f^n = f^{n-i} \circ f^i$在该点两侧会取相同的值。将$E \cap J$中的点排成$x_1 < \cdots < x_m$。对每个$i < n$，各区间$f^i([x_k, x_{k+1}])$互不重叠，所以
$$ \sum_{k=1}^{m-1} \bigl| f^i(x_{k+1}) - f^i(x_k) \bigr| \le 1 . $$
对$i < n$求和，得到的和至多为$n$。对每个$k$，由于$E$是分离集，某个满足$i < n$的项至少为$\varepsilon$。所以$(m - 1) \varepsilon \le n$，并且
$$ s(n, \varepsilon) \le \ell(f^n) \Bigl( \frac{n}{\varepsilon} + 1 \Bigr) . $$
取对数，除以$n$，并令$n \to \infty$：因子$n/\varepsilon + 1$不起作用。
:::

帐篷映射满足$\ell(T^n) = 2^n$，所以$h(T) = \log 2$，再由@thm:chao-entropy-conjugacy得$h(L) = \log 2$。对于逻辑斯蒂族，折数通过追踪每个折的像来计算，方法如上。这些像都是区间，其端点位于$c$的轨道和$[0, 1]$端点的轨道上。所以出现的不同区间很少，每个区间只存储一次，并记下它包含的折数。

::: algorithm alg:chao-laps (单峰映射的折数)
1. 输入：单峰映射$f$，定义在$[0, 1]$上，转折点为$c$；步数$n$
2. $C \leftarrow \{ [0, 1] \mapsto 1 \}$：一张从区间到计数的表
3. 对$k = 1, \ldots, n$：设$C'$为空表。对$C$的每个条目$[a, b] \mapsto m$：若$a < c < b$，就把$m$加到$C'$中$f([a, c])$和$f([c, b])$的条目上；否则加到$f([a, b])$的条目上。设$\ell_k$为$C'$中计数的总和，并令$C \leftarrow C'$
4. 返回 $\ell_1, \ldots, \ell_n$
:::

Go 包`chaos`中的函数`Laps`实现了该算法，`Entropy`返回估计值$\log(\ell_n/\ell_{n-1})$。计数至多为$2^n$，而`Laps`会拒绝$n > 62$，所以它们能放进$64$位。

```go file=examples/N10/chaos/chaos.go region=laps
type iv struct{ lo, hi float64 }
mk := func(a, b float64) iv { return iv{math.Min(a, b), math.Max(a, b)} }
count := map[iv]int64{{0, 1}: 1}
out := make([]int64, n)
for k := 0; k < n; k++ {
    next := map[iv]int64{}
    var total int64
    for j, m := range count {
        if j.lo < c && c < j.hi {
            next[mk(f(j.lo), f(c))] += m
            next[mk(f(j.hi), f(c))] += m
            total += 2 * m
        } else {
            next[mk(f(j.lo), f(j.hi))] += m
            total += m
        }
    }
    count, out[k] = next, total
}
return out, nil
```

在$\mu = 3.83$处给出$2, 4, 8, 14, 24, 40, 66, 108$，在$\mu = 3.9$处给出$2, 4, 8, 16, 30, 54, 96, 168$。比值趋近于$1.618$和$1.716$。在$\mu = 3.2$处，吸引子是一个$2$-环，给出$\ell(f^n) = 2n$，其增长速度过慢，无法产生正熵。

逻辑斯蒂族的一种更快方法使用@def:logi-kneading的揉捏序列。设$\theta_0 = 1$和$\theta_i = \epsilon_1 \cdots \epsilon_i$，其中若$f^i(c) < c$则$\epsilon_i = 1$，若$f^i(c) > c$则$\epsilon_i = -1$。米尔诺与瑟斯顿证明了$h(f) = -\log t_*$，其中$t_*$是$\sum_{i \ge 0} \theta_i t^i$在$(0, 1)$中的最小零点，若不存在则为$h(f) = 0$[@milnor1988]。@fig:chao-entropy-logistic使用了这一结果。

::: figure fig:chao-entropy-logistic {fig=n10-chao-entropy-logistic panels=1 width=0.8}
拓扑熵$h(f_\mu)$在$3.4 \le \mu \le 4$上的情形，由揉捏级数在$301$个参数处的$400$项算出。它增长到$0$，精确到$\mu_\infty = 3.5699$；这是级联的极限。然后它继续增长，在$\mu = 4$处达到$\log 2$。在$1 + \sqrt8$处开启的周期三窗口内，它在$\log \frac{1 + \sqrt5}{2}$处保持平坦。在$\mu = 3.7, 3.83, 3.9$和$4$处，折点数与它吻合，精确到$10^{-3}$。
:::

熵随着$\mu$的增长而不会减少。缠绕序列不会减小（@thm:logi-monotone-kneading），且熵是它的单调函数[@milnor1988]。它在$0$处恰好达到最大值，直到$\mu_\infty$，其中周期是$2$的幂。这是某个一般定理的特例，此处不给出证明。一个区间上的连续映射具有正熵，当且仅当它存在一个素周期不是$2$的幂的周期点[@demelo1993]。由@thm:logi-sharkovskii可知，这样的映射对每一个大的$k$都存在周期为$2^k \cdot 3$的点。

::: check chk:chao-interval-entropy
1. 求$f(x) = x^2$和$f(x) = 1 - x$在$[0, 1]$上的$\ell(f^n)$，以及各自的熵。
2. 设$f$具有$\ell(f) = 3$。@eq:chao-laps-sub允许的最大熵是多少？
3. 在$\mu = 3.83$处，吸引子是一个$3$-环。为何熵仍然为正？
:::
