---
title: 补充阅读
---

## 历史背景

Hilbert 在关于积分方程的第四篇论文中，对$\ell^2$上的有界二次型证明了谱定理[@hilbert1906]。除了特征值，他还发现了一种“连续谱”，并用他自己定义的、通过极限得到的积分来描述它。F. Riesz 曾证明$C[a, b]$上的连续线性泛函都是 Stieltjes 积分[@riesz1909]，他后来又把这些积分写成 Stieltjes 积分[@birkhoffkreyszig1984]；而@sec:spbd-borel上的测度正是它们的现代形式。Riesz 还把定理从二次型推广到算子，并由$A$中多项式的单调极限构造谱族$E(t)$，这正是@exr:spbd-riesz-monotone所用的路线。他与 Sz.-Nagy 合著的书中给出了最终的表述[@riesznagy1955]。Herglotz 把正定序列表征为圆周上正测度的傅里叶系数[@herglotz1911]。这就是@sec:spbd-normal中酉算子的谱测度背后的结果。

冯·诺依曼引入了抽象希尔伯特空间，并证明了无界自伴算子的谱定理[@vonneumann1930]。他像@exr:spbd-von-neumann中那样用凯莱变换把它归约为酉算子情形，他的定理也包含了有界正规算子情形。Stone 在 1932 年的书中以谱族的形式阐述了这一理论，并给出了许多例子[@stone1932]。用 Lebesgue 分解把谱分成纯点、绝对连续和奇异连续部分的做法，在数学物理中处处用到。在那里，曾被看作奇特的奇异连续谱，结果会出现在自然的算子中。

Lanczos 于 1950 年提出他的方法，用来计算大矩阵的特征值[@lanczos1950]。Golub 和 Welsch 在 1969 年证明，一个高斯求积公式的节点和权重，是某个 Jacobi 矩阵的特征值以及对应特征向量第一个分量的平方[@golub1969]，这就是@prop:spbd-gauss-quadrature。

## 它去了哪里

第 4 章通过凯莱变换或预解式，把谱定理和乘法形式推广到无界自伴算子。于是，$\mathbb{R}^n$上的$-\Delta$以及量子力学中的哈密顿量变成了乘法算子。第 5 章研究由博雷尔演算给出的酉群$e^{-itA}$，并证明 Stone 定理。@sec:spbd-types的分解在散射理论中重新出现，其中绝对连续子空间承载着逃向无穷远的状态。Jacobi 矩阵、正交多项式与@sec:spbd-computing的高斯求积公式之间的联系，将在计算各卷中讨论。C1 第 6 章计算一般权函数的高斯求积公式，C3 第 10 章把 Lanczos 过程解读为高斯求积。

## 其他书籍

[@reedsimon1972，第 VII 章] 按本章的顺序证明有界自伴算子的谱定理：连续函数演算、谱测度、乘法形式、投影值测度以及谱的分解。[@schmudgen2012，第 4 章和第 5 章] 详细讨论投影值测度，并证明有界和无界正规算子的谱定理。[@teschl2014，第 3 章] 针对 Schrödinger 算子，通过谱测度的博雷尔变换给出了一个简短证明。[@rudin1991，第 12 章] 从交换 C*-代数的 Gelfand 理论出发证明正规算子的谱定理，这也是@sec:spbd-normal在 N7 中所走的路线。

Mathlib 提供了 C*-代数元素（包括有界算子`H →L[ℂ] H`）的连续函数演算`cfc`，它建立在星同态`cfcHom`之上，有用于复合的`cfc_comp`，也有用于实谱的`IsSelfAdjoint.mem_spectrum_eq_re`。在有限维情形，`LinearMap.IsSymmetric.eigenvectorBasis`和`LinearMap.IsSymmetric.eigenvalues`把一个对称映射对角化，而`LinearMap.IsSymmetric.orthogonalFamily_eigenspaces`表明其特征子空间两两正交。投影值测度和博雷尔演算目前还没有进入 Mathlib[@mathlib2026]。
