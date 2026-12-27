---
title: $L^2$的变换
---

一个保持范数的线性映射，若在稠密子空间上定义，则可延拓至闭包。此处子空间是$\mathcal{S}(\mathbb{R}^n)$，闭包是$L^2(\mathbb{R}^n)$，该延拓是平方可积函数的变换。

映射$f \mapsto \hat f$从$\mathcal{S}(\mathbb{R}^n)$到$L^2(\mathbb{R}^n)$满足$\lVert \hat f - \hat g \rVert_2 = \lVert f - g \rVert_2$由@thm:plch-schwartz，因此对$L^2$的距离而言是均匀连续的。施瓦茨空间在$L^2(\mathbb{R}^n)$中是稠密的，且$L^2(\mathbb{R}^n)$是完备的（@thm:lsp-riesz-fischer）。由@thm:cmpl-extension可知，存在唯一一个从$L^2(\mathbb{R}^n)$到自身的连续映射，它在$\mathcal{S}(\mathbb{R}^n)$上与$f \mapsto \hat f$一致（@fig:plch-extension）。

::: definition def:plch-transform-l2 (傅里叶-普朗歇尔变换)
**傅里叶-普朗歇尔变换** 是连续映射 $\mathcal{F} \colon L^2(\mathbb{R}^n) \to L^2(\mathbb{R}^n)$，在 $\mathcal{F} f = \hat f$ 下对 $f \in \mathcal{S}(\mathbb{R}^n)$ 成立。若 $f_k \in \mathcal{S}(\mathbb{R}^n)$ 且 $\lVert f_k - f \rVert_2 \to 0$，则 $\mathcal{F} f$ 是 $L^2$ 中 $\hat f_k$ 的极限。
:::

::: lean def:plch-transform-l2
:::

::: figure fig:plch-extension {fig=n8-plch-extension width=0.85}
延拓。 Schwartz 函数 $f_k \to f$ 在相同互距离处有变换 $\hat f_k$，因此这些变换收敛，其极限是 $\mathcal{F} f$。
:::

::: theorem thm:plch-plancherel (普朗歇尔定理)
1. $\mathcal{F}$是$L^2(\mathbb{R}^n)$上的单位算子：它线性且满射，且对所有$f, g$满足$\langle \mathcal{F} f, \mathcal{F} g \rangle = \langle f, g \rangle$。特别地，$\lVert \mathcal{F} f \rVert_2 = \lVert f \rVert_2$成立。它的逆是$g \mapsto \check g$从$\mathcal{S}(\mathbb{R}^n)$上的连续延拓。
2. 若$f \in L^1(\mathbb{R}^n) \cap L^2(\mathbb{R}^n)$，则$\mathcal{F} f = \hat f$几乎处处成立。
:::

::: proof
第一部分：将$f_k \to f$和$g_k \to g$代入$L^2$，并利用$f_k, g_k \in \mathcal{S}(\mathbb{R}^n)$，令$a, b \in \mathbb{C}$。则有$a f_k + b g_k \to a f + b g$，所以$\mathcal{F}(a f + b g)$是$a \hat f_k + b \hat g_k$的极限，即$a \mathcal{F} f + b \mathcal{F} g$。内积在$L^2 \times L^2$上是连续的，由柯西-施瓦茨不等式可知。因此，$\langle \hat f_k, \hat g_k \rangle = \langle f_k, g_k \rangle$（@thm:plch-schwartz）的极限得到$\langle \mathcal{F} f, \mathcal{F} g \rangle = \langle f, g \rangle$。

同样地，$g \mapsto \check g$可推广为$L^2(\mathbb{R}^n)$上的连续线性映射$\mathcal{G}$，因为$\lVert \check g \rVert_2 = \lVert g \rVert_2$在$\mathcal{S}(\mathbb{R}^n)$上成立。由傅里叶逆变换可知，$\mathcal{G} \mathcal{F} f = f$与$\mathcal{F} \mathcal{G} f = f$对$f \in \mathcal{S}(\mathbb{R}^n)$成立。两边在$f$上均连续，且在稠密集上相等，因此在$L^2(\mathbb{R}^n)$上相等。故$\mathcal{F}$是双射，其逆为$\mathcal{G}$。

第二部分：设 $f \in L^1 \cap L^2$。由占优收敛性（@thm:mct-dominated），$g_k = f \, \mathbf{1}_{\{|x| \le R_k\}}$满足 $\lVert f - g_k \rVert_1 < \frac1k$ 和 $\lVert f - g_k \rVert_2 < \frac1k$，对某个合适的 $R_k$ 成立。设 $\varphi$ 为一个平滑函数核（@def:lsp-mollifier）。由 @prop:lsp-mollify 对于 $p = 1$ 和 $p = 2$，存在某个 $r_k > 0$，使得 $f_k = g_k * \varphi_{r_k}$ 在两个范数下均接近 $g_k$，误差不超过 $\frac1k$。函数 $f_k$ 具有紧支集，并且由 @thm:mct-parameter-derivative 可知其所有阶导数均存在，如同在 @prop:ftr-schwartz-dense 的证明中所示。因此 $f_k \in \mathcal{S}(\mathbb{R}^n)$，且 $f_k \to f$ 在 $L^1$ 和 $L^2$ 中成立。

