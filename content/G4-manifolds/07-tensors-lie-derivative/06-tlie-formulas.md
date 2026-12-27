---
title: 李导数的公式
---

李导数的定义需要用到流，而流很难计算。本节给出一些规则，只用向量场$X$的导数和括号就能计算$\mathcal{L}_X$。最后介绍使李导数有用的性质：张量场沿流不变，当且仅当它的李导数为$0$。

## 乘积法则

::: proposition prop:tlie-product-rule (乘积法则) {lean="none: the statement uses the Lie derivative, which this library has not defined yet"}
设$X$是定义在$M$上的光滑向量场，设$f$是光滑函数，设$A$和$B$是光滑的协变张量场，其中$A$的阶为$k$。

1. $\mathcal{L}_X(fA) = (Xf) \, A + f \, \mathcal{L}_X A$.
2. $\mathcal{L}_X(A \otimes B) = (\mathcal{L}_X A) \otimes B + A \otimes (\mathcal{L}_X B)$.
3. 对于光滑向量场$Y_1, \dots, Y_k$，
$$ X\big( A(Y_1, \dots, Y_k) \big) = (\mathcal{L}_X A)(Y_1, \dots, Y_k) + \sum_{i=1}^k A(Y_1, \dots, [X, Y_i], \dots, Y_k) . $$ {#eq:tlie-lie-formula}
:::

::: proof
固定$p$。下面所有拉回都在$p$处取，$t$很小，并且它们关于$t$是光滑的。在每个有限维空间中，双线性或多重线性乘积的求导都遵循微积分中的乘积法则。

1. $(\theta_t^*(fA))_p = f(\theta_t(p)) \, (\theta_t^*A)_p$。由@eq:tlie-lie-function，在$t = 0$处的导数为$(Xf)(p) A_p + f(p) (\mathcal{L}_X A)_p$。
2. $(\theta_t^*(A \otimes B))_p = (\theta_t^*A)_p \otimes (\theta_t^*B)_p$，由@eq:tlie-pullback-tensor，且$\otimes$是双线性的。
3. 令$q = \theta_t(p)$。由$\theta_t^*Y_i$的定义，$d(\theta_t)_p \, (\theta_t^*Y_i)_p = Y_{i, q}$。因此
$$ A(Y_1, \dots, Y_k)(\theta_t(p)) = A_q\big( d(\theta_t)_p (\theta_t^*Y_1)_p, \dots \big) = (\theta_t^*A)_p\big( (\theta_t^*Y_1)_p, \dots, (\theta_t^*Y_k)_p \big) . $$
左边在$t = 0$处有导数$X_p(A(Y_1, \dots, Y_k))$。右边是关于$k + 1$个依赖于$t$的变量的多重线性函数。其导数为$(\mathcal{L}_X A)_p(Y_1, \dots, Y_k) + \sum_i A_p(\dots, (\mathcal{L}_X Y_i)_p, \dots)$。由@thm:tlie-lie-bracket可知，$\mathcal{L}_X Y_i = [X, Y_i]$。
:::

从右往左读，@eq:tlie-lie-formula只用括号就能计算$\mathcal{L}_X A$：
$$ (\mathcal{L}_X A)(Y_1, \dots, Y_k) = X\big( A(Y_1, \dots, Y_k) \big) - \sum_{i=1}^k A(Y_1, \dots, [X, Y_i], \dots, Y_k) . $$
$p$处的每个向量都是某个光滑向量场的取值，这可由@sec:tlie-tensor-bundles中的截断函数得到。因此这个公式确定了$(\mathcal{L}_X A)_p$，许多书把它作为定义。对余向量场，它写成$(\mathcal{L}_X \omega)(Y) = X(\omega(Y)) - \omega([X, Y])$。

::: proposition prop:tlie-lie-d (李导数与 d 可交换) {lean="none: the statement uses the Lie derivative, which this library has not defined yet"}
对于一个光滑函数$f$和一个光滑向量场$X$，有$\mathcal{L}_X(df) = d(\mathcal{L}_X f) = d(Xf)$。特别地，在一个坐标图中，有$\mathcal{L}_X(dx^i) = dX^i$。
:::

::: proof
对于每个光滑场$Y$，@eq:tlie-lie-formula给出
$$ (\mathcal{L}_X df)(Y) = X(df(Y)) - df([X, Y]) = X(Yf) - \big( X(Yf) - Y(Xf) \big) = Y(Xf) = d(Xf)(Y) . $$
所以$\mathcal{L}_X df$和$d(Xf)$在每个向量场上都一致，从而在每个向量上都一致。对于投影图上的$f = x^i$，有$Xx^i = X^i$。
:::

还有第二种证明。由@eq:tlie-pullback-rules，$\theta_t^*(df) = d(f \circ \theta_t)$，且在$0$处对$t$求导与在投影图中求导可交换。

乘积法则和@prop:tlie-lie-d再次给出公式@eq:tlie-lie-2-tensor，这次不需要展开流。记$A = \sum_{i, j} A_{ij} \, dx^i \otimes dx^j$。由第1项和第2项，
$$ \mathcal{L}_X A = \sum_{i, j} \Big( (XA_{ij}) \, dx^i \otimes dx^j + A_{ij} \, dX^i \otimes dx^j + A_{ij} \, dx^i \otimes dX^j \Big) . $$
代入$dX^i = \sum_k (\partial X^i/\partial x^k) \, dx^k$，合并$dx^k \otimes dx^l$的系数。结果是$XA_{kl} + \sum_i A_{il} \, \partial_k X^i + \sum_j A_{kj} \, \partial_l X^j$，这正是@eq:tlie-lie-2-tensor。

## 计算度量的李导数

公式和流给出计算$\mathcal{L}_X g$的两种方法，程序可以把它们作比较。

::: algorithm alg:tlie-lie-derivative (度量的李导数)
输入：投影图中度量$g_{ij}$的分量（作为$\mathbf{x}$的函数）和场$X$。还有一点$\mathbf{x}$，差分步长$h$，以及计算流的时间$t$和步数$m$。

1. 公式。用步长$h$的中心差分计算$\partial_k g_{ij}(\mathbf{x})$和$\partial_i X^k(\mathbf{x})$，再代入@eq:tlie-lie-2-tensor。
2. 流。对$s = t$和$s = -t$：用@alg:vff-flow取$m$步，计算$\theta_s(\mathbf{x})$和$\theta_s(\mathbf{x} \pm h\mathbf{e}_i)$；以$(\theta_s(\mathbf{x} + h\mathbf{e}_i) - \theta_s(\mathbf{x} - h\mathbf{e}_i))/(2h)$为列构成矩阵$J$；令$P_s = J^{\mathsf T} G(\theta_s(\mathbf{x})) J$。返回$(P_t - P_{-t})/(2t)$。

输出：$(\mathcal{L}_X g)(\mathbf{x})$的矩阵的两个近似。第一个的误差为$O(h^2)$，第二个的误差为$O(t^2 + h^2/t)$，其中包含流的误差。
:::

```go file=examples/G4/metric/metric.go region=lie
// partial returns the derivative of the function f along the i-th coordinate at x, by a central difference with the
// step h.
func partial(f func(x []float64) float64, x []float64, i int, h float64) float64 {
    xp := append([]float64(nil), x...)
    xm := append([]float64(nil), x...)
    xp[i] += h
    xm[i] -= h
    return (f(xp) - f(xm)) / (2 * h)
}

// LieFormula returns the matrix of L_X g at x from the formula
// (L_X g)_ij = X^k d_k g_ij + g_kj d_i X^k + g_ik d_j X^k,
// with the derivatives of g and X by central differences with the step h.
func LieFormula(g Metric, X flow.Field, x []float64, h float64) [][]float64 {
    n := len(x)
    G, V := g(x), X(x)
    dX := make([][]float64, n) // dX[k][i] = d_i X^k
    for k := 0; k < n; k++ {
        dX[k] = make([]float64, n)
        for i := 0; i < n; i++ {
            dX[k][i] = partial(func(y []float64) float64 { return X(y)[k] }, x, i, h)
        }
    }
    L := make([][]float64, n)
    for i := 0; i < n; i++ {
        L[i] = make([]float64, n)
        for j := 0; j < n; j++ {
            s := 0.0
            for k := 0; k < n; k++ {
                s += V[k] * partial(func(y []float64) float64 { return g(y)[i][j] }, x, k, h)
                s += G[k][j]*dX[k][i] + G[i][k]*dX[k][j]
            }
            L[i][j] = s
        }
    }
    return L
}

// Pullback returns the matrix of (theta_t^* g)_x = J^T g(theta_t(x)) J, where theta_t is the flow of X computed by
// flow.Flow with m steps and J is its Jacobian matrix at x by central differences with the step h.
func Pullback(g Metric, X flow.Field, x []float64, t, h float64, m int) [][]float64 {
    n := len(x)
    J := make([][]float64, n) // J[k][i] = d_i theta^k
    for k := range J {
        J[k] = make([]float64, n)
    }
    for i := 0; i < n; i++ {
        xp := append([]float64(nil), x...)
        xm := append([]float64(nil), x...)
        xp[i] += h
        xm[i] -= h
        p, q := flow.Flow(X, xp, t, m), flow.Flow(X, xm, t, m)
        for k := 0; k < n; k++ {
            J[k][i] = (p[k] - q[k]) / (2 * h)
        }
    }
    G := g(flow.Flow(X, x, t, m))
    P := make([][]float64, n)
    for i := 0; i < n; i++ {
        P[i] = make([]float64, n)
        for j := 0; j < n; j++ {
            s := 0.0
            for k := 0; k < n; k++ {
                for l := 0; l < n; l++ {
                    s += J[k][i] * G[k][l] * J[l][j]
                }
            }
            P[i][j] = s
        }
    }
    return P
}

// LieFlow returns the matrix of L_X g at x from the flow: the central difference
// (theta_t^* g - theta_{-t}^* g) / (2t), which differs from L_X g by O(t^2).
func LieFlow(g Metric, X flow.Field, x []float64, t, h float64, m int) [][]float64 {
    P, Q := Pullback(g, X, x, t, h, m), Pullback(g, X, x, -t, h, m)
    L := make([][]float64, len(x))
    for i := range L {
        L[i] = make([]float64, len(x))
        for j := range L {
            L[i][j] = (P[i][j] - Q[i][j]) / (2 * t)
        }
    }
    return L
}
```

第五章的包`examples/G4/flow`提供流。测试检查$S^2$在立体投影图中的旋转场$L_x$、$L_y$和$L_z$，它们分别是$uv \, \partial_u + \frac{1}{2}(1 - u^2 + v^2) \, \partial_v$、$\frac{1}{2}(v^2 - u^2 - 1) \, \partial_u - uv \, \partial_v$和$-v \, \partial_u + u \, \partial_v$。在$[-2, 2]^2$的网格上，$\mathcal{L}_X g$的最大元素用公式算约为$3 \times 10^{-10}$，用流算约为$2 \times 10^{-8}$，这里$X = L_x$。对缩放场，两者给出的@sec:tlie-lie-derivative值都是$8(1 - u^2 - v^2)/D^3$，在所给误差范围内。在旋转环面上，$\partial_u$给出$0$，$\partial_v$给出$\mathcal{L}_{\partial_v} g = -2b\sin v \, (a + b\cos v) \, du^2$。测试还显示了流方法的阶数：对$t = 0.1$、$0.05$和$0.025$，误差分别约为$0.13$、$0.034$和$0.0085$，因此按因子$4$下降。

## 不变张量场

李导数是$\theta_t^*A$在$t = 0$处的导数。流的群律给出了每一时刻的导数。

::: lemma lem:tlie-flow-derivative (沿流的导数) {lean="none: the statement uses the Lie derivative, which this library has not defined yet"}
设$A$是光滑协变张量场，$X$是光滑向量场，其流为$\theta \colon \mathcal{D} \to M$。对于$(t, p) \in \mathcal{D}$，
$$ \frac{d}{dt} (\theta_t^* A)_p = \big( \theta_t^* (\mathcal{L}_X A) \big)_p . $$ {#eq:tlie-flow-derivative}
:::

::: proof
设$q = \theta_t(p)$。当$s$很小时，由群律，$\theta_{t + s} = \theta_s \circ \theta_t$在$p$附近成立，因此$\theta_{t + s}^* = \theta_t^* \theta_s^*$，并且
$$ (\theta_{t + s}^* A)_p(v_1, \dots, v_k) = (\theta_s^* A)_q\big( d(\theta_t)_p v_1, \dots, d(\theta_t)_p v_k \big) . $$
从$T^k(T_q^*M)$到$T^k(T_p^*M)$的映射$B \mapsto B(d(\theta_t)_p \, \cdot, \dots)$是线性的，不依赖于$s$。因此，在$0$处对$s$求导得到$(\mathcal{L}_X A)_q(d(\theta_t)_p v_1, \dots) = (\theta_t^*(\mathcal{L}_X A))_p(v_1, \dots, v_k)$。
:::

张量场$A$在$X$的流下不变，是指对所有$t$，在$\theta_t$的定义域上都有$\theta_t^* A = A$。

::: theorem thm:tlie-invariance (不变张量场) {lean="none: the statement uses the Lie derivative, which this library has not defined yet"}
设$X$是光滑向量场，$A$是$M$上的光滑协变张量场。那么$A$在$X$的流下不变，当且仅当$\mathcal{L}_X A = 0$。
:::

::: proof
若对所有$t$都有$\theta_t^*A = A$，则在$t = 0$处的导数为$0$。反之，设$\mathcal{L}_X A = 0$，并固定$p$。使$(t, p) \in \mathcal{D}$成立的$t$构成一个包含$0$的开区间$J$。由@eq:tlie-flow-derivative可知，向量空间$T^k(T_p^*M)$中的曲线$t \mapsto (\theta_t^* A)_p$在$J$上的导数为$0$。因此它是常数，且$(\theta_t^* A)_p = (\theta_0^* A)_p = A_p$。
:::

同样的证明也适用于向量场，只需把$\mathcal{L}_X Y = [X, Y]$换掉。场$Y$在$X$的流下不变，当且仅当$[X, Y] = 0$，这就是@thm:vff-commuting-flows的另一种形式。对函数来说，定理说明：函数$f$沿$X$的积分曲线不变，当且仅当$Xf = 0$。对度量$g$来说，它说明：流由等距变换组成，当且仅当$\mathcal{L}_X g = 0$。这些场是下一节的主题。

::: check chk:tlie-formulas
1. 使用乘积法则计算旋转场 $X = -y \, \partial_x + x \, \partial_y$ 在 $\mathbb{R}^2$ 上的 $\mathcal{L}_X(x \, dy)$。
2. 设 $Xf = 0$。证明 $\mathcal{L}_X(df) = 0$。逆命题成立吗？
3. 用@eq:tlie-lie-2-tensor计算$\mathbb{R}^2$上$X = x \, \partial_x$的$\mathcal{L}_X(dx^2 + dy^2)$。$X$的流由等距变换组成吗？
:::
