---
title: 练习
---

::: exercise exr:krel-bounded {level=1}
证明：作用在$\mathcal{H}$上的有界算子$B$，对每个稠密定义的$A$，都是$A$-有界的，相对界为$0$。证明：若$A$有界且$D(A) = \mathcal{H}$，则每个$A$-有界算子$B$都是有界的。
:::

::: exercise exr:krel-derivative {level=1}
设 $A = -\frac{d^2}{dx^2}$ 在 $H^2(\mathbb{R})$ 上。利用傅里叶变换，证明对任意 $\varepsilon > 0$ 都有 $\lVert u' \rVert \le \varepsilon \lVert u'' \rVert + \frac{1}{4\varepsilon} \lVert u \rVert$，因此 $\frac{d}{dx}$ 有相对界 $0$。利用 $u_\lambda(x) = u(\lambda x)$，证明不存在以 $b = 0$ 为常数的界 $\lVert u' \rVert \le a \lVert u'' \rVert$。
:::

::: exercise exr:krel-riesz-matrix {level=1}
设$A = \begin{pmatrix} 1 & 1 \\ 0 & 2 \end{pmatrix}$和$\Gamma$为圆$|z - 1| = \frac12$。由@eq:krel-riesz计算$P_\Gamma$。验证$P_\Gamma^2 = P_\Gamma$，验证$P_\Gamma$不是正交投影，且其像空间和核空间分别是$1$和$2$的特征子空间。
:::

::: exercise exr:krel-linear-series {level=1}
令$H_0 = H_{osc}$，并令$B = x$，它被@ex:krel-oscillator-x所$H_0$-有界。取$\langle g_{n-1}, x g_n \rangle = \sqrt{n/2}$，求$H_0 + \beta x$的基态的@prop:krel-rayleigh-schrodinger的$E_1$和$E_2$。
:::

