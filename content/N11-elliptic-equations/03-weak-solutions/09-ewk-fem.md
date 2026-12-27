---
title: 有限元
---

## 网格上的函数

弱解由无穷多个方程$a(u, v) = \ell(v)$定义。Galerkin 的想法是用有限个方程。设$V \subset H_0^1(U)$为有限维空间，求$u_V \in V$，使得对所有$v \in V$都有$a(u_V, v) = \ell(v)$。如果$a$在$H_0^1(U)$上是强制的，那么由@prop:hilb-galerkin可知该问题恰有一个解，而且这个解几乎和$V$中的最佳选择一样好。接下来要选择$V$，使这些方程容易写出，也容易求解。

设$U \subset \mathbb{R}^2$为一个利普希茨域。$\mathcal{T}$是$U$的一个三角剖分，即一组闭合三角形的有限集合，其并集为$\bar U$。两个不同的三角形要么没有公共部分，要么仅共享一个顶点，要么仅共享一条边。它的网格大小$h$是所有三角形中最长的一条边。设$V_\mathcal{T}$为定义在$\bar U$上的连续函数集合，这些函数在每个三角形上是线性的，并且在$\partial U$上满足$0$。这样的函数是利普希茨函数，因此$V_\mathcal{T} \subset H_0^1(U)$由@prop:esb-zero-boundary得出。$V_\mathcal{T}$中的函数由其在$U$中顶点处的取值唯一确定。基函数$\varphi_i$在顶点$p_i$处为$1$，在其余所有顶点处为$0$。

