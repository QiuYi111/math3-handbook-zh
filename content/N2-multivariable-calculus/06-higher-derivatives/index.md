---
title: 高阶导数与泰勒公式
---

在地面平坦的某一点附近，它是山谷的底部、山丘的顶部，还是山口？梯度在三种情况下都为零，因此一阶导数无法区分它们。在一元函数中，二阶导数可以判断是极小值还是极大值。在二元函数中，有三种形状，如@fig:hder-hessian-shapes所示，二阶导数是一个矩阵：即二阶偏导数组成的海森矩阵（Hessian matrix）。

::: figure fig:hder-hessian-shapes {fig=n2-hessian-shapes width=0.95}
二次函数在临界点附近的三种形状。（a）碗状，$x^2 + y^2$，其海森矩阵为$\operatorname{diag}(2, 2)$。（b）帽状，$-x^2 - y^2$，其海森矩阵为$\operatorname{diag}(-2, -2)$。（c）鞍状，$x^2 - y^2$，其海森矩阵为$\operatorname{diag}(2, -2)$：它沿$x$轴上升，沿$y$轴下降。
:::

本章研究高阶偏导数。施瓦茨定理表明，当两个偏导数连续时，它们的求导次序无关紧要，因此海森矩阵是对称的；佩亚诺的例子说明这一条件不可缺少。N1的泰勒公式随后推广到多元情形，方法是限制在一条线段上：先得到二阶公式，用海森矩阵表示；再得到任意阶公式，用多重指标表示。本章以拉普拉斯算子（海森矩阵的迹）和调和函数收尾，调和函数的值等于其邻点值的平均。

## 目标

学完本章后，你可以：

- 计算二阶偏导数和海森矩阵，并知道混合偏导数何时相等；
- 处理多元函数的$C^k$类和$C^\infty$类；
- 写出用海森矩阵表示的二阶泰勒公式，并估计其误差；
- 用多重指标写出高阶泰勒公式；
- 计算拉普拉斯算子，检验函数是否调和，并在网格上近似拉普拉斯算子。

## 预备知识

从第4章你需要偏导数和梯度（@def:partial-derivative，@def:gradient）、雅可比矩阵（@def:jacobian-matrix）以及$C^1$类（@def:class-c1-rn，@thm:c1-implies-differentiable）。从第5章你需要沿曲线的链式法则（@eq:chain-along-curve）和@sec:chain-mvt的线段法。从N1你需要带拉格朗日余项的泰勒定理（@thm:taylor-lagrange）、一元函数中的$C^k$类（@def:class-ck）以及二阶导数判别法（@thm:second-derivative-test）。从A1你需要二次型（@def:quadratic-form）和对称矩阵（@def:symmetric-matrix）。
