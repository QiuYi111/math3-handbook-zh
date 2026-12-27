---
title: 梯度定理
---

微积分基本定理指出：$\int_a^b g'(t) \, dt = g(b) - g(a)$。要积分一个导数，只需知道两端的值。对于曲线积分也是如此：如果场是梯度场，那么曲线积分仅取决于曲线的起点和终点。这称为**梯度定理**，也称为曲线积分的基本定理。

::: theorem thm:gradient-theorem (梯度定理)
设$U \subseteq \mathbb{R}^n$为开集，设$f \colon U \to \mathbb{R}$属于$C^1$类，设$\boldsymbol{\gamma} \colon [a, b] \to U$为分段光滑曲线。则
$$ \int_{\boldsymbol{\gamma}} \nabla f \cdot d\mathbf{r} = f(\boldsymbol{\gamma}(b)) - f(\boldsymbol{\gamma}(a)) . $$ {#eq:li-gradient-theorem}
特别地，沿$U$中的每一条闭合分段光滑曲线，积分$\nabla f$为 0。
:::

::: proof
首先，设$\boldsymbol{\gamma}$在$[a, b]$上属于类$C^1$。设$g(t) = f(\boldsymbol{\gamma}(t))$。由链式法则（@thm:chain-rule-rn），$g$可微且
$$ g'(t) = \nabla f(\boldsymbol{\gamma}(t)) \cdot \boldsymbol{\gamma}'(t) . $$
右边在$t$处连续，因为$\nabla f$、$\boldsymbol{\gamma}$和$\boldsymbol{\gamma}'$都是连续的。所以$g$属于类$C^1$，由第二基本定理（@thm:ftc-second）可知
$$ \int_{\boldsymbol{\gamma}} \nabla f \cdot d\mathbf{r} = \int_a^b g'(t) \, dt = g(b) - g(a) = f(\boldsymbol{\gamma}(b)) - f(\boldsymbol{\gamma}(a)) . $$
在区间两端，$\boldsymbol{\gamma}$的导数是单侧的，$g$的导数也是如此。这并不改变上述论证。

现在设$\boldsymbol{\gamma}$为分段光滑的，其划分是$t_0 < t_1 < \dots < t_k$。对每一段应用第一种情况并相加：
$$ \int_{\boldsymbol{\gamma}} \nabla f \cdot d\mathbf{r} = \sum_{i=1}^k \big( f(\boldsymbol{\gamma}(t_i)) - f(\boldsymbol{\gamma}(t_{i-1})) \big) = f(\boldsymbol{\gamma}(t_k)) - f(\boldsymbol{\gamma}(t_0)) . $$
求和发生抵消：每个内部项被加上一次又减去一次。如果$\boldsymbol{\gamma}$闭合，两端相等，结果为0。
:::

::: lean thm:gradient-theorem
:::

@fig:li-gradient-contours展示了该定理的实际应用。梯度与$f$的等值线垂直，并指向函数值更大的方向。曲线在每一小段时间内获得$\nabla f \cdot \boldsymbol{\gamma}' \, dt$，这即是该小段上的$f$的变化量。

::: figure fig:li-gradient-contours {fig=n2-gradient-field-contours width=0.85}
$f(x, y) = \frac{x^2}{2} + y^2$的梯度场与$f$的等值线。两条曲线从$A = (1, 0)$处出发，其中$f = 0.5$，到达$B = (-1, \sqrt{1.5})$处，其中$f = 2$。$\nabla f$的箭头垂直穿过等值线。沿每条曲线，$\nabla f$的线积分是$f(B) - f(A) = 1.5$。
:::

::: example ex:li-gradient-check (使用势能)
设$\mathbf{F}(x, y) = (2xy, \, x^2 + 3y^2)$，且$\boldsymbol{\gamma}(t) = (\cos t, \, t^2)$对$0 \le t \le \pi$成立。直接计算需要求$-2t^2 \cos t \sin t + 2t(\cos^2 t + 3t^4)$的积分，过程较长。但$\mathbf{F} = \nabla f$对$f(x, y) = x^2 y + y^3$成立，因为$\partial f / \partial x = 2xy$和$\partial f / \partial y = x^2 + 3y^2$。曲线从$(1, 0)$开始，到$(-1, \pi^2)$结束，所以
$$ \int_{\boldsymbol{\gamma}} \mathbf{F} \cdot d\mathbf{r} = f(-1, \pi^2) - f(1, 0) = \pi^2 + \pi^6 \approx 971.2 . $$
:::

要找出$f$，需对$x$中的第一分量积分：$\int 2xy \, dx = x^2 y + h(y)$，其中$h$只是$y$的函数。然后对$y$求导，并与第二分量比较：$x^2 + h'(y) = x^2 + 3y^2$，因此$h(y) = y^3$加上一个常数。@sec:li-conservative说明了该方法何时有效。

## 中央力做的功

一个力场$\mathbf{F}$在$\mathbb{R}^3 \setminus \{\mathbf{0}\}$上是中心场，当且仅当$\mathbf{F}(\mathbf{x}) = g(\lVert \mathbf{x} \rVert) \, \mathbf{x} / \lVert \mathbf{x} \rVert$对定义在$(0, \infty)$上的连续函数$g$成立。它沿通过原点的直线方向指向，其强度仅依赖于距离$r = \lVert \mathbf{x} \rVert$。@ex:li-gravity的引力场是一个中心场，其形式为$g(r) = -GMm/r^2$。

::: proposition prop:li-central (中心场有势函数)
设$g$在$(0, \infty)$上连续，$h$是$g$的一个原函数，且$\mathbf{F}(\mathbf{x}) = g(\lVert \mathbf{x} \rVert) \, \mathbf{x} / \lVert \mathbf{x} \rVert$在$\mathbb{R}^n \setminus \{\mathbf{0}\}$上成立。则$\mathbf{F} = \nabla f$，其中$f(\mathbf{x}) = h(\lVert \mathbf{x} \rVert)$。因此，力$\mathbf{F}$沿一条从$\mathbf{p}$到$\mathbf{q}$且不经过$\mathbf{0}$的分段光滑曲线所做的功为$h(\lVert \mathbf{q} \rVert) - h(\lVert \mathbf{p} \rVert)$。
:::

::: proof
函数$r(\mathbf{x}) = \lVert \mathbf{x} \rVert = \sqrt{x_1^2 + \dots + x_n^2}$在$\mathbb{R}^n \setminus \{\mathbf{0}\}$上属于类$C^1$，且满足$\partial r / \partial x_i = x_i / r$，因此$\nabla r = \mathbf{x} / \lVert \mathbf{x} \rVert$。由链式法则得$\nabla (h \circ r) = h'(r) \, \nabla r = g(\lVert \mathbf{x} \rVert) \, \mathbf{x} / \lVert \mathbf{x} \rVert = \mathbf{F}$。该梯度连续，所以$f$属于类$C^1$，而@thm:gradient-theorem给出了功。
:::

::: lean prop:li-central
:::

对于重力，$g(r) = -GMm/r^2$，$h(r) = GMm/r$。质量为$m$的物体从离地心$r_1$处移到离地心$r_2$处，沿任意路径，外力对它做的功为$GMm(1/r_2 - 1/r_1)$。若$r_2 < r_1$，则功为正：物体下落并加速。函数$-h(r) = -GMm/r$就是物理学中的势能。

::: remark rem:li-energy (能量守恒)
设质量为$m$的粒子在力$\mathbf{F} = \nabla f$作用下，沿属于$C^2$类的曲线$\boldsymbol{\gamma}$运动，使牛顿定律$m \boldsymbol{\gamma}'' = \nabla f(\boldsymbol{\gamma})$成立。从时间$a$到时间$b$所做的功为
$$ \int_a^b m \boldsymbol{\gamma}''(t) \cdot \boldsymbol{\gamma}'(t) \, dt = \int_a^b \frac{d}{dt} \Big( \frac{m}{2} \lVert \boldsymbol{\gamma}'(t) \rVert^2 \Big) dt = \frac{m}{2} \lVert \boldsymbol{\gamma}'(b) \rVert^2 - \frac{m}{2} \lVert \boldsymbol{\gamma}'(a) \rVert^2 . $$
由@thm:gradient-theorem可知，它等于$f(\boldsymbol{\gamma}(b)) - f(\boldsymbol{\gamma}(a))$。因此，动能与势能之和$\frac{m}{2} \lVert \boldsymbol{\gamma}' \rVert^2 - f(\boldsymbol{\gamma})$在任何时刻都取相同的值。这正是有势函数的场称为保守场的原因。
:::

::: pitfall pit:li-gradient-ends
梯度定理要求整个曲线都在一个开集内，且势函数定义在这个开集上。在去掉负$x$半轴的平面上，@sec:li-winding的角度场是极角$\theta$的梯度。若曲线穿过这条半直线，就会离开$\theta$是势函数的区域，此时公式$\theta(\text{end}) - \theta(\text{start})$会给出错误结果。
:::

::: check chk:li-gradient
1. 沿任意从 $(1, 2)$ 到 $(3, 4)$ 的路径计算 $\int_{\boldsymbol{\gamma}} y \, dx + x \, dy$。
2. 设$f(x, y, z) = xyz$。$\nabla f$沿圆$(\cos t, \sin t, 1)$（$0 \le t \le 2\pi$）所做的功是多少？
3. 对于哪个常数$c$，$(x^2 + c y, \, x)$是梯度场？
:::
