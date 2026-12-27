---
title: $L^p$上的变换
---

我们现在有两个关于变换的界。对$f \in L^1(\mathbb{R}^n)$，$\lVert \hat f \rVert_\infty \le \lVert f \rVert_1$，因为$|e^{-2\pi i x \cdot \xi}| = 1$。对$f \in L^2(\mathbb{R}^n)$，$\lVert \mathcal{F} f \rVert_2 = \lVert f \rVert_2$。介于$1$和$2$之间的指数由共轭指数$p' = \frac{p}{p - 1}$连接，满足$\frac1p + \frac{1}{p'} = 1$。

满足$1 < p < 2$的函数$f \in L^p(\mathbb{R}^n)$具有变换。将$f = f_1 + f_2$拆分，其中$f_1 = f \mathbf{1}_{\{|f| > 1\}}$和$f_2 = f \mathbf{1}_{\{|f| \le 1\}}$。则$|f_1| \le |f|^p$和$|f_2|^2 \le |f|^p$，所以$f_1 \in L^1$和$f_2 \in L^2$，并令$\mathcal{F} f = \hat f_1 + \mathcal{F} f_2$。另一种拆分给出同一函数，因为由@thm:plch-plancherel的第2部分，两种定义在$L^1 \cap L^2$上一致。下一个定理说明$\mathcal{F} f$能有多大。

::: theorem thm:plch-hausdorff-young (Hausdorff–Young 不等式) {lean="none: Mathlib has no Riesz-Thorin interpolation and no Hausdorff-Young inequality"}
设$1 \le p \le 2$和$f \in L^p(\mathbb{R}^n)$。则$\mathcal{F} f \in L^{p'}(\mathbb{R}^n)$和
$$ \lVert \mathcal{F} f \rVert_{p'} \le \lVert f \rVert_p . $$
:::

这个不等式称为 **Hausdorff–Young 不等式**。它的证明利用 M. Riesz 与 Thorin 定理，在$p = 1$和$p = 2$两种情形之间插值，该定理将在卷 N13 中证明。Titchmarsh 的书给出了一个证明@titchmarsh1937，注释部分介绍了它的历史。

对$\mathbb{R}$上的高斯函数$g(x) = e^{-\pi x^2}$，有$\hat g = g$和$\lVert g \rVert_p = p^{-1/(2p)}$。取$p = \frac43$和$p' = 4$时，
$$ \frac{\lVert \hat g \rVert_4}{\lVert g \rVert_{4/3}} = \frac{4^{-1/8}}{(4/3)^{-3/8}} = \frac{0.840896}{0.897735} = 0.936687 . $$
所以对$p = \frac43$，高斯函数使不等式严格成立，这与$p = 2$的情形不同。

## 只有指数 $p'$

假设对于所有$\lVert \hat f \rVert_q \le C \lVert f \rVert_p$，有$f \in \mathcal{S}(\mathbb{R}^n)$。设$f_\lambda(x) = f(\lambda x)$对于$\lambda > 0$成立。则$\lVert f_\lambda \rVert_p = \lambda^{-n/p} \lVert f \rVert_p$，且$\hat f_\lambda(\xi) = \lambda^{-n} \hat f(\xi / \lambda)$得出$\lVert \hat f_\lambda \rVert_q = \lambda^{-n + n/q} \lVert \hat f \rVert_q$。两边在所有$\lambda$下以相同方式缩放，当且仅当$-n + \frac{n}{q} = -\frac{n}{p}$，即$q = p'$。

满足$q = p'$且$p > 2$的数对也不成立。取$\mathbb{R}$上的线性调频信号$f_t(x) = e^{-\pi (1 - i t) x^2}$，其中$t$为实数。其模为$g$，所以$\lVert f_t \rVert_p = \lVert g \rVert_p$。由@thm:ftr-gaussian的高斯变换并对参数作解析延拓，得$\hat f_t(\xi) = (1 - i t)^{-1/2} e^{-\pi \xi^2 / (1 - i t)}$，其模为$(1 + t^2)^{-1/4} e^{-\pi \xi^2 / (1 + t^2)}$。计算得
$$ \frac{\lVert \hat f_t \rVert_{p'}}{\lVert f_t \rVert_p} = c_p \, (1 + t^2)^{\frac14 - \frac{1}{2p}} , $$ {#eq:plch-chirp}
其中$c_p$与$t$无关。对$p > 2$，指数为正，所以比值无界。对$p = 4$，该比值在$t = 10$、$100$和$1000$处分别为$1.9008$、$3.3761$和$6.0035$。线性调频信号把它的变换展宽到很宽的频带，却不改变$|f_t|$。@fig:plch-lp展示了这些指数。

::: figure fig:plch-lp {fig=n8-plch-lp width=0.55}
数对$(\frac1p, \frac1q)$的平方。界$\lVert \hat f \rVert_q \le C \lVert f \rVert_p$只可能在直线$\frac1p + \frac1q = 1$上成立。它从$L^1 \to L^\infty$到 Plancherel 定理所在的$(\frac12, \frac12)$在实线半边上成立，而在虚线半边上不成立。
:::

所以对$p > 2$，在$L^{p'}$的范数下没有这样的界。事实上，对$L^p$中满足$p > 2$的函数，其变换未必还是函数。第八章把这类函数当作缓增分布处理，在缓增分布的框架下变换总是有定义的。

::: check chk:plch-lp
1. 对$p = 1$和$p = 2$，Hausdorff–Young 不等式分别说明了什么？
2. 用尺度论证说明，不存在界$\lVert \hat f \rVert_2 \le C \lVert f \rVert_1$对$\mathcal{S}(\mathbb{R})$成立。
3. 为什么线性调频信号不违背$p = \frac43$中的定理？
:::
