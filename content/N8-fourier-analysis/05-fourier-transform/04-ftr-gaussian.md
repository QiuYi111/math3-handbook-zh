---
title: 高斯函数
---

高斯函数 $e^{-\pi x^2}$ 的积分为 $1$：将 $x = t / \sqrt{\pi}$ 代入 @thm:gaussian-integral。在 $\mathbb{R}^n$ 中，$\int e^{-\pi |x|^2} \, dx = 1$ 可由 @prop:cvar-gaussian 得到；对于正定对称矩阵 $A$，$\int e^{-x \cdot Ax} \, dx = \pi^{n/2} / \sqrt{\det A}$ 可由 @prop:gaussian-integral-rn 得到。下述定理说明更多内容：高斯函数是其自身的变换。我们给出三个证明，因为每种方法之后都会再次出现。

::: theorem thm:ftr-gaussian (高斯函数是其自身的变换)
1. 函数$e^{-\pi x^2}$在$\mathbb{R}$上的变换为$e^{-\pi \xi^2}$。
2. 设 $\delta > 0$。函数 $e^{-\pi \delta |x|^2}$ 在 $\mathbb{R}^n$ 上的变换为 $\delta^{-n/2} e^{-\pi |\xi|^2 / \delta}$。特别地，$e^{-\pi |x|^2}$ 是其自身的变换。
:::

::: proof
第1部分，通过平移积分路径。固定 $\xi \in \mathbb{R}$。配方得 $-\pi x^2 - 2\pi i x \xi = -\pi (x + i\xi)^2 - \pi \xi^2$，所以
$$ \hat f(\xi) = e^{-\pi \xi^2} \int_{-\infty}^{\infty} e^{-\pi (x + i\xi)^2} \, dx . $$
函数$e^{-\pi z^2}$是整函数，因此沿以$-R$、$R$、$R + i\xi$、$-R + i\xi$为顶点的矩形路径积分，由柯西定理（@fig:ftr-gaussian）可知积分等于$0$。在竖直边$z = \pm R + it$上，当$t$介于$0$与$\xi$之间时，有$|e^{-\pi z^2}| = e^{-\pi (R^2 - t^2)} \le e^{-\pi (R^2 - \xi^2)}$。该边的长度为$|\xi|$，所以当$R \to \infty$时，其积分趋于$0$。因此，沿直线$\operatorname{Im} z = \xi$的积分等于沿实轴的积分，后者为$1$。

第2部分。函数$e^{-\pi |x|^2}$是$e^{-\pi x_j^2}$的乘积，而$e^{-2\pi i x \cdot \xi}$是$e^{-2\pi i x_j \xi_j}$的乘积。由@thm:fub-fubini及第1部分，其变换是$e^{-\pi \xi_j^2}$的乘积，即$e^{-\pi |\xi|^2}$。@prop:ftr-rules的第3部分取$A = \sqrt{\delta} \, I$，给出$e^{-\pi \delta |x|^2} = e^{-\pi |\sqrt{\delta} x|^2}$的变换。
:::

::: lean thm:ftr-gaussian
:::

::: figure fig:ftr-gaussian {fig=n8-ftr-gaussian width=0.6}
第一个证明中的矩形，对应$\xi > 0$。沿直线$\operatorname{Im} z = \xi$从$-R + i\xi$到$R + i\xi$的$e^{-\pi z^2}$的积分，等于沿$[-R, R]$的积分，只差两条竖直边，而这两条竖直边上的积分趋于$0$。
:::

第一个证明就是本卷规范化下@prop:res-gaussian-fourier的证明。事实上，将$x = \sqrt{\pi} \, t$代入$\int e^{-x^2} e^{-i\eta x} \, dx = \sqrt{\pi} \, e^{-\eta^2/4}$并取$\eta = 2\sqrt{\pi} \, \xi$，就是第1部分。N5 第6.5节已证明该命题，N8 开始时用到了这个事实，而第1部分正是这一运用。

