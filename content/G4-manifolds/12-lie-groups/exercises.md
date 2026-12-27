---
title: 练习
---

::: exercise exr:lgp-so4-dimension {level=1}
写出$\mathfrak{so}(4)$的一组基，即$4 \times 4$阶反对称矩阵，并由此得出$\dim SO(4) = 6$。求$U(2)$和$SL(2, \mathbb{C})$作为实李群的维数。这三个群中哪些是紧的？
:::

::: exercise exr:lgp-so3-commutator {level=1}
设$\mathbf{a} = (1, 2, 0)$和$\mathbf{b} = (0, 1, -1)$。把$\hat{\mathbf{a}}\hat{\mathbf{b}} - \hat{\mathbf{b}}\hat{\mathbf{a}}$写成矩阵乘积，并验证它等于$\widehat{\mathbf{a} \times \mathbf{b}}$。
:::

::: exercise exr:lgp-rotation-exp {level=1}
利用$J_2^2 = -I$，从级数出发计算$J_2 = \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}$的$e^{tJ_2}$。证明$t \mapsto e^{tJ_2}$是$SO(2)$的一个单参数子群，其核为$2\pi\mathbb{Z}$。
:::

::: exercise exr:lgp-gl-bracket {level=2}
在$\mathrm{GL}_2(\mathbb{R})$中，以四个分量为坐标。对于$A = E_{12}$和$B = E_{21}$，写出向量场$A^L(g) = gA$和$B^L(g) = gB$的坐标表达式，用@prop:vff-bracket-coordinates计算$[A^L, B^L]$，并验证它等于$(AB - BA)^L$。然后对右不变向量场$A^R(g) = Ag$和$B^R(g) = Bg$做同样的事，并找出符号。
:::

::: exercise exr:lgp-log-rotation {level=2}
设$R \in SO(3)$，其中$\operatorname{tr} R \ne -1$且$R \ne I$。

1. 证明$R = R(\mathbf{n}, \theta)$且$0 < \theta < \pi$，其中$\cos\theta = \frac{1}{2}(\operatorname{tr} R - 1)$和$\hat{\mathbf{n}} = (R - R^{\mathsf{T}})/(2\sin\theta)$。使用@eq:lgp-rodrigues。
2. 求把各坐标轴循环置换的矩阵$e_1 \mapsto e_2 \mapsto e_3 \mapsto e_1$的$\theta$和$\mathbf{n}$。
:::

::: exercise exr:lgp-det-diagonal {level=2}
对可对角化的$A = P D P^{-1}$，在不使用@thm:lgp-homomorphism的情况下证明@eq:lgp-det-exp，其中$D$在$\mathbb{C}$上是对角的。然后把它推广到所有$A$，利用可对角化矩阵在$M(n, \mathbb{C})$中稠密，以及两边都连续。
:::

::: exercise exr:lgp-unitary-sphere {level=2}
群$U(n)$通过$A \cdot z = Az$作用在单位球面$S^{2n - 1} \subset \mathbb{C}^n$上。

1. 证明该作用是传递的，且$e_n$的稳定子同构于$U(n - 1)$。
2. 检查 $\dim U(n) - \dim U(n - 1) = 2n - 1$。
3. 对于$n = 2$，证明$SU(2)$已经在$S^3$上传递作用，且稳定子平凡，并与@eq:lgp-su2比较。
:::

::: exercise exr:lgp-section {level=3}
设$s \colon V_I \to S^3$是@eq:lgp-section的映射。

1. 对旋转$A = R(e_1, \pi/2)$计算$s(A)$，并与@thm:lgp-su2-so3的第2部分比较。
2. 证明$s$在$SO(3)$的开集$V_I$上是光滑的。
3. 证明不存在连续映射$S \colon SO(3) \to S^3$满足$\rho \circ S = \mathrm{id}$。使用$\gamma$和@lem:lgp-lifting。
:::

