---
title: 链接：仿射几何与福尔卡斯引理的代数
---

另外两卷从其他角度讲到本章的内容。G2 研究仿射空间中的凸集，不使用内积；F4 完全不用极限，证明了法卡斯引理。本节比较这三种视角。后面的各章不依赖本节。

## 不用内积的凸性，以及不用极限的法卡斯引理 {#sec:cvxs-link-affine link=G2,F4}

G2 第 5 章在$\mathbb{R}$上维数为$n$的仿射空间$\mathcal{A}$中展开，其中点只能用仿射组合来组合。它的凸包（@def:afg-convex-hull）和仿射包是@sec:cvxs-hulls中的集合$\operatorname{conv} X$和$\operatorname{aff} X$。G2 借助仿射相关性，即@thm:cvxs-caratheodory证明中所用的方法，证明了拉东定理和 Helly 定理（@thm:afg-radon，@thm:afg-helly）。它给出了 Carathéodory 定理（@thm:afg-caratheodory）的陈述，而把用同一论证的证明留作练习@exr:afg-caratheodory。这些陈述只用到仿射组合和$\mathbb{R}$的序。因此仿射映射$f$保持这些结论：$f(\operatorname{conv} X) = \operatorname{conv} f(X)$；可逆仿射映射把极点映到极点，把多面体映到多面体。

本章其余内容不是仿射的。投影$P_C$、对偶锥$K^*$以及分离超平面的法向量都要用到内积。仿射映射不保持这些对象。不过，分离定理和法卡斯引理都有仿射形式。分离超平面是一个仿射函数的等值集，而证书$y$是一个线性泛函，即@def:dual-space的对偶空间中的一个元素。

F4 第 7.4 节以@thm:auto-farkas的形式证明了法卡斯引理。这个证明不用极限，也不用最近点：它用傅里叶—莫茨金消元法（@alg:auto-fourier-motzkin）逐个消去变量，因此对任意有序域都成立，例如$\mathbb{Q}$。@thm:cvxs-farkas可由它推出。把方程组$Ax = b$、$x \ge 0$写成不等式$Ax \le b$、$-Ax \le -b$和$-x \le 0$，其中没有严格不等式。如果该方程组无解，@thm:auto-farkas给出乘子$u, v \in \mathbb{R}^m$和$w \in \mathbb{R}^k$，它们都非负，并且满足
$$ A^{\mathsf T} u - A^{\mathsf T} v - w = 0 , \qquad b^{\mathsf T} u - b^{\mathsf T} v < 0 . $$
取$y = u - v$，则上述结论说的是$A^{\mathsf T} y = w \ge 0$且$b^{\mathsf T} y < 0$，即@thm:cvxs-farkas中的第二个条件。代数证明提供的信息比@sec:cvxs-farkas给出的证明更多：当$A$与$b$的元素是有理数时，证书$y$可以取为有理向量，并且可以精确地算出。代价是计算量。每做一步消元，不等式的个数都可能增至平方倍；而@alg:cvxs-nnls-cone则在每一步解一个最小二乘问题。

F4 的策略`linarith`正是在寻找这样的证书。对于@eq:cvxs-diet中的饮食问题，它用乘子$(1, 1, 0, 0, 0)$证明了$3x + 2y \ge 7$。
