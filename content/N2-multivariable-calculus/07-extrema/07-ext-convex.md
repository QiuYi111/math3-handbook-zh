---
title: 凸函数与梯度下降
---

一般来说，临界点可能是极小值、极大值或鞍点，局部极小值未必是全局极小值。有一类函数没有这些问题：凸函数，其图像位于每条弦的下方，如图N1（@def:convex-function）所示。

## 在$\mathbb{R}^n$上的凸函数

回顾第二章的内容，一个集合$C \subseteq \mathbb{R}^n$是凸集，当且仅当它包含其中任意两点之间的线段（@sec:top-connected）。

::: definition def:convex-function-rn (在$\mathbb{R}^n$上的凸函数)
设$C \subseteq \mathbb{R}^n$为凸集。当函数$f \colon C \to \mathbb{R}$是**凸函数**时，
$$ f\big((1 - t)\mathbf{x} + t\mathbf{y}\big) \le (1 - t) f(\mathbf{x}) + t f(\mathbf{y}) $$ {#eq:ext-convex}
对所有$\mathbf{x}, \mathbf{y} \in C$和所有$t \in [0, 1]$成立。当不等式对$\mathbf{x} \ne \mathbf{y}$和$0 < t < 1$严格成立时，它是**严格凸**的。
:::

::: lean def:convex-function-rn
:::

点$(1 - t)\mathbf{x} + t\mathbf{y}$沿从$\mathbf{x}$到$\mathbf{y}$的线段移动，而@eq:ext-convex的右端沿图像的弦移动。所以$f$是凸的，当且仅当在$C$内每条线段上，一元函数$\varphi(t) = f\big(\mathbf{x} + t(\mathbf{y} - \mathbf{x})\big)$在N1的意义下是凸的。@fig:ext-convex-bowl显示了一条弦和一个限制。

::: figure fig:ext-convex-bowl {fig=n2-convex-bowl width=0.95}
凸函数$f(x, y) = \tfrac12 x^2 + \tfrac14 xy + y^2$。（a）图像，其中有$P = (-0.9, -0.5)$到$Q = (0.8, 0.7)$线段上方的曲线，以及连接其两端的弦，该弦位于曲线上方。（b）$0 \le t \le 1$时的限制$\varphi(t) = f\big(P + t(Q - P)\big)$：一条位于其弦下方的凸抛物线。
:::

线性函数是凸函数，在@eq:ext-convex中取等号。范数是凸函数，因为由三角不等式有$\lVert (1 - t)\mathbf{x} + t\mathbf{y} \rVert \le (1 - t)\lVert \mathbf{x} \rVert + t \lVert \mathbf{y} \rVert$。对可微函数，有两种判别方法：一种用梯度，一种用Hessian矩阵。

::: proposition prop:ext-convex-tangent (切平面位于函数图像下方)
设$C \subseteq \mathbb{R}^n$为开凸集，且$f \colon C \to \mathbb{R}$可微。则$f$是凸函数，当且仅当
$$ f(\mathbf{y}) \ge f(\mathbf{x}) + \nabla f(\mathbf{x}) \cdot (\mathbf{y} - \mathbf{x}) \qquad \text{for all } \mathbf{x}, \mathbf{y} \in C . $$ {#eq:ext-tangent-below}
:::

::: proof
设$f$为凸函数，且设$\mathbf{x}, \mathbf{y} \in C$。由于$C$是开集且为凸集，满足$\mathbf{x} + t(\mathbf{y} - \mathbf{x}) \in C$的$t$的集合是一个包含$[0, 1]$的开区间$I$。在$I$上，函数$\varphi(t) = f\big(\mathbf{x} + t(\mathbf{y} - \mathbf{x})\big)$是凸函数，且由链式法则（@eq:chain-along-curve）可知其可导，导数为$\varphi'(0) = \nabla f(\mathbf{x}) \cdot (\mathbf{y} - \mathbf{x})$。@prop:convex-second-derivative的第3部分给出$\varphi(1) \ge \varphi(0) + \varphi'(0)$，即@eq:ext-tangent-below。

反之，设@eq:ext-tangent-below成立，且$\mathbf{z} = (1 - t)\mathbf{x} + t\mathbf{y}$满足$t \in [0, 1]$。在$\mathbf{z}$处应用@eq:ext-tangent-below，一次朝向$\mathbf{x}$，一次朝向$\mathbf{y}$：
$$ f(\mathbf{x}) \ge f(\mathbf{z}) + \nabla f(\mathbf{z}) \cdot (\mathbf{x} - \mathbf{z}), \qquad f(\mathbf{y}) \ge f(\mathbf{z}) + \nabla f(\mathbf{z}) \cdot (\mathbf{y} - \mathbf{z}) . $$
将第一个式子乘以$1 - t$，第二个式子乘以$t$，然后相加。由于$(1 - t)(\mathbf{x} - \mathbf{z}) + t(\mathbf{y} - \mathbf{z}) = \mathbf{0}$，结果是$(1 - t) f(\mathbf{x}) + t f(\mathbf{y}) \ge f(\mathbf{z})$。
:::

::: lean prop:ext-convex-tangent
:::

::: proposition prop:ext-convex-hessian (凸性与海森矩阵) {lean="none: the proof needs Taylor's formula of order two in R^n, which this library has not stated yet"}
设$C \subseteq \mathbb{R}^n$为开凸集，且$f \colon C \to \mathbb{R}$是$C^2$类函数。

1. 函数$f$是凸函数当且仅当$H_f(\mathbf{x})$对每个$\mathbf{x} \in C$为半正定。
2. 若$H_f(\mathbf{x})$对每个$\mathbf{x} \in C$为正定，则$f$是严格凸的。
:::

::: proof
设$H_f$在$C$上为半正定的，且设$\mathbf{x}, \mathbf{y} \in C$。线段$[\mathbf{x}, \mathbf{y}]$位于$C$内。泰勒公式带拉格朗日余项（@eq:hder-taylor-lagrange）给出线段上的一个点$\mathbf{c}$，使得
$$ f(\mathbf{y}) = f(\mathbf{x}) + \nabla f(\mathbf{x}) \cdot (\mathbf{y} - \mathbf{x}) + \tfrac12 (\mathbf{y} - \mathbf{x})^{\mathsf T} H_f(\mathbf{c}) (\mathbf{y} - \mathbf{x}) . $$
最后一项是$\ge 0$，所以@eq:ext-tangent-below成立，且$f$由@prop:ext-convex-tangent可知是凸函数。

反之，设$f$为凸函数，设$\mathbf{x} \in C$和$\mathbf{h} \in \mathbb{R}^n$。在与0相邻的某个小开区间上，函数$\varphi(t) = f(\mathbf{x} + t\mathbf{h})$是凸函数且二阶可微。由@prop:convex-second-derivative的第2部分得$\varphi''(0) \ge 0$，再由@eq:hder-second-along-segment得$\varphi''(0) = \mathbf{h}^{\mathsf T} H_f(\mathbf{x}) \mathbf{h}$。这证明了第1部分。

为证第2部分，设$\mathbf{x} \ne \mathbf{y}$，设$0 < t < 1$和$\mathbf{z} = (1 - t)\mathbf{x} + t\mathbf{y}$。则$\mathbf{x} \ne \mathbf{z}$，且从$\mathbf{z}$到$\mathbf{x}$的上述泰勒公式的最后一项为正。所以$f(\mathbf{x}) > f(\mathbf{z}) + \nabla f(\mathbf{z}) \cdot (\mathbf{x} - \mathbf{z})$，对$\mathbf{y}$同理。现取@prop:ext-convex-tangent的证明中的加权和，便得$(1 - t) f(\mathbf{x}) + t f(\mathbf{y}) > f(\mathbf{z})$。
:::

第2部分的逆命题不成立：$x^4 + y^4$是严格凸函数，但其Hessian矩阵在原点处为零。

::: example ex:ext-convex-examples (一些凸函数)
1. 二次函数$f(\mathbf{x}) = \tfrac12 \mathbf{x}^{\mathsf T} A \mathbf{x} - \mathbf{b}^{\mathsf T}\mathbf{x}$的对称矩阵为$A$，有$H_f = A$。若$A$半正定，它是凸函数；若$A$正定，它是严格凸函数。@fig:ext-convex-bowl中的函数有$A = \begin{bmatrix} 1 & 1/4 \\ 1/4 & 2 \end{bmatrix}$，其中$D = 2 - \tfrac{1}{16} > 0$。
2. $E(\mathbf{x}) = \lVert A\mathbf{x} - \mathbf{b} \rVert^2$的平方误差@sec:ext-least-squares具有$H_E = 2A^{\mathsf T}A$，是半正定的。因此$E$是凸的。
3. 函数$e^{x + y}$具有$H = e^{x + y} \begin{bmatrix} 1 & 1 \\ 1 & 1 \end{bmatrix}$，它是半正定的。因此它是凸的，但不是严格凸的：它在每条直线$x + y = s$上都是常数。
:::

## 凸函数的临界点

对于凸函数，费马的局部检验可找到全局最小值。

::: theorem thm:convex-critical-global (凸函数的临界点是全局最小值。)
设$C \subseteq \mathbb{R}^n$为开且凸集，设$f \colon C \to \mathbb{R}$为凸且可微，设$\mathbf{a} \in C$为$f$的临界点。则$f(\mathbf{a}) \le f(\mathbf{x})$对所有$\mathbf{x} \in C$成立。若$f$是严格凸的，则$\mathbf{a}$是$f$取该值的唯一点。
:::

::: proof
由@prop:ext-convex-tangent与$\nabla f(\mathbf{a}) = \mathbf{0}$，得$f(\mathbf{x}) \ge f(\mathbf{a}) + \mathbf{0} \cdot (\mathbf{x} - \mathbf{a}) = f(\mathbf{a})$对所有$\mathbf{x} \in C$成立。设$f$为严格凸函数，且存在$f(\mathbf{b}) = f(\mathbf{a})$满足$\mathbf{b} \ne \mathbf{a}$。中点$\mathbf{m} = \tfrac12 (\mathbf{a} + \mathbf{b})$位于$C$内，且$f(\mathbf{m}) < \tfrac12 f(\mathbf{a}) + \tfrac12 f(\mathbf{b}) = f(\mathbf{a})$。这与第一部分矛盾。
:::

::: lean thm:convex-critical-global
:::

对于一个凸可微函数，每个方程$\nabla f = \mathbf{0}$的解都是全局最小点，且不需要二阶导数。方程@ex:ext-three-variables的最小值以及方程@prop:least-squares-minimum的最小二乘解是例子。对于形如@ex:ext-convex-examples的二次函数，当$A$为正定矩阵时，$\nabla f(\mathbf{x}) = A\mathbf{x} - \mathbf{b}$，其唯一的最小点是$A^{-1}\mathbf{b}$。

## 梯度下降

当系统$\nabla f = \mathbf{0}$过于复杂或过大而无法求解时，我们沿梯度下降方向前进。由@thm:gradient-steepest可知，$-\nabla f(\mathbf{x})$指向函数$f$下降最快的方向。因此，我们沿着该方向迈出与$\lVert \nabla f(\mathbf{x}) \rVert$成比例的步长，并重复这一过程：
$$ \mathbf{x}_{k+1} = \mathbf{x}_k - t_k \nabla f(\mathbf{x}_k) , \qquad k = 0, 1, 2, \dots $$ {#eq:ext-descent-step}
这就是**梯度下降法**。数$t_k > 0$是步长。如果$t_k$太小，下降会很慢。如果太大，可能会越过山谷，爬到对面山坡。一个稳妥的规则是：先试步长$t_0$，不断将其减半，直到$f$充分下降。这就是Armijo回溯规则。

::: algorithm alg:gradient-descent (带有回退的梯度下降法)
1. 给定$f$，其梯度，一个起始点$\mathbf{x}_0$，一个试探步长$t_0 > 0$，一个常数$c \in (0, 1)$和一个容差$\varepsilon > 0$
2. 设 $\mathbf{x} = \mathbf{x}_0$
3. 重复
4. | 计算$\mathbf{g} = \nabla f(\mathbf{x})$；如果$\lVert \mathbf{g} \rVert \le \varepsilon$，则返回$\mathbf{x}$
5. | 设$t = t_0$
6. | 当$f(\mathbf{x} - t\mathbf{g}) > f(\mathbf{x}) - c \, t \lVert \mathbf{g} \rVert^2$时，设$t = t/2$
7. | 设$\mathbf{x} = \mathbf{x} - t\mathbf{g}$
:::

固定步长$t$时，省略第5步和第6步。第6步的循环会结束。由链式法则，函数$\psi(t) = f(\mathbf{x} - t\mathbf{g})$满足$\psi'(0) = -\lVert \mathbf{g} \rVert^2$，因此$\psi(t) = f(\mathbf{x}) - t \lVert \mathbf{g} \rVert^2 + o(t)$。由于$c < 1$，对所有较小的$t > 0$，其值小于$f(\mathbf{x}) - ct\lVert \mathbf{g} \rVert^2$。于是每一步至少使$f$降低$ct\lVert \mathbf{g} \rVert^2$。较小的$c$，例如$10^{-4}$，能接受几乎所有使$f$下降的步。

两个Go函数实现了该算法。函数`Fixed`以固定步长$t$走$n$步：

```go file=examples/N2/graddescent/graddescent.go region=fixed
x := append([]float64(nil), x0...)
path := [][]float64{x}
for k := 0; k < n; k++ {
    x = step(x, grad(x), t) // x <- x - t grad f(x)
    path = append(path, x)
}
return path
```

函数`Backtracking`依步骤6的规则选择每一步。

```go file=examples/N2/graddescent/graddescent.go region=backtracking
x := append([]float64(nil), x0...)
path := [][]float64{x}
for k := 0; k < maxIter; k++ {
    g := grad(x)
    gg := dot(g, g)
    if math.Sqrt(gg) <= tol {
        break // the gradient is small: stop
    }
    fx, t := f(x), t0
    y := step(x, g, t)
    for f(y) > fx-c*t*gg {
        t /= 2 // not enough decrease: halve the step
        y = step(x, g, t)
    }
    x = y
    path = append(path, x)
}
return path
```

## 二次函数上的梯度下降

在二次函数上，我们可以精确地遵循每一步。设$f(\mathbf{x}) = \tfrac12 \mathbf{x}^{\mathsf T} A \mathbf{x}$，其中$A$为正定矩阵，其特征值为$0 < \lambda_{\min} \le \dots \le \lambda_{\max}$，并具有由特征向量构成的正交基。最小点为$\mathbf{0}$。由于$\nabla f(\mathbf{x}) = A\mathbf{x}$，采用固定步长$t$可得
$$ \mathbf{x}_{k+1} = (I - tA)\mathbf{x}_k . $$
在特征向量构成的基底下，沿具有特征值$\lambda$的特征向量方向的坐标，在每一步都会乘以$1 - t\lambda$。因此，从任意起点出发，经过$\mathbf{x}_k \to \mathbf{0}$恰好当每个特征值满足$|1 - t\lambda| < 1$时成立，即
$$ 0 < t < \frac{2}{\lambda_{\max}} . $$ {#eq:ext-descent-stable}
最慢的坐标每次缩小到原来的$\max\big(|1 - t\lambda_{\min}|, |1 - t\lambda_{\max}|\big)$倍。该因子在$1 - t\lambda_{\min} = t\lambda_{\max} - 1$时最小，即$t = 2/(\lambda_{\min} + \lambda_{\max})$，此时它为
$$ \frac{\lambda_{\max} - \lambda_{\min}}{\lambda_{\max} + \lambda_{\min}} = \frac{\kappa - 1}{\kappa + 1}, \qquad \kappa = \frac{\lambda_{\max}}{\lambda_{\min}} . $$ {#eq:ext-descent-rate}
当比值$\kappa$很大时，等高线是细长的椭圆，该因子接近于1。此时梯度下降速度很慢。

::: example ex:ext-descent-valley (一条狭窄的山谷)
设 $f(x, y) = \tfrac12 (x^2 + 10y^2)$，因此 $A = \operatorname{diag}(1, 10)$ 和 $\kappa = 10$。最佳固定步长为 $t = 2/11$，因子为 $9/11$。由 $(4, 1)$，第一步得到
$$ \mathbf{x}_1 = \big( (1 - \tfrac{2}{11}) \cdot 4, \ (1 - \tfrac{20}{11}) \cdot 1 \big) = \big( \tfrac{36}{11}, -\tfrac{9}{11} \big) . $$
两个坐标在每一步都乘以$\pm \tfrac{9}{11}$，因此$\lVert \mathbf{x}_k \rVert = (9/11)^k \lVert \mathbf{x}_0 \rVert$。$y$的符号每一步都改变，路径在山谷中来回折返，如@fig:ext-gradient-descent-path所示。要到达$\lVert \mathbf{x}_k \rVert \le 10^{-6} \lVert \mathbf{x}_0 \rVert$需满足$k \ge 6 \ln 10 / \ln(11/9) \approx 68.9$，即69步。Go测试检查这一步数。取$t = 0.21$时，它高于@eq:ext-descent-stable中的界限$2/10$，$y$对应的因子为$1 - 2.1 = -1.1$，且$|y_{50}| = 1.1^{50} \approx 117$：迭代发散。
:::

::: figure fig:ext-gradient-descent-path {fig=n2-gradient-descent-path width=0.95}
两个山谷中的梯度下降。(a) 山谷$\tfrac12(x^2 + 10y^2)$以固定步长$t = 2/11$从$(4, 1)$出发：每一步都越过山谷，到最小点的距离缩小到原来的$9/11$倍。(b) 罗森布罗克函数$100(y - x^2)^2 + (1 - x)^2$从$(-1.2, 1)$出发采用回溯法：路径沿虚线抛物线$y = x^2$下降进入弯曲的山谷，然后沿它慢慢移向最小点$(1, 1)$。
:::

::: example ex:ext-rosenbrock (罗森布罗克函数)
罗森布罗克函数$f(x, y) = 100(y - x^2)^2 + (1 - x)^2$是标准测试函数。它恒不小于0，且仅在$(1, 1)$处为0，因此最小值就在该点。最小点位于沿抛物线$y = x^2$的狭长弯曲山谷底部。在$(1, 1)$处的Hessian矩阵为
$$ H = \begin{bmatrix} 802 & -400 \\ -400 & 200 \end{bmatrix}, \qquad \det H = 400, \qquad \operatorname{tr} H = 1002 , $$
具有特征值约$1001.6$和$0.40$，因此$\kappa \approx 2500$。因子@eq:ext-descent-rate则约为$0.9992$。在Go测试中，从$(-1.2, 1)$出发，利用$t_0 = 0.01$和$c = 10^{-4}$进行回溯，需要约6400步才能使$\lVert \nabla f \rVert$低于$10^{-4}$。它最终接近$(1, 1)$，且$f$在每一步都下降，如@fig:ext-gradient-descent-path所示。第八章介绍牛顿法，该方法使用Hessian矩阵，并能在几步内解决此类问题。
:::

::: check chk:ext-convex
1. $f(x, y) = x^2 + xy + y^2 - 3y$是凸的吗？据此判断@chk:ext-critical的临界点$(-1, 2)$是什么类型的点。
2. 对于$f(x, y) = \tfrac12(x^2 + 4y^2)$，哪些固定的步长$t$能使梯度下降法从任意初始点收敛？
:::