第二个证明使用幂级数和矩 $M_{2m} = \int x^{2m} e^{-\pi x^2} \, dx$。分部积分，结合 $x e^{-\pi x^2} = -\frac{1}{2\pi} (e^{-\pi x^2})'$，得到 $M_{2m} = \frac{2m - 1}{2\pi} M_{2m - 2}$，所以
$$ M_{2m} = \frac{(2m)!}{m! \, (4\pi)^m} , \qquad M_0 = 1 . $$
将$e^{-2\pi i x \xi}$展开为幂级数。各项取模后乘以$e^{-\pi x^2}$所得之和为$e^{2\pi |x \xi| - \pi x^2}$，它是可积的，所以可以逐项积分（@thm:mct-dominated）。奇数阶矩为$0$，并且
$$ \hat f(\xi) = \sum_{m \ge 0} \frac{(-1)^m (2\pi \xi)^{2m}}{(2m)!} M_{2m} = \sum_{m \ge 0} \frac{(-1)^m (4\pi^2 \xi^2)^m}{m! \, (4\pi)^m} = \sum_{m \ge 0} \frac{(-\pi \xi^2)^m}{m!} = e^{-\pi \xi^2} . $$

第三个证明仍停留在实轴上。高斯函数满足$f' = -2\pi x f$，而@prop:ftr-derivative将这个方程转化为关于$\hat f$的相同方程，带有$\hat f(0) = 1$（@exr:ftr-gaussian-ode）。线性方程的唯一性给出$\hat f = f$。

正定对称矩阵$A$有一个正定对称的平方根$B$，且$x \cdot Ax = |Bx|^2$。@prop:ftr-rules的第3部分则给出了$e^{-\pi x \cdot Ax}$的变换：
$$ \int_{\mathbb{R}^n} e^{-\pi x \cdot Ax} \, e^{-2\pi i x \cdot \xi} \, dx = \frac{1}{\sqrt{\det A}} \, e^{-\pi \xi \cdot A^{-1} \xi} . $$ {#eq:ftr-gaussian-matrix}
在$\xi = 0$处，代入$x \mapsto x / \sqrt{\pi}$后得到@prop:gaussian-integral-rn。

计算机没有无穷大。它把直线截成区间$[-A, A]$，并用求和代替积分。

::: algorithm alg:ftr-quadrature (用梯形法则计算变换)
1. 输入：$f$、频率$\xi$、半宽$A$和步数$M$
2. 设定$h = 2A / M$，并对每个$j = 0, \dots, M$设定$x_j = -A + jh$
3. 返回$h \sum_{j=0}^{M} w_j f(x_j) e^{-2\pi i x_j \xi}$，其中$w_0 = w_M = \frac12$，其余$w_j = 1$
:::

```go file=examples/N8/ftrans/ftrans.go region=quadrature
h := 2 * A / float64(M)
var s complex128
for j := 0; j <= M; j++ {
    x := -A + float64(j)*h
    w := h
    if j == 0 || j == M {
        w = h / 2
    }
    s += complex(w*f(x), 0) * cmplx.Exp(complex(0, -2*math.Pi*x*xi))
}
return s
```

对于$e^{-\pi x^2}$，取$A = 40$和$h = 0.001$，它在$\xi = 1$处返回$0.0432139$，与$e^{-\pi}$在小数点后十二位上一致。截断没有损失，因为$e^{-\pi \cdot 1600}$远低于精度要求。梯形法则在这里的精度也远高于通常的误差阶$O(h^2)$，因为被积函数是光滑的，且在两端很小。第7章用泊松求和公式解释这一点。对于$e^{-|x|}$，$0$处的拐角使误差又回到$O(h^2)$（@exr:ftr-trapezoid）。

::: check chk:ftr-gaussian
1. 利用@thm:ftr-gaussian的第2部分和@prop:ftr-rules的第1部分，求$e^{-\pi (x - 1)^2 / 4}$在$\mathbb{R}$上的变换。
2. 计算$M_2$和$M_4$，并用$M_{2m}$的公式检验。
3. 求$e^{-\pi (x_1^2 + 4 x_2^2)}$在$\mathbb{R}^2$上的@eq:ftr-gaussian-matrix变换。
:::
