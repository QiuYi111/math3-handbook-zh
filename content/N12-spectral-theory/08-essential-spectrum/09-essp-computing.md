---
title: 计算谱
---

计算机只能处理矩阵，而矩阵没有本质谱。将 $H = -\frac{d^2}{dx^2} + V$ 放在 $(-L, L)$ 中，加 Dirichlet 条件，并在点 $x_j = -L + jh$、$j = 1, \ldots, N$ 处把 $-u''$ 换成差商 $(2u_j - u_{j+1} - u_{j-1})/h^2$，其中 $(N + 1) h = 2L$，$u_0 = u_{N+1} = 0$。这样就得到一个对称三对角矩阵 $T$，其对角元为 $2/h^2 + V(x_j)$，相邻对角元的元素为 $-1/h^2$。当 $V = 0$ 时，它的特征值是 $\frac{4}{h^2} \sin^2 \frac{k\pi h}{4L}$；当 $k \ll L/h$ 时，这些特征值接近 $(\frac{k\pi}{2L})^2$：随着 $L$ 增大，它们在 $[0, \infty)$ 中分布得越来越密。

不选主元的高斯消元法把 $T - x = L_0 D L_0^{T}$ 写成 $L_0$（单位下三角矩阵）与 $D$（对角矩阵）的乘积，主元为 $d_1 = a_1 - x$ 和 $d_j = a_j - x - b^2/d_{j-1}$，其中 $a_j$ 是对角元，$b = -1/h^2$。对称矩阵 $S$ 的负特征值个数，等于使 $\langle y, S y \rangle < 0$ 对一切 $y \ne 0$ 都成立的最大子空间维数；而 $y \mapsto L_0^{T} y$ 把 $T - x$ 的这种子空间映到 $D$ 的这种子空间上。因此，负主元的个数等于 $T$ 中小于 $x$ 的特征值的个数，对 $x$ 做二分法就能找出每个特征值。若某个主元为 $0$，程序就把它换成 $-10^{-300}$。这等于把 $x$ 略微上移后计数；只有当 $x$ 本身是特征值时，这个计数才与 $x$ 的计数不同，而二分法不需要精确命中。

::: algorithm alg:essp-box-eigenvalues (用 Sturm 二分法求方盒中的特征值)
1. 输入：$V$，方盒 $L$，步长 $h$，指标 $k \ge 0$
2. 令 $a_j = 2/h^2 + V(x_j)$（$j = 1, \ldots, N$），$b = -1/h^2$
3. 令 $[\ell, r]$ 包含 $\sigma(T)$，例如取 $\ell = \min_j a_j - 2|b|$ 和 $r = \max_j a_j + 2|b|$
4. 重复直到 $r - \ell$ 足够小：令 $x = (\ell + r)/2$，数出 $T - x$ 的负主元 $d_j$；若个数大于 $k$，令 $r = x$，否则令 $\ell = x$
5. 返回 $(\ell + r)/2$，即从 $0$ 开始的第 $k$ 个特征值
:::

```go file=examples/N12/essential/essential.go region=sturm
d := 1.0
for j, a := range t.Diag {
    if j == 0 {
        d = a - x
    } else {
        d = a - x - b2/d
    }
    if d == 0 {
        d = -1e-300
    }
    if d < 0 {
        count++
    }
}
```

对于势阱 $-2 \operatorname{sech}^2 x$，即 @sec:essp-opening，取 $h = 10^{-3}$：

| $L$ | $E_0$ | $E_1$ | $E_2$ |
| --- | --- | --- | --- |
| $2.5$ | $-0.94360371$ | $0.86647710$ | $2.79453016$ |
| $5$ | $-0.99963658$ | $0.15072171$ | $0.57464654$ |
| $10$ | $-1.00000002$ | $0.03039448$ | $0.12083551$ |
| $20$ | $-1.00000004$ | $0.00683327$ | $0.02731386$ |

位于 $0$ 下方的特征值稳定在 $-1$。特征函数 $\operatorname{sech} x$ 在边界处的大小为 $e^{-L}$；在差商误差 $O(h^2)$（此处为 $4 \cdot 10^{-8}$）占主导之前，误差是 $e^{-2L}$ 量级。大于 $0$ 的特征值按 $L^{-2}$ 下降到 $0$，并越来越靠近，就像 $V = 0$ 的方盒特征值那样。在极限中它们填满 $[0, \infty) = \sigma_{ess}$，但其中没有一个属于 $H$ 的特征值（@fig:essp-box）。计算出的特征值若随 $L$ 增大而不移动，就可能是 $\sigma_d$ 中的特征值；若按 $L^{-2}$ 的方式移动，则属于连续谱。

