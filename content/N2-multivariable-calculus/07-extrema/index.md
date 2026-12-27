---
title: 极值点
---

多元函数在哪里取到最大值和最小值？在一元情形中，你要找$f' = 0$的点，再由$f''$的符号区分极小值和极大值。在多元情形中，梯度代替$f'$，第6章的 Hessian 矩阵代替$f''$。新的特征是鞍点：该处地面平坦，但函数在一些方向上升，在另一些方向下降。@fig:ext-critical-points在同一张曲面上展示了一个极小值点、一个极大值点和两个鞍点。

::: figure fig:ext-critical-points {fig=n2-critical-points width=0.95}
函数$x^3 - 3x + y^3 - 3y$定义在$[-2, 2]^2$上。(a) 图像按高度缩放为$1/4$，并标出四个临界点。(b) 等值线。在极小值点$(1, 1)$和极大值点$(-1, -1)$附近，等值线是围绕该点的闭合曲线。经过另外两个临界点的等值线是$f = 0$，它在这两个点处自交。
:::

本章先找候选点：在内部极值点处，梯度为零。然后利用 Hessian 矩阵的二次型（其正定性是 A1 的内容），在大多数情形下判定是极小值、极大值还是鞍点；退化情形则逐个分析。在紧集上，我们在临界点处和边界上比较，找出最大值和最小值。本章最后讲两个应用：最小二乘法，用微积分再次推出正规方程；以及凸函数，梯度下降法可以逐步将其最小化。

## 目标

学完本章后，你可以：

- 求多元函数的临界点；
- 判断一个对称矩阵是正定、负定、不定还是半定；
- 用二阶导数检验法和二元情形下的判别式检验法分类临界点；
- 识别鞍点和退化临界点，并手动研究退化临界点。
- 求一个连续函数在紧集上的全局最大值和最小值。
- 由微积分推导最小二乘法的正规方程；
- 识别凸函数，并用梯度下降法对其进行最小化。

## 先决条件

第二章需要紧集和极值定理（@def:compact-rn，@thm:extreme-value-rn）以及凸集（@sec:top-connected）。第四章需要梯度及其最陡上升方向（@def:gradient，@thm:gradient-steepest）。第六章需要Hessian矩阵和二阶泰勒公式（@def:hessian，@thm:taylor-second-order-rn）。N1部分需要局部极值和费马法则（@def:local-maximum，@thm:fermat-extremum）、二阶导数判别法（@thm:second-derivative-test）以及凸函数（@def:convex-function）。A1部分需要正定矩阵（@def:positive-definite，@thm:positive-definite-tests）和正规方程（@thm:normal-equations）。