::: exercise exr:krel-relative-resolvent {level=2}
证明@prop:krel-relative-resolvent的第3部分。首先证明$\lVert (A - i\mu) (A - i\mu')^{-1} \rVert \le 1$对$|\mu'| \ge |\mu|$成立，并推得$c(\mu)$随着$|\mu|$的增长而不会增加。然后利用第1和第2部分。
:::

::: exercise exr:krel-sobolev-infinity {level=2}
证明@lem:krel-sobolev-infinity。证明$\int_{\mathbb{R}^3} (4\pi^2 |\xi|^2 + \gamma^2)^{-2} \, d\xi = \frac{1}{8\pi\gamma}$。用柯西-施瓦茨不等式估计$\lVert \hat u \rVert_1$，使用@thm:ftr-inversion，并把$\gamma$取为$a$的函数。
:::

::: exercise exr:krel-delta {level=2}
证明@prop:krel-delta。对形式使用@prop:krel-delta和@thm:krel-klmn，先用$|u(0)|^2$的界，再在两条半直线上分部积分，求出该算子。然后证明：对$\alpha < 0$，$-\frac{\alpha^2}{4}$是$H_\alpha$唯一的负特征值（@ex:krel-delta-bound-state表明它确实是一个特征值）。
:::

::: exercise exr:krel-hellmann-feynman {level=2}
证明@prop:krel-hellmann-feynman。将$(A + \beta B) \psi(\beta) = E(\beta) \psi(\beta)$与$\psi(\beta_0)$取内积，利用$A + \beta_0 B$是自伴的，除以$\beta - \beta_0$，再令$\beta \to \beta_0$。
:::

::: exercise exr:krel-strong-functions {level=2}
证明 @prop:krel-strong-functions。首先取 $f(t) = (z - t)^{-1}$及其乘积。在 $\mathbb{R}$的一点紧化上，对在无穷远处趋于零的连续函数 $f$，应用复 Stone-Weierstrass 定理（@thm:sw-complex）。对于有界连续函数 $f$，用 $g_k(t) = g(t/k)$截断，其中 $g$是具有紧支集的连续函数，且在 $[-1, 1]$上满足 $g = 1$。
:::

::: exercise exr:krel-bender-wu {level=3}
验证@eq:krel-bender-wu-recursion之前的恒等式，并手算@eq:krel-anharmonic-series中的$E_1$、$E_2$和$E_3$。求$P_1$。
:::

::: exercise exr:krel-linear-exact {level=3}
证明$H_{osc} + \beta x$与$H_{osc} - \frac{\beta^2}{4}$酉等价，因此它的特征值是$2n + 1 - \frac{\beta^2}{4}$。与@exr:krel-linear-series比较：瑞利-薛定谔级数在$\beta^2$项之后停止。
:::

::: exercise exr:krel-power {level=3}
对哪些$p > 0$，$|x|^{-p}$属于$L^2(\mathbb{R}^3) + L^\infty(\mathbb{R}^3)$？对这些$p$和所有实数$c$，@thm:krel-kato对$-\Delta + c|x|^{-p}$说明了什么？将$p = 2$的情形与@ex:krel-inverse-square比较。
:::

::: exercise exr:krel-half-line {level=3}
如同@thm:krel-hardy的证明，对$u \in C_c^\infty(0, \infty)$证明$\int_0^\infty |u|^2 x^{-2} \, dx \le 4 \int_0^\infty |u'|^2 \, dx$。推出：当$c \le \frac14$时，$-\frac{d^2}{dx^2} - \frac{c}{x^2}$在$C_c^\infty(0, \infty)$上有下界；并证明当$c > \frac14$时，它没有下界。把$\frac14$与@prop:sadj-inverse-square中当$q = -c/x^2$时的指数@eq:sadj-inverse-square-exponents联系起来。
:::

::: exercise exr:krel-strong-not-spectrum {level=3}
设$A_n = \frac1n M_x$在$L^2(\mathbb{R})$上，且$A = 0$。证明$A_n \to A$按强预解收敛意义成立，但对所有$n$都有$\sigma(A_n) = \mathbb{R}$，且$\sigma(A) = \{ 0 \}$。在强收敛下，@thm:krel-spectral-continuity的哪一部分不再成立？
:::

::: exercise exr:krel-atoms {level=4 source=kato1951}
设
$$ H = \sum_{j=1}^N \Big( -\Delta_j - \frac{Z}{|x_j|} \Big) + \sum_{j < k} \frac{1}{|x_j - x_k|} \quad \text{on } L^2(\mathbb{R}^{3N}) , $$
其中$x_j \in \mathbb{R}^3$，且$Z > 0$。证明势能的每一项相对于$-\Delta$在$H^2(\mathbb{R}^{3N})$上都有相对界$0$：在变量$x_j$中应用@eq:krel-kato-bound，使用$\lVert \Delta_j u \rVert \le \lVert \Delta u \rVert$，对于$|x_j - x_k|^{-1}$先做变量替换。由此推出$H$在$H^2(\mathbb{R}^{3N})$上是自伴的，并且有下界。
:::

::: exercise exr:krel-divergence {level=4 source=benderwu1969}
本德和吴[@benderwu1969]发现了@eq:krel-bender-wu的增长规律。

1. 利用@alg:krel-bender-wu，对$k \le 30$计算$E_k$，并将$E_{k+1}/E_k$与$-\frac32 (k + \frac12)$比较。
2. 假设@eq:krel-bender-wu，证明该级数的收敛半径为$0$。
3. 设 $u_t(x) = g_0(x - t)$。证明 $\langle u_t, H_{osc} u_t \rangle + \beta \lVert x^2 u_t \rVert^2 = 1 + t^2 + \beta (t^4 + 3t^2 + \frac34)$，因此对于 $\beta < 0$，其形式无下界。
:::

::: exercise exr:krel-ground-states {level=2 compute=true}
用`examples/N12/perturbation`中的函数`GroundState`，取$\beta = 0.02, 0.04, \ldots, 1$时的$60$个函数，计算$E(\beta)$。与@eq:krel-anharmonic-series的$1$阶、$2$阶和$3$阶部分和比较。对每一阶，找出网格上满足误差小于$10^{-3}$所允许到达的最大$\beta$。
:::

::: exercise exr:krel-lean-step {level=2 lean=true}
用Lean配合Mathlib证明@prop:krel-relative-resolvent的第一部分中的实数步骤：对于$a, b, x, y \ge 0$和$\mu > 0$，
$$ a x + b y \le \Big( a + \frac{b}{\mu} \Big) \sqrt{x^2 + \mu^2 y^2} , $$
其中`Real.le_sqrt`和`nlinarith`。利用$x = \lVert A u \rVert$和$y = \lVert u \rVert$，说明它为什么能推出$\lVert B u \rVert \le (a + b/\mu) \lVert (A - i\mu) u \rVert$。
:::

## 谈谈它

- Kato-Rellich 定理要求相对界小于$1$，KLMN 定理要求形式界小于$1$。哪一个能处理更多势能？各自给出的定义域是什么？
- 一个收敛半径为$0$的级数给了薛定谔正确的斯塔克位移。这个级数在什么意义上是正确的？
- 项目：利用`GroundState`计算$-\frac{d^2}{dx^2} + x^4$的前五个特征值，并与WKB方法给出的值$\big( \frac{\pi}{2K} (n + \frac12) \big)^{4/3}$进行比较，其中$K = \int_0^1 (1 - t^4)^{1/2} \, dt$。
