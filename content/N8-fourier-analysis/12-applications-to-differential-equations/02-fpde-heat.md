---
title: 整个空间上的热方程
---

我们在$\mathbb{R}^n$上求解$t > 0$，其中$u_t = \Delta u$，$u = f$取在$t = 0$处。表中的因子是@eq:ftr-gauss-kernel中相应高斯函数（$\delta = 4\pi t$）的变换。

::: definition def:fpde-heat-kernel (热核)
$\mathbb{R}^n$上的**热核**是下面这族函数
$$ K_t(x) = \frac{1}{(4\pi t)^{n/2}} \, e^{-|x|^2/(4t)} , \qquad t > 0 , \qquad \text{with } \hat K_t(\xi) = e^{-4\pi^2 t |\xi|^2} . $$ {#eq:fpde-heat-kernel}
:::

::: lean def:fpde-heat-kernel
:::

::: proposition prop:fpde-heat-good-kernel (热核是一个良好的核函数) {lean="none: this library has only that the heat kernel is positive with integral `1`, not that its mass moves to `0`"}
1. $K_t > 0$且对每个$t > 0$有$\int_{\mathbb{R}^n} K_t = 1$。
2. 对每个$\delta > 0$，当$t \to 0$时$\int_{|x| \ge \delta} K_t(x) \, dx \to 0$。
3. 对$s, t > 0$，$K_s * K_t = K_{s + t}$。
4. 作为$x$和$t > 0$的函数，$K_t$各阶导数都存在，且$\partial_t K_t = \Delta K_t$。
:::

::: proof
积分是$\hat K_t(0) = 1$。第2部分中，代换$x = \sqrt t \, z$得到$\int_{|z| \ge \delta/\sqrt t} K_1(z) \, dz$，这是一个可积函数的尾部。对第3部分，由@thm:ftr-convolution，两边的变换都是$e^{-4\pi^2 (s + t) |\xi|^2}$，且两边连续，所以由@cor:ftr-injective处处相等。对第4部分，$\partial_j^2 K_t = \big( \frac{x_j^2}{4t^2} - \frac{1}{2t} \big) K_t$，而对$j$求和得到$\big( \frac{|x|^2}{4t^2} - \frac{n}{2t} \big) K_t = \partial_t K_t$。
:::

@fig:fpde-heat展示了直线上的核函数。宽度按$\sqrt t$增长。

::: figure fig:fpde-heat {fig=n8-fpde-heat width=0.8}
$\mathbb{R}$上的热核在时间$t = 0.01$、$0.1$和$1$处。在$0$处的高度分别为$2.821$、$0.892$和$0.282$，每个的积分都是$1$。
:::

下一个引理将@prop:lsp-mollify推广到不具有紧支集的核。它在这里用于$K = K_1$和$\varepsilon = \sqrt t$，因为$K_t(x) = \varepsilon^{-n} K_1(x/\varepsilon)$。

::: lemma lem:fpde-means (具有正核的平均值) {lean="none: Mathlib has no Lp and uniform convergence of means with a general positive kernel"}
设$K \ge 0$在$\mathbb{R}^n$上满足$\int K = 1$，且设$K_\varepsilon(x) = \varepsilon^{-n} K(x/\varepsilon)$对$\varepsilon > 0$成立。

1. 设 $f \in L^p(\mathbb{R}^n)$ 与 $1 \le p < \infty$。则 $\lVert K_\varepsilon * f \rVert_p \le \lVert f \rVert_p$，且 $K_\varepsilon * f \to f$ 在 $L^p$ 中为 $\varepsilon \to 0$。
2. 设$f$是有界可测函数。则$|K_\varepsilon * f| \le \sup |f|$。若$f$在$x_0$处连续，则当$(x, \varepsilon) \to (x_0, 0)$时$(K_\varepsilon * f)(x) \to f(x_0)$。若$f$是一致连续的，则$K_\varepsilon * f \to f$一致成立。
:::

::: proof
第一部分的界限来自杨不等式。由$y = \varepsilon z$可得$(K_\varepsilon * f)(x) - f(x) = \int K(z) \big( f(x - \varepsilon z) - f(x) \big) \, dz$。这里$K(z) \, dz$是一个概率测度，因此由詹森不等式和托尼利定理可知$\lVert K_\varepsilon * f - f \rVert_p^p$至多为$\int K(z) \, \lVert f(\cdot - \varepsilon z) - f \rVert_p^p \, dz$。对每一个$z$，范数趋于$0$（@prop:lsp-translation），其$p$次幂至多为$2^p \lVert f \rVert_p^p$。控制收敛定理完成证明。

第二部分。我们有$|(K_\varepsilon * f)(x) - f(x_0)| \le \int K(z) \, |f(x - \varepsilon z) - f(x_0)| \, dz$。被积函数至多为$2 \sup |f| \, K(z)$，且对每个$z$，当$(x, \varepsilon) \to (x_0, 0)$时它趋于$0$。控制收敛定理适用于每一个序列。如果$f$是一致连续的，则$\sup_x |f(x - \varepsilon z) - f(x)|$对每个$z$趋于$0$，同样的论证可得一致结论。
:::

## 解

对于$f \in \mathcal{S}'(\mathbb{R}^n)$，卷积$K_t * f$是第8章的函数$x \mapsto f(K_t(x - \cdot))$。如果$f \in L^p$，它是积分$\int K_t(x - y) f(y) \, dy$。

::: theorem thm:fpde-heat (整个空间上的热方程) {lean="none: Mathlib has no heat equation and no convolution of a tempered distribution with the heat kernel"}
设$f \in \mathcal{S}'(\mathbb{R}^n)$，且对$t > 0$有$u(\cdot, t) = K_t * f$。

1. 函数$u$在$\mathbb{R}^n \times (0, \infty)$上具有各阶导数，满足$u_t = \Delta u$，且$u(\cdot, t)$的变换为$e^{-4\pi^2 t |\xi|^2} \hat f$。
2. 当$t \to 0$时，在$\mathcal{S}'(\mathbb{R}^n)$中有$u(\cdot, t) \to f$。若$f \in \mathcal{S}(\mathbb{R}^n)$，则在$\mathcal{S}(\mathbb{R}^n)$中有$u(\cdot, t) \to f$。
3. 若$f \in L^p(\mathbb{R}^n)$，其中$1 \le p < \infty$，则$\lVert u(\cdot, t) \rVert_p \le \lVert f \rVert_p$，且在$L^p$中有$u(\cdot, t) \to f$。
4. 若$f \in L^\infty(\mathbb{R}^n)$，则$|u| \le \lVert f \rVert_\infty$，且对每个使$f$连续的点$x_0$，当$(x, t) \to (x_0, 0)$时$u(x, t) \to f(x_0)$。若$f$有界且一致连续，则$u(\cdot, t) \to f$一致成立。
:::

::: proof
计划是将第一部分的所有导数移到核上，第二部分在频率一侧证明，第三、第四部分则从引理推出。

第一部分。设$k(x, t; y) = K_t(x - y)$。$k$关于$x$、$t$和$y$的每一阶导数都是$x - y$的多项式和$\frac1t$的幂次之积，再乘以$k$。因此对紧集$M \subset \mathbb{R}^n \times (0, \infty)$上的$(x, t)$，对每个$m$都有它不超过$C_m (1 + |y|)^{-m}$。由泰勒公式，$k$关于$x_j$和$t$的差商，作为$y$的函数，趋于$\mathcal{S}(\mathbb{R}^n)$中的导数。泛函$f$在$\mathcal{S}(\mathbb{R}^n)$上连续。因此$u(x, t) = f(k(x, t; \cdot))$具有偏导数$f(\partial_{x_j} k)$和$f(\partial_t k)$。同样的步骤也适用于这些偏导数，所以$u$具有各阶导数。特别地，$u_t - \Delta u = f(\partial_t k - \Delta_x k) = 0$。变换是@prop:tdis-rules的第3部分。

第二部分。设$\psi \in \mathcal{S}(\mathbb{R}^n)$。我们断言在$\mathcal{S}(\mathbb{R}^n)$中有$\hat K_t \psi \to \psi$。对$0 < t \le 1$，有$|\hat K_t(\xi) - 1| \le 4\pi^2 t |\xi|^2$。$\hat K_t$的阶数至少为$1$的每一阶导数都是$t \, \hat K_t$乘以关于$t$和$\xi$的多项式。因此$\hat K_t - 1$的所有导数至多是$t$乘以$1 + |\xi|$的幂，再乘以一个常数，而莱布尼茨法则给出该断言。对$f \in \mathcal{S}(\mathbb{R}^n)$，它给出在$\mathcal{S}(\mathbb{R}^n)$中的$\hat u(\cdot, t) = \hat K_t \hat f \to \hat f$，而逆变换在该处连续（@thm:ftr-inversion的第1部分）。对$f \in \mathcal{S}'(\mathbb{R}^n)$，它给出$(\hat K_t \hat f)(\psi) = \hat f(\hat K_t \psi) \to \hat f(\psi)$，而@thm:tdis-isomorphism适用。

第3和第4部分是取$K = K_1$和$\varepsilon = \sqrt t$时的@lem:fpde-means。在零测集上改变$f$不会改变$K_t * f$，所以$\sup |f|$可以替换为$\lVert f \rVert_\infty$。
:::

第3部分对$p = \infty$不成立。每个$u(\cdot, t)$都是连续的，而连续函数的一致极限是连续的。所以$[-1, 1]$的指示函数不是它的$u(\cdot, t)$在$L^\infty$中的极限。

::: corollary cor:fpde-heat-smoothing (光滑化) {lean="none: Mathlib has no convolution of a tempered distribution with the heat kernel"}
设 $t > 0$。

1. 对每个$f \in \mathcal{S}'(\mathbb{R}^n)$，$K_t * f$是一个缓增函数，具有各阶导数。
2. 若$f \in L^p(\mathbb{R}^n)$，其中$1 \le p \le \infty$，则对所有$x$都有$|(K_t * f)(x)| \le (4\pi t)^{-n/(2p)} \lVert f \rVert_p$。
3. 若$f \ge 0$有界或可积，且几乎处处不恒为$0$，则对所有$x$都有$(K_t * f)(x) > 0$。
:::

::: proof
第1部分是@prop:tdis-convolution-smooth。对第2部分，设$q$是$p$的共轭指数。若$q < \infty$，则$\int K_t^q \le (\sup K_t)^{q - 1} \int K_t = (4\pi t)^{-n(q - 1)/2}$。所以$\lVert K_t \rVert_q \le (4\pi t)^{-n/(2p)}$，对$q = \infty$也成立，再由霍尔德不等式得证。在第3部分，被积函数$K_t(x - y) f(y)$在一个正测度集上为正。
:::

::: example ex:fpde-heat-box (热线段)
设$f = \mathbf{1}_{[-1, 1]}$是直线上的函数。则
$$ u(x, t) = \int_{-1}^{1} K_t(x - y) \, dy = \frac{1}{\sqrt \pi} \int_{(x - 1)/(2\sqrt t)}^{(x + 1)/(2\sqrt t)} e^{-s^2} \, ds . $$
在$x = 1$处，$t \to 0$的极限是$\frac12$，即两边的平均值。在中心处，为$u(0, 0.1) = 0.975$和$u(0, 1) = 0.520$。在$x = 3$和$t = 0.01$处，温度约为$10^{-45}$，但并非$0$：热量没有最大的传播速度。@fig:fpde-heat-solution展示了这些曲线。
:::

::: figure fig:fpde-heat-solution {fig=n8-fpde-heat-solution width=0.8}
初始温度是指示函数$[-1, 1]$（细线），曲线分别对应$t = 0.01$、$0.1$和$1$。在$x = 0$处的值为$1.000$、$0.975$和$0.520$。所有曲线下的面积都是$2$。
:::

## 唯一性

::: proposition prop:fpde-heat-uniqueness (多项式增长的唯一性) {lean="none: Mathlib has no heat equation and no uniqueness for it"}
设$T > 0$，且$u$在$\mathbb{R}^n \times [0, T]$上连续。设$u_t$以及$u$关于$x$的直到$2$阶的导数都在$\mathbb{R}^n \times (0, T)$上连续，且在那里有$u_t = \Delta u$。假设
$$ |u(x, t)| \le C (1 + |x|)^N \qquad \text{for all } x \in \mathbb{R}^n , \ 0 \le t \le T . $$ {#eq:fpde-growth}
则对$0 < t \le T$有$u(\cdot, t) = K_t * f$，其中$f = u(\cdot, 0)$。
:::

::: proof
计划是转到变换，并用一个逆向运行的解来检验它们。

设$u(t)$是缓增分布$\psi \mapsto \int u(x, t) \psi(x) \, dx$。由@eq:fpde-growth，这些分布在$[0, T]$上构成有界族，且由控制收敛定理，$t \mapsto u(t)(\psi)$连续。

先设$\psi \in C_c^\infty(\mathbb{R}^n)$。对$0 < t < T$，在积分号下求导并分部积分：$\frac{d}{dt} u(t)(\psi) = \int \Delta u \, \psi \, dx = u(t)(\Delta \psi)$。所以对$0 \le t \le T$有$u(t)(\psi) = u(0)(\psi) + \int_0^t u(s)(\Delta \psi) \, ds$。两边都被某个常数乘以$q_m(\psi)$所界，且$C_c^\infty(\mathbb{R}^n)$在$\mathcal{S}(\mathbb{R}^n)$中稠密（@lem:tdis-dense）。因此该公式对所有$\psi \in \mathcal{S}(\mathbb{R}^n)$成立，导数公式也成立。对变换来说，它表示$\hat u'(t) = -4\pi^2 |\xi|^2 \, \hat u(t)$。

现在设$\chi \in C_c^\infty(\mathbb{R}^n)$和$\varphi_t = e^{4\pi^2 t |\xi|^2} \chi$。该因子增长很快，但$\chi$有紧支集，所以$\varphi_t \in C_c^\infty(\mathbb{R}^n)$且$\varphi_t' = 4\pi^2 |\xi|^2 \varphi_t$。由@lem:fpde-product，$\hat u(t)(\varphi_t)$在$(0, T)$上的导数为$\hat u(t)(-4\pi^2 |\xi|^2 \varphi_t + \varphi_t') = 0$。这个函数在$0$和$T$处也连续：在$\hat u(t)(\varphi_t - \varphi_s) + (\hat u(t) - \hat u(s))(\varphi_s)$中，当$t \to s$时两项都趋于$0$，因为该族有界。所以$\hat u(t)(\varphi_t) = \hat f(\chi)$。对给定的$t$，取$\chi = e^{-4\pi^2 t |\xi|^2} \theta$时每个$\theta \in C_c^\infty(\mathbb{R}^n)$都是$\varphi_t$。所以在$C_c^\infty(\mathbb{R}^n)$上有$\hat u(t) = e^{-4\pi^2 t |\xi|^2} \hat f$，再由稠密性在$\mathcal{S}(\mathbb{R}^n)$上成立。因此作为分布有$u(\cdot, t) = K_t * f$。两者都是连续函数，所以处处相等。
:::

没有像@eq:fpde-growth这样的界，唯一性就不成立。蒂霍诺夫发现了一个$\mathbb{R} \times \mathbb{R}$上的函数$u$，它具有各阶导数，使得$u_t = u_{xx}$，对$t \le 0$有$u = 0$，并在某些$t > 0$的点处有$u \ne 0$[@tychonoff1935b]。由该命题，它不满足任何形如@eq:fpde-growth的界。我们陈述此结论而不证明；@exr:fpde-tychonoff会引导出一个证明，N9 给出完整证明。同一篇论文表明，在直线上，对任意$a$和$T$，只要对$0 \le t \le T$有界$|u(x, t)| \le C e^{a x^2}$，唯一性仍然成立。

## 程序

在计算机上，我们使用一个大区间$[-\frac L2, \frac L2)$和$N$个样本。离散变换（@def:fagr-fourier）把函数看作以$L$为周期的函数，所以它的频率是$\frac1L$的倍数。

::: algorithm alg:fpde-heat (大区间上的热方程)
1. 输入：$N$个样本$f_j = f(x_j)$，满足$x_j = -\frac L2 + \frac{jL}{N}$，其中$N$是$2$的幂，以及时间$t > 0$
2. $c \leftarrow$对$f_0, \dots, f_{N - 1}$做快速变换
3. 对于$k = 0, \dots, N - 1$：$\xi \leftarrow \frac kL$若$k \le \frac N2$，否则$\frac{k - N}{L}$；$c_k \leftarrow e^{-4\pi^2 t \xi^2} c_k$
4. 返回$c$的快速逆变换
:::

```go file=examples/N8/pde/pde.go region=heat
c := Forward(f)
for k := range c {
    xi := Freq(k, len(c), length)
    c[k] *= complex(math.Exp(-4*math.Pi*math.Pi*t*xi*xi), 0)
}
u := Backward(c)
```

该程序求解周期为$L$的函数方程，该函数在区间内等于$f$。若$f$在区间外接近$0$，则这近似于$\sum_m f(x + mL)$，误差是来自$f$相邻副本的热量传入。@exr:fpde-heat-compute度量这一误差。

::: check chk:fpde-heat
1. 设$f = K_1$。不借助积分求$K_t * f$。
2. 设$f(x) = x^2$在直线上成立。证明$u = x^2 + 2t$满足热方程。为什么它是$K_t * f$？
3. 当$t \to 0$时，$K_t$本身在什么意义下趋向$\delta$？这种收敛是$L^1$意义下的吗？
:::
