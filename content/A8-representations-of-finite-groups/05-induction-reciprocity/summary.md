---
title: 本章小结
---

- 限制保留空间，忽略$H$之外的元素，并且对于不可约$\chi$，$\langle \operatorname{Res}\chi, \operatorname{Res}\chi \rangle_H \le [G : H]$（@def:indr-restriction，第5.1节）。
- 诱导表示具有分块单项矩阵，其特征标为$\operatorname{Ind}\psi(g) = \frac{1}{|H|}\sum_x \psi^{\circ}(x^{-1}gx)$，或在类$C$上为$\frac{|G|}{|H||C|}\sum_{h \in C \cap H}\psi(h)$（@thm:indr-induced-character）。
- Frobenius互反律：$\langle \operatorname{Ind}\psi, \varphi \rangle_G = \langle \psi, \operatorname{Res}\varphi \rangle_H$（@thm:indr-frobenius-reciprocity）。所以$\operatorname{Ind}(\psi \cdot \operatorname{Res}\varphi) = \operatorname{Ind}\psi \cdot \varphi$，且每个不可约$\chi$属于某个$\operatorname{Ind}\psi$（@prop:indr-push-pull，@cor:indr-constituent）。
- 置换特征标是$\operatorname{Ind}_H^G 1$，其范数是秩，而$\pi - 1$为不可约表示当且仅当作用是双传递的（@prop:indr-rank，@thm:indr-doubly-transitive）。
- 从阿贝尔子群诱导可以用指数限制次数，并给出$A_4$、$S_4$、$D_n$和$F_{20}$的表（@prop:indr-abelian-subgroup）。
- 每个特征标都是从循环子群诱导的特征标的有理组合（@thm:indr-artin），也是从初等子群诱导的特征标的整数组合（@thm:indr-brauer）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\operatorname{Res}^G_H$ | 表示或类函数从$G$到子群$H$的限制 | @sec:indr-opening |
| $\operatorname{Ind}_H^G$ | 从子群$H$到$G$的诱导，用于表示或类函数 | @sec:indr-induced |
| $\psi^{\circ}$ | 兰兰在$H$上定义的函数$\psi$，在$H$之外以0延拓至$G$ | @sec:indr-induced |
| $\pi$ | $G$ 在有限集上的作用的置换特征，$\pi(g)$ 是 $g$ 固定的点数 | @sec:indr-permutation |
