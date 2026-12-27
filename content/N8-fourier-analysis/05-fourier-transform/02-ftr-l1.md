---
title: 可积函数的变换
---

圆上可积函数的系数都不超过其绝对值的平均值，并且趋于$0$（@thm:fser-riemann-lebesgue）。在$\mathbb{R}^n$上同样成立，只是把“趋于一个序列”换成“一致连续”。我们记$\lVert f \rVert_1 = \int_{\mathbb{R}^n} |f|$。

::: theorem thm:ftr-riemann-lebesgue (黎曼-勒贝格引理)
设$f \in L^1(\mathbb{R}^n)$。则对每个$\xi$，有$|\hat f(\xi)| \le \lVert f \rVert_1$；函数$\hat f$在$\mathbb{R}^n$上一致连续，且当$|\xi| \to \infty$时，$\hat f(\xi) \to 0$。
:::

::: proof
该不等式成立，因为@eq:ftr-transform的被积函数的模为$|f|$。该变换是线性的，因此对$f, g \in L^1(\mathbb{R}^n)$有$\sup_\xi |\hat f(\xi) - \hat g(\xi)| \le \lVert f - g \rVert_1$。

对于$\xi, h \in \mathbb{R}^n$，
$$ |\hat f(\xi + h) - \hat f(\xi)| \le \int_{\mathbb{R}^n} |f(x)| \, \big| e^{-2\pi i x \cdot h} - 1 \big| \, dx . $$
右边与$\xi$无关。当$h \to 0$时，由控制收敛定理（@thm:mct-dominated），它以$2 |f|$为界趋于$0$。所以$\hat f$一致连续。

设$Q = [a_1, b_1] \times \dots \times [a_n, b_n]$为一个方体。乘积$\prod_j \mathbf{1}_{[a_j, b_j]}(x_j) e^{-2\pi i x_j \xi_j}$的积分可按@thm:fub-fubini分解，所以
$$ \widehat{\mathbf{1}_Q}(\xi) = \prod_{j=1}^{n} \int_{a_j}^{b_j} e^{-2\pi i x_j \xi_j} \, dx_j , \qquad \Big| \int_{a_j}^{b_j} e^{-2\pi i x_j \xi_j} \, dx_j \Big| \le \min\Big( b_j - a_j, \frac{1}{\pi |\xi_j|} \Big) . $$
某个坐标满足$|\xi_j| \ge |\xi| / \sqrt{n}$，所以$|\widehat{\mathbf{1}_Q}(\xi)| \le \frac{\sqrt n}{\pi |\xi|} \prod_{k \ne j} (b_k - a_k)$，它趋于$0$。由线性性，对每个阶梯函数$s$有$\hat s(\xi) \to 0$。设$\varepsilon > 0$。阶梯函数在$L^1(\mathbb{R}^n)$中稠密（@thm:lsp-dense），所以存在$s$使$\lVert f - s \rVert_1 < \varepsilon$。于是$|\hat f(\xi)| \le \varepsilon + |\hat s(\xi)|$，且$\limsup_{|\xi| \to \infty} |\hat f(\xi)| \le \varepsilon$。
:::

::: lean thm:ftr-riemann-lebesgue
:::

所以$\hat f$属于空间$C_0(\mathbb{R}^n)$，即所有在无穷远处趋于$0$的连续函数构成的空间。引理没有给出收敛速度。@ex:ftr-four第一部分的变换$\frac{\sin \pi \xi}{\pi \xi}$趋于$0$的速度为$\frac{1}{\pi |\xi|}$，而@fig:ftr-riemann-lebesgue显示它有多慢。它不可积（@prop:lint-sinc），所以当$f$可积时，$\hat f$不一定属于$L^1$。@exr:ftr-slow-decay构造了可积函数，其变换比$|\xi|$的任意给定幂衰减得都慢。

::: figure fig:ftr-riemann-lebesgue {fig=n8-ftr-riemann-lebesgue width=0.85}
$[-\frac12, \frac12]$在$[0, 10]$上的指示函数的变换为$\frac{\sin \pi \xi}{\pi \xi}$，包络为$\pm \frac{1}{\pi \xi}$（虚线）。零点是非零整数。在$\xi = 9.5$处，变换的大小仍为$\frac{1}{9.5 \pi} \approx 0.0335$。
:::

接下来的规则说明变换如何随$\mathbb{R}^n$的运动而变化。对可逆矩阵$A$，用$A^{-\mathsf T}$表示$A^{-1}$的转置。

