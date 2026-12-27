---
title: 本章小结
---

- 在$\mathbf{a}$处的局部微分同胚，是在$\mathbf{a}$和$\mathbf{f}(\mathbf{a})$附近的两个开集之间、具有$C^1$的逆映射的$C^1$映射（@def:local-diffeomorphism）。若一个可微映射有可微的逆映射，则它的雅可比矩阵可逆，且逆映射的雅可比矩阵就是它的逆矩阵（@prop:inverse-derivative-rn）。一个映射可能在每一点都是局部微分同胚，但整体却不是一一对应的，例如平方映射$z \mapsto z^2$只要避开$0$。
- 把$\mathbb{R}^n$的闭集映到自身的压缩映射恰有一个不动点，且迭代收敛到该点，并有误差界@eq:inv-contraction-error（@thm:contraction-rn）。在凸集上满足$\lVert D\mathbf{g} \rVert \le L < 1$的$C^1$映射是压缩映射（@prop:inv-derivative-contraction）。
- 反函数定理：若$\mathbf{f}$属于$C^1$类，且$D\mathbf{f}(\mathbf{a})$可逆，则$\mathbf{f}$在$\mathbf{a}$处是局部微分同胚，且$D(\mathbf{f}^{-1})(\mathbf{f}(\mathbf{x})) = D\mathbf{f}(\mathbf{x})^{-1}$（@thm:inverse-function）。证明用压缩映射来解$\mathbf{f}(\mathbf{x}) = \mathbf{y}$。对于$C^k$类的映射，其反函数属于$C^k$类。
- 二元隐函数定理：若$F(a, b) = 0$且$F_y(a, b) \ne 0$，则在$(a, b)$附近，曲线$F = 0$是$C^1$函数$y = \varphi(x)$的图像，其$\varphi' = -F_x/F_y$为（@thm:implicit-function-two-variables）。当$F_y = 0$时，曲线可能有竖直切线、交叉点或尖点。
- 隐函数定理的一般形式：设$\mathbf{F}(\mathbf{b}, \mathbf{a}_2) = \mathbf{c}$，且关于$m$个依赖未知量的雅可比矩阵的子块$B$可逆。则在该点附近，$\mathbf{F} = \mathbf{c}$的解是$C^1$映射$\boldsymbol{\varphi}$的图像，满足$D\boldsymbol{\varphi} = -B^{-1}A$（@thm:implicit-function）。这可由对$\mathbf{G}(\mathbf{u}, \mathbf{w}) = (\mathbf{u}, \mathbf{F}(\mathbf{u}, \mathbf{w}))$应用反函数定理推出，反之，它也可推出反函数定理。
- 若$D\mathbf{F}$在某点的秩为$m$，则称该点为正则点；若一个值的等值线上的所有点都是正则点，则称该值为正则值（@def:regular-value）。在正则点附近，等值线是$n - m$个变量的函数的图像（@cor:inv-level-set-graph），其切空间是$D\mathbf{F}(\mathbf{a})$的核，维数为$n - m$（@prop:tangent-space-kernel）。在临界点处，等值线可能自相交，如同数字8。
- 牛顿法用于求解系统方程，通过每一步的消元过程解决$D\mathbf{F}(\mathbf{x}_k)\mathbf{s} = -\mathbf{F}(\mathbf{x}_k)$（@alg:newton-rn）。在解附近且雅可比矩阵可逆、导数满足利普希茨条件时，误差大致在每一步中被平方（@thm:newton-rn）。远离解时，该方法可能失效，且收敛到各个根的初始值集合——即吸引域——的边界可能具有分形特征。
