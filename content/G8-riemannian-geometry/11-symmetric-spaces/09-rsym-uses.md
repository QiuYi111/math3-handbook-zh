---
title: 用途与计算
---

空间$\mathcal{P}_n^1$是哈达玛流形，$\mathrm{SL}(n, \mathbb{R})$作用在其上。因此，关于哈达玛流形的结论可以给出关于矩阵的结论。

## 最大紧子群

::: corollary cor:rsym-maximal-compact (矩阵的紧致群)
设$n \ge 2$，并设$C \subseteq \mathrm{SL}(n, \mathbb{R})$是紧子群。存在$h \in \mathrm{SL}(n, \mathbb{R})$使得$h^{-1}Ch \subseteq \mathrm{SO}(n)$。$\mathrm{SL}(n, \mathbb{R})$的紧子群都不真包含$\mathrm{SO}(n)$。
:::

::: proof
群$C$通过等距变换$A \mapsto gAg^{\mathsf{T}}$作用在$\mathcal{P}_n^1$上。由@thm:chad-cartan-fixed-point，存在$P \in \mathcal{P}_n^1$使得对所有$g \in C$都有$gPg^{\mathsf{T}} = P$。令$h = P^{1/2}$，则$\det h = 1$。对$k = h^{-1}gh$，得到$kk^{\mathsf{T}} = h^{-1}gPg^{\mathsf{T}}h^{-1} = 1$。

现在设 $\mathrm{SO}(n) \subseteq C$。则 $kPk^{-1} = P$对所有 $k \in \mathrm{SO}(n)$成立。因此，$P$的每个特征子空间在所有旋转下保持不变，且 $P$是 $1$的倍数。由于 $\det P = 1$，有 $P = 1$。所以 $gg^{\mathsf{T}} = 1$对所有 $g \in C$成立。
:::

第一部分也可由内积在$C$上的平均值得出。几何证明在每一种非紧型对称空间中都成立。

## 质心

数的平均数是使到各点距离平方之和取最小值的点。这在每个度量空间中都有意义。

::: definition def:rsym-mean (质心)
设$H$是哈达玛流形，$a_1, \dots, a_m \in H$，并设$w_i > 0$满足$\sum w_i = 1$。点$a_i$以权重$w_i$的**黎曼质心**是函数$f(x) = \frac{1}{2} \sum_i w_i \, d(x, a_i)^2$的最小点。
:::

::: proposition prop:rsym-mean (存在性与误差)
1. 函数$f$恰好有一个最小点$c$。它是$\operatorname{grad} f(x) = -\sum_i w_i \exp_x^{-1}(a_i)$的唯一零点。
2. 对所有$x \in H$，$d(x, c) \le |\operatorname{grad} f(x)|$。
3. 对于$H$的每一个等距变换$\varphi$，点$\varphi(a_i)$的质心是$\varphi(c)$。
:::

::: proof
由@prop:chad-convex，$f$是光滑的且$\operatorname{Hess} f \ge g$。梯度公式是第一变分@thm:rgeo-first-variation。由于当$d(x, a_1) \to \infty$时$f(x) \to \infty$，且闭球是紧的，最小点$c$存在，并且$\operatorname{grad} f(c) = 0$。设$c$是梯度的任一零点，且$x \ne c$。设$\gamma \colon [0, 1] \to H$是从$c$到$x$的测地线，长度为$L$。则$h = f \circ \gamma$满足$h'' \ge L^2$和$h'(0) = 0$，所以
$$ L^2 \le h'(1) = \langle \operatorname{grad} f(x), \gamma'(1) \rangle \le |\operatorname{grad} f(x)| \, L . $$
这是 2，说明不存在第二个零点。第3部分成立，因为$\varphi$保持$d$。
:::

这个点一般不是第8.5节中最小球的中心：在$\mathbb{R}$中，对$0, \frac{1}{4}, 1$，这些点是$\frac{5}{12}$和$\frac{1}{2}$。