::: proposition prop:ftr-rules (平移、调制与线性映射)
设$f \in L^1(\mathbb{R}^n)$，$h, \eta \in \mathbb{R}^n$，并设$A$是可逆的实$n \times n$矩阵。

1. 若$g(x) = f(x - h)$，则$\hat g(\xi) = e^{-2\pi i h \cdot \xi} \hat f(\xi)$。
2. 若$g(x) = e^{2\pi i x \cdot \eta} f(x)$，则$\hat g(\xi) = \hat f(\xi - \eta)$。
3. 若$g(x) = f(A x)$，则$\hat g(\xi) = |\det A|^{-1} \hat f(A^{-\mathsf T} \xi)$。特别地，对$\delta > 0$，函数$f(\delta x)$的变换为$\delta^{-n} \hat f(\xi / \delta)$，而$f(-x)$的变换为$\hat f(-\xi)$。
4. 函数$\overline{f}$的变换是$\overline{\hat f(-\xi)}$。所以如果$f$是实值偶函数，那么$\hat f$也是实值偶函数。
:::

::: proof
第一部分：由平移不变性（@prop:lint-translation），作代换$x = y + h$，于是$e^{-2\pi i (y + h) \cdot \xi} = e^{-2\pi i h \cdot \xi} e^{-2\pi i y \cdot \xi}$。第二部分：$e^{2\pi i x \cdot \eta} e^{-2\pi i x \cdot \xi} = e^{-2\pi i x \cdot (\xi - \eta)}$。第三部分：作代换$y = Ax$。由@thm:cvar-change-of-variables，得$dy = |\det A| \, dx$，且$x \cdot \xi = A^{-1} y \cdot \xi = y \cdot A^{-\mathsf T} \xi$。伸缩对应$A = \delta I$，反射对应$A = -I$。第四部分：对@eq:ftr-transform取复共轭。如果$f$是实值偶函数，第三、第四部分给出$\hat f(\xi) = \hat f(-\xi) = \overline{\hat f(\xi)}$。
:::

::: lean prop:ftr-rules
:::

平移变成相位，调制变成平移。伸缩使$x$中的宽度与$\xi$中的宽度此消彼长。@fig:ftr-dilation对@ex:ftr-four第三部分中的高斯函数展示了这一点。函数$e^{-\pi x^2 / \delta^2}$的变换为$\delta \, e^{-\pi \delta^2 \xi^2}$，所以窄函数的变换宽。第11章把这种此消彼长精确表述为不确定性原理。

::: figure fig:ftr-dilation {fig=n8-ftr-dilation width=0.95}
(a) 高斯函数$e^{-\pi x^2 / \delta^2}$，其中$\delta = \frac12$（实线）、$\delta = 2$（虚线）。(b) 它们的变换$\delta \, e^{-\pi \delta^2 \xi^2}$。窄函数的变换低而宽，高度为$\frac12$；宽函数的变换高而窄，高度为$2$。每个变换的积分都是$1$，即该函数在$0$处的值。
:::

$\mathbb{R}^n$上的函数$f$是径向函数，是指$f(x)$只依赖于$|x|$（@def:cvar-radial）。旋转不改变它，第三部分把这一点传给变换。

::: proposition prop:ftr-radial (径向函数)
设$f \in L^1(\mathbb{R}^n)$是径向函数。则$\hat f$也是径向函数。
:::

::: proof
设$A$是正交矩阵。则$|\det A| = 1$、$A^{-\mathsf T} = A$、$f(Ax) = f(x)$，所以@prop:ftr-rules的第3部分给出$\hat f(A \xi) = \hat f(\xi)$。任意两个满足$|\xi| = |\xi'|$的点，都存在正交矩阵$A$使$\xi' = A\xi$，所以$\hat f(\xi') = \hat f(\xi)$。
:::

::: lean prop:ftr-radial
:::

::: check chk:ftr-l1
1. 利用@prop:ftr-rules的第1部分，从@ex:ftr-four的第1部分求$\mathbf{1}_{[0, 1]}$的变换。
2. 利用@prop:ftr-rules的第2部分，求$e^{-|x|} \cos(2\pi x)$的变换。
3. 设$f \in L^1(\mathbb{R}^2)$满足$f(x_1, x_2) = f(x_2, x_1)$。$\hat f$具有什么对称性？
:::
