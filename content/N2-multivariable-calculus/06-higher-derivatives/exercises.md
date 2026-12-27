---
title: 练习
---

::: exercise exr:hder-hessian-practice {level=1}
求每个函数在给定点处的海森矩阵。

1. 求$f(x, y) = x^2 y + y^3$在$(1, 1)$处的值。
2. 求$f(x, y) = \sin(xy)$在$(0, 0)$处的值。
3. 求$f(x, y, z) = xy + yz + zx$在任意一点处的值。
:::

::: exercise exr:hder-mixed-practice {level=1}
1. 设 $f(x, y) = x e^{xy}$。计算 $f_{xy}$ 和 $f_{yx}$，并验证它们一致。
2. 设$f(x, y) = x^3 y^4$。计算$f_{xxy}$、$f_{xyx}$和$f_{yxx}$。本章的哪个结论说明它们相等？
:::

::: exercise exr:hder-taylor-practice {level=1}
求每个函数在给定点处的二阶泰勒多项式。

1. 求$f(x, y) = \cos x \cos y$在$(0, 0)$处的值。
2. 求$f(x, y) = \ln(1 + x + 2y)$在$(0, 0)$处的值。
3. $f(x, y) = x / y$在$(1, 1)$处。用$h = x - 1$和$k = y - 1$写出结果，并用乘积$(1 + h)(1 - k + k^2)$检验。
:::

::: exercise exr:hder-multi-index-practice {level=1}
1. 设$\alpha = (2, 0, 1)$，且$\mathbf{h} = (1, 2, 3)$。求$|\alpha|$、$\alpha!$和$\mathbf{h}^\alpha$，并对$f(x, y, z) = x^3 y z^2$计算$\partial^\alpha f$。
2. 三个变量的三阶多重指标有多少个？把它们列出来。
3. 用@eq:hder-multinomial展开$(h_1 + h_2 + h_3)^2$。
:::

::: exercise exr:hder-laplacian-practice {level=1}
计算各函数的拉普拉斯算子，并指出哪些是调和函数。

1. $x^2 + y^2 + z^2$在$\mathbb{R}^3$上。
2. $x^4 - 6x^2 y^2 + y^4$在$\mathbb{R}^2$上。
3. $e^{ax} \sin(by)$在$\mathbb{R}^2$上，其中$a$和$b$为实数。
:::

::: exercise exr:hder-second-counterexample {level=2}
设$f(x, y) = \dfrac{x^3 y}{x^2 + y^2}$，其中$(x, y) \ne (0, 0)$，且$f(0, 0) = 0$。

1. 求$f_x$和$f_y$在远离原点处以及在原点处的值。
2. 证明$|f_x(x, y)| \le 3|y|$和$|f_y(x, y)| \le |x|$，并推出$f$在$\mathbb{R}^2$上属于$C^1$类。
3. 证明$f_{xy}(0, 0) = 0$和$f_{yx}(0, 0) = 1$。
:::

::: exercise exr:hder-harmonic-examples {level=2}
1. 设$g$在$(0, \infty)$上二阶可导，且在$\mathbb{R}^n \setminus \{\mathbf{0}\}$上定义$u(\mathbf{x}) = g(\lVert \mathbf{x} \rVert)$。证明：当$r = \lVert \mathbf{x} \rVert$时，有$\Delta u = g''(r) + \dfrac{n - 1}{r} \, g'(r)$。
2. 推出$\ln(x^2 + y^2)$在$\mathbb{R}^2 \setminus \{\mathbf{0}\}$上是调和函数，且当$n \ge 3$时，$\lVert \mathbf{x} \rVert^{2 - n}$在$\mathbb{R}^n \setminus \{\mathbf{0}\}$上是调和函数。
3. 证明：对$C^2$类函数，有$\Delta(uv) = u \, \Delta v + 2 \nabla u \cdot \nabla v + v \, \Delta u$。两个调和函数的乘积何时仍是调和函数？用$xy$和$x \cdot x$检验你的答案。
:::

