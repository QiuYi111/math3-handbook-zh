---
title: 练习
---

::: exercise exr:rcur-sphere-line {level=1}
求$S^2 \times \mathbb{R}$中法向量为$\nu$的平面的截面曲率。会出现哪些值？
:::

::: exercise exr:rcur-sphere-ricci {level=1}
计算$S^n(r)$的$\operatorname{Ric}$和$\operatorname{scal}$。对哪些$r$，$\operatorname{Ric} = g$成立？
:::

::: exercise exr:rcur-r-fourth {level=1}
对$r > 0$计算$dr^2 + r^4 d\theta^2$的$K$。该度量能否光滑延拓到$r = 0$？
:::

::: exercise exr:rcur-ball-scal {level=1}
把@ex:rcur-balls的体积比$\frac{3}{2} r^{-3} (r - \sin r \cos r)$展开到$r^4$阶，并读出$S^3$的标量曲率。
:::

::: exercise exr:rcur-pair-symmetry {level=2}
设$4$-线性形式$R$具有@prop:rcur-symmetries中的性质1和2。用代数方法证明性质3。（写出$X, Y, Z, W$的四种循环顺序下的性质2，然后相加。）
:::

::: exercise exr:rcur-einstein-three {level=2}
证明维度为$3$的爱因斯坦度量具有常数曲率。
:::

::: exercise exr:rcur-product {level=2}
设$M = M_1 \times M_2$，带乘积度量。

1. 将$M$中的$R$、$\operatorname{Ric}$和$\operatorname{scal}$用因数的表达式表示出来。
2. $M$何时是爱因斯坦的？
3. 两个正维流形的乘积能有$K > 0$吗？
:::

::: exercise exr:rcur-torus-four {level=2}
环面 $x(s, t) = (\cos s, \sin s, \cos t, \sin t)$ 位于 $\mathbb{R}^4$ 中。计算 $\mathrm{II}$ 和 $\vec{H}$，并从 @eq:rcur-gauss-sectional 中求得 $K$。
:::

::: exercise exr:rcur-so-three {level=2}
1. 证明每个在$SU(2)$上的双不变度量具有常数曲率。
2. 对$SO(3)$上的度量$\frac{1}{2} \operatorname{tr}(A^{\mathsf{T}} B)$计算$K$。它的体积是多少？
:::

::: exercise exr:rcur-zero-weyl {level=3}
设 $n \ge 4$。证明 $W = 0$ 对于 $S^n$、$\mathbb{H}^n$ 和 $S^1 \times S^{n-1}$，以及对于 $S^2 \times \mathbb{H}^2$ 成立。证明 $W \ne 0$ 对于 $S^2 \times S^2$ 成立。
:::

::: exercise exr:rcur-motions {level=3}
$\mathbb{C}$的运动$w \mapsto e^{i\varphi} w + z$构成一个群，坐标为$(x + iy, \varphi) = (z, \varphi)$。

1. 证明$E_1 = \cos\varphi \, \partial_x + \sin\varphi \, \partial_y$、$E_2 = -\sin\varphi \, \partial_x + \cos\varphi \, \partial_y$和$E_3 = \partial_\varphi$是左不变的，且使它们正交归一的度量是平坦的。
2. 对$c > 0$，设$E_1, \frac{1}{c} E_2, E_3$正交归一。计算$\operatorname{Ric}$。对哪些$c$，度量平坦？
:::

::: exercise exr:rcur-heisenberg {level=3}
在$\mathbb{R}^3$上取乘积$(x, y, z)(x', y', z') = (x + x', y + y', z + z' + \frac{1}{2}(xy' - yx'))$和@ex:rcur-heisenberg-discs的度量。

1. 证明该度量是左不变的，并找出一个正交标架，使$[E_1, E_2] = E_3$且其余括号都为$0$。
2. 计算该标架中各平面的截面曲率以及$\operatorname{Ric}$。会出现哪些符号？
3. 证明直线$t \mapsto (at, bt, 0)$是测地线。
:::

