---
title: 全导数的链式法则
---

第四章定义了多变量映射的导数为一个线性映射。设$U \subseteq \mathbb{R}^n$为开集，设$\mathbf{f} \colon U \to \mathbb{R}^m$，设$\mathbf{a} \in U$。映射$\mathbf{f}$在$\mathbf{a}$处可微，当且仅当存在一个线性映射$T \colon \mathbb{R}^n \to \mathbb{R}^m$，使得
$$ \mathbf{f}(\mathbf{a} + \mathbf{h}) = \mathbf{f}(\mathbf{a}) + T\mathbf{h} + \mathbf{r}(\mathbf{h}), \qquad \frac{\lVert \mathbf{r}(\mathbf{h}) \rVert}{\lVert \mathbf{h} \rVert} \to 0 \quad (\mathbf{h} \to \mathbf{0}) $$ {#eq:chain-total-derivative}
(@def:total-derivative)。映射 $T$ 是唯一的（@thm:total-derivative-unique）。我们将其记为 $D\mathbf{f}(\mathbf{a})$，并称 $\mathbf{r}$ 为余项。$D\mathbf{f}(\mathbf{a})$ 在标准基下的矩阵是雅可比矩阵 $J_{\mathbf{f}}(\mathbf{a})$，其第 $i$ 行第 $j$ 列的元素是偏导数 $\partial f_i / \partial x_j (\mathbf{a})$（@def:jacobian-matrix，@thm:jacobian-represents-derivative）。对于函数 $f \colon U \to \mathbb{R}$，雅可比矩阵是一行，其转置是梯度 $\nabla f(\mathbf{a})$（@def:gradient）。

在一元情况下，链式法则表示为 $(g \circ f)'(a) = g'(f(a)) \, f'(a)$（@thm:chain-rule）。输入$f$的微小变化$h$会使输出产生约$f'(a) h$的变化，而$g$大约把这个变化乘以$g'(f(a))$。在多元情况下，数值变为线性映射，数的乘积变为线性映射的复合。我们在陈述定理前先计算一个例子。

::: example ex:chain-first-example (手工计算与按法则计算)
设$\mathbf{f}(x, y) = (x + y^2, \ xy)$和$g(u, v) = uv$，并设$h = g \circ \mathbf{f}$，因此得$h(x, y) = (x + y^2) xy = x^2 y + x y^3$。在$\mathbf{a} = (1, 2)$处，函数$h$的偏导数为
$$ \frac{\partial h}{\partial x} = 2xy + y^3 = 12, \qquad \frac{\partial h}{\partial y} = x^2 + 3xy^2 = 13 . $$
现在逐个考虑这两个映射。点 $\mathbf{a}$ 映射到 $\mathbf{b} = \mathbf{f}(1, 2) = (5, 2)$。雅可比矩阵为
$$ J_{\mathbf{f}}(1, 2) = \begin{bmatrix} 1 & 2y \\ y & x \end{bmatrix} = \begin{bmatrix} 1 & 4 \\ 2 & 1 \end{bmatrix}, \qquad J_g(5, 2) = \begin{bmatrix} v & u \end{bmatrix} = \begin{bmatrix} 2 & 5 \end{bmatrix} . $$
它们的乘积是$\begin{bmatrix} 2 & 5 \end{bmatrix} \begin{bmatrix} 1 & 4 \\ 2 & 1 \end{bmatrix} = \begin{bmatrix} 12 & 13 \end{bmatrix}$，即$h$的偏导数组成的行。用数值验证：$h(1, 2) = 10$，$h(1.01, 2) = 10.1202$。变化量$0.1202$接近$12 \times 0.01$。
:::

@fig:chain-diagram的图示显示了这个模式。每张映射的箭头上都标着它的导数，复合映射的导数就是两个导数的复合，顺序与映射相同。

::: figure fig:chain-diagram {fig=n2-chain-diagram width=0.8}
链式法则作为一张图。映射$\mathbf{f}$将$\mathbf{a} \in \mathbb{R}^n$映射到$\mathbf{b} = \mathbf{f}(\mathbf{a}) \in \mathbb{R}^m$，映射$\mathbf{g}$将$\mathbf{b}$映射到$\mathbf{g}(\mathbf{b}) \in \mathbb{R}^p$。每条箭头携带其起点处的导数。下方的箭头是复合映射，其导数为$D\mathbf{g}(\mathbf{b}) \circ D\mathbf{f}(\mathbf{a})$，对应的矩阵为$J_{\mathbf{g}}(\mathbf{b}) J_{\mathbf{f}}(\mathbf{a})$，大小为$p \times n$。
:::

::: theorem thm:chain-rule-rn (链式法则在$\mathbb{R}^n$中)
设$U \subseteq \mathbb{R}^n$和$V \subseteq \mathbb{R}^m$为开集，设$\mathbf{f} \colon U \to \mathbb{R}^m$和$\mathbf{g} \colon V \to \mathbb{R}^p$，且$\mathbf{f}(U) \subseteq V$。若$\mathbf{f}$在$\mathbf{a}$处可微，且$\mathbf{g}$在$\mathbf{b} = \mathbf{f}(\mathbf{a})$处可微，则$\mathbf{g} \circ \mathbf{f}$在$\mathbf{a}$处可微，且
$$ D(\mathbf{g} \circ \mathbf{f})(\mathbf{a}) = D\mathbf{g}(\mathbf{b}) \circ D\mathbf{f}(\mathbf{a}) . $$
:::

::: proof
设$A = D\mathbf{f}(\mathbf{a})$和$B = D\mathbf{g}(\mathbf{b})$，并像@eq:chain-total-derivative那样写出两个余项：
$$ \mathbf{f}(\mathbf{a} + \mathbf{h}) = \mathbf{b} + A\mathbf{h} + \mathbf{r}(\mathbf{h}), \qquad \mathbf{g}(\mathbf{b} + \mathbf{k}) = \mathbf{g}(\mathbf{b}) + B\mathbf{k} + \mathbf{s}(\mathbf{k}) , $$
其中$\lVert \mathbf{r}(\mathbf{h}) \rVert / \lVert \mathbf{h} \rVert \to 0$和$\lVert \mathbf{s}(\mathbf{k}) \rVert / \lVert \mathbf{k} \rVert \to 0$。第二个公式给出$\mathbf{s}(\mathbf{0}) = \mathbf{0}$。对于小的$\mathbf{h}$，令$\mathbf{k}(\mathbf{h}) = \mathbf{f}(\mathbf{a} + \mathbf{h}) - \mathbf{b} = A\mathbf{h} + \mathbf{r}(\mathbf{h})$。则
$$ \mathbf{g}(\mathbf{f}(\mathbf{a} + \mathbf{h})) = \mathbf{g}(\mathbf{b} + \mathbf{k}(\mathbf{h})) = \mathbf{g}(\mathbf{b}) + BA\mathbf{h} + B\mathbf{r}(\mathbf{h}) + \mathbf{s}(\mathbf{k}(\mathbf{h})) . $$
映射$BA$是线性的。因此只需证明后两项除以$\lVert \mathbf{h} \rVert$后趋于0。

对于第一项，由@eq:rn-operator-inequality得$\lVert B\mathbf{r}(\mathbf{h}) \rVert \le \lVert B \rVert \, \lVert \mathbf{r}(\mathbf{h}) \rVert$，且$\lVert \mathbf{r}(\mathbf{h}) \rVert / \lVert \mathbf{h} \rVert \to 0$。

对于第二项，选$\delta_0 > 0$，使$\lVert \mathbf{h} \rVert < \delta_0$时$\lVert \mathbf{r}(\mathbf{h}) \rVert \le \lVert \mathbf{h} \rVert$成立。对这些$\mathbf{h}$，
$$ \lVert \mathbf{k}(\mathbf{h}) \rVert \le \lVert A \rVert \, \lVert \mathbf{h} \rVert + \lVert \mathbf{h} \rVert = (\lVert A \rVert + 1) \lVert \mathbf{h} \rVert . $$ {#eq:chain-k-bound}
设 $\varepsilon > 0$。存在一个 $\eta > 0$，满足 $\lVert \mathbf{s}(\mathbf{k}) \rVert \le \varepsilon \lVert \mathbf{k} \rVert$ 对于 $\lVert \mathbf{k} \rVert < \eta$；对于 $\mathbf{k} = \mathbf{0}$，这成立是因为 $\mathbf{s}(\mathbf{0}) = \mathbf{0}$。设 $\delta = \min(\delta_0, \eta / (\lVert A \rVert + 1))$。对于 $0 < \lVert \mathbf{h} \rVert < \delta$，@eq:chain-k-bound 给出 $\lVert \mathbf{k}(\mathbf{h}) \rVert < \eta$，因而
$$ \frac{\lVert \mathbf{s}(\mathbf{k}(\mathbf{h})) \rVert}{\lVert \mathbf{h} \rVert} \le \frac{\varepsilon \lVert \mathbf{k}(\mathbf{h}) \rVert}{\lVert \mathbf{h} \rVert} \le \varepsilon (\lVert A \rVert + 1) . $$
由于$\varepsilon$是任意的，这个商趋于0。因此$\mathbf{g} \circ \mathbf{f}$在$\mathbf{a}$处可导，导数为$BA$。
:::

::: lean thm:chain-rule-rn
:::

向量$\mathbf{k}(\mathbf{h})$对某个$\mathbf{h} \ne \mathbf{0}$可以是$\mathbf{0}$，例如当$\mathbf{f}$沿一条直线为常数时。一个除以$\lVert \mathbf{k}(\mathbf{h}) \rVert$的证明在这样的$\mathbf{h}$处失效。上面的证明从不除以$\lVert \mathbf{k} \rVert$：它乘以它，在界$\lVert \mathbf{s}(\mathbf{k}) \rVert \le \varepsilon \lVert \mathbf{k} \rVert$中，这个界在$\mathbf{k} = \mathbf{0}$处也成立。N1中的证明在一个变量的情形遇到同样的困难。

该定理要求的是$\mathbf{g}$的全导数，而不仅仅是它的偏导数。下一个例子说明，没有全导数，这个公式就会失效。

::: example ex:chain-partials-not-enough (偏导数并不足够。)
设 $g(x, y) = x^2 y / (x^2 + y^2)$ 对于 $(x, y) \ne (0, 0)$ 和 $g(0, 0) = 0$。第二章已证明 $g$ 是连续的，因为 $|g(x, y)| \le |y|$。在两个坐标轴上 $g = 0$，因此原点处的两个偏导数均为 0。设 $\boldsymbol{\gamma}(t) = (t, t)$。则 $g(\boldsymbol{\gamma}(t)) = t^3 / (2t^2) = t/2$ 对于 $t \ne 0$，且 $(g \circ \boldsymbol{\gamma})'(0) = 1/2$。一个包含偏导数的公式会给出 $\frac{\partial g}{\partial x}(0, 0) \cdot 1 + \frac{\partial g}{\partial y}(0, 0) \cdot 1 = 0$。所以 $g$ 在原点不可微：如果可微，则 @thm:chain-rule-rn 会推出 $(g \circ \boldsymbol{\gamma})'(0) = Dg(\mathbf{0})\boldsymbol{\gamma}'(0) = 0$。
:::

链式法则也由两个简单映射的导数给出了和与积的法则。映射$s(u, v) = u + v$是线性的，所以$Ds(u, v)(h, k) = h + k$。积映射$p(u, v) = uv$满足$p(u + h, v + k) = uv + (vh + uk) + hk$和$|hk| \le \lVert (h, k) \rVert^2$，所以$Dp(u, v)(h, k) = vh + uk$。

::: proposition prop:chain-sum-product (和与积)
设$f, g \colon U \to \mathbb{R}$在$\mathbf{a}$处可导，则$f + g$和$fg$在$\mathbf{a}$处可导，且
$$ \nabla(f + g)(\mathbf{a}) = \nabla f(\mathbf{a}) + \nabla g(\mathbf{a}), \qquad \nabla(fg)(\mathbf{a}) = g(\mathbf{a}) \nabla f(\mathbf{a}) + f(\mathbf{a}) \nabla g(\mathbf{a}) . $$
:::

::: proof
映射$\mathbf{F} = (f, g) \colon U \to \mathbb{R}^2$在$\mathbf{a}$处可微，因为它的各个分量都可微，且其雅可比矩阵的行是$\nabla f(\mathbf{a})^{\mathsf T}$和$\nabla g(\mathbf{a})^{\mathsf T}$。又$f + g = s \circ \mathbf{F}$和$fg = p \circ \mathbf{F}$，由@thm:chain-rule-rn得到两个公式：$s$的行是$(1, 1)$，$p$在$(f(\mathbf{a}), g(\mathbf{a}))$处的行是$(g(\mathbf{a}), f(\mathbf{a}))$。
:::

::: lean prop:chain-sum-product
:::

::: check chk:chain-rule
1. 设 $\boldsymbol{\gamma}(t) = (t, t^2)$ 和 $g(x, y) = xy$。由 $g(\boldsymbol{\gamma}(t)) = t^3$ 计算 $(g \circ \boldsymbol{\gamma})'(1)$，再结合 @thm:chain-rule-rn。
2. 在证明@thm:chain-rule-rn时，为何在$\mathbf{k} = \mathbf{0}$处成立界限$\lVert \mathbf{s}(\mathbf{k}) \rVert \le \varepsilon \lVert \mathbf{k} \rVert$？
:::
