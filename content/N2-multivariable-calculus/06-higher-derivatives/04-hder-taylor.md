---
title: 二阶泰勒公式
---

导数给出了$f(\mathbf{a} + \mathbf{h})$的最佳仿射近似$f(\mathbf{a}) + \nabla f(\mathbf{a}) \cdot \mathbf{h}$。下一步加入二次项。该方法来自@sec:chain-mvt：将$f$限制在从$\mathbf{a}$到$\mathbf{a} + \mathbf{h}$的线段上，并对所得的一元函数应用 N1 的泰勒定理。@fig:hder-taylor-segment以单个函数为例展示了这一思路。

::: figure fig:hder-taylor-segment {fig=n2-taylor-segment width=0.95}
沿线段的泰勒公式，对于$f(x, y) = e^x \cos y$、$\mathbf{a} = (0, 0)$和$\mathbf{h} = (1, 0.8)$。 (a) $f$的等高线以及从$\mathbf{a}$到$\mathbf{a} + \mathbf{h}$的线段。 (b) 函数$\varphi(t) = f(\mathbf{a} + t\mathbf{h})$在$[0, 1]$上的定义及其泰勒多项式$\varphi(0) + \varphi'(0) t + \tfrac12 \varphi''(0) t^2 = 1 + t + 0.18 \, t^2$。
:::

