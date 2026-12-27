---
title: 全导数
---

在 N1 中，$f$在$a$处的导数是数$f'(a)$，满足
$$ f(a + h) = f(a) + f'(a) h + h \, \varepsilon(h) , \qquad \varepsilon(h) \to 0 \quad (h \to 0) , $$
见@prop:linear-approximation。映射$h \mapsto f'(a)h$是线性的，误差$h \, \varepsilon(h)$相对于$h$很小。在$\mathbb{R}^n$中我们保持这种形式：增量$\mathbf{h}$变成向量，数$f'(a)$变成线性映射，绝对值变成范数。

## 定义

::: definition def:total-derivative (全导数)
设$\mathbf{f} \colon U \to \mathbb{R}^m$和$\mathbf{a} \in U$。映射$\mathbf{f}$在$\mathbf{a}$处可微，当且仅当存在一个线性映射$T \colon \mathbb{R}^n \to \mathbb{R}^m$，使得
$$ \lim_{\mathbf{h} \to \mathbf{0}} \frac{\lVert \mathbf{f}(\mathbf{a} + \mathbf{h}) - \mathbf{f}(\mathbf{a}) - T\mathbf{h} \rVert}{\lVert \mathbf{h} \rVert} = 0 . $$ {#eq:tot-derivative}
则$T$是$\mathbf{f}$在$\mathbf{a}$处的**全导数**，记作$D\mathbf{f}(\mathbf{a}) = T$。映射$\mathbf{f}$在$U$上可微，当且仅当它在$U$中的每一点都可微。
:::

::: lean def:total-derivative
:::

此极限是函数$\mathbf{h}$在@def:top-function-limit意义下的极限。它是对满足$\mathbf{a} + \mathbf{h} \in U$的$\mathbf{h} \ne \mathbf{0}$取的，这些$\mathbf{h}$构成以$\mathbf{0}$为中心、去掉中心的小球。和 N1 一样，@eq:tot-derivative说明
$$ \mathbf{f}(\mathbf{a} + \mathbf{h}) = \mathbf{f}(\mathbf{a}) + D\mathbf{f}(\mathbf{a})\mathbf{h} + \lVert \mathbf{h} \rVert \, \boldsymbol{\varepsilon}(\mathbf{h}) , \qquad \boldsymbol{\varepsilon}(\mathbf{h}) \to \mathbf{0} \quad (\mathbf{h} \to \mathbf{0}) , $$ {#eq:tot-remainder}
其中$\boldsymbol{\varepsilon}(\mathbf{h})$是误差除以$\lVert \mathbf{h} \rVert$所得的商（对$\mathbf{h} \ne \mathbf{0}$且$\boldsymbol{\varepsilon}(\mathbf{0}) = \mathbf{0}$）。要求是对所有小的$\mathbf{h}$同时成立。如@fig:tot-linear-approximation-rn所示，对每个$\varepsilon > 0$，都必须存在一个$\delta > 0$，对所有方向都适用。这正是@sec:tot-not-enough的方向导数做不到的。

::: figure fig:tot-linear-approximation-rn {fig=n2-linear-approximation-rn width=0.8}
$|f(\mathbf{a} + \mathbf{h}) - f(\mathbf{a}) - Df(\mathbf{a})\mathbf{h}| / \lVert \mathbf{h} \rVert$是$f(x, y) = e^x \cos y$在$\mathbf{a} = (0, 0)$处的相对误差，其中$Df(\mathbf{a})\mathbf{h} = h_1$。细线表示它沿 12 个方向$\mathbf{h} = r(\cos\theta, \sin\theta)$随$r$的变化，粗线是沿所有方向的最大值。它们都随$r \to 0$趋于 0，速率为$r$。
:::

::: example ex:tot-derivative-examples (由定义求导数)
1. 一个线性映射 $L \colon \mathbb{R}^n \to \mathbb{R}^m$ 满足 $L(\mathbf{a} + \mathbf{h}) - L\mathbf{a} - L\mathbf{h} = \mathbf{0}$。因此 $L$ 在每一点可微，其导数为 $DL(\mathbf{a}) = L$。映射 $\mathbf{f}(\mathbf{x}) = A\mathbf{x} + \mathbf{b}$ 对每个 $\mathbf{a}$ 都有 $D\mathbf{f}(\mathbf{a}) = A$，常数映射的导数为 0。
2. 设 $f(x, y) = xy$ 和 $\mathbf{a} = (a, b)$。则 $f(a + h, b + k) - ab = bh + ak + hk$。我们取 $T(h, k) = bh + ak$。由于 $|hk| \le (h^2 + k^2)/2$，误差满足
$$ \frac{|hk|}{\lVert (h, k) \rVert} \le \frac{\lVert (h, k) \rVert}{2} \to 0 . $$
所以$f$在$(a, b)$处可微，导数为$Df(a, b)(h, k) = bh + ak$。
3. 设 $f(\mathbf{x}) = \lVert \mathbf{x} \rVert^2 = \mathbf{x} \cdot \mathbf{x}$ 在 $\mathbb{R}^n$ 上。则 $f(\mathbf{a} + \mathbf{h}) = \lVert \mathbf{a} \rVert^2 + 2\,\mathbf{a} \cdot \mathbf{h} + \lVert \mathbf{h} \rVert^2$，且误差 $\lVert \mathbf{h} \rVert^2$ 除以 $\lVert \mathbf{h} \rVert$ 趋于 0。所以 $Df(\mathbf{a})\mathbf{h} = 2\,\mathbf{a} \cdot \mathbf{h}$。
:::

## 唯一性及初步结论

::: theorem thm:total-derivative-unique (全导数是唯一的)
设$\mathbf{f} \colon U \to \mathbb{R}^m$和$\mathbf{a} \in U$。若线性映射$T$和$S$均满足@eq:tot-derivative，则$T = S$。
:::

::: proof
设$\mathbf{u}$为单位向量。对于小的$t > 0$，点$\mathbf{a} + t\mathbf{u}$位于$U$内，且$\lVert t\mathbf{u} \rVert = t$。令$\mathbf{h} = t\mathbf{u}$。由三角不等式，
$$ \lVert (T - S)(t\mathbf{u}) \rVert \le \lVert \mathbf{f}(\mathbf{a} + \mathbf{h}) - \mathbf{f}(\mathbf{a}) - S\mathbf{h} \rVert + \lVert \mathbf{f}(\mathbf{a} + \mathbf{h}) - \mathbf{f}(\mathbf{a}) - T\mathbf{h} \rVert . $$
左边是$t \, \lVert (T - S)\mathbf{u} \rVert$，因为$T - S$是线性的。我们除以$t = \lVert \mathbf{h} \rVert$，并令$t \to 0$。右边的两项都由@eq:tot-derivative趋于0，所以$(T - S)\mathbf{u} = \mathbf{0}$。每一个非零向量都是某个单位向量的倍数，因此$T - S$是零映射。
:::

::: lean thm:total-derivative-unique
:::

证明利用了$U$是开集的事实：从$\mathbf{a}$我们可以向每个方向稍微移动$\mathbf{u}$。下一个结论将全导数与方向导数联系起来。

::: proposition prop:tot-directional-linear (导数给出方向导数。)
设$\mathbf{f}$在$\mathbf{a}$处可导。则对每一个$\mathbf{u} \in \mathbb{R}^n$，方向导数$D_{\mathbf{u}} \mathbf{f}(\mathbf{a})$存在，且
$$ D_{\mathbf{u}} \mathbf{f}(\mathbf{a}) = D\mathbf{f}(\mathbf{a})\mathbf{u} . $$ {#eq:tot-directional-linear}
特别地，$\partial_i \mathbf{f}(\mathbf{a}) = D\mathbf{f}(\mathbf{a})\mathbf{e}_i$，并且$\mathbf{u} \mapsto D_{\mathbf{u}} \mathbf{f}(\mathbf{a})$是线性的。
:::

::: proof
对于$\mathbf{u} = \mathbf{0}$两边都是$\mathbf{0}$。设$\mathbf{u} \ne \mathbf{0}$，并将$\mathbf{h} = t\mathbf{u}$与$t \ne 0$取小值。由线性性得$D\mathbf{f}(\mathbf{a})(t\mathbf{u}) = t \, D\mathbf{f}(\mathbf{a})\mathbf{u}$，所以
$$ \Big\lVert \frac{\mathbf{f}(\mathbf{a} + t\mathbf{u}) - \mathbf{f}(\mathbf{a})}{t} - D\mathbf{f}(\mathbf{a})\mathbf{u} \Big\rVert = \lVert \mathbf{u} \rVert \, \frac{\lVert \mathbf{f}(\mathbf{a} + \mathbf{h}) - \mathbf{f}(\mathbf{a}) - D\mathbf{f}(\mathbf{a})\mathbf{h} \rVert}{\lVert \mathbf{h} \rVert} . $$
当$t \to 0$时，有$\mathbf{h} \to \mathbf{0}$，且由@eq:tot-derivative右边趋于 0。
:::

::: lean prop:tot-directional-linear
:::

现在@sec:tot-not-enough的例子已经解决。函数$f$的@ex:tot-bad-function在原点不可导，因为其大部分方向导数在该点不存在。函数$g$的@ex:tot-all-directions在原点也不可导，因为$\mathbf{u} \mapsto D_{\mathbf{u}} g(0, 0)$不是线性的。下一个结果给出了这两个例子的第三个原因。

::: proposition prop:differentiable-continuous-rn (可微映射是连续的。)
如果$\mathbf{f}$在$\mathbf{a}$处可微，则$\mathbf{f}$在$\mathbf{a}$处连续。
:::

::: proof
由@eq:tot-remainder及@def:operator-norm的算子范数，
$$ \lVert \mathbf{f}(\mathbf{a} + \mathbf{h}) - \mathbf{f}(\mathbf{a}) \rVert \le \lVert D\mathbf{f}(\mathbf{a})\mathbf{h} \rVert + \lVert \mathbf{h} \rVert \, \lVert \boldsymbol{\varepsilon}(\mathbf{h}) \rVert \le \big( \lVert D\mathbf{f}(\mathbf{a}) \rVert + \lVert \boldsymbol{\varepsilon}(\mathbf{h}) \rVert \big) \lVert \mathbf{h} \rVert , $$
当$\mathbf{h} \to \mathbf{0}$时，右边趋于 0。
:::

::: lean prop:differentiable-continuous-rn
:::

## 规则

和的导数等于导数的和。若$\mathbf{f}$和$\mathbf{g}$在$\mathbf{a}$可导，且$c$为一数，则$\mathbf{f} + \mathbf{g}$和$c\mathbf{f}$在$\mathbf{a}$可导，且
$$ D(\mathbf{f} + \mathbf{g})(\mathbf{a}) = D\mathbf{f}(\mathbf{a}) + D\mathbf{g}(\mathbf{a}) , \qquad D(c\mathbf{f})(\mathbf{a}) = c \, D\mathbf{f}(\mathbf{a}) . $$
要看第一条规则，把@eq:tot-remainder中的两个误差相加，再用三角不等式。乘积法则见@exr:tot-product-rule，链式法则见第五章。下一个结果让我们可以逐个坐标处理。

::: proposition prop:tot-coordinates (按坐标判定可微性)
映射 $\mathbf{f} = (f_1, \dots, f_m)$在 $\mathbf{a}$处可微，当且仅当每个 $f_i$在 $\mathbf{a}$处可微。则 $D\mathbf{f}(\mathbf{a})\mathbf{h} = \big(Df_1(\mathbf{a})\mathbf{h}, \dots, Df_m(\mathbf{a})\mathbf{h}\big)$。
:::

::: proof
线性映射$T \colon \mathbb{R}^n \to \mathbb{R}^m$的坐标$T_1, \dots, T_m$都是线性的，而任意一组线性映射$T_i \colon \mathbb{R}^n \to \mathbb{R}$都给出这样的$T$。对于向量$\mathbf{y} \in \mathbb{R}^m$，有$|y_i| \le \lVert \mathbf{y} \rVert \le |y_1| + \dots + |y_m|$。把它用于$\mathbf{y} = \mathbf{f}(\mathbf{a} + \mathbf{h}) - \mathbf{f}(\mathbf{a}) - T\mathbf{h}$，其坐标为$y_i = f_i(\mathbf{a} + \mathbf{h}) - f_i(\mathbf{a}) - T_i\mathbf{h}$。所以，@eq:tot-derivative中的商趋于 0，当且仅当每个坐标的同类商都趋于 0。
:::

::: lean prop:tot-coordinates
:::

::: remark rem:tot-names (其他名称)
全导数也叫$\mathbf{f}$在$\mathbf{a}$处的弗雷歇导数或微分。有些书用$d\mathbf{f}_{\mathbf{a}}$或$\mathbf{f}'(\mathbf{a})$表示它。在 Mathlib 中，@eq:tot-derivative对应`HasFDerivAt f T a`，$D\mathbf{f}(\mathbf{a})$对应`fderiv ℝ f a`。
:::

::: check chk:tot-derivative
由@def:total-derivative说明$f(x, y) = x^2 + y^2$在$(1, 2)$处可微，并求$Df(1, 2)(h, k)$。然后用@prop:differentiable-continuous-rn再次说明函数$g$（见@ex:tot-all-directions）在原点不可微。
:::
