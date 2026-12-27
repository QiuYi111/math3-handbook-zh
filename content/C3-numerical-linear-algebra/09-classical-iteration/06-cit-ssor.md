---
title: 对称SOR法与块方法
---

SOR矩阵$G_\omega$不是对称的，并且当$\omega > \omega_{\mathrm{opt}}$时，它的大多数特征值是复数（@fig:cit-young-map）。所以切比雪夫加速不适用于SOR。先做一次前向扫掠，再做一次后向扫掠，可得到一个对称分裂。

## 对称SOR方法

::: definition def:cit-ssor (SSOR法)
**对称逐次超松弛**（SSOR）的一步，是先按顺序$1, \dots, n$做一次SOR扫掠，再按顺序$n, \dots, 1$做一次SOR扫掠，两次用同一个$\omega$。
:::

::: algorithm alg:cit-ssor (一个SSOR迭代步)
1. 按顺序$1, 2, \dots, n$、取参数$\omega$的SOR扫掠（@alg:cit-sor）
2. 按顺序$n, n - 1, \dots, 1$、取参数$\omega$的SOR扫掠
:::

```go file=examples/C3/classical/classical.go region=ssor
n := A.N
fwd, bwd := make([]int, n), make([]int, n)
for i := 0; i < n; i++ {
    fwd[i], bwd[i] = i, n-1-i
}
SOR(A, b, x, omega, fwd)
SOR(A, b, x, omega, bwd)
```

::: proposition prop:cit-ssor-split (SSOR分裂)
设$A = D - L - L^{\mathsf T}$对称正定，且$0 < \omega < 2$。SSOR对应分裂$A = M - N$，其中
$$ M = \frac{1}{\omega(2 - \omega)} (D - \omega L) D^{-1} (D - \omega L^{\mathsf T}) , \qquad N = \frac{1}{\omega(2 - \omega)} \bigl( (1 - \omega) D + \omega L \bigr) D^{-1} \bigl( (1 - \omega) D + \omega L^{\mathsf T} \bigr) . $$
矩阵$M$是对称正定矩阵，$N$是对称半正定矩阵，矩阵$M^{-1} A$的特征值位于$(0, 1]$内。
:::

::: proof
前向扫除是$M_1 = \omega^{-1} (D - \omega L)$的分裂，后向扫除是$M_1^{\mathsf T}$。两步$x \mapsto x + M_1^{-1} r$然后$x \mapsto x + M_1^{-\mathsf T} r$构成一步$M^{-1} = M_1^{-1} + M_1^{-\mathsf T} - M_1^{-\mathsf T} A M_1^{-1}$，即$M^{-1} = M_1^{-\mathsf T} (M_1 + M_1^{\mathsf T} - A) M_1^{-1}$。这里$M_1 + M_1^{\mathsf T} - A = \omega^{-1} (2 - \omega) D$，从而得到$M$。将两个乘积展开以求得$\omega(2 - \omega)(M - N) = \omega(2 - \omega)(D - L - L^{\mathsf T})$。$M$和$N$都具有形式$X D^{-1} X^{\mathsf T}$，其中$D > 0$，且$D - \omega L$可逆。最后，$M^{-1} A$与$M^{-1/2} A M^{-1/2}$相似，其特征值为正，而$x^{\mathsf T} A x \le x^{\mathsf T} M x$说明它们至多为1。
:::

所以SSOR迭代矩阵$I - M^{-1} A$的特征值都在$[0, 1)$内，切比雪夫加速法（@alg:cit-chebyshev）可用，取$\lambda_{\mathrm{hi}} = 1$和$\lambda_{\mathrm{lo}} = 1 - \rho$。在【31 × 31】$31 \times 31$网格上，取$\omega = 1.84$时，未加速的SSOR有$\rho = 0.878$，达到六位精度需要107步，比SOR略多。用预处理矩阵$M$并取$[\lambda_{\mathrm{lo}}, \lambda_{\mathrm{hi}}] = [0.1223, 1]$时，切比雪夫加速只需21步。每步的计算量约为一次SOR扫掠的两倍。第13章把同一个$M$用作共轭梯度法的预处理矩阵。

