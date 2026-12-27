---
title: 下降法
---

N2 引入了梯度下降法，其中 $x_{k+1} = x_k - t_k \nabla f(x_k)$ 通过将 @eq:ext-descent-step 的步长 $t_k$ 减半（@alg:gradient-descent）得到。本章的收敛速率取决于 L-光滑函数的常数 $L$（@def:cvxf-l-smooth）以及强凸函数的模数 $\mu$（@def:cvxf-strongly-convex）。

本章中，$f \colon \mathbb{R}^n \to \mathbb{R}$可微，$f^* = \inf f$，且当极小点存在时，记其为$x^*$。我们用$g_k = \nabla f(x_k)$表示迭代点$x_k$处的梯度。

## 下降方向与步长

::: definition def:gdes-descent-direction (下降方向)
向量$d \in \mathbb{R}^n$在点$x$处是$f$的一个**下降方向**，当且仅当$\langle \nabla f(x), d \rangle < 0$。
:::

::: lean def:gdes-descent-direction
:::

沿下降方向$f$，函数值对所有小步长都会下降：$\varphi(t) = f(x + t d)$满足$\varphi'(0) = \langle \nabla f(x), d \rangle < 0$。在单位向量$d$中，柯西-施瓦茨不等式给出$\langle \nabla f(x), d \rangle \ge - \lVert \nabla f(x) \rVert$，等号成立当且仅当$d = -\nabla f(x) / \lVert \nabla f(x) \rVert$。因此，负梯度是最陡下降方向。对对称正定矩阵$D$和$\nabla f(x) \ne 0$，向量$-D \nabla f(x)$也是下降方向；第8章的牛顿法取$D$为 Hessian 的逆。

