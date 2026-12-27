---
title: 施瓦茨引理
---

最大模原理用函数在区域边界上的值来限制它在区域内的取值。对于把圆盘映入自身、且固定$0$的映射，这一限制有一个精确的形式。它容易证明，也有很多应用。

::: theorem thm:conf-schwarz-lemma (施瓦茨引理)
设$f \colon \mathbb{D} \to \mathbb{D}$为全纯映射，且$f(0) = 0$。则
$$ |f(z)| \le |z| \quad \text{for } z \in \mathbb{D} , \qquad |f'(0)| \le 1 . $$ {#eq:conf-schwarz}
若对某个$z_0 \ne 0$有$|f(z_0)| = |z_0|$，或若$|f'(0)| = 1$，则$f(z) = e^{i\theta} z$，其中$\theta$为实数。
:::

::: proof
由@thm:cif-analytic，在$\mathbb{D}$上有$f(z) = \sum_{n \ge 1} c_n z^n$，且没有常数项，因为$f(0) = 0$。所以$g(z) = \sum_{n \ge 1} c_n z^{n-1}$在$\mathbb{D}$上全纯，并且当$z \ne 0$时$g(z) = \frac{f(z)}{z}$，此外$g(0) = c_1 = f'(0)$。设$0 < r < 1$。在圆周$|z| = r$上，有$|g(z)| < \frac{1}{r}$，因为$|f| < 1$。由@cor:cif-maximum-boundary，同样的界在闭圆盘$|z| \le r$上也成立。固定$z$，令$r \to 1$：则$|g(z)| \le 1$，即@eq:conf-schwarz。

若$|f(z_0)| = |z_0|$且$z_0 \ne 0$，或$|f'(0)| = 1$，则$|g|$在$\mathbb{D}$的某点处取到最大值$1$。由最大模原理（@thm:cif-maximum-modulus），$g$是模为$1$的常数，因此$g = e^{i\theta}$且$f(z) = e^{i\theta} z$。
:::

::: lean thm:conf-schwarz-lemma
:::

**施瓦茨引理**这个名称指的是@thm:conf-schwarz-lemma。@fig:conf-schwarz展示了它对于从圆盘到自身的映射的情形：每个圆$|z| = r$都映射到同一个圆内部的曲线。

::: figure fig:conf-schwarz {fig=n5-conf-schwarz width=0.45}
圆$|z| = 0.3, 0.6, 0.9$（虚线）以及它们在$f(z) = z \frac{z + 0.5}{1 + 0.5 z}$下的像，该映射把$\mathbb{D}$映入$\mathbb{D}$，且$f(0) = 0$。在三个圆上$|f|$的最大值分别是$0.209$、$0.508$和$0.869$，在点$r > 0$处取到。这里$f'(0) = 0.5$。
:::

## 单位圆盘的自同构

