---
title: 算子范数
---

$T \in B(X, Y)$的范数是$\lVert T \rVert = \sup \{ \lVert T x \rVert : \lVert x \rVert \le 1 \}$（@def:nsp-operator-norm）。它是使$\lVert T x \rVert \le C \lVert x \rVert$对所有$x$成立的最小的$C$，并且满足$\lVert T_1 T_2 \rVert \le \lVert T_1 \rVert \, \lVert T_2 \rVert$（@thm:nsp-bounded-continuous）。求范数需要两个界。一个不等式给出对所有$x$成立的$\lVert T x \rVert \le C \lVert x \rVert$；一个测试向量或一列测试向量则说明没有更小的$C$可行。

## 矩阵

对于从$\mathbb{R}^n$到$\mathbb{R}^m$的矩阵$A$，若用欧几里得范数，则由A1（@thm:norm-sigma）可知，其范数是最大的奇异值$\sigma_1$。因此$\lVert A \rVert^2$是$A^{\mathsf{T}} A$的最大特征值。几何上，$A$把单位球面映射成椭球，$\lVert A \rVert$是它的最长半轴。

::: example ex:bop-matrix-norm (剪切的范数)
设$A$的两行是$(1, 1)$和$(0, 1)$。则$A^{\mathsf{T}} A$的两行是$(1, 1)$和$(1, 2)$，特征值为$(3 \pm \sqrt5)/2$。它们的平方根是$(1 + \sqrt5)/2 \approx 1.618$和$(\sqrt5 - 1)/2 \approx 0.618$。所以$\lVert A \rVert = (1 + \sqrt5)/2$，而$A$的元素及其特征值都不超过$1$。@fig:bop-matrix-norm展示了单位圆及其像。
:::

::: figure fig:bop-matrix-norm {fig=n7-bop-matrix-norm width=0.6}
对行向量为$(1, 1)$和$(0, 1)$的剪切，单位圆及其像如图所示。像是一个椭圆，半轴为$(1 + \sqrt5)/2 \approx 1.618$和$(\sqrt5 - 1)/2 \approx 0.618$。较长的半轴（用箭头画出）就是该剪切的范数。
:::

## $B(X, Y)$的完备性

N3证明了当$Y$是巴拿赫空间时，$B(X, Y)$也是巴拿赫空间。反过来也成立，只要$X$上存在一个不为$0$的有界线性泛函。

::: theorem thm:bop-complete (何时$B(X, Y)$完备)
设$X$和$Y$为赋范空间。

1. 若$Y$是巴拿赫空间，则$B(X, Y)$也是巴拿赫空间。
2. 假设在$X$上存在一个有界线性泛函$\varphi$，其标量与$X$的标量同为实数或复数，且$\varphi \ne 0$。若$B(X, Y)$是巴拿赫空间，则$Y$也是巴拿赫空间。
:::

::: proof
第一部分即@thm:nsp-bounded-continuous中的第3部分。对第2部分，取$x_0 \in X$使$\varphi(x_0) = 1$。对$y \in Y$，令$T_y x = \varphi(x) \, y$。则$T_y \in B(X, Y)$，且$\lVert T_y \rVert = \lVert \varphi \rVert \, \lVert y \rVert$。设$(y_n)$是$Y$中的柯西列，则$\lVert T_{y_n} - T_{y_m} \rVert = \lVert \varphi \rVert \, \lVert y_n - y_m \rVert$，所以$(T_{y_n})$是$B(X, Y)$中的柯西列，收敛到某个$T$。于是$y_n = T_{y_n} x_0 \to T x_0$，因为$\lVert T_{y_n} x_0 - T x_0 \rVert \le \lVert T_{y_n} - T \rVert \, \lVert x_0 \rVert$。
:::

::: lean thm:bop-complete
:::

在本书的所有空间中，都能写出一个泛函$\varphi \ne 0$，例如$\ell^p$上的$x \mapsto x_1$，或$L^2[0, 1]$上的$f \mapsto \int_0^1 f$。第4章用哈恩–巴拿赫定理证明，每个赋范空间$X \ne \{0\}$都有这样的泛函。所以$B(X, Y)$完备当且仅当$Y$完备。

## 移位与乘法

右移保持每个范数，所以在每个$\ell^p$上$\lVert S \rVert = 1$。左移满足$\lVert S^* x \rVert_p \le \lVert x \rVert_p$和$S^* e_2 = e_1$，其中$e_k$是第$k$位为$1$、其余位置为$0$的序列。因此也有$\lVert S^* \rVert = 1$。乘法算子的范数等于它的函数的范数。