设$f$在开集$U$上属于$C^2$类，且线段$[\mathbf{a}, \mathbf{a} + \mathbf{h}]$位于$U$内。由于$U$是开集，该函数
$$ \varphi(t) = f(\mathbf{a} + t\mathbf{h}) $$
在包含$[0, 1]$的开区间上有定义。沿曲线（@eq:chain-along-curve）应用链式法则，速度为$\mathbf{h}$，得
$$ \varphi'(t) = \nabla f(\mathbf{a} + t\mathbf{h}) \cdot \mathbf{h} = \sum_{i=1}^{n} h_i \, \partial_i f(\mathbf{a} + t\mathbf{h}) . $$
每一项沿该线段仍是$C^1$类函数，同样的法则给出
$$ \varphi''(t) = \sum_{i=1}^{n} h_i \sum_{j=1}^{n} h_j \, \partial_j \partial_i f(\mathbf{a} + t\mathbf{h}) = \mathbf{h}^{\mathsf T} H_f(\mathbf{a} + t\mathbf{h}) \, \mathbf{h} . $$ {#eq:hder-second-along-segment}
因此，沿一条直线的二阶导数是对称矩阵 Blackwell 的二次型在该直线方向上的取值。这次不翻译英文原文。@fig:hder-taylor-segment以单个函数和一条线段为例展示了$\varphi$。

::: theorem thm:taylor-second-order-rn (二阶泰勒公式) {lean="none: Mathlib has Taylor's formula with an integral remainder, but not the form with a point c on the segment for a function of several variables"}
设$U \subseteq \mathbb{R}^n$为开集，$f \colon U \to \mathbb{R}$属于$C^2$类，且$\mathbf{a}, \mathbf{a} + \mathbf{h} \in U$满足$[\mathbf{a}, \mathbf{a} + \mathbf{h}] \subseteq U$。

1. 线段$[\mathbf{a}, \mathbf{a} + \mathbf{h}]$上有一点$\mathbf{c}$，且
$$ f(\mathbf{a} + \mathbf{h}) = f(\mathbf{a}) + \nabla f(\mathbf{a}) \cdot \mathbf{h} + \tfrac12 \, \mathbf{h}^{\mathsf T} H_f(\mathbf{c}) \, \mathbf{h} . $$ {#eq:hder-taylor-lagrange}
2. 当$\mathbf{h} \to \mathbf{0}$时，
$$ f(\mathbf{a} + \mathbf{h}) = f(\mathbf{a}) + \nabla f(\mathbf{a}) \cdot \mathbf{h} + \tfrac12 \, \mathbf{h}^{\mathsf T} H_f(\mathbf{a}) \, \mathbf{h} + o(\lVert \mathbf{h} \rVert^2) . $$ {#eq:hder-taylor-peano}
:::

::: proof
1. 函数$\varphi$在包含$[0, 1]$的开区间上二阶可导。由带拉格朗日余项的泰勒定理（@thm:taylor-lagrange），取$n = 1$，存在$\tau \in (0, 1)$，使得
$$ \varphi(1) = \varphi(0) + \varphi'(0) + \tfrac12 \varphi''(\tau) . $$
这里$\varphi(1) = f(\mathbf{a} + \mathbf{h})$，$\varphi(0) = f(\mathbf{a})$，$\varphi'(0) = \nabla f(\mathbf{a}) \cdot \mathbf{h}$；代入@eq:hder-second-along-segment，得到$\varphi''(\tau) = \mathbf{h}^{\mathsf T} H_f(\mathbf{c}) \mathbf{h}$，其中$\mathbf{c} = \mathbf{a} + \tau\mathbf{h}$。
2. 取$r > 0$，使球$B(\mathbf{a}, r) \subseteq U$包含于其中。当$\lVert \mathbf{h} \rVert < r$时，线段在该球内，而球是凸集，所以第一部分适用。@eq:hder-taylor-peano两边去掉项$o(\lVert \mathbf{h} \rVert^2)$后的差为
$$ R(\mathbf{h}) = \tfrac12 \, \mathbf{h}^{\mathsf T} \big( H_f(\mathbf{c}) - H_f(\mathbf{a}) \big) \mathbf{h} , $$
其中$\mathbf{c}$在线段上。由柯西—施瓦茨不等式和算子范数（@eq:rn-operator-inequality），
$$ |R(\mathbf{h})| \le \tfrac12 \, \lVert H_f(\mathbf{c}) - H_f(\mathbf{a}) \rVert \, \lVert \mathbf{h} \rVert^2 . $$
算子范数不超过弗罗贝尼乌斯范数（@eq:rn-frobenius-bound），即矩阵各元素平方和的平方根。$H_f$的每个元素在$\mathbf{a}$处连续，且$\lVert \mathbf{c} - \mathbf{a} \rVert \le \lVert \mathbf{h} \rVert$。所以当$\mathbf{h} \to \mathbf{0}$时，$\lVert H_f(\mathbf{c}) - H_f(\mathbf{a}) \rVert \to 0$，从而$|R(\mathbf{h})| / \lVert \mathbf{h} \rVert^2 \to 0$。
:::

关于$\mathbf{h}$的二次多项式，
$$ T_2(\mathbf{h}) = f(\mathbf{a}) + \nabla f(\mathbf{a}) \cdot \mathbf{h} + \tfrac12 \, \mathbf{h}^{\mathsf T} H_f(\mathbf{a}) \, \mathbf{h} , $$
是$f$在$\mathbf{a}$处的二阶泰勒多项式。在两个变量的情形下，取$\mathbf{h} = (h, k)$并利用对称性$f_{xy} = f_{yx}$，
$$ T_2(h, k) = f + f_x h + f_y k + \tfrac12 \big( f_{xx} h^2 + 2 f_{xy} hk + f_{yy} k^2 \big) , $$ {#eq:hder-taylor-two-variables}
其中所有导数都在$\mathbf{a}$处取值。

::: example ex:hder-taylor-exp-cos (二次近似)
设$f(x, y) = e^x \cos y$，$\mathbf{a} = (0, 0)$。则在原点处$f = f_x = f_{xx} = 1$，$f_y = f_{xy} = 0$，$f_{yy} = -1$，所以
$$ e^x \cos y \approx T_2(x, y) = 1 + x + \tfrac12 (x^2 - y^2) . $$
在$(0.1, 0.2)$处，函数值为$1.083141$，多项式给出$1.085$。误差$0.0019$与$\lVert \mathbf{h} \rVert^2 = 0.05$相比很小，正如定理第二部分所述。仿射近似$1 + x = 1.1$的误差为$0.017$。@fig:hder-quadratic-approx展示了$f$和$T_2$在原点附近的图像。
:::

::: figure fig:hder-quadratic-approx {fig=n2-quadratic-approx width=0.7}
$f(x, y) = e^x \cos y$（实线）和它在原点的二阶泰勒多项式$1 + x + \tfrac12 (x^2 - y^2)$（虚线）在正方形区域$|x|, |y| \le 1$上的图像。两个曲面在原点二阶相切，在四角处分开。
:::

二次项决定了在满足 $\nabla f(\mathbf{a}) = \mathbf{0}$ 的点附近图像的形状。在那里，$f(\mathbf{a} + \mathbf{h}) - f(\mathbf{a})$ 等于 $\tfrac12 \mathbf{h}^{\mathsf T} H_f(\mathbf{a}) \mathbf{h}$ 加上一个阶数更小的误差。如果二次型对所有 $\mathbf{h} \ne \mathbf{0}$ 为正，图像像一个碗；如果为负，像一个盖；如果既取正值又取负值，像马鞍面。@fig:hder-hessian-shapes 展示了这三种形状。第 7 章把这一图景转化为二阶导数判别法。

::: check chk:hder-taylor
1. 求$f(x, y) = \sin(x + 2y)$在原点处的二阶泰勒多项式。
2. 对于$f(x, y) = x^2 y$，取$\mathbf{a} = (1, 1)$和$\mathbf{h} = (1, 2)$，写出$\varphi(t) = f(\mathbf{a} + t\mathbf{h})$，并检验$t = 0$处的@eq:hder-second-along-segment。
:::
