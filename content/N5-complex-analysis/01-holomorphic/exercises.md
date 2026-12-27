---
title: 练习
---

::: exercise exr:hol-arithmetic {level=1}
把每个数写成$a + bi$的形式。

1. $(3 - 2i) + (1 + 5i)(2 - i)$.
2. $\dfrac{1 + i}{2 - 3i}$.
3. $i^{2027}$ 和 $(1 - i)^{10}$。
:::

::: exercise exr:hol-moduli {level=1}
1. 计算 $|3 + 4i|$、$|(1 + i)^7|$ 和 $\left| \dfrac{(2 + i)^3}{(1 - 2i)^2} \right|$，不展开幂运算。
2. 证明 $\overline{1/z} = 1/\bar z$ 和 $|z^n| = |z|^n$ 对于 $z \neq 0$ 以及每一个整数 $n$ 成立。
3. 描述集合$\{ z : |z - 1| = |z + 1| \}$和集合$\{ z : |z - i| < |z + i| \}$。
:::

::: exercise exr:hol-polar-roots {level=1}
1. 写出 $1 - \sqrt3 i$ 和 $-5$ 的极坐标形式，并给出它们的主辐角。
2. 利用@eq:hol-de-moivre计算$(1 - \sqrt3 i)^{6}$。
3. 求 $i$ 的三个立方根，形式为 $a + bi$，以及方程 $z^4 = -16$ 的四个解。
:::

::: exercise exr:hol-cr-check {level=1}
把每个函数写成$u + iv$，检验柯西-黎曼方程，并判断它在何处全纯。在导数存在处计算$f'$。

1. $f(z) = z^3 - 2z$.
2. $f(z) = 1/z$在$\mathbb{C} \setminus \{0\}$上。
3. $f(x + iy) = x^2 + iy^2$.
:::

::: exercise exr:hol-parallelogram {level=2}
1. 证明平行四边形法则 $|z + w|^2 + |z - w|^2 = 2|z|^2 + 2|w|^2$，并说明其名称。
2. 证明：$z, w \neq 0$时，$|z + w| = |z| + |w|$成立当且仅当$w = tz$，其中$t > 0$是实数。
3. 设$|z| < 1$，$|w| < 1$。证明$|1 - \bar w z|^2 - |z - w|^2 = (1 - |z|^2)(1 - |w|^2)$，并推出$\left| \dfrac{z - w}{1 - \bar w z} \right| < 1$。
:::

::: exercise exr:hol-inversion-sphere {level=2}
设$R$是将$\mathbb{R}^3$绕$X_1$轴旋转角度$\pi$所得，$R(X_1, X_2, X_3) = (X_1, -X_2, -X_3)$。

1. 证明$z \neq 0$时$R(P(z)) = P(1/z)$，其中$P$是球极投影。并证明$R$交换$P(0)$和$P(\infty)$。
2. 推出$z \mapsto 1/z$（其中$0 \mapsto \infty$，$\infty \mapsto 0$）是弦距的一个等距变换。
3. 由@thm:hol-stereographic-circles可得，$1/z$将$\mathbb{C}$中的圆和直线集合映射到其自身上。
:::

::: exercise exr:hol-where-differentiable {level=2}
1. 证明$f(z) = |z|^2$在$0$处复可微，在其他任何点都不可微。
2. 求$f(z) = z \operatorname{Re} z$在哪些点处复可微。它是否在任何开集上全纯？
3. 设 $f(x + iy) = \sqrt{|xy|}$。证明 $f$在 $0$处满足 @eq:hol-cauchy-riemann，但在 $0$处不复可微。
:::

::: exercise exr:hol-harmonic-conjugate {level=2}
1. 证明$u = x^3 - 3xy^2$是调和函数，并找出所有$v$，使得$u + iv$在$\mathbb{C}$上是全纯的。将$u + iv$表示为$z$的函数。
2. 对$u = e^{x} \cos y - 2xy$完成上题同样的任务。
3. 证明$u = x^2 + 2y^2$不是任何全纯函数的实部。
:::

::: exercise exr:hol-grid-compute {level=2 compute=true}
使用程序包`examples/N5/cplx`，或自己写一个程序，来处理映射$f(z) = (z - 1)/(z + 1)$。

1. 画出直线$x = a$在$a = 0, \pm\tfrac12, \pm1, \pm2$下的像，以及直线$y = b$在相同取值下的像，其中$|x|, |y| \le 4$。哪些直线经过极点$-1$？程序如何处理这些直线？
2. 猜一猜虚轴和右半平面的像，并证明你的猜想。
3. 按步骤$h = 10^{-2}, 10^{-4}, 10^{-6}$计算柯西-黎曼方程在$z = 2 + i$处的缺陷，并说明它如何随$h$变化。
:::

::: exercise exr:hol-lean {level=2 lean=true}
在 Mathlib 中，复数$z$的范数为`‖z‖`，模由@def:hol-modulus给出，共轭为`conj z`，记号使用作用域`ComplexConjugate`。在 Lean 中证明：