::: proposition prop:bop-mult-norm (乘法算子的范数)
对于$g \in L^\infty[0, 1]$，$\lVert M_g \rVert = \lVert g \rVert_\infty$。
:::

::: proof
第3.1节给出了$\lVert M_g \rVert \le \lVert g \rVert_\infty$。设$0 < c < \lVert g \rVert_\infty$。由@def:lsp-ess-sup，集合$A = \{ x : |g(x)| > c \}$的测度为$m(A) > 0$。设$f = \mathbb{1}_A$。则$\lVert M_g f \rVert^2 = \int_A g^2 \ge c^2 m(A) = c^2 \lVert f \rVert^2$。因此对每个这样的$c$，有$\lVert M_g \rVert \ge c$。
:::

::: lean prop:bop-mult-norm
:::

对$M$，范数是$1$，但没有$f \ne 0$满足$\lVert M f \rVert = \lVert f \rVert$。事实上，只要$0 < x < 1$且$f(x) \ne 0$，就有$x^2 f(x)^2 < f(x)^2$，所以$\lVert M f \rVert < \lVert f \rVert$。函数$f_n = \sqrt{n} \, \mathbb{1}_{[1 - 1/n, 1]}$满足$\lVert f_n \rVert = 1$和$\lVert M f_n \rVert \ge 1 - 1/n$。它们的质量集中在$x = 1$附近，那里$x$最大。

## Volterra算子

第3.1节给出了$|V f(x)| \le \sqrt{x} \, \lVert f \rVert$。平方并积分，得$\lVert V f \rVert^2 \le \frac12 \lVert f \rVert^2$，所以$\lVert V \rVert \le 1/\sqrt2 \approx 0.707$。为了得到下界，试取$f(x) = \cos(\pi x/2)$。则$V f(x) = (2/\pi) \sin(\pi x/2)$。由于$\int_0^1 \cos^2(\pi x/2) \, dx = \int_0^1 \sin^2(\pi x/2) \, dx = \frac12$，$\lVert V f \rVert = (2/\pi) \lVert f \rVert$。所以$0.637 \approx 2/\pi \le \lVert V \rVert \le 0.707$。下面的Schur判别法填补了这个间隙。

柯西–施瓦茨界对每个在正方形上平方可积的核都成立。它对应$L^2$中的界，也对应$C[a, b]$上的界$\max_x \int_a^b |k(x, y)| \, dy$；后者在那里就是精确范数（@exr:nsp-integral-operator-norm）。

::: proposition prop:bop-kernel-bound (核的范数给出的界)
设$k \in L^2([0, 1]^2)$。则$k$是$L^2[0, 1]$上积分算子$T_k$的核，且
$$ \lVert T_k \rVert \le \lVert k \rVert_{L^2} = \Big( \int_0^1 \!\! \int_0^1 k(x, y)^2 \, dy \, dx \Big)^{1/2} . $$
:::

::: proof
设$f \in L^2[0, 1]$。在正方形上用柯西–施瓦茨不等式，得$\iint |k(x, y) f(y)| \, dy \, dx \le \lVert k \rVert_{L^2} \lVert f \rVert$。所以$k(x, y) f(y)$在正方形上可积；由Fubini定理，$T_k f(x)$对几乎每个$x$有定义，并在$x$上可测。由Tonelli定理，$\int_0^1 k(x, y)^2 \, dy$对几乎每个$x$有限。对这样的$x$，柯西–施瓦茨不等式给出$|T_k f(x)|^2 \le \int_0^1 k(x, y)^2 \, dy \, \lVert f \rVert^2$。再对$x$积分。
:::

::: lean prop:bop-kernel-bound
:::

对$V$，界又是$1/\sqrt2$。对$K$更紧：$\lVert k \rVert_{L^2}^2 = \frac1{90}$，所以$\lVert K \rVert \le 1/\sqrt{90} \approx 0.1054$。这接近真值$1/\pi^2 \approx 0.1013$。

## Schur判别法

更紧的界使用两个正的权函数，每个变量各一个。

::: proposition prop:bop-schur (Schur判别法)
$(A, \mu)$和$(B, \nu)$是$\sigma$-有限测度空间，$k \ge 0$在$A \times B$上可测。假设$A$上有可测函数$p$，$B$上有可测函数$q$，它们几乎处处为正，并有数$\alpha, \beta > 0$满足
$$ \int_B k(x, y) \, q(y) \, d\nu(y) \le \alpha \, p(x) , \qquad \int_A k(x, y) \, p(x) \, d\mu(x) \le \beta \, q(y) $$
对几乎每个$x \in A$和几乎每个$y \in B$都成立。则$(T f)(x) = \int_B k(x, y) f(y) \, d\nu(y)$定义了有界算子$T \colon L^2(\nu) \to L^2(\mu)$，且$\lVert T \rVert \le \sqrt{\alpha \beta}$。
:::

