---
title: 三项
---

对于三项，均值看不到整个系统。它们只能看到克罗内克因子，即特征函数生成的部分。在这个因子上，每条轨道都是完全有界的，因此 @thm:fmr-compact 适用。

::: theorem thm:fmr-roth (三重返回)
设$(X, \mathcal{B}, \mu, T)$是遍历的。该映射不必可逆，空间也不必是标准空间。设$\mathcal{K}$为克罗内克因子的σ-代数。

1. 对于有界可测函数$f$和$g$
$$ \frac1N \sum_{n=0}^{N-1} \Big( U^n f \cdot U^{2n} g - U^n \mathbb{E}[f \mid \mathcal{K}] \cdot U^{2n} \mathbb{E}[g \mid \mathcal{K}] \Big) \to 0 \quad \text{in } L^2(\mu) . $$ {#eq:fmr-characteristic}
2. 若$\mu(A) > 0$，则@eq:fmr-positive对$k = 3$成立。
:::

::: proof
*第一部分，约化。* 写出 $f' = \mathbb{E}[f \mid \mathcal{K}]$ 和 $g' = \mathbb{E}[g \mid \mathcal{K}]$。这些函数是有界的，且
$$ U^n f \, U^{2n} g - U^n f' \, U^{2n} g' = U^n(f - f') \, U^{2n} g + U^n f' \, U^{2n}(g - g') . $$
条件期望是到 $L^2(X, \mathcal{K}, \mu)$（@thm:cexp-l2-projection）的正交投影。这个空间是 $H_d$（@lem:kpm-algebra），而 $H_c$ 是它的正交补。因此 $f - f'$ 和 $g - g'$ 都在 $H_c$ 中。只需证明：若 $f$ 和 $g$ 有界，且其中一个是属于 $H_c$ 的，则 $u_n = U^n f \cdot U^{2n} g$ 的均值在 $L^2(\mu)$ 中趋于 $0$。

*差分。* 设 $h \ge 0$。所有 $u_{n+h} \overline{u_n}$ 的因子都包含 $U^n$，且 $T^n$ 保持积分。所以
$$ \langle u_{n+h}, u_n \rangle = \int \big( U^h f \cdot \overline{f} \big) \cdot U^n \big( U^{2h} g \cdot \overline{g} \big) \, d\mu . $$ {#eq:fmr-roth-differences}
由于 $T$ 是遍历的，均值遍历定理（@thm:bkh-von-neumann）说明，对 $n$ 取平均趋于两个积分的乘积。这个乘积是 $\langle U^h f, f \rangle \, \langle U^{2h} g, g \rangle$。所以 @lem:wmx-van-der-corput 的数值 $\gamma_h$ 等于它的绝对值。

*对差值求平均。* 设 $f \in H_c$。则 $\gamma_h \le \lVert g \rVert^2 \, \lvert \langle U^h f, f \rangle \rvert$。由 @prop:kpm-splitting，数值 $\langle U^h f, f \rangle$ 按密度趋于 $0$，因此它们的绝对值的均值趋于 $0$（@lem:wmx-density-one）。改设 $g \in H_c$，并设 $b_m = \lvert \langle U^m g, g \rangle \rvert$。则 $\gamma_h \le \lVert f \rVert^2 \, b_{2h}$。数值 $b_m$ 非负，所以
$$ \frac1H \sum_{h=0}^{H-1} b_{2h} \le 2 \cdot \frac{1}{2H} \sum_{m=0}^{2H-1} b_m \to 0 . $$ {#eq:fmr-double-times}
两种情形下，@lem:wmx-van-der-corput 都给出结论。

*第二部分。* 设 $f = \mathbb{E}[1_A \mid \mathcal{K}]$。则 $0 \le f \le 1$ 和 $\int f \, d\mu = \mu(A) > 0$。我们取 @eq:fmr-characteristic 中一对 $1_A, 1_A$ 与函数 $1_A$ 的内积。$\mu(A \cap T^{-n}A \cap T^{-2n}A)$ 的均值与 $\int 1_A \, U^n f \, U^{2n} f \, d\mu$ 的均值之差趋于 $0$。函数 $U^n f \, U^{2n} f$ 是 $\mathcal{K}$-可测的，因为 $T^{-1}\mathcal{K} \subseteq \mathcal{K}$。所以最后的积分是 $\int f \, U^n f \, U^{2n} f \, d\mu$。我们有 $f \in H_d$，所以 $f$ 的轨道完全有界。由 @thm:fmr-compact，均值的下极限为正。
:::

::: corollary cor:fmr-roth-integers (罗特定理)
设 $E \subseteq \mathbb{Z}$，且 $d^*(E) > 0$。则 $E$ 包含三个数 $a, a + n, a + 2n$，其中 $n \ge 1$。
:::

::: proof
@thm:fmr-roth 的第二部分对遍历系统成立。由 @prop:fmr-ergodic-reduction，它对所有系统都成立。我们在 @eq:fmr-positive 之后已看到，这就足够了。
:::

罗特定理的证明到此完成。只关心三项的读者可以继续阅读 @sec:fmr-after。

## 极限是一个面积

::: example ex:fmr-area (区间上的面积)
取圆上的无理旋转，考虑 $A = [0, 0.1)$。由 @eq:fmr-rotation-mean，均值趋于 $\int_0^1 c(t) \, dt$。这是满足 $x$、$x + t$ 和 $x + 2t$ 都属于 $A$ 的点对 $(x, t)$ 所成集合的面积。所以极限统计了 $A$ 中所有三项组成的序列。该集合是平行四边形，顶点为 $(0, 0)$、$(0, 0.05)$、$(0.1, 0)$ 和 $(0.1, -0.05)$，见 @fig:fmr-kronecker。它的面积是 $0.1 \cdot 0.05 = 0.005$。
:::

::: figure fig:fmr-kronecker {fig=n16-fmr-kronecker width=0.95 panels=2}
@ex:fmr-area 中的点对 $(x, t)$。左图：平行四边形。对每个 $t$，这一行的宽度是 $c(t)$。右图：取 $\alpha = \sqrt2 - 1$，$t = n\alpha$ 模 $1$ 的前 $200$ 个值，以及每个值对应的宽度 $c(t)$。
:::

## 为什么四项时这还不够

::: example ex:fmr-four-terms (四项比克罗内克因子能看到更多)
设 $\alpha$ 是无理数，在环面上设 $F(x, y) = (x + \alpha, y + x)$。由归纳法，
$$ F^n(x, y) = \Big( x + n\alpha, \; y + nx + \frac{n(n-1)}{2} \alpha \Big) . $$ {#eq:fmr-skew-powers}
设 $f(x, y) = e^{2\pi i y}$。由 @ex:kpm-skew $f \in H_c$，可知 $\mathbb{E}[f \mid \mathcal{K}] = 0$。对于固定的 $(x, y)$，$F^n(x, y)$ 的第二个坐标 $q(n)$ 是关于 $n$ 的次数为 $2$ 的多项式，在模 $1$ 之前。因此其三阶差分为 $0$，即 $q(0) - 3q(n) + 3q(2n) - q(3n) = 0$。故对所有 $n$ 成立。
$$ f \cdot U^n \big( \overline{f}^{\,3} \big) \cdot U^{2n} \big( f^3 \big) \cdot U^{3n} \overline{f} = 1 . $$ {#eq:fmr-four-terms}
这个乘积的均值是 $1$。但四个函数 $f$、$\overline{f}^{\,3}$、$f^3$ 和 $\overline{f}$ 到克罗内克因子的投影都是 $0$。所以对于三个函数和时刻 $n, 2n, 3n$，@eq:fmr-characteristic 没有类似形式。
:::

霍斯特和克劳发现，对每个长度（@sec:fmr-after），都有一个更大的因子起 $\mathcal{K}$ 的作用。福斯滕伯格的证明走了另一条路。它表明性质 @eq:fmr-positive 能从每个因子传到更大的因子，直到整个系统。

::: check chk:fmr-roth
1. 第一部分的证明在哪里用到了 $T$ 是遍历的？
2. 设$T$是弱混合的。$\mathcal{K}$是什么？第1部分说明了什么？
3. 验证 $q(0) - 3q(n) + 3q(2n) - q(3n) = 0$ 对 $q(n) = n(n-1)$ 成立。
:::
