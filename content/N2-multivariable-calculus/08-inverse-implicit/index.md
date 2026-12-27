---
title: 反函数与隐函数定理
---

一个从$\mathbb{R}^n$到自身的线性映射有逆，当且仅当它的行列式不为零。可微映射在小尺度上看起来像线性映射：在点$\mathbf{a}$附近，映射$\mathbf{f}$接近仿射映射$\mathbf{f}(\mathbf{a}) + D\mathbf{f}(\mathbf{a})(\mathbf{x} - \mathbf{a})$。因此，我们期望当矩阵$D\mathbf{f}(\mathbf{a})$可逆时，$\mathbf{f}$在$\mathbf{a}$附近有逆。图@fig:inv-ift-grid展示了复数平方映射的情况：一个靠近$\mathbf{a}$的小网格变为一个弯曲的网格。这个弯曲的网格与同一网格在线性近似下的像非常接近。

::: figure fig:inv-ift-grid {fig=n2-ift-grid width=0.95}
$\mathbf{a} = (1, 0.5)$附近的映射$\mathbf{f}(x, y) = (x^2 - y^2, 2xy)$。(a) 围绕$\mathbf{a}$的方形网格。(b) $\mathbf{f}$作用后的像，是围绕$\mathbf{f}(\mathbf{a}) = (0.75, 1)$的弯曲网格；虚线是同一网格在仿射近似$\mathbf{f}(\mathbf{a}) + D\mathbf{f}(\mathbf{a})(\mathbf{x} - \mathbf{a})$下的像。在$\mathbf{f}(\mathbf{a})$附近，两个网格几乎重合。
:::

反函数定理使这一期望变得精确。其证明需要一个解方程的工具，我们取N1中的压缩原理，把它用到$\mathbb{R}^n$上。证明还给出了一种方法：把$\mathbf{f}(\mathbf{x}) = \mathbf{y}$的解作为序列的极限求出。

隐函数定理回答一个相关问题。方程$F(x, y) = 0$何时能把$y$定义为$x$的函数？圆$x^2 + y^2 = 1$在$(0.6, 0.8)$附近是$\sqrt{1 - x^2}$的图像；但在$(1, 0)$附近，它不是$x$的任何一个函数的图像。定理指出，起决定作用的是偏导数$F_y$：在它不为零的地方，方程把$y$定义为$x$的可微函数。在多元情形中，当雅可比矩阵右下角的$m \times m$阶方块可逆时，$n$个未知数中的$m$个方程可把其中$m$个未知数定义为其余未知数的函数。于是，水平集在它的每一点附近都是某个函数的图像，其切空间是某个矩阵的核。

最后一节把局部线性思想变成一个算法。牛顿法通过一系列线性方程组，求解$n$个未知数、共$n$个方程的方程组；在解的附近，每走一步，正确的位数就翻一倍。

## 目标

学完本章后，你可以：

- 用雅可比行列式判断一个映射在某点附近是否可逆，并计算局部反函数的导数；
- 解释为什么一个映射可以在定义域的每一点附近都可逆，却不是一一映射；
- 使用$\mathbb{R}^n$中的压缩原理来解方程，并估计近似解的误差；
- 用压缩映射原理证明反函数定理，并由此导出隐函数定理。
- 决定方程或方程组中哪些变量是其他变量的函数，并计算这些隐函数的导数；
- 识别正则值，并描述水平集的切空间为雅可比矩阵的核；
- 用牛顿法求解非线性方程组，并解释其二次收敛性。

## 先决条件

第一章需要用到算子范数（@def:operator-norm, @prop:rn-operator-norm-rules）。第二章需要用到开集和闭集，以及$\mathbb{R}^n$的完备性（@def:open-set, @def:closed-set, @prop:top-cauchy-complete, @prop:top-closed-sequences）。第四、五章需要用到全导数、雅可比矩阵、$C^1$类函数、链式法则和中值不等式（@def:total-derivative, @def:jacobian-matrix, @def:class-c1-rn, @thm:chain-rule-rn, @thm:mean-value-inequality）。N1中需要用到压缩映射定理和一元牛顿法（@thm:contraction-fixed-point, @alg:newton）。A1中需要用到可逆矩阵、核以及LU分解（@thm:invertible-matrix, @def:kernel, @alg:lu）。
