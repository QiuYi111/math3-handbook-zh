---
title: 计算这些 (families)
---

## 贪心选择

对有限个球，@thm:hcov-besicovitch的证明可以写成一个程序。我们每次取半径最大的球，所以只需排序一次。

::: algorithm alg:hcov-greedy (贪心构造的不相交球族)
有限个闭球 $\overline{B}(x_i, r_i)$。输出：一组不相交的球，它们的并集包含每一个中心 $x_i$。
1. 按半径从大到小排列这些球。
2. 查看列表。如果某球的中心位于已选定的球内，则跳过该球。
3. 否则选中它，放入第一个没有与它相交的球的族中。如果没有这样的族，就新开一族。
:::

对于$m$个球，这最多需要做$m^2$次距离测试。函数`meets`判断一个圆盘是否与某个球族相交。

```go file=examples/N20/covering/covering.go region=greedy
// Disc is the closed disc with the center (X, Y) and the radius R.
type Disc struct{ X, Y, R float64 }

func dist(a, b Disc) float64 { return math.Hypot(a.X-b.X, a.Y-b.Y) }

// Greedy returns families of disjoint discs, as indices into d. The discs of
// all families together contain every center.
func Greedy(d []Disc) (families [][]int) {
    order := make([]int, len(d))
    for i := range order {
        order[i] = i
    }
    sort.SliceStable(order, func(a, b int) bool { return d[order[a]].R > d[order[b]].R })
next:
    for _, i := range order {
        for _, f := range families {
            for _, k := range f {
                if dist(d[i], d[k]) <= d[k].R {
                    continue next // the center i is covered already
                }
            }
        }
        for j, f := range families {
            if !meets(d, i, f) {
                families[j] = append(f, i)
                continue next
            }
        }
        families = append(families, []int{i})
    }
    return families
}
```

::: example ex:hcov-random-discs (随机圆盘)
取单位正方形内的$m$个随机中心，半径在$0.05$到$0.2$之间随机选取。在一次运行中，程序得到以下数值。

| $m$ | $60$ | $100$ | $1000$ | $10000$ |
| --- | --- | --- | --- | --- |
| 选定的圆盘 | $18$ | $19$ | $22$ | $22$ |
| 球族 | $4$ | $4$ | $5$ | $6$ |

第一列是@fig:hcov-colors。所选圆盘的数量始终有界，因为半径为$\frac49 r_i$的圆盘互不相交。球族的数量远小于证明中的上界$81$。
:::

## 开头部分的数字

程序的第二部分计算网格中与面积为$1$的圆盘$D$相交的正方形和六边形，再把它们的直径的平方相加。

| 边 $h$ | $\frac1{10}$ | $\frac1{100}$ | $\frac1{1000}$ | 极限 |
| --- | --- | --- | --- | --- |
| 正方形 | $2.4000$ | $2.0464$ | $2.0045$ | $2$ |
| 六边形 | $2.2000$ | $1.5940$ | $1.5448$ | $1.5396$ |

误差来自与圆相交的部分。由@thm:hcov-lebesgue可知，无论小集合取什么形状，任何覆盖的下极限都不会低于$\frac4\pi = 1.2732$。

::: check chk:hcov-computing
1. 为什么@alg:hcov-greedy的第2步永远不会让某个中心没被覆盖？
2. 将第1步改为使最小半径优先出现。在@eq:hcov-choice中的两个不等式中，哪一个被打破？
:::
