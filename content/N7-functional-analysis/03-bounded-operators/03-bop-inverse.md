---
title: 逆算子与Neumann级数
---

一个算子$T \in B(X, Y)$是**可逆算子**，如果存在一个$R \in B(Y, X)$，使得$R T = I$在$X$上成立，且$T R = I$在$Y$上成立。那么$R$是唯一的，我们记作$R = T^{-1}$。方程$T x = y$对每一个$y$都有唯一解$x = T^{-1} y$，且$\lVert x \rVert \le \lVert T^{-1} \rVert \, \lVert y \rVert$。因此，$y$的微小变化会导致$x$的微小变化。

对于方阵，单射的线性映射也是满射。对算子而言，两个方向的结论都不成立。

- 右移$S$是单射，但$e_1$不在其值域中。左移$S^*$是满射，但$S^* e_1 = 0$。
- 算子$M$是单射的，因为$x f(x) = 0$几乎处处成立意味着$f = 0$几乎处处成立。但$1$不在其值域中，因为$1/x$不在$L^2[0, 1]$中。
- $M_g$可逆，当且仅当存在$c > 0$使得$|g| \ge c$几乎处处成立；此时$M_g^{-1} = M_{1/g}$（@exr:bop-mult-range）。

Banach空间之间的线性双射总有有界逆。这就是第5章的有界逆定理。这里我们直接构造逆算子。

## Neumann 级数

N3 证明了当$\sum_k \lVert T^k \rVert < \infty$成立时，$I - T$在Banach空间$X$上可逆，其逆为$\sum_k T^k$。若$\lVert T \rVert < 1$成立，则有$\lVert (I - T)^{-1} \rVert \le 1/(1 - \lVert T \rVert)$（@prop:cmap-neumann）。因此，接近可逆算子的算子也是可逆的（@cor:cmap-invertible-open）。所以，可逆算子在$B(X)$中构成一个开集。

对于$V$，条件$\lVert T \rVert < 1$只在$|\lambda| < \pi/2$时给出$I - \lambda V$的逆。$V$的幂要好得多。N3证明了$\lVert V^n \rVert \le 1/n!$在$C[0, 1]$上成立（@exr:nsp-volterra，@thm:cmap-volterra）。在$L^2[0, 1]$上结论同样成立。

::: proposition prop:bop-volterra-powers ($V$的幂)
对于$n \ge 1$，$V^n$是核函数为以下形式的积分算子：
$$ k_n(x, y) = \frac{(x - y)^{n-1}}{(n - 1)!} \ \text{ for } y < x , \qquad k_n(x, y) = 0 \ \text{ for } y \ge x . $$
它的范数满足 $\lVert V^n \rVert \le 1/\big( (n - 1)! \sqrt{2n (2n - 1)} \big) \le 1/n!$。
:::

::: proof
情形$n = 1$是$V$的定义。假设公式对$n$成立。则
$$ V^{n+1} f(x) = \int_0^x \int_0^t \frac{(t - y)^{n-1}}{(n - 1)!} f(y) \, dy \, dt = \int_0^x f(y) \int_y^x \frac{(t - y)^{n-1}}{(n - 1)!} \, dt \, dy = \int_0^x \frac{(x - y)^n}{n!} f(y) \, dy . $$
由Fubini定理可以交换积分顺序，因为核是有界的，且$f$在$[0, 1]$上可积。对于范数，由@prop:bop-kernel-bound得
$$ \lVert V^n \rVert^2 \le \int_0^1 \!\! \int_0^x \frac{(x - y)^{2n-2}}{\big( (n - 1)! \big)^2} \, dy \, dx = \int_0^1 \frac{x^{2n-1}}{(2n - 1) \big( (n - 1)! \big)^2} \, dx = \frac{1}{2n (2n - 1) \big( (n - 1)! \big)^2} . $$
由于对于$n \ge 1$，有$n^2 \le 2n (2n - 1)$，所以这个量至多为$1/n!^2$。
:::

::: lean prop:bop-volterra-powers
:::

所以 $\lVert V^n \rVert^{1/n} \le (1/n!)^{1/n} \to 0$，尽管 $\lVert V \rVert = 2/\pi$。第八章将 $\lVert T^n \rVert^{1/n}$ 的极限称为 $T$ 的谱半径，并表明 $V$ 的谱是 $\{0\}$。@fig:bop-volterra-powers 展示了函数 $V^n 1 = x^n/n!$。

::: figure fig:bop-volterra-powers {fig=n7-bop-volterra-powers width=0.7}
兰兰在本和小金的函数上定义了$V^n 1 = x^n/n!$，在$[0, 1]$中对$n = 0, 1, \dots, 5$成立。在$x = 1$处其值为$1/n!$，且其下降速度比任何几何数列都快。
:::

