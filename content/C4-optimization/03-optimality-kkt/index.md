---
title: 最优性条件与KKT定理
---

求区域中的点，
$$ x^2 + y^2 \le 5 , \qquad y \le 1 $$ {#eq:kkt-running}
使$f(x, y) = -x - 2y$最小。该区域是一个半径为$\sqrt5$的圆盘，其顶部被直线$y = 1$截去。函数$f$的等值线$x + 2y = c$是平行直线，且当$c$增大时$f$减小。在@fig:kkt-opening中，将一条等值线向上、向右移动，直到它离开该区域。它最后接触的点是顶点$(2, 1)$，即圆与直线的交点。因此最小值为$f(2, 1) = -4$。

::: figure fig:kkt-opening {fig=c4-kkt-opening width=0.75}
阴影区域为@eq:kkt-running，图中画有目标函数的等值线$x + 2y = c$，对应$c = 0, 2, 4$和$5$。直线$c = 4$只在顶点$(2, 1)$处与区域相切。直线$c = 5$与整个圆盘在$(1, 2)$处相切，但该点已被截去。
:::

没有切口时，最小值在$(1, 2)$，此时$-\nabla f = (1, 2)$沿圆的外法线方向。这是N2第9章的拉格朗日法则。在顶点处，两个约束取等号，法则随之改变。向量$-\nabla f(2, 1) = (1, 2)$不是某个法向量的倍数，而是两个法向量以非负权重的组合：
$$ (1, 2) = \tfrac14 \, (4, 2) + \tfrac32 \, (0, 1) . $$
这里$(4, 2)$是函数$x^2 + y^2$在$(2, 1)$处的梯度，$(0, 1)$是函数$y$的梯度。权重$\frac14$和$\frac32$是两个约束的乘子，它们也表示价格。如果切口移到$y \le 1 + \varepsilon$，新的顶点接近$(2 - \frac{\varepsilon}{2}, 1 + \varepsilon)$，最小值大约下降$\frac32 \varepsilon$。

本章将图形转化为定理。@sec:kkt-problems建立问题并提出最小值存在性的事实。@sec:kkt-unconstrained回顾N2中无约束的检验方法。@sec:kkt-convex-set用切锥和法锥处理凸可行集。@sec:kkt-theorem证明Karush、Kuhn、Tucker定理（N2第9.5节只给出了证明梗概），@sec:kkt-second-order补充二阶条件。@sec:kkt-convex说明对凸问题这些条件也是充分的，且Slater条件使它们成为必要的。@sec:kkt-worked用这些条件求解四个问题。

程序存于`examples/C4/kkt/`。每个图形由`figs/C4/`中的程序绘制，该程序会检验其数值。

## 目标

学完本章后，你能够：

- 把问题写成标准形式，并判断极小值点是否存在、问题是否为凸；
- 用梯度和Hessian矩阵的特征值检验无约束情形下的极小点；
- 用切锥和法锥写出凸集上的一阶条件，并写成投影的不动点；
- 检验约束资格，写出KKT条件，并按起作用的约束集分情况求解；
- 用临界锥判断KKT点是否为严格局部极小点；
- 使用Slater条件以及凸问题中KKT条件的充分性；
- 求解马科维茨的投资组合问题和注水问题。

## 预备知识

从N2部分需要梯度和Hessian矩阵（@def:gradient，@def:hessian）、极值定理（@thm:extreme-value-rn）以及强制函数（@prop:ext-coercive-min）。还需要费马法则和二阶导数判别法（@thm:fermat-rn，@thm:second-derivative-test-rn），以及拉格朗日乘子、拉格朗日函数、具有给定速度的曲线和作为变化率的乘子（@thm:lagrange-several-constraints，@def:lagrange-multiplier，@lem:lag-tangent-curves，@prop:lag-multiplier-rate，@rem:lag-kkt）。从A1部分需要正定矩阵和半正定矩阵（@def:positive-definite，@def:positive-semidefinite）、谱定理（@thm:spectral-real）以及协方差矩阵。从A2部分需要西尔维斯特惯性定律（@thm:form-sylvester）。从第1章需要闭凸集上的投影（@thm:cvxs-projection，@eq:cvxs-obtuse）、对偶锥（@def:cvxs-dual-cone）、Farkas引理和Gordan定理（@thm:cvxs-farkas，@cor:cvxs-gordan），以及不相交凸集的分离（@prop:cvxs-disjoint-separation）。从第2章需要凸函数的一阶条件（@thm:cvxf-first-order）和作为次微分的法锥（@eq:cvxf-normal-cone）。
