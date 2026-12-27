---
title: 导子
---

@sec:tgt-velocities发现，$S^2$的切向量通过一个满足乘积法则的线性映射作用于函数。我们现在把这个性质作为定义。这个定义只用到$M$上的光滑函数，所以它对每个流形都适用，不管流形外面有没有包围它的空间。

## 一点处的导子

集合$C^\infty(M)$在逐点加法和数乘下是向量空间，两个光滑函数的乘积$fg$是光滑的。在图册中，$\widehat{fg} = \hat{f}\hat{g}$，是$\mathbb{R}^n$的开集上光滑函数的乘积。

::: definition def:tgt-derivation (一点处的导子)
设$M$为一个光滑流形，$p \in M$。点$p$处的**导数**是线性映射$v \colon C^\infty(M) \to \mathbb{R}$，使得
$$ v(fg) = f(p) \, v(g) + g(p) \, v(f) \qquad \text{for all } f, g \in C^\infty(M) . $$ {#eq:tgt-leibniz}
:::

::: lean def:tgt-derivation
:::

方程@eq:tgt-leibniz是$p$处的乘积法则，也叫莱布尼茨法则。$f$和$g$的取值只在$p$这一点上起作用。

::: definition def:tgt-tangent-space (切空间)
在$p$处的所有导数构成流形$M$在$p$点的**切空间**，记作$T_pM$。它在如下运算下构成一个向量空间。
$$ (v + w)(f) = v(f) + w(f) , \qquad (cv)(f) = c \, v(f) . $$
$M$在$p$处的一个**切向量**是$T_pM$的一个元素。
:::

::: lean def:tgt-tangent-space
:::

两个在$p$处的导数之和仍然是在$p$处的一个导数，因为@eq:tgt-leibniz的两边关于$v$都是线性的。所以$T_pM$是$C^\infty(M)$的对偶空间的一个子空间，而这个对偶空间是无限维的。本节的定理是：对于一个$n$维流形，$T_pM$的维数是$n$。

::: example ex:tgt-directional (方向导数)
设$\mathbf{a} \in \mathbb{R}^n$且$\mathbf{v} \in \mathbb{R}^n$。方向导数
$$ D_{\mathbf{v}}|_{\mathbf{a}} f = D_{\mathbf{v}} f(\mathbf{a}) = \sum_{i=1}^n v^i \, \frac{\partial f}{\partial x^i}(\mathbf{a}) $$
由偏导数的乘积法则可知，它在$\mathbf{a}$处是一个导数。特别地，偏导数$\partial/\partial x^i|_{\mathbf{a}} \colon f \mapsto \partial_i f(\mathbf{a})$在$\mathbf{a}$处是导数。在$S^2$上，曲线的速度通过@eq:tgt-velocity-derivative给出一个导数。
:::

并非$C^\infty(M)$上的每一个线性映射都是导数。在$\mathbb{R}$上，映射$f \mapsto f(0)$是线性的，但$f = g = 1$在@eq:tgt-leibniz左边给出$1$，在右边给出$2$。映射$f \mapsto f''(0)$也不成立，因为$(fg)'' = f''g + 2f'g' + fg''$多出一项$2f'(0)g'(0)$。导数只看到$f$在$p$处的一阶导数。@fig:tgt-derivation说明了这一点：$D_{\mathbf{v}} f(\mathbf{a})$是函数$f$的图像在过点$\mathbf{a}$且方向为$\mathbf{v}$的直线上的斜率。

::: figure fig:tgt-derivation {fig=g4-tgt-derivation width=1.0}
导数作为斜率。（a）函数$f(x, y) = 1 + x^2/2 - y^2/3 + xy/4$在平面上的图像：过点$\mathbf{a} = (0.5, 0.5)$、方向为$\mathbf{v} = (1, 0.6)$的直线，该直线上方图像对应的曲线，以及该曲线在$\mathbf{a}$处的切线。（b）函数$t \mapsto f(\mathbf{a} + t\mathbf{v})$，它与（a）中的曲线有相同的切线，其斜率为$D_{\mathbf{v}} f(\mathbf{a})$。
:::

::: proposition prop:tgt-constants (导数会消去常数。)
设$v \in T_pM$。那么对每个常数函数$c$，都有$v(c) = 0$。若$f(p) = g(p) = 0$，则$v(fg) = 0$。
:::

::: proof
在@eq:tgt-leibniz中取$f = g = 1$，就得到$v(1) = v(1 \cdot 1) = 1 \cdot v(1) + 1 \cdot v(1) = 2v(1)$。所以$v(1) = 0$，再由线性性得$v(c) = c \, v(1) = 0$。若$f(p) = g(p) = 0$，则@eq:tgt-leibniz右边的两项都等于零。
:::

::: lean prop:tgt-constants
:::

## 导数是局部的

一个导数定义在$M$上的所有函数上。我们希望它只依赖于$f$在$p$附近的值。为了证明这一点，我们需要一些函数，它们在$p$附近等于$1$，在远离$p$处等于$0$。第4章会仔细研究这些隆起函数；这里我们构造所需的函数。

::: lemma lem:tgt-bump (一个隆起函数)
设$W$是点$p$在$M$中的一个开邻域。存在一个$\beta \in C^\infty(M)$，使得$0 \le \beta \le 1$、该函数在$p$的某个开邻域上等于$\beta = 1$，而它在紧集$K \subseteq W$之外等于$\beta = 0$。
:::

::: proof
令当$t > 0$时$g(t) = e^{-1/t}$，当$t \le 0$时$g(t) = 0$。由N1中@ex:tay-flat的论证，该函数在$\mathbb{R}$上光滑。$H(t) = g(t)/\big( g(t) + g(1 - t) \big)$同样光滑，因为分母是正的。当$t \le 0$时$H = 0$，当$t \ge 1$时$H = 1$，且$0 \le H \le 1$。

取$p$处的一个光滑图册$(U, \varphi)$，使$U \subseteq W$且$\varphi(p) = \mathbf{0}$，并取一个$r > 0$，使得以$\mathbf{0}$为球心的闭球$\bar{B}_{2r}$包含在$\varphi(U)$中。函数
$$ b(\mathbf{x}) = H\Big( \frac{4r^2 - \lVert \mathbf{x} \rVert^2}{3r^2} \Big) $$
该函数在$\mathbb{R}^n$上光滑，当$\lVert \mathbf{x} \rVert \le r$时等于$1$，当$\lVert \mathbf{x} \rVert \ge 2r$时等于$0$。令$\beta = b \circ \varphi$在$U$上成立，且$\beta = 0$在$U$之外成立。因为它是紧集在连续映射$\varphi^{-1}$下的像，所以集合$K = \varphi^{-1}(\bar{B}_{2r})$是紧集。由于$M$是豪斯多夫空间，$K$是闭集。在开集$U$上，$\beta$是$b$与坐标图的复合，因此是光滑的。在开集$M \setminus K$上，$\beta = 0$。这两个开集覆盖$M$，所以$\beta$是光滑的。它在包含$p$的开集$\varphi^{-1}(B_r)$上等于$1$。
:::

::: lean lem:tgt-bump
:::

这正是流形的豪斯多夫条件在微积分中起作用的地方。在带两个原点的直线上，位于一个原点处的隆起函数无法在另一个原点附近消失，因此证明失效。

::: proposition prop:tgt-local (导数是局部的) {lean="none: this library has the tangent space as the space of derivations at a point, but not this result"}
设$v \in T_pM$，并设$f, g \in C^\infty(M)$在点$p$的某个邻域上取值相同。那么$v(f) = v(g)$。
:::

::: proof
设$h = f - g$。它在点$p$的某个开邻域$W$上恒为零。取$\beta$如@lem:tgt-bump所述。那么在整个$M$上都有$\beta h = 0$：在$W$上，因为$h = 0$；在$K \subseteq W$之外，因为$\beta = 0$。所以$0 = v(\beta h) = \beta(p) \, v(h) + h(p) \, v(\beta) = v(h)$，因为$\beta(p) = 1$且$h(p) = 0$。
:::

局部性使我们能够比较$M$的切空间与开集$U \ni p$的切空间。开集$U$是一个流形，它在$U$中的坐标图取自$M$（@prop:smf-open-subset）。

::: proposition prop:tgt-open-subset (开子集的切空间) {lean="none: this library has the tangent space as the space of derivations at a point, but not this result"}
设$U$是$M$的一个开子集，且$p \in U$。把$v$送到导数$f \mapsto v(f|_U)$的映射$T_pU \to T_pM$是向量空间的同构。
:::

::: proof
映射$\iota(v) \colon f \mapsto v(f|_U)$在$p$处是一个导数，因为限制保持和与乘积。映射$\iota$是线性的。我们来构造它的逆。取邻域$U$的$p$处的一个隆起函数$\beta$，如@lem:tgt-bump所述。对$f \in C^\infty(U)$，令$\tilde{f}$在$U$上等于$\beta f$，在$U$之外等于$0$。如@lem:tgt-bump的证明中那样，$\tilde{f}$在$M$上光滑，并且在$p$附近与$f$一致。对$w \in T_pM$，令$\kappa(w)(f) = w(\tilde{f})$。

这是一个导数。函数$\widetilde{fg}$和$\tilde{f}\tilde{g}$在$p$附近一致，在那里它们都等于$fg$。由@prop:tgt-local可知，$w(\widetilde{fg}) = w(\tilde{f}\tilde{g}) = f(p) \, w(\tilde{g}) + g(p) \, w(\tilde{f})$。

这两个映射互为逆映射。对$f \in C^\infty(M)$，有$\iota(\kappa(w))(f) = w\big( (f|_U)^\sim \big) = w(f)$，因为$(f|_U)^\sim$在$p$附近与$f$一致。对$f \in C^\infty(U)$，有$\kappa(\iota(v))(f) = v(\tilde{f}|_U) = v(f)$，由@prop:tgt-local在流形$U$上成立。
:::

从现在开始，我们通过这个映射将$T_pU$与$T_pM$等同起来。在$p$处的切向量作用于在$p$附近定义的函数。

## 欧几里得空间的切空间

对于$\mathbb{R}^n$，我们可以求出所有导数。所用的工具是哈达玛公式，它把一个函数表示成它在$\mathbf{a}$处的值，加上各个坐标差$x^i - a^i$乘以光滑函数之和。

::: proposition prop:tgt-hadamard (哈达玛引理) {lean="none: this library has not stated it yet"}
设$U \subseteq \mathbb{R}^n$是以$\mathbf{a}$为中心的开球，或者就是$\mathbb{R}^n$，并设$f \in C^\infty(U)$。存在$g_1, \dots, g_n \in C^\infty(U)$，使得
$$ f(\mathbf{x}) = f(\mathbf{a}) + \sum_{i=1}^n (x^i - a^i) \, g_i(\mathbf{x}) \quad \text{for } \mathbf{x} \in U , \qquad g_i(\mathbf{a}) = \frac{\partial f}{\partial x^i}(\mathbf{a}) . $$ {#eq:tgt-hadamard}
:::

::: proof
对于$\mathbf{x} \in U$，从$\mathbf{a}$到$\mathbf{x}$的线段位于$U$内。根据微积分基本定理和链式法则，
$$ f(\mathbf{x}) - f(\mathbf{a}) = \int_0^1 \frac{d}{dt} f\big( \mathbf{a} + t(\mathbf{x} - \mathbf{a}) \big) \, dt = \sum_{i=1}^n (x^i - a^i) \int_0^1 \frac{\partial f}{\partial x^i}\big( \mathbf{a} + t(\mathbf{x} - \mathbf{a}) \big) \, dt . $$
设$g_i(\mathbf{x})$是最后一个积分。在$\mathbf{x} = \mathbf{a}$处，被积函数是常数$\partial_i f(\mathbf{a})$，所以$g_i(\mathbf{a}) = \partial_i f(\mathbf{a})$。被积函数关于$(t, \mathbf{x})$光滑，且对每个闭球$\bar{B} \subseteq U$，它对$\mathbf{x}$的每一阶导数在$[0, 1] \times \bar{B}$上都有界。因此，把N1的@lem:tech-differentiate-under每次应用于一个变量，就可以在积分号下求导任意多次。因此$g_i$是光滑的。
:::

对于$n = 1$和$a = 0$，引理给出$f(x) = f(0) + x \, g(x)$，其中$g(x) = \int_0^1 f'(tx) \, dt$；当$x \ne 0$时它等于$(f(x) - f(0))/x$，当$x = 0$时等于$f'(0)$。对于$f = \cos$，得到$g(x) = (\cos x - 1)/x$。哈达玛引理说明，这个商式在$0$处补上定义后是光滑的。

::: theorem thm:tgt-basis (欧几里得空间的切空间) {lean="none: the proof needs Hadamard's lemma, which this library has not stated yet"}
设$\mathbf{a} \in \mathbb{R}^n$。导数$\partial/\partial x^1|_{\mathbf{a}}, \dots, \partial/\partial x^n|_{\mathbf{a}}$构成$T_{\mathbf{a}}\mathbb{R}^n$的一组基。每个$v \in T_{\mathbf{a}}\mathbb{R}^n$都是沿向量$\mathbf{v} = \big( v(x^1), \dots, v(x^n) \big)$的方向导数$D_{\mathbf{v}}|_{\mathbf{a}}$：
$$ v = \sum_{i=1}^n v(x^i) \, \frac{\partial}{\partial x^i}\Big|_{\mathbf{a}} . $$ {#eq:tgt-basis}
所以$\mathbf{v} \mapsto D_{\mathbf{v}}|_{\mathbf{a}}$是同构$\mathbb{R}^n \to T_{\mathbf{a}}\mathbb{R}^n$，并且$\dim T_{\mathbf{a}}\mathbb{R}^n = n$。对每个包含$T_{\mathbf{a}}U$的开集$U \ni \mathbf{a}$，同样的结论也成立。
:::

::: proof
*独立性。* 用组合$\sum_i c^i \, \partial/\partial x^i|_{\mathbf{a}}$作用于坐标函数$x^j$，结果是$c^j$。所以如果该组合为$0$，则所有$c^j$都为$0$。

*张成。* 设$v \in T_{\mathbf{a}}\mathbb{R}^n$且$f \in C^\infty(\mathbb{R}^n)$。按@eq:tgt-hadamard把$f$写成展开式，其中$U = \mathbb{R}^n$。由线性性，得到@prop:tgt-constants和@eq:tgt-leibniz，
$$ v(f) = v\big( f(\mathbf{a}) \big) + \sum_{i=1}^n \Big( (a^i - a^i) \, v(g_i) + g_i(\mathbf{a}) \, v(x^i - a^i) \Big) = \sum_{i=1}^n v(x^i) \, \frac{\partial f}{\partial x^i}(\mathbf{a}) . $$
这是@eq:tgt-basis应用于$f$。对于开集$U \ni \mathbf{a}$，使用@prop:tgt-open-subset。
:::

这个证明显示了乘积法则在何处发挥作用。导数消去了常数$f(\mathbf{a})$，也消去了在$\mathbf{a}$处为零的两个函数的乘积$(x^i - a^i)(g_i - g_i(\mathbf{a}))$。剩下的部分是$f$的一阶项，导数必须把它当作方向导数来作用。哈达玛引理要求$f$光滑。对于$C^k$类且$k$有限的函数，某点处导数的空间是无限维的，这个定义就会失效。

::: check chk:tgt-derivations
1. 下列映射中，哪些是$C^\infty(\mathbb{R}^2)$上在$\mathbf{0}$处的导数：$f \mapsto \partial_1 f(\mathbf{0}) - 3\partial_2 f(\mathbf{0})$、$f \mapsto \partial_1 f(\mathbf{0}) + f(\mathbf{0})$、$f \mapsto \partial_1 \partial_2 f(\mathbf{0})$？
2. 设$v \in T_{\mathbf{0}}\mathbb{R}^2$，且$v(x) = 2$、$v(y) = -1$。计算$v(e^x \cos y)$。
3. 求@eq:tgt-hadamard在$f(x, y) = x^2 y$和$\mathbf{a} = (1, 1)$处的函数$g_1, g_2$。
:::
