---
title: 函数与乘子的乘积
---

谱论中的许多算子是某个函数$x$与某个函数$-\Delta$的乘积，例如$\mathbf{1}_U e^{t\Delta}$。第二个因子是乘子$T_g$（@def:fpde-multiplier）。

设$f, g \in L^2(\mathbb{R}^n)$，并设$\check g(x) = \int e^{2\pi i x \cdot \xi} g(\xi) \, d\xi$，这是@thm:plch-plancherel意义下的逆变换。对$u \in L^2(\mathbb{R}^n)$，乘积$g \hat u$可积，因此$T_g u(x) = \int e^{2\pi i x \cdot \xi} g(\xi) \hat u(\xi) \, d\xi$是有界函数，我们令$(f(x) T_g) u = f \cdot T_g u$。由普朗歇尔定理，
$$ T_g u(x) = \int \check g(x - y) \, u(y) \, dy . $$ {#eq:trid-tg-kernel}

::: proposition prop:trid-kss-two (希尔伯特-施密特情形)
设 $f, g \in L^2(\mathbb{R}^n)$。则 $f(x) T_g$是核为 $f(x) \check g(x - y)$的积分算子，它是一个希尔伯特-施密特算子，且
$$ \lVert f(x) T_g \rVert_{\mathcal{S}_2} = \lVert f \rVert_2 \, \lVert g \rVert_2 . $$ {#eq:trid-kss-two}
:::

::: proof
核是@eq:trid-tg-kernel乘以$f(x)$。根据托内利定理（@thm:fub-tonelli）和普朗歇尔定理，其平方可积为$\int |f(x)|^2 \lVert \check g \rVert_2^2 \, dx = \lVert f \rVert_2^2 \lVert g \rVert_2^2$。@thm:cst-hilbert-schmidt-kernel的证明在$L^2(\mathbb{R}^n)$上代替$L^2[0, 1]$成立：具有核$k \in L^2(\mathbb{R}^n \times \mathbb{R}^n)$的积分算子是希尔伯特-施密特算子，其范数为$\lVert T_k \rVert_{HS} = \lVert k \rVert_2$。结合@prop:cst-hs-compact，这就得到@eq:trid-kss-two。
:::

例如，$f(x) e^{t\Delta}$是$g = \hat K_t$的情况，所以$\lVert f(x) e^{t\Delta} \rVert_{\mathcal{S}_2}^2 = \lVert f \rVert_2^2 \int e^{-8\pi^2 t |\xi|^2} d\xi = (8\pi t)^{-n/2} \lVert f \rVert_2^2$。对于其他$p$，范数仅有上界。

::: theorem thm:trid-kss (兰兰-本-小金不等式)
设 $2 \le p < \infty$ 和 $f, g \in L^p(\mathbb{R}^n)$。则 $f(x) T_g \in \mathcal{S}_p$ 和 $\lVert f(x) T_g \rVert_{\mathcal{S}_p} \le \lVert f \rVert_p \, \lVert g \rVert_p$。对于 $g \notin L^2$，首先在 $u$ 的稠密子集上，定义算子 $f(x) T_g$ 为 $u \mapsto f \cdot T_g u$，其中 $\hat u$ 有界且具有紧支集。声称该算子可扩展为 $\mathcal{S}_p$ 中的算子，并保持该范数。
:::

这就是**Kato-Seiler-Simon 不等式**[@simon2005，定理4.1]。在$p = 2$处它是@eq:trid-kss-two，在$p = \infty$处它是有界函数的界$\lVert f T_g \rVert \le \lVert f \rVert_\infty \lVert g \rVert_\infty$。证明用复插值（N13）连接两端。若用其他书中的变换$e^{-ix \cdot \xi}$，即$g(-i\nabla) = T_{g(2\pi \cdot)}$，常数变为$(2\pi)^{-n/p}$。

::: check chk:trid-kss
1. 计算$\lVert \mathbf{1}_{[0, 1]}(x) \, T_{\mathbf{1}_{[-1, 1]}} \rVert_{\mathcal{S}_2}$在$L^2(\mathbb{R})$上，并求其核。
2. 对于哪些$p$，@thm:trid-kss把$\mathbf{1}_{B}(x) (-\Delta + 1)^{-1}$映入$L^2(\mathbb{R}^3)$上的$\mathcal{S}_p$，其中$B$是单位球？
:::
