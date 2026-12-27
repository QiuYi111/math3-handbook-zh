---
title: Polyak-Łojasiewicz 不等式
---

第六章的线性收敛率只用到一个不等式来使用强凸性，即@eq:cvxf-pl。本节把这个不等式作为假设。它对一些非凸函数也成立。

## 不等式

::: definition def:ncvx-pl (Polyak-Łojasiewicz 不等式)
设$f \colon \mathbb{R}^n \to \mathbb{R}$可微且有下界，满足$f_{\inf} = \inf f$，且$\mu > 0$。函数$f$若满足常数为$\mu$的**Polyak-Łojasiewicz不等式**，则
$$ \frac12 \lVert \nabla f(x) \rVert^2 \ge \mu \big( f(x) - f_{\inf} \big) \qquad \text{for all } x . $$ {#eq:ncvx-pl}
:::

::: lean def:ncvx-pl
:::

我们也将其称为PL不等式。特别地，每一个临界点都是全局最小值点：如果$\nabla f(x) = 0$，则$f(x) = f_{\inf}$。最小值点不必唯一，且$f$不必是凸的。

::: proposition prop:ncvx-strongly-convex-pl (强凸函数)
一个可微函数若为$\mu$-强凸（@def:cvxf-strongly-convex），则满足PL不等式，其常数为$\mu$。
:::

::: proof
这等价于@eq:cvxf-pl。固定$x$时，@eq:cvxf-strong-lower的右边是关于$y$的二次函数，在$y = x - \nabla f(x)/\mu$处最小，最小值为$f(x) - \lVert \nabla f(x) \rVert^2/(2\mu)$。所以对每个$y$，$f(y)$至少等于这个值，$f_{\inf}$也是如此。
:::

::: lean prop:ncvx-strongly-convex-pl
:::

## 一个非凸函数

::: proposition prop:ncvx-pl-example (具有PL不等式的非凸函数) {lean="none: the PL bound for this function needs a careful estimate of trigonometric terms that is long in Lean"}
函数$f(x) = x^2 + 3 \sin^2 x$在$\mathbb{R}$上是 L-光滑的，且$L = 8$，但它不是凸函数。它满足 PL 不等式，常数为$\mu = \frac{1}{32}$。
:::

这里$f'(x) = 2x + 3 \sin 2x$，且$f''(x) = 2 + 6 \cos 2x$。所以$-4 \le f'' \le 8$，从而$\lvert f'' \rvert \le 8$。由中值定理，$f'$的 Lipschitz 常数为 8，所以$L = 8$。由于$f''(\pi/2) = -4$，$f$不是凸函数。下确界为$f(0) = 0$。PL 不等式的证明思路包含两个估计，@exr:ncvx-pl-example要求给出细节。

1. 由于$\lvert \sin x \rvert \le \lvert x \rvert$，我们有$f(x) \le 4x^2$。
2. 导数满足$\lvert f'(x) \rvert \ge \lvert x \rvert/2$。分三段验证：在$\lvert x \rvert \le \pi/2$上，$\sin 2x$与$x$同号；在$\pi/2 \le \lvert x \rvert \le 2$上，$\lvert f'(x) \rvert \ge 3\pi - 4\lvert x \rvert$；在$\lvert x \rvert \ge 2$上，$\lvert f'(x) \rvert \ge 2 \lvert x \rvert - 3$。

合起来得$\frac12 f'(x)^2 \ge x^2/8 \ge f(x)/32$。

常数$\frac{1}{32}$是安全的但偏小。@fig:ncvx-pl画出了比值$f'(x)^2/(2f(x))$，其最小值就是最佳常数。该值约为$0.1755$，在$x = \pm 2.2017$处取得，这是@exr:gdes-pl-nonconvex数值计算得到的结果。

::: figure fig:ncvx-pl {fig=c4-ncvx-pl width=1}
一个非凸但满足 PL 不等式的函数。（a）函数$f(x) = x^2 + 3 \sin^2 x$在区间$[-4, 4]$上的图像。函数$f''(x) = 2 + 6 \cos 2x$在$\pm \pi/2$附近为负，图像在此下弯，但$0$是唯一的临界点。（b）比值$f'(x)^2/(2f(x))$在纵轴为对数刻度时的图像。它在$0$处趋于$8$，并在$x = \pm 2.2017$处取到最小值$0.1755$。常数为$\mu$的 PL 不等式成立，当且仅当该比值始终不低于$\mu$。虚线是@prop:ncvx-pl-example的常数$\frac{1}{32}$。
:::

## 线性速率

::: theorem thm:ncvx-pl-linear (PL 不等式下的线性收敛率)
设$f$为 L-光滑，且满足常数为$\mu$的 PL 不等式。步长取$t = 1/L$的梯度下降法满足
$$ f(x_k) - f_{\inf} \le \Big( 1 - \frac{\mu}{L} \Big)^k \big( f(x_0) - f_{\inf} \big) . $$ {#eq:ncvx-pl-linear}
迭代点收敛到$f$的一个全局最小值点$\bar x$，且满足$\lVert x_k - \bar x \rVert \le C q^k$，其中$q = \sqrt{1 - \mu/L}$，$C$为常数。
:::

::: lean thm:ncvx-pl-linear
:::

证明思路如下。@exr:ncvx-pl-linear-proof要求给出细节以及常数$C$。

1. 由@eq:cvxf-sufficient-decrease，$f(x_{k+1}) \le f(x_k) - \frac{1}{2L} \lVert \nabla f(x_k) \rVert^2$。PL 不等式把最后一项控制为$-\frac{\mu}{L} (f(x_k) - f_{\inf})$。两边减去$f_{\inf}$，就得到一步的因子$1 - \mu/L$。
2. 步长为$\lVert x_{k+1} - x_k \rVert = \lVert \nabla f(x_k) \rVert / L$。由相同的下降界，它至多为$\sqrt{2(f(x_k) - f_{\inf})/L}$，再由第1部分，至多是$q^k$的常数倍。
3. 这些长度被收敛的几何级数的项所限制，因此$(x_k)$是一个柯西序列。其极限$\bar x$由连续性得到$f(\bar x) = f_{\inf}$，且级数的余项限制了$\lVert x_k - \bar x \rVert$。

第一步是用@eq:cvxf-pl代替强凸性来证明@thm:gdes-strong-rate，正如Polyak于1963年所观察到的[@polyak1963]。第三步是新的，因为极小值点可能构成一个集合，且极限依赖于初始值。

## 最小二乘法（秩不足情况）

PL不等式对任意秩的矩阵的最小二乘法成立，而强凸性则需要满列秩（@prop:gdes-least-squares-constants）。

::: proposition prop:ncvx-least-squares-pl (最小二乘法满足PL不等式) {lean="none: the constants need singular values of matrices, which Mathlib does not link to smoothness or the PL inequality"}
设$A$是一个非零的$m \times n$矩阵，秩为$r$，奇异值为$\sigma_1 \ge \dots \ge \sigma_r > 0$。设$b \in \mathbb{R}^m$，定义$f(x) = \frac12 \lVert Ax - b \rVert^2$。则$f$是L-光滑的，且$L = \sigma_1^2$；它满足PL不等式，常数为$\mu = \sigma_r^2$。步长取$1/\sigma_1^2$的梯度下降法具有速率@eq:ncvx-pl-linear，其中$\mu/L = (\sigma_r/\sigma_1)^2$。
:::

::: proof
$L$的值如@prop:gdes-least-squares-constants所示。设$x^*$为一个极小值点，$r^* = Ax^* - b$为其残差，则由正规方程得$A^{\mathsf T} r^* = 0$。对任意$x$，令$u = A(x - x^*)$。则$Ax - b = u + r^*$且$\langle u, r^* \rangle = \langle x - x^*, A^{\mathsf T} r^* \rangle = 0$，所以
$$ f(x) - f(x^*) = \frac12 \lVert u + r^* \rVert^2 - \frac12 \lVert r^* \rVert^2 = \frac12 \lVert u \rVert^2 , \qquad \nabla f(x) = A^{\mathsf T}(u + r^*) = A^{\mathsf T} u . $$
奇异值分解写作 $A = \sum_{i \le r} \sigma_i u_i v_i^{\mathsf T}$。向量 $u$位于 $A$的像空间中，由 $u_1, \dots, u_r$张成，因此 $u = \sum_{i \le r} c_i u_i$且 $A^{\mathsf T} u = \sum_{i \le r} \sigma_i c_i v_i$。故得 $\lVert A^{\mathsf T} u \rVert^2 = \sum_i \sigma_i^2 c_i^2 \ge \sigma_r^2 \lVert u \rVert^2$，并
$$ \frac12 \lVert \nabla f(x) \rVert^2 \ge \frac{\sigma_r^2}{2} \lVert u \rVert^2 = \sigma_r^2 \big( f(x) - f(x^*) \big) . $$
速率由@thm:ncvx-pl-linear得出。
:::

当$r < n$时，极小值点构成一个$n - r$维的仿射集，$f$沿该集合平坦，所以$f$不是强凸的。每一步使$x$沿$A^{\mathsf T}$的值域方向移动，所以极限是离$x_0$最近的极小值点。由$x_0 = 0$知，它是$A^+ b$，其中$A^+$是伪逆。@sec:gdes-least-squares从奇异值分解得到了这一结果。

## Łojasiewicz不等式

PL不等式对$f(x) = x^4$不成立：在极小值点处，比值$f'(x)^2/(2f(x)) = 8x^2$趋于$0$。但$f'(x) = 4x^3$仍与函数值相关联：$\lvert f(x) \rvert^{3/4} = \lvert x \rvert^3 = \frac14 \lvert f'(x) \rvert$。S. Łojasiewicz于1963年证明，对实解析函数，其每个临界点$\bar x$附近都有这样的关联[@lojasiewicz1963]。存在指数$\theta \in [\frac12, 1)$、常数$C > 0$和$\bar x$的邻域$U$，使得
$$ \lvert f(x) - f(\bar x) \rvert^{\theta} \le C \lVert \nabla f(x) \rVert \qquad \text{for all } x \in U . $$ {#eq:ncvx-lojasiewicz}
PL不等式是情形$\theta = \frac12$中的$U = \mathbb{R}^n$。对于$x^4$，指数为$\theta = \frac34$。

K. Kurdyka于1998年将该不等式推广到o-极小结构中可定义的函数，其中包括半代数函数，其图像由有限个多项式方程和不等式定义[@kurdyka1998]。他的形式把幂换成凹函数$\psi$，满足$\psi(0) = 0$和$\psi' > 0$，并要求在$\bar x$附近、当$f(x) > f(\bar x)$时有$\lVert \nabla (\psi \circ (f - f(\bar x)))(x) \rVert \ge 1$。这称为 **Kurdyka-Łojasiewicz不等式**，也称KL不等式。取$\psi(s) = C s^{1 - \theta}/(1 - \theta)$时，它就是@eq:ncvx-lojasiewicz。

该不等式是证明迭代点收敛到同一点的常用工具。Absil、Mahony和Andrews于2005年证明：若$f$是L-光滑且实解析的，且步长$t \in (0, 2/L)$的梯度下降迭代若有极限点，就收敛到该极限点[@absil2005]。证明用@eq:ncvx-lojasiewicz对路径长度作上界估计，方法同上文第2步。他们的@sec:ncvx-stationary中的帽函数是光滑的，但不是解析的。

::: check chk:ncvx-pl
设$f(x) = \frac12 (x_1 + x_2 - 2)^2$定义在$\mathbb{R}^2$上。求其极小值点，并证明它不强凸。求$L$以及由@prop:ncvx-least-squares-pl给出的PL常数。从$x_0 = (3, 0)$出发，以$t = 1/L$做一步梯度下降。它到达哪里？这个点是否是极小值直线上离$x_0$最近的点？
:::