现在每个 $\xi$ 对应一个 $|\hat f_k(\xi) - \hat f(\xi)| \le \lVert f_k - f \rVert_1$，因此在每个点上都有 $\hat f_k \to \hat f$。此外，$\hat f_k \to \mathcal{F} f$ 出现在 $L^2$ 中。由 @prop:lsp-modes 和 @prop:lsp-riesz-subsequence 可知，$(\hat f_k)$ 的一个子列几乎处处收敛于 $\mathcal{F} f$。因此，$\mathcal{F} f = \hat f$ 几乎处处成立。
:::

::: lean thm:plch-plancherel
:::

这是**普朗歇尔定理**。根据第1部分，$\mathcal{F}$是A2意义下的酉算子，现在作用于无限维空间。第1部分实现了N7的承诺，即N8将证明此结论。由第2部分，我们可以将$\hat f$写作$\mathcal{F} f$而不会产生混淆，我们通常如此表述。

第二部分并非自动成立。变换$\mathcal{F} f$是一类几乎处处相等、在某点无定义的函数，而第二部分指出，这类函数包含连续函数$\hat f$。

## 变换作为极限

对于$f \in L^2$，积分$\int f(x) e^{-2\pi i x \cdot \xi} \, dx$可能发散，但其截断形式在$L^2$中收敛。

::: proposition prop:plch-limit (变换作为积分的极限) {lean="none: Mathlib defines the transform on L2 by density from Schwartz functions and has no truncated integrals converging to it"}
设 $f \in L^2(\mathbb{R}^n)$，对于 $R > 0$ 设
$$ F_R(\xi) = \int_{|x| \le R} f(x) \, e^{-2\pi i x \cdot \xi} \, dx . $$
然后$F_R(\xi)$对每一个$\xi$都有定义，且$\lVert F_R - \mathcal{F} f \rVert_2 \to 0$为$R \to \infty$。
:::

::: proof
设 $f_R = f \, \mathbf{1}_{\{|x| \le R\}}$，设 $B_R$为半径为 $R$的球。由 Hölder 不等式，使用 $p = 2$（@thm:lsp-holder），得 $\lVert f_R \rVert_1 \le m(B_R)^{1/2} \lVert f \rVert_2$，因此 $f_R \in L^1 \cap L^2$成立，且 $F_R = \hat f_R$处处有定义。由 @thm:plch-plancherel的第2部分，$F_R = \mathcal{F} f_R$几乎处处成立。由第1部分，$\lVert F_R - \mathcal{F} f \rVert_2 = \lVert f_R - f \rVert_2$成立。该式在 $0$处收敛，因为 $|f - f_R|^2 \le |f|^2$且 $f_R \to f$在每一点上成立。
:::

取第6.1节的函数$s(x) = \frac{\sin \pi x}{\pi x}$，带$n = 1$。由@prop:plch-limit，将$\hat s_R \to \mathcal{F} s$代入$L^2$。由@prop:ftr-dirichlet-integral中盒子的反演，得$\hat s_R(\xi) \to \chi(\xi)$对$\xi \ne \pm\frac12$成立。一个序列$R_k \to \infty$存在一个子列，沿该子列$\hat s_{R_k} \to \mathcal{F} s$几乎处处成立，由@prop:lsp-riesz-subsequence。因此$\mathcal{F} s = \chi$，即第6.1节所期望的变换。由@thm:plch-plancherel的第一部分，
$$ \lVert \hat s_R - \chi \rVert_2^2 = \lVert s_R - s \rVert_2^2 = 2 \int_R^\infty \frac{\sin^2 \pi x}{\pi^2 x^2} \, dx \approx \frac{1}{\pi^2 R} , $$
由于$\sin^2$的均值为$\frac12$。这给出了$0.2251$、$0.1125$和$0.0563$，对应于$R = 2$、$8$和$32$，与第6.1节中的精确值$0.2237$、$0.1125$和$0.0563$不符。

该命题以立方体$[-R, R]^n$代替球体，证明方法相同。它并未说明$F_R(\xi) \to \mathcal{F} f(\xi)$对几乎每一个$\xi$成立。这是卡尔松定理（@rem:fejr-carleson）在傅里叶级数中所解答的问题，而本章并不需要这一结论。

::: check chk:plch-extension
1. 为何一个范数空间的映射$T$在$\lVert T f - T g \rVert = \lVert f - g \rVert$下是均匀连续的？
2. 设 $f = \mathbf{1}_{[0, 1]}$。$\mathcal{F} f$是多少？
3. 利用@thm:plch-plancherel和$\mathcal{F} s = \chi$中的第1部分计算$\int s(x) \, \frac{\sin 2\pi x}{2\pi x} \, dx$，其中$s(x) = \frac{\sin \pi x}{\pi x}$。
:::
