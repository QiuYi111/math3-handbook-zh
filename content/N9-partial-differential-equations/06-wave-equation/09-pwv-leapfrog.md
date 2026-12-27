---
title: 蛙跳格式
---

## 该格式

我们在网格上计算$u_{tt} = c^2 u_{xx}$的解。本章中，字母$h$表示初始速度，因此设$\delta > 0$为空间步长，$\tau > 0$为时间步长。$U_j^k$是计算出的在$x = j\delta$$t = k\tau$处的值。将两个二阶导数替换为二阶差分：
$$ \frac{U_j^{k+1} - 2U_j^k + U_j^{k-1}}{\tau^2} = c^2 \, \frac{U_{j+1}^k - 2U_j^k + U_{j-1}^k}{\delta^2} . $$
用柯朗数$\lambda = \frac{c\tau}{\delta}$，这就是*蛙跳格式*
$$ U_j^{k+1} = 2U_j^k - U_j^{k-1} + \lambda^2 \big( U_{j+1}^k - 2U_j^k + U_{j-1}^k \big) . $$ {#eq:pwv-leapfrog}
该格式需要两行来启动。第一行是$U_j^0 = g(j\delta)$。第二行由泰勒公式在$u_{tt} = c^2 u_{xx}$、在$t = 0$处展开得到
$$ U_j^1 = g(j\delta) + \tau h(j\delta) + \frac{\lambda^2}{2} \Big( g\big( (j+1)\delta \big) - 2g(j\delta) + g\big( (j-1)\delta \big) \Big) . $$ {#eq:pwv-leapfrog-start}
若$h = 0$，则当$\lambda = 1$时该行精确；否则对$h \in C^2$，误差阶为$\delta^3$。

::: algorithm alg:pwv-leapfrog (蛙跳格式)
输入：两行$U^0$和$U^1$，指标为$0, \dots, N$且端点值相同，数$\lambda$和数$K \ge 1$。输出：行$U^K$。

1. 对$k = 1, \dots, K - 1$，由@eq:pwv-leapfrog计算$U_j^{k+1}$，其中$0 < j < N$，并保留两个端点值。
2. 返回$U^K$。
:::

```go file=examples/N9/wave/wave.go region=leapfrog
// Leapfrog returns the row number steps >= 1 of the leapfrog scheme with
// the Courant number lambda, from the rows 0 and 1. These rows must have
// the same end values, which are kept.
func Leapfrog(u0, u1 []float64, lambda float64, steps int) []float64 {
    old := append([]float64(nil), u0...)
    now := append([]float64(nil), u1...)
    for ; steps > 1; steps-- {
        for j := 1; j < len(now)-1; j++ {
            old[j] = 2*now[j] - old[j]
        }
        for j := 1; j < len(now)-1; j++ {
            old[j] += lambda * lambda * (now[j+1] - 2*now[j] + now[j-1])
        }
        old, now = now, old
    }
    return now
}
```

## 等于一时精确，大于一时不稳定

对于行$V = (V_j)_{j \in \mathbb{Z}}$，令$\lVert V \rVert = \big( \sum_j |V_j|^2 \big)^{1/2}$。我们考虑范数有限的行。若存在常数$C$使下式成立，则柯朗数为$\lambda$的格式称为*稳定的*：
$$ \lVert U^k \rVert \le Ck \big( \lVert U^0 \rVert + \lVert U^1 \rVert \big) \qquad \text{for all } k \ge 1 \text{ and all rows } U^0, U^1 . $$ {#eq:pwv-stable}
必须允许一个因子$k$。该格式有解$U_j^k = k$，与$u = t$类似，且范数有限的长波会接近它。

::: proposition prop:pwv-leapfrog (直线上的蛙跳格式) {lean="none: this library has only one growing solution of the scheme, not the bound for its stability"}
设$\lambda > 0$。当$\lambda \le 1$时取$q = 1$，当$\lambda > 1$时取$q = \big( \lambda + \sqrt{\lambda^2 - 1} \, \big)^2$。

1. 设$\lambda = 1$，$g$和$h$连续，且$u$由达朗贝尔公式给出。若对所有$j$有$U_j^0 = g(j\delta)$和$U_j^1 = u(j\delta, \tau)$，则对所有$j \in \mathbb{Z}$和$k \ge 0$有$U_j^k = u(j\delta, k\tau)$。
2. 对所有$k \ge 1$和所有行，$\lVert U^k \rVert \le kq^{k-1} \big( \lVert U^0 \rVert + \lVert U^1 \rVert \big)$。因此该格式在$\lambda \le 1$时稳定。
3. 设$\lambda > 1$。该格式有解$U_j^k = (-1)^{j+k} q^k$。对每个$q' < q$，存在范数有限的行$U^0 \ne 0$和$U^1$，使$\lVert U^k \rVert \ge (q')^k \lVert U^0 \rVert$对所有$k$成立。因此该格式不稳定，$q$是其增长因子。
:::

::: proof
*第一部分。* 当$\lambda = 1$时，格式为$U_j^{k+1} + U_j^{k-1} = U_{j+1}^k + U_{j-1}^k$。这四个网格点是平行四边形的四个顶点，且$\alpha = \beta = \tau$，因为$\delta = c\tau$。函数$u$是$F(x + ct) + G(x - ct)$形式的和，并满足平行四边形法则@eq:pwv-parallelogram。因此$u(j\delta, k\tau)$满足该格式，且前两行相同。由对$k$的归纳可得结论。

*第二部分。* 对于行$V$，令$\hat V(\theta) = \sum_j V_j e^{-ij\theta}$，它是$L^2(-\pi, \pi)$中的函数。由帕塞瓦尔恒等式（@thm:ltwo-parseval-fejer），$\lVert V \rVert^2 = \frac{1}{2\pi} \int_{-\pi}^{\pi} |\hat V|^2 \, d\theta$。把行平移一位会使$\hat V$乘以$e^{\pm i\theta}$，且$e^{i\theta} - 2 + e^{-i\theta} = -4 \sin^2 \frac\theta2$。因此格式变为
$$ \hat U^{k+1} = 2p \, \hat U^k - \hat U^{k-1} , \qquad p(\theta) = 1 - 2\lambda^2 \sin^2 \tfrac\theta2 . $$
设$z_1, z_2$为$z^2 - 2pz + 1 = 0$的根，并令$S_k = \sum_{m=0}^{k-1} z_1^m z_2^{k-1-m}$，其中$S_0 = 0$。则$S_1 = 1$和$S_{k+1} = 2pS_k - S_{k-1}$，因为$z_1 + z_2 = 2p$和$z_1 z_2 = 1$。由归纳法
$$ \hat U^k = S_k \hat U^1 - S_{k-1} \hat U^0 \qquad (k \ge 1) . $$ {#eq:pwv-leapfrog-solution}
根有多大？若$|p| \le 1$，则根为$p \pm i\sqrt{1 - p^2}$，绝对值为$1$。若$|p| > 1$，则$p < -1$。较大的绝对值为$|p| + \sqrt{p^2 - 1}$。它随$|p|$增大，因此在$\theta = \pi$处最大，那里$|p| = 2\lambda^2 - 1$且
$$ 2\lambda^2 - 1 + \sqrt{(2\lambda^2 - 1)^2 - 1} = 2\lambda^2 - 1 + 2\lambda \sqrt{\lambda^2 - 1} = \big( \lambda + \sqrt{\lambda^2 - 1} \, \big)^2 . $$
当$\lambda \le 1$时，对所有$\theta$有$-1 \le p \le 1$。因此所有情形下$|z_1|, |z_2| \le q$。于是$|S_k| \le kq^{k-1}$和$|S_{k-1}| \le kq^{k-1}$，第二部分由@eq:pwv-leapfrog-solution和帕塞瓦尔恒等式得证。

*第三部分。* 在$\theta = \pi$处，绝对值为$q$的根是负的。因此$U_j^k = (-1)^j (-q)^k$满足该格式，也可直接验证。它的范数有限是不对的，实际为无穷。对第二个结论，令$1 < q' < q$，并设$z(\theta)$为绝对值较大的根。它在$\theta = \pi$附近连续。因此存在$\varepsilon > 0$，使对$\pi - \varepsilon \le |\theta| \le \pi$有$|z(\theta)| \ge q'$。令$\hat U^0 = 1$在这些$\theta$处成立，其余处为$0$，并令$\hat U^1 = z\hat U^0$。这些函数的傅里叶系数是范数有限的行。由递推式$\hat U^k = z^k \hat U^0$和帕塞瓦尔恒等式可得结论。
:::

::: example ex:pwv-courant (柯朗数大了百分之五)
对于$\lambda = 1.05$，有$\lambda^2 - 1 = 0.1025$和$q = (1.05 + 0.32016)^2 = 1.8773$。大小为$10^{-16}$的舍入误差含有模式$(-1)^j$。经过$59$步后，因子$q^k$大于$10^{16}$。在@fig:pwv-leapfrog中，数据含有更强的这类成分，经过$18$步后该模式显现。
:::

::: figure fig:pwv-leapfrog {fig=n9-pwv-leapfrog width=0.95}
蛙跳格式在$18$步后的各行，其中$c = 1$，$\delta = 0.1$，$g(x) = \max(0, 1 - x^2)^3$，$h = 0$，初值由@eq:pwv-leapfrog-start给出。(a) 当$\lambda = 1$时，圆点落在精确解上。(b) 当$\lambda = 1.05$时，数值从$-3.0$到$3.0$，采用另一种刻度。细曲线是时刻$1.8$和$1.89$的精确解。
:::

有一个不需要计算的论证。值$U_j^k$用到的数据位于满足$|x - j\delta| \le k\delta = \frac{ct}{\lambda}$的网格点上，其中$t = k\tau$。精确值的依赖域半径为$ct$。当$\lambda > 1$时，该格式看不到它的全部。改变它看不到的数据会改变解，却不改变计算值。因此，对所有数据，当$\delta \to 0$时计算值都不可能收敛到解。库朗、弗里德里希斯和勒维在1928年给出了这个论证[@courant1928]。

对于$\lambda \le 1$且解光滑的情况，误差为阶$\delta^2$。两个二阶差分的误差分别为$\frac{\tau^2}{12} u_{tttt}$和$\frac{c^2\delta^2}{12} u_{xxxx}$。在$\lambda = 1$时它们相互抵消，因为$u_{tttt} = c^4 u_{xxxx}$。@exr:pwv-order同时衡量了这两个事实。在一个$\mathbb{R}^n$网格中，若各方向的步长均为$\delta$，则该条件变为$\lambda \le \frac{1}{\sqrt n}$。

::: check chk:pwv-leapfrog
1. 设$\lambda = 1$，$h = 0$，且设$g$在一点网格点处为$1$，在其他点处为$0$。计算行$U^1$、$U^2$和$U^3$。
2. 计算$\lambda = 2$的生长率$q$。
3. 对于$\lambda \le 1$，@eq:pwv-stable如何描述在$U^1$中经过$1000$步后，范数为$10^{-16}$的误差的影响？
:::
