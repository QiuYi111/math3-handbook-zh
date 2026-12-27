---
title: 链接：R^n 中的导数
---

本节重述了该章关于空间之间映射的结果$\mathbb{R}^n$，其中N2首次证明了这些结果。后续章节并不依赖于此内容。

## R^n 中的雅可比行列式与反函数定理 {#sec:bder-jacobian link=N2}

N2 定义了从开集（@def:total-derivative）到$U \subseteq \mathbb{R}^n$的映射的全导数 $f \colon U \to \mathbb{R}^m$，证明其唯一性（@thm:total-derivative-unique），并用偏导数组成的雅可比矩阵来表示它（@def:jacobian-matrix，@thm:jacobian-represents-derivative）。每个$\mathbb{R}^n$上的线性映射都是有界的，且所有范数等价，因此对任意范数选择，全导数就是@def:bder-frechet的弗雷歇导数。N2 的方向导数（@def:directional-derivative）等于@sec:bder-gateaux的方向导数。在$\mathbb{R}^n$中，Gâteaux 导数是由偏导数组成的线性映射。函数@prop:bder-gateaux-not-frechet有一个 Gâteaux 导数，但它没有全导数。

N2 称具有连续偏导数的映射为 C¹(Rⁿ) 类（@def:class-c1-rn），并证明这类映射可微（@thm:c1-implies-differentiable）。在$\mathbb{R}^n$中，矩阵的算子范数与矩阵元素的最大值相互等价，因此这一类就是@def:bder-c1。链式法则（@thm:chain-rule-rn）是@thm:bder-chain-rule的矩阵形式。中值不等式（@thm:mean-value-inequality）和零导数判别法（@prop:zero-derivative-constant-rn）分别是@thm:bder-mean-value和@prop:bder-zero-derivative在$X = \mathbb{R}^n$时的情形。

N2 利用$\mathbb{R}^n$中的压缩原理（@thm:contraction-rn）证明了反函数定理（@thm:inverse-function），并由导数的界求出压缩常数（@prop:inv-derivative-contraction）。@thm:bder-inverse-function的证明与将$\mathbb{R}^n$换成巴拿赫空间后的证明相同。有两点不同。第一，导数必须有有界逆，而这对可逆矩阵自动成立。第二，可逆算子的开性由 Neumann 级数推出，因为此时没有行列式可用。$C^1$映射的局部逆若为$C^1$，则按 N2 的定义它是局部微分同胚（@def:local-diffeomorphism）。隐函数定理（@thm:implicit-function）和$\mathbb{R}^n$中的牛顿法（@thm:newton-rn）分别是@thm:bder-implicit-function和@thm:bder-newton的有限维情形。
