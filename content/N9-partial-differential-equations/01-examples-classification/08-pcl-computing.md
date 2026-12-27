---
title: 计算一种类型
---

package`examples/N9/classify`可求出方程在某一点处的类型，以及哈达玛问题中误差的增长。

::: algorithm alg:pcl-type (由特征值决定的类型)
在一点处符号的对称矩阵$M = (a_{ij})$，以及一个容差$\varepsilon > 0$。输出：数值$n_+$、$n_-$、$n_0$和类型。

1. 用雅可比旋转法计算矩阵$M$的特征值$\lambda_1, \dots, \lambda_n$。
2. 设 $m = \max_i |\lambda_i|$。若 $m = 0$，返回“不是二阶”。
3. 若$|\lambda_i| \le \varepsilon m$成立，则将$\lambda_i$计为零，其余项计其符号。
4. 返回@def:pcl-types-n的类型，若计数不符合任何类型，则返回"none"。
:::

一个雅可比旋转会使一个非对角线元素变为$0$。经过若干次遍历所有数对后，矩阵将接近对角阵，误差范围内可视为对角阵。若不设定容差，舍入误差可能会改变抛物型矩阵的类型。函数`classify`执行第4步。

```go file=examples/N9/classify/classify.go region=type
// classify returns the type for the numbers of positive, negative and
// zero eigenvalues.
func classify(pos, neg, zero int) string {
    n := pos + neg + zero
    switch {
    case zero == n:
        return "not of order 2"
    case pos == n || neg == n:
        return "elliptic"
    case zero == 0 && (pos == 1 || neg == 1):
        return "hyperbolic"
    case zero == 1 && (pos == n-1 || neg == n-1):
        return "parabolic"
    }
    return "none"
}
```

下表是程序在$\varepsilon = 10^{-12}$时的运行结果。最后一行是马赫数为$M$的气体稳态流动，取自@exr:pcl-mach。

| 方程 | 特征值 | 类型 |
| --- | --- | --- |
| $u_{xx} + 4u_{xy} + u_{yy} = 0$ | $3$, $-1$ | 双曲的 |
| $u_{xx} - 2u_{xy} + u_{yy} = u_x$ | $2$，$0$ | 抛物型 |
| $y u_{xx} + u_{yy} = 0$，在$y = -0.25$处 | $1$，$-0.25$ | 双曲型 |
| $2(u_{xy} + u_{yz} + u_{zx}) = 0$ | $2$，$-1$，$-1$ | 双曲型 |
| $(1 - M^2) u_{xx} + u_{yy} = 0$，在$M = 0.8$处 | $1$，$0.36$ | 椭圆型 |

程序包的测试检查@prop:pcl-sylvester：对$100$组随机配对的$M$和$J$，比较$M$与$J M J^{\mathsf T}$的类型。

## 误差的增长

::: algorithm alg:pcl-hadamard (哈达玛问题中的增长因子)
输入频率$n \ge 1$和高度$y > 0$。输出增长因子$G = \sinh(ny)/n$的常用对数。

1. 计算 $\log G = ny + \log \frac{1 - e^{-2ny}}{2n}$，在 $ny$ 较大时不会溢出。
2. 返回 $\log G / \log 10$。
:::

```go file=examples/N9/classify/classify.go region=growth
// Growth returns the decimal logarithm of sinh(ny)/n for n >= 1, y > 0.
func Growth(n, y float64) float64 {
    return (n*y + math.Log(-math.Expm1(-2*n*y)/(2*n))) / math.Ln10
}
```

数据$u_y(x, 0)$中的误差$\varepsilon \sin nx$会在高度$y$处造成解中的误差$\varepsilon G \sin nx$。当$y = 1$时，程序给出$G = 1.1 \cdot 10^3$，此时$n = 10$；以及$G = 1.3 \cdot 10^{41}$，此时$n = 100$。用哈达玛数据的因子$e^{-10}$，第二个数变为$6.1 \cdot 10^{36}$。

在$x$上步长为$h$的网格能承载最高频率为$\pi/h$的正弦波。当$h = 0.1$时，最大的$n$为$31$，对应$G = 4.7 \cdot 10^{11}$在$y = 1$处。当$h = 0.01$时，其值为$314$，对应$G = 3.7 \cdot 10^{133}$。双精度的相对误差为$10^{-16}$。所以网格越细，结果反而越差。

::: pitfall pit:pcl-grid (一幅看起来光滑的图像证明不了什么。)
在粗网格上，哈达玛问题的计算解可能看起来平滑且正确，因为网格不包含高频成分。先确定方程的类型，并验证数据是否符合该类型。将步长减半，进行比较。
:::

::: check chk:pcl-computing
1. 为什么@alg:pcl-type将$|\lambda_i|$与$\varepsilon m$进行比较，而不是与$\varepsilon$进行比较？
2. 对于$y = 0.1$和$n = 100$，在不使用程序的情况下估算$G$。
3. $M$与$J M J^{\mathsf T}$的特征值必须相等吗？
:::
