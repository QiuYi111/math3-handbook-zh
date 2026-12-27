---
title: 拉格朗日定理
---

我们现在证明$\mathbb{R}^n$中一个约束的法则$\nabla f = \lambda \nabla g$。在满足$\nabla g \ne \mathbf{0}$的每个点附近，约束集$g = c$是$n - 1$维曲面，隐函数定理把它写成图像。

::: theorem thm:lagrange-one-constraint (拉格朗日乘数法，一个约束)
设$U$是$\mathbb{R}^n$的一个开集，设$f$和$g$是定义在$U$上的$C^1$类函数，设$c$为一个数，且设$S = \{\mathbf{x} \in U : g(\mathbf{x}) = c\}$。假设$f$在$S$上于$\mathbf{a}$处有局部极值，且$\nabla g(\mathbf{a}) \ne \mathbf{0}$成立。则存在唯一的数$\lambda$使得
$$ \nabla f(\mathbf{a}) = \lambda \, \nabla g(\mathbf{a}) . $$ {#eq:lag-rule}
:::

::: proof
由于$\nabla g(\mathbf{a}) \ne \mathbf{0}$，函数$g$在$\mathbf{a}$处的某些偏导数不为零。将变量编号使得$\partial_n g(\mathbf{a}) \ne 0$，并将$\mathbf{x} = (\mathbf{u}, v)$表示为$\mathbf{u}$在$\mathbb{R}^{n-1}$中、$v$在$\mathbb{R}$中，以及$\mathbf{a} = (\mathbf{b}, a_n)$。

我们用隐函数定理（@thm:implicit-function）。它给出$\mathbb{R}^{n-1}$中包含$\mathbf{b}$的开集$V$，$\mathbb{R}^n$中包含$\mathbf{a}$的开集$W$，以及$C^1$函数$\varphi \colon V \to \mathbb{R}$，满足$\varphi(\mathbf{b}) = a_n$。集合$S \cap W$中的点恰好是满足$\mathbf{u}$、且$(\mathbf{u}, \varphi(\mathbf{u}))$在$V$中的点。由链式法则，在$\mathbf{u} = \mathbf{b}$处对$g(\mathbf{u}, \varphi(\mathbf{u})) = c$关于$u_i$求导：
$$ \partial_i g(\mathbf{a}) + \partial_n g(\mathbf{a}) \, \partial_i \varphi(\mathbf{b}) = 0 , \qquad i = 1, \dots, n - 1 . $$ {#eq:lag-implicit-slope}

令 $h(\mathbf{u}) = f(\mathbf{u}, \varphi(\mathbf{u}))$ 等于 $\mathbf{u}$ 在 $V$ 中。在 $S$ 上取 $f$ 的一个局部最大值；最小值与 $-f$ 相同。对于接近 $\mathbf{b}$ 的 $\mathbf{u}$，点 $(\mathbf{u}, \varphi(\mathbf{u}))$ 位于 $S$ 内且接近 $\mathbf{a}$，因为 $\varphi$ 是连续的。因此，$h(\mathbf{u}) \le f(\mathbf{a}) = h(\mathbf{b})$ 接近 $\mathbf{b}$：函数 $h$ 在开集 $V$ 的点 $\mathbf{b}$ 处有局部最大值。根据费马法则（@thm:fermat-rn），在点 $\mathbf{b}$ 处所有偏导数均为零，且由链式法则
$$ \partial_i f(\mathbf{a}) + \partial_n f(\mathbf{a}) \, \partial_i \varphi(\mathbf{b}) = 0 , \qquad i = 1, \dots, n - 1 . $$

令$\lambda = \partial_n f(\mathbf{a}) / \partial_n g(\mathbf{a})$。则$\partial_n f(\mathbf{a}) = \lambda \, \partial_n g(\mathbf{a})$。对$i < n$，上面的最后一行式子和@eq:lag-implicit-slope给出
$$ \partial_i f(\mathbf{a}) = -\partial_n f(\mathbf{a}) \, \partial_i \varphi(\mathbf{b}) = -\lambda \, \partial_n g(\mathbf{a}) \, \partial_i \varphi(\mathbf{b}) = \lambda \, \partial_i g(\mathbf{a}) . $$
所以 $\nabla f(\mathbf{a}) = \lambda \nabla g(\mathbf{a})$。数 $\lambda$是唯一的，因为 $\nabla g(\mathbf{a}) \ne \mathbf{0}$。
:::

::: lean thm:lagrange-one-constraint
:::

::: definition def:lagrange-multiplier (拉格朗日乘数与拉格朗日函数)
$\lambda$的@eq:lag-rule是$\mathbf{a}$的**拉格朗日乘数**。$f$与约束$g = c$的**拉格朗日函数**是
$$ L(\mathbf{x}, \lambda) = f(\mathbf{x}) - \lambda \big( g(\mathbf{x}) - c \big) , $$
一个关于$n + 1$个变量$(\mathbf{x}, \lambda)$的函数。
:::

::: lean def:lagrange-multiplier
:::

$L$对$x_1, \dots, x_n$的偏导数是$\nabla f - \lambda \nabla g$的坐标，对$\lambda$的偏导数是$c - g(\mathbf{x})$。因此，$L$的临界点恰好是$n + 1$方程的解。
$$ \nabla f(\mathbf{x}) = \lambda \, \nabla g(\mathbf{x}) , \qquad g(\mathbf{x}) = c . $$ {#eq:lag-system}
该定理将带约束的问题，转化为在无约束条件下寻找临界点，代价是多了一个未知数。

## 方法

该定理给出每个极值点必须满足的条件，而非证明某点是极值点。求$f$在$S$上的最大值和最小值：

1. 证明极值存在。如果$S$是闭集且有界，则它是紧集。由@thm:extreme-value-rn可知，$f$在$S$上必有最大值和最小值。
2. 求$S$上满足$\nabla g = \mathbf{0}$的点。定理对这类点没有说明，因此把它们留在列表中。
3. 解方程组@eq:lag-system。它的解是其他候选点。
4. 计算所有候选点处的$f$。其中最大的是最大值，最小的是最小值。

::: example ex:lag-circle (圆上的乘积)
取$f(x, y) = xy$和$g(x, y) = x^2 + y^2 = 2$。圆是紧集，因此$f$在其上必有最大值和最小值。梯度$\nabla g = (2x, 2y)$仅在原点为零，而原点不在圆上。方程组@eq:lag-system是
$$ y = 2\lambda x , \qquad x = 2\lambda y , \qquad x^2 + y^2 = 2 . $$
将第一个方程代入第二个方程：$x = 4\lambda^2 x$。若$x = 0$，则由第一个方程得$y = 0$，而$(0, 0)$不在圆上。所以$x \ne 0$且$\lambda^2 = \tfrac14$。对于$\lambda = \tfrac12$，得到$y = x$，因此$2x^2 = 2$，两点为$(1, 1)$和$(-1, -1)$，满足$f = 1$。对于$\lambda = -\tfrac12$，得到$y = -x$，两点为$(1, -1)$和$(-1, 1)$，满足$f = -1$。所以最大值是1，最小值是$-1$，如@sec:lag-curve中的参数化所示。
:::

::: example ex:lag-quartic (一条没有简单参数化的曲线)
求$f(x, y) = x^2 + y^2$在曲线$x^4 + y^4 = 1$上的极值，即到原点的距离的平方。该曲线是闭集且有界，因为在它的点上$x^4 \le 1$和$y^4 \le 1$成立。梯度$\nabla g = (4x^3, 4y^3)$仅在原点为零，而原点不在曲线上。方程组为$2x = 4\lambda x^3$、$2y = 4\lambda y^3$、$x^4 + y^4 = 1$。

若$x = 0$，则$y^4 = 1$，这些点是$(0, \pm 1)$，满足$f = 1$；情形$y = 0$得到$(\pm 1, 0)$，满足$f = 1$。若$x \ne 0$且$y \ne 0$，则$x^2 = y^2 = 1/(2\lambda)$。于是$2x^4 = 1$，所以$x^2 = y^2 = 1/\sqrt2$，且$f = \sqrt2 \approx 1.414$。$f$的最大值是$\sqrt2$，在四点$(\pm 2^{-1/4}, \pm 2^{-1/4})$处取得；最小值是1，在坐标轴上的四点处取得。这条曲线是一个圆角正方形：各角到原点的距离为$2^{1/4} \approx 1.189$，各边到原点的距离为1。
:::

::: pitfall pit:lag-degenerate (约束的梯度为零)
该定理需要$\nabla g(\mathbf{a}) \ne \mathbf{0}$，而方法的第二步并非走形式。在@fig:lag-failure的曲线$g(x, y) = y^2 - x^3 = 0$上取$f(x, y) = x$。在曲线上，$x^3 = y^2 \ge 0$，所以$x \ge 0$，且$f$的最小值为0，在原点处取得。但$\nabla f = (1, 0)$和$\nabla g = (-3x^2, 2y)$，而在原点处$\nabla g = \mathbf{0}$。方程$(1, 0) = \lambda (0, 0)$无解。事实上，方程组@eq:lag-system完全没有解：第二个方程$0 = 2\lambda y$给出$\lambda = 0$或$y = 0$，而这两种情形都使第一个方程$1 = -3\lambda x^2$不成立。跳过第二步去搜索，就找不到最小值，尽管最小值确实存在。
:::

::: figure fig:lag-failure {fig=n2-lagrange-failure width=0.45}
曲线$y^2 = x^3$和$f(x, y) = x$的等值线$x = 0, \tfrac12, 1$（虚线）。$f$在曲线上的最小值在尖点处取得，该点处$\nabla g = \mathbf{0}$，规则$\nabla f = \lambda \nabla g$失效。在$(1, 1)$处梯度不平行，$f$在那里不是极值。
:::

## 乘数衡量的是什么

乘数不只是证明工具。让约束的水平$c$变化，设$M(c)$为$f$在集合$g = c$上的最大值。在@ex:lag-circle与圆$x^2 + y^2 = c$的例子中，$xy$的最大值是$M(c) = c/2$，所以$M'(c) = \tfrac12$，这正是我们求出的乘数。这不是巧合。

::: proposition prop:lag-multiplier-rate (乘数作为比率)
设$f$和$g$在$\mathbb{R}^n$的开集$U$上属于$C^1$类。设$\mathbf{a}(c)$（其中$c$在一个开区间内变化）是$U$中的可微曲线，满足$g(\mathbf{a}(c)) = c$，并且对每个$c$都有$\nabla f(\mathbf{a}(c)) = \lambda(c) \nabla g(\mathbf{a}(c))$。则
$$ \frac{d}{dc} f(\mathbf{a}(c)) = \lambda(c) . $$
:::

::: proof
由链式法则可知，$\frac{d}{dc} f(\mathbf{a}(c)) = \nabla f(\mathbf{a}(c)) \cdot \mathbf{a}'(c) = \lambda(c) \, \nabla g(\mathbf{a}(c)) \cdot \mathbf{a}'(c)$。对$g(\mathbf{a}(c)) = c$求导：链式法则给出$\nabla g(\mathbf{a}(c)) \cdot \mathbf{a}'(c) = 1$。
:::

::: lean prop:lag-multiplier-rate
:::

所以$\lambda$就是约束放松时最优值变化的速率。在经济学中，$f$是利润，$g \le c$是预算，$\lambda$是每多一单位预算值多少钱，称为影子价格。

::: check chk:lag-theorem
1. 用这个方法求$f(x, y) = x + 2y$在椭圆$x^2 + 4y^2 = 8$上的极值。
2. 在第1问中，把右边的8换成$c$。求最大值$M(c)$，并验证$M'(8)$是最大点处的乘数。
:::
