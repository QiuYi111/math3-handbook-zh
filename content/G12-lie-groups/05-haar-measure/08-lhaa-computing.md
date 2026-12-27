---
title: 计算
---

## 一个随机旋转

::: algorithm alg:lhaa-random-rotation (随机旋转)
输出：$SO(3)$中一个服从分布$\mu_{SO(3)}$的随机元素。

1. 取四个相互独立的标准正态数$x = (x_0, x_1, x_2, x_3)$。若$x = 0$，则重复这一步。
2. 令$q = x/|x|$，这是一个单位四元数。
3. 返回$\rho(q)$的矩阵，即映射$v \mapsto qv\bar q$。
:::

点$q$在$S^3$上均匀分布（@ex:lhaa-moments）。所以它的分布是$\mu_{SU(2)}$；又因为$\rho$是从$SO(3)$到其上的同态，$\rho(q)$的分布是不变的。由唯一性可知，它是$\mu_{SO(3)}$。

```go file=examples/G12/haar/rotation.go region=rotation
func RandomRotation(r *rand.Rand) Rotation {
    a, b, c, d := r.NormFloat64(), r.NormFloat64(), r.NormFloat64(), r.NormFloat64()
    n := a*a + b*b + c*c + d*d
    if n == 0 {
        return RandomRotation(r)
    }
    s := 2 / n // the matrix of v -> qv/q for q = a + bi + cj + dk
    return Rotation{
        {1 - s*(c*c+d*d), s * (b*c - a*d), s * (b*d + a*c)},
        {s * (b*c + a*d), 1 - s*(b*b+d*d), s * (c*d - a*b)},
        {s * (b*d - a*c), s * (c*d + a*b), 1 - s*(b*b+c*c)},
    }
}
```

## 一个子群链

对于$O(n)$，我们可以从小到大逐个构造矩阵，每个大小对应一个随机向量。设$H \cong O(n - 1)$是$O(n)$中形如$\begin{pmatrix} 1 & 0 \\ 0 & h \end{pmatrix}$的矩阵组成的群。对于$v \in S^{n-1}$，设$A(v)$是反射$I - \frac{2}{|w|^2} \, ww^{\mathsf{T}}$，其中$w = \mathbf{e}_1 - v$。它交换$\mathbf{e}_1$和$v$。令$A(\mathbf{e}_1) = I$。

::: algorithm alg:lhaa-subgroup (随机正交矩阵)
输入：$n \ge 1$。输出：$O(n)$中一个服从分布$\mu_{O(n)}$的随机元素。

1. 设$Q$为$1 \times 1$矩阵$(\varepsilon)$，其中$\varepsilon$以概率$\frac12$取$1$或$-1$。
2. 对于$k = 2, \dots, n$，取$x \in \mathbb{R}^k$，其元素相互独立且服从标准正态分布。若$x = 0$，则重新取$x$。令$v = x/|x|$，并把$Q$替换为$A(v)\begin{pmatrix} 1 & 0 \\ 0 & Q \end{pmatrix}$。
3. 返回 $Q$。
:::

*为何成立。* 对于$n = 1$，符号服从分布$\mu_{O(1)}$。设$n \ge 2$，并由归纳法设$Q$服从分布$\mu_H$，且与均匀点$v$独立。$O(n)/H = S^{n-1}$中点$v$的陪集是$A(v)H$，因为$A(v)\mathbf{e}_1 = v$。映射$A$除在$\mathbf{e}_1$处外是连续的。所以由@eq:lhaa-weil，对$O(n)$上的每个博雷尔函数$f \ge 0$，$f(A(v)Q)$的期望为$\int_{S^{n-1}}\int_H f(A(v)h) \, d\mu_H(h) \, d\lambda(v) = \int_{O(n)} f \, d\mu_{O(n)}$。这里$\lambda$是$\sigma$除以其总质量。

随机符号是必要的。每个$A(v)$都以概率$1$是反射，所以结果的行列式为$\varepsilon(-1)^{n-1}$。若取$\varepsilon = 1$，则只能得到$O(n)$的一个连通分支。若用$\varepsilon = (-1)^{n-1}$代替随机符号，则在条件$\det Q = 1$下得到$Q$的分布。它在$SO(n)$下不变，因此是$\mu_{SO(n)}$。

```go file=examples/G12/haar/orthogonal.go region=orthogonal
func RandomOrthogonal(r *rand.Rand, n int) [][]float64 {
    q := identity(n)
    if r.Intn(2) == 0 {
        q[n-1][n-1] = -1
    }
    for s := n - 2; s >= 0; s-- { // the size is k = n - s
        w, l := make([]float64, n), 0.0
        for l == 0 { // a zero vector has no direction
            for i := s; i < n; i++ {
                w[i] = r.NormFloat64()
            }
            l = norm(w)
        }
        for i := range w {
            w[i] = -w[i] / l
        }
        w[s]++ // now w = e - v
        reflect(q, w, s)
    }
    return q
}
```

::: example ex:lhaa-tests (三个测验)
用随机数做检验时，必须考虑到偶然性。$N$个独立结果的均值的标准误差为$s/\sqrt N$，其中$s^2$是单个结果的方差。该软件包的检验使用固定种子。在 100,000 个随机旋转中，平均角度为$126.57^\circ$，标准误差为$0.12^\circ$。精确的均值是$126.48^\circ$。对于矩@eq:lhaa-moments，我们对每个$n$取 20,000 个矩阵：

| $n$ | $g_{11}^2$的平均值 | 精确值 | $g_{11}^4$的平均值 | 精确值 |
| --- | --- | --- | --- | --- |
| $3$ | $0.3356$ | $0.3333$ | $0.2020$ | $0.2000$ |
| $4$ | $0.2493$ | $0.2500$ | $0.1240$ | $0.1250$ |
| $5$ | $0.2010$ | $0.2000$ | $0.0858$ | $0.0857$ |

六个数值与精确值之差都小于$2$个标准误差。$Q^{\mathsf{T}}Q - I$的元素绝对值都不超过$10^{-12}$，且约有一半的行列式为$1$。
:::

::: check chk:lhaa-computing
1. 对于哪些$n$，当@alg:lhaa-subgroup取$\varepsilon = 1$时，所得矩阵的行列式为$1$的概率是$1$？
2. @alg:lhaa-subgroup用了多少个正态数？@prop:lhaa-qr用了多少个正态数？
3. 改变@alg:lhaa-random-rotation的第 1 步：在立方体$[-1, 1]^4$中均匀地选择$x$。拒绝哪些点才能得到正确的分布？
:::
