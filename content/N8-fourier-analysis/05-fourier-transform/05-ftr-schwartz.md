---
title: 施瓦茨空间
---

由@eq:ftr-decay可知，$f$的导数使得$\hat f$衰减，而$f$的衰减使得$\hat f$有导数。具有这两种性质且对任意阶都成立的函数类，应当被变换保持。这就是施瓦茨空间。我们使用第5.3节的多指标记号。

::: definition def:ftr-schwartz (施瓦茨空间)
**施瓦茨空间** $\mathcal{S}(\mathbb{R}^n)$ 是指满足如下条件的函数 $f : \mathbb{R}^n \to \mathbb{C}$ 的集合：它具有所有阶导数，并且
$$ \lVert f \rVert_{\alpha, \beta} = \sup_{x \in \mathbb{R}^n} \big| x^\alpha \, \partial^\beta f(x) \big| < \infty $$ {#eq:ftr-seminorm}
对所有多重指标$\alpha$和$\beta$成立。其元素是**快速递减函数**。序列$f_k$在$\mathcal{S}(\mathbb{R}^n)$中收敛于$f$，当且仅当$\lVert f_k - f \rVert_{\alpha, \beta} \to 0$对所有$\alpha$和$\beta$成立。
:::

::: lean def:ftr-schwartz
:::

$\lVert \cdot \rVert_{\alpha, \beta}$是施瓦茨半范数。它们各自是一个半范数，且合起来能区分函数。N7 第12章一般性地研究带有这样一族半范数的空间（@def:lcvx-locally-convex）。这里我们只需要它们所定义的序列收敛。线性映射 $T$ 从$\mathcal{S}(\mathbb{R}^n)$到自身是连续的，当每个 $\lVert Tf \rVert_{\alpha, \beta}$ 至多是 $f$ 的有限个半范数乘以常数之和。这时$f_k \to f$推出$T f_k \to T f$。

这个条件表示$\partial^\beta f(x)$比$|x|$的任何幂都衰减得快。由于$(1 + |x|^2)^N$是单项式$x^{2\alpha}$的有限和，且$|x^\alpha| \le (1 + |x|^2)^{|\alpha|}$，它等价于
$$ \sup_{x} \, (1 + |x|^2)^N |\partial^\beta f(x)| < \infty \quad \text{for all } N \text{ and } \beta . $$ {#eq:ftr-schwartz-weight}
结合 $N = n$，这表明 $|\partial^\beta f(x)| \le C (1 + |x|^2)^{-n}$，而后者可用极坐标积分（@thm:cvar-polar）。所以每个 $\partial^\beta f$ 都位于 $L^1(\mathbb{R}^n)$ 中，每个 $x^\alpha \partial^\beta f$ 也是如此。

::: example ex:ftr-schwartz-members (属于与不属于的例子)
1. 高斯函数$e^{-\pi |x|^2}$属于$\mathcal{S}(\mathbb{R}^n)$。它的每个导数都是一个多项式乘以$e^{-\pi |x|^2}$，而对每个$N$，$|x|^N e^{-\pi |x|^2}$都是有界的。
2. 每个具有所有阶导数且紧支撑的函数都属于$\mathcal{S}(\mathbb{R}^n)$，因为每个$x^\alpha \partial^\beta f$都是连续的且紧支撑。我们用$C_c^\infty(\mathbb{R}^n)$表示这个空间。一个例子是@def:lsp-mollifier的光滑化函数$e^{-1/(1 - |x|^2)}$，当$|x| \ge 1$时取$0$。
3. 函数$\frac{1}{1 + x^2}$是光滑的，但$\frac{x^3}{1 + x^2}$无界，因此不是快速衰减的。函数$e^{-|x|}$衰减很快，但有拐角。
:::

这个空间是向量空间。它被导数$\partial^\beta$、乘以多项式、平移和调制以及乘积所保持。由莱布尼茨法则，$fg$的每个半范数至多是$f$与$g$的若干半范数乘积之和。这些运算都是连续的。

::: theorem thm:ftr-schwartz-invariant (变换保持施瓦茨空间)
设$f \in \mathcal{S}(\mathbb{R}^n)$。则$\hat f \in \mathcal{S}(\mathbb{R}^n)$，且对所有多重指标$\alpha$和$\beta$，
$$ \xi^\alpha \, \partial^\beta \hat f(\xi) = \frac{(-2\pi i)^{|\beta|}}{(2\pi i)^{|\alpha|}} \, \widehat{g}(\xi) , \qquad g = \partial^\alpha \big( x^\beta f \big) . $$ {#eq:ftr-schwartz-rule}
映射$f \mapsto \hat f$把$\mathcal{S}(\mathbb{R}^n)$映到自身，它是线性且连续的。
:::

::: proof
对每个$\beta$，函数$x^\beta f$都属于$L^1$。由@prop:ftr-derivative的第2部分，应用$|\beta|$次，可知$\hat f$具有所有阶的连续导数，且$\partial^\beta \hat f$是$(-2\pi i x)^\beta f$的变换。该函数属于$\mathcal{S}(\mathbb{R}^n)$，所以它的所有导数都可积。由@eq:ftr-decay取$\partial^\alpha$，可知$(2\pi i \xi)^\alpha \partial^\beta \hat f$是$\partial^\alpha ((-2\pi i x)^\beta f)$的变换。这正是@eq:ftr-schwartz-rule。

由@thm:ftr-riemann-lebesgue，
$$ \lVert \hat f \rVert_{\alpha, \beta} \le (2\pi)^{|\beta| - |\alpha|} \, \lVert \partial^\alpha (x^\beta f) \rVert_1 \le C \sup_x \, (1 + |x|^2)^n \, |\partial^\alpha (x^\beta f)(x)| , $$
以$C = (2\pi)^{|\beta| - |\alpha|} \int (1 + |x|^2)^{-n} \, dx$为出发点。莱布尼茨法则将$\partial^\alpha (x^\beta f)$表示为有限个项$c \, x^{\beta'} \partial^{\alpha'} f$的和。展开$(1 + |x|^2)^n$后，右边至多是$f$的有限个半范数之和。因此，$\hat f$的每个半范数都是有限的，且该映射是连续的。
:::

::: lean thm:ftr-schwartz-invariant
:::

@fig:ftr-schwartz展示了三个衰减很快的函数及其变换。高斯函数是其自身的变换。由@prop:ftr-rules的第3和第4部分可知，$x e^{-\pi x^2}$的变换是奇函数且取纯虚值，而@exr:ftr-derivative-gaussian计算了它。mollifier 具有紧支集，但其变换没有。一个非零函数与其变换不可能都具有紧支集，因为具有紧支集的函数的变换可延拓为关于$\xi$的整函数。第11章将这一点作为帕莱-维纳定理加以证明。

::: figure fig:ftr-schwartz {fig=n8-ftr-schwartz width=0.95}
三个函数$\mathcal{S}(\mathbb{R})$（实线）及其变换（虚线），在$[-3, 3]$上。(a)$e^{-\pi x^2}$，其自身的变换。(b)$x e^{-\pi x^2}$及其变换的虚部；实部为$0$。(c) 抹平函数$\psi(x) = e^{-1/(1 - x^2)}$在$(-1, 1)$上的情形及其变换（通过数值积分计算），其中$\hat \psi(0) = \int \psi = 0.4440$，第一个零点接近$\xi = 0.80$。
:::

第5.6节表明，@thm:ftr-schwartz-invariant的映射是满射的，且其逆具有相同的结构。在$\mathcal{S}(\mathbb{R}^n)$上证明的定理可通过稠密性推广到更大的空间。稠密性在每一个$L^p$中成立，且具备$p < \infty$。

::: proposition prop:ftr-schwartz-dense (稠密性)
设 $1 \le p < \infty$。则 $C_c^\infty(\mathbb{R}^n)$，因而 $\mathcal{S}(\mathbb{R}^n)$在 $L^p(\mathbb{R}^n)$中是稠密的。
:::

::: proof
设$f \in L^p(\mathbb{R}^n)$和$\varepsilon > 0$。由@thm:lsp-dense知，存在连续函数$g$，具有紧支集且$\lVert f - g \rVert_p < \varepsilon$。设$\varphi$为抹平核。由@prop:lsp-mollify，对足够小的$r > 0$有$\lVert g * \varphi_r - g \rVert_p < \varepsilon$。函数$g * \varphi_r$具有紧支集。它具有各阶导数，因为由@thm:mct-parameter-derivative得$\partial^\beta (g * \varphi_r) = g * \partial^\beta \varphi_r$。所以当$2\varepsilon$小于$f$时$g * \varphi_r \in C_c^\infty(\mathbb{R}^n)$。最后$\mathcal{S}(\mathbb{R}^n) \subset L^p(\mathbb{R}^n)$：每个$f \in \mathcal{S}(\mathbb{R}^n)$有界且可积，且$|f|^p \le \lVert f \rVert_\infty^{p-1} |f|$。
:::

::: lean prop:ftr-schwartz-dense
:::

Mathlib 将 $\mathcal{S}(\mathbb{R}^n)$定义为 `SchwartzMap`，其半范数为 @eq:ftr-seminorm，变换是其上的连续线性映射。该章的注释中给出了相关名称。

::: check chk:ftr-schwartz
1. $x^3 e^{-\pi x^2}$是否在$\mathcal{S}(\mathbb{R})$中？是否在$e^{-\pi x^2} \sin(e^{x^2})$中？
2. 计算 $\lVert e^{-\pi x^2} \rVert_{1, 0}$，即 $|x| e^{-\pi x^2}$ 的上确界。
3. 设 $f \in \mathcal{S}(\mathbb{R}^2)$。使用 @eq:ftr-schwartz-rule将 $\xi_1 \, \partial_2 \hat f(\xi)$表示为由 $f$构成的函数的变换。
:::