::: proof
设 $f \in L^2(\nu)$。写出 $k |f| = (k q)^{1/2} \cdot (k/q)^{1/2} |f|$，并在 $y$中应用柯西-施瓦茨不等式：
$$ \Big( \int_B k(x, y) |f(y)| \, d\nu(y) \Big)^2 \le \alpha \, p(x) \int_B k(x, y) \frac{f(y)^2}{q(y)} \, d\nu(y) . $$
对$x$积分。由托内利定理，我们可以在右边先对$x$积分：
$$ \int_A \Big( \int_B k |f| \, d\nu \Big)^2 d\mu \le \alpha \int_B \frac{f(y)^2}{q(y)} \Big( \int_A k(x, y) \, p(x) \, d\mu(x) \Big) d\nu(y) \le \alpha \beta \lVert f \rVert^2 . $$
所以定义$T f(x)$的积分在几乎每一个$x$处绝对收敛，且$\lVert T f \rVert^2 \le \alpha \beta \lVert f \rVert^2$。
:::

::: lean prop:bop-schur
:::

权重应接近在 $T$ 上拉伸最显著的函数。对于 $V$，上述计算表明 $p(x) = \sin(\pi x/2)$ 和 $q(y) = \cos(\pi y/2)$。两者在 $(0, 1)$ 上均为正。

::: example ex:bop-volterra-norm ($V$的范数)
以核函数$\mathbb{1}_{y < x}$和$V$为基，
$$ \int_0^x \cos \frac{\pi y}{2} \, dy = \frac2\pi \sin \frac{\pi x}{2} , \qquad \int_y^1 \sin \frac{\pi x}{2} \, dx = \frac2\pi \cos \frac{\pi y}{2} . $$
所以舒尔测试对 $\alpha = \beta = 2/\pi$ 和 $\lVert V \rVert \le 2/\pi$ 成立。利用上述测试函数 $\cos(\pi x/2)$，有 $\lVert V \rVert = 2/\pi$。
:::

同样地，权重$\sin(\pi x)$给出$\lVert K \rVert = 1/\pi^2$（@exr:bop-k-norm）。第10章解释了为何这些权重有效。函数$\sin(\pi x)$是$K$的特征函数，而$\cos(\pi x/2)$是第8章中算子$V^* V$的特征函数，其中$(V^* g)(x)$是$g$从$x$到$1$的积分。

## 希尔伯特不等式

舒尔检验也适用于求和的情形，$\mathbb{N} = \{1, 2, \ldots\}$上使用计数测度。下面的不等式以希尔伯特的名字命名。舒尔于1911年[@schur1911]找到了最佳常数$\pi$，下面的证明采用的正是他的检验方法。

::: theorem thm:bop-hilbert-inequality (希尔伯特不等式)
由元素 $h_{ij} = 1/(i + j - 1)$（$i, j \ge 1$）构成的希尔伯特矩阵 $H$ 在 $\ell^2$ 上定义了一个有界算子，且满足 $\lVert H \rVert \le \pi$。因此，对所有 $a, b \in \ell^2$，
$$ \Big| \sum_{i, j \ge 1} \frac{a_i b_j}{i + j - 1} \Big| \le \pi \, \lVert a \rVert_2 \lVert b \rVert_2 . $$
:::

::: proof
我们取 $p_i = q_i = (i - \frac12)^{-1/2}$ 使用舒尔检验。该矩阵是对称的，因此只需检查两个界中的一个。固定 $i$，令 $c = i - \frac12$。则 $i + j - 1 = c + (j - \frac12)$，且
$$ \sum_{j \ge 1} h_{ij} \, q_j = \sum_{j \ge 1} u\big(j - \tfrac12\big) , \qquad u(y) = \frac{y^{-1/2}}{y + c} . $$
函数$y^{-1/2}$和$1/(y + c)$在$(0, \infty)$上为正、递减且凸。因此它们的乘积$u$是凸的，因为$(v w)'' = v'' w + 2 v' w' + v w'' \ge 0$。对于一个凸函数$u$，其在$[j - 1, j]$中点处的切线位于图形之下。将该切线在区间上积分得到$u(j - \frac12) \le \int_{j-1}^j u$。对$j$求和，并代入$y = c t^2$：
$$ \sum_{j \ge 1} u\big(j - \tfrac12\big) \le \int_0^\infty \frac{y^{-1/2}}{y + c} \, dy = \frac{2}{\sqrt{c}} \int_0^\infty \frac{dt}{1 + t^2} = \frac{\pi}{\sqrt{c}} = \pi \, p_i . $$
所以 $\alpha = \beta = \pi$，以及 $\lVert H \rVert \le \pi$。双重求和的界由 $|\langle H a, b \rangle| \le \lVert H a \rVert_2 \lVert b \rVert_2$得出。
:::

