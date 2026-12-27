---
title: 埃尔米特定理
---

有多少个数域具有给定的判别式？由@eq:nrmd-quadratic可知，具有该判别式的二次域至多一个。三个三次域$\mathbb{Q}(\theta)$、$\mathbb{Q}(\zeta_3\theta)$和$\mathbb{Q}(\zeta_3^2\theta)$（其中 $\theta = \sqrt[3]2$）是 $\mathbb{C}$ 的不同子域，且判别式都是 $-108$。但不论次数是否给定，这样的数域个数总是有限的。这就是 **埃尔米特判别式定理**。

## 有限个域

::: theorem thm:geon-hermite (埃尔米特定理)
设 $X > 0$。仅有有限多个数域 $K \subset \mathbb{C}$ 满足 $\lvert d_K \rvert \leq X$。
:::

::: lean thm:geon-hermite
:::

思路是找出一个整数$\alpha$，它生成$K$，且其共轭有界。这样的整数只有有限多个。生成元必须与其共轭不同，我们用一个在一个方向上很长、在其余方向上都极薄的区域来保证这一点。

::: proof
由@eq:geon-lower可知，次数为$n$且满足$\lvert d_K \rvert \leq X$的域满足$\pi^n \leq 4X$。因此 $n$ 只有有限多个取值。域 $\mathbb{Q}$ 是一个固定的域，所以设 $n \geq 2$，并固定符号 $(r_1, r_2)$。我们构造 $\alpha \in \mathcal{O}_K$，使得 $K = \mathbb{Q}(\alpha)$，且 $\alpha$ 的所有共轭的绝对值都不超过 $R$，其中 $R$ 只依赖于 $r_1$、$r_2$ 和 $X$。

*第一种情况，$r_1 \geq 1$。* 对 $\mathfrak{a} = \mathcal{O}_K$ 应用 @prop:geon-box，取 $c_i = \frac12$（$i \geq 2$），并取 $c_1 = 2^{n-1}(\frac2\pi)^{r_2}\sqrt X$。命题中的乘积是 $c_1 \cdot 2^{-(n-1)} = (\frac2\pi)^{r_2}\sqrt X$，所以条件成立。我们得到 $\mathcal{O}_K$ 中的 $\alpha \neq 0$ $\lvert\sigma_1(\alpha)\rvert \leq c_1$，且对每个嵌入 $\sigma \neq \sigma_1$ 有 $\lvert\sigma(\alpha)\rvert \leq \frac12$。所有 $\lvert\sigma(\alpha)\rvert$ 的乘积是 $\lvert\operatorname{N}(\alpha)\rvert \geq 1$。所以 $\lvert\sigma_1(\alpha)\rvert > 1$，且 $\sigma_1(\alpha)$ 与所有其他 $\sigma(\alpha)$ 都不同。

*第二种情况，$r_1 = 0$。* 现在 $\sigma_1$ 是复嵌入，且对每个 $\alpha$ 有 $\lvert\bar\sigma_1(\alpha)\rvert = \lvert\sigma_1(\alpha)\rvert$。所以仅靠绝对值界限无法把这两个区分开。我们改为在第一个坐标上取一个窄矩形。对 $c > 0$，令 $C$ 为满足 $(z_1, \dots, z_{r_2})$ 的点组成的集合。
$$ \lvert\operatorname{Re}z_1\rvert \leq \tfrac12, \qquad \lvert\operatorname{Im}z_1\rvert \leq c, \qquad \lvert z_k \rvert \leq \tfrac12 \quad (k = 2, \dots, r_2) . $$
它是紧的、凸的、对称的，体积为 $2c(\frac\pi4)^{r_2-1}$。选择 $c$，使这个体积为 $2^{n-r_2}\sqrt X$。由 @thm:geon-covolume 可知它至少为 $2^n\operatorname{covol}(j_K(\mathcal{O}_K))$，因此由 @cor:geon-compact 可知，存在 $\mathcal{O}_K$ 中的 $\alpha \neq 0$，满足 $j_K(\alpha) \in C$。和前面一样，由范数可知 $\lvert\sigma_1(\alpha)\rvert \geq 1$。对 $\sigma \neq \sigma_1, \bar\sigma_1$，有 $\lvert\sigma(\alpha)\rvert \leq \frac12$，所以 $\sigma_1(\alpha)$ 与这些 $\sigma(\alpha)$ 都不同。其绝对值至多为 $\frac12$，因此其虚部不为 $0$。所以 $\sigma_1(\alpha) \neq \bar\sigma_1(\alpha)$ 也成立。

