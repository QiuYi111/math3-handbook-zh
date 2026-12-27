---
title: 计算
---

## 检验一对

要根据定义判断一对$(A, B)$是否为$\varepsilon$-正则，我们必须尝试$A$和$B$的所有子集。但共同邻居容易计算，而且它们控制着所有大集合的密度。

设$A$和$B$是非空顶点集，满足$a = \lvert A \rvert$、$b = \lvert B \rvert$和$d = d(A, B)$。对于$u, v \in A$，设$c(u, v) = \lvert N(u) \cap N(v) \cap B \rvert$。考虑随机对$c(u, v) \approx d^2 b$，其中$u \ne v$。偏差之和为
$$ \sigma(A, B) = \sum_{u, v \in A} \big\lvert c(u, v) - d^2 b \big\rvert . $$ {#eq:szrl-sigma}

::: proposition prop:szrl-codegree-test (共同邻居的检验)
设$A$和$B$为图的非空顶点集，其中$a$、$b$、$d$和$\sigma(A, B)$如上所述。

1. 设 $0 < \varepsilon \le 1$。若 $\sigma(A, B) \le \frac{\varepsilon^5}{4} a^2 b$，则 $(A, B)$是 $\varepsilon$-正则的。
2. 设 $0 < \eta \le 1$。若 $\sigma(A, B) > \eta a^2 b$，则存在 $X \subseteq A$ 和 $Y \subseteq B$，满足$\lvert X \rvert \ge \frac{\eta}{8} a$，$\lvert Y \rvert \ge \frac{\eta}{8} b$ 和 $\lvert d(X, Y) - d \rvert > \frac{\eta}{8}$。这里 $Y$ 是 $B$，或是集合 $N(v) \cap B$，其中 $v \in A$。
:::

::: proof
思路：第一部分中，我们把密度的偏差写成关于$B$的和并平方，从而使共同邻居出现。第二部分中，一个顶点$v$若有许多不良伙伴$u$，它就能作为见证。

*第一部分.* 设 $X \subseteq A$ 和 $Y \subseteq B$，满足 $\lvert X \rvert \ge \varepsilon a$ 和 $\lvert Y \rvert \ge \varepsilon b$。我们从 $d(X, Y)$ 到 $d(A, Y)$，再到 $d$。对于 $u \in A$，若 $u \in X$，设 $w(u) = \frac{1}{\lvert X \rvert} - \frac{1}{a}$；否则设 $w(u) = -\frac{1}{a}$。这些数的和为 0，且 $\lvert w(u) \rvert \le \frac{1}{\lvert X \rvert} \le \frac{1}{\varepsilon a}$。对于 $y \in B$，设 $f(y)$ 为所有 $w(u)$ 的和，其中遍历所有 $u \in N(y) \cap A$。则 $d(X, Y) - d(A, Y)$ 是 $f$ 在 $Y$ 上的平均值。由于所有 $w(u) w(v)$ 的和为 0，
$$ \sum_{y \in B} f(y)^2 = \sum_{u, v \in A} w(u) w(v) \, c(u, v) = \sum_{u, v \in A} w(u) w(v) \big( c(u, v) - d^2 b \big) \le \frac{\sigma(A, B)}{\varepsilon^2 a^2} \le \frac{\varepsilon^3 b}{4} . $$
利用柯西-施瓦茨不等式
$$ \lvert d(X, Y) - d(A, Y) \rvert \le \Big( \frac{1}{\lvert Y \rvert} \sum_{y \in B} f(y)^2 \Big)^{1/2} \le \Big( \frac{\varepsilon^3 b}{4 \varepsilon b} \Big)^{1/2} = \frac{\varepsilon}{2} . $$
现在对于$y \in B$，设 $g(y) = \frac{1}{a} \lvert N(y) \cap A \rvert - d$。$g$ 在 $B$ 上的平均值为 0，且
$$ \sum_{y \in B} g(y)^2 = \frac{1}{a^2} \sum_{u, v \in A} c(u, v) - d^2 b = \frac{1}{a^2} \sum_{u, v \in A} \big( c(u, v) - d^2 b \big) \le \frac{\sigma(A, B)}{a^2} \le \frac{\varepsilon^5 b}{4} . $$
如前所述，$g$在$Y$上的平均值绝对值至多为$\big( \frac{\varepsilon^5 b}{4 \varepsilon b} \big)^{1/2} = \frac{\varepsilon^2}{2} \le \frac{\varepsilon}{2}$，且该平均值为$d(A, Y) - d$。两步合起来得到$\lvert d(X, Y) - d \rvert \le \varepsilon$。

*第二部分.* 对于$v \in A$，令$d_B(v) = \lvert N(v) \cap B \rvert$。设$D^+$是满足$d_B(v) > (d + \frac{\eta}{8}) b$的$v \in A$组成的集合，设$D^-$是满足$d_B(v) < (d - \frac{\eta}{8}) b$的那些组成的集合。如果其中一个集合至少有$\frac{\eta}{8} a$个元素，那么它是$X$，且$Y = B$。

否则$D^+ \cup D^-$的元素少于$\frac{\eta}{4} a$个。@eq:szrl-sigma的每一项至多为$b$，所以满足$v \in D^+ \cup D^-$的各项之和至多为$\frac{\eta}{4} a^2 b$。其余各项之和大于$\frac{3\eta}{4} a^2 b$。因此存在$D^+ \cup D^-$外的顶点$v \in A$，满足$\sum_{u \in A} \big\lvert c(u, v) - d^2 b \big\rvert > \frac{3 \eta}{4} ab$。设$X^+$是满足$c(u, v) - d^2 b > \frac{\eta}{4} b$的$u \in A$组成的集合，设$X^-$是满足$c(u, v) - d^2 b < -\frac{\eta}{4} b$的那些组成的集合。$X^+ \cup X^-$外的顶点对最后的和贡献至多$\frac{\eta}{4} ab$，所以$\lvert X^+ \rvert + \lvert X^- \rvert > \frac{\eta}{2} a$，且这两个集合之一有超过$\frac{\eta}{4} a$个元素。这个集合是$X$，且$Y = N(v) \cap B$。

由于$v \notin D^+ \cup D^-$，数$d \lvert Y \rvert = d \cdot d_B(v)$与$d^2 b$的差至多为$\frac{\eta}{8} b$。对于$u \in X^+$，这得到$\lvert N(u) \cap Y \rvert = c(u, v) > d \lvert Y \rvert + \frac{\eta}{8} b$。特别地$\lvert Y \rvert > \frac{\eta}{8} b$，对$u \in X^+$取平均得到$d(X^+, Y) - d > \frac{\eta b}{8 \lvert Y \rvert} \ge \frac{\eta}{8}$。对于$u \in X^-$，同样有$c(u, v) < d \lvert Y \rvert - \frac{\eta}{8} b$。由于$c(u, v) \ge 0$，再次得到$\lvert Y \rvert > \frac{\eta}{8} b$，且$d - d(X^-, Y) > \frac{\eta}{8}$。
:::

两部分之间存在间隙。通过检验的一对是$\varepsilon$-正则的。未通过检验、满足$\eta = \frac{\varepsilon^5}{4}$的一对仍可能是$\varepsilon$-正则的。这对正则性引理已经足够，因为未通过会给出使能量增大的集合。我们不能指望有精确的检验：在NP完全性理论的意义下，判断给定的一对是否为$\varepsilon$-正则是一个困难问题[@alonduke1994]。

函数`Witness`遵循证明的第二部分。它尝试所有顶点$v$，并保留能量增长最大的集合。

```go file=examples/D7/regularity/regularity.go region=test
var more, less []int // vertices with a degree that is too large or too small
for _, a := range as {
    if t := g.Density([]int{a}, bs) - d; t > eta/8 {
        more = append(more, a)
    } else if t < -eta/8 {
        less = append(less, a)
    }
}
try(more, bs)
try(less, bs)
for i, row := range g.Common(as, bs) {
    var near, up, down []int // the neighbors of as[i], and the vertices with too many or too few of them
    for _, y := range bs {
        if g[as[i]][y] {
            near = append(near, y)
        }
    }
    for j, c := range row {
        if t := float64(c) - d*d*b; t > eta*b/4 {
            up = append(up, as[j])
        } else if t < -eta*b/4 {
            down = append(down, as[j])
        }
    }
    try(up, near)
    try(down, near)
}
```

这里`d`和`b`是$d$和$\lvert B \rvert$，`Common`返回全部$c(u, v)$的矩阵，`try`将$\lvert X \rvert \lvert Y \rvert (d(X, Y) - d)^2$与迄今为止的最佳值进行比较。

## 算法

::: algorithm alg:szrl-partition (正则划分)
输入：一个顶点集为$V$的图，以及一个数$0 < \varepsilon \le 1$。令$\eta = \frac{\varepsilon^5}{4}$。

1. 从划分 $\mathcal{P} = \{V\}$开始。
2. 对每一对部分$V_i, V_j$（满足$j \le i$），计算$\sigma(V_i, V_j)$。若$\sigma(V_i, V_j) > \eta \, \lvert V_i \rvert^2 \, \lvert V_j \rvert$，则该对*不通过*。对每个不通过的对，按@prop:szrl-codegree-test求出$X \subseteq V_i$和$Y \subseteq V_j$。
3. 如果所有不通过的对（两种顺序都算）的权重之和至多为$\varepsilon$，就停止。结果是$\mathcal{P}$。
4. 否则，用步骤 2 中位于各部分内的所有集合来分割各部分。这得到新的划分$\mathcal{P}$。转到步骤 2。
:::

::: proposition prop:szrl-algorithm (该算法是正确的)
@alg:szrl-partition在少于$2^{20} \, \varepsilon^{-21}$轮分割后停止，其结果是一个$\varepsilon$-正则划分。
:::

::: proof
当它停止时，所有不通过的对按@prop:szrl-codegree-test的第一部分都是$\varepsilon$-正则的，其余各对的权重至多为$\varepsilon$。在一轮分割中，不通过的对的权重都大于$\varepsilon$。对其中每一对，第二部分给出$\lvert X \rvert \lvert Y \rvert (d(X, Y) - d)^2 > \left( \frac{\eta}{8} \right)^4 \lvert V_i \rvert \lvert V_j \rvert$。把@lem:szrl-energy-boost的证明中的见证换成这些集合，就表明能量的增长大于$\varepsilon \left( \frac{\eta}{8} \right)^4 = \varepsilon \left( \frac{\varepsilon^5}{32} \right)^4 = 2^{-20} \varepsilon^{21}$。能量至多为 1。
:::

对一个对求全部数$c(u, v)$大约需要$a^2 b$步，对所有部分对求和每轮至多为$n^3$步。因此，对固定的$\varepsilon$，时间是$n$的多项式。函数`Step`完成一轮计算。

## 实践中会发生什么

数$\eta = \frac{\varepsilon^5}{4}$非常小：当$\varepsilon = 0.25$时，它约为$0.00024$。@eq:szrl-sigma中满足$u = v$的各项之和至少为$a (d - d^2) b$。若$a < \frac{d - d^2}{\eta}$，则该和大于$\eta a^2 b$，所以当$d = \frac{1}{2}$时，$A$中顶点数不超过 1000 的每个对都不通过。因此对小图，我们用较大的数$\eta$运行程序，并观察能量。

取@fig:szrl-iteration中的图，它有三个隐藏组，每组 80 个顶点。按隐藏组划分的能量为$0.3107$。下表列出当$\varepsilon = 0.1$且$\eta = 0.02$时的`Partition`。

| 轮次 | 0 | 1 | 2 | 3 |
| --- | --- | --- | --- | --- |
| 部分数 | 1 | 4 | 29 | 240 |
| 能量 | 0.2209 | 0.2625 | 0.3159 | 0.4700 |

两轮之后，程序找到了结构。第三轮破坏了结果：小部分中的随机差异看起来像结构，每个顶点都成为单独的一部分。此时能量就是图的密度$0.4700$。

函数`Greedy`更谨慎。每一轮它只分割一个对，即增长最大的那个对。@fig:szrl-iteration展示了它的六步。三步后有 8 个部分，能量为$0.3098$，接近隐藏组。接下来三步总共增长不到$0.004$。曲线变得这样平坦，实际就是已经找到结构的标志。

::: pitfall pit:szrl-practice (正则性引理与数据)
不必使用引理中的常数来规划计算。这个想法依然有用：在公共邻居差异最大的地方进行切割，并在能量不再增长时停止。
:::

::: check chk:szrl-computing
1. 设$A$和$B$各有$k$个顶点，它们之间的边构成一个完美匹配。求$\sigma(A, B)$。
2. 检验接受满足$\eta = 0.02$的一对。那么@prop:szrl-codegree-test在哪些$\varepsilon$下会判定它是$\varepsilon$-正则的？
3. @alg:szrl-partition的步骤 3 使用两种顺序下各对的权重。为什么对$(V_i, V_j)$（满足$j < i$）的检验也能说明$(V_j, V_i)$的情况？
:::
