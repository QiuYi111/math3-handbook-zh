---
title: 计算距离
---

## 网格上的最小值

设$n = 1$和$H(p) = \frac12 p^2$，且在网格点$x_j = jh$、$0 \le j < N$处已知$g$。我们把对$y$的最小值换成网格上的最小值：
$$ U_i = \min_{0 \le j < N} \Big\{ \frac{(x_i - x_j)^2}{2t} + g(x_j) \Big\} . $$ {#eq:phj-grid-min}
误差有多大？设$y$为$u(x_i, t)$的极小点，设$x_j$为满足$|x_j - y| \le \frac h2$的网格点。由于$u(x_i, t) \le U_i$和$|x_i - y| \le Kt$（@exr:phj-lipschitz-slope），我们得到
$$ 0 \le U_i - u(x_i, t) \le \frac{|x_i - y|}{t} \cdot \frac h2 + \frac{h^2}{8t} + \frac{Kh}{2} \le Kh + \frac{h^2}{8t} , $$ {#eq:phj-grid-error}
只要$[x_i - Kt, x_i + Kt]$落在网格的区间内。

直接计算需要$N^2$步。下一种方法的步数与$N$成正比。每个$j$对应一条抛物线$\frac{(x - x_j)^2}{2t} + g(x_j)$，而$u$是这些抛物线的下包络。它们都有相同的首项系数，所以任意两条恰好相交一次。取$x = \xi h$和$a = \frac{h^2}{2t}$，抛物线$i < j$交于
$$ \xi = \frac{i + j}{2} + \frac{g(x_j) - g(x_i)}{2a(j - i)} , $$ {#eq:phj-crossing}
在此点右侧，抛物线$j$较低。因此我们维护一份包络线上抛物线的列表，记录它们的起始位置。

::: algorithm alg:phj-hopf-lax (网格上的霍普夫-拉克斯公式)
1. 输入：值$g_0, \dots, g_{N-1}$，步长$h$，时间$t$
2. 对$j = 0, 1, \dots, N - 1$：计算抛物线$j$与列表最后一条抛物线$i$的交点@eq:phj-crossing。如果它不在$i$的起始位置的右侧，就删去$i$，并尝试它前面的抛物线。然后把$j$加入列表，并以这个交点作为它的起始位置
3. 从左到右遍历网格点，同时维护列表，在每个点处取那里最低的抛物线的值
4. 返回值 $U_0, \dots, U_{N-1}$
:::

```go file=examples/N9/hopflax/hopflax.go region=envelope
a := h * h / (2 * t)
var hull []int     // the parabolas on the envelope, from left to right
var from []float64 // parabola hull[k] is the lowest one from from[k] on
for j := range g {
    s := math.Inf(-1)
    for len(hull) > 0 {
        i := hull[len(hull)-1]
        s = float64(i+j)/2 + (g[j]-g[i])/(2*a*float64(j-i))
        if s > from[len(from)-1] {
            break
        }
        hull, from = hull[:len(hull)-1], from[:len(from)-1]
    }
    hull, from = append(hull, j), append(from, s)
}
u, k := make([]float64, len(g)), 0
for i := range u {
    for k+1 < len(hull) && from[k+1] <= float64(i) {
        k++
    }
    d := float64(i - hull[k])
    u[i] = a*d*d + g[hull[k]]
}
return u
```

被删去的抛物线$i$在何处都不需要：在它开始之前，较早的抛物线更低；在它之后，抛物线$j$更低。每条抛物线只添加一次，至多删除一次，所以步数与$N$成正比。该方法由 Felzenszwalb 和 Huttenlocher 提出[@felzenszwalbhuttenlocher2012]。对@ex:phj-corners的解，当$h = \frac{1}{100}$和$t = \frac12, 1, \frac32$时，程序除舍入误差外是精确的，因为极小点都是网格点。

## 快速扫掠

对于步长为$h$的正方形网格上的$|\nabla u| = 1$，我们用查分近似导数，差分指向波前来自的一侧。设$a$是某网格点两个水平邻点中的较小值，$b$是两个竖直邻点中的较小值。该点处的值$U$由下式定义：
$$ \max(U - a, 0)^2 + \max(U - b, 0)^2 = h^2 . $$ {#eq:phj-upwind}
当$U > \min(a, b)$时，左边随$U$递增，因此恰好有一个解：
$$ U = \begin{cases} \min(a, b) + h , & |a - b| \ge h , \\ \frac12 \big( a + b + \sqrt{2h^2 - (a - b)^2} \big) , & |a - b| < h . \end{cases} $$ {#eq:phj-update}

::: algorithm alg:phj-sweeping (用快速扫掠计算距离)
1. 输入：步长为$h$的正方形网格，源点处的值为$0$，其余各点的值为$\infty$
2. 遍历网格的所有点，如果@eq:phj-update小于当前值，就用它替换
3. 按点的另外三种顺序重复第2步：两个下标各自递增或递减
4. 重复步骤2和步骤3，直到没有值发生变化，然后返回这些值
:::

```go file=examples/N9/hopflax/hopflax.go region=update
func update(a, b, h float64) float64 {
    if a > b {
        a, b = b, a
    }
    if !(b-a < h) { // also true if a and b are infinite
        return a + h
    }
    return (a + b + math.Sqrt(2*h*h-(b-a)*(b-a))) / 2
}
```

每个值只依赖值更小的邻点，所以信息沿特征线传播。按下标递增的顺序扫一遍，就能一次把信息沿所有向右上方向延伸的特征线传过去。四种顺序分别处理四个象限的方向。赵证明了收敛性和误差估计[@zhao2005]。

对于单位正方形中心处的一个源，一轮四次扫描就得到最终值。当$h = \frac{1}{40}, \frac{1}{80}, \frac{1}{160}, \frac{1}{320}$时，最大误差依次为$0.0256$、$0.0155$、$0.0092$、$0.0053$。误差与$h|\log h|$的比值在$0.27$和$0.30$之间。对数来自源点处，那里距离的二阶导数量级为$\frac1r$。

::: check chk:phj-computing
1. 当$h = 1$和$a = b = 0$时，由@eq:phj-update求$U$。这是到哪条直线的距离？
2. 为什么抛物线$j = 0$在@alg:phj-hopf-lax中永远不会被删除？
:::