用这样的空间做 Galerkin 方法，就是**有限元法**。取$u_\mathcal{T} = \sum_j z_j \varphi_j$时，这些方程构成线性方程组
$$ \sum_j a(\varphi_j, \varphi_i) \, z_j = \ell(\varphi_i) , $$ {#eq:ewk-system}
对$U$中的每个顶点有一个方程$p_i$。数$a(\varphi_j, \varphi_i)$是$0$，除非$p_i$和$p_j$属于同一个三角形。因此，矩阵的每行只有少数几个非零项（@fig:ewk-fem）。

::: figure fig:ewk-fem {fig=n11-ewk-fem width=0.95}
(a) 单位正方形的网格，其中$h = \frac{\sqrt 2}{8}$。一个顶点周围的六个三角形带有它的基函数。(b) 该基函数呈现为帐篷状。(c) $-\Delta u = 1$在$m = 4, 8, 16, 32, 64$时误差$\lVert \nabla (u - u_\mathcal{T}) \rVert$随网格步长$\frac1m$的变化，采用对数坐标。直线的斜率为$1$。
:::

## 误差

对于误差，我们将$u$与在顶点处取值相同的函数$I u \in V_\mathcal{T}$进行比较。在平面上的利普希茨区域中，由@thm:esm-embedding，$H^2$中的函数在闭包上连续，因此$Iu$是有定义的。

::: lemma lem:ewk-interpolation-error (线性插值的误差)
设$K$为一个开三角形，最长边为$h$，所有角至少为$\theta_0 > 0$。对于$u \in H^2(K)$，设$Iu$为在三个顶点处与$u$取相同值的线性函数。则
$$ \lVert \nabla (u - Iu) \rVert_{L^2(K)} \le C h \, \lVert D^2 u \rVert_{L^2(K)} , $$ {#eq:ewk-interpolation}
其中$C$仅依赖于$\theta_0$。
:::

::: proof
*一个三角形。* 设$\hat K$的顶点为$(0, 0)$、$(1, 0)$、$(0, 1)$，并设$w \in H^2(\hat K)$。存在一个次数至多为$1$的多项式$p$，使得$w - p$、$\partial_1 (w - p)$和$\partial_2 (w - p)$的平均值都为$0$。先把@thm:esm-poincare-wirtinger应用于导数，再应用于$w - p$。我们得到$\lVert w - p \rVert_{H^2(\hat K)} \le C \lVert D^2 w \rVert_{L^2(\hat K)}$。映射$I$不改变$p$，而由@thm:esm-embedding知$\lVert \nabla I g \rVert_{L^2(\hat K)} \le C \max |g| \le C' \lVert g \rVert_{H^2(\hat K)}$。对于$g = w - p$，我们有$w - Iw = g - Ig$，所以
$$ \lVert \nabla (w - Iw) \rVert_{L^2(\hat K)} \le C_0 \lVert D^2 w \rVert_{L^2(\hat K)} . $$ {#eq:ewk-reference}

*所有三角形。* 设$x = P y + p_0$将$\hat K$映射到$K$，其中$p_0$是$K$最长边的一个端点。矩阵$P$的各列是$K$的两条边，因此按算子范数有$|P| \le \sqrt 2 \, h$。由正弦定理，$K$的每条边至少为$h \sin \theta_0$。因此，最长边上的高至少为$h \sin^2 \theta_0$，且$|\det P| = 2 |K| \ge h^2 \sin^2 \theta_0$。对于两行两列的矩阵，$|P^{-1}| = \frac{|P|}{|\det P|}$。由此得$|P^{-1}| \le \frac{\sqrt 2}{h \sin^2 \theta_0}$。

设$w(y) = u(Py + p_0)$。则在对应点处有$|\nabla u| \le |P^{-1}| \, |\nabla w|$和$|D^2 w| \le |P|^2 \, |D^2 u|$，且插值与映射可交换。积分中的因子$|\det P|$相互抵消。因此，由@eq:ewk-reference得到@eq:ewk-interpolation，其中$C_0 |P^{-1}| |P|^2 \le \frac{2\sqrt 2 \, C_0}{\sin^2 \theta_0} \, h$。
:::

::: theorem thm:ewk-fem (有限元法的误差)
设$U \subset \mathbb{R}^2$为一个多边形，它是利普希茨区域；设$\mathcal{T}$为一个三角剖分，网格大小为$h$，且所有角至少为$\theta_0$。设$A$满足@eq:ewk-elliptic和$\ell \in H^{-1}(U)$，并设$u \in H_0^1(U)$为问题$-\operatorname{div}(A \nabla u) = \ell$的弱解，其中$u_\mathcal{T} \in V_\mathcal{T}$为近似。

1. 对所有$v \in V_\mathcal{T}$，有$\lVert \nabla (u - u_\mathcal{T}) \rVert \le \frac{a_1}{a_0} \lVert \nabla (u - v) \rVert$。
2. 若$u \in H^2(U)$，则$\lVert \nabla (u - u_\mathcal{T}) \rVert \le C \, \frac{a_1}{a_0} \, h \, \lVert D^2 u \rVert$，其中$C$仅依赖于$\theta_0$。
3. 对每一个$u \in H_0^1(U)$，若$h \to 0$且$\theta_0$保持不变，则误差趋于$0$。
:::

::: proof
*第一部分。* 在$H_0^1(U)$中，取内积$D$，该形式具有界$a_1$和$a_0$。因此这是@prop:hilb-galerkin的第3部分。

*第二部分。* 函数$Iu$属于$V_\mathcal{T}$，因为$u$在$\bar U$上连续，而$0$在$\partial U$上连续（@thm:esb-trace-kernel）。对@eq:ewk-interpolation取平方，并对所有三角形求和。然后取$v = Iu$应用第一部分。

*第三部分。* 设$\varepsilon > 0$，并设$\varphi \in C_c^\infty(U)$满足$\lVert \nabla (u - \varphi) \rVert \le \varepsilon$。当$h$足够小时，也有$\lVert \nabla (\varphi - I\varphi) \rVert \le C h \lVert D^2 \varphi \rVert \le \varepsilon$。由第一部分，误差至多为$2\varepsilon \, \frac{a_1}{a_0}$。
:::

第2部分需要$u \in H^2(U)$。第4章证明了在凸多边形中，当$-\Delta u = f \in L^2(U)$时该结论成立，并说明在角度大于$\pi$的角点处该结论不成立。对于不连续系数，该结论一般也不成立。如果网格沿着跳跃处划分，并且$u$在每一部分上属于$H^2$，则阶数$h$仍然保持，因为第2部分的证明对每个三角形都适用。

## 一个程序

在单位正方形上采用均匀网格，每方向划分$m$步时，每个小方格被一条对角线分割。该程序将网格存储为顶点列表和三角形列表，因此适用于任意多边形。

::: algorithm alg:ewk-fem (线性有限元)
输入：一个三角剖分，以及一个函数$f$。输出：方程$-\Delta u = f$在边界$\partial U$上满足$u = 0$的近似解在顶点处的值。对每个三角形，计算其面积及三个基函数的梯度。矩阵@eq:ewk-system与向量的乘积可写成对所有三角形的求和，因此矩阵从不存储。用边的中点计算积分$\int f \varphi_i$。用共轭梯度法求解方程组。
:::

```go file=examples/N11/fem/fem.go region=element
// Element returns the area of a triangle and the gradients of the three linear
// functions that are 1 at one vertex and 0 at the other two.
func (m Mesh) Element(t [3]int) (float64, [3][2]float64) {
    var g [3][2]float64
    p, q, r := m.P[t[0]], m.P[t[1]], m.P[t[2]]
    det := (q[0]-p[0])*(r[1]-p[1]) - (q[1]-p[1])*(r[0]-p[0])
    for i := range g {
        q, r := m.P[t[(i+1)%3]], m.P[t[(i+2)%3]]
        g[i] = [2]float64{(q[1] - r[1]) / det, (r[0] - q[0]) / det}
    }
    return math.Abs(det) / 2, g
}

// Apply returns the vector of the numbers D(u, v), where v runs through the
// basis functions. At the fixed vertices it returns 0.
func (m Mesh) Apply(u []float64) []float64 {
    w := make([]float64, len(u))
    for _, t := range m.T {
        area, g := m.Element(t)
        var s [2]float64 // the gradient of u on this triangle
        for i := range t {
            s[0] += u[t[i]] * g[i][0]
            s[1] += u[t[i]] * g[i][1]
        }
        for i := range t {
            if !m.Fixed[t[i]] {
                w[t[i]] += area * (s[0]*g[i][0] + s[1]*g[i][1])
            }
        }
    }
    return w
}
```

```go file=examples/N11/fem/fem.go region=solve
// Solve returns the values at the vertices of the solution of -Laplace u = f by
// the method of conjugate gradients.
func (m Mesh) Solve(f func(x, y float64) float64) []float64 {
    r := m.Load(f)
    u, d := make([]float64, len(r)), append([]float64{}, r...)
    rr := dot(r, r)
    for stop := 1e-24 * rr; rr > stop; {
        w := m.Apply(d)
        alpha := rr / dot(d, w)
        for i := range u {
            u[i] += alpha * d[i]
            r[i] -= alpha * w[i]
        }
        old := rr
        rr = dot(r, r)
        for i := range d {
            d[i] = r[i] + rr/old*d[i]
        }
    }
    return u
}
```

::: example ex:ewk-square (单位正方形，取$f = 1$)
在单位正方形中，$-\Delta u = 1$，边界上$u = 0$时，双正弦级数给出$u(\frac12, \frac12) = 0.07367$和$\lVert \nabla u \rVert^2 = \int_U u \, dx = 0.035144$。误差与$V_\mathcal{T}$正交，因此$\lVert \nabla (u - u_\mathcal{T}) \rVert^2 = \lVert \nabla u \rVert^2 - \lVert \nabla u_\mathcal{T} \rVert^2$。程序给出：

| $m$ | 中心处的值 | 误差$\lVert \nabla (u - u_\mathcal{T}) \rVert$ | 比值 |
| --- | --- | --- | --- |
| $4$ | $0.07031$ | $0.0796$ | |
| $8$ | $0.07278$ | $0.0415$ | $1.92$ |
| $16$ | $0.07345$ | $0.0210$ | $1.97$ |
| $32$ | $0.07361$ | $0.0105$ | $1.99$ |
| $64$ | $0.07366$ | $0.0053$ | $2.00$ |

能量范数中的误差随$h$减半而减半，与@thm:ewk-fem的第2部分相符。中心处的值更好：其误差每步约下降为原来的 1/$4$。第4章解释了$L^2$中的二阶收敛。
:::

::: pitfall pit:ewk-thin-triangles (扁长的三角形)
@eq:ewk-interpolation中的常数包含$\sin^{-2} \theta_0$。如果一个程序反复通过同一个顶点分割三角形，角度会趋于$0$，此时较小的$h$不一定给出更小的界。连接各边中点来加密网格：这样每个三角形分成四个角度相同的三角形。
:::

::: check chk:ewk-fem
1. 在维度$1$中，设$V$为在$(0, 1)$的网格上的分段线性函数，且在端点处满足$0$。证明对于$-u'' = f$，伽辽金解在所有网格点上与$u$一致。
2. 对于单位正方形的均匀网格，计算内部顶点处矩阵$-\Delta$的一行。
3. 为什么当$a = D$时有$\lVert \nabla u_\mathcal{T} \rVert \le \lVert \nabla u \rVert$？
:::
