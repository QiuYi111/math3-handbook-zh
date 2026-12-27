---
title: 用符号计算
---

## 网格上的立方体

@sec:ecz-cubes的构造本身就是一个算法。在计算机上，该函数在具有$2^k \times 2^k$个单元格的网格的每个单元格上都有一个值，切割过程最终终止于单个单元格。

::: algorithm alg:ecz-cubes (停止立方体)
输入：网格每边有$2^k$个格点，给出函数$f$，以及高度$t \ge |f|_{Q_0}$。输出：停止方块。把正方形切成四块。对每一块计算$|f|$的平均值。若高于$t$，就把该块放入列表。若不超过，且该块含不止一个格点，就按同样方式切分。
:::

```go file=examples/N11/lp/lp.go region=cubes
// Cubes returns the stopping squares of f at the height t. The grid f has
// 2^k rows and columns with one value for each cell. The caller must take t
// at least as large as the mean of |f|.
func Cubes(f [][]float64, t float64) []Square {
    var out []Square
    var cut func(i, j, side int)
    cut = func(i, j, side int) {
        h := side / 2
        for _, c := range [][2]int{{i, j}, {i + h, j}, {i, j + h}, {i + h, j + h}} {
            m := mean(f, c[0], c[1], h)
            if m > t {
                out = append(out, Square{c[0], c[1], h, m}) // stop
            } else if h > 1 {
                cut(c[0], c[1], h)
            }
        }
    }
    cut(0, 0, len(f))
    return out
}

// mean returns the mean of |f| over a square of cells.
func mean(f [][]float64, i, j, side int) float64 {
    sum := 0.0
    for _, row := range f[i : i+side] {
        for _, v := range row[j : j+side] {
            sum += math.Abs(v)
        }
    }
    return sum / float64(side*side)
}
```

每个格点属于每个尺寸至多一个正方形。所以工作量对$k$个尺寸各至多为$4^k$次加法。良好部分可由该列表推出。程序检验均值介于$t$和$4t$之间，良好部分至多为$4t$，并且没有超过$t$的值落在外面。

## 乘数