::: definition def:gdes-step-size (步长)
从点$x_0$出发的梯度下降是如下迭代
$$ x_{k+1} = x_k - t_k \nabla f(x_k) , \qquad k = 0, 1, 2, \dots $$ {#eq:gdes-iteration}
数字$t_k > 0$是步骤$k$的**步长**。
:::

::: lean def:gdes-step-size
:::

在机器学习中，步长称为学习率。它可以固定，即$t_k = t$；可以是精确步长，即使$t \mapsto f(x_k - t g_k)$关于$t \ge 0$最小；也可以由线搜索求得，例如@alg:gradient-descent中的回溯法。@sec:gdes-line-search讨论后两种情形。

**一阶方法**是只用所访问点处的函数值$f(x)$和梯度$\nabla f(x)$的方法。梯度下降法就是一种。第7章求出这类方法能达到的最佳速率。

## 一步，步长固定

在$y = x - t \nabla f(x)$处的下降引理（@thm:cvxf-descent-lemma）给出了一步的基本估计。

::: proposition prop:gdes-one-step (一步，步长固定)
设$f$为 L-光滑函数，设$x \in \mathbb{R}^n$，并设$g = \nabla f(x)$。则对每个$t > 0$，
$$ f(x - t g) \le f(x) - t \Big( 1 - \frac{L t}{2} \Big) \lVert g \rVert^2 . $$ {#eq:gdes-one-step}
特别地，当$0 < t < 2/L$且$g \ne 0$时，有$f(x - t g) < f(x)$。
:::

::: proof
由@eq:cvxf-descent与$y - x = -t g$，
$$ f(x - t g) \le f(x) + \langle g, -t g \rangle + \frac{L}{2} \lVert t g \rVert^2 = f(x) - t \lVert g \rVert^2 + \frac{L t^2}{2} \lVert g \rVert^2 , $$
这就是@eq:gdes-one-step。对于$0 < t < 2/L$，因子$t(1 - Lt/2)$是正数。
:::

::: lean prop:gdes-one-step
:::

因子$t(1 - Lt/2)$在$t = 1/L$处最大，最大值为$1/(2L)$。这就是充分下降@eq:cvxf-sufficient-decrease，$f(x_{k+1}) \le f(x_k) - \frac{1}{2L} \lVert g_k \rVert^2$。在图@fig:gdes-descent-lemma中，步长$1/L$到达抛物线@eq:cvxf-descent的最低点，该点位于函数$f$的图象上方。@exr:gdes-lean-step在 Lean 中验证了这一代数推导。

::: figure fig:gdes-descent-lemma {fig=c4-gdes-descent-lemma width=0.8}
在$f(x) = \log(1 + e^x) + \frac{1}{10} x^2$上以$t = 1/L$做一步梯度下降，其中$L = 0.45$。抛物线$u$是@eq:cvxf-descent在$x_k = 3$处的上界。其最小点为$x_{k+1} = x_k - f'(x_k)/L \approx -0.450$，此处$u$的值为$f(x_k) - f'(x_k)^2/(2L) \approx 1.270$。值$f(x_{k+1}) \approx 0.514$更低。
:::

## 步长固定的算法

::: algorithm alg:gdes-fixed (固定步长的梯度下降法) {lean="none: the routine works with floating point numbers, and Mathlib has no specification for its output"}
输入：$f$及其梯度、起点$x_0$、步长$t > 0$和步数$n$。
1. 令$x = x_0$，$g = \nabla f(x)$；记录$f(x)$和$\lVert g \rVert$
2. 对$k = 0, 1, \dots, n - 1$：
3. | 令$x = x - t g$，$g = \nabla f(x)$
4. | 记录 $f(x)$ 和 $\lVert g \rVert$
5. 返回 $x$ 和记录
:::

函数`Fixed`在`examples/C4/gradient/`中遵循该算法。其循环体是

```go file=examples/C4/gradient/gradient.go region=fixed
for i := range x {
    x[i] -= t * g[i] // x_{k+1} = x_k − t ∇f(x_k)
}
g = p.Grad(x)
```

实际中，当$\lVert g \rVert$很小时（@sec:gdes-practice），循环停止。

## 山谷上的方法

山谷@eq:gdes-valley，即$f(x, y) = \frac12 (x^2 + \kappa y^2)$，其中$\kappa \ge 1$，有$\mu = 1$、$L = \kappa$和$f^* = 0$（@prop:cvxf-hessian-bounds）。步长为$t$时，映射为
$$ (x, y) \mapsto \big( (1 - t) x, \, (1 - \kappa t) y \big) . $$ {#eq:gdes-valley-step}
陡峭方向需要$\lvert 1 - \kappa t \rvert \le 1$，即$t \le 2/L$。于是平坦方向的因子$1 - t$至少为$1 - 2/\kappa$，当$\kappa$很大时接近 1。

图@fig:gdes-step-sizes展示了从$(10, 1)$出发在$\kappa = 10$上的四个固定步长迭代。当$t = 1/L = 0.1$时，第一步消去$y$，此后$x_k = 10 \cdot 0.9^k$，所以
$$ f(x_k, y_k) = 50 \cdot 0.81^k \qquad (k \ge 1) . $$
该值在$k = 52$时首次低于$10^{-3}$。对从$(1, 1)$出发的$\kappa = 100$，取$t = 1/100$，$f = \frac12 \cdot 0.99^{2k}$在$k = 653$时首次低于$10^{-6}$。测试`TestFixedKappa10`和`TestFixedKappa100`检验这两个计数。

::: figure fig:gdes-step-sizes {fig=c4-gdes-step-sizes width=1.0}
在$f(x, y) = \frac12 (x^2 + 10 y^2)$上从$(10, 1)$出发做四步固定步长梯度下降；此处$L = 10$。每幅图显示$x_0, \dots, x_{12}$及水平集$f = 55$、$20$、$5$和$1$。(a)$t = 0.5/L$：因子为$0.95$和$0.5$。(b)$t = 1/L$：一步后$y$消失。(c)$t = 2/L$：$y$在$1$和$-1$之间来回跳动，而$f(x_k)$趋于$5$。(d)$t = 2.1/L$：因子$-1.1$使$y$增长，方法发散。200 步后，$f$在 (a) 中小于$10^{-3}$，在 (b) 中小于$10^{-8}$，在 (c) 中按浮点精度等于$5$，在 (d) 中大于$10^3$（`TestStepSizes`）。
:::

步长$2/L$使$x$比步长$1/L$移动得更快，但它从不消去$y$。最佳固定步长在两个因子之间取得平衡；@sec:gdes-strong给出它，即$2/(\mu + L) = 2/11$。用精确步长时，路径呈锯齿形（@fig:gdes-opening）。

## 什么是速率

收敛速率对某一类函数中经过$k$步后的误差给出上界，该上界是$k$的函数。误差可以是间隙$f(x_k) - f^*$、距离$\lVert x_k - x^* \rVert$和范数$\lVert \nabla f(x_k) \rVert$。在$t = 1/L$的山谷中，间隙为$f(x_k) - f^* = c q^k$，其中$q = (1 - 1/\kappa)^2$，因此
$$ \log_{10} \big( f(x_k) - f^* \big) = \log_{10} c + k \log_{10} q . $$
相对于$k$，这是一条斜率为$\log_{10} q < 0$的直线：每前进一步，获得相同数量的数字位。这就是N1意义下的线性收敛，对强凸函数的情形已在@sec:gdes-strong中给出证明。对于凸函数，差距可以像$1/k$那样下降，在$\log k$的图像上是一条直线（@sec:gdes-convex）。

::: check chk:gdes-descent
设$f(x, y) = x^2 + 2y^2$。$d = (1, -1)$在点$(1, 1)$处是下降方向吗？$f$的常数$L$是多少？对于哪些固定步长$t$，@prop:gdes-one-step能保证$f$在$(1, 1)$处下降，哪个$t$给出的保证最好？
:::