::: exercise exr:hder-hessian-gradient {level=2}
1. 设$A$是$n \times n$矩阵（不必对称），$\mathbf{b} \in \mathbb{R}^n$，并设$f(\mathbf{x}) = \tfrac12 \mathbf{x}^{\mathsf T} A \mathbf{x} + \mathbf{b} \cdot \mathbf{x}$。证明$\nabla f(\mathbf{x}) = \tfrac12 (A + A^{\mathsf T}) \mathbf{x} + \mathbf{b}$和$H_f = \tfrac12 (A + A^{\mathsf T})$。
2. 设$f(\mathbf{x}) = \lVert \mathbf{x} \rVert$在$\mathbb{R}^n \setminus \{\mathbf{0}\}$上，且$\mathbf{u} = \mathbf{x} / \lVert \mathbf{x} \rVert$。证明$H_f(\mathbf{x}) = \dfrac{1}{\lVert \mathbf{x} \rVert} (I - \mathbf{u} \mathbf{u}^{\mathsf T})$。对$\mathbf{v} \perp \mathbf{u}$求$H_f(\mathbf{x}) \mathbf{u}$和$H_f(\mathbf{x}) \mathbf{v}$，并结合锥面$z = \sqrt{x^2 + y^2}$的形状解释这两个答案。
:::

::: exercise exr:hder-taylor-error {level=2}
设$f(x, y) = e^x \cos y$，其二阶泰勒多项式为$T_2(x, y) = 1 + x + \tfrac12 (x^2 - y^2)$，这是@ex:hder-taylor-exp-cos的泰勒多项式。

1. 使用@thm:taylor-higher-order-rn与$k = 2$证明$|f(x, y) - T_2(x, y)| \le \dfrac{e^{0.1}}{6} (|x| + |y|)^3$在正方形$|x|, |y| \le 0.1$上成立。
2. 推导出正方形上的界$0.00148$，并与它在角点$(0.1, 0.1)$处的$|f - T_2|$值比较。
:::

::: exercise exr:hder-stencil-error {level=2}
设$u(x, y) = x^4 + y^4$，且$\mathbf{a} = \mathbf{0}$。

1. 对每个$h > 0$，计算@prop:hder-five-point中的五点商，并求其误差。
2. 证明误差等于上界$M h^2 / 6$。所以命题中的常数$1/6$不能更小。
:::

::: exercise exr:hder-taylor-unique {level=3}
1. 设$P$是$n$元多项式，次数不超过$k$，满足$P(\mathbf{h}) = o(\lVert \mathbf{h} \rVert^k)$当$\mathbf{h} \to \mathbf{0}$时。证明$P = 0$。（对固定的$\mathbf{v}$，将$P(t\mathbf{v})$写成关于$t$的多项式。）
2. 推导：若$f$在$\mathbf{a}$附近属于$C^k$类，且$P$是次数不超过$k$的多项式，满足$f(\mathbf{a} + \mathbf{h}) = P(\mathbf{h}) + o(\lVert \mathbf{h} \rVert^k)$，那么$P$就是$f$在$\mathbf{a}$处的$k$阶泰勒多项式。
3. 求$e^x \sin y$在原点处的三阶泰勒多项式，方法是把N1中的两个级数相乘。
4. 设$f$在$\mathbb{R}^n$上属于$C^{k+1}$类，且对所有$|\alpha| = k + 1$有$\partial^\alpha f = 0$。证明$f$是次数不超过$k$的多项式。
:::

::: exercise exr:hder-mean-value-property {level=3}
设$u$在包含中心为$\mathbf{a}$、半径为$R$的闭圆盘的开集$U \subseteq \mathbb{R}^2$上是调和的且属于类$C^3$。对$0 < r \le R$而言，令
$$ m(r) = \frac{1}{2\pi} \int_0^{2\pi} u(\mathbf{a} + r(\cos\theta, \sin\theta)) \, d\theta , $$
$u$在半径为$r$的圆上的平均值。