::: exercise exr:rcur-flat-hypersurface {level=3}
设 $n \ge 2$。证明不存在维度为 $n$ 的紧致平坦流形作为 $\mathbb{R}^{n+1}$ 中带有诱导度量的子流形。（考虑离 $0$ 最远的一点。）
:::

::: exercise exr:rcur-warped-einstein {level=3}
设$g = dr^2 + f(r)^2 g_N$的维数为$n$，其满足$f'' = -kf$，其中$k$为常数。

1. 证明$g$为爱因斯坦度量，当$\operatorname{Ric}_N = (n-2)(f'^2 + kf^2) \, g_N$，并证明$f'^2 + kf^2$为常数。
2. 找出一个维数为$5$、满足$\operatorname{Ric} = 4g$且不具有常数曲率的爱因斯坦度量。
:::

::: exercise exr:rcur-milnor {level=4 source=milnor1976}
兰兰研究了左不变度量的曲率[@milnor1976]。设$e_1, e_2, e_3$为维数为$3$的群上的左不变正交框架，具有$[e_2, e_3] = \lambda_1 e_1$、$[e_3, e_1] = \lambda_2 e_2$、$[e_1, e_2] = \lambda_3 e_3$。定义$\mu_i = \frac{1}{2}(\lambda_1 + \lambda_2 + \lambda_3) - \lambda_i$。

1. 证明$K(e_1, e_2) = \mu_3(\mu_1 + \mu_2) - \mu_1 \mu_2$和$\operatorname{Ric}(e_1, e_1) = 2 \mu_2 \mu_3$，循环形式成立，且$\operatorname{Ric}(e_i, e_j) = 0$对$i \ne j$成立。
2. 证明三个数$\operatorname{Ric}(e_i, e_i)$的符号（不计顺序）为$(+, +, +)$、$(+, -, -)$、$(+, 0, 0)$、$(-, 0, 0)$或$(0, 0, 0)$。
3. 下列哪些情况适用于$\lambda_1, \lambda_2, \lambda_3 > 0$，即$SU(2)$的情况？
4. 求两个剩余情况的数 $\lambda_i$。
:::

::: exercise exr:rcur-chern {level=4 source=chern1944}
兰兰证明了在所有偶数维情况下，将高斯-博内定理推广到单位切向量流形上的形式 [@chern1944]。对紧致定向曲面$M$做同样的处理。设$\pi \colon UM \to M$为单位向量丛，设$Je$为$e$绕$+90^\circ$旋转后的结果。

1. 对于曲线 $e(t)$ 在 $UM$ 中，设 $\alpha(e') = \langle D_t e, Je \rangle$。证明这是定义在 $UM$ 上的一个光滑 $1$-形式，且满足 $d\alpha = -\pi^*(K \, dA)$，并且其在每条纤维上的积分等于 $2\pi$。
2. 设$X$是$M$上除点$p_1, \dots, p_k$外处处有定义的光滑单位向量场。在围绕$p_j$的小圆上对$X^* \alpha$积分，并令半径趋于$0$。
3. 推导光滑情形下的@eq:rcur-index-sum。
:::

::: exercise exr:rcur-schwarzschild {level=2 compute=true}
对$m > 0$，在$r > 2m$上取$\frac{dr^2}{1 - 2m/r} + r^2 ds^2$，在$S^2$上取$ds^2$。该软件包将此度量记为`Schwarzschild`。

1. 在$m = 1$的十个点上计算$\operatorname{Ric}$和$\operatorname{scal}$，并猜测公式。
2. 用@prop:rcur-warped来证明它们。
:::

::: exercise exr:rcur-lean {level=2 lean=true}
在 Lean 中证明函数关于四个向量的公式@exr:rcur-pair-symmetry。

```lean
example {V : Type*} (R : V → V → V → V → ℝ)
    (h₁ : ∀ x y z w, R x y z w = -R y x z w) (h₂ : ∀ x y z w, R x y z w = -R x y w z)
    (h₃ : ∀ x y z w, R x y z w + R y z x w + R z x y w = 0) (x y z w : V) :
    R x y z w = R z w x y := by
  sorry
```
:::
