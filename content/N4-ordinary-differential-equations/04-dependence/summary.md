---
title: 本章小结
---

- 格伦沃尔不等式将$u \le \alpha + \int \beta u$转化为右端不含$u$的界（@thm:dep-gronwall）。当增长率$L$和误差$\varepsilon$均为常数时，它给出$u \le C e^{L(t - t_0)} + (\varepsilon/L)(e^{L(t - t_0)} - 1)$（@cor:dep-gronwall-affine）。
- 两个接近的场解在紧区间上保持接近，其界限为@eq:dep-continuous（@thm:dep-continuous）。流动在其开域上是连续的，参数成为具有零导数的额外变量（@lem:dep-near、@prop:dep-flow-continuous、@prop:dep-parameters）。
- 关于解对初始值的导数，它满足变分方程 $X' = D\mathbf{f}(t, \mathbf{x}(t)) X$，$X(t_0) = I$（@def:dep-variational）。对于属于类 $C^1$的场，其流属于类 $C^1$，且其导数即为此 $X$（@thm:dep-differentiable）。同样的结论也适用于 $C^k$以及参数（@cor:dep-ck，@cor:dep-parameter-derivative）。
- $X' = A(t) X$的解满足$\det X(t) = \det X(t_0) \exp\big(\int \operatorname{tr} A\big)$（@lem:dep-det）。对于流，这就是刘维尔公式$\det D\varphi_t = \exp\big(\int_0^t \operatorname{div} \mathbf{f}\big)$（@thm:dep-liouville）。因此，当散度为$0$时，流保持体积；当散度为负时，流使体积缩小（@prop:dep-volume）。
- 一步法$\mathbf{y}_{k+1} = \mathbf{y}_k + h\boldsymbol{\Phi}(t_k, \mathbf{y}_k, h)$在局部误差至多为$Ch^{p+1}$时具有阶$p$（@def:dep-increment，@def:dep-order）。经典龙格-库塔法具有阶$4$（@prop:dep-rk4-order）。在满足利普希茨条件的增量下，离散格伦沃尔不等式给出全局误差界$(Ch^p/\Lambda)(e^{\Lambda(t - t_0)} - 1)$（@prop:dep-discrete-gronwall，@thm:dep-global-error）。
- 嵌入对每步的局部误差进行几乎无代价的估计，自适应求解器根据该估计接受或拒绝步长，并从估计结果中选择下一步（@def:dep-adaptive，@alg:dep-adaptive）。对于刚性方程，步长受限于稳定性，而非精度（@eq:dep-stiff）。
- 洛伦兹系统具有有界解且收缩体积（@prop:dep-lorenz-bounded），但两个邻近解的距离平均按$e^{0.88t}$增长，直到与解的大小相当（@fig:dep-error-growth）。这就是对初始条件的敏感依赖（@def:dep-sensitive）。