在两种情况下，数字$\sigma_1(\alpha)$仅在数字$\sigma(\alpha)$中出现一次。由@eq:nfld-char-poly可知，$\alpha$的每一个共轭在其中出现$n/d$次，其中$d$是$\alpha$的次数。因此$d = n$和$K = \mathbb{Q}(\alpha)$。

由@thm:nfld-bounded可知，只有有限多个代数整数次数至多为 $n$，且其共轭的绝对值至多为 $R$。每个这样的整数生成一个域。因此，对有限多组 $n$ 和 $(r_1, r_2)$ 中的每一组，满足条件的域 $K$ 都只有有限多个。
:::

这个证明同时也是一种方法。它列出有限多个多项式，使 $\lvert d_K \rvert \leq X$ 的每个域都有一个生成元是其中某个多项式的根。这些表很长，而数域表是用更好的界做出来的。

::: example ex:geon-hermite-quadratic (赫尔米特证明中的二次域)
设 $n = 2$ 且 $X = 8$。第一种情形下 $c_1 = 2\sqrt8 = 5.65\ldots$，所以 $\alpha$ 是 $x^2 + bx + c$ 的根，一个根在 $[-\frac12, \frac12]$ 中，另一个根在 $[-c_1, c_1]$ 中。满足 $d_K \leq 8$ 的实二次域是 $\mathbb{Q}(\sqrt5)$ 和 $\mathbb{Q}(\sqrt2)$。对 $\sqrt2 - 1$ 及其共轭 $-\sqrt2 - 1$，多项式是 $x^2 + 2x - 1$。对 $\mathbb{Q}(\sqrt5)$，满足 $x^2 + 4x - 1$ 的整数 $\sqrt5 - 2$ 具有这些界。
:::

## 最小判别式

下界 @eq:geon-lower 有多好？下表把它与次数 $2$、$3$ 和 $4$ 时的真实值作比较。最小值直接给出，不作证明。它们和其他次数的值一起见 [@odlyzko1990，表1]。

| $(r_1, r_2)$ | $\lvert d_K \rvert$ 的下界 | 最小的 $\lvert d_K \rvert$ | $d_K$ | 一个多项式 |
| --- | --- | --- | --- | --- |
| $(2, 0)$ | $4$ | $5$ | $5$ | $x^2 - x - 1$ |
| $(0, 1)$ | $2.47$ | $3$ | $-3$ | $x^2 + x + 1$ |
| $(3, 0)$ | $20.25$ | $49$ | $49$ | $x^3 + x^2 - 2x - 1$ |
| $(1, 1)$ | $12.49$ | $23$ | $-23$ | $x^3 - x - 1$ |
| $(4, 0)$ | $113.78$ | $725$ | $725$ | $x^4 - x^3 - 3x^2 + x + 1$ |
| $(2, 1)$ | $70.18$ | $275$ | $-275$ | $x^4 - x^3 + 2x - 1$ |
| $(0, 2)$ | $43.29$ | $117$ | $117$ | $x^4 - x^3 - x^2 + x + 1$ |

最后两列可以借助这个界来验证。数 $d_K$ 是多项式的判别式除以平方 $m^2$（@thm:nrmd-index）。第 $(2, 1)$ 行的多项式不可约，判别式为 $-275 = -5^2 \cdot 11$。如果 $m$ 等于 $5$，那么 $\lvert d_K \rvert$ 就会等于 $11$，而这小于 $70.18$。所以 $m = 1$。其他行同理。

真实值的增长比我们的界（@fig:geon-discriminants）快得多。利用第10章介绍的、关于 $K$ 的 ζ 函数的解析方法，对大的次数可以得到更好的界 [@odlyzko1990]。

::: figure fig:geon-discriminants {fig=t2-geon-discriminants width=0.88}
次数 $2$、$3$ 和 $4$ 下各符号的 @eq:geon-lower 下界（空心点）与最小的 $\lvert d_K \rvert$（实心点），取对数刻度。在每一维中，实嵌入数从左到右增加。
:::

::: check chk:geon-hermite
1. 由界 $\pi^n/4$ 判断，对哪些次数 $n$，存在满足 $\lvert d_K \rvert \leq 100$ 的域？
2. 在证明的第一种情形中，只知道 $\alpha \notin \mathbb{Q}$ 为什么不够？
3. 对 $r_1 = 0$，第一种情形在哪里失效？给出 $\mathbb{Q}(\zeta_5)$ 中的一个 $\alpha$，满足 $\lvert\sigma_1(\alpha)\rvert > 1$ 和 $\lvert\sigma_2(\alpha)\rvert < 1$，但它不生成该域。
:::
