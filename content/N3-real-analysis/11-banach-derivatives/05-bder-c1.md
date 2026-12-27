---
title: 连续可微映射
---

反函数定理不仅需要某一点的导数，还需要该点附近的导数始终接近该点的导数。自然的条件是导数连续地依赖于点。

## $C^1$类

设$U \subseteq X$为开集，且$f \colon U \to Y$可导。此时导数是一个从$Df \colon U \to L(X, Y)$到赋范空间的映射，我们可以询问它是否连续。

::: definition def:bder-c1 ($C^1$映射)
如果映射$f \colon U \to Y$在$U$上可微，并且映射$Df \colon U \to L(X, Y)$按算子范数连续，就称它是一个 **$C^1$ 映射**。我们也说$f$是连续可微的，并记作$f \in C^1(U, Y)$。
:::

::: lean def:bder-c1
:::

连续性是按算子范数说的：$\lVert Df(x) - Df(a) \rVert \to 0$当$x \to a$时。对于$X = Y = \mathbb{R}$，这一定义给出的正是具有连续导数的函数。对于$X = \mathbb{R}^n$和$Y = \mathbb{R}^m$，算子范数等价于雅可比矩阵各元素绝对值的最大值，因此$f$为$C^1$当且仅当它的偏导数连续。前面各节中的映射都是$C^1$。

1. 有界线性映射$A$具有常导数$A$。
2. 有界双线性映射$b$的导数为@eq:bder-bilinear，且$\lVert Db(x, y) - Db(x', y') \rVert \le 2 C \lVert (x - x', y - y') \rVert$。
3. 对于$g \in C^1(\mathbb{R})$，@prop:bder-superposition的叠加算子满足$\lVert DN(f) - DN(f_1) \rVert \le \lVert g' \circ f - g' \circ f_1 \rVert_\infty$。由$g'$在有界区间上的一致连续性，当$f_1 \to f$时它趋于$0$。
4. @prop:bder-inverse-operators的求逆映射$B \mapsto B^{-1}$在$B$处的导数为$H \mapsto -B^{-1} H B^{-1}$。由于$B \mapsto B^{-1}$连续，该导数连续地依赖于$B$。

当$Df$本身可微时，它的导数$D^2 f(a)$属于$L(X, L(X, Y))$，各类$C^k$也以同样的方式定义。本章只需要$C^1$。

## 连续依赖于点的 Gâteaux 导数

@sec:bder-gateaux指出，某一点处的 Gâteaux 导数不必是 Fréchet 导数。如果它在一个开集上存在且在该开集上连续，那么它就是 Fréchet 导数。

::: proposition prop:bder-gateaux-c1 (连续的Gâteaux导数)
设$f \colon U \to Y$在每个$x \in U$处有 Gâteaux 导数$G(x) \in L(X, Y)$，且$G \colon U \to L(X, Y)$连续。则$f$是$C^1$映射，且$Df = G$。
:::

::: proof
固定$a \in U$和$\varepsilon > 0$。选$\delta > 0$，使$B(a, \delta) \subseteq U$，且对$x \in B(a, \delta)$有$\lVert G(x) - G(a) \rVert \le \varepsilon$。设$\lVert h \rVert < \delta$，并令
$$ \varphi(t) = f(a + t h) - t \, G(a) h \qquad (0 \le t \le 1) . $$
对于每一个$t$，在$a + t h$处沿$h$方向的Gâteaux导数的定义给出
$$ \varphi'(t) = \lim_{s \to 0} \frac{f(a + t h + s h) - f(a + t h)}{s} - G(a) h = \big( G(a + t h) - G(a) \big) h . $$
所以$\varphi$在$[0, 1]$上可导，因此连续，且$\lVert \varphi'(t) \rVert \le \varepsilon \lVert h \rVert$。由@lem:bder-mean-value-curve，
$$ \lVert f(a + h) - f(a) - G(a) h \rVert = \lVert \varphi(1) - \varphi(0) \rVert \le \varepsilon \lVert h \rVert . $$
这是@eq:bder-frechet与$A = G(a)$。所以$Df(a) = G(a)$，且$Df = G$是连续的。
:::

