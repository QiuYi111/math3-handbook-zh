---
title: 不等式约束
---

许多问题允许的区域不只是它的边界：例如预算不超过$c$时的最大收入，或封闭平板上的最高温度。取区域$D = \{\mathbf{x} \in U : g(\mathbf{x}) \le c\}$。$f$在$D$上的极值点，要么是内部点，满足$g < c$，此时可以应用第7章的方法，且$\nabla f = \mathbf{0}$；要么是边界点$g = c$，此时可以应用拉格朗日定理。在边界点处，乘子也有符号。

::: proposition prop:lag-boundary-sign (乘数的符号)
设 $f$ 和 $g$ 在 $\mathbb{R}^n$ 的一个开集 $U$ 上属于类 $C^1$，且设 $D = \{\mathbf{x} \in U : g(\mathbf{x}) \le c\}$。若 $f$ 在 $D$ 上于点 $\mathbf{a}$ 处有局部极大值，且满足 $g(\mathbf{a}) = c$ 和 $\nabla g(\mathbf{a}) \ne \mathbf{0}$，则有 $\nabla f(\mathbf{a}) = \lambda \nabla g(\mathbf{a})$ 且满足 $\lambda \ge 0$。在 $D$ 上的局部极小值处，结论同样成立，即满足 $\lambda \le 0$。
:::

::: proof
$D$上的局部极大值也是较小集合$\{g = c\}$上的局部极大值，因此由@thm:lagrange-one-constraint得到数$\lambda$。假设$\lambda < 0$，从$\mathbf{a}$沿$-\nabla g(\mathbf{a})$进入区域：设$\mathbf{x}(t) = \mathbf{a} - t \nabla g(\mathbf{a})$、$\psi(t) = g(\mathbf{x}(t))$和$\varphi(t) = f(\mathbf{x}(t))$。由链式法则，
$$ \psi'(0) = -\lVert \nabla g(\mathbf{a}) \rVert^2 < 0 , \qquad \varphi'(0) = -\nabla f(\mathbf{a}) \cdot \nabla g(\mathbf{a}) = -\lambda \lVert \nabla g(\mathbf{a}) \rVert^2 > 0 . $$
在0处导数为负的函数，当$t > 0$很小且为正时，其值小于该点的值；导数为正则更大。因此，当$t > 0$很小时，$g(\mathbf{x}(t)) < c$，所以$\mathbf{x}(t)$在$D$内，且$f(\mathbf{x}(t)) > f(\mathbf{a})$。这在$D$上的局部极大值处不成立，所以$\lambda \ge 0$。对于极小值，改用$-f$。
:::

::: lean prop:lag-boundary-sign
:::

这个符号有直观含义。梯度$\nabla g$指向区域外，因为$g$沿其方向增大。在边界上的最大值点，$f$不能向区域内增大，因此$\nabla f$也必须指向区域外，或者为零。

对于一个紧致区域，该方法变为：

1. 求内部满足$g < c$的$f$的临界点。
2. 求边界上满足$\nabla g = \mathbf{0}$的点。
3. 在边界上解拉格朗日方程，并保留每个解对应的$\lambda$的符号。
4. 比较各点的值。用$\lambda$的符号检验结果：边界上的极大值必须有$\lambda \ge 0$，边界上的极小值必须有$\lambda \le 0$。

::: example ex:lag-disc (定义在圆盘上的函数)
在闭单位圆盘$x^2 + y^2 \le 1$上求$f(x, y) = x^2 + 2y^2 - x$的极值。

内部只有$\nabla f = (2x - 1, 4y) = \mathbf{0}$在$(\tfrac12, 0)$处成立，此时$f = -\tfrac14$。边界是圆，其上$\nabla g = (2x, 2y) \ne \mathbf{0}$。边界上的方程为
$$ 2x - 1 = 2\lambda x , \qquad 4y = 2\lambda y , \qquad x^2 + y^2 = 1 . $$
第二个给出$y = 0$或$\lambda = 2$。

- 若$y = 0$，则$x = \pm 1$。在$(1, 0)$处，第一个方程给出$\lambda = \tfrac12$，且$f = 0$。在$(-1, 0)$处，它给出$\lambda = \tfrac32$，且$f = 2$。
- 若$\lambda = 2$，则$2x - 1 = 4x$，所以$x = -\tfrac12$，其中$y = \pm \sqrt3/2$，此时$f = \tfrac14 + \tfrac32 + \tfrac12 = \tfrac94$。

所以最大值是$\tfrac94$，在$(-\tfrac12, \pm\sqrt3/2)$处取得，此时$\lambda = 2 \ge 0$，符合命题的要求。最小值是$-\tfrac14$，在内部点$(\tfrac12, 0)$处取得。边界点$(1, 0)$满足方程，但$\lambda = \tfrac12 > 0$，因此它不可能是圆盘上的极小值点：从该点向圆盘内部移动时，$f$减小。@fig:lag-disc画出了等值线。
:::

::: figure fig:lag-disc {fig=n2-lagrange-disc width=0.5}
$f(x, y) = x^2 + 2y^2 - x$的等值线与单位圆。圆盘上的最小值$-\tfrac14$在内部点$(\tfrac12, 0)$处取得。等值线$f = \tfrac94$在$f$取最大值的两个点处从外侧与圆相切。等值线$f = 0$在$(1, 0)$处从内侧与圆相切，此时乘子为正。
:::

## 几个不等式

规划问题和经济问题有许多约束$g_1 \le c_1, \dots, g_m \le c_m$。在区域内给定的点$\mathbf{a}$处，若$g_i(\mathbf{a}) = c_i$，则该约束是起作用的；若$g_i(\mathbf{a}) < c_i$，则该约束不起作用。在$\mathbf{a}$附近，不起作用的约束对点的限制没有任何作用。

::: remark rem:lag-kkt (Karush、Kuhn 和 Tucker 条件)
设$f$在区域$g_i \le c_i$（其中$i = 1, \dots, m$）上的点$\mathbf{a}$处取得局部极大值，且$\mathbf{a}$处起作用约束的梯度线性无关。则存在数$\lambda_1, \dots, \lambda_m$，使得
$$ \nabla f(\mathbf{a}) = \sum_{i=1}^{m} \lambda_i \nabla g_i(\mathbf{a}) , \qquad \lambda_i \ge 0 , \qquad \lambda_i \big( g_i(\mathbf{a}) - c_i \big) = 0 . $$
最后一个条件说明，对每个不起作用的约束都有$\lambda_i = 0$。这就是**Karush-Kuhn-Tucker 条件**。威廉·卡鲁什在1939年的硕士论文中写下了这些条件 [@karush1939]，哈罗德·库恩和阿尔伯特·塔克在1951年又重新得到了它们 [@kuhn1951]。有了独立性条件，证明可将@thm:lagrange-several-constraints用于起作用约束，并逐一使用@prop:lag-boundary-sign中对单个起作用约束的论证。更弱的条件需要用到关于线性不等式组的结论，属于 C4 卷《优化》。
:::

::: check chk:lag-inequality
1. 求$f(x, y) = xy$在闭圆盘$x^2 + y^2 \le 2$上的极值。哪个内部点是候选点？它是哪种类型的点？
2. 在(1)的极大值点处，检验乘子的符号。
:::
