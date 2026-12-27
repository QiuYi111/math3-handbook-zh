---
title: 高斯空间
---

具有标准高斯向量的运算律 $\gamma^n$ 的空间 $\mathbb{R}^n$ 称为高斯空间。对于 $g$ 的线性函数，我们知道其分布。对于一般的 Lipschitz 函数，其证明利用了高斯分布在旋转下的不变性。

::: theorem thm:cms-gauss (高斯集中不等式) {lean="none: Mathlib has Fernique's theorem but no bound for Lipschitz functions"}
设$f : \mathbb{R}^n \to \mathbb{R}$在$L$下是$L > 0$-Lipschitz的。则$f(g)$可积。
$$ \mathbb{E} \exp\big( \lambda (f(g) - \mathbb{E} f(g)) \big) \le e^{\pi^2 L^2 \lambda^2 / 8} \qquad (\lambda \in \mathbb{R}) , $$ {#eq:cms-gauss-mgf}
且对所有 $t \ge 0$
$$ \mathbb{P}\big( f(g) - \mathbb{E} f(g) \ge t \big) \le \exp\Big( -\frac{2t^2}{\pi^2 L^2} \Big) . $$ {#eq:cms-gauss}
:::

这就是**高斯集中不等式**。函数$-f$也是$L$-利普希茨的，所以下尾有相同的界，且$\mathbb{P}(\lvert f(g) - \mathbb{E} f(g) \rvert \ge t) \le 2 \exp(-2t^2/(\pi^2L^2))$。界中不出现维数$n$。常数$2/\pi^2 = 0.203$不是最好的：线性函数$f(x) = x_1$表明常数不可能超过$\frac12$，第5章将证明取$\frac12$的定理。

## 光滑函数就够了

证明用到$f$的梯度，但利普希茨函数并非每一点都有梯度。所以我们先用一小团高斯云对$f$取平均。

::: lemma lem:cms-smoothing (高斯磨光) {lean="none: Mathlib has convolutions, but not this statement"}
设$f : \mathbb{R}^n \to \mathbb{R}$是$L$-利普希茨函数，设$\varepsilon > 0$，并令$f_\varepsilon(x) = \mathbb{E} f(x + \varepsilon g)$。

1. 函数$f_\varepsilon$是有限的，且有各阶连续偏导数。
2. 它是$L$-利普希茨的，所以$\lvert \nabla f_\varepsilon(x) \rvert \le L$对每个$x$成立。
3. 对每一个$x$，都有$\lvert f_\varepsilon(x) - f(x) \rvert \le \varepsilon L \, \mathbb{E} \lvert g \rvert \le \varepsilon L \sqrt n$。
:::

::: proof
由$\lvert f(x + \varepsilon g) - f(x) \rvert \le \varepsilon L \lvert g \rvert$和$\mathbb{E} \lvert g \rvert \le (\mathbb{E} \lvert g \rvert^2)^{1/2} = \sqrt n$可知均值有限，因此第3部分成立。对于第2部分，$\lvert f_\varepsilon(x) - f_\varepsilon(y) \rvert \le \mathbb{E} \lvert f(x + \varepsilon g) - f(y + \varepsilon g) \rvert \le L \lvert x - y \rvert$。梯度存在时，其长度是最大的方向导数；而每个方向导数都是绝对值不超过$L$的商的极限。

对于第1部分，将变量$x$代入密度$p(z) = (2\pi\varepsilon^2)^{-n/2} e^{-\lvert z \rvert^2/(2\varepsilon^2)}$，得$f_\varepsilon(x) = \int f(y) \, p(y - x) \, dy$。函数$p(y - x)$关于$x$的任意阶偏导数为$q(y - x) \, p(y - x)$乘以一个多项式$q$。令$\lvert x \rvert < R$。则$\lvert y \rvert^2 \le 2\lvert y - x \rvert^2 + 2R^2$，因此该导数的绝对值不超过$C' (1 + \lvert y \rvert)^k e^{-\lvert y \rvert^2/(4\varepsilon^2)}$，其中$C'$和$k$与$x$和$y$无关。它与$\lvert f(y) \rvert \le \lvert f(0) \rvert + L \lvert y \rvert$的乘积是可积的。因此，可以依次对每个变量在积分号下求导（@thm:mct-parameter-derivative）。由控制收敛定理，这些导数是连续的（@thm:mct-dominated）。
:::

## 旋转

设$h$是$g$的一个独立副本。我们沿从$h$到$g$的路径，比较$f(g)$与$f(h)$，而不与均值比较。直线上点的分布不同：中间的$\frac12(g + h)$太短。
$$ g_\varphi = h \cos\varphi + g \sin\varphi , \qquad \dot g_\varphi = - h \sin\varphi + g \cos\varphi \qquad (0 \le \varphi \le \tfrac\pi2) $$ {#eq:cms-rotation}
保持分布不变。对每个固定的$\varphi$，向量对$(g_\varphi, \dot g_\varphi)$是高斯向量$(h, g)$在$\mathbb{R}^{2n}$中经过正交矩阵作用后的像。因此，它与$(h, g)$同分布（@prop:lind-gaussian-linear）：点$g_\varphi$和速度$\dot g_\varphi$是相互独立的标准高斯向量。@fig:cms-rotation展示了平面上两点的路径。

::: figure fig:cms-rotation {fig=p8-cms-rotation width=0.72}
平面上两个点$h$和$g$，由@eq:cms-rotation从$h$到$g$的路径$g_\varphi$，以及在$\varphi = 30^\circ$处的速度$\dot g_\varphi$（乘以$\frac12$）。灰色线段分别连接$h$、$g$与原点。从$h$到$g$的虚线段是直线路径。其中点是$g_{45^\circ}$的$\frac1{\sqrt2}$倍，位于从$0$到该点的灰色虚线上。
:::

::: proof (@thm:cms-gauss的证明)
*可积性。* 由$\lvert f(x) \rvert \le \lvert f(0) \rvert + L \sum \lvert x_i \rvert$和$\mathbb{E} e^{a \lvert g_1 \rvert} \le 2e^{a^2/2}$，对每个$\lambda$，变量$e^{\lambda f(g)}$可积。$f(g)$也可积。

*第1步：光滑函数。* 设$f$具有连续偏导数且$\lvert \nabla f \rvert \le L$。由链式法则
$$ f(g) - f(h) = \int_0^{\pi/2} \langle \nabla f(g_\varphi), \dot g_\varphi \rangle \, d\varphi . $$ {#eq:cms-path}
测度$\frac2\pi d\varphi$是$[0, \frac\pi2]$上的概率测度。对指数函数应用詹森不等式（@prop:lsp-jensen），得
$$ \exp\big( \lambda (f(g) - f(h)) \big) \le \frac2\pi \int_0^{\pi/2} \exp\Big( \frac{\pi\lambda}2 \langle \nabla f(g_\varphi), \dot g_\varphi \rangle \Big) \, d\varphi . $$
取期望并与积分交换（@thm:fub-tonelli）。对固定的$\varphi$，向量$g_\varphi$和$\dot g_\varphi$相互独立。对$\nabla f(g_\varphi)$的每个固定值$v$，变量$\langle v, \dot g_\varphi \rangle$服从分布$N(0, \lvert v \rvert^2)$，且$\mathbb{E} \exp(\frac{\pi\lambda}2 \langle v, \dot g_\varphi \rangle) = e^{\pi^2\lambda^2 \lvert v \rvert^2/8} \le e^{\pi^2\lambda^2L^2/8}$。所以
$$ \mathbb{E} \exp\big( \lambda (f(g) - f(h)) \big) \le e^{\pi^2 L^2 \lambda^2/8} . $$ {#eq:cms-two-copies}

*第二步：从复制到均值。* 由独立性可知左边是 $\mathbb{E} e^{\lambda f(g)} \cdot \mathbb{E} e^{-\lambda f(h)}$。由詹森不等式可知第二个因子至少为 $e^{-\lambda \mathbb{E} f(h)} = e^{-\lambda \mathbb{E} f(g)}$。因此对光滑的 $f$ 有 @eq:cms-gauss-mgf。

*第3步：所有利普希茨函数。* 设$f_\varepsilon$为@lem:cms-smoothing的函数。它们是光滑的，具有$\lvert \nabla f_\varepsilon \rvert \le L$，因此@eq:cms-gauss-mgf对它们成立。由于$\lvert f_\varepsilon - f \rvert \le \varepsilon L \sqrt n$处处成立，它也对$f$成立，且右边多出因子$e^{2 \lvert \lambda \rvert \varepsilon L \sqrt n}$。设$\varepsilon \to 0$，其中$n$为固定值。

*第4步：尾部。* 由切诺夫界（@thm:chernoff-bound），式@eq:cms-gauss中的概率对每个$\lambda \ge 0$至多为$\exp(-\lambda t + \pi^2L^2\lambda^2/8)$。取$\lambda = 4t/(\pi^2L^2)$即得结论。
:::

由@thm:sgv-equivalence，定理断言$\lVert f(g) - \mathbb{E} f(g) \rVert_{\psi_2} \le CL$（@exr:cms-psi2-lipschitz）。

::: example ex:cms-maximum (最大坐标)
设 $f(x) = \max_i x_i$。对每个 $i$，都有 $x_i \le y_i + \lvert x - y \rvert \le f(y) + \lvert x - y \rvert$，因此 $f$是 $1$-Lipschitz。故对任意 $n$，有 $\mathbb{P}( \lvert f(g) - \mathbb{E} f(g) \rvert \ge t ) \le 2 e^{-2t^2/\pi^2}$。均值增长如 $\sqrt{2 \log n}$（@prop:sgv-gaussian-maximum），而波动保持有界。数值积分得到 $n = 10$、$1{,}000$ 和 $10^6$ 的标准差分别为 $0.587$、$0.351$ 和 $0.248$。这些值甚至在减小。该定理仅使用Lipschitz常数，因而无法察觉这一点。
:::

同样的论证也适用于相关的变量。设$X = Ag$为均值为$0$且$\sigma^2 = \max_i \operatorname{Var}(X_i)$的高斯向量。矩阵$A$的各行$a_i$满足$\lvert a_i \rvert \le \sigma$，因此$x \mapsto \max_i \langle a_i, x \rangle$是$\sigma$-利普希茨的。若$\sigma > 0$，则
$$ \mathbb{P}\big( \big\lvert \max_i X_i - \mathbb{E} \max_i X_i \big\rvert \ge t \big) \le 2 \exp\Big( -\frac{2t^2}{\pi^2\sigma^2} \Big) . $$ {#eq:cms-gaussian-maximum}
第12章利用该定理来处理高斯过程的上确界。

::: check chk:cms-gauss
1. 设$A$为$n \times n$矩阵，算子范数为$\lVert A \rVert$。$x \mapsto \lvert Ax \rvert$的最小利普希茨常数是多少？
2. 证明中哪里用到了$g$和$h$相互独立？
3. 证明的哪一步对直线路径$(1 - s) h + s g$不成立？
:::
