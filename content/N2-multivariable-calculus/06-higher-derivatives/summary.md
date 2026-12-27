---
title: 本章小结
---

- $f$在$\mathbf{a}$处的二阶偏导数构成海森矩阵$H_f(\mathbf{a})$，即梯度的雅可比矩阵（@def:hessian）。
- 如果混合偏导数$f_{xy}$和$f_{yx}$在某点附近存在且在该点连续，则它们在此点相等（@thm:schwarz）。证明将二阶差分$S(h, k)$以两种方式表示。因此，属于类$C^2$的函数的海森矩阵是对称的（@prop:hessian-symmetric）。若没有连续性，混合偏导数可能不相等（@ex:hder-peano-counterexample）。
- 函数属于$C^k$类，是指它的所有阶数不超过$k$的偏导数都存在且连续（@def:class-ck-rn）。这类函数的和、积、商及复合函数都属于$C^k$类，并且对它们来说偏导数的求导顺序无关紧要。
- 在一条线段上，$\varphi(t) = f(\mathbf{a} + t\mathbf{h})$具有$\varphi'' = \mathbf{h}^{\mathsf T} H_f \mathbf{h}$，N1对$\varphi$的泰勒公式给出$\mathbb{R}^n$上的二阶泰勒公式：$f(\mathbf{a} + \mathbf{h}) = f(\mathbf{a}) + \nabla f(\mathbf{a}) \cdot \mathbf{h} + \tfrac12 \mathbf{h}^{\mathsf T} H_f(\mathbf{a}) \mathbf{h} + o(\lVert \mathbf{h} \rVert^2)$（@thm:taylor-second-order-rn）。
- 用多指标写出时，$k$阶泰勒公式为$f(\mathbf{a} + \mathbf{h}) = \sum_{|\alpha| \le k} \partial^\alpha f(\mathbf{a}) \, \mathbf{h}^\alpha / \alpha! + o(\lVert \mathbf{h} \rVert^k)$，即一元情形中以$\alpha$代替$k$的公式（@thm:taylor-higher-order-rn）。
- 拉普拉斯算子$\Delta f$是海森矩阵的迹，调和函数满足$\Delta f = 0$（@def:laplacian，@def:harmonic）。五点公式近似$\Delta u$，误差为$h^2$阶（@prop:hder-five-point）。满足$\Delta u > 0$的函数没有局部最大值（@prop:hder-no-interior-max），有界集上的调和函数在边界上取到最大值。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $H_f(\mathbf{a})$ | 函数$f$在一点$\mathbf{a}$的海森矩阵 | @sec:hder-hessian |
| $\partial^\alpha$ | 多指标 $\alpha$ 对应的偏导数 | @sec:hder-multi-index |
| $\Delta$ | 函数的拉普拉斯算子，其海森矩阵的迹 | @sec:hder-laplacian |
