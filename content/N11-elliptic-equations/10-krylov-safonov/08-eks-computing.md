---
title: 一种保持最大原理的方案
---

## 权重不能为负数

设 $n = 2$，并令 $h = \frac1N$。我们要在步长为 $h$ 的网格上求解 $-A : D^2 u = f$。沿分量为整数的向量 $e$ 方向的二阶差分是
$$ \delta_e^2 u(x) = u(x + he) - 2u(x) + u(x - he) . $$
对于光滑的 $u$，它接近 $h^2 \, D^2 u(x) e \cdot e$。因此如果 $A = \sum_e w_e \, e \otimes e$，那么
$$ L_h u(x) = - \frac{1}{h^2} \sum_e w_e(x) \, \delta_e^2 u(x) $$ {#eq:eks-scheme}
接近 $-A : D^2 u$。在 $L_h$ 的矩阵中，非对角元素是 $-\frac{w_e}{h^2}$。由 @prop:emx-discrete，若所有 $w_e \ge 0$，则离散最大值原理成立。满足 @eq:eks-scheme 且 $w_e \ge 0$ 的格式是一个**单调格式**：在 $x$ 处的值是其邻点值的增函数。

对于非对角矩阵，只有方向 $e_1$ 和 $e_2$ 还不够。下一个选择使用最近的八个点，方向为以下四个：
$$ (1, 0) , \quad (0, 1) , \quad (1, 1) , \quad (1, -1) . $$

::: proposition prop:eks-nine-points (哪些矩阵有九个点)
1. 对称的 $2 \times 2$ 矩阵 $A$ 能表示成 $A = \sum_e w_e \, e \otimes e$，其中只用这四个方向且所有 $w_e \ge 0$，当且仅当
$$ a_{11} \ge |a_{12}| \quad \text{and} \quad a_{22} \ge |a_{12}| . $$ {#eq:eks-dominant}
然后$a_{11} - |a_{12}|$、$a_{22} - |a_{12}|$、$\max(a_{12}, 0)$和$\max(-a_{12}, 0)$都是这样的权重。
2. 设$\kappa \ge 1$。所有特征值为$1$和$\kappa$的矩阵满足@eq:eks-dominant当且仅当$\kappa \le 3 + 2 \sqrt2 = 5.828$。
:::

::: proof
*第1部分。* 按方向的顺序把权重记为 $w_1, \dots, w_4$。方程 $A = \sum_e w_e \, e \otimes e$ 说的是
$$ a_{11} = w_1 + w_3 + w_4 , \qquad a_{22} = w_2 + w_3 + w_4 , \qquad a_{12} = w_3 - w_4 . $$
如果所有$w_e \ge 0$，则$|a_{12}| \le w_3 + w_4$，且这至多为$a_{11}$，至多为$a_{22}$。反之，该命题中的权重满足三个方程。

*第二部分.* 如果$\kappa$的轴具有角度$\theta$，那么$a_{11} = \frac{\kappa + 1}{2} + \frac{\kappa - 1}{2} \cos 2 \theta$和$a_{12} = \frac{\kappa - 1}{2} \sin 2 \theta$。对于$a_{22}$，余弦的符号会改变。$|\sin 2\theta| - \cos 2\theta$在所有$\theta$中的最大值是$\sqrt2$。因此，@eq:eks-dominant对所有$\theta$成立当且仅当$\kappa + 1 \ge \sqrt2 \, (\kappa - 1)$。这说明了$\kappa \le \frac{\sqrt2 + 1}{\sqrt2 - 1} = (1 + \sqrt2)^2$。
:::

::: example ex:eks-hundred (特征值 1 和 100)
设 $A$ 沿方向 $(2, 1)$ 的特征值为 $100$，垂直于它的特征值为 $1$。则
$$ A = I + \tfrac{99}{5} \, (2, 1) \otimes (2, 1) = \begin{pmatrix} 80.2 & 39.6 \\ 39.6 & 20.8 \end{pmatrix} . $$
这里 $a_{22} < a_{12}$。命题的公式给出权重 $40.6$、$-18.8$、$39.6$ 和 $0$。用它们会怎样？取一个内部点，令 $f = 0$；它上方和下方的边界值为 $1$，其余邻点的值为 $0$。格式给出 $u = \frac{-18.8}{61.4} = -0.306$。概率或温度不可能为负。由第1部分，在九个点上改选其他权重也无济于事。但 $A$ 的第一个公式本身也是一种表示：方向 $(1, 0)$、$(0, 1)$ 和 $(2, 1)$ 上的权重依次为 $1$、$1$ 和 $19.8$。方向 $(2, 1)$ 上的邻点更远。至于轴方向 $(1, 1)$，没有问题：特征值为 $1$ 和 $100$ 的矩阵有 $a_{11} = a_{22} = 50.5$ 和 $a_{12} = 49.5$。
:::

@fig:eks-stencil展示了这个模板以及另外两个模板。

::: figure fig:eks-stencil {fig=n11-eks-stencil width=0.95}
三个矩阵的方向与权重。(a) 单位矩阵。(b) 行为 $(3, 2)$ 和 $(2, 3)$ 的矩阵，特征值为 $1$ 和 $5$。(c) @ex:eks-hundred 的矩阵需要向右两步、向上一步的邻点。
:::

莫茨金和瓦索证明，对所有满足给定界 $a_0$ 和 $a_1$ 的矩阵，都存在足够宽的格式[@motzkinwasow1952]。宽度随 $\frac{a_1}{a_0}$ 增大，且在边界附近，远处的邻点需要当心。

## 程序

::: algorithm alg:eks-scheme (九个点与符号检验)
输入：一个数 $N$，单位正方形网格每个内点处的矩阵 $A(x)$，函数 $f$ 和 $g$，以及一个容差。输出：满足 $L_h u = f$ 且边界上 $u = g$ 的解，或失败。在每个内点计算 @prop:eks-nine-points 的四个权重。若有一个为负，就停止并报失败。内部初值取 $u = 0$。按行遍历各内点，把 $u(x)$ 替换为
$$ \frac{h^2 f(x) + \sum_e w_e \, \big( u(x + he) + u(x - he) \big)}{2 \sum_e w_e} . $$
重复，直到没有值的变化超过容差。
:::

```go file=examples/N11/nondivergence/nondivergence.go region=scheme
// Weights returns the weights of the nine-point scheme for m in the directions
// (1,0), (0,1), (1,1), (1,-1), and false if one of them is negative.
func Weights(m Matrix) (w [4]float64, ok bool) {
    d := math.Abs(m.A12)
    w = [4]float64{m.A11 - d, m.A22 - d, math.Max(m.A12, 0), math.Max(-m.A12, 0)}
    return w, w[0] >= 0 && w[1] >= 0
}

// Solve finds the solution of -a:D^2 u = f at the points (i/n, j/n) of the unit
// square, with u = g on the boundary, by sweeps until no value changes by more
// than tol. It returns false if a weight is negative.
func Solve(n int, a func(i, j int) Matrix, f, g func(i, j int) float64, tol float64) ([][]float64, bool) {
    u, w := make([][]float64, n+1), make([][][4]float64, n+1)
    for i := range u {
        u[i], w[i] = make([]float64, n+1), make([][4]float64, n+1)
        for j := range u[i] {
            if i == 0 || j == 0 || i == n || j == n {
                u[i][j] = g(i, j)
                continue
            }
            var ok bool
            if w[i][j], ok = Weights(a(i, j)); !ok {
                return nil, false
            }
        }
    }
    h2 := 1 / float64(n*n)
    for change := math.Inf(1); change > tol; {
        change = 0
        for i := 1; i < n; i++ {
            for j := 1; j < n; j++ {
                c := w[i][j]
                s := h2*f(i, j) + c[0]*(u[i+1][j]+u[i-1][j]) + c[1]*(u[i][j+1]+u[i][j-1]) +
                    c[2]*(u[i+1][j+1]+u[i-1][j-1]) + c[3]*(u[i+1][j-1]+u[i-1][j+1])
                v := s / (2 * (c[0] + c[1] + c[2] + c[3]))
                change = math.Max(change, math.Abs(v-u[i][j]))
                u[i][j] = v
            }
        }
    }
    return u, true
}
```

每一步都用一个值替换为邻点值的平均，这说明了它的速度。靠近边界处扫描很快稳定；在中间，边界传来的信息大约需要 $N^2$ 次扫描。当 $N$ 较大时，用直接解法更好。

解的质量如何？如果$u$是光滑的，单调性会将方程中的小误差转化为$u$中的小误差，且该常数仅依赖于$a_0$和$a_1$。

::: proposition prop:eks-convergence (格式的误差)
设$U = (0, 1)^2$，设$A(x)$在每个$x \in U$处满足@eq:eks-dominant，且具有界$a_0$和$a_1$。设$u$在$\bar U$上属于类$C^4$，且满足$-A : D^2 u = f$，令$D$为$u$在长度为$1$的方向上的四阶导数的最大绝对值。方程@alg:eks-scheme在精确算术下解$u_h$及容差$0$满足
$$ |u_h - u| \le \frac{a_1 D}{24 \, a_0} \, h^2 \qquad \text{at all grid points.} $$ {#eq:eks-convergence}
:::

::: proof
*方程中的误差。* 在$x - he$到$x + he$的区间上，泰勒公式给出$|\delta_e^2 u - h^2 D^2 u \, e \cdot e| \le \frac{h^4}{12} |e|^4 D$。我们有$|e|^2 \le 2$和$\sum_e w_e |e|^2 = \operatorname{tr} A \le 2 a_1$。因此$|L_h u - f| \le \frac{h^2}{12} \cdot 2 \cdot 2 a_1 D = \frac{a_1 D}{3} h^2 = T$。

一个比较函数。权重并非全为$0$，因为$A \ne 0$。若$w_e > 0$在$x$处成立，则可从$x$移动到$x + he$。在四个方向中，每次要么第一个坐标增大，要么第一个坐标不变而第二个坐标增大。因此经过有限次移动后会到达边界，且@prop:emx-discrete成立。令$\psi(x) = |x - (\frac12, \frac12)|^2$。对于次数为$2$的多项式，差商是精确的，所以$L_h \psi = -2 \operatorname{tr} A \le -4 a_0$。函数$W = \pm (u_h - u) + \frac{T}{4 a_0} \psi$满足$L_h W \le T - T = 0$，且在边界上$0 \le W \le \frac{T}{4 a_0} \cdot \frac12$。因此$W \le \frac{T}{8 a_0}$处处成立，这即是@eq:eks-convergence。
:::

对于$u = \sin(2x_1 + x_2) \, e^{x_2}$以及一个特征值为$1$和$5$、其轴线随$x$旋转的矩阵，测试得到在$N = 8$、$16$和$32$处的最大误差分别为$0.00375$、$0.00091$和$0.000226$。这些比值接近$4$。若$A$较为粗糙，则$u$不属于$C^4$类，命题无言。最大原理仍然成立，且@exr:eks-compute考察了霍尔德连续性。

## 电脑绘制接触集

第二个程序根据@def:eks-contact的意义，求平面中函数的接触集。在$1$维情况下，图上各点之上的最小凹函数是凸包的上边界，从左到右一次遍历即可得到。在$2$维情况下，我们使用斜率：对列表中的每个$p$，计算$\beta(p) = \max_x (u(x) - p \cdot x)$。平面$\beta(p) + p \cdot x$从上方接触图形。列表中所有$p$的最小值构成一个在$u$之上的凹函数，当该函数等于$u$（直到列表的步长）时，即为接触点。

::: algorithm alg:eks-contact (上接触集与斜率)
在网格上给出$u$的值以及边界上的点的值，同时给出两个数值列表$p_1$和$p_2$。输出函数$E(x) = \min_p (\beta(p) + p \cdot x)$，以及斜率$p$的数量，其中最大值$\beta(p)$在内部大于边界上的值。对于每一个$p_1$，首先对每一个$x_2$计算$\max_{x_1} (u(x) - p_1 x_1)$。然后对于每一个$p_2$，其在$x_2$上的最大值只需遍历一列即可。
:::

```go file=examples/N11/nondivergence/nondivergence.go region=contact
// Point is a point of the plane with the value of a function there.
type Point struct{ X, Y, U float64 }

// Contact takes the values u[i][j] at the points (xs[i], ys[j]), with NaN
// outside the domain, values on the boundary, and lists of slopes. It returns
// the smallest function env[i][j] >= u[i][j] that is a minimum of planes with
// these slopes, and the number of slopes for which the maximum of u(x) - p x is
// larger inside than on the boundary.
func Contact(xs, ys []float64, u [][]float64, edge []Point, ps, qs []float64) (env [][]float64, inner int) {
    env = make([][]float64, len(xs))
    for i := range env {
        env[i] = make([]float64, len(ys))
        for j := range env[i] {
            env[i][j] = math.Inf(1)
        }
    }
    row, low := make([]float64, len(ys)), make([]float64, len(ys))
    for _, p := range ps {
        for j := range ys { // the maximum over x for each y
            row[j], low[j] = math.Inf(-1), math.Inf(1)
            for i, x := range xs {
                if v := u[i][j] - p*x; v > row[j] {
                    row[j] = v
                }
            }
        }
        for _, q := range qs {
            in, out := math.Inf(-1), math.Inf(-1)
            for j, y := range ys {
                if v := row[j] - q*y; v > in {
                    in = v
                }
            }
            for _, e := range edge {
                if v := e.U - p*e.X - q*e.Y; v > out {
                    out = v
                }
            }
            if in > out {
                inner++
            }
            top := math.Max(in, out) // the plane top + p x + q y lies above u
            for j, y := range ys {
                if v := top + q*y; v < low[j] {
                    low[j] = v
                }
            }
        }
        for i, x := range xs {
            for j := range ys {
                env[i][j] = math.Min(env[i][j], low[j]+p*x)
            }
        }
    }
    return env, inner
}
```

第一个循环使程序变快：在一个有$m^2$个点的网格上，需要约$m^3$步而非$m^4$步，即可完成$m$个$p_1$值和$m$个$p_2$值的计算。

这给出了对@sec:eks-abp的数值检验。对于单位圆盘上的$u = 1 - |x|^2$，计入的斜率面积为$12.485$，精确值为$4 \pi = 12.566$。对于@fig:eks-slopes中的函数，斜率面积为$61.9$，而$|\det D^2 u|$在接触集上的积分为$63.2$，这是在$200 \times 200$个格点上得到的。程序把圆盘的$63$%算作接触集。精确部分为$1 - \frac{1.2}{2.2 \sqrt2}$，约$61$%。

## 一个随机游走 {#sec:eks-p4-link link=P4}

本节为选讲内容，与P4 概率过程章节相联系。其余部分书籍不依赖于此节。

权重代表概率。让一个点在网格上移动。从$x$它会走到$x + he$或走到$x - he$，每种情况的概率为
$$ P(x, x \pm he) = \frac{w_e(x)}{2 S(x)} , \qquad S(x) = \sum_e w_e(x) . $$ {#eq:eks-walk}
它在第一次到达边界的时间$\tau$处停止。当$A = I$时，这就是简单随机游走。方程$L_h u = f$等价于
$$ u(x) = \sum_y P(x, y) \, u(y) + \frac{h^2 f(x)}{2 S(x)} . $$
对于$f = 0$，这说明$u$是行走（@def:drift-harmonic）的调和函数。对于$f \ge 0$和$g \ge 0$，@thm:drift-minimal-solution给出了解的公式，作为从$x$出发的路径的期望值：
$$ u(x) = \mathbb{E}_x \Big[ g(X_\tau) + \sum_{k < \tau} \frac{h^2 f(X_k)}{2 S(X_k)} \Big] . $$ {#eq:eks-expectation}
@ex:drift-two-ends是维度为$1$且具有$f = 0$的公式。负权重不是概率。因此，条件@eq:eks-dominant也决定了随机游走是否存在。@fig:eks-walk展示了两个矩阵对应的路径。

::: figure fig:eks-walk {fig=n11-eks-walk width=0.9}
三条从圆心到圆周的行走路径 @eq:eks-walk。（a）$A = I$。（b）$A$有行 $(3, 2)$ 和 $(2, 3)$，路径偏好方向 $(1, 1)$，该方向属于特征值 $5$。
:::

一步具有均值 $0$ 和二阶矩矩阵 $\frac{h^2}{S(x)} A(x)$。对于 $A = I$，路径在 $h \to 0$ 时趋近于布朗运动（@def:bmc-brownian-rd）。对于一般的 $A$，极限是一个扩散过程，P6 从一个随机方程构造出该过程。对于这样的过程 $X_t$ 与 $A = \frac12 \sigma \sigma^T$，本章的定理是关于路径的陈述。

- *亚历山大罗最大原理。* 设 $f = \mathbf{1}_E$ 和 $g = 0$。则 $u(x)$ 是路径在 $E$ 中停留的期望时间，直到它离开 $U$。因此，这个时间最多为 $C d \, |E|^{1/n}$。测度为 $0$ 的集合无论如何都不会获得任何停留时间。克里洛夫证明了此类估计对过程成立。
- *测度估计*。若路径从$Q_3$出发，在离开$Q_{4 \sqrt n}$之前，以至少$\frac1M$的概率击中$Q_1$中几乎全体测度的集合。克洛诺夫与萨丰诺夫1979年的论文标题即包含这一内容[@krylovsafonov1979]。
- *霍尔德估计。* 两条起始位置相近的路径有几乎相同的概率。这回答了本章开头提出的问题，见$\frac{a_1}{a_0} = 5$。

::: check chk:eks-computing
1. 求矩阵各行$(2, -1)$和$(-1, 3)$对应的四个权重。
2. 设$A$的特征值为$1$和$\kappa$，其轴为$(1, 1)$。对于哪些$\kappa$，九个点足够？
3. 在@prop:eks-convergence中，设$u$为一个次数为$3$的多项式。误差是多少？
4. 在@alg:eks-contact中，斜率列表仅有$p = 0$。$E$是多少？数量是多少？
:::
