---
title: Banach-Steinhaus定理
---

许多分析方法用较简单的算子 $T_n$ 来逼近算子 $T$：级数的部分和、积分的求积公式、积分算子的有限矩阵。当对每个 $x$ 有 $T_n x \to T x$ 时，方法就有效。本节说明，这取决于 $T_n$ 的范数。

::: definition def:omap-strong-convergence (强收敛)
设 $X$ 和 $Y$ 是赋范空间，且 $T_n, T \in B(X, Y)$。若对每个 $x \in X$ 都有 $T_n x \to T x$，就说序列 $(T_n)$ 强收敛于 $T$。若 $\lVert T_n - T \rVert \to 0$，就说它在范数下收敛于 $T$。
:::

::: lean def:omap-strong-convergence
:::

范数收敛推出强收敛，因为 $\lVert T_n x - T x \rVert \le \lVert T_n - T \rVert \lVert x \rVert$。反之不成立。设 $L$ 是 $\ell^2$ 上的左移 $(x_1, x_2, \ldots) \mapsto (x_2, x_3, \ldots)$。则对每个 $x$ 有 $\lVert L^n x \rVert^2 = \sum_{k > n} x_k^2 \to 0$，所以 $L^n \to 0$ 强收敛。但 $L^n e_{n+1} = e_1$，所以对每个 $n$ 有 $\lVert L^n \rVert = 1$。

::: theorem thm:omap-banach-steinhaus (Banach-Steinhaus定理)
设 $X$ 和 $Y$ 是Banach空间，且 $T_n \in B(X, Y)$。下面两个条件等价。

1. 序列$T_n x$对每个$x \in X$都收敛。
2. $\sup_n \lVert T_n \rVert < \infty$；并且对稠密子集 $D$ ⊂ $X$ 中的每个 $x$，$T_n x$ 收敛。

若它们成立，则 $T x = \lim_n T_n x$ 定义了算子 $T \in B(X, Y)$，且 $\lVert T \rVert \le \liminf_n \lVert T_n \rVert$；并且 $T_n \to T$ 强收敛。
:::

::: proof
若条件1成立，则对每个$x$，序列$(T_n x)$有界，且@thm:baire-uniform-boundedness界定了范数。条件2由$D = X$得出。

设条件2成立且满足$C = \sup_n \lVert T_n \rVert$。设$x \in X$和$\varepsilon > 0$，并选取$d \in D$满足$\lVert x - d \rVert < \varepsilon$。则
$$ \lVert T_n x - T_m x \rVert \le \lVert T_n (x - d) \rVert + \lVert T_n d - T_m d \rVert + \lVert T_m (d - x) \rVert \le 2 C \varepsilon + \lVert T_n d - T_m d \rVert . $$
当$m$和$n$充分大时，最后一项小于$\varepsilon$。因此$(T_n x)$是柯西序列，又因$Y$完备，所以它收敛。极限$T$是线性的，且满足$\lVert T x \rVert = \lim_n \lVert T_n x \rVert \le \liminf_n \lVert T_n \rVert \, \lVert x \rVert$。
:::

::: lean thm:omap-banach-steinhaus
:::

不等式$\lVert T \rVert$可以是严格的：左移算子的幂$L^n$的范数为$1$，极限为$0$。由1推出2用到$X$的完备性，由2推出1用到$Y$的完备性。在条件2中，集合$D$可以换成一个线性张成的集合稠密的集合，因为使$T_n x$收敛的$x$构成一个子空间。这就是巴拿赫与施泰因豪斯于1927年证明的定理形式，称为**巴拿赫-施泰因豪斯定理**。

## 傅里叶部分和