## 行Jacobi与行Gauss-Seidel迭代

块法一次求解一组未知量。在网格上，就把网格的行作为这些组。于是$M$是块对角矩阵，对角块为三对角块$T = \operatorname{tridiag}(-1, 4, -1)$，而$N$表示相邻行之间的耦合。

::: algorithm alg:cit-line-jacobi (行Jacobi法的一步)
1. 对网格的每一行$i$
2. | $d \leftarrow$行$i$上的$b$值，加上行$i - 1$和$i + 1$上原有的$x$值
3. | 用三对角矩阵的消元法求解$T y = d$
4. | 把$y$放到新$x$的第$i$行
:::

```go file=examples/C3/classical/classical.go region=line-jacobi
for i := 0; i < m; i++ {
    for j := 0; j < m; j++ {
        v := i*m + j
        d[j] = b[v]
        if i > 0 {
            d[j] += old[v-m]
        }
        if i < m-1 {
            d[j] += old[v+m]
        }
    }
    // Thomas algorithm for tridiag(-1, 4, -1) y = d.
    c[0], d[0] = -0.25, d[0]/4
    for j := 1; j < m; j++ {
        p := 4 + c[j-1]
        c[j], d[j] = -1/p, (d[j]+d[j-1])/p
    }
    x[i*m+m-1] = d[m-1]
    for j := m - 2; j >= 0; j-- {
        x[i*m+j] = d[j] - c[j]*x[i*m+j+1]
    }
}
```

块$T$都是M矩阵，所以$M^{-1} \ge 0$，且该分裂为正则分裂，有$N \le N_J$。由@prop:cit-comparison可知，行Jacobi法至少和点Jacobi法一样快。模型问题（@prop:itm-laplacian-eigen）的特征向量$v_{kl}$给出了精确值。沿网格行的频率为$k$，所以$T$把一行上的$v_{kl}$乘以$4 - 2\cos k\pi h$，而$N$贡献$2\cos l\pi h$。因此
$$ \rho(G_{\mathrm{line}}) = \frac{\cos \pi h}{2 - \cos \pi h} , \qquad 1 - \rho(G_{\mathrm{line}}) \approx \pi^{2} h^{2} . $$
差距是Jacobi差距$\frac{1}{2} \pi^{2} h^{2}$的两倍。取$h = 1/32$时，行Jacobi法有$\rho = 0.99042$，点Gauss-Seidel法有$0.99039$。网格的行作为块也具有性质A，所以@thm:cit-young的块形式成立（@exr:cit-block-young）。行Gauss-Seidel法的谱半径是行Jacobi法谱半径的平方：取$m = 15$时，两者分别为0.96230和0.92601。差距的阶$h^{2}$不变。

## 光滑误差

经典方法缩小误差各部分的速度并不相同。当$k$和$l$较小时，@eq:cit-jacobi-eig的特征值$\mu_{kl}$接近1，所以光滑特征向量衰减得慢。而振荡特征向量（$k$或$l$较大）会被Gauss-Seidel法迅速衰减。@fig:cit-smoothing显示了这一效果。

::: figure fig:cit-smoothing {fig=c3-cit-smoothing width=0.85}
Gauss-Seidel法在$31 \times 31$网格五点矩阵上的误差，每幅图都按各自的最大值缩放。（a）初始误差较粗糙。（b）10次扫掠后的误差，只剩几块平滑区域。前10次扫掠把误差范数缩小为原来的1/10.0，接下来100次扫掠只把它缩小为原来的1/15.8。
:::

几次扫掠后，误差变光滑了，而光滑的误差可以在更粗的网格上表示；在粗网格上它就不那么光滑，扫掠又能起作用了。这就是多重网格的思想，C10《数值偏微分方程》一册会详细讲述。在那里，几次Gauss-Seidel扫掠充当光滑化器，步数不会随$1/h$增长。

::: check chk:cit-ssor
1. 当$\omega$取何值时，SSOR等同于做一次前向Gauss-Seidel扫掠和一次后向Gauss-Seidel扫掠？
2. 为何SSOR分裂需要$A$对称，才能使$M$对称？
3. 多次扫掠后，Gauss-Seidel法还留下误差的哪一部分？
:::
