---
title: 计算曲率
---

## 第二个结构方程

::: theorem thm:rcur-cartan-second (第二结构方程)
设$(e_i)$为正交标架，其对偶形式为$\theta^i$，联络形式为$\omega^i_j$。这些形式
$$ \Omega^i_j = d\omega^i_j + \omega^i_k \wedge \omega^k_j $$ {#eq:rcur-cartan-second}
满足 $\Omega^i_j(X, Y) = \langle R(X, Y) e_j, e_i \rangle$、$\Omega^i_j = -\Omega^j_i$ 和 $\Omega^i_j \wedge \theta^j = 0$。特别地，$K(e_i, e_j) = \Omega^i_j(e_i, e_j)$ 对于 $i \ne j$ 成立。
:::

::: proof
第一个命题是@thm:lcc-structure关于$\nabla$在$TM$成立，第二个命题是@prop:rcur-symmetries的第一部分。$d\theta = -\omega \wedge \theta$的导数是
$$ 0 = -d\omega \wedge \theta + \omega \wedge d\theta = -d\omega \wedge \theta - \omega \wedge \omega \wedge \theta = -\Omega \wedge \theta . $$
将$X = e_i$和$Y = e_j$代入第一个命题可得$K(e_i, e_j)$。
:::

方程$\Omega \wedge \theta = 0$是第一个 Bianchi 恒等式。方法是：选一个标架，从第一个结构方程（@thm:lcc-cartan-first）求出$\omega$，然后求导。

## 扭曲积

::: proposition prop:rcur-warped (扭曲积的曲率)
设$g = dr^2 + f(r)^2 g_N$在$I \times N$上，其中$f > 0$和$N$的维数为$n - 1$。对于与$N$相切的正交向量$X, Y$
$$ K(\partial_r, X) = -\frac{f''}{f} , \qquad K(X, Y) = \frac{K_N - f'^2}{f^2} , $$ {#eq:rcur-warped}
其中$K_N$是$X, Y$在$(N, g_N)$中的平面曲率。此外$\operatorname{Ric}(\partial_r, X) = 0$和
$$ \operatorname{Ric}(\partial_r, \partial_r) = -(n-1) \frac{f''}{f} , \qquad \operatorname{Ric} = \operatorname{Ric}_N - \big( f f'' + (n-2) f'^2 \big) g_N \quad \text{on } TN . $$ {#eq:rcur-warped-ricci}
:::

::: proof
设$\hat{\theta}^i$为$N$上的一组正交归一 $1$-形式，联络形式为$\hat{\omega}^i_j$，曲率形式为$\hat{\Omega}^i_j$。令$\theta^0 = dr$，$\theta^i = f \, \hat{\theta}^i$。那么$d\theta^i = f' \, dr \wedge \hat{\theta}^i - \hat{\omega}^i_j \wedge \theta^j$。所以第一个结构方程成立，其中
$$ \omega^i_0 = f' \, \hat{\theta}^i = -\omega^0_i , \qquad \omega^i_j = \hat{\omega}^i_j . $$
现在 @eq:rcur-cartan-second 给出
$$ \Omega^i_0 = f'' \, dr \wedge \hat{\theta}^i + f' \big( d\hat{\theta}^i + \hat{\omega}^i_j \wedge \hat{\theta}^j \big) = -\frac{f''}{f} \, \theta^i \wedge \theta^0 , \qquad \Omega^i_j = \hat{\Omega}^i_j - f'^2 \, \hat{\theta}^i \wedge \hat{\theta}^j . $$
在标架上求这些形式的值。对于$g$，长度为$1$的向量是$g_N$中长度为$1$的向量的$\frac{1}{f}$倍，所以$\hat{\Omega}^i_j(e_i, e_j) = K_N / f^2$。对于$\operatorname{Ric}$，取和@eq:rcur-averages。形式$\Omega^i_j$中没有含$\theta^0$的项，所以$\operatorname{Ric}(\partial_r, e_j) = \sum_i \Omega^i_j(e_i, \partial_r) = 0$。
:::

对于$N = S^{n-1}$，函数$f = \sin r$、$r$和$\sinh r$分别给出$K = 1$、$0$和$-1$，适用于两种平面情况，如@ex:rcur-models所示。

::: example ex:rcur-tanh (一个末端像圆柱的立体)
设$f = \tanh r$和$N = S^2$。那么$g$是$\mathbb{R}^3$上的光滑度量，因为$f$是奇函数，且$f'(0) = 1$（第1.3节）。令$s = 1/\cosh r$，则$f' = s^2$和$f'' = -2 s^2 \tanh r$。因此$K(\partial_r, X) = 2 s^2$和$K(X, Y) = (1 - s^4)/\tanh^2 r = 1 + s^2$。在$r = 0$处，两者都等于$2$。当$r \to \infty$时，它们分别趋于$0$和$1$，即$S^2 \times \mathbb{R}$（@fig:rcur-warped）。
:::

::: figure fig:rcur-warped {fig=g8-rcur-warped width=1.0}
@ex:rcur-tanh的度量$dr^2 + \tanh^2 r \, ds^2$。（a）轮廓$f = \tanh r$，以及$\mathbb{R}^3$和$S^3$的轮廓$r$和$\sin r$（虚线）。（b）包含$\partial_r$的平面的曲率$-f''/f$，以及与球面相切的平面的曲率$(1 - f'^2)/f^2$。
:::

## 一个共形变换

::: proposition prop:rcur-conformal (共形变换)
设$g' = e^{2u} g$，并设$B = -\operatorname{Hess} u + du \otimes du - \frac{1}{2} |du|^2 g$。那么作为$4$-线性形式，
$$ R' = e^{2u} ( R + B \odot g ) . $$ {#eq:rcur-conformal}
所以如果$X, Y$对于$g$是正交归一的，那么它们张成的平面具有$K' = e^{-2u} \big( K + B(X, X) + B(Y, Y) \big)$。对于$n = 2$来说，这是$K' = e^{-2u} (K - \Delta u)$。对于$n \ge 3$，韦伊形式满足$W' = e^{2u} W$。
:::

::: proof
设$G = \operatorname{grad} u$，$A(Y, Z) = (Yu) Z + (Zu) Y - \langle Y, Z \rangle G$。则由@eq:lcc-conformal得$\nabla' = \nabla + A$。取向量场，使其$X, Y$可交换，且在$p$处满足$\nabla X = \nabla Y = \nabla Z = 0$。在$p$处
$$ R'(X, Y)Z - R(X, Y) Z = (\nabla_X A)(Y, Z) - (\nabla_Y A)(X, Z) + A(X, A(Y, Z)) - A(Y, A(X, Z)) . $$
我们与$W$配对。设$h = \operatorname{Hess} u$。在前两项中$h(X, Y) Z$相消，剩余的是
$$ h(X, Z) \langle Y, W \rangle - h(Y, Z) \langle X, W \rangle - \langle Y, Z \rangle h(X, W) + \langle X, Z \rangle h(Y, W) = -(h \odot g)(X, Y, Z, W) . $$
在最后两项中出现$A(Y, Z) u = 2 (Yu)(Zu) - \langle Y, Z \rangle |G|^2$。在$X, Y$中对称的项相互抵消。剩下的部分与$W$配对，得到$\big( du \otimes du - \frac{1}{2} |du|^2 g \big) \odot g$，因为它是
$$ (Yu)(Zu) X - (Xu)(Zu) Y + \big( (Xu) \langle Y, Z \rangle - (Yu) \langle X, Z \rangle \big) G - |G|^2 \big( \langle Y, Z \rangle X - \langle X, Z \rangle Y \big) . $$
@eq:rcur-conformal中的因子$e^{2u}$来自$\langle \cdot, W \rangle' = e^{2u} \langle \cdot, W \rangle$。

对$K'$，用$R'(X, Y, Y, X)$除以$e^{4u}$。对$n = 2$，和$B(X, X) + B(Y, Y)$是$-\Delta u + |du|^2 - |du|^2$。对$n \ge 3$，写出$R = P \odot g + W$。于是$R' = (P + B) \odot g' + e^{2u} W$，最后的形式的里奇形式是$0$。由@prop:rcur-decomposition中的唯一性，它是$W'$。
:::

一个维度为$n \ge 4$且具有$W \ne 0$的度量，不存在使得$g_{ij} = e^{2u} \delta_{ij}$成立的坐标系。

::: example ex:rcur-half-space (半空间)
在$x_n > 0$上，设$g$为平直度量且$u = -\log x_n$。则$\operatorname{Hess} u = du \otimes du = x_n^{-2} dx_n^2$和$|du|^2 = x_n^{-2}$。因此$B = -\frac{1}{2} x_n^{-2} g = -\frac{1}{2} g'$和$R' = -\frac{1}{2} \, g' \odot g'$。这是常曲率$-1$。
:::

## 一个程序

一个阶数为$2$的喷流包含了函数在某一点处的一阶和二阶导数值。乘积法则说明了如何对喷流进行乘法运算。若将公式$g_{ij}$作用于坐标变量的喷流上，则可得到公式@eq:rcur-chart中的所有导数，误差仅来自舍入。

::: algorithm alg:rcur-riemann (度量的曲率张量)
输入：阶数为$2$的喷流上的度量$g$，以及一点$x$。

1. 在坐标$x^1, \dots, x^n$的喷流处求值$g$。
2. 计算矩阵值的逆矩阵 $(g^{mp})$。
3. 返回数值@eq:rcur-chart，导数从喷流中读取。
:::

```go file=examples/G8/curvature/curvature.go region=riemann

// Riemann returns the metric h at the point x, its inverse, and the tensor R[i][j][k][l] = <R(d_i, d_j)d_k, d_l>.
func Riemann(g Metric, x []float64) (h, inv [][]float64, R [][][][]float64) {
    n, a := len(x), g(Vars(x))
    h = values(a)
    inv = inverse(h)
    // low is <nabla_{d_i} d_j, d_l>, the Christoffel symbol with the upper index lowered
    low := func(l, i, j int) float64 { return (a[j][l].D[i] + a[i][l].D[j] - a[i][j].D[l]) / 2 }
    R = tensor(n)
    each(n, func(i, j, k, l int) {
        s := (a[j][l].H[i][k] + a[i][k].H[j][l] - a[j][k].H[i][l] - a[i][l].H[j][k]) / 2
        for m := range n {
            for p := range n {
                s += inv[m][p] * (low(m, i, k)*low(p, j, l) - low(m, j, k)*low(p, i, l))
            }
        }
        R[i][j][k][l] = s
    })
    return h, inv, R
}
```

测试中，在$4$维的$20$个随机度量上，@prop:rcur-symmetries中的对称性在$2 \cdot 10^{-16}$的误差内成立。三个模型分别给出$1$、$0$和$-1$，误差在$10^{-10}$以内；@prop:rcur-warped和@prop:rcur-conformal与直接计算的结果一致。

::: check chk:rcur-computing
1. 对于哪些$f > 0$，在$I \times S^{n-1}$上的$dr^2 + f(r)^2 ds^2$对所有$X$都有$K(\partial_r, X) = 0$？
2. 计算$e^{2u}(dx^2 + dy^2)$的曲率，使用$u = x^2 + y^2$。
3. 为什么$S^2 \times S^2$没有包含$g_{ij} = e^{2u} \delta_{ij}$的图表？
:::