设 $C_{2\pi}$ 为在 $[-\pi, \pi]$ 上满足 $f(-\pi) = f(\pi)$ 的连续函数 $f$ 组成的 Banach 空间，范数为最大范数；设 $S_n f$ 为 $f$ 的傅里叶级数的第 $n$ 阶部分和。N3 证明了 $f \mapsto S_n f(0)$ 的范数为 $L_n = \frac{1}{2\pi} \int_{-\pi}^{\pi} |D_n|$ (@prop:baire-lebesgue-constants)。平移 $f$ 可以把点 $0$ 移到任意其他点，因此作为 $C_{2\pi}$ 上的算子，有 $\lVert S_n \rVert = L_n$。部分和在三角多项子上收敛，而三角多项式由 @cor:sw-trigonometric 可知是稠密的。但由 @eq:baire-lebesgue-constants，$L_n \ge \frac{4}{\pi^2} \log(n + 1)$。因此，由 @thm:omap-banach-steinhaus 可知，对某些 $f \in C_{2\pi}$，$S_n f$ 不一致收敛。下一个算法计算 $L_n$。

::: algorithm alg:omap-lebesgue (勒贝格常数)
1. 给定$n \ge 1$和一个偶步数$m$
2. $D_n(t) = \sin((n + \frac12) t) / \sin \frac{t}{2}$的零点$t_j = 2 \pi j / (2n + 1)$把$[0, \pi]$分成若干段，在每一段上$D_n$保持同一符号
3. 用辛普森法则，以$m$步对每一段积分$|D_n|$
4. 将积分的和除以$\pi$
:::

```go file=examples/N7/baire/baire.go region=lebesgue
total := 0.0
for j := 0; j <= n; j++ {
    a := 2 * math.Pi * float64(j) / float64(2*n+1)
    b := math.Min(2*math.Pi*float64(j+1)/float64(2*n+1), math.Pi)
    h := (b - a) / float64(m)
    s := math.Abs(dirichlet(n, a)) + math.Abs(dirichlet(n, b))
    for i := 1; i < m; i++ {
        c := 2.0
        if i%2 == 1 {
            c = 4
        }
        s += c * math.Abs(dirichlet(n, a+float64(i)*h))
    }
    total += s * h / 3
}
return total / math.Pi
```

它给出$L_{10} = 2.2234$、$L_{100} = 3.1388$和$L_{1000} = 4.0702$。这些常数按$\frac{4}{\pi^2} \log n$的规律增长。它们增长缓慢，但无界。

部分和的平均表现更好。由@eq:baire-dirichlet-kernel和平移可得$S_k f(x) = \frac{1}{2\pi} \int_{-\pi}^{\pi} f(x - t) D_k(t) \, dt$。费耶尔平均$\sigma_n f = (S_0 f + \dots + S_n f)/(n + 1)$形式相同，只是核换成了$K_n = (D_0 + \dots + D_n)/(n + 1)$。恒等式$2 \sin \frac{t}{2} \sin (k + \frac12) t = \cos k t - \cos (k + 1) t$使和式逐项相消，并且
$$ K_n(t) = \frac{1}{n + 1} \, \frac{\sin^2 \big( (n + 1) t / 2 \big)}{\sin^2 (t/2)} \ge 0 . $$
由$K_n \ge 0$和$\frac{1}{2\pi} \int_{-\pi}^{\pi} K_n = 1$，得$\lVert \sigma_n \rVert = 1$。在三角多项式上，这些平均收敛：因为对$k \le n$有$\sigma_n \cos k x = \big( 1 - \frac{k}{n + 1} \big) \cos k x$，对$\sin k x$也同样成立。因此，由@thm:omap-banach-steinhaus，对每个$f \in C_{2\pi}$，$\sigma_n f \to f$一致成立。这就是费耶尔定理。部分和失败是因为它们的范数增长，而平均成功是因为它们的范数保持在$1$。@fig:omap-kernels比较了这两个核。

::: figure fig:omap-kernels {fig=n7-omap-kernels width=0.95}
同一尺度下的狄利克雷核 $D_8$（左）和费耶尔核 $K_8$（右）。$D_n$的负向波动使$|D_n|$的平均值随$n$增长。核$K_n$为正，因此$|K_n|$的平均值是$1$。
:::