::: exercise exr:lgp-right-invariant {level=3}
在由@eq:lgp-affine给出的仿射群中，求$v_1 = \partial/\partial a$和$v_2 = \partial/\partial b$在$(1, 0)$处的右不变向量场$v^R(g) = d(R_g)_e v$，其中$R_g(h) = hg$。计算它们的括号，并与@sec:lgp-lie-algebra中的$[E_1, E_2] = E_2$比较。然后证明对任意李群，取逆映射$\iota(g) = g^{-1}$都把$v^L$映到$-v^R$，并得出$[v^R, w^R] = -[v, w]^R$。
:::

::: exercise exr:lgp-gl2-not-onto {level=3}
1. 证明 $-I$ 是 $\mathrm{GL}_2(\mathbb{R})$ 的指数，尽管它不是任何具有实特征值的实 $2 \times 2$ 矩阵的指数。
2. 设 $g = \begin{pmatrix} -1 & 1 \\ 0 & -1 \end{pmatrix}$。证明若 $e^X = g$，则 $X$与 $g$可交换，因而 $X = aI + bE$与 $E$的 @eq:lgp-sl2-brackets可交换。
3. 可得$g$不是任何实矩阵的指数，尽管$\det g = 1$。
:::

::: exercise exr:lgp-so4 {level=3}
将$\mathbb{R}^4$与$\mathbb{H}$对应起来，对于单位四元数$p$和$q$，令$F_{(p, q)}(x) = p x \bar{q}$。

1. 证明$(p, q) \mapsto F_{(p, q)}$是李群同态$S^3 \times S^3 \to SO(4)$。
2. 求它的核。
3. 证明其在$(1, 1)$处的导数是同构映射$\mathfrak{su}(2) \oplus \mathfrak{su}(2) \to \mathfrak{so}(4)$。使用$\dim SO(4) = 6$。
:::

::: exercise exr:lgp-closed-real {level=3}
设$H$是$(\mathbb{R}, +)$的一个闭子群。

1. 证明$\{ x : tx \in H \text{ for all } t \}$是$\{0\}$或$\mathbb{R}$，正如@eq:lgp-closed-algebra所提示的那样。
2. 在第一种情形下，仿照@thm:lgp-closed-subgroup证明的第2步，证明对某个$\varepsilon > 0$有$H \cap (-\varepsilon, \varepsilon) = \{0\}$，并由此得出对某个$c \ge 0$有$H = c\mathbb{Z}$。
3. 由此推出$S^1$的闭子群是$S^1$和有限循环群。
:::

::: exercise exr:lgp-lie1888 {level=4 source=lie1888}
李研究了变换群及其无穷小生成元@lie1888。让$SL(2, \mathbb{R})$在其有定义的地方通过$x \mapsto \frac{ax + b}{cx + d}$作用在直线上。

1. 证明单参数子群$e^{tE}$、$e^{tH}$和$e^{tF}$的生成元分别是$\partial/\partial x$、$2x \, \partial/\partial x$和$-x^2 \, \partial/\partial x$。
2. 计算它们的括号，并与@eq:lgp-sl2-brackets比较。用@sec:lgp-actions解释符号。
3. 李证明了：直线上的有限维向量场李代数，其维数局部至多为$3$。证明$\partial/\partial x$、$x\,\partial/\partial x$、$x^2\,\partial/\partial x$和$x^3\,\partial/\partial x$张成的空间对括号运算不封闭。
:::

::: exercise exr:lgp-vonneumann1929 {level=4 source=vonneumann1929}
冯·诺依曼证明了每个闭矩阵群都是李群@vonneumann1929。他方法中的一步是：连续的单参数矩阵群都是指数。

1. 设$\gamma \colon \mathbb{R} \to \mathrm{GL}_n(\mathbb{R})$是一个连续同态。证明当$t$足够小时，$\gamma(t)$位于$\log$的定义域内。
2. 证明：当$t$很小时$\log\gamma(t/2) = \frac{1}{2}\log\gamma(t)$，进而对二进有理数$r \in [0, 1]$有$\log\gamma(rt) = r \log\gamma(t)$。
3. 推得对某个$A$有$\gamma(t) = e^{tA}$，从而$\gamma$是光滑的。
:::