1. `‖z * w‖ = ‖z‖ * ‖w‖` 和`‖z + w‖ ≤ ‖z‖ + ‖w‖`；
2. `z * conj z = ((‖z‖ ^ 2 : ℝ) : ℂ)`，即@eq:hol-z-zbar；
3. @exr:hol-parallelogram的平行四边形法则。

用`exact?`或查阅文档，查找 Mathlib 中的引理。
:::

::: lean exr:hol-lean
:::

::: exercise exr:hol-cr-polar {level=3}
设$f$在$a = r_0(\cos\theta_0 + i \sin\theta_0) \neq 0$处复可微，记$f(r\cos\theta + i r\sin\theta) = U(r, \theta) + i V(r, \theta)$。

1. 证明$U_r = \frac1r V_\theta$和$V_r = -\frac1r U_\theta$在$(r_0, \theta_0)$处成立。比较$f$沿射线和沿通过$a$的圆的差商。
2. 证明$f'(a) = (\cos\theta_0 - i\sin\theta_0)(U_r + i V_r)$。
3. 利用第1部分证明$f(z) = \ln|z| + i \operatorname{Arg} z$满足$\mathbb{C} \setminus (-\infty, 0]$中的方程，并计算$f'$。
:::

::: exercise exr:hol-line-constant {level=3}
设$U$是区域，且$f \in H(U)$。

1. 假设所有$f$的值位于一条直线$\{ c + tw : t \in \mathbb{R} \}$上，且经过$w \neq 0$。证明$f$为常数。将@prop:hol-modulus-constant应用于$(f - c)/w$。
2. 假设$\operatorname{Re} f$和$\operatorname{Im} f$满足$a \operatorname{Re} f + b \operatorname{Im} f = 0$，其中$(a, b) \neq (0, 0)$为实数。证明$f$为常数。
3. 假设$f$和$\bar f$都在$U$上全纯。证明$f$是常数。
:::

::: exercise exr:hol-angles {level=3}
设$\gamma_1, \gamma_2 \colon (-1, 1) \to U$为可导曲线，且$\gamma_1(0) = \gamma_2(0) = a$，速度$\gamma_1'(0)$和$\gamma_2'(0)$都不为零。从$\gamma_1$到$\gamma_2$在$a$处的夹角是$\gamma_2'(0) / \gamma_1'(0)$的幅角。

1. 设$f$在$a$处复可微，且$f'(a) \neq 0$。证明$(f \circ \gamma_j)'(0) = f'(a) \gamma_j'(0)$，并证明$f$保持从$\gamma_1$到$\gamma_2$的夹角。
2. 证明$z \mapsto \bar z$会改变每个角的符号。
3. 证明$f(z) = z^2$把经过$0$的两条直线映射为两条射线，两条直线的夹角为$\alpha$，两条射线的夹角为$2\alpha$。并用这一点解释@fig:hol-level-curves中$0$处的角$\pi/4$。
:::

::: exercise exr:hol-looman {level=4 source=looman1923}
Looman 与 Menchoff 定理指出：在一个开集上定义的连续函数，若四个偏导数在每一点都存在并满足@eq:hol-cauchy-riemann，则该函数全纯。本题证明偏导数连续时的情形，并说明$f$的连续性不能去掉。

1. 利用@thm:hol-cr-sufficient推导偏导数连续的情形，并说明一般情形为什么更难。
2. 设$g(x + iy) = e^{-x}(\cos y - i \sin y)$，设$f(z) = g(1/z^4)$，其中$z \neq 0$；再设$f(0) = 0$。利用@ex:hol-exponential-cr和@prop:hol-rules，证明$f$在$\mathbb{C} \setminus \{0\}$上全纯。
3. 证明当$t \to 0$取实数值时，有$f(t) \to 0$和$f(it) \to 0$；由此推出$f$在$0$处的四个偏导数存在且都为零。因此@eq:hol-cauchy-riemann处处成立。
4. 证明$|f(z)| = e^{1/t^4}$，其中$z = t(1 + i)/\sqrt 2$，$t \neq 0$为实数。因此$f$在$0$处不连续，在$\mathbb{C}$上不全纯。
:::

::: exercise exr:hol-no-three {level=4 source=hurwitz1898}
Hurwitz 证明了：在$\mathbb{R}^n$上存在满足$|xy| = |x||y|$的双线性乘积，当且仅当$n = 1, 2, 4, 8$。本题证明当$n = 3$时这样的乘积不存在。假设$\mathbb{R}^3$上存在对所有$x, y$都满足$|xy| = |x||y|$的双线性乘积，其中$|\cdot|$是欧几里得范数。

1. 对于$x \in \mathbb{R}^3$，设$L_x$为线性映射$y \mapsto xy$。证明$L_x^{\mathsf T} L_x = |x|^2 I$。
2. 设$u, v$是正交归一的。对实数$t$，将第1部分应用于$x = u + tv$，并推出$L_u^{\mathsf T} L_v + L_v^{\mathsf T} L_u = 0$。
3. 证明$A = L_u^{\mathsf T} L_v$满足$A^{\mathsf T} = -A$和$A^{\mathsf T} A = I$，所以$A^2 = -I$。
4. 对$A^2 = -I$取行列式，可得矛盾。为何在$\mathbb{R}^2$中复数乘积存在时，该论证失效？
:::
