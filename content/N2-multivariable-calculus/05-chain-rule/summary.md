---
title: 本章小结
---

- 复合函数的导数是导数的复合：$D(\mathbf{g} \circ \mathbf{f})(\mathbf{a}) = D\mathbf{g}(\mathbf{f}(\mathbf{a})) \circ D\mathbf{f}(\mathbf{a})$（@thm:chain-rule-rn）。证明中估计两个余项的界，且从不除以$\lVert \mathbf{k} \rVert$。
- 用矩阵表示，$J_{\mathbf{g} \circ \mathbf{f}}(\mathbf{a}) = J_{\mathbf{g}}(\mathbf{f}(\mathbf{a})) J_{\mathbf{f}}(\mathbf{a})$，其中每个元素是对中间变量的求和（@thm:jacobian-product）。对方阵，行列式相乘。
- 链式法则需要外层映射的全导数；偏导数并不足够（@ex:chain-partials-not-enough）。
- 沿曲线，$(f \circ \boldsymbol{\gamma})' = \nabla f \cdot \boldsymbol{\gamma}'$。因此梯度与水平集中的每条曲线垂直（@prop:chain-gradient-level-set），隐函数求导得到$y' = -F_x / F_y$。
- 对实值函数，在线段上的某点$\mathbf{c}$处有$f(\mathbf{b}) - f(\mathbf{a}) = \nabla f(\mathbf{c}) \cdot (\mathbf{b} - \mathbf{a})$（@prop:chain-mvt-scalar）。对到$\mathbb{R}^m$的映射，只有中值不等式$\lVert \mathbf{f}(\mathbf{b}) - \mathbf{f}(\mathbf{a}) \rVert \le M \lVert \mathbf{b} - \mathbf{a} \rVert$成立（@thm:mean-value-inequality），而且要求线段在定义域内。
- 在路径连通的开集上导数为零的函数是常数（@prop:zero-derivative-constant-rn）。
- 一个函数是$k$次齐次的，当且仅当$\mathbf{x} \cdot \nabla f(\mathbf{x}) = k f(\mathbf{x})$（@prop:euler-homogeneous）。
- 极坐标、柱坐标和球坐标变换的雅可比行列式分别为 $r$、$r$ 和 $\rho^2 \sin\varphi$（@prop:chain-spherical-determinant）。
