---
title: 用粗糙系数进行计算
---

## 四个颗粒的汇合处

@thm:edg-holder的证明给出了一个指数，但不是一个有用的数值。@fig:edg-opening中板上的指数是多少？那里矩阵是$A = k(x) I$，其中$k$是标量，这比@prop:edg-sharp-exponent所用的自由度小。最坏的点是四个颗粒汇合、两种材料交替的地方。

::: example ex:edg-quadrants (四个象限)
用两条过$0$的互相垂直的直线将平面分开。设两个相对的象限中$k = a$，另两个象限中$k = b$，且$a > b > 0$。从其中一个象限的中间测量$\theta$，取$k = a$。我们要找一个解$u = r^\alpha s(\theta)$，满足$0 < \alpha < 1$，关于$\theta$是偶的，关于直线$\theta = \frac\pi2$的反射是奇的。如果它在每个象限中都是调和的，则
$$ s = \cos \alpha\theta \ \text{ for } |\theta| \le \tfrac\pi4 , \qquad s = \cot \tfrac{\alpha\pi}{4} \, \sin \alpha \big( \tfrac\pi2 - \theta \big) \ \text{ for } \tfrac\pi4 \le \theta \le \tfrac{3\pi}{4} . $$
这个因子使$s$在$\theta = \frac\pi4$处连续。若$a \sin \frac{\alpha\pi}{4} = b \cot \frac{\alpha\pi}{4} \cos \frac{\alpha\pi}{4}$，则穿过该直线的通量连续，这意味着
$$ \tan^2 \frac{\alpha\pi}{4} = \frac ba , \qquad \alpha = \frac4\pi \arctan \sqrt{\frac ba} . $$ {#eq:edg-quadrant-exponent}
如同@prop:edg-sharp-exponent，$u$在$0$附近也是弱解。对比度$a / b = 4$给出$\alpha = 0.5903$，$a / b = 9$给出$0.4097$。对$a = b$得到$\alpha = 1$，而$u$是线性的。
:::

这些数值大于$\sqrt{b/a}$，即$\frac12$和$\frac13$。皮奇尼和斯帕格诺洛证明了@eq:edg-quadrant-exponent与$b = a_0$及$a = a_1$是平面内所有*标量*电导率中最差的指数@piccininispagnolo1972。因此，某一点上的四个颗粒的状况等同于任何模式所能达到的最坏情况。

## 颗粒问题的求解器

在这里，用有限差分格式对$k$求导是行不通的。我们改用热量守恒。将单位正方形分成$N \times N$个小方格，每个的边长为$h = \frac1N$，设每个小方格$i$有一个热导率$k_i$，中心有一个未知温度$u_i$。通过四个面进入小方格的热量相加等于$0$。这就是*有限体积*方法。

两个小方格$i$和$j$之间的界面上的通量是多少？在两个中心之间，热量要穿过两种材料各一半厚度$\frac h2$的层。根据@ex:ewk-wall，这两层合起来等效为一层，用调和平均来表示。因此，通过长度为$h$的界面的通量为
$$ h \, k_{ij} \, \frac{u_j - u_i}{h} = k_{ij} (u_j - u_i) , \qquad k_{ij} = \frac{2 k_i k_j}{k_i + k_j} . $$ {#eq:edg-face}
在温度已知的边界上，只有半个小方格在二者之间，所以因子为$2 k_i$。该方程组的矩阵是对称的，并且具有@prop:emx-discrete的符号。因此，无论哪种情形，离散温度都在边界上取到最大值。

::: algorithm alg:edg-oscillation (具有粗糙系数的解的指数)
输入：$N^2$个小方格的热导率、边界上一部分的温度、一点$x_0$以及半径$r, \frac r2, \dots, \frac{r}{2^m}$。输出：在$x_0$处测得的指数。
1. 用共轭梯度法求解通量为@eq:edg-face的平衡方程。
2. 对每个半径，计算球内各小方格（中心在球内）中最大值与最小值之差$\omega$。
3. 将点$(\log r, \log \omega)$拟合为一条直线。其斜率就是指数。
:::

```go file=examples/N11/rough/rough.go region=solve
// Edge gives the temperature at a boundary point, or false if no heat flows
// there.
type Edge func(x, y float64) (float64, bool)

// Solve computes the temperature in the cells. The flux through the face
// between two cells is the difference of their temperatures times the harmonic
// mean of their conductivities.
func (p Plate) Solve(g Edge) []float64 {
    n, s := p.N, newSystem(p.N)
    h := 1 / float64(n)
    wall := func(k int, x, y float64) { // half a cell lies before the wall
        if t, ok := g(x, y); ok {
            s.d[k] += 2 * p.A[k]
            s.b[k] += 2 * p.A[k] * t
        }
    }
    for k := range p.A {
        i, j := k%n, k/n
        x, y := (float64(i)+0.5)*h, (float64(j)+0.5)*h
        r, t := s.near(k)
        if i < n-1 {
            s.join(k, r, &s.e[k], harmonic(p.A[k], p.A[r]))
        } else {
            wall(k, 1, y)
        }
        if j < n-1 {
            s.join(k, t, &s.u[k], harmonic(p.A[k], p.A[t]))
        } else {
            wall(k, x, 1)
        }
        if i == 0 {
            wall(k, 0, y)
        }
        if j == 0 {
            wall(k, x, 0)
        }
    }
    return s.solve()
}
```

直线拟合只多几行代码（`Exponent`在同一个文件里）。球的尺寸必须比$h$大得多。在只有几个小方格的球里，测得的振荡更多反映的是网格，而不是$u$。

::: example ex:edg-measured (指数的测量)
取$N = 256$，取@ex:edg-quadrants的四个象限（中心在正方形中央），取边界上$u$的精确值，并取具有$m = 3$的$r = \frac14$。最后一个球的半径为$8$个小方格。

| 对比度 | 精确指数 | 测量值 | $\sqrt{a_0 / a_1}$ |
| --- | --- | --- | --- |
| $1$ | $1$ | $1.013$ | $1$ |
| $4$ | $0.5903$ | $0.591$ | $0.500$ |
| $9$ | $0.4097$ | $0.396$ | $0.333$ |

@fig:edg-measured显示了振荡。在由$8 \times 8$个随机颗粒组成、且$N = 128$的方块中，程序在所有$49$个内部角点处测量了指数。对比度为$4$时，最小值为$0.70$；对比度为$9$时，最小值为$0.44$。它们来自不够细的网格，所用的球至多半个颗粒大小。但它们与理论一致：理论不允许低于$0.59$和$0.41$的值。
:::

::: figure fig:edg-measured {fig=n11-edg-measured width=0.75}
在四个象限中心周围的球内，三种对比度下计算解的振荡。两个坐标轴都是对数坐标。点是实测的，直线的斜率是精确的斜率@eq:edg-quadrant-exponent。
:::

## 单胞问题

同样的平衡得到均匀化系数。对$e = e_1$，写$u = x_1 + \chi$，其中$\chi$是周期的。现在第一列小方格和最后一列相邻，第一行和最后一行也相邻。

::: algorithm alg:edg-cell (均质化系数)
输入：一个周期内$N^2$个小方格的热导率。输出：矩阵@eq:edg-homogenized中的元素$\bar A_{11}$。
1. $x_1$在竖直面上的跳跃为$h$。它的通量已知，被放到$\chi$的平衡方程右端。
2. 用共轭梯度法求解$\chi$。该矩阵的核是常数，右端各项之和为$0$，所以该方法收敛。
3. 把所有竖直面上的通量$k_{ij} ( h + \chi_j - \chi_i )$相加，再乘以$h$。
:::

```go file=examples/N11/rough/rough.go region=cell
// Cell solves the periodic cell problem for the direction (1, 0). The result is
// the mean flux in this direction, which is the first entry of the homogenized
// matrix.
func (p Plate) Cell() float64 {
    s := newSystem(p.N)
    for k := range p.A {
        r, t := s.near(k)
        c := harmonic(p.A[k], p.A[r])
        s.join(k, r, &s.e[k], c)
        s.join(k, t, &s.u[k], harmonic(p.A[k], p.A[t]))
        s.b[k] += c // the flux of the function x through the face
        s.b[r] -= c
    }
    v, flux := s.solve(), 0.0
    for k := range p.A {
        r, _ := s.near(k)
        flux += s.e[k] * (1 + v[r] - v[k])
    }
    return flux / float64(len(p.A))
}
```

程序以$x_1$作为小方格的单位，所以它的跳跃为$1$。

::: example ex:edg-cell (棋盘的计算结果)
对于热量水平穿过$1$和$4$交替的竖直层，程序返回$1.6$，只差舍入误差。对于棋盘形，它给出

| $N$ | $16$ | $32$ | $64$ | $128$ | 精确值 |
| --- | --- | --- | --- | --- | --- |
| $1$ 和 $4$ | $1.9450$ | $1.9754$ | $1.9891$ | $1.9952$ | $2$ |
| $1$ 和 $9$ | $2.6796$ | $2.8138$ | $2.8930$ | $2.9389$ | $3$ |

如果把$h$减半，第一行误差降低的倍数分别是$2.2$、$2.3$和$2.3$，第二行约为$1.7$。光滑问题的倍数是$4$。原因在角点。在角点附近，$\nabla \chi$的量级为$r^{\alpha - 1}$，能量误差约为$h^{2\alpha}$，而$2^{2\alpha}$在$\alpha = 0.5903$时为$2.27$，在$\alpha = 0.4097$时为$1.76$。因此，本章的指数在误差表中就能看出来。
:::

::: check chk:edg-computing
1. @eq:edg-quadrant-exponent对$\frac ab \to \infty$给出什么结果？与$\sqrt{b/a}$比较一下。
2. 为何求解器在面上使用调和平均，而非算术平均？测试两种方法对层的计算结果。
3. 在@ex:edg-measured中，对比度为$1$时得到$1.013$，而不是$1$。差异来自哪里？
4. 怎样用@alg:edg-cell的小改动求出$\bar A_{12}$？
:::