::: exercise exr:lgp-hamilton1844 {level=4 source=hamilton1844}
哈密顿于1843年发现了四元数 [@hamilton1844]。

1. 证明$q \bar{q} = |q|^2$，且对$q \ne 0$有$q^{-1} = \bar{q}/|q|^2$，因此$\mathbb{H}$是一个除代数。
2. 由$|pq| = |p| \, |q|$推出两个平方和（四个平方之和）的乘积的欧拉恒等式。
3. 证明四元数$q$具有$q^2 = -1$时，是一个纯单位四元数，因此$-1$的平方根构成一个球面$S^2$。
:::

::: exercise exr:lgp-rodrigues1840 {level=4 source=rodrigues1840}
罗德里格斯用半角给出了旋转的合成 [@rodrigues1840]。对于$R(\mathbf{n}, \theta)$且$|\theta| < \pi$，设$\mathbf{r} = \tan\frac{\theta}{2} \, \mathbf{n}$。

1. 证明$q = \cos\frac{\theta}{2}(1 + \mathbf{r})$是一个单位四元数，且满足$\rho(q) = R(\mathbf{n}, \theta)$。
2. 对于旋转向量分别为$\mathbf{r}_1$和$\mathbf{r}_2$的两个旋转，利用@eq:lgp-pure-product证明复合旋转$R_2 R_1$的向量为
$$ \mathbf{r} = \frac{\mathbf{r}_1 + \mathbf{r}_2 + \mathbf{r}_2 \times \mathbf{r}_1}{1 - \mathbf{r}_1 \cdot \mathbf{r}_2} , $$
当 $\mathbf{r}_1 \cdot \mathbf{r}_2 \ne 1$。
3. 先绕$e_1$旋转$\pi/2$，再绕$e_2$旋转，将这两个旋转复合。
:::

::: exercise exr:lgp-compute {level=2 compute=true}
使用包`examples/G4/liegroup`中的`Exp`、`Rodrigues`、`RotationOf`和`Det`。

1. 对$\mathbf{w} = (1, 2, 2)$计算$\hat{\mathbf{w}}$的`Exp`，并与`Rodrigues`比较。然后对$t\mathbf{w}$和$t = 10, 100, 1000$做同样的事，并说明误差如何增长。
2. 把矩阵$\begin{pmatrix} i & 0 \\ 0 & -i \end{pmatrix} \in \mathfrak{su}(2)$写成实$4 \times 4$矩阵，计算`Exp`(t 的$t$倍乘该矩阵)，并求出满足$t > 0$且该值为$-I$的最小 t，以及满足$I$的最小 t。
3. 对一个元素属于$[-2, 2]$的随机$5 \times 5$矩阵检验$\det e^A = e^{\operatorname{tr} A}$，并验证`RotationOf`对$q$和$-q$给出同一个矩阵。
:::

::: exercise exr:lgp-lean {level=2 lean=true}
在 Mathlib 中，单位圆`Circle`是一个李群，是`LieGroup (𝓡 1) ω Circle`的一个实例，其中`ω`要求解析运算。证明以下三个命题：该实例本身、取逆映射是解析的，以及每个左平移是解析的。使用`contMDiff_inv`和`ContMDiff.mul`。

```lean
import Mathlib.Geometry.Manifold.Instances.Sphere
open scoped Manifold ContDiff

example : LieGroup (𝓡 1) ω Circle := by
  sorry

example : ContMDiff (𝓡 1) (𝓡 1) ω (fun z : Circle => z⁻¹) := by
  sorry

example (w : Circle) : ContMDiff (𝓡 1) (𝓡 1) ω (fun z : Circle => w * z) := by
  sorry
```
:::

::: lean exr:lgp-lean
:::
