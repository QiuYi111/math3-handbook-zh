---
title: 寻找直线
---

## 有限域上的直线

设$S = V(F)$是光滑三次曲面，其系数属于$\mathbb{F}_q$。由$\mathbb{F}_q$中的两点张成的直线称为*$\mathbb{F}_q$上的直线*。由@thm:grsm-cells可知，空间中有$(q^2 + 1)(q^2 + q + 1)$条这样的直线，所以当$q$较小时，程序可以逐一检验。

::: algorithm alg:cubs-lines (立方曲面上的直线（在$\mathbb{F}_q$上）)
*输入:*$\mathbb{F}_q$上四元次数为$3$的形式$F$，其中$q \ge 3$。*输出:*$F$为$0$的所有$\mathbb{F}_q$上的直线。

1. 对每种选定的两个主元列，遍历前两行为$u$和$v$的简化行阶梯矩阵。
2. 对所有$s \in \mathbb{F}_q$，计算$F(u)$和$F(su + v)$。若这$q + 1$个值全为$0$，就保留这条直线。
:::

这个检验正确：在直线$F$上，要么$0$，要么是关于两个变量的$3$次形式，而这种形式至多有$3 < q + 1$个零点。

```go file=examples/G7/cubic/cubic.go region=lines
// Contains tells whether F is 0 on L. It looks at the points sU + V and U.
// These are at least four points if the field has three or more elements.
func (F Cubic) Contains(f Field, L Line) bool {
    if F.At(f, L.U) != 0 {
        return false
    }
    for s := range f.Q {
        v := L.V
        for i := range v {
            v[i] = f.Add[f.Mul[s][L.U[i]]][v[i]]
        }
        if F.At(f, v) != 0 {
            return false
        }
    }
    return true
}
```

| 曲面 | 域 | 直线数 | 点数 | 在$\mathbb{F}_q$上三条直线的交点数 |
| --- | --- | --- | --- | --- |
| 费马 | $\mathbb{F}_4$ | $27$ | $45$ | $45$ |
| 费马 | $\mathbb{F}_5$ | $3$ | $31$ | $0$ |
| 费马 | $\mathbb{F}_7$ | $27$ | $99$ | $18$ |
| 克莱布希 | $\mathbb{F}_7$ | $15$ | $85$ | $10$ |
| 克莱布希 | $\mathbb{F}_{11}$ | $27$ | $199$ | $10$ |
| 卡利 | $\mathbb{F}_5$ | $9$ | $41$ | $4$ |
| 卡利 | $\mathbb{F}_7$ | $9$ | $71$ | $4$ |

此表说明直线怎样依赖于域。费马曲面需要$1$的立方根，它们在$\mathbb{F}_4$和$\mathbb{F}_7$中，但$\mathbb{F}_5$中只有根$1$。克莱布希曲面需要$\rho^2 + \rho = 1$的一个根，它在$\mathbb{F}_{11}$中，其中$\rho = 3$，但不在$\mathbb{F}_7$中。在直线数为$27$的各行中，点数遵循一个规律。

::: proposition prop:cubs-points (有27条直线时曲面在该域上的点数) {lean="none: Mathlib has no lines over F_q on cubic surfaces and no count of the points of a blown-up plane, so this count has no statement there"}
如果$27$的$S$的所有直线都是$\mathbb{F}_q$上的直线，那么$S$恰好有$q^2 + 7q + 1$个点在$\mathbb{F}_q$上。
:::

::: proof
设$l$是其中一条直线。经过$l$的$\mathbb{F}_q$上的平面有$q + 1$个，且$l$外的每一点恰好落在其中一个平面上。$l$上的点$p$恰在平面$H$的剩余二次曲线上，当且仅当$p$在平面$H$截得的截面上是奇点，即当$H = \mathbb{T}_pS$时。所以$S$在$\mathbb{F}_q$上的每一点恰好落在$q + 1$条剩余二次曲线中的一条上，于是我们来数这些二次曲线上的点。

按假设，经过$l$的五个三切平面及其直线都定义在$\mathbb{F}_q$上。每个平面在两条直线上给出$2q + 1$个点。其余$q - 4$条二次曲线不可约。这样的二次曲线有$q + 1$个点。当$q$为奇数时，这是@prop:pvar-count-conic。当$q$为偶数时，用引理@lem:cubs-conic证明中的点$N = [e : d : b]$，那里三个导数为$0$。它不在二次曲线上。在经过$N$和另一点$[v]$的直线上，二次曲线的形式$q_0$取值为$q_0(sN + tv) = s^2q_0(N) + t^2q_0(v)$。$\mathbb{F}_q$中每个元素在$\mathbb{F}_q$中恰有一个平方根，所以在每一条经过$N$的$q + 1$条直线上恰有一个零点。总和为
$$ 5(2q + 1) + (q - 4)(q + 1) = q^2 + 7q + 1 . $$ {#eq:cubs-points}
:::

证明还表明$q \ge 4$。当$q = 4$时，全部$45$个点都在这些直线上。

## 配置中的计数

::: algorithm alg:cubs-config (配置的数目)
*输入：*$27$个类@eq:cubs-classes以及数$n$和$d$。*输出：*$n$条直线组成的集合的数目，使得每两条直线的乘积为$d$。

1. 若$n = 0$，则返回$1$。
2. 对列表中每条直线$x$，收集后面满足$x \cdot y = d$的直线$y$。用同样的方法在缩短后的列表中数出$n - 1$条直线的组合。
3. 求这些数的和。
:::

```go file=examples/G7/cubic/config.go region=config
// Families counts the sets of n lines in which each two have the product d:
// triangles for n = 3 and d = 1, sixes for n = 6 and d = 0.
func Families(lines []Class, n, d int) int {
    if n == 0 {
        return 1
    }
    count := 0
    for i, x := range lines {
        var rest []Class
        for _, y := range lines[i+1:] {
            if Dot(x, y) == d {
                rest = append(rest, y)
            }
        }
        count += Families(rest, n-1, d)
    }
    return count
}
```

当$n = 3$且$d = 1$时，结果是$45$，即三切平面的个数。当$d = 0$时，得到$216$组斜配对，以及$n = 2$时的$72$个六元组（共$n = 6$个）。当$n = 7$时，结果为$0$，所以没有七条直线两两斜交。程序还由三个置换生成@thm:cubs-group群，并找到$51840$个元素。

::: check chk:cubs-computing
1. 为什么用$q + 1$个点的检验在$q = 2$时失效？给出一个形式。
2. 费马曲面在$27$上有$\mathbb{F}_{13}$条直线。它在$\mathbb{F}_{13}$上的点有多少个？
3. 克莱布希曲面在$\mathbb{F}_7$上有$85$个点，但@prop:cubs-points的公式给出$99$。为什么这不矛盾？
:::
