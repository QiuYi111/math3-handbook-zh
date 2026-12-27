---
title: 梅赫尔公式
---

由@cor:schr-oscillator-spectrum，$e^{-t \bar H} u = \sum_n e^{-(2n+1)t} \langle \varphi_n, u \rangle \varphi_n$ 对 $t > 0$ 成立。它的核是显式的。所用的工具是 $\varphi_n$ 的生成函数：对 $s \in \mathbb{C}$，令
$$ g_s(x) = \pi^{-1/4} \exp\Big( -\frac{x^2}{2} + \sqrt 2 \, s x - \frac{s^2}{2} \Big) . $$ {#eq:schr-coherent}

::: lemma lem:schr-generating (生成函数)
对每一个$s \in \mathbb{C}$，$g_s = \sum_{n \ge 0} \frac{s^n}{\sqrt{n!}} \varphi_n$在$L^2(\mathbb{R})$中。
:::

::: proof
$g_s \in \mathcal{S}(\mathbb{R})$，且 $g_s' = (-x + \sqrt 2 s) g_s$，所以 $a g_s = s g_s$。由@eq:schr-phi得$\langle \varphi_n, g_s \rangle = \langle \varphi_0, a^n g_s \rangle / \sqrt{n!} = s^n \langle \varphi_0, g_s \rangle / \sqrt{n!}$。最后 $\langle \varphi_0, g_s \rangle = \pi^{-1/2} \int e^{-x^2 + \sqrt 2 s x - s^2/2} \, dx = 1$，因为对实数 $b$ 有 $\int e^{-x^2 + bx} \, dx = \sqrt\pi \, e^{b^2/4}$，且两边都是关于 $b$ 的整函数。由于 $\varphi_n$ 构成一组基，该展开式成立。
:::

::: theorem thm:schr-mehler (梅赫尔公式)
对于$t > 0$，$e^{-t \bar H}$是积分算子$(e^{-t \bar H} u)(x) = \int K_t(x, y) u(y) \, dy$。
$$ K_t(x, y) = \frac{1}{\sqrt{2\pi \sinh 2t}} \exp\Big( -\frac{(x^2 + y^2) \cosh 2t - 2xy}{2 \sinh 2t} \Big) . $$ {#eq:schr-mehler}
:::

::: proof
设 $c = \cosh 2t$，$\sigma = \sinh 2t$ 和 $w = e^{-2t}$。由于 $c > 1$，指数中的二次型是正定的，所以 $K_t \in L^2(\mathbb{R}^2)$ 定义了一个有界算子 $T$。我们证明 $T$ 和 $e^{-t \bar H}$ 在每个 $g_s$ 上一致。

由@lem:schr-generating和@cor:schr-oscillator-spectrum，
$$ e^{-t \bar H} g_s = \sum_n \frac{s^n e^{-(2n+1)t}}{\sqrt{n!}} \varphi_n = e^{-t} g_{ws} . $$
另一方面，$K_t(x, y) g_s(y)$的指数是 $-A y^2 + B y + C$，其中
$$ A = \frac{c + \sigma}{2\sigma} = \frac{e^{2t}}{2\sigma} , \qquad B = \frac{x}{\sigma} + \sqrt 2 s , \qquad C = -\frac{c x^2}{2\sigma} - \frac{s^2}{2} . $$
所以 $(T g_s)(x) = (2\pi\sigma)^{-1/2} \pi^{-1/4} \sqrt{\pi / A} \, e^{B^2/(4A) + C}$。这里 $\sqrt{\pi/A} = \sqrt{2\pi\sigma} \, e^{-t}$，而$1/(4A) = w\sigma/2$给出
$$ \frac{B^2}{4A} + C = \frac{w - c}{2\sigma} x^2 + \sqrt 2 \, w s x + \Big( w \sigma - \frac12 \Big) s^2 = -\frac{x^2}{2} + \sqrt 2 (ws) x - \frac{(ws)^2}{2} , $$
因为 $c - w = \sigma$ 和 $w \sigma = \frac12 (1 - w^2)$。所以 $T g_s = e^{-t} g_{ws} = e^{-t \bar H} g_s$。

$g_s$ 张成一个稠密子空间：如果 $\langle f, g_s \rangle = 0$ 对所有 $s$ 成立，则整函数 $\sum_n s^n \langle f, \varphi_n \rangle / \sqrt{n!}$ 恒为零，因此 $f = 0$。故 $T = e^{-t \bar H}$。
:::

这就是**梅勒公式**[@mehler1866]。配方后，指数项为 $-\frac{(x - y)^2}{2 \sinh 2t} - \frac{x^2 + y^2}{2} \tanh t$，因为 $(\cosh 2t - 1)/\sinh 2t = \tanh t$，且 $K_t > 0$。

::: example ex:schr-heat-times (短时间与长时间)
*短时间 $t$。* 由上面的形式，$K_t(x, y)$ 是 $(2\pi \sinh 2t)^{-1/2} e^{-(x - y)^2/(2 \sinh 2t)}$ 乘以 $e^{-(x^2 + y^2) (\tanh t)/2}$。当 $t \to 0$ 时，$\sinh 2t = 2t (1 + O(t^2))$，所以第一个因子在相差一个趋于 $1$ 的因子的意义下，是 $-\frac{d^2}{dx^2}$ 的自由热核 $(4\pi t)^{-1/2} e^{-(x - y)^2/(4t)}$；这一收敛对 $|x - y| \le 1$ 一致成立。第二个因子在有界集上一致趋于 $1$。在短时间内，粒子感受不到势。

*长时间 $t$。* 当 $t \to \infty$ 时，$\sinh 2t = \frac12 e^{2t} (1 + O(e^{-4t}))$，且 $\tanh t \to 1$，所以
$$ K_t(x, y) = e^{-t} \pi^{-1/2} e^{-(x^2 + y^2)/2} \big( 1 + O(e^{-2t}) \big) = e^{-t} \varphi_0(x) \varphi_0(y) + O(e^{-3t}) $$
对固定的 $x, y$ 成立。在 $t = 1$ 时，核已经接近这个乘积（@fig:schr-mehler）。
:::

::: figure fig:schr-mehler {fig=n12-schr-mehler width=0.95}
$K_t(x, y)$ 是 @eq:schr-mehler 在 $-3 \le x, y \le 3$ 上的核。（a）在 $t = 0.1$ 时，它沿对角线形成一条脊，接近自由热核。（b）在 $t = 1$ 时，它接近 $e^{-t} \varphi_0(x) \varphi_0(y)$，是一个高度约为 $0.21$ 的圆形凸起。
:::

::: proposition prop:schr-mehler-trace (热核的迹)
对 $t > 0$，$e^{-t \bar H}$ 是迹类的，且
$$ \operatorname{tr} e^{-t \bar H} = \sum_{n \ge 0} e^{-(2n+1)t} = \frac{1}{2 \sinh t} = \int K_t(x, x) \, dx . $$
:::

@exr:schr-mehler-trace证明了这一点。由于$t \to 0$，迹是$\frac{1}{2t} + O(t)$，这反映了每个长度为$2$的区间中的一个特征值。

::: check chk:schr-mehler
1. 验证$K_t(x, y) = K_t(y, x)$，并在$x = 0$处验证$\int K_t(x, y) \varphi_0(y) \, dy = e^{-t} \varphi_0(x)$。
2. 使用@eq:schr-mehler来证明$K_t(x, x) \le (2\pi \sinh 2t)^{-1/2}$。
:::
