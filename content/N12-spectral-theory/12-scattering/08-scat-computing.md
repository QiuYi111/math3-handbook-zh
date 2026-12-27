---
title: 计算散射
---

对于在 $[-L, L]$ 之外为零的势，其系数只需在 $[-L, L]$ 上求解一次 @eq:scat-ode 即可得到。在 $V$ 为常数的一段上，设 $\kappa = \sqrt{k^2 - V}$（当 $V > k^2$ 为复数时，取复数分支），解是已知的：
$$ \begin{pmatrix} u \\ u' \end{pmatrix}(x + h) = \begin{pmatrix} \cos \kappa h & \frac{\sin \kappa h}{\kappa} \\ -\kappa \sin \kappa h & \cos \kappa h \end{pmatrix} \begin{pmatrix} u \\ u' \end{pmatrix}(x) . $$
这个转移矩阵的行列式为 $1$。在 $x_0$ 处的点相互作用 $\alpha\delta$ 保持 $u$ 不变，并给 $u'$ 加上 $\alpha u(x_0)$。光滑势可用其许多短段中点处的值来代替。

::: algorithm alg:scat-transfer (用转移矩阵求系数)
1. 输入：$k > 0$、各块 $[x_{j-1}, x_j)$ 及其上的值 $V_j$，以及点相互作用；设 $x_L$ 和 $x_R$ 为最外侧的两个点
2. 从 $x_R$ 开始，初值取 $(u, u') = (e^{ikx_R}, ik e^{ikx_R})$，得到解 $f_+$
3. 用各块转移矩阵的逆向左移动穿过每一块，并在每个点相互作用处按 $u' \mapsto u' - \alpha u$ 移动
4. 在 $x_L$ 处写出 $u = A e^{ikx} + B e^{-ikx}$，所以 $A = e^{-ikx_L} \frac{iku + u'}{2ik}$ 和 $B = e^{ikx_L} \frac{iku - u'}{2ik}$
5. 返回 $t = 1/A$ 和 $r = B/A$
:::

由 @def:scat-coefficients，在 $x_L$ 左侧有 $f_+ = A e^{ikx} + B e^{-ikx}$，其中 $f_- = e^{-ikx}$，所以 $a = A$ 和 $b = B$。

```go file=examples/N12/scattering/scattering.go region=transfer
for j := n - 1; j >= 0; j-- {
    x := nodes[j]
    if j < n-1 && nodes[j+1] > x {
        h := nodes[j+1] - x
        kap := cmplx.Sqrt(complex(k*k-value(x+h/2), 0))
        c := cmplx.Cos(kap * complex(h, 0))
        s := sinc(kap * complex(h, 0))
        hs := complex(h, 0) * s // sin(kap h)/kap
        u, du = c*u-hs*du, kap*kap*hs*u+c*du
    }
    if a, ok := alpha[x]; ok && (j == 0 || nodes[j-1] < x) {
        du -= complex(a, 0) * u
    }
}
xl := complex(nodes[0], 0)
A := cmplx.Exp(-ik*xl) * (ik*u + du) / (2 * ik)
B := cmplx.Exp(ik*xl) * (ik*u - du) / (2 * ik)
```

`examples/N12/scattering` 的检验检查了：在井、势垒和点相互作用中，$|r|^2 + |t|^2 = 1$ 在 $k$ 的 $300$ 个值下精确到 $10^{-12}$；公式 @prop:scat-delta 精确到 $10^{-12}$；方势阱 @ex:scat-square-well 精确到 $10^{-10}$；以及 @eq:scat-two-barriers。对于截断到 $[-20, 20]$ 并在 $4000$ 段上采样的 $-2 \operatorname{sech}^2 x$，$|r|^2$ 保持在 $10^{-7}$ 以下（约为 $5 \cdot 10^{-8}$）；误差来自中点法则，其阶为 $h^2$，还来自 $\pm 20$ 之外的尾部，其阶为 $e^{-40}$。同一代码还绘制了 @fig:scat-reflectionless。

共振表现为一个$|t|^2$峰值，而@eq:scat-breit-wigner指出，在$E$附近，$1/|t|^2$接近以$E_r$为顶点的抛物线。

::: algorithm alg:scat-breit-wigner (布里特-威格纳拟合)
1. 输入：峰值附近的能量 $E_1 < \cdots < E_m$ 和数值 $T_i = |t|^2$
2. 取最大样本 $T_j$，并从它出发，向左取到最后一个不超过 $T_j/2$ 的样本，向右取到第一个不超过 $T_j/2$ 的样本
3. 用最小二乘法拟合$1/T_i \approx c_0 + c_1 s_i + c_2 s_i^2$到$s_i = E_i - E_j$
4. 返回 $E_r = E_j - \frac{c_1}{2c_2}$、顶点值 $v = c_0 - \frac{c_1^2}{4c_2}$、高度 $P = 1/v$ 和宽度 $\Gamma = 2\sqrt{v/c_2}$
:::

```go file=examples/N12/scattering/scattering.go region=fit
m := 0
for i := range T {
    if T[i] > T[m] {
        m = i
    }
}
lo, hi := m, m
for lo > 0 && T[lo] > T[m]/2 {
    lo--
}
for hi < len(T)-1 && T[hi] > T[m]/2 {
    hi++
}
if T[lo] > T[m]/2 || T[hi] > T[m]/2 || hi-lo < 2 {
    return 0, 0, 0, ErrInput
}
var g [3][4]float64
for i := lo; i <= hi; i++ {
    s := E[i] - E[m]
    phi := [3]float64{1, s, s * s}
    for a := 0; a < 3; a++ {
        for b := 0; b < 3; b++ {
            g[a][b] += phi[a] * phi[b]
        }
        g[a][3] += phi[a] / T[i]
    }
}
c, ok := solve3(g)
if !ok || !(c[2] > 0) {
    return 0, 0, 0, ErrInput
}
Er = E[m] - c[1]/(2*c[2])
low := c[0] - c[1]*c[1]/(4*c[2])
if !(low > 0) {
    return 0, 0, 0, ErrInput
}
```

对 @fig:scat-resonance 的第一个峰，拟合得到 $E_r = 8.199$、$\Gamma = 0.414$ 和 $P = 0.9995$，而由 @ex:scat-two-barriers 的极点 $k_1$ 得到的是 $E_r = 8.189$ 和 $\Gamma = 0.412$。拟合如此精确，是因为该极点靠近实轴；对于宽峰，抛物线只是初步估计。

::: example ex:scat-packet (与系数相对的包)
@fig:scat-opening 中的波包为 $\psi_0(x) = c \, e^{-(x + 48)^2/256 + 0.4 i x}$，其波数的密度为 $\propto e^{-128 (k - 0.4)^2}$，均值为 $0.4$，展宽为 $\frac{1}{16}$。每个平面波 $e^{ikx}$ 以概率 $|t(k)|^2$ 透射，所以透射的份额应为 $\int |\hat\psi_0|^2 |t|^2 = 0.7376$，其中 $|t|^2$ 是 @fig:scat-reflectionless 在 $a = 1$ 时的值；在 $k = 0.4$ 本身，$|t|^2 = 0.7500$。对 $[-200, 200)$ 的 $4096$ 个点用步长 $0.01$ 运行 @alg:ston-split-step 的分裂步法，在 $t = 120$ 时得到 $0.7365$，此时波包最慢的部分尚未越过势阱。改用 $[-400, 400)$ 的 $8192$ 个点时，在 $t = 200$ 时得到 $0.73758$，与预测值在五位有效数字上一致为 $0.73758$。
:::

::: check chk:scat-computing
1. 验证一段的转移矩阵的行列式为 $1$，即使 $\kappa$ 为虚数时也成立。
2. 为什么 @alg:scat-breit-wigner 拟合的是 $1/|t|^2$ 而不是 $|t|^2$？
:::
