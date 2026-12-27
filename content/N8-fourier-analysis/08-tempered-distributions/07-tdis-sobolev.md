---
title: 在$\mathbb{R}^n$上的索伯列夫空间
---

由@prop:tdis-rules，$T$的导数使$\hat T$乘以$\xi$的幂。所以当$(1 + |\xi|^2)^{m/2} \hat T$平方可积时，$T$及其直到$m$阶的导数都属于$L^2$。这对每个实数$m$都有意义。

::: definition def:tdis-sobolev (索伯列夫空间)
设$s \in \mathbb{R}$。**索伯列夫空间**$H^s(\mathbb{R}^n)$是使$\hat T$为可测函数且满足下式的$T \in \mathcal{S}'(\mathbb{R}^n)$的集合：
$$ \lVert T \rVert_{H^s}^2 = \int_{\mathbb{R}^n} (1 + |\xi|^2)^s \, |\hat T(\xi)|^2 \, d\xi < \infty . $$ {#eq:tdis-sobolev}
:::

::: lean def:tdis-sobolev
:::

由@thm:tdis-l2-restriction，$H^0(\mathbb{R}^n) = L^2(\mathbb{R}^n)$，且范数相同。权重随$s$增长，所以当$t > s$时（@fig:tdis-sobolev）有$H^t \subset H^s$。对$s \ge 0$，其中的元素是$L^2$中的函数。对$s < 0$，它们不一定是函数，但它们的傅里叶变换总是函数。该定义是$H^s(\mathbb{T})$（@def:ltwo-sobolev）的定义，其中以对频率$\xi \in \mathbb{R}^n$的积分代替对$n \in \mathbb{Z}$的求和，并允许负的$s$。

乘子$(1 + |\xi|^2)^{s/2}$具有tempered增长。所以$J_s T$，即$(1 + |\xi|^2)^{s/2} \hat T$的逆傅里叶变换，对每个$T \in \mathcal{S}'(\mathbb{R}^n)$都有定义，且$J_s$是$\mathcal{S}'(\mathbb{R}^n)$的双射，其逆为$J_{-s}$。满足$s > 0$的算子$J_{-s}$是贝塞尔势。按定义，$J_s$把$H^s(\mathbb{R}^n)$映满$L^2(\mathbb{R}^n)$，并保持范数。所以$H^s(\mathbb{R}^n)$是希尔伯特空间。

::: figure fig:tdis-sobolev {fig=n8-tdis-sobolev width=0.85}
权重$(1 + \xi^2)^s$画在$[-2, 2]$上，对应$s = -1, 0, 1, 2$。在$\xi = 1$处，它们为$\frac12, 1, 2, 4$。
:::

::: proposition prop:tdis-sobolev-integer (整数阶) {lean="none: Mathlib has Sobolev spaces by the Bessel potential and the derivatives of Sobolev functions, but not the characterization of integer order by derivatives in L2"}
设$m \ge 0$为整数且$T \in \mathcal{S}'(\mathbb{R}^n)$。则$T \in H^m(\mathbb{R}^n)$当且仅当对所有$|\beta| \le m$有$\partial^\beta T \in L^2(\mathbb{R}^n)$。
:::

::: proof
由@thm:tdis-l2-restriction和@prop:tdis-rules，$\partial^\beta T \in L^2$当且仅当$(2\pi \xi)^\beta \hat T \in L^2$。多项式$\sum_{|\beta| \le m} (2\pi \xi)^{2\beta}$包含项$1$和$(2\pi \xi_j)^{2m}$，所以有常数$c, C > 0$使它在$c (1 + |\xi|^2)^m$与$C (1 + |\xi|^2)^m$之间。
:::

::: proposition prop:tdis-delta-sobolev (德尔塔) {lean="none: Mathlib has no computation of the Sobolev order of the delta"}
设 $a \in \mathbb{R}^n$。则 $\delta_a \in H^s(\mathbb{R}^n)$当且仅当 $s < -\frac n2$。
:::

::: proof
$|\hat \delta_a| = |e^{-2\pi i a \cdot \xi}| = 1$。在极坐标（@thm:cvar-polar）中，$\int (1 + |\xi|^2)^s \, d\xi$是$\int_0^\infty (1 + r^2)^s r^{n-1} \, dr$的常数倍。对$r \ge 1$，被积函数介于$r^{2s + n - 1}$的两个倍数之间。所以该积分有限当且仅当$2s + n < 0$。
:::

盒子$\mathbf{1}_{[-1/2, 1/2]}$在$\mathbb{R}$上等于$|\hat f(\xi)|^2 = \big( \frac{\sin \pi \xi}{\pi \xi} \big)^2$，所以它恰好对$s < \frac12$属于$H^s(\mathbb{R})$。这是第3.4节方波的阈值。其导数$\delta_{-1/2} - \delta_{1/2}$属于$H^{s-1}$，阶数低一。

::: theorem thm:tdis-sobolev-embedding (Sobolev 嵌入) {lean="none: Mathlib proves that the transform of a Sobolev function of order s greater than n/2 is in L1, but not that the function is of class Ck with these bounds"}
设 $s > \frac n2 + k$，其中 $k \ge 0$为整数，并设 $T \in H^s(\mathbb{R}^n)$。那么 $T$是函数 $f$，它是 $k$次连续可微的。对 $|\beta| \le k$，当 $|x| \to \infty$时，$\partial^\beta f(x) \to 0$，且"
$$ \sup_x |\partial^\beta f(x)| \le C \lVert f \rVert_{H^s} , \qquad C^2 = (2\pi)^{2|\beta|} \int_{\mathbb{R}^n} (1 + |\xi|^2)^{|\beta| - s} \, d\xi < \infty . $$ {#eq:tdis-embedding}
:::

::: proof
设 $|\beta| \le k$。由柯西-施瓦茨不等式，
$$ \int |(2\pi \xi)^\beta \hat T(\xi)| \, d\xi \le (2\pi)^{|\beta|} \int (1 + |\xi|^2)^{\frac{|\beta| - s}{2}} \, (1 + |\xi|^2)^{\frac s2} |\hat T(\xi)| \, d\xi \le C \lVert T \rVert_{H^s} . $$
由$2(|\beta| - s) + n < 0$，$C$是有限的，如前一证明。对$\beta = 0$，这表示$\hat T \in L^1(\mathbb{R}^n)$。由@thm:tdis-isomorphism，$T$是$\hat T$的逆变换，即函数
$$ f(x) = \int \hat T(\xi) \, e^{2\pi i x \cdot \xi} \, d\xi . $$
它连续，且在无穷处趋于$0$，由黎曼-勒贝格引理（@thm:ftr-riemann-lebesgue）。由于对$|\beta| \le k$，$(2\pi \xi)^\beta \hat T$可积，我们可以在积分号下求导（@thm:mct-parameter-derivative）。所以$\partial^\beta f$是$(2\pi i \xi)^\beta \hat T$的逆变换，这给出界和极限$0$。
:::

证明与@thm:ltwo-sobolev-embedding相同，只是用积分代替级数。条件$s > \frac n2$不能省略：@exr:tdis-sobolev-embedding处理了极限情形。

## 计算范数

::: algorithm alg:tdis-sobolev (采样函数的 Sobolev 范数)
1. 输入：$f$ 在 $\mathbb{R}$ 上，在 $[-A, A]$ 外很小，阶数 $s$，偶数 $N$
2. 令$h = \frac{2A}{N}$，并对$j = 0, \dots, N - 1$令$x_j = -A + jh$；令$\sigma = 0$
3. 对于$k = -\frac N2, \dots, \frac N2 - 1$，设$\xi_k = \frac{k}{2A}$，计算$F_k = h \sum_j f(x_j) \, e^{-2\pi i x_j \xi_k}$，并将$\frac{1}{2A} (1 + \xi_k^2)^s |F_k|^2$加到$\sigma$上。
4. 返回 $\sqrt\sigma$
:::

```go file=examples/N8/tempered/tempered.go region=sobolev
for k := -n / 2; k < n/2; k++ {
    xi := float64(k) / (2 * a)
    var c complex128
    for j, v := range y {
        x := -a + float64(j)*h
        c += complex(h*v, 0) * cmplx.Exp(complex(0, -2*math.Pi*x*xi))
    }
    r := cmplx.Abs(c)
    total += math.Pow(1+xi*xi, s) * r * r / (2 * a)
}
return math.Sqrt(total)
```

对$f(x) = e^{-\pi x^2}$，精确值是$\lVert f \rVert_{H^1}^2 = \int (1 + \xi^2) e^{-2\pi \xi^2} \, d\xi = \frac{1}{\sqrt2} \big( 1 + \frac{1}{4\pi} \big)$。取$A = 8$和$N = 256$，算法返回根$0.873714$。对$n = s = 1$和$\beta = 0$，@eq:tdis-embedding中的常数是$C = \sqrt\pi$，所以嵌入给出$\sup |f| \le 1.5486$。真值是$1$。

对$A = 4$的盒子，在$\pm\frac12$处采样为$\frac12$，当$N$从$256$增到$1024$时，$s = 1$处的输出从$1.38$增到$2.16$。在$s = \frac14$处，它只从$1.03$变到$1.05$。这符合盒子属于$H^{1/4}$而不属于$H^1$。

::: check chk:tdis-sobolev
1. 对于哪个$s$，$e^{-|x|}$位于$H^s(\mathbb{R})$中？
2. 某些$H^s(\mathbb{R})$中是否有常数$1$？
3. 设 $T \in H^s(\mathbb{R}^n)$。$\Delta T$属于哪个空间？
:::
