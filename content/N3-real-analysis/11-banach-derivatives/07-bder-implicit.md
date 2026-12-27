---
title: 隐函数定理
---

含参数$x$的方程$F(x, y) = 0$，其解$y$常随$x$变化。隐函数定理说明了已知解附近的所有解何时构成一个$C^1$映射$y = g(x)$的图像。本节中，$X$、$Y$和$Z$是巴拿赫空间，$X \times Y$上取范数$\max(\lVert x \rVert, \lVert y \rVert)$，使其成为巴拿赫空间。

## 偏导数

设$W \subseteq X \times Y$为开集，并设$F \colon W \to Z$。$F$在$(x, y)$处的[偏导数]{.idx}，是映射$x' \mapsto F(x', y)$在$x$处的导数和映射$y' \mapsto F(x, y')$在$y$处的导数。记作$D_1 F(x, y) \in L(X, Z)$和$D_2 F(x, y) \in L(Y, Z)$。若$F$在$(x, y)$处可微，则对映射$h \mapsto (x + h, y)$和$k \mapsto (x, y + k)$应用链式法则得
$$ DF(x, y)(h, k) = D_1 F(x, y) h + D_2 F(x, y) k . $$ {#eq:bder-partials}
若$F$是$C^1$的，则$D_1 F$和$D_2 F$在$W$上连续。

## 定理

::: theorem thm:bder-implicit-function (隐函数定理)
设$W \subseteq X \times Y$为开集，设$F \colon W \to Z$为$C^1$映射，且设$(a, b) \in W$满足$F(a, b) = 0$。设$D_2 F(a, b) \in L(Y, Z)$可逆。则存在$X$中的开集$U_0 \ni a$和$X \times Y$中的开集$W_0 \ni (a, b)$，以及$C^1$映射$g \colon U_0 \to Y$，满足$g(a) = b$，使得对$(x, y) \in W_0$有
$$ F(x, y) = 0 \iff x \in U_0 \text{ and } y = g(x) . $$
$g$的导数为
$$ Dg(x) = -D_2 F(x, g(x))^{-1} D_1 F(x, g(x)) . $$ {#eq:bder-implicit-derivative}
:::

::: proof
设$\Phi(x, y) = (x, F(x, y))$是从$W$到$X \times Z$的映射。它是$C^1$的，且由@eq:bder-partials得
$$ D\Phi(a, b)(h, k) = \big( h, \; D_1 F(a, b) h + D_2 F(a, b) k \big) . $$
该映射有有界逆$(u, w) \mapsto \big( u, \; D_2 F(a, b)^{-1}(w - D_1 F(a, b) u) \big)$。由@thm:bder-inverse-function可知，$\Phi$在$(a, b)$处有局部逆$\Psi \colon V_0 \to W_0$，其中$V_0$是包含$\Phi(a, b) = (a, 0)$的开集。映射$\Phi$保持第一个坐标不变，因此$\Psi$也保持第一个坐标不变：对$C^1$映射$\psi$，有$\Psi(x, z) = (x, \psi(x, z))$。

设 $U_0 = \{ x \in X : (x, 0) \in V_0 \}$。它是一个开集，包含 $a$，我们令 $g(x) = \psi(x, 0)$。那么 $g$是 $C^1$且 $g(a) = b$。对于 $(x, y) \in W_0$，$F(x, y) = 0$意味着 $\Phi(x, y) = (x, 0)$。由于 $\Phi$是 $W_0$到 $V_0$的双射，其逆为 $\Psi$，因此这成立当且仅当 $(x, 0) \in V_0$且 $(x, y) = \Psi(x, 0)$，即当且仅当 $x \in U_0$且 $y = g(x)$。

可逆算子组成的集合是开集（@prop:bder-inverse-operators），且$x \mapsto D_2 F(x, g(x))$连续。因此，取更小的$U_0$后，对$x \in U_0$中的每个点，$D_2 F(x, g(x))$都可逆。对$F(x, g(x)) = 0$应用链式法则得$D_1 F(x, g(x)) + D_2 F(x, g(x)) \, Dg(x) = 0$，即@eq:bder-implicit-derivative。
:::

::: lean thm:bder-implicit-function
:::

$Dg$的公式，是对$F(x, g(x)) = 0$求导并解出$Dg$得到的。定理保证$g$存在且为$C^1$的，因此这个计算是合法的。对于单位圆$F(x, y) = x^2 + y^2 - 1$，公式给出$g'(x) = -x/y$。图@fig:bder-implicit展示了假设的两种情形。

::: figure fig:bder-implicit {fig=n3-bder-implicit width=0.5}
圆$x^2 + y^2 = 1$。在以$(0.6, 0.8)$为中心的阴影方框内，$D_2 F = 2y = 1.6$，圆是$g(x) = \sqrt{1 - x^2}$的图像，且$g'(0.6) = -0.75$。在以$(1, 0)$为中心的各虚线方框内，$D_2 F = 0$，圆在每个$x < 1$上方都有两个点，而在$x > 1$上方没有点。
:::

## 多项式的根

::: example ex:bder-polynomial-roots (根随系数平滑移动)
设$p_c(x) = x^n + c_{n-1} x^{n-1} + \cdots + c_1 x + c_0$，其系数为$c = (c_0, \dots, c_{n-1}) \in \mathbb{R}^n$，并设$F(c, x) = p_c(x)$。设$x_0$是$p_{c^0}$的单根，因此$p_{c^0}'(x_0) \ne 0$。则$D_2 F(c^0, x_0) = p_{c^0}'(x_0)$可逆。由@thm:bder-implicit-function可知，当$c$接近$c^0$时，多项式$p_c$在$x_0$附近恰有一个根$x(c)$，且$x(c)$是$c$的$C^1$函数，满足
$$ \frac{\partial x}{\partial c_j} = -\frac{x^j}{p_c'(x)} . $$
@fig:bder-roots-move展示了$x^3 - 3x + c$的根作为单个系数$c$的函数，且$dx/dc = -1/(3x^2 - 3)$。
:::

::: figure fig:bder-roots-move {fig=n3-bder-roots-move width=0.6}
$x^3 - 3x + c = 0$的实根，即画出的曲线$c = 3x - x^3$，以$c$为基准。对于$|c| < 2$，有三个简单根，每个都是$c$的$C^1$函数。在$c = 1$处，它们分别是$-1.879$、$0.347$和$1.532$。在$c = \pm 2$处，两个根合并成一个二重根，导数$3x^2 - 3$为零，切线是垂直的。
:::

同样的论证适用于复系数多项式的复根，其中包含$\mathbb{C} = \mathbb{R}^2$。单根平稳移动，而重根可能以无限速度分裂为两个根，如$c = \pm 2$所示。

## 积分方程中的参数

设$G(x, s) = s(1 - x)$对于$s \le x$，且$G(x, s) = x(1 - s)$对于$s \ge x$，设$(K v)(x) = \int_0^1 G(x, s) v(s) \, ds$在$C[0, 1]$上。对每一个$v \in C[0, 1]$，函数$u = K v$是方程$-u'' = v$在$u(0) = u(1) = 0$下的解。算子$K$是有界的，其范数为$\lVert K \rVert = \max_x \int_0^1 G(x, s) \, ds = \max_x x(1 - x)/2 = 1/8$。

::: example ex:bder-integral-equation (一个解的分支)
考虑带有参数$\lambda \in \mathbb{R}$的边界值问题$-u'' = \lambda e^u$、$u(0) = u(1) = 0$。其积分形式为$F(\lambda, u) = 0$，其中
$$ F(\lambda, u) = u - \lambda K(e^u) $$
从 $\mathbb{R} \times C[0, 1]$ 到 $C[0, 1]$。映射 $u \mapsto e^u$ 由 $C^1$ 通过 @prop:bder-superposition 得到，因此 $F$ 等于 $C^1$，伴随 $D_2 F(\lambda, u) k = k - \lambda K(e^u k)$。在 $(0, 0)$ 处，我们有 $F = 0$ 和 $D_2 F(0, 0) = I$。由 @thm:bder-implicit-function 可知，对于小的 $|\lambda|$ 存在一个 $C^1$ 分支 $\lambda \mapsto u_\lambda$，伴随 $u_0 = 0$。由 @eq:bder-implicit-derivative 可知，其在 $0$ 处的速度为
$$ \frac{d u_\lambda}{d\lambda} \Big|_{\lambda = 0} = -I^{-1} \big( -K(e^0) \big) = K 1 = \frac{x (1 - x)}{2} . $$
对于$\lambda = 1$，一阶近似$u_1 \approx x(1 - x)/2$具有最大$0.125$，在@sec:bder-newton中找到的解具有最大$0.1405$。
:::

该分支持续进行，只要$D_2 F(\lambda, u_\lambda)$保持可逆。当到达$\lambda \approx 3.5138$时，分支转向终止。对于$0 < \lambda < 3.5138$，问题有两个解；对于$\lambda > 3.5138$，问题无解。对于$\lambda = 1$，收缩原理可直接得到较低的解（@exr:bder-bratu-contraction）。

::: check chk:bder-implicit
1. 设 $F(x, y) = y^3 + y - x$在 $\mathbb{R}^2$上。证明解构成定义在 $\mathbb{R}$上的 $C^1$函数 $y = g(x)$，并计算 $g'(0)$。
2. @thm:bder-implicit-function在$F(x, y) = y^2 - x^3$于点$(0, 0)$处为何失效？靠近$(0, 0)$的解集是否是$x$轴上的图形？
3. 计算$dx/dc$在$c = 1$处的根$x = 0.347$的值$x^3 - 3x + c$。
:::