这提供了一个实用的判别方法。要证明一个映射是$C^1$，可以计算方向导数，验证它们构成一个有界线性映射，并验证这个映射连续地依赖于点。不需要对余项作估计。对于$\mathbb{R}^n$上的映射，较弱的判据就够了：N2 表明，连续的偏导数给出$C^1$映射。

## 严格导数

反函数定理用到$C^1$的一个推论：线性映射$Df(a)$近似差值$f(x) - f(x')$，对$a$附近的所有点对都成立，而不仅是对$x' = a$的点对成立。

::: definition def:bder-strict (严格导数)
映射$f \colon U \to Y$在$a \in U$处具有**严格导数**$A \in L(X, Y)$，是指
$$ \lim_{\substack{x, x' \to a \\ x \ne x'}} \frac{\lVert f(x) - f(x') - A (x - x') \rVert}{\lVert x - x' \rVert} = 0 . $$ {#eq:bder-strict}
这时我们说$f$在$a$处严格可微。
:::

::: lean def:bder-strict
:::

由$x' = a$，@eq:bder-strict即@eq:bder-frechet，因此严格导数是 Fréchet 导数。反过来不成立。函数$f(x) = x^2 \sin(1/x)$，$f(0) = 0$，有$f'(0) = 0$，因为$|f(x)| \le x^2$。取$x_n = 1/(2\pi n)$和$x_n' = 1/(2\pi n + \pi/2)$。则$f(x_n) = 0$和$f(x_n') = x_n'^2$，且
$$ \frac{f(x_n) - f(x_n')}{x_n - x_n'} = -\frac{x_n'^2}{x_n - x_n'} = -\frac{2\pi n}{(2\pi n + \pi/2)(\pi/2)} \to -\frac{2}{\pi} . $$
$0$附近的割线斜率不趋于$f'(0) = 0$，因此$f$在$0$处不严格可微。严格导数对单射性很重要。函数$x + 2 x^2 \sin(1/x)$在$0$处的导数为$1$，但它在$0$附近的任何区间上都不是单射（@exr:bder-strict-needed）。

::: proposition prop:bder-c1-strict ($C^1$映射是严格可微的)
设$f \colon U \to Y$为一个$C^1$映射，且设$a \in U$。则$f$在$a$处严格可微，其严格导数为$Df(a)$。此外，对每一个$\varepsilon > 0$，存在$\delta > 0$使得
$$ \lVert f(x) - f(x') \rVert \le (\lVert Df(a) \rVert + \varepsilon) \lVert x - x' \rVert \qquad \text{for } x, x' \in B(a, \delta) . $$
:::

::: proof
设$\varepsilon > 0$。由$Df$的连续性，存在$\delta > 0$，使$B(a, \delta) \subseteq U$，且对$z \in B(a, \delta)$有$\lVert Df(z) - Df(a) \rVert \le \varepsilon$。球是凸的，因此对$x, x' \in B(a, \delta)$，线段$[x', x]$位于球内。中值不等式的形式@eq:bder-mean-value取$T = Df(a)$时给出
$$ \lVert f(x) - f(x') - Df(a)(x - x') \rVert \le \varepsilon \lVert x - x' \rVert . $$
这就是@eq:bder-strict。三角不等式给出 Lipschitz 界。
:::

::: lean prop:bder-c1-strict
:::

证明中的估计正是反函数定理使用假设的形式。Mathlib 中的反函数定理针对具有严格导数的映射，这一假设比$C^1$更弱。

::: check chk:bder-c1
1. 证明$f(x) = x |x|$在$\mathbb{R}$上是$C^1$，并求它在$0$处的严格导数。
2. 设$F(f) = \int_0^1 f^2$在$C[0, 1]$上。证明$\lVert DF(f) - DF(g) \rVert = 2 \lVert f - g \rVert_1$。
3. 设$f$在$a$处严格可微，且$Df(a) = 0$。证明：对每个$\varepsilon > 0$，映射$f$在$a$附近的某个球上是 Lipschitz 的，常数为$\varepsilon$。
:::
