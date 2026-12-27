---
title: GMRES 及其相关方法
---

@fig:gmr-opening展示了 GMRES 在三个特征值相同的矩阵上的表现：它分别在 14 步、33 步内收敛，或者在 60 步内不收敛。本章解释其中的原因。

::: figure fig:gmr-opening {fig=c3-gmr-opening width=0.85}
GMRES 在$A_\beta x = b$上对$\beta = 0$、$1$和$2$的相对残差$\lVert r_k \rVert / \lVert r_0 \rVert$。这三个矩阵的特征值相同。
:::

C1 将 GMRES 定义为具有最小残差的 Krylov 方法。这里我们从 Arnoldi 关系和 Givens 旋转出发构建它，使得每一步只需一次矩阵乘法，并能获得其残差。我们将 GMRES 理解为一个多项式逼近问题，并通过特征值、场值域和伪谱对其进行界定。Greenbaum、Pták 和 Strakoš 的一个定理表明，对于非正规矩阵，特征值本身无法提供有效信息。重启可限制计算成本，而 Faber-Manteuffel 定理说明了为何短递推需要特殊矩阵。MINRES 是对称情况下的方法，BiCG、QMR 和 BiCGSTAB 则以牺牲最优性为代价换取短递推。相关程序见 `examples/C3/gmres/`。

## 目标

学完本章后，你可以：

- 使用Givens旋转运行GMRES，并在每一步从正弦值中读取残差；
- 用特征值与$\kappa(X)$、域值以及伪谱给 GMRES 残差定界；
- 解释为什么不存在只依赖特征值、对每个矩阵都成立的界；
- 选择重启长度，并说明何时存在具有短递推关系的最优方法；
- 推导 MINRES，并证明它在两个区间上的界；
- 比较 BiCG、QMR、BiCGSTAB 和 GMRES，并从中选择一种。

## 预备知识

C1 中的 GMRES（@def:itm-gmres）、共轭梯度法及其多项式形式（@prop:itm-cg-polynomial、@thm:itm-cg-chebyshev）、切比雪夫多项式（@def:bap-chebyshev-t、@eq:bap-chebyshev-outside）和预条件子。A2 中的 Krylov 子空间（@def:nla-krylov-subspace）。第 10 章中的 Arnoldi 过程及其关系（@alg:arn-arnoldi、@thm:arn-arnoldi-relation）和 Lanczos 过程（@def:arn-lanczos）。A1 中用反射和 Givens 旋转进行的 QR 分解（@alg:householder-qr）。
