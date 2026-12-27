---
title: 函数存在
---

亚纯微分$df$是某个亚纯函数$f$的微分，当且仅当它的所有周期都是$0$。在亏格为$g$的紧致曲面上，这些是$2g$个线性条件。最后一节给出了我们想要的任意多个参数。

## 参数计数

::: theorem thm:hodg-functions-exist (亚纯函数的存在性) {lean="none: the proof needs differentials with given singularities and the count of harmonic differentials by the genus, which Mathlib does not have"}
设$X$为一个亏格为$g$的紧黎曼面，设$p_1, \dots, p_k$为$X$中的互异点，且设$n_1, \dots, n_k \ge 1$。设$V$为在$X$上定义的亚纯函数空间，这些函数在$p_1, \dots, p_k$之外全纯，并且在每个$p_i$处极点阶数至多为$n_i$或无极点。则

$$ \dim_{\mathbb{C}} V \ge n_1 + \dots + n_k + 1 - g . $$ {#eq:hodg-riemann-inequality}

特别地，对每一个$p \in X$，存在一个在$X$上的非常数亚纯函数，其唯一的极点是$p$，极点阶数至多为$g + 1$。
:::

::: proof
设$N = n_1 + \dots + n_k$，并设$z_i$是$p_i$处的一个坐标图，满足$z_i(p_i) = 0$。由@thm:hodg-singularities可知，对$1 \le m \le n_i$存在一个亚纯微分$\sigma_{i, m}$，它唯一的极点是$p_i$，主部为$dz_i / z_i^{m+1}$。设$W$是由$\Omega(X)$和所有$\sigma_{i, m}$张成的空间。在和式$\alpha + \sum c_{i, m} \sigma_{i, m}$中（其中$\alpha \in \Omega(X)$），数$c_{i, m}$是主部的系数。因此，该和式等于$0$当且仅当所有$c_{i, m} = 0$且$\alpha = 0$。由@thm:hodg-dimension可知，$\dim W = N + g$。

*在整个$X$上的闭形式。*设$D_i$是$p_i$处两两不相交的坐标盘，并设$\chi_i \in C^\infty_c(D_i)$在$p_i$附近等于$1$。每个$\sigma \in W$在$p_i$处的留数为$0$。因此，在$D_i$上，它的洛朗级数有原函数$G_i$，这是$D_i$上的亚纯函数，其唯一的极点是$p_i$。形式
$$ \tilde\sigma = \sigma - \sum_i d(\chi_i G_i) $$ {#eq:hodg-smooth-representative}
在每个$p_i$附近，它等于$0$。因此，它是$X$上的光滑闭$1$-形式。若改选$G_i$，则它增加一个常数$c$，同时$\tilde\sigma$增加$- d(c \chi_i)$，所以类$[\tilde\sigma] \in H^1(X; \mathbb{C})$只依赖于$\sigma$。映射$\sigma \mapsto [\tilde\sigma]$是从$N + g$维空间到$2g$维空间的线性映射。设$W_0$为它的核。则$\dim W_0 \ge N - g$。

*回到函数。* 设$\sigma \in W_0$。则$\tilde\sigma = dS$，其中$S$在$X$上光滑，且对不在点$p_i$处的$f = S + \sum_i \chi_i G_i$，有$\sigma = df$。由于$\sigma$是$(1, 0)$型，$\bar\partial f = 0$，所以$f$在各点$p_i$之外是全纯的。在$p_i$附近，$f - G_i$是常数，所以$f$在$p_i$处是亚纯的。由于$\sigma$的极点阶数至多为$n_i + 1$，或没有极点，$f \in V$。所以$d$在$V$上的线性映射的像包含$W_0$。其核是常数空间，所以$\dim V \ge (N - g) + 1$。

对于最后一个命题，取$k = 1$、$p_1 = p$和$n_1 = g + 1$。于是$\dim V \ge 2$，所以$V$中包含一个非常数函数。由@thm:rsurf-compact-constant可知，它在$X$上不全纯，所以它在$p$处有极点。
:::

不等式@eq:hodg-riemann-inequality是黎曼-罗赫定理的黎曼一半。第六章计算其两边之差。

当$g = 0$时，该函数有一个单极点，所以它是双全纯映射$X \to \mathbb{P}^1$（@cor:brc-simple-pole）。每个亏格为$0$的紧致黎曼面都同构于$\mathbb{P}^1$。当$g = 1$时，阶数为$2$，与$\wp$的情况一样。由同一推论可知，对$g \ge 1$而言，阶数$1$是不可能的。在由$y^2 = x^5 - 1$给出的亏格为$2$的曲面上，函数$x$在$\infty$处有一个阶数为$2$的极点，低于界$3$。正如第六章所示，对该曲面上的大多数点，需要阶数$3$。

第2章和第3章中的若干结果，例如@thm:sdf-degree，原本是针对具有非常数亚纯函数的紧致曲面提出的。这些结果现在适用于所有紧致黎曼曲面。

## 点与坐标图

::: proposition prop:hodg-separate (函数区分点，并给出坐标图) {lean="none: the proof needs differentials with given singularities on a surface, which Mathlib does not have"}
设$X$为紧致黎曼面。

1. 对$X$中任意$p \ne q$，存在$X$上的亚纯函数$f$，满足$f(p) \ne f(q)$，即$\mathbb{P}^1$。
2. 对每个$p \in X$，存在$X$上的亚纯函数，它在$p$处有单零点。它在$p$附近是一个坐标图。
:::

::: proof
1. 一个非常数函数，若它唯一的极点是$p$，则$f(p) = \infty \ne f(q)$。
2. 设$V_n$为仅在$p$处有极点、极点阶数至多为$n$的亚纯函数空间，以及常数。若$f_1, f_2 \in V_n$在$n$处有极点，则$f_1 - c f_2 \in V_{n-1}$对某个$c$成立。因此，$\dim V_n - \dim V_{n-1}$是$1$，当且仅当存在一个函数在$p$处恰有阶数为$n$的极点且无其他极点；否则为$0$。现在由$\dim V_0 = 1$和$\dim V_{2g + 2} \ge g + 3$得@eq:hodg-riemann-inequality。因此，至少有$g + 2$个阶数$1, \dots, 2g + 2$出现。这些数值构成$g + 1$对$(1, 2), (3, 4), \dots, (2g + 1, 2g + 2)$。因此，每一对中的两个数值$m$和$m + 1$均出现，对应函数分别为$f_m$和$f_{m+1}$。商式$f_m / f_{m+1}$在$p$处有一个阶数为$(m + 1) - m = 1$的零点。
:::

因此，紧致黎曼面上的亚纯函数与由方程定义的曲线上的亚纯函数一样多。第八章用这一点证明：每个紧致黎曼面都是代数曲线。

## 狄利克雷原理

::: definition def:hodg-energy (狄利克雷能量)
设$u$是定义在$\bar{\mathbb{D}}$上的光滑实值函数，即某个更大圆盘上光滑函数的限制。它的*能量*是$E(u) = \int_{\mathbb{D}} (u_x^2 + u_y^2) \, dx \, dy = \int_{\mathbb{D}} du \wedge \star du$。
:::

::: lean def:hodg-energy
:::

能量在双全纯坐标变换下不变，因为$\star$不变。数字$E(u)$不要与空间$E$混淆。

::: proposition prop:hodg-dirichlet-principle (圆盘上的狄利克雷原理) {lean="none: the proof needs the formula of Green on the disc, and Mathlib has the divergence theorem only on rectangular boxes"}
设$g$是单位圆上的光滑实值函数，设$u$是$\mathbb{D}$中边界值为$g$的狄利克雷问题的解。若$u$在$\bar{\mathbb{D}}$上按@def:hodg-energy的意义是光滑的，则对$\bar{\mathbb{D}}$上每个满足圆上$v = g$的光滑实值函数$v$，有

$$ E(v) = E(u) + E(v - u) \ge E(u) , $$ {#eq:hodg-dirichlet-principle}

且仅当$v = u$时取等号。
:::

::: proof
设$w = v - u$，于是在圆上$w = 0$。则$dw \wedge \star du = d(w \star du) - w \, d \star du = d(w \star du)$，因为$u$是调和的。在闭圆盘上用斯托克斯定理得$\int_{\mathbb{D}} dw \wedge \star du = \int_{\partial \mathbb{D}} w \star du = 0$。所以$E(u + w)$中的交叉项都为零，且$E(v) = E(u) + E(w)$。若$E(w) = 0$，则$dw = 0$，于是$w$为常数，且在圆上$0$。
:::

这就是圆盘上的**狄利克雷原理**：在所有具有给定边界值的函数中，调和函数的能量最小。对三角多项式$g(\theta) = \sum_{|n| \le N} c_n e^{in\theta}$，解是$u = \sum_{|n| \le N} c_n r^{|n|} e^{in\theta}$形式的多项式，其中变量为$x$和$y$，所以这个命题适用。对只是连续的$g$，调和函数$u$仍然存在（@thm:harm-dirichlet-disc），但它的能量可以是无穷大。对$g(\theta) = \sum_{k \ge 1} 2^{-k} \cos(4^k \theta)$，$u$在$|z| < r$上的能量是$\pi \sum_k 4^k \cdot 4^{-k} r^{2 \cdot 4^k}$，当$r \to 1$时它趋于$\infty$。所以最小能量不能作为所有连续$g$的$u$的定义。

::: example ex:hodg-energy (两族函数的能量)
设$u = x^2 - y^2 = r^2 \cos 2 \theta$。则$|\nabla u|^2 = 4 r^2$，且$E(u) = 2 \pi \int_0^1 4 r^3 \, dr = 2 \pi$。各函数$v_t = u + t (1 - r^2)$具有相同的边界值，且$E(v_t) = 2 \pi + t^2 \cdot 2 \pi \int_0^1 4 r^3 \, dr = 2 \pi (1 + t^2)$。对实数$k > 0$，函数$r^k \cos 2 \theta$在$0$之外是光滑的，它的能量积分是

$$ \pi \int_0^1 (k^2 + 4) \, r^{2k - 1} \, dr = \pi \, \frac{k^2 + 4}{2k} . $$

对$k \ne 2$，它大于$2 \pi$，因为$(k - 2)^2 > 0$。对$k = 2$，它是$E(u)$（@fig:hodg-energy）。
:::

::: figure fig:hodg-energy {fig=g6-hodg-energy width=0.9}
圆盘上具有边界值$\cos 2 \theta$的函数的能量。（a）$E(v_t)$，其中$v_t = u + t (1 - r^2)$。（b）$r^k \cos 2 \theta$随$k$变化的能量曲线。两条曲线都在调和函数$u = r^2 \cos 2 \theta$处取到最小值$2 \pi$。
:::

投影定理是同一原理在曲面上的情形：$h$在@thm:hodg-decomposition中是$\omega - df$的最小范数，当$\omega$闭合时成立。在网格上，最小能量能取到，原因很简单：未知的数只有有限多个。

::: algorithm alg:hodg-relax (用平均法解离散狄利克雷问题) {lean="none: the proof that the averaging converges needs a discrete maximum principle and a contraction bound, which Mathlib does not have"}
输入：方格网格边界点上的值，以及一个容差。输出：网格上的一个函数，使每个内点处的函数值都接近它四个相邻点值的平均数。

1. 开始前，在每个内点处取值为$0$。
2. 按顺序访问内部点。将每个值替换为四个相邻值的平均数。
3. 重复步骤2，直到没有任何数值变化超过容差。
:::

```go file=examples/G6/harmonic/harmonic.go region=relax
// Relax changes the values u[i][j] at the inner points of a rectangular grid
// until no value moves by more than tol in a sweep. The values at the
// boundary stay. It returns the number of sweeps.
func Relax(u [][]float64, tol float64) int {
    for sweep := 1; ; sweep++ {
        move := 0.0
        for i := 1; i < len(u)-1; i++ {
            for j := 1; j < len(u[i])-1; j++ {
                m := (u[i-1][j] + u[i+1][j] + u[i][j-1] + u[i][j+1]) / 4
                move = max(move, math.Abs(m-u[i][j]))
                u[i][j] = m
            }
        }
        if move <= tol {
            return sweep
        }
    }
}
```

离散能量是沿边各差值的平方和。把一个值换成它各邻点值的平均数，会使能量关于这一个变量达到最小。所以能量从不增加。当边界值来自$u = x$时，每个点的结果都在容差范围内等于$x$。

::: check chk:hodg-functions
1. 对$g = 1$和$n = 3$，求环面$\mathbb{C}/\Lambda$上一点$p = 0$处的$V$在@thm:hodg-functions-exist中的值及其维数。
2. 在$y^2 = x^5 - 1$上，函数$x$和$y$在$\infty$处分别有$2$阶和$5$阶极点，且没有其他极点。求两个单项式$x^i y^j$的一个商，使它在$\infty$处有单零点。
3. 计算$u = \operatorname{Re} z^n$在$\mathbb{D}$上的能量。
:::