::: theorem thm:conf-disc-automorphisms (单位圆盘的自同构) {lean="none: needs the lemma of Schwarz for a map and for its inverse and the case of equality; the proof is long"}
$\mathbb{D}$的自同构是这些映射
$$ f(z) = e^{i\theta} \frac{z - a}{1 - \bar a z} , \qquad a \in \mathbb{D}, \quad \theta \in \mathbb{R} . $$ {#eq:conf-disc-automorphisms}
特别地，$\mathbb{D}$的每个自同构都是莫比乌斯变换，而固定$0$的自同构是旋转。
:::

::: proof
由@prop:conf-phi，这些映射都是自同构。设$f$是$\mathbb{D}$的自同构，并设$a = f^{-1}(0)$。则$g = f \circ \varphi_{-a}$是自同构，且$g(0) = f(a) = 0$。对$g$和$g^{-1}$应用施瓦茨引理，得到$|g(z)| \le |z|$和$|z| = |g^{-1}(g(z))| \le |g(z)|$。因此，对所有$z$有$|g(z)| = |z|$；再由等号情形得$g(z) = e^{i\theta} z$。于是$f = g \circ \varphi_a = e^{i\theta} \varphi_a$。
:::

这个证明展示了引理的一般用法：先用映射$\varphi_a$把一个点移到$0$，再应用引理。同样的步骤可以给出引理的一种无不动点形式。

## 施瓦茨-皮克引理

::: theorem thm:conf-schwarz-pick (施瓦茨-皮克引理)
设$f \colon \mathbb{D} \to \mathbb{D}$是全纯的。对所有$z, w \in \mathbb{D}$，
$$ \left| \frac{f(z) - f(w)}{1 - \overline{f(w)} f(z)} \right| \le \left| \frac{z - w}{1 - \bar w z} \right| , \qquad \frac{|f'(z)|}{1 - |f(z)|^2} \le \frac{1}{1 - |z|^2} . $$ {#eq:conf-schwarz-pick}
若第一个不等式对某一对$z \ne w$取等号，或第二个不等式对某一个$z$取等号，则$f$是$\mathbb{D}$的自同构，并且处处取等号。
:::

::: proof
固定 $w$，并令 $g = \varphi_{f(w)} \circ f \circ \varphi_{-w}$。它将 $\mathbb{D}$ 映射到 $\mathbb{D}$，且 $g(0) = \varphi_{f(w)}(f(w)) = 0$。由施瓦茨引理，得 $|g(\zeta)| \le |\zeta|$。令 $\zeta = \varphi_w(z)$。于是 $g(\zeta) = \varphi_{f(w)}(f(z))$，不等式变为 $|\varphi_{f(w)}(f(z))| \le |\varphi_w(z)|$，这正是 @eq:conf-schwarz-pick 的第一部分。对于第二部分，使用 $|g'(0)| \le 1$，并结合链式法则与 @eq:conf-phi-derivative：
$$ g'(0) = \varphi_{f(w)}'(f(w)) \, f'(w) \, \varphi_{-w}'(0) = \frac{f'(w) (1 - |w|^2)}{1 - |f(w)|^2} . $$
等号成立时，由施瓦茨引理，$g$是一个旋转，因此 $f = \varphi_{-f(w)} \circ g \circ \varphi_w$ 是自同构。
:::

::: lean thm:conf-schwarz-pick
:::

**施瓦茨-皮克引理**指出，量$\rho(z, w) = \big| \frac{z - w}{1 - \bar w z} \big|$在圆盘到自身的全纯映射下不会增大，而自同构保持它不变。第二种形式衡量长度：在$z$处一条欧几里得长度为$\ell$的曲线具有“大小”$\frac{2 \ell}{1 - |z|^2}$，全纯映射不会增大它。因子$2$是一个约定，它使该几何的曲率等于$-1$。

## 双曲距离

::: definition def:conf-hyperbolic-distance (双曲距离)
$\mathbb{D}$上的**双曲距离**为
$$ d(z, w) = \log \frac{1 + \rho(z, w)}{1 - \rho(z, w)} = 2 \operatorname{artanh} \rho(z, w) , \qquad \rho(z, w) = \left| \frac{z - w}{1 - \bar w z} \right| . $$ {#eq:conf-hyperbolic-distance}
:::

::: lean def:conf-hyperbolic-distance
:::

对$0 \le r < 1$，得$d(0, r) = \log \frac{1 + r}{1 - r}$，当$r \to 1$时，它趋于$\infty$。因此，单位圆与圆盘内每一点都相距无穷远。同一个数是积分$\int_0^r \frac{2 \, dt}{1 - t^2}$，即线段$[0, r]$的双曲长度。可以证明，$d(z, w)$是从$z$到$w$的曲线的最小$\int_\gamma \frac{2 |dz|}{1 - |z|^2}$双曲长度，并且$d$是$\mathbb{D}$上的度量。我们不加证明地使用这些事实。

::: corollary cor:conf-hyperbolic-contraction (全纯映射不增加距离)
设$f \colon \mathbb{D} \to \mathbb{D}$是全纯的。则$d(f(z), f(w)) \le d(z, w)$对所有$z, w \in \mathbb{D}$成立。$\mathbb{D}$的自同构保持$d$，因此它们是$(\mathbb{D}, d)$的等距变换。
:::

::: proof
函数$t \mapsto 2 \operatorname{artanh} t$在$[0, 1)$上递增，因此第一个论断即@thm:conf-schwarz-pick。自同构$f$及其逆都不增加$d$，因此$f$保持$d$。
:::

::: lean cor:conf-hyperbolic-contraction
:::

以这个距离，圆盘成为非欧几何中双曲平面的模型。测地线是直径以及与单位圆垂直相交的圆弧，例如@fig:conf-disc-automorphism中射线的像。G2研究这种几何，而在这里我们仅使用距离。

::: check chk:conf-schwarz
1. 设$f \colon \mathbb{D} \to \mathbb{D}$全纯，且$f(0) = 0$、$f(\frac12) = \frac12$。求$f$。
2. 设$f \colon \mathbb{D} \to \mathbb{D}$全纯，且$f(0) = \frac12$。$|f'(0)|$最大能有多大？
3. 计算$d(0, \frac12)$和$d(\frac12, -\frac12)$。
:::
