---
title: 曲线上的极值
---

第七章求出了函数在开集上的最大值和最小值。开集中的每个点都有一个包含在集合内的球，而在极值点处，每个方向都是开放的，所以梯度为零。许多问题把点限制在一条曲线或一个曲面上：给定体积下最便宜的罐子、轨道上离太阳最近的点、给定预算下最大的收入。此时允许的点的集合没有内部，最佳点处的梯度不一定为零。

::: definition def:constrained-extremum (约束极值)
设$S$是$\mathbb{R}^n$的子集，设$f$是在包含$S$的集合上定义的实值函数，设$\mathbf{a}$是$S$中的一个点。则$f$在$S$上于$\mathbf{a}$处有局部最大值，当且仅当存在一个$r > 0$，使得对所有$\mathbf{x}$∈$S \cap B(\mathbf{a}, r)$，都有$f(\mathbf{x}) \le f(\mathbf{a})$。在$S$上的局部最小值则以$f(\mathbf{x}) \ge f(\mathbf{a})$代替。两者均为**约束极值**。当$S$为集合$\{\mathbf{x} : g(\mathbf{x}) = c\}$时，称$g(\mathbf{x}) = c$为约束。
:::

::: lean def:constrained-extremum
:::

“局部”和“全局”的含义沿用第7章的内容。若一个函数在$S$上取得全局最大值，则对所有$\mathbf{x}$∈$S$都有$f(\mathbf{x}) \le f(\mathbf{a})$，且它在$S$上也是一个局部最大值。

## 当曲线有参数化表示时

我们来求$f(x, y) = xy$在圆$x^2 + y^2 = 2$上的极值（@fig:lag-tangency）。这个圆是$\boldsymbol{\gamma}(t) = (\sqrt2 \cos t, \sqrt2 \sin t)$的像，而且
$$ f(\boldsymbol{\gamma}(t)) = 2 \cos t \sin t = \sin 2t . $$
这是一个单变量函数。它的最大值 1 出现在 $t = \pi/4$ 和 $t = 5\pi/4$，即点 $(1, 1)$ 和 $(-1, -1)$。它的最小值 $-1$ 出现在 $t = 3\pi/4$ 和 $t = 7\pi/4$，即点 $(-1, 1)$ 和 $(1, -1)$。

这种方法有两个缺点。大多数约束没有简单的参数化：试试$x^4 + y^4 = 1$或$x^3 + y^3 - 3xy = 1$。而且即使有了参数化，我们仍需要求$f(\boldsymbol{\gamma}(t))$的导数，链式法则用$\nabla f$表示它。下一个命题一步完成这最后的推导。

::: proposition prop:lag-curve-velocity (沿曲线求极值)
设$U$是$\mathbb{R}^n$的一个开集，设$f \colon U \to \mathbb{R}$可微，且设$S \subseteq U$。假设$f$在$S$上于$\mathbf{a}$处有局部极值。设$\boldsymbol{\gamma} \colon (-\delta, \delta) \to \mathbb{R}^n$是一条取值于$S$的曲线，在0处可微，且满足$\boldsymbol{\gamma}(0) = \mathbf{a}$。则
$$ \nabla f(\mathbf{a}) \cdot \boldsymbol{\gamma}'(0) = 0 . $$ {#eq:lag-velocity}
:::

::: proof
取局部最大值；若是最小值，改用$-f$。选取$r > 0$，使对$S \cap B(\mathbf{a}, r)$中的$\mathbf{x}$有$f(\mathbf{x}) \le f(\mathbf{a})$。曲线在0处连续，因此在$(0, \delta)$中存在$\eta$，使当$|t| < \eta$时$\boldsymbol{\gamma}(t)$在$B(\mathbf{a}, r)$中。于是$\varphi(t) = f(\boldsymbol{\gamma}(t))$对$|t| < \eta$满足$\varphi(t) \le \varphi(0)$，所以$\varphi$在0处有局部最大值。由链式法则（@thm:chain-rule-rn），$\varphi'(0) = \nabla f(\mathbf{a}) \cdot \boldsymbol{\gamma}'(0)$。由一元费马引理（@thm:fermat-extremum），$\varphi'(0) = 0$。
:::

::: lean prop:lag-curve-velocity
:::

## 梯度排成一条直线

现在设平面上的约束为$g(x, y) = c$，其中$g$是$C^1$函数。设$\boldsymbol{\gamma}$是集合$g = c$中经过$\mathbf{a}$的一条曲线，且$\boldsymbol{\gamma}(0) = \mathbf{a}$、$\boldsymbol{\gamma}'(0) \ne \mathbf{0}$。则对所有$t$有$g(\boldsymbol{\gamma}(t)) = c$，由链式法则得
$$ \nabla g(\mathbf{a}) \cdot \boldsymbol{\gamma}'(0) = 0 . $$
所以$\nabla g(\mathbf{a})$与切向量$\boldsymbol{\gamma}'(0)$正交。如果$f$在曲线上的点$\mathbf{a}$处有局部极值，那么由@eq:lag-velocity，$\nabla f(\mathbf{a})$也与切向量正交。在平面中，与一个非零向量正交的向量构成一条直线。若$\nabla g(\mathbf{a}) \ne \mathbf{0}$，这条直线由$\nabla g(\mathbf{a})$张成，并且
$$ \nabla f(\mathbf{a}) = \lambda \, \nabla g(\mathbf{a}) \quad \text{for some number } \lambda . $$

@fig:lag-gradients展示了$f = xy$和$g = x^2 + y^2$的两种情况。在$\mathbf{a} = (1, 1)$处，梯度$\nabla f = (y, x) = (1, 1)$和$\nabla g = (2x, 2y) = (2, 2)$在同一条直线上，且$\lambda = \tfrac12$。在$\mathbf{b} = (\sqrt2, 0)$处，它们是$(0, \sqrt2)$和$(2\sqrt2, 0)$，相互垂直。在那里$\nabla f$指向圆周方向，所以从$\mathbf{b}$沿圆向上移动时$f$增大，向下移动时$f$减小。所以$\mathbf{b}$不是极值点。一般来说，$\nabla f$沿切线的分量告诉我们沿曲线移动时$f$怎样变化。在极值点处，这个分量必须为零。

::: figure fig:lag-gradients {fig=n2-lagrange-gradients width=0.55}
$f = xy$和$g = x^2 + y^2$在圆$g = 2$上的两个点处的梯度，长度为它们的一半。在$\mathbf{a} = (1, 1)$处，它们位于同一条直线上，等值线$xy = 1$（虚线）与圆相切。在$\mathbf{b} = (\sqrt2, 0)$处，它们互相垂直，$\nabla f$指向圆上，朝向$f$的增大方向。
:::

这个论证需要集合$g = c$中一条经过$\mathbf{a}$、速度非零的曲线$\boldsymbol{\gamma}$。只要$\nabla g(\mathbf{a}) \ne \mathbf{0}$，第八章的隐函数定理就给出这样一条曲线：在$\mathbf{a}$附近，集合$g = c$是$C^1$函数关于$x$或$y$的图像（@thm:implicit-function-two-variables）。下一节将把它写成$\mathbb{R}^n$中的证明。

::: check chk:lag-curve
1. 求$f(x, y) = x + y$在圆$x^2 + y^2 = 1$上的最大值和最小值，通过参数化$(\cos t, \sin t)$。
2. 在该圆的点$(1, 0)$处，对$g = x^2 + y^2$计算$\nabla f$和$\nabla g$。它们在同一条直线上吗？沿圆周哪个方向$f$增大？
:::
