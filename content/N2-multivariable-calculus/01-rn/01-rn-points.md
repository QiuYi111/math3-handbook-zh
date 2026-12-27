---
title: 点与向量
---

如同A1所示，$\mathbb{R}^n$是$n$个实数组成的$\mathbf{x} = (x_1, x_2, \dots, x_n)$的集合，而$x_i$是$\mathbf{x}$的第$i$个坐标。当$n = 1$时，它就是N1中的直线；当$n = 2$时是平面；当$n = 3$时是空间。我们用粗体表示$\mathbb{R}^n$的元素，用普通字体表示单个数字，如A1所示。

$\mathbb{R}^n$的一个元素有两个读法。作为点，它是某个位置：无人机的位置，或是由$n$项测量给出的机器状态。作为向量，它是位移：从原点指向该位置的箭头，或从一个位置指向另一个位置的箭头。两种情况下的代数是相同的。我们逐项相加两个列表，并逐项将列表乘以一个数（@def:sum-and-multiple）。
$$ \mathbf{x} + \mathbf{y} = (x_1 + y_1, \dots, x_n + y_n) , \qquad c\mathbf{x} = (c x_1, \dots, c x_n) . $$
差向量$\mathbf{y} - \mathbf{x}$是从点$\mathbf{x}$指向点$\mathbf{y}$的向量，因为$\mathbf{x} + (\mathbf{y} - \mathbf{x}) = \mathbf{y}$。$\mathbf{x}$与$\mathbf{y}$的中点是$\tfrac12(\mathbf{x} + \mathbf{y})$，当$0 \le t \le 1$时，点$\mathbf{x} + t(\mathbf{y} - \mathbf{x})$的全体构成从$\mathbf{x}$到$\mathbf{y}$的线段。

向量$\mathbf{e}_1 = (1, 0, \dots, 0)$、$\mathbf{e}_2 = (0, 1, 0, \dots, 0)$，直到$\mathbf{e}_n = (0, \dots, 0, 1)$，构成$\mathbb{R}^n$的标准基。每个$\mathbf{x}$都是组合
$$ \mathbf{x} = x_1\mathbf{e}_1 + x_2\mathbf{e}_2 + \dots + x_n\mathbf{e}_n , $$ {#eq:rn-standard-basis}
坐标作为权重。@fig:rn-vectors-r3以一个$\mathbb{R}^3$中的点为例说明这一点：沿坐标轴走三步到达该点。在$\mathbb{R}^2$和$\mathbb{R}^3$中，我们常把$(x, y)$和$(x, y, z)$写成$(x_1, x_2)$和$(x_1, x_2, x_3)$。

::: figure fig:rn-vectors-r3 {fig=n2-vectors-r3 width=0.75}
$\mathbb{R}^3$中的点$\mathbf{p} = (2, 3, 2)$，是从原点出发，沿长方体的棱经过步骤$2\mathbf{e}_1$、$3\mathbf{e}_2$和$2\mathbf{e}_3$到达的。从$\mathbf{p}$指向点$\mathbf{q} = (1, 1, 3)$的箭头是向量$\mathbf{q} - \mathbf{p} = (-1, -2, 1)$。
:::

## 多变量函数

本卷研究这样的函数：输入是$\mathbb{R}^n$的某个子集$D$中的点。若输出是数，我们记作$f \colon D \to \mathbb{R}$，并称$f$为[标量函数]{.idx}。若输出是$\mathbb{R}^m$中的点，我们记作$\mathbf{f} \colon D \to \mathbb{R}^m$，而$\mathbf{f}(\mathbf{x})$的坐标给出$m$个标量函数，即$\mathbf{f}$的[分量]{.idx}：
$$ \mathbf{f}(\mathbf{x}) = \big(f_1(\mathbf{x}), \dots, f_m(\mathbf{x})\big) . $$

::: example ex:rn-functions (多变量函数)
1. $f(x, y) = x^2 + y^2$是定义在$\mathbb{R}^2$上的标量函数。它给出了$(x, y)$到原点的距离平方。
2. $f(x, y, z) = xyz$是边长为$x$、$y$和$z$的长方体的体积，其中$x$、$y$和$z$为正数。
3. $\mathbf{f}(x, y) = (x + y, x - y, xy)$将$\mathbb{R}^2$映射到$\mathbb{R}^3$，其分量为$x + y$、$x - y$和$xy$。
4. 坐标函数$\pi_i(\mathbf{x}) = x_i$将$\mathbb{R}^n$映射到$\mathbb{R}$。每个函数都是线性的，且$\pi_i(\mathbf{x}) = \mathbf{e}_i \cdot \mathbf{x}$。
5. 映射$\mathbf{x} \mapsto A\mathbf{x}$对应的$m \times n$矩阵$A$把$\mathbb{R}^n$映射到$\mathbb{R}^m$。它的分量是$A$的各行与$\mathbf{x}$的点积。
:::

两个变量的标量函数有图像$\{(x, y, f(x, y))\}$，在$\mathbb{R}^3$中，是定义域上方的一张曲面。对于三个或更多变量，图像在$\mathbb{R}^4$或更高维空间中，我们无法再画出来。这时我们改画[水平集]{.idx}$\{\mathbf{x} : f(\mathbf{x}) = c\}$来代替图像，就像地图用等高线代替山体。第二章同时画这两种图。

一个点的函数，不同于由若干一元函数组成的列表。函数$f(x, y) = xy$不是和$g(x) + h(y)$，它在$(x, y)$处的值同时依赖于两个坐标。本卷很大一部分内容讲的是变量同时变化时会发生什么：在第二章中，过某一点的每条直线上的极限都可能存在，而该点处的极限却不存在。

::: check chk:rn-points
1. 求$\mathbb{R}^4$中从$(1, 0, 2, -1)$指向$(3, 1, 0, 1)$的向量，以及这两点的中点。
2. 把$(4, -1, 2)$写成$\mathbf{e}_1$、$\mathbf{e}_2$和$\mathbf{e}_3$的线性组合。
3. 给出$\mathbf{f}(x, y) = (x^2 - y^2, 2xy)$的各分量，并计算$\mathbf{f}(1, 2)$。
:::