在环面上，算子$T$是傅里叶系数上的乘法。设$f$关于$x$和$y$的周期均为$1$，均值为$0$，并设$-\Delta u = f$。对$k \in \mathbb{Z}^2$且$k \ne 0$，系数满足
$$ \widehat{\partial_{ij} u}(k) = -\frac{k_i k_j}{|k|^2} \, \hat f(k) . $$ {#eq:ecz-torus}
该因子仅取决于$k$（@fig:ecz-symbol）的方向。高低频均被同等对待。因此，缩放不会排除任何指数$p$。这也是计算稳定的缘由：最大因子是$1$。

::: algorithm alg:ecz-symbol (由右端项求二阶导数)
输入：含$N \times N$个格点的网格上$f$的值，以及$i$、$j$。输出：$\partial_{ij} u$的值。变换$f$，乘以@eq:ecz-torus中的因子，在$k = 0$处令$0$，再变换回来。
:::

```go file=examples/N11/lp/lp.go region=symbol
// Second returns the second derivative number (a, b), with a and b in {0, 1},
// of the periodic solution of -Laplace u = f on the unit square. The values
// f[i][j] belong to the points (i/n, j/n), n is a power of 2, and the mean of
// f is taken to be 0.
func Second(f [][]float64, a, b int) [][]float64 {
    n := len(f)
    z := Transform2(toComplex(f), -1)
    for i := range z {
        for j := range z[i] {
            xi := [2]float64{freq(i, n), freq(j, n)}
            if i == 0 && j == 0 || a != b && (2*i == n || 2*j == n) {
                z[i][j] = 0
                continue
            }
            m := -xi[a] * xi[b] / (xi[0]*xi[0] + xi[1]*xi[1])
            z[i][j] *= complex(m/float64(n*n), 0)
        }
    }
    return toReal(Transform2(z, 1))
}

// freq returns the frequency of the index i: 0, 1, ..., n/2, ..., -2, -1.
func freq(i, n int) float64 {
    if 2*i > n {
        i -= n
    }
    return float64(i)
}
```

频率$\frac N2$和$-\frac N2$在网格上相同。对$i \ne j$，两者的因子符号相反，所以程序在那里取$0$。对光滑的$f$这无关紧要，因为该系数很小。

::: figure fig:ecz-symbol {fig=n11-ecz-symbol width=0.95}
(a) 单位圆上@eq:ecz-torus中的因子随角度的变化：$\partial_{11} u$对应$-\cos^2\theta$，$\partial_{12} u$对应$-\cos\theta \sin\theta$。(b) 对$u = \exp(\sin 2\pi x + \cos 2\pi(x + y))$，计算的$\partial_{12} u$的最大相对误差随$N$的变化，分别用@alg:ecz-symbol（实线）和差商（虚线）。
:::

对于光滑函数，误差下降比$N$的任何幂都快。每个方向取$32$个点时，误差已低于最大值的$10^{-11}$。当$N$加倍时，差商只获得$4$倍的精度提升。

## 观察不等式失效

现在取一个有界但不连续的右端项。函数
$$ f(x, y) = -\frac{\sin 2\pi x \, \sin 2\pi y}{\sin^2 \pi x + \sin^2 \pi y} $$ {#eq:ecz-bounded-f}
的周期为$1$，均值为$0$。在$0$附近，它接近$-\frac{4xy}{r^2}$，即$-\Delta(xy \log r)$。所以$\partial_{12} u$应表现如$\log r$。

::: example ex:ecz-grid-log (网格上的对数)
表格显示了@alg:ecz-symbol的输出。最后三列是单位正方形上的商$\lVert \partial_{12} u \rVert_p / \lVert f \rVert_p$。

| $N$ | $\max \lvert f \rvert$ | $\max \lvert \partial_{12} u \rvert$ | $p = 2$ | $p = 4$ | $p = 16$ |
| --- | --- | --- | --- | --- | --- |
| $64$ | $1.9952$ | $3.3448$ | $0.4746$ | $0.6448$ | $1.3470$ |
| $128$ | $1.9988$ | $4.0383$ | $0.4745$ | $0.6530$ | $1.4999$ |
| $256$ | $1.9997$ | $4.7315$ | $0.4745$ | $0.6561$ | $1.6223$ |
| $512$ | $1.9999$ | $5.4247$ | $0.4745$ | $0.6572$ | $1.7198$ |
| $1024$ | $2.0000$ | $6.1179$ | $0.4745$ | $0.6576$ | $1.7964$ |

最大值每行增加$0.693 = \log 2$。这就是对数，在距奇点$\frac1N$处显现。对$p = 2$和$p = 4$，商立即稳定；对$p = 16$则很慢。对$p = 2$，商低于$\frac12$，这是必然的（@exr:ecz-symbol）。
:::

一个函数给出了@thm:ecz-inequality中常数的下界。更好的函数给出更好的下界。函数$u = xy \, r^{-\beta}$的二阶导数在次数$-\beta$下齐次。从下方令$\beta \to \frac2p$趋近且加截断时，$|\partial_{12} u|^p$和$|\Delta u|^p$在$0$附近的积分趋于无穷大。所以在极限中只有角度起作用，且
$$ \lVert T_{12} \rVert_p \ge \frac{ \big\lVert 1 - \beta + \frac14 \beta (\beta + 2) \sin^2 2\theta \big\rVert_p }{ \frac12 \beta (4 - \beta) \, \lVert \sin 2\theta \rVert_p } , \qquad \beta = \frac2p , $$ {#eq:ecz-power-bound}
其中范数取圆上的$L^p$范数（@exr:ecz-power-bound）。精确范数是已知的：对$p \ge 2$为$\frac12 (p - 1)$，对$p \le 2$为$\frac12 (p' - 1)$[@geiss2010]。我们不加证明地陈述。

| $p$ | $2$ | $3$ | $4$ | $8$ | $16$ | $64$ |
| --- | --- | --- | --- | --- | --- | --- |
| 界限 @eq:ecz-power-bound | $0.433$ | $0.715$ | $0.997$ | $2.084$ | $4.172$ | $16.345$ |
| $T_{12}$的范数 | $0.5$ | $1$ | $1.5$ | $3.5$ | $7.5$ | $31.5$ |

当$p$较大时，简单函数达到范数的大约一半。它们表明随$p$线性增长。当$p$小于约$1.9$时，$r$的幂表现更好（@exr:ecz-power-bound）。

## 链接到 N13 {#sec:ecz-n13-link link=N13}

N13 把列在@thm:ecz-weak-bound后面的三条性质作为定义，并同时研究所有这类算子，其核不必依赖$x - y$。在那里，@lem:ecz-stopping-cubes中的分解有了它的一般形式，而@lem:ecz-exponential的函数构成一个空间，它是有抵消性质的可积函数空间的对偶空间。这样，@thm:ecz-inequality缺失的端点也成为定理。

::: check chk:ecz-computing
1. 在含$4$个格点的网格上，计算函数在高度$t = 4$处的良好部分，函数值依次为$0, 1, 2, 9$。
2. 为何$f$在环面上的平均值为$0$？
3. $\partial_{11} u$的因子介于$-1$和$0$之间。这说明了$\int f \, \partial_{11} u \, dx$的什么？
4. 在@ex:ecz-grid-log的表格中，预测$N = 4096$的$\max |\partial_{12} u|$。
:::