::: figure fig:essp-box {fig=n12-essp-box width=0.95}
（a）$-\frac{d^2}{dx^2} - 6 \operatorname{sech}^2 x$ 在 $(-L, L)$ 上的最低几个特征值随 $L \in [0.5, 12]$ 的变化。两个特征值分别稳定在 $-4$ 和 $-1$（虚线）；其余的特征值下降到 $0$。（b）两个最低特征值与它们在 $L = 20$ 处的值之差的绝对值，取对数尺度，随 $L$ 的变化，斜率为 $e^{-4L}$ 和 $e^{-2L}$（点线）。
:::

对于周期性雅可比矩阵，@eq:essp-discriminant将带状问题转化为一变量问题。单调性是$p$个大小为$2$的矩阵的乘积，因此$\Delta(E)$需要$O(p)$次运算。

::: algorithm alg:essp-bands (由判别式求能带)
1. 输入：周期 $v(0), \ldots, v(p - 1)$，网格大小 $m$
2. 对 $[\min v - 3, \max v + 3]$ 中 $m + 1$ 个网格点上的每个 $E$，计算 $\Delta(E)$，即 $M_{p-1} \cdots M_0$ 的迹
3. 对 $g(E) = |\Delta(E)| - 2$ 变号的每个网格步，用二分法求 $g$ 的零点
4. 返回相邻零点之间的、使 $g \le 0$ 成立的各区间
:::

```go file=examples/N12/essential/essential.go region=discriminant
a, b, c, d := 1.0, 0.0, 0.0, 1.0
for _, vn := range v {
    a, b, c, d = (e-vn)*a-c, (e-vn)*b-d, a, b
}
```

```go file=examples/N12/essential/essential.go region=bands
var bands [][2]float64
step := (hi - lo) / float64(grid)
start, inside := lo, g(lo) <= 0
prev := lo
for i := 1; i <= grid; i++ {
    t := lo + float64(i)*step
    switch {
    case !inside && g(t) <= 0:
        start, inside = edge(prev, t), true
    case inside && g(t) > 0:
        bands = append(bands, [2]float64{start, edge(t, prev)})
        inside = false
    }
    prev = t
}
if inside {
    bands = append(bands, [2]float64{start, hi})
}
```

这里 $\sigma(H) \subset [\min v - 2, \max v + 2]$，因为 $\lVert H - M_v \rVert \le 2$。网格可能漏掉宽度小于步长的能带或能隙。@thm:essp-floquet-bloch 可用来检验：能带至多 $p$ 个，其端点分别是 $H(0)$ 和 $H(\pi)$ 的特征值，其中 $\Delta = \pm 2$。当 $v = (a, -a)$ 时，算法返回 $[-\sqrt{a^2 + 4}, -|a|]$ 和 $[|a|, \sqrt{a^2 + 4}]$，误差不超过 $10^{-12}$。当 $v = (1, -\frac12, 2)$ 时，算法返回三个能带
$$ [-1.52101, -1.08378] , \qquad [0.44029, 1.35772] , \qquad [2.66329, 3.14350] . $$
在变量 $k$ 中做同样的搜索，取 $\Delta = 2 \cos k + \frac{\alpha}{k} \sin k$，可得 Kronig-Penney 能带。当 $\alpha = 5$ 时，这些能带为 $k$ 中的 $[1.86151, \pi]$、$[4.21275, 2\pi]$、$[6.97179, 3\pi]$ 和 $[9.91860, 4\pi]$；$\pi$、$2\pi$、$3\pi$ 和 $4\pi$ 上方的能隙宽度分别为 $1.071$、$0.689$、$0.494$ 和 $0.381$。

::: check chk:essp-computing
1. 为什么方盒矩阵的特征值只是近似等于 $-1$，而 $-1 \in \sigma_d(H)$ 是精确成立的？
2. 为什么 @alg:essp-bands 返回的能带个数至多为 $p$？
:::
