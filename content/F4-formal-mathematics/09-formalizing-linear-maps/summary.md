---
title: 本章小结
---

- 形式化（@def:fla-formalization）由定义、形式陈述和证明组成，检查器接受它们。检查器能发现错误的证明，但只有人能发现错误的定义或陈述，因此每个形式陈述都紧挨着它所形式化的A1陈述。
- 先做规划：列出各命题，画出哪些证明用到了哪些命题的依赖图，并决定哪些自己写、哪些用Mathlib。缺少像`[FiniteDimensional K V]`这样的假设会使命题为假，而用`sorry`可以在证明前先检查一个命题。
- 我们定义的结构`LinMap`（@def:fla-linmap）包含一个函数和两条法则。它与Mathlib的`V →ₗ[K] W`等价，二者间由`Equiv`给出等价，其证明是`rfl`。
- 核与像（@def:fla-kernel，@def:fla-image）都是子空间（@thm:fla-kernel-image-subspaces），并且分别与`LinearMap.ker`和`LinearMap.range`一致。一个映射是单射，当且仅当它的核为零（@thm:fla-kernel-injective）。
- `Matrix`是关于两个下标的函数，`#eval`用小矩阵进行计算。从`Fin n → K`到`Fin m → K`的每个线性映射都是矩阵乘向量（@thm:fla-matrix-of-map），复合映射的矩阵就是矩阵的乘积。
- A1第5章的维数理论来自Mathlib：`Module.finrank`、基以及子空间的补空间。`finrank`是无限维空间的情形，其值为`0`。
- 秩-零度定理（@thm:fla-rank-nullity）的证明沿用A1的思路，借助核的补空间；另有一个五行的证明，利用商空间。该证明只用到公理`propext`、`Classical.choice`和`Quot.sound`。
- 推论只用几行就能得到：有限维空间上的算子单射当且仅当满射（@cor:fla-injective-iff-surjective）；两个空间维数相同时恰好同构（@thm:fla-isomorphic-iff-dimension）。