1. 用@lem:tech-differentiate-under证明$m$二阶可导，并把$m'$和$m''$写成积分。
2. 用@eq:hder-polar-laplacian证明$m''(r) + m'(r)/r = 0$，从而$r \, m'(r)$是常数。
3. 证明$m'$在 0 附近有界，并推出对所有$r$有$m(r) = u(\mathbf{a})$。调和函数等于它在每个圆上的平均值。
:::

::: exercise exr:hder-mixed-zero {level=3}
1. 设$f$在$\mathbb{R}^2$上属于类$C^2$，且满足$f_{xy} = 0$。证明对一元函数$g$和$h$，有$f(x, y) = g(x) + h(y)$。
2. 设$c > 0$，并设$u(x, t)$在$\mathbb{R}^2$上属于$C^2$类，满足$u_{tt} = c^2 u_{xx}$，即波动方程。设$w(\xi, \eta) = u\big(\tfrac12 (\xi + \eta), \tfrac{1}{2c} (\xi - \eta)\big)$。证明$w_{\xi\eta} = 0$，并推出存在两个一元函数$F$和$G$，使$u(x, t) = F(x + ct) + G(x - ct)$成立。
:::

::: exercise exr:hder-laplacian-rotation {level=3}
设$u$在$\mathbb{R}^n$上属于类$C^2$，设$Q$为正交矩阵，设$\mathbf{b} \in \mathbb{R}^n$，且设$v(\mathbf{x}) = u(Q\mathbf{x} + \mathbf{b})$。

1. 证明$H_v(\mathbf{x}) = Q^{\mathsf T} H_u(Q\mathbf{x} + \mathbf{b}) \, Q$。
2. 推出$\Delta v(\mathbf{x}) = \Delta u(Q\mathbf{x} + \mathbf{b})$。因此，拉普拉斯算子不区分旋转与平移，旋转后的调和函数仍为调和函数。
3. 证明算子$u \mapsto u_{xx} + 2u_{yy}$在$\mathbb{R}^2$上不具备这一性质。
:::

::: exercise exr:hder-maximum-principle {level=4 source=gauss1840}
设$U \subseteq \mathbb{R}^n$为开有界区域，$\overline U$为其闭包，$\partial U$为其边界。设$u$在$\overline U$上连续，在$U$上属于类$C^2$，且在$U$上为调和函数。

1. 对于$\varepsilon > 0$，设$v = u + \varepsilon \lVert \mathbf{x} \rVert^2$。证明$v$在$\overline U$上最大值出现在$\partial U$的一个点处。
2. 设$\rho$为$\lVert \mathbf{x} \rVert$在$\overline U$上的上界。证明对每个$\varepsilon > 0$有$\max_{\overline U} u \le \max_{\partial U} u + \varepsilon \rho^2$，并推导最大值原理$\max_{\overline U} u = \max_{\partial U} u$。
3. 证明$\min_{\overline U} u = \min_{\partial U} u$也成立。
4. 设有两个这样的函数在$\partial U$上取相同的值。证明它们在$\overline U$上相等。因此，边界上的值确定一个调和函数。
:::

## 讨论

- 海森矩阵是梯度场的雅可比矩阵。海森矩阵的每一行告诉你梯度场的什么信息？
- 施瓦茨定理要求混合偏导数的连续性。佩亚诺的例子中，一阶偏导数是连续的。为什么这还不够？
- $\mathbb{R}^n$中的泰勒公式来源于一元泰勒公式沿线段的推广。本章中哪些结果是类似N1得出的，哪些需要同时考虑多个方向？
- 五点公式把拉普拉斯算子变成某个点的值与其邻点平均值之差。这个图像如何说明调和函数在其定义域内部没有严格最大值？
