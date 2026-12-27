---
title: 控制收敛定理
---

兰兰、本和小金这三个序列的@sec:mct-escape都失去质量，且它们都没有可积包络。@fig:mct-no-envelope画出了平台的最小包络，而@ex:mct-envelopes计算出其积分是调和级数。

::: figure fig:mct-no-envelope {fig=n6-mct-no-envelope width=0.85}
高原$\frac1n \mathbf{1}_{[0, n]}$对于$n = 1, \dots, 6$（细线）及其最小包络$\sup_n \frac1n \mathbf{1}_{[0, n]}$（粗线），即$\frac1k$在$(k - 1, k]$上。包络线下至$K$的面积为$1 + \frac12 + \dots + \frac1K$，其值无界增长。
:::

现在考虑一个具有可积包络的序列。对于$n \ge 1$和$x > 0$令
$$ f_n(x) = \frac{n \sin(x/n)}{x (1 + x^2)}, \qquad g(x) = \frac{1}{1 + x^2}. $$
由于$|\sin u| \le |u|$，我们有$|f_n| \le g$，以及$\int_0^\infty g \, dm = \frac{\pi}{2}$。由于$\frac{\sin u}{u} \to 1$作为$u \to 0$，在每一个$x > 0$上都有$f_n(x) \to g(x)$。@fig:mct-dominated展示了函数在其包络下的情形。

::: figure fig:mct-dominated {fig=n6-mct-dominated width=0.85}
兰兰在包络线$g(x) = \frac1{1 + x^2}$（虚线）下的函数$f_n(x) = \frac{n \sin(x/n)}{x(1 + x^2)}$对于$n = 1, 2, 4$，在$(0, 6]$上。它们趋向于$g$，且在$(0, \infty)$上的积分约为$0.993$、$1.236$和$1.390$。该定理说明这些积分趋近于$\int_0^\infty g \, dm = \frac{\pi}{2} \approx 1.571$。
:::

## 定理

::: theorem thm:mct-dominated (控制收敛定理)
设$f_1, f_2, \dots$和$f$是定义在$X$上的可测函数，取值于$\mathbb{R}$，且几乎处处满足$f_n \to f$。设$g$可积，且对每一个$n$，几乎处处满足$|f_n| \le g$。则$f$可积。
$$ \lim_{n \to \infty} \int |f_n - f| \, d\mu = 0 , \qquad \text{and} \qquad \lim_{n \to \infty} \int f_n \, d\mu = \int f \, d\mu . $$ {#eq:mct-dominated}
:::

这是**控制收敛定理**。一个可积的$g$，对所有$n$满足$|f_n| \le g$，就是一个**支配函数**，在@sec:mct-escape的说法中称为可积包络。

::: proof
可数个条件在某个零测集外同时成立 $N$。在 $N$上，将所有函数设为 $0$；由 @prop:lint-zero-ae可知积分不变。现在 $f_n \to f$与 $|f_n| \le g$在每一点成立，所以 $|f| \le g$，且 $f$是可积的。

$h_n = 2g - |f_n - f|$函数至少为$0$，因为$|f_n - f| \le |f_n| + |f| \le 2g$，且它们趋近于$2g$。Fatou引理给出
$$ \int 2g \le \liminf_n \int \big(2g - |f_n - f|\big) = \int 2g - \limsup_n \int |f_n - f| . $$
数$\int 2g$是有限的，因此可以相减：$\limsup_n \int |f_n - f| \le 0$。这是@eq:mct-dominated中的第一个极限。第二个由$\big|\int f_n - \int f\big| \le \int |f_n - f|$得出。
:::

证明利用了 Fatou 引理一次，作用于那些因$2g$而无法将质量损失到无穷远的函数。在例子中，该定理给出
$$ \lim_{n \to \infty} \int_0^\infty \frac{n \sin(x/n)}{x(1 + x^2)} \, dx = \int_0^\infty \frac{dx}{1 + x^2} = \frac{\pi}{2} . $$

::: corollary cor:mct-bounded
设 $\mu(X) < \infty$，且 $f_n$ 和 $f$ 可测，满足 $f_n \to f$ 几乎处处成立，且 $|f_n| \le C$ 对常数 $C$ 成立。则 $\int f_n \to \int f$。
:::

::: proof
常数$C$是可积的，因为$\int C \, d\mu = C \mu(X) < \infty$。
:::

这是有界收敛定理。它需要$\mu(X) < \infty$：平台和突起在$[0, \infty)$上被$1$所限制，且它们失去质量。

## N3 的定理

N3 提出了其关于$[a, b]$的单调收敛定理和控制收敛定理。证明留待本卷完成。由@sec:lint-riemann可知，N3 的积分是相对于$[a, b]$上的勒贝格测度的积分，因此我们现在可以证明它们。

*@thm:leb-dominated-convergence的证明。* 限值$f$是可测的，因为勒贝格测度是完备的（@prop:mfn-ae-change）。因此，这是@thm:mct-dominated在$\mu = m$上的$[a, b]$。

*@thm:leb-monotone-convergence的证明.* 设$f_1 \le f_2 \le \cdots$几乎处处成立，且$\int f_n \le C$。函数$f_n - f_1$几乎处处至少为$0$，且单调递增，因此由@thm:mct-monotone可知其极限$h$具有$\int h = \lim_n \int (f_n - f_1) \le C - \int f_1 < \infty$。所以$h$是可积的，且几乎处处有限（@prop:lint-finite-ae）。于是$f_n(x)$收敛于有限数$f(x) = f_1(x) + h(x)$，且$\int f_n \to \int f_1 + \int h = \int f$。

::: check chk:mct-dominated
1. 使用@thm:mct-dominated求$\lim_n \int_0^1 \frac{n x}{1 + n^2 x^2} \, dx$。什么是包络？
2. 为何证明在减去$\int 2g$的步骤中需要$\int g < \infty$？
3. 在$[0, 1]$上，$x^n$是否满足@cor:mct-bounded的条件？求$\lim_n \int_0^1 x^n \, dx$。
:::