## 求积法则

一个求积法则把$\int_0^1 f$替换为和式$Q f = \sum_{j=0}^{m} w_j f(x_j)$，其中节点$x_0 < \dots < x_m$在$[0, 1]$内，系数为实数$w_j$。一列法则$Q_n$，若有$m_n + 1$个节点$x_{n, j}$和系数$w_{n, j}$，且对每个$f \in C[0, 1]$都有$Q_n f \to \int_0^1 f$，则称它收敛。

::: proposition prop:omap-quadrature (波利亚定理)
规则$Q_n$收敛当且仅当

1. $\sup_n \sum_j |w_{n, j}| < \infty$，且
2. 对每个多项式$p$，有$Q_n p \to \int_0^1 p$。
:::

::: proof
法则$Q_n$是$C[0, 1]$上的线性泛函，且$|Q_n f| \le \sum_j |w_{n, j}| \, \lVert f \rVert_\infty$。设$f$是分段线性函数，满足$f(x_{n, j}) = \operatorname{sign} w_{n, j}$，并在$[0, x_{n, 0}]$和$[x_{n, m_n}, 1]$上为常数。则$\lVert f \rVert_\infty \le 1$且$Q_n f = \sum_j |w_{n, j}|$。所以$\lVert Q_n \rVert = \sum_j |w_{n, j}|$。由@thm:sw-weierstrass，多项式在$C[0, 1]$中稠密，再结合@thm:omap-banach-steinhaus、$Y = \mathbb{R}$和$T f = \int_0^1 f$，即得结论。
:::

::: lean prop:omap-quadrature
:::

若权重为正且$Q_n 1 = 1$，则$\sum_j |w_{n, j}| = Q_n 1 = 1$，条件1成立。高斯法则的权重为正，有$n$个节点的法法则对次数低于$2n$的多项式精确成立，如C1第6章所示。@exr:omap-polya-1933推出了它们收敛的结论。有$n + 1$个节点的闭牛顿-柯特斯法则使用等距节点$j/n$，并对次数不超过$n$的多项式精确成立。因此它满足条件2。它的权重由下一个算法给出。

::: algorithm alg:omap-weights (牛顿-柯茨权重)
1. 给定$n \ge 1$
2. 对每一个$j = 0, \dots, n$，用精确分数展开拉格朗日多项式$\ell_j(x) = \prod_{i \ne j} (n x - i)/(j - i)$。
3. 返回 $w_j = \int_0^1 \ell_j$，来自 $\int_0^1 x^k = 1/(k + 1)$
:::

```go file=examples/N7/baire/baire.go region=weights
w := make([]*big.Rat, n+1)
for j := 0; j <= n; j++ {
    // the coefficients of the Lagrange polynomial, lowest degree first
    p := []*big.Rat{big.NewRat(1, 1)}
    for i := 0; i <= n; i++ {
        if i == j {
            continue
        }
        // multiply by (x - i/n) / (j/n - i/n) = (n x - i) / (j - i)
        q := make([]*big.Rat, len(p)+1)
        for k := range q {
            q[k] = new(big.Rat)
        }
        d := big.NewRat(1, int64(j-i))
        for k, c := range p {
            t := new(big.Rat).Mul(c, d)
            q[k+1].Add(q[k+1], new(big.Rat).Mul(t, big.NewRat(int64(n), 1)))
            q[k].Sub(q[k], new(big.Rat).Mul(t, big.NewRat(int64(i), 1)))
        }
        p = q
    }
    // integrate over [0, 1]: x^k gives 1/(k + 1)
    w[j] = new(big.Rat)
    for k, c := range p {
        w[j].Add(w[j], new(big.Rat).Mul(c, big.NewRat(1, int64(k+1))))
    }
}
return w
```

