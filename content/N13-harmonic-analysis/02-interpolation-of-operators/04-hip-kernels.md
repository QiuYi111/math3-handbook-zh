---
title: 核
---

许多算子具有形式为 $Tf(y) = \int_X K(y, x) f(x) \, d\mu(x)$ 且其核为可测函数 $K$ 的结构。对 $K$ 的界说明了关于 $T$ 的什么信息？

::: corollary cor:hip-young (杨不等式) {lean="none: Mathlib has convolution but not Young's inequality for its norms"}
设 $1 \le p, q, r \le \infty$ 与 $1 + \frac1q = \frac1p + \frac1r$。若 $f \in L^p(\mathbb{R}^n)$ 且 $g \in L^r(\mathbb{R}^n)$，则 $f * g$ 几乎处处存在，且 $\lVert f * g \rVert_q \le \lVert f \rVert_p \lVert g \rVert_r$。
:::

::: proof
固定 $g \in L^r$，并令 $Tf = f * g$。由 @prop:lsp-young-convolution，$T$从 $L^1$ 到 $L^r$ 的范数至多为 $\lVert g \rVert_r$，且积分几乎处处绝对收敛。由霍尔德不等式，$|f * g| \le \lVert f \rVert_{r'} \lVert g \rVert_r$ 处处成立，因此 $T$ 从 $L^{r'}$ 到 $L^\infty$ 的范数至多为 $\lVert g \rVert_r$。故 $T$ 在 $L^1 + L^{r'}$ 上是线性的。参数分别为 $\theta$ 的两个点之间，是
$$ \frac1p = 1 - \theta + \frac{\theta}{r'} = 1 - \frac{\theta}{r} , \qquad \frac1q = \frac{1 - \theta}{r} = \frac1p + \frac1r - 1 . $$
对于$0 \le \theta \le 1$，这给出满足$1 \le p \le r'$的每个$p$，且这些就是所有使某个$q$存在的指数。因此@thm:hip-riesz-thorin证明了该命题。
:::

## 舒尔检验

下一个检验用到两个权函数，正如@prop:bop-schur在$L^2$上所做的那样。

::: proposition prop:hip-schur ($L^p$上的舒尔检验) {lean="none: Mathlib has no Schur test for integral operators"}
设$\mu$和$\nu$是$\sigma$-有限的，设$K$在$Y \times X$上可测，并设$1 < p < \infty$。假设存在$X$上的可测函数$u > 0$、$Y$上的可测函数$v > 0$，以及常数$A, B$，使得
$$ \int_X |K(y, x)| \, u(x)^{p'} d\mu(x) \le A^{p'} v(y)^{p'} , \qquad \int_Y |K(y, x)| \, v(y)^{p} \, d\nu(y) \le B^{p} \, u(x)^{p} $$
对几乎每个$y$和几乎每个$x$成立。那么，若$f \in L^p(\mu)$，则$\int_X K(y, x) f(x) \, d\mu(x)$对几乎每个$y$绝对收敛，且核为$K$的算子$T$满足$\lVert Tf \rVert_p \le A B \lVert f \rVert_p$。
:::

这就是**舒尔检验**。证明把被积函数拆成$|K|^{1/p'} u \cdot |K|^{1/p} u^{-1} |f|$，并用霍尔德不等式和托内利定理（@exr:hip-schur）。取$u = v = 1$。若$\int |K(y, x)| \, d\mu(x) \le A_\infty$对几乎每个$y$成立，且$\int |K(y, x)| \, d\nu(y) \le A_1$对几乎每个$x$成立，则$L^p$上的范数至多为$A_\infty^{1/p'} A_1^{1/p}$，正如@thm:hip-riesz-thorin中所述。这些权函数在这些积分发散时很有用。

::: proposition prop:hip-hilbert-kernel (核 $\frac{1}{x + y}$) {lean="none: Mathlib has neither this operator nor its norm"}
设 $1 < p < \infty$。算子 $Tf(y) = \int_0^\infty \frac{f(x)}{x + y} \, dx$在 $L^p(0, \infty)$上有界，其范数恰好为 $\frac{\pi}{\sin(\pi/p)}$。
:::

::: proof
*上界。* 核是齐次的：对$0 < a < 1$，作代换 $x = y t$，并在@eq:res-keyhole中以$1 - a$代替$a$，由于$\sin \pi (1 - a) = \sin \pi a$，可得
$$ \int_0^\infty \frac{x^{-a}}{x + y} \, dx = y^{-a} \int_0^\infty \frac{t^{-a}}{1 + t} \, dt = \frac{\pi}{\sin \pi a} \, y^{-a} . $$
我们在@prop:hip-schur中使用$u(x) = v(x) = x^{-1/(p p')}$。于是$u^{p'} = x^{-1/p}$和$v^p = y^{-1/p'}$。当取$A^{p'} = \frac{\pi}{\sin(\pi/p)}$和$B^p = \frac{\pi}{\sin(\pi/p')}$时，这两个条件成立。这两个数相等，因为$\frac{\pi}{p'} = \pi - \frac{\pi}{p}$。所以$AB = \frac{\pi}{\sin(\pi/p)}$。

*下界。* 设 $N > 1$, $f(x) = x^{-1/p} 1_{(1,N)}(x)$ 和 $h(y) = y^{-1/p'} 1_{(1,N)}(y)$。则 $\lVert f \rVert_p^p = \lVert h \rVert_{p'}^{p'} = \log N$，所以 $\lVert T \rVert \ge \frac{1}{\log N} \int (Tf) h \, dy$。代入 $x = yt$，再代入 $y = N^s$。这得到
$$ \frac{1}{\log N} \int_1^N \! \int_{1/y}^{N/y} \frac{t^{-1/p}}{1 + t} \, dt \, \frac{dy}{y} = \int_0^1 \int_{N^{-s}}^{N^{1-s}} \frac{t^{-1/p}}{1 + t} \, dt \, ds . $$
对每个$s \in (0, 1)$，当$N \to \infty$时，内区间增大到$(0, \infty)$。由单调收敛定理，右边趋于$\frac{\pi}{\sin(\pi/p)}$。
:::

@exr:hip-hilbert-compute讨论@thm:bop-hilbert-inequality在$\ell^p$上的希尔伯特矩阵。

::: example ex:hip-hardy (哈代算子)
设$Hf(y) = \frac1y \int_0^y f(x) \, dx$在$(0, \infty)$上，是$f$在$(0, y)$上的平均值。其核为$\frac1y 1_{\{x < y\}}$。设$1 < p < \infty$。我们有$Hf(y) = \int_0^1 f(ty) \, dt$，且函数$y \mapsto f(ty)$的范数为$t^{-1/p} \lVert f \rVert_p$。因此由闵可夫斯基积分不等式（在@exr:hip-beckner的解答中证明），得$\lVert Hf \rVert_p \le \int_0^1 t^{-1/p} \, dt \, \lVert f \rVert_p = p' \, \lVert f \rVert_p$。这就是哈代不等式。@exr:hip-hardy用舒尔检验证明了它，并表明$p'$是最佳常数。
:::

::: check chk:hip-kernels
1. 若$f \in L^{3/2}(\mathbb{R}^n)$且$g \in L^{6/5}(\mathbb{R}^n)$，杨不等式能界定$f * g$的$q$有哪些？
2. 若一个矩阵的元素都至少为$0$，且行和至多为$2$、列和至多为$8$，估计它在$\ell^3$上的范数。
3. 核为$\frac{1}{x + y}$的算子在$L^4(0, \infty)$上的范数是多少？
:::
