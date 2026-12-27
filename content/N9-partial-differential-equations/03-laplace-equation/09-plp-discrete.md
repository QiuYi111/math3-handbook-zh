---
title: 离散拉普拉斯方程
---

## 网格上的平均值

设$Q = (0, 1)^2$和$h = \frac1N$满足$N \ge 2$。网格点是$(ih, jh)$，其中$0 \le i, j \le N$。若一个网格点位于$Q$内，则称为内部点；若它位于$\partial Q$上且不是角点，则称为边界点。每个内部点$P$有四个邻点$P_{\mathrm e}, P_{\mathrm w}, P_{\mathrm n}, P_{\mathrm s}$，分别在正东、正西、正北和正南方向，距离为$h$。对于定义在网格上的函数$U$，令
$$ \Delta_h U(P) = \frac{U(P_{\mathrm e}) + U(P_{\mathrm w}) + U(P_{\mathrm n}) + U(P_{\mathrm s}) - 4U(P)}{h^2} . $$ {#eq:plp-discrete-laplacian}
方程$\Delta_h U(P) = 0$说明$U(P)$是四个邻点值的平均值。因此，平均值性质就是这里的定义，最大值原理如前所述成立。

::: lemma lem:plp-discrete-maximum (离散最大原理)
设$\Delta_h W \ge 0$在所有内部点上成立。则$W$在内部点和边界点上的最大值必在边界点处取得。
:::

::: proof
设$M$为最大值，且在内部点$P$处取得。则$M = W(P)$至多等于其四个邻点值的平均值，且这些邻点值均不超过$M$。因此，四个邻点的值都等于$M$。从$P$向西移动，并重复此论证。经过至多$N - 1$步后，到达一个边界点，其值为$M$。
:::

::: lean lem:plp-discrete-maximum
:::

$-\Delta u = f$ 对 $Q$、$u = g$ 对 $\partial Q$ 的五点方程是
$$ -\Delta_h U = f \ \text{ at the interior points} , \qquad U = g \ \text{ at the boundary points} . $$ {#eq:plp-five-point}
它们是$(N - 1)^2$个关于$(N - 1)^2$个未知数的线性方程。如果$f = 0$且$g = 0$，则$U$和$-U$的引理给出$U = 0$。一个方阵线性方程组，其对应的齐次方程组仅有零解$0$，则对所有数据都有唯一解。在网格上，唯一性立刻蕴含存在性。

::: proposition prop:plp-five-point (五点方程的误差) {lean="none: needs the discrete maximum principle with a comparison function and Taylor bounds for the five-point stencil, a long computation not done here"}
设$u$在包含$\bar Q$的开集上属于类$C^4$，设$-\Delta u = f$在$Q$上成立，设$U$是@eq:plp-five-point的解，且在边界上$g = u$。设$|u_{xxxx}| \le M$和$|u_{yyyy}| \le M$在$\bar Q$上成立。则在所有内部点和边界点上
$$ |U - u| \le \frac{M h^2}{48} . $$ {#eq:plp-five-point-error}
:::

::: proof
由@prop:hder-five-point，$|\Delta_h u - \Delta u| \le \tau$在内部点处满足$\tau = \frac{M h^2}{6}$。由于$\Delta_h U = -f = \Delta u$在这些点成立，误差$E = U - u$满足$|\Delta_h E| \le \tau$，且$E = 0$在边界点处成立。

设$q(x) = \frac14 |x - c|^2$，其中$c$是正方形的中心。对于次数为$2$的多项式，算子$\Delta_h$是精确的，因此$\Delta_h q = 1$。则$W = \pm E + \tau q$满足$\Delta_h W \ge 0$。由@lem:plp-discrete-maximum可知，$W$至多等于它在边界点上的最大值，而在边界点上$E = 0$，并且$q \le \frac14 \cdot \frac12 = \frac18$。由于$q \ge 0$，得$\pm E \le W \le \frac{\tau}{8} = \frac{M h^2}{48}$。
:::

这是@prop:plp-bound的离散形式，具有相同的二次函数。对于$u = \sin(\pi x) \sinh(\pi y) / \sinh \pi$，我们有$M = \pi^4$。该程序找出这些误差：

| $N$ | 最大误差 | 误差界 $\pi^4 h^2/48$ | 因子 |
| --- | --- | --- | --- |
| $8$ | $4.32 \cdot 10^{-3}$ | $3.17 \cdot 10^{-2}$ | |
| $16$ | $1.11 \cdot 10^{-3}$ | $7.93 \cdot 10^{-3}$ | $3.90$ |
| $32$ | $2.78 \cdot 10^{-4}$ | $1.98 \cdot 10^{-3}$ | $3.99$ |
| $64$ | $6.96 \cdot 10^{-5}$ | $4.95 \cdot 10^{-4}$ | $3.99$ |

当$h$被减半时，误差大约降低到$4$倍。

::: example ex:plp-grid-center (网格上的四分之一)
取顶边在$1$、其余各边在$0$的正方形，并设$N$为偶数，使中心成为网格点。四个旋转后的网格解之和在边界处取值为$1$，因此在所有内部点处均取$1$。故对每个偶数$N$，都有$U(c) = \frac14$成立。对于$N = 2$，只有一个未知量，即$1, 0, 0, 0$的平均值。

这个$u$在角落处不属于$C^4$类，因此@prop:plp-five-point不适用于它。在两个热角附近，误差更大。
:::

## 松弛法

可以反复取平均来解方程。遍历内部点，将$U(P)$替换为使$P$处的方程成立的值。有意让修改幅度超过该值更好，即使用比$1$大$\omega$倍的因子。

::: algorithm alg:plp-relax (带因子的松弛法)
输入：$N$，函数$f$和$g$，因子$\omega$以及容差。输出：@eq:plp-five-point的近似解$U$。

1. 在边界点处设$U = g$，在内部点处设$U = 0$。
2. 对于每个内部点$P$，按行依次把$d$算作四个邻点的平均值，再加上$\frac{h^2}{4} f(P)$，再减去$U(P)$。随即用$U(P) + \omega d$替换$U(P)$。
3. 重复步骤2，直到每一轮中所有$|d|$的值均不超过容差。
:::

```go file=examples/N9/laplace/laplace.go region=sweep
// Sweep does one step of relaxation with the factor omega for
// -Laplace(u) = f, and returns the largest residual that it met.
func Sweep(u Grid, f func(x, y float64) float64, omega float64) float64 {
    n := len(u) - 1
    h := 1 / float64(n)
    worst := 0.0
    for i := 1; i < n; i++ {
        for j := 1; j < n; j++ {
            mean := (u[i+1][j] + u[i-1][j] + u[i][j+1] + u[i][j-1]) / 4
            d := mean + h*h/4*f(float64(i)*h, float64(j)*h) - u[i][j]
            u[i][j] += omega * d
            worst = math.Max(worst, math.Abs(d))
        }
    }
    return worst
}
```

::: proposition prop:plp-relax (松弛收敛) {lean="none: Mathlib has no convergence of the Jacobi or Gauss-Seidel relaxation for the discrete Laplacian"}
对于每个满足$0 < \omega < 2$的$\omega$以及每个初始值，@alg:plp-relax在不使用停止规则时的值收敛于@eq:plp-five-point的解。
:::

::: proof
固定边界值，且让
$$ J(U) = \frac12 \sum (U(P) - U(P'))^2 - h^2 \sum_P f(P) U(P) . $$ {#eq:plp-energy}
第一个求和遍历所有至少有一个邻点是内部点的邻点对，第二个求和遍历内部点。把其他值固定，将$J$看作$U(P)$的函数：它等于$2U(P)^2$加上低次项，其导数为$4U(P) - \sum U(P') - h^2 f(P) = -4d$。因此，把$U(P)$改变$\omega d$会使$J$改变。
$$ -4d \cdot \omega d + 2 (\omega d)^2 = -2\omega(2 - \omega) d^2 \le 0 . $$ {#eq:plp-energy-step}
$J$的二次部分在$U \ne 0$时为正。事实上，如果对边界值为$0$的网格函数，其二次部分为$0$，那么所有邻点的值相等，且$U = 0$。所以$J$有下界，并且所有步骤中$d^2$的总和有限。因此$d \to 0$。

每次扫过时，每个值的变化最多为$\omega \max |d|$。因此，经过扫过后，所有方程的残差都变得很小，并且它们在扫过之间趋于$0$。系统的矩阵是可逆的，所以这些值会收敛到解。
:::

稳态时能量$J$最小。第8章对拉普拉斯方程本身证明这一点。收敛速度很大程度上取决于$\omega$。对于$N = 32$和有一边很热的正方形，程序需要进行$1820$次扫描，才能达到$|d| \le 10^{-10}$，此时$\omega = 1$；而在$\omega = 1.5$时需要进行$626$次扫描，在$\omega = 1.82$时需要进行$137$次扫描。当$\omega = 1.9$时，只需$226$次扫描。@fig:plp-relax展示了误差如何下降。

::: figure fig:plp-relax {fig=n9-plp-relax width=0.8}
有一边很热的正方形，$N = 32$，三种因子$\omega$下的情形：与五点方程之解的最大差异随扫描次数的变化。纵轴为对数刻度。
:::

::: pitfall pit:plp-small-change (变化小不等于误差小)
当$\omega = 1$时，$d$会远早于误差变得很小。对于$N = 32$，经过多次扫描后，误差约为$|d|$的$100$倍。安全的检验方法是使用一次扫描后$|\Delta_h U + f|$的最大值$\tau$。根据@prop:plp-five-point的证明，误差至多为$\frac{\tau}{8}$。
:::

::: check chk:plp-discrete
1. 手算@eq:plp-five-point，取$N = 3$，$f = 0$，顶部边界点取值为$1$，其余点取值为$0$。
2. 对于哪些$N$，若$M = \pi^4$，则@eq:plp-five-point-error能保证误差至多为$10^{-6}$？
3. 当$\omega = 2$时，松弛法对$J$有什么作用？它能否从不是解的初始值出发收敛？
:::