在$\mathcal{P}_n$中，将切向量$V$在$X$处表示为$S = X^{-1/2}VX^{-1/2}$。然后$|V|_X^2 = \operatorname{tr} S^2$，且由@thm:rsym-spd可知，$\exp_X^{-1}(A)$变为$\log(X^{-1/2}AX^{-1/2})$。因此，$A_1, \dots, A_m$的质心$X$是该方程的解。
$$ \sum_{i=1}^m w_i \log \big( X^{-1/2} A_i X^{-1/2} \big) = 0 . $$ {#eq:rsym-karcher}
迹等于$\log\det X = \sum w_i \log\det A_i$。对于算术平均数，行列式可能大得多。

::: example ex:rsym-means (有公式的平均值)
对于权重相等的两个矩阵，质心是测地线的中点$\gamma(\frac{1}{2})$。对$1$和$\operatorname{diag}(4, 9)$，它是$\operatorname{diag}(2, 3)$，而算术平均是$\operatorname{diag}(2.5, 5)$。若所有$A_i$彼此可交换，则$X = \exp(\sum w_i \log A_i)$满足@eq:rsym-karcher。在共同特征基下，它是特征值的几何平均。
:::

## 计算

::: algorithm alg:rsym-spd (距离与测地线)
输入：$A, B \in \mathcal{P}_n$ 和 $t \in \mathbb{R}$。

1. 由特征值及矩阵$A$的一个正交特征基计算$A^{\pm 1/2}$。
2. 同样地，计算 $S = \log(A^{-1/2}BA^{-1/2})$。
3. 退还 $d(A, B) = (\operatorname{tr} S^2)^{1/2}$ 和 $\gamma(t) = A^{1/2}e^{tS}A^{1/2}$。
:::

```go file=examples/G8/symmetric/symmetric.go region=spd
// Fn returns f(A) for a symmetric matrix A: it applies f to the eigenvalues.
func Fn(A Mat, f func(float64) float64) Mat {
    x, U := Eigen(A)
    for i := range x {
        x[i] = f(x[i])
    }
    return Mul(U, Diag(x...), U.T())
}

func invRoot(x float64) float64 { return 1 / math.Sqrt(x) }

// Log returns S = log(A^(-1/2) B A^(-1/2)), the velocity at A of the geodesic [0, 1] from A to B.
func Log(A, B Mat) Mat {
    r := Fn(A, invRoot)
    return Fn(Mul(r, B, r), math.Log)
}

// Exp returns the end A^(1/2) exp(S) A^(1/2) of the geodesic [0, 1] from A with the velocity S.
func Exp(A, S Mat) Mat {
    r := Fn(A, math.Sqrt)
    return Mul(r, Fn(S, math.Exp), r)
}

// Dist returns the distance from A to B.
func Dist(A, B Mat) float64 { return Norm(Log(A, B)) }

// Geodesic returns the point at the time t of the geodesic from A at the time 0 to B at the time 1.
func Geodesic(A, B Mat, t float64) Mat {
    return Exp(A, Fn(Log(A, B), func(x float64) float64 { return t * x }))
}
```

::: algorithm alg:rsym-mean (质心)
输入：$A_1, \dots, A_m \in \mathcal{P}_n$，权重$w_i$，初值$X$，误差$\varepsilon > 0$，以及最大步数。

1. 计算 $S = \sum w_i \log(X^{-1/2}A_iX^{-1/2})$ 和 $r = (\operatorname{tr} S^2)^{1/2}$。
2. 若$r \le \varepsilon$，或已达到最大步数，则返回$X$和$r$。
3. 将$X$替换为$X^{1/2}e^SX^{1/2}$，然后转到步骤1。
:::

```go file=examples/G8/symmetric/symmetric.go region=mean
// Pull returns the sum of w_i Log(X, A_i). This is minus the gradient at X of the function whose least point is the mean.
func Pull(X Mat, A []Mat, w []float64) Mat {
    S := Zero(len(X))
    for i := range A {
        S = Add(S, w[i], Log(X, A[i]))
    }
    return S
}

// Mean goes from X in the direction Pull, until this vector has length at most eps, or for at most limit steps. It returns
// the last point, the length there, which bounds the distance to the mean, and the number of steps.
func Mean(X Mat, A []Mat, w []float64, eps float64, limit int) (Mat, float64, int) {
    for n := 0; ; n++ {
        S := Pull(X, A, w)
        if r := Norm(S); r <= eps || n == limit {
            return X, r, n
        }
        X = Exp(X, S)
    }
}
```

由@prop:rsym-mean可知，返回的$r$是距离质心的已证明上界，无论步骤如何进行。我们不证明$r$趋近于$0$。对于@fig:rsym-mean的矩阵，程序对$\varepsilon = 10^{-10}$需执行$13$步，从$A_1$开始。@exr:rsym-newton利用$f$的海森矩阵，并且需要更少的步数。

::: figure fig:rsym-mean {fig=g8-rsym-mean width=0.95}
五个正定矩阵作为椭圆（浅色），共用一个中心，以及它们等权重的均值。(a) 质心。其椭圆的面积为$0.884\pi$，是五个面积的几何均值。(b) 算术平均，面积为$1.327\pi$。
:::

::: check chk:rsym-uses
1. $\mathrm{O}(n)$是$\mathrm{GL}(n, \mathbb{R})$的一个极大紧子群吗？
2. @prop:rsym-mean的第一部分在$S^1$中对两个反向点是否成立？
3. 求质量相等的$1$、$1$和$\operatorname{diag}(8, 27)$的质心。
:::
