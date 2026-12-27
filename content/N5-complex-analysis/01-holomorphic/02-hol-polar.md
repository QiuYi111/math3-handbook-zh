---
title: 极坐标形式与根
---

非零复数$z$的模为$|z|$，方向为单位圆上的点$z/|z|$。N1 用角度（@prop:elem-circle）描述单位圆上的每个点。用角度表示，复数乘积就有了直观图像：模相乘，角相加。

## 辐角

::: definition def:hol-argument (辐角)
设$z \neq 0$。实数$\theta$若满足
$$ z = |z| (\cos\theta + i \sin\theta) $$ {#eq:hol-polar}
是**复数$z$的辐角**。我们用$\arg z$表示$z$的所有辐角组成的集合。形式@eq:hol-polar是$z$的极坐标形式。
:::

::: lean def:hol-argument
:::

由@prop:elem-circle可知，单位圆上的点$z/|z|$恰好等于一个$\theta \in [0, 2\pi)$下的$\cos\theta + i \sin\theta$。由于正弦和余弦的周期为$2\pi$，且没有更小的周期，集合$\arg z$就是$\theta + 2\pi\mathbb{Z}$。所以辐角是一个角度集合，而不是单个角度。数$0$没有辐角。在 N2 的极坐标中，$|z|$是半径$r$，每个辐角是一个角度$\theta$，满足$z = (r\cos\theta, r\sin\theta)$。

::: definition def:hol-principal-arg (主辐角)
**主辐角**$\operatorname{Arg} z$（对$z \neq 0$而言）是$z$在区间$(-\pi, \pi]$内的辐角。
:::

::: lean def:hol-principal-arg
:::

例如 $\operatorname{Arg} i = \pi/2$、$\operatorname{Arg}(-1) = \pi$ 和 $\operatorname{Arg}(1 - i) = -\pi/4$，以及 $\arg(1 - i) = -\pi/4 + 2\pi\mathbb{Z}$。

## 乘积与幂

::: proposition prop:hol-polar-product (极坐标形式下的乘积)
设 $z = |z|(\cos\theta + i\sin\theta)$ 和 $w = |w|(\cos\varphi + i\sin\varphi)$。则
$$ zw = |z||w| \big( \cos(\theta + \varphi) + i \sin(\theta + \varphi) \big) . $$
所以$\theta + \varphi$是$zw$的辐角，且作为集合有$\arg(zw) = \arg z + \arg w$。
:::

::: proof
展开乘积，得@eq:hol-product。$(\cos\theta + i\sin\theta)(\cos\varphi + i\sin\varphi)$的实部是$\cos\theta\cos\varphi - \sin\theta\sin\varphi = \cos(\theta + \varphi)$，虚部是$\sin\theta\cos\varphi + \cos\theta\sin\varphi = \sin(\theta + \varphi)$，由加法公式（@prop:elem-addition）可得。
:::

::: lean prop:hol-polar-product
:::

乘以固定复数$w \neq 0$是平面上的一个映射。由@prop:hol-polar-product，它将每个点绕$0$旋转$w$的一个辐角，并把其到$0$的距离缩放$|w|$倍。@fig:hol-multiplication展示了$w = 1 + i$时的映射。用 A1 的语言说，乘以$w = c + di$是$\mathbb{R}^2$的线性映射，其矩阵为
$$ \begin{pmatrix} c & -d \\ d & c \end{pmatrix} = |w| \begin{pmatrix} \cos\varphi & -\sin\varphi \\ \sin\varphi & \cos\varphi \end{pmatrix} , $$ {#eq:hol-rotation-matrix}
一个旋转后接一个缩放。这些矩阵在@sec:hol-cauchy-riemann中再次出现。

::: figure fig:hol-multiplication {fig=n5-hol-multiplication width=0.45}
乘以$w = 1 + i$会使平面绕$0$旋转$\pi/4$，并按$|w| = \sqrt2$进行缩放。顶点为$0$、$1$和$z = 0.5 + 0.75i$的三角形变为顶点为$0$、$w$和$wz = -0.25 + 1.25i$的三角形。每条边都乘以$\sqrt 2$。
:::

对$n$就@prop:hol-polar-product作归纳，可得棣莫弗公式：对每个整数$n \ge 0$，
$$ (\cos\theta + i \sin\theta)^n = \cos n\theta + i \sin n\theta . $$ {#eq:hol-de-moivre}
它对负整数$n$也成立，因为由@eq:hol-inverse可得$(\cos\theta + i\sin\theta)^{-1} = \cos\theta - i\sin\theta$。

## 方根

::: proposition prop:hol-roots (n 次方根)
设$w = |w|(\cos\varphi + i\sin\varphi) \neq 0$，$n \ge 1$。方程$z^n = w$恰有$n$个解，
$$ z_k = |w|^{1/n} \Big( \cos\frac{\varphi + 2\pi k}{n} + i \sin\frac{\varphi + 2\pi k}{n} \Big), \qquad k = 0, 1, \dots, n - 1 . $$ {#eq:hol-roots}
:::

::: proof
每位$z_k$通过@eq:hol-de-moivre解方程。论据$(\varphi + 2\pi k)/n$对于$k = 0, \dots, n - 1$的差异小于$2\pi$，因此$z_k$互不相同。反之，设$z^n = w$，并写出$z = |z|(\cos\theta + i\sin\theta)$。则$|z|^n = |w|$，且$n\theta$是$w$的论据，所以$n\theta = \varphi + 2\pi m$为整数$m$。将$m = qn + k$以$0 \le k < n$表示。则$\theta$与$(\varphi + 2\pi k)/n$相差$2\pi q$，且$z = z_k$。
:::

::: lean prop:hol-roots
:::

这些根位于以$|w|^{1/n}$为半径、以原点$0$为圆心的圆上，构成正$n$边形的顶点。@fig:hol-roots画出了$1 + i$的四个五次方根。当$w = 1$时，根$e_k = \cos(2\pi k/n) + i\sin(2\pi k/n)$就是$n$次单位根；任意$w$的根都可写成$z_0 e_k$。

::: figure fig:hol-roots {fig=n5-hol-roots width=0.4}
$1 + i$的五个五次方根$z_0, \dots, z_4$。它们位于半径为$2^{1/10} = 1.072$的圆上，辐角为$\pi/20 + 2\pi k/5$，构成正五边形。数$1 + i$的辐角为$\pi/4 = 5 \cdot \pi/20$。
:::

## 主辐角的跳跃

主辐角为每个$z \neq 0$选取一个辐角，但这一选择要以跳跃为代价。@fig:hol-principal-arg画出负实轴附近的两个点$z = -1 + 0.25i$和$\bar z$。它们彼此很接近，但$\operatorname{Arg} z$接近$\pi$，而$\operatorname{Arg} \bar z$接近$-\pi$。

::: figure fig:hol-principal-arg {fig=n5-hol-principal-arg width=0.45}
主辐角在负实轴上发生跳跃，该轴用粗线画出。对于$z = -1 + 0.25i$，有$\operatorname{Arg} z = \pi - \arctan\tfrac14 = 2.897$，以及$\operatorname{Arg} \bar z = -2.897$。弧线从正实轴画到这两个点。
:::

::: proposition prop:hol-arg-continuous (主辐角在哪里连续)
函数$\operatorname{Arg}$在$\mathbb{C} \setminus (-\infty, 0]$上连续。它在$(-\infty, 0)$的任意一点都不连续，并且在$\mathbb{C} \setminus \{0\}$上不存在连续函数$\theta$，使得对所有的$z$都有$\theta(z) \in \arg z$。
:::

::: proof
在右半平面$\operatorname{Re} z > 0$上，我们有$\operatorname{Arg} z = \arctan(\operatorname{Im} z / \operatorname{Re} z)$，这是一个连续函数。在上半平面$\operatorname{Im} z > 0$上，我们有$\operatorname{Arg} z = \arccos(\operatorname{Re} z / |z|)$，因为这个数位于$(0, \pi)$中，且具有正确的余弦值和正弦值。在下半平面$\operatorname{Arg} z = -\arccos(\operatorname{Re} z / |z|)$上。这三个开集覆盖了$\mathbb{C} \setminus (-\infty, 0]$，所以$\operatorname{Arg}$在此处是连续的。在$x < 0$处，点$x + i/n$具有$\operatorname{Arg} \to \pi$，而点$x - i/n$具有$\operatorname{Arg} \to -\pi$。

设$\theta$在$\mathbb{C} \setminus \{0\}$上连续，且$\theta(z) \in \arg z$。函数$g(t) = (\theta(\cos t + i \sin t) - t)/2\pi$在$[0, 2\pi]$上连续，并取整数值，所以由介值定理，它是常数。但$\cos t + i\sin t$在$t = 0$和$t = 2\pi$时是同一个点，所以$g(2\pi) = g(0) - 1$，这是矛盾。
:::

::: lean prop:hol-arg-continuous
:::

证明的第二部分是新形式的 N2 绕数：一个点绕$0$转一圈时，跟踪它的角度增加$2\pi$（@def:winding-number）。第 2 章在对数上会遇到同样的障碍，第 3 章把它化为积分。

::: check chk:hol-polar
1. 求$-\sqrt3 + i$、$-2i$和$-1 - i$的极坐标形式和主辐角。
2. 求$-8$的三个立方根。
3. 证明：当$n \ge 2$时，$n$次单位根之和为$0$。
:::
