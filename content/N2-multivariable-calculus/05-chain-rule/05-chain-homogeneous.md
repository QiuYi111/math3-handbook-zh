---
title: 齐次函数与欧拉恒等式
---

取$f(x, y) = x^3 - 3xy^2$，把两个变量都乘以 2。每一项的次数都是 3，所以$f(2x, 2y) = 8 f(x, y)$，且对每个$t > 0$有$f(tx, ty) = t^3 f(x, y)$。现在计算$x \, \partial f / \partial x + y \, \partial f / \partial y$：
$$ x(3x^2 - 3y^2) + y(-6xy) = 3x^3 - 9xy^2 = 3 f(x, y) . $$
因子3就是次数本身。本节说明，这两个事实本质上是同一个事实，通过链式法则可以看出来。

一个集合$C \subseteq \mathbb{R}^n$是锥，当且仅当$t\mathbf{x} \in C$对所有$\mathbf{x} \in C$和所有$t > 0$成立。开放锥的例子有$\mathbb{R}^n$、$\mathbb{R}^n \setminus \{\mathbf{0}\}$，以及开放象限$\{x > 0, \ y > 0\}$。

::: definition def:homogeneous-function (齐次函数)
设$C \subseteq \mathbb{R}^n$为锥，$k$为实数。函数$f \colon C \to \mathbb{R}$称为$k$次**齐次函数**，如果
$$ f(t\mathbf{x}) = t^k f(\mathbf{x}) \quad \text{for all } \mathbf{x} \in C \text{ and } t > 0 . $$
:::

::: lean def:homogeneous-function
:::

在每条射线$\{t\mathbf{x} : t > 0\}$上，$k$次齐次函数是$t^k$的倍数。所以它在单位球面上的值就决定了它各处的值：对$\mathbf{x} \ne \mathbf{0}$，$f(\mathbf{x}) = \lVert \mathbf{x} \rVert^k f(\mathbf{x} / \lVert \mathbf{x} \rVert)$。

::: example ex:chain-homogeneous-examples (齐次函数)
1. 所有项的次数都是$k$的多项式，例如$x^2 y + y^3$或$x^3 - 3xy^2$，在$\mathbb{R}^n$上是$k$次齐次多项式。这样的多项式称为$k$次型；A1中的二次型就是$k = 2$的情形（@def:quadratic-form）。
2. 范数$\lVert \mathbf{x} \rVert$是 1 次齐次函数；点质量的势$1 / \lVert \mathbf{x} \rVert$在$\mathbb{R}^3 \setminus \{\mathbf{0}\}$上是$-1$次齐次函数。
3. 函数$x/y$在半平面$y > 0$上是齐次的，次数为0。它在从原点出发的每条射线上都是常数。
4. 在经济学中，一家企业以资本$K > 0$和劳动$L > 0$为投入的产出，常用$F(K, L) = K^{\alpha} L^{1 - \alpha}$（$0 < \alpha < 1$）来建模，这叫柯布-道格拉斯函数。它是 1 次齐次函数：资本和劳动都加倍，产出也加倍。
:::

::: proposition prop:euler-homogeneous (欧拉恒等式)
设$C \subseteq \mathbb{R}^n$为开锥，$f \colon C \to \mathbb{R}$可微。则$f$是$k$次齐次函数当且仅当
$$ \mathbf{x} \cdot \nabla f(\mathbf{x}) = \sum_{i=1}^{n} x_i \frac{\partial f}{\partial x_i}(\mathbf{x}) = k f(\mathbf{x}) \quad \text{for all } \mathbf{x} \in C . $$ {#eq:chain-euler}
:::

::: proof
固定$\mathbf{x} \in C$。曲线$t \mapsto t\mathbf{x}$（对$t > 0$）的速度为$\mathbf{x}$，所以由@eq:chain-along-curve得
$$ \frac{d}{dt} f(t\mathbf{x}) = \nabla f(t\mathbf{x}) \cdot \mathbf{x} . $$
首先假设$f$是$k$次齐次函数。则$f(t\mathbf{x}) = t^k f(\mathbf{x})$，其对$t$的导数为$k t^{k-1} f(\mathbf{x})$。在$t = 1$处，两个导数给出@eq:chain-euler。

反之，假设@eq:chain-euler。对$t > 0$，令$\psi(t) = t^{-k} f(t\mathbf{x})$。由乘积法则及点$t\mathbf{x}$处的@eq:chain-euler得
$$ \psi'(t) = -k t^{-k-1} f(t\mathbf{x}) + t^{-k} \, \nabla f(t\mathbf{x}) \cdot \mathbf{x} = t^{-k-1} \big( (t\mathbf{x}) \cdot \nabla f(t\mathbf{x}) - k f(t\mathbf{x}) \big) = 0 . $$
由@prop:zero-derivative-constant知，$\psi$在$(0, \infty)$上为常数，故$\psi(t) = \psi(1) = f(\mathbf{x})$，即$f(t\mathbf{x}) = t^k f(\mathbf{x})$。
:::

::: lean prop:euler-homogeneous
:::

::: example ex:chain-cobb-douglas (经济学中的欧拉恒等式)
对于 1 次齐次函数$F(K, L) = K^{\alpha} L^{1 - \alpha}$，@eq:chain-euler化为
$$ K \frac{\partial F}{\partial K} + L \frac{\partial F}{\partial L} = F(K, L) . $$
偏导数是边际产量：每增加一单位资本或劳动所带来的额外产出。如果每一单位资本获得其边际产量，每一单位劳动也获得其边际产量，那么各项支付加总起来就等于全部产出。根据$\alpha = 0.3$，资本获得$K \cdot 0.3 F / K = 0.3 F$，劳动获得$0.7 F$。
:::

齐次函数的偏导数也是齐次的，次数减少一。对$f(t\mathbf{x}) = t^k f(\mathbf{x})$关于$x_i$求偏导，保持$t$不变。链式法则在左边产生因子$t$，因此得$t \, \frac{\partial f}{\partial x_i}(t\mathbf{x}) = t^k \frac{\partial f}{\partial x_i}(\mathbf{x})$，且
$$ \frac{\partial f}{\partial x_i}(t\mathbf{x}) = t^{k-1} \frac{\partial f}{\partial x_i}(\mathbf{x}) . $$
对于一阶的$f = \lVert \mathbf{x} \rVert$，梯度$\mathbf{x} / \lVert \mathbf{x} \rVert$是零阶的：它在每条射线上都是同一个单位向量。

::: check chk:chain-homogeneous
1. $f(x, y) = \sqrt{x^4 + y^4}$的次数是多少？在$(1, 1)$处检查@eq:chain-euler是否适用于它。
2. 在$\mathbb{R}^2 \setminus \{\mathbf{0}\}$上的零次函数在每条射线上都是常数。为什么@eq:chain-euler说它的梯度与$\mathbf{x}$垂直？
:::