对$n \le 12$，权重为负的情形恰好是$n = 8$和$n \ge 10$。有$9$个节点时，中间的权重是$-\frac{454}{2835}$，如@fig:omap-quadrature所示。和$\sum_j |w_j|$在$n = 8$时为$1.4512$，在$n = 10$时为$3.0648$，在$n = 12$时为$7.5317$，在$n = 16$时为$58.46$，在$n = 20$时为$544.18$，在$n = 24$时为$5626.4$。波利亚证明了：牛顿-柯特斯法则对某些连续函数$f$不收敛，尽管它们对越来越多的多项式精确成立[@polya1933]。由@prop:omap-quadrature，这意味着和$\sum_j |w_{n, j}|$无界，正如上面的数值所提示的那样。

::: figure fig:omap-quadrature {fig=n7-omap-quadrature width=0.95}
$[0, 1]$上有$9$个节点和$11$个节点的闭牛顿-柯特斯法则（实线）的权重，以及节点数相同的对应高斯法则（虚线）的权重。牛顿-柯特斯权重会变号，其绝对值不断增大。高斯权重为正。
:::

## 弱有界集合与双线性映射

该原理也适用于不是算子序列的族。赋范空间$X$中的集合$A$称为弱有界的，如果对每个$f \in X^*$都有$\sup_{x \in A} |f(x)| < \infty$。

::: proposition prop:omap-weakly-bounded (弱有界集是有界的)
设$X$为赋范空间。每个弱有界集$A \subseteq X$都是有界的。
:::

::: lean prop:omap-weakly-bounded
:::

@exr:omap-weakly-bounded要求你利用把$X$典范嵌入到$X^{**}$中的方法证明该命题。特别地，若序列$(x_n)$使得对每个$f \in X^*$，$f(x_n)$都收敛，则该序列有界。例如，$\ell^2$中的单位向量$e_n$对每个$f \in (\ell^2)^*$都满足$f(e_n) \to 0$，因为由@thm:hilb-riesz-frechet，对某个$y \in \ell^2$有$f(e_n) = \langle y, e_n \rangle = y_n$。正如命题所说，它们是有界的，但没有任何子列在范数意义下收敛，因为当$n \ne m$时，$\lVert e_n - e_m \rVert = \sqrt2$。

::: proposition prop:omap-bilinear (分别连续的双线性映射)
设$X$为巴拿赫空间，设$Y$和$Z$为赋范空间，设$b \colon X \times Y \to Z$为双线性映射。对每个$y$，$x \mapsto b(x, y)$有界；对每个$x$，$y \mapsto b(x, y)$有界。则存在常数$C$，使得$\lVert b(x, y) \rVert \le C \lVert x \rVert \lVert y \rVert$成立，且$b$连续。
:::

::: proof
对$\lVert y \rVert \le 1$，令$T_y x = b(x, y)$。对固定的$x$，对所有这样的$y$，$\lVert T_y x \rVert \le \lVert b(x, \cdot) \rVert$都成立。由@thm:baire-uniform-boundedness，$C = \sup_{\lVert y \rVert \le 1} \lVert T_y \rVert$是有限的。因此对$\lVert y \rVert \le 1$有$\lVert b(x, y) \rVert \le C \lVert x \rVert$，再通过缩放得到上界。然后当$(x, y) \to (x_0, y_0)$时，$b(x, y) - b(x_0, y_0) = b(x - x_0, y) + b(x_0, y - y_0)$趋于$0$。
:::

::: lean prop:omap-bilinear
:::

::: check chk:omap-banach-steinhaus
1. 在$\ell^2$上定义$T_n x = x_n e_1$。$T_n$是否强收敛？在范数意义下是否收敛？
2. 一组规则具有$Q_n 1 = 1$、$\sum_j |w_{n, j}| \le 3$和$Q_n$，对次数不超过$n$的多项式是精确的。它对每个连续的$f$都收敛吗？
3. $\ell^2$中的集合$\{ n e_n : n \ge 1 \}$是弱有界的吗？
:::
