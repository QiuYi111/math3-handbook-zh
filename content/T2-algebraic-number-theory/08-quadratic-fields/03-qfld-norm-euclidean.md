---
title: 具有除法的虚域
---

在$\mathbb{Z}[i]$中可以做带余除法，从而得到唯一分解。对哪些二次域，同样的方法也适用？在虚二次域中，整数构成平面中的一个格，问题就变成关于圆盘的问题。

## 单位

对于$d < 0$，单位很少。单位的范数为$1$，所以它位于单位圆上。单位圆上的整数是$(x + y\sqrt d)/2$，满足$x^2 + \lvert d \rvert y^2 = 4$。这个方程对$d = -3$有$6$个解，对$d = -4$有$4$个解。对于其他$d < 0$，都有$\lvert d \rvert > 4$，所以$y = 0$，单位是$1$和$-1$。所有这些单位都是@ex:nfld-quadratic-units的单位根。实二次域有无穷多个单位（@sec:qfld-real）。

## 范数的除法

::: definition def:qfld-norm-euclidean (范-欧几里得域)
一个二次域$K$称为**范欧几里得域**，如果对所有满足$\beta \neq 0$的$\alpha, \beta \in \mathcal{O}_K$，都存在$\kappa, \rho \in \mathcal{O}_K$，使$\alpha = \kappa\beta + \rho$且$\lvert \operatorname{N}(\rho) \rvert < \lvert \operatorname{N}(\beta) \rvert$。
:::

::: lean def:qfld-norm-euclidean
:::

除以$\beta$。该条件说的是，每个$\xi \in K$都有整数$\kappa$，使$\lvert \operatorname{N}(\xi - \kappa) \rvert < 1$。在范欧几里得域中，每个理想都是主理想，因为理想中非零且$\lvert \operatorname{N} \rvert$最小的元素整除其他元素。

设$d < 0$。则$\operatorname{N}(\xi - \kappa) = \lvert \xi - \kappa \rvert^2$是平面中距离的平方。所以$K$是范欧几里得域，当且仅当以整数为中心的开单位圆盘覆盖$K$的所有点。@fig:qfld-euclidean展示了一个满足条件的域和一个不满足条件的域。

::: figure fig:qfld-euclidean {fig=t2-qfld-euclidean width=0.95}
左边是$\mathbb{Q}(\sqrt{-11})$的整数，右边是$\mathbb{Q}(\sqrt{-15})$的整数，周围画有单位圆盘。左边的圆盘覆盖整个平面。右边还留有小空隙，域中的标记点就在一个空隙里。
:::

::: theorem thm:qfld-norm-euclidean (范-欧几里得虚域) {lean="none: the five norm-Euclidean imaginary quadratic fields need a covering argument for each of them and a counterexample for every other field, which Mathlib does not have"}
虚二次域是范欧几里得域，当且仅当它的判别式是$-3$、$-4$、$-7$、$-8$或$-11$。
:::

::: proof
整数位于水平行中。每行上的整数间距为$1$。对于$d = 4m$，各行间距为$\sqrt{\lvert m \rvert}$，且恰好在彼此正上方对齐。对于奇数$d$，各行间距为$\sqrt{\lvert d \rvert}/2$，且每一行相对于下一行向右平移$1/2$。

*列表中诸域。* 设 $\xi \in K$。最近的一行，到 $\xi$ 的距离至多是两行距离的一半；且在这一行上存在整数 $\kappa$，其水平距离至多为 $1/2$。因此 $\lvert \xi - \kappa \rvert^2 \leq \frac14 + \frac{\lvert d \rvert}{16}$。这对奇数 $d$ 和 $d = 4m$ 成立。当 $\lvert d \rvert < 12$ 时，该量小于 $1$；这就涵盖了 $-3, -4, -7, -8, -11$。

*不在列表上的偶判别式。* 设 $d = 4m$。由于 $m \equiv 2, 3 \pmod 4$ 和 $m \neq -1, -2$，我们有 $m \leq -5$。矩形中心 $\xi = (1 + \sqrt m)/2$ 到每一列、每一行的距离分别为 $\geq \frac12$ 和 $\geq \frac12\sqrt{\lvert m \rvert}$。因此，对一切整数 $\kappa$，都有 $\operatorname{N}(\xi - \kappa) \geq (1 + \lvert m \rvert)/4 \geq 3/2$。

*不在列表上的奇判别式。* 设 $D = \lvert d \rvert$。$-12$ 与 $0$ 之间的奇基本判别式为 $-3, -7, -11$，因此 $D \geq 15$。取点
$$ \xi = \frac12 + \frac{D - 1}{4D}\sqrt d , \qquad \operatorname{Im}\xi = \frac{D - 1}{4\sqrt D} . $$ {#eq:qfld-center}
它到 $0$、到 $1$、到 $(1 + \sqrt d)/2$ 的距离都等于 $R$，因为
$$ R^2 = \frac14 + \frac{(D - 1)^2}{16D} = \frac{(D + 1)^2}{16D} = \Bigl(\frac{\sqrt D}{2} - \frac{D - 1}{4\sqrt D}\Bigr)^2 . $$
$0$ 所在行上的所有整数，到 $\xi$ 的水平距离至少为 $\frac12$，所以它们的距离至少为 $R$。其余各行到 $\xi$ 的垂直距离至少为 $\frac{\sqrt D}{2} - \operatorname{Im}\xi = R$，其下方各行则更大。所以每个整数到 $\xi$ 的距离至少为 $R$。现在 $R \geq 1$ 表示 $D + 1 \geq 4\sqrt D$ 或 $\sqrt D \geq 2 + \sqrt 3$，而这在 $D \geq 14$ 时成立。所以对每个 $\kappa$ 都有 $\operatorname{N}(\xi - \kappa) \geq 1$。
:::

当 $d = -15$ 时，得 $R^2 = 256/240 = 16/15$。这些圆盘离点 $\frac12 + \frac{7}{30}\sqrt{-15}$ 只有很小的距离（@fig:qfld-euclidean）。

## 没有除法的主理想

该定理只涉及范数。能否用别的函数来衡量余数？当 $d = -19$ 时，答案是否定的。我们将在 @ex:qfld-class-numbers 中看到，这个域只有主理想。但 @exr:ufd-motzkin 表明（在莫茨金 [@motzkin1949] 之后），它的环不存在任何类型的欧几里得函数。

在实二次域中，$\xi - \kappa$ 的范数可以很小，而 $\xi$ 和 $\kappa$ 可以相距很远，所以有更多域具有除法性质。范数-欧几里得实二次域恰好有 $16$ 个，其列表见 @exr:qfld-real-euclidean。域 $\mathbb{Q}(\sqrt{14})$ 不在其中，但哈珀证明了 $\mathbb{Z}[\sqrt{14}]$ 有另一个欧几里得函数 [@harper2004]。

::: check chk:qfld-norm-euclidean
1. 在 $\mathbb{Q}(\sqrt{-7})$ 中，用 $1 + \sqrt{-7}$ 除 $5$，余数的范数小于 $8$。
2. 找出 $\mathbb{Q}(\sqrt{-5})$ 中一个点，使它到所有整数的范数距离至少为 $1$。@thm:qfld-norm-euclidean 对 $d = -20$ 说了什么？
3. 对于 $\mathbb{Z}[\sqrt{-3}]$（它小于 $\mathcal{O}_K$），找出 $K$ 中一个点，使它到最近元素的最小范数距离恰好为 $1$。为什么这不与该定理矛盾？
:::
