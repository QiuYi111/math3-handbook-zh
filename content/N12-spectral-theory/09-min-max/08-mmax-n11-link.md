---
title: 椭圆算子的特征值
---

## N11 中的极小极大原理 {#sec:mmax-link-n11 link=N11}

N11 第 8 章在有界$U$时，对$H_0^1(U)$上的$a$和$\langle \cdot, \cdot \rangle_\rho$处理@eq:eei-forms的形式。在$L^2(U, \rho \, dx)$中，形式$a$是闭的且在下方有界，其算子$\rho^{-1}(-\operatorname{div}(A \nabla \cdot) + c)$具有紧预解式。因此@eq:eei-minmax是@thm:mmax-min-max且$\Sigma = \infty$，并且最小值能够取到。@cor:eei-monotone即@cor:mmax-monotone：第 1 部分中形式在同一空间上增长，第 2 部分中，对于$c \ge 0$，每个瑞利商随$\rho$的增长而减小。@prop:eei-neumann的诺伊曼特征值来自$H^1(U)$上的同一原理。它们对$U$并不单调（@pit:eei-neumann-monotone），因此@thm:mmax-bracketing只在覆盖$U$的各块上使用诺伊曼条件。

Courant的节点域界限@thm:eei-courant同样是一个极小极大论证。根据@lem:eei-piece，属于$\lambda_k$的特征函数在$m$节点域上的限制张成$H_0^1(U)$中的一个$m$维子空间，而在该子空间中，Rayleigh商至多为$\lambda_k$。Hadamard公式@prop:eei-hadamard表明一个简单特征值会随区域变化，且@eq:eei-faber-krahn以面积为下界约束了$\lambda_1$。在计算方面，@cor:eei-min-max从正函数出发给出$\lambda_1$的下界，且与@thm:mmax-temple相比无间隙$\nu$，而@eq:eei-weyl-two将边界项加入@exr:mmax-weyl-box。

::: check chk:mmax-link-n11
1. 设 $c \ge 0$ 和 $\rho \le \tilde \rho$。由 @eq:eei-minmax 推出 $\lambda_k \ge \tilde \lambda_k$。
2. 为什么@eq:eei-minmax中的最小值存在，而@eq:mmax-mu只是一个下确界？
:::