::: theorem thm:bop-volterra-inverse ($I - \lambda V$的逆)
对每个实数$\lambda$，算子$I - \lambda V$在$B(L^2[0, 1])$中可逆，且满足$\lVert (I - \lambda V)^{-1} \rVert \le e^{|\lambda|}$。其逆算子为$I + R_\lambda$，其中$R_\lambda$是核为的积分算子。
$$ r_\lambda(x, y) = \lambda \, e^{\lambda (x - y)} \ \text{ for } y < x , \qquad r_\lambda(x, y) = 0 \ \text{ for } y \ge x . $$
:::

::: proof
由@prop:bop-volterra-powers，有$\sum_n \lVert \lambda^n V^n \rVert \le \sum_n |\lambda|^n/n! = e^{|\lambda|}$。因此@prop:cmap-neumann说明$I - \lambda V$可逆，其逆为$\sum_{n \ge 0} \lambda^n V^n$，范数至多为$e^{|\lambda|}$。部分和$\sum_{n = 1}^N \lambda^n V^n$是核函数为以下形式的积分算子：
$$ \rho_N(x, y) = \sum_{n = 1}^N \lambda^n \frac{(x - y)^{n-1}}{(n - 1)!} \qquad (y < x) , $$
并且对于$y \ge x$，有$\rho_N = 0$。这些核在正方形上一致收敛到$r_\lambda$，因此在$L^2([0, 1]^2)$中也收敛。由@prop:bop-kernel-bound应用于$\rho_N - r_\lambda$，部分和在$B(L^2[0, 1])$中收敛到$R_\lambda$。所以$\sum_{n \ge 1} \lambda^n V^n = R_\lambda$。
:::

::: lean thm:bop-volterra-inverse
:::

该定理对每一个$g \in L^2[0, 1]$求解Volterra方程$f - \lambda V f = g$：
$$ f(x) = g(x) + \lambda \int_0^x e^{\lambda (x - y)} g(y) \, dy . $$
当$g$连续时，还有第二种方法来看这一点。函数$F = V f$满足$F(0) = 0$和$F' = f = g + \lambda F$，这是一个一阶线性微分方程。其解为$F(x) = \int_0^x e^{\lambda (x - y)} g(y) \, dy$，从而$f = g + \lambda F$。

::: example ex:bop-volterra-solve (两个沃尔泰拉方程)
设 $\lambda = 1$。对于 $g = 1$，$f(x) = 1 + \int_0^x e^{x - y} \, dy = e^x$。确实 $e^x - \int_0^x e^y \, dy = 1$。对于 $g = x$，$f(x) = x + \int_0^x e^{x - y} y \, dy = x + (e^x - 1 - x) = e^x - 1$。Neumann 级数的部分和为 $g = 1$是 $\sum_{k \le N} V^k 1 = \sum_{k \le N} x^k/k!$，即 $e^x$的泰勒多项式。@fig:bop-neumann展示了它们。
:::

::: figure fig:bop-neumann {fig=n7-bop-neumann width=0.7}
部分和 $\sum_{k \le N} V^k 1 = 1 + x + \dots + x^N/N!$ 对应于 $N = 0, 1, 2, 3$，其在 $[0, 1]$ 上的极限为 $(I - V)^{-1} 1 = e^x$。在 $x = 1$ 处的间隙小于 $2/(N + 1)!$。
:::

## 计算逆算子

在计算机上，我们用@alg:bop-discretize的矩阵$A$代替$V$，并对$A$求和诺伊曼级数。

::: algorithm alg:bop-neumann ($(I - A)^{-1} g$ 的 Neumann 级数)
1. 给定一个方阵 $A$，一个向量 $g$ 和一个容差 $\tau$
2. 设$f = g$和$t = g$
3. 重复：让$t = A t$和$f = f + t$
4. 如果 $\max_i |t_i| < \tau$，则返回 $f$
:::

```go file=examples/N7/opnorm/opnorm.go region=neumann
f := append([]float64(nil), g...)
term := append([]float64(nil), g...)
for m := 1; m <= maxTerms; m++ {
    term = MatVec(a, term)
    big := 0.0
    for i, t := range term {
        f[i] += t
        big = math.Max(big, math.Abs(t))
    }
    if big < tol {
        return f, m
    }
}
return f, maxTerms
```

对于对角线上为$V$、$\frac{h}{2}$、$g = 1$的矩阵，项$A^m g$接近$x^m/m!$，因此$18$项达到$\tau = 10^{-15}$，适用于$n = 100$和$n = 1000$，以及$19$项适用于$n = 10$。$f$与$e^{x_i}$之间的最大差距为$5.3 \cdot 10^{-3}$，对应$n = 10$，为$5.6 \cdot 10^{-5}$对应$n = 100$，为$5.7 \cdot 10^{-7}$对应$n = 1000$。当$n$以$10$倍增长时，该差距以$100$倍减小，因此误差量级为$h^2$。

::: check chk:bop-inverse
1. 解 $f - V f = e^x$。
2. $M + 2 I$可逆吗？如果可以，求它的逆及其范数。
3. 为什么@prop:cmap-neumann与$\lVert \lambda V \rVert < 1$相乘得到$I - \lambda V$的逆元，仅在$|\lambda| < \pi/2$成立？
:::
