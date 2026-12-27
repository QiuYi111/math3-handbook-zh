---
title: 本章小结
---

- 对偶函数$q(\lambda, \nu)$是拉格朗日函数在$x$上的下确界。它对于每一个问题都是凹函数，并且是线性规划和二次规划的表达式，通过$f$的共轭（@def:ldual-dual-function，@prop:ldual-concave，@prop:ldual-lp-dual，@prop:ldual-conjugate-form，@alg:ldual-dual-value）得到。
- 弱对偶性：对于$\lambda \ge 0$有$q(\lambda, \nu) \le p^*$，因此$d^* \le p^*$。一个可行的$x$和一个间隙很小的对偶点，可以证明$x$几乎是最优的。对于划分问题，特征值给出一个界（@def:ldual-dual-problem，@thm:ldual-weak，@def:ldual-gap，@cor:ldual-certificate，@prop:ldual-partition-bound）。
- 原问题是$\inf_x \sup_{\lambda \ge 0, \nu} \mathcal{L}$，对偶问题交换这两种运算。$\mathcal{L}$的鞍点就是一对间隙为零的最优解。对于矩阵游戏，双方结果一致（@prop:ldual-sup-lagrange，@prop:ldual-minimax-inequality，@def:ldual-saddle-point，@thm:ldual-saddle，@thm:ldual-von-neumann）。
- 对于有Slater点且$p^*$有限的凸问题，$d^* = p^*$，且对偶问题有最优解。没有间隙时，KKT点与最优解对相同。若不满足凸性或不满足Slater条件，间隙可能为正（@thm:ldual-strong-duality，@prop:ldual-kkt-gap，@prop:ldual-positive-gap）。
- 最优值函数$p^*(u, v)$在凸问题中是凸的，且$-(\lambda^*, \nu^*)$是它的次梯度：乘子是约束的影子价格（@def:ldual-value-function、@prop:ldual-value-convex、@thm:ldual-sensitivity）。
- 芬切尔对偶将$\inf_x f(x) + g(Ax)$与$\sup_y -f^*(A^{\mathsf T} y) - g^*(-y)$配对，并给出范数逼近、Lasso和岭回归的对偶形式（@thm:ldual-fenchel）。
- 支持向量机通过对偶问题求解，对偶问题只依赖支持向量，且只涉及内积。给定均值的最大熵分布是吉布斯分布，可用牛顿法求解对偶问题得到，每个均值对应一个变量（@def:ldual-svm，@prop:ldual-svm-dual，@prop:ldual-support-vectors，@alg:ldual-svm-coordinate，@prop:ldual-max-entropy，@alg:ldual-max-entropy）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $q(\lambda, \nu)$ | 对偶函数，拉格朗日函数 $\mathcal{L}(x, \lambda, \nu)$ 关于 $x$ 的下确界 | @sec:ldual-function |
| $d^*$ | 对偶问题的最优值，$q$在$\lambda \ge 0$上的上确界 | @sec:ldual-weak |
| $p^*(u, v)$ | 最优值函数，满足约束条件$g_i(x) \le u_i$和$h_j(x) = v_j$的问题的值 | @sec:ldual-sensitivity |
| $H(p)$ | 一个分布的熵 $p$、$H(p) = -\sum_k p_k \log p_k$ | @sec:ldual-applications |
| $Z(\theta)$ | Gibbs 分布 $p_\theta$ 的归一化和 $\sum_k e^{\langle \theta, f_k \rangle}$ | @sec:ldual-applications |
