---
title: 计算
---

$2^k$个三角形的并集，其边界有很多角。但它的面积有一个简单的公式。如果我们沿一个区域走，并让区域在左侧，那么$\frac12 \oint (x \, dy - y \, dx)$就是面积。并集的边界由各条边上不在其他三角形内的部分构成。每条边与一个凸集相交于一个区间。

::: algorithm alg:hkk-union-area (三角形并集的面积)
输入：三角形，顶点按逆时针顺序给出。

1. 对每条从$q$到$q'$的边和每个其他三角形，求出使$q + t(q' - q)$在这个三角形内的$t \in [0, 1]$的区间。如果两个三角形有方向相同的共线边，则公共部分只保留给第一个三角形。
2. 按左端点给这条边上的区间排序，然后依次走过它们。这样就得到$[0, 1]$中没有被任何区间覆盖的部分。
3. 对每个空出的部分，设它在平面上的端点为$a$和$b$，把$\frac12 (a_1 b_2 - a_2 b_1)$加到面积上。
:::

```go file=examples/N13/kakeya/kakeya.go region=union
cuts = cuts[:0]
for j, other := range ts {
    if lo, hi := covered(p, d, other, j < i); j != i && lo < hi {
        cuts = append(cuts, [2]float64{lo, hi})
    }
}
sort.Slice(cuts, func(a, b int) bool { return cuts[a][0] < cuts[b][0] })
end := 0.0
for _, c := range append(cuts, [2]float64{1, 1}) {
    if c[0] > end { // the part from end to c[0] is on the boundary
        area += cross(along(p, d, end), along(p, d, c[0])) / 2
    }
    end = math.Max(end, c[1])
}
```

::: example ex:hkk-union (手算两个三角形)
设$T_1$的顶点为$(0, 0)$、$(2, 0)$、$(0, 2)$，设$T_2$是$T_1$向左平移$1$得到的。公共部分的顶点为$(0, 0)$、$(1, 0)$、$(0, 1)$，所以并集的面积为$2 + 2 - \frac12 = \frac72$。现在按算法来算。

直线$y = 0$上的边贡献$0$，因为对过$0$的直线上的点，有$a_1 b_2 - a_2 b_1 = 0$。$T_1$在直线$x = 0$上的边也一样。从$(2, 0)$到$(0, 2)$的$T_1$的边不与$T_2$相交，它贡献$\frac12 (2 \cdot 2 - 0) = 2$。从$(1, 0)$到$(-1, 2)$的$T_2$的边是$T_1$中的边，其中$t \in [0, \frac12]$。它的空出部分从$(0, 1)$到$(-1, 2)$，贡献$\frac12 (0 \cdot 2 - 1 \cdot (-1)) = \frac12$。从$(-1, 2)$到$(-1, 0)$的$T_2$的边是空出的，贡献$\frac12 (0 + 2) = 1$。总和为$2 + \frac12 + 1 = \frac72$。
:::

结果精确到舍入误差。对$N$个三角形，代价为$O(N^2 \log N)$；而$k = 10$，也就是$1024$个三角形，只需几秒钟。树本身就是一个遍历@thm:hkk-perron中步骤的短循环。

::: algorithm alg:hkk-tree (佩隆树)
输入：一个三角形，以及$[\frac12, 1)$中的比率$\alpha_1, \dots, \alpha_k$。长度是底边的倍数。

1. 把底边分成$2^k$部分。每个细三角形是一个组，其“心”的底边长为$\beta = 2^{-k}$。所有平移都为$0$。
2. 对$i = 1, \dots, k$：把各组两两配对。平移右组中的每个三角形，使它“心”的底边起点位于左“心”起点向右距离$\beta - 2(1 - \alpha_i)\beta$处。然后把$\beta$换成$2\alpha_i\beta$。
3. 返回这些细三角形及其平移。
:::

@fig:hkk-area 将面积与上下界进行比较。对于相等的比值 $\alpha_k$，面积略低于证明的上界，因为部分耳状部分有重叠。比值 $\alpha_i = \frac{k + 2 - i}{k + 3 - i}$ 和 @exr:hkk-best-ratio 在每一步都将心脏的高度降低相同的长度 $\frac{1}{k+2}$。对于这些比值，计算出的面积为 $\frac{2}{k+2} |T|$（在四舍五入误差范围内），因此耳状部分不重叠。数 $\frac{2}{k+2}$ 是上界的最小值，但不是面积的最小值。其他比值会得到略小的面积，因为部分耳状部分有重叠。对于 $k = 3$ 以及比值 $\frac23$、$\frac78$、$\frac23$，其值为 $\frac{1553}{3888} |T| = 0.3994 \, |T|$，小于 $\frac25 |T|$（@exr:hkk-search）。

::: figure fig:hkk-area {fig=n13-hkk-area width=0.85}
$2 \le k \le 10$ 时树的面积，以 $|T|$ 为单位。圆圈是 $\alpha = \alpha_k$ 时的上界 @eq:hkk-perron，深色点是该比值下的计算面积。浅色点是使用 @exr:hkk-best-ratio 中的比值算出的面积，它们位于曲线 $\frac{2}{k+2}$（虚线）上。
:::

::: check chk:hkk-computing
1. 为什么一个三角形的边如果落在另一个三角形内部，就不增加面积？
2. 当 $k = 10$ 时，树有多少条边？步骤 1 最多计算多少个区间？
:::