::: lean thm:bop-hilbert-inequality
:::

常数$\pi$是最好的一个（@exr:bop-schur-1911）。$n$在$n$的$H$个部分中的范数逐渐趋近于$\pi$，在$n = 1000$时范数仍低于$2.45$（@exr:bop-compute）。

## 计算一个范数

矩阵的范数是$A^{\mathsf{T}} A$的最大特征值的平方根，幂法可以求得它。每一步都应用$A$，然后应用$A^{\mathsf{T}}$，因此不会形成$A^{\mathsf{T}} A$。

::: algorithm alg:bop-power (用幂法求矩阵的范数)
1. 给定一个 $m$×$n$ 矩阵 $A$ 和一个容差 $\tau$
2. 设$v = (1, \dots, 1)/\sqrt{n}$和$s = 0$
3. 重复：令$w = A v$，$s' = \lVert w \rVert$，$u = A^{\mathsf{T}} w$
4. 令 $v = u/\lVert u \rVert$；若 $|s' - s| \le \tau s'$，则返回 $s'$；否则令 $s = s'$
:::

如果$v$在第一奇异向量方向上有分量，则估计值$s'$会增大并趋于$\sigma_1$。误差每步约缩小为原来的$(\sigma_2/\sigma_1)^4$倍，其中$\sigma_2$是第二奇异值。

```go file=examples/N7/opnorm/opnorm.go region=power
v := make([]float64, n)
for j := range v {
    v[j] = 1 / math.Sqrt(float64(n))
}
sigma := 0.0
for it := 0; it < maxIter; it++ {
    w := MatVec(a, v)
    next := norm2(w)
    u := MatTVec(a, w)
    nu := norm2(u)
    if nu == 0 {
        return next
    }
    for j := range v {
        v[j] = u[j] / nu
    }
    if math.Abs(next-sigma) <= tol*next {
        return next
    }
    sigma = next
}
return sigma
```

计算积分算子的范数时，可将其替换为矩阵。将$[0, 1]$分割为$n$个宽为$h = 1/n$的小区间，其中点为$x_i = (i - \frac12) h$。

::: algorithm alg:bop-discretize (积分算子的矩阵)
1. 给定$[0, 1]^2$上的核函数$k$，以及$n \ge 1$
2. 设$h = 1/n$，对$i = 1, \dots, n$令$x_i = (i - \frac12) h$
3. 返回$n$×$n$ 矩阵$A$，其中$a_{ij} = h \, k(x_i, x_j)$
:::

```go file=examples/N7/opnorm/opnorm.go region=discretize
h := 1 / float64(n)
a := make([][]float64, n)
for i := range a {
    a[i] = make([]float64, n)
    x := (float64(i) + 0.5) * h
    for j := range a[i] {
        y := (float64(j) + 0.5) * h
        a[i][j] = h * k(x, y)
    }
}
return a
```

对于$V$，令核函数在对角线上的取值为$\frac12$。于是$A$在对角线下方为$h$，在对角线上为$\frac{h}{2}$。这是$P V P$的精确矩阵，其中$P$把$f$映射到它在每个单元格上的平均值，而所用的是正交基$\sqrt{n} \, \mathbb{1}_{\text{cell}}$。因此$\lVert A \rVert \le \lVert V \rVert$。计算得到的范数分别是：当$n = 10$时为$0.6353102$，当$n = 100$时为$0.6366067$，当$n = 1000$时为$0.6366196$；而参考值是$2/\pi = 0.6366198$。它们与$\frac{1}{2n} \cot \frac{\pi}{4n}$在十二位数字上一致。

::: check chk:bop-norm
1. 求对角线元素为$3$和$-4$的对角矩阵的范数，并求行向量$(1, 2, 2)$作为从$\mathbb{R}^3$到$\mathbb{R}$的映射的范数。
2. 证明：对于$g(x) = 2 - x$，有 $\lVert M_g \rVert = 2$，并且范数取不到。
3. 在@thm:bop-complete的证明中，为何是$\lVert T_y \rVert = \lVert \varphi \rVert \, \lVert y \rVert$？
:::
