---
title: 本章小结
---

- 没有有界算子满足$PQ - QP = -iI$（@thm:ubd-wielandt），因此量子力学中的算符是无界的，并且作用在稠密定义域上（@cor:ubd-no-bounded-ccr）。
- 算子由定义域和一个线性映射组成（@def:ubd-operator）。在$(0, 1)$上的导数给出四个算子$A_c \subset A_0, A_{per} \subset A_{max}$。
- 当算子的图是闭合的，或者说其定义域在图范数下是完备的时，该算子称为闭算子（@def:ubd-graph-norm，@prop:ubd-closed-graph-norm）。$A_0$、$A_{per}$和$A_{max}$是闭算子；$A_c$不是。
- 当算子的图的闭包仍是图，或存在闭延拓时，该算子称为可闭的（@def:ubd-closable，@prop:ubd-closable-criterion）。其闭包$\overline{A}$是最小的闭延拓（@def:ubd-closure）。映射$f \mapsto f(0) h$不可闭（@ex:ubd-not-closable）。
- 闭算子的一个核是其定义域中的一个子空间，在图范数下稠密（@def:ubd-core）。$C_c^\infty(\mathbb{R}^n)$是$-\Delta$在$H^2(\mathbb{R}^n)$上的一个核（@prop:ubd-laplacian-core）。
- 闭算子的谱是所有$z$，其中$z - A$没有有界逆（@def:ubd-spectrum）的集合。它是一个闭集，其补集上的广义逆是解析的（@thm:ubd-resolvent-analytic）。谱可以为空（$A_0$），$2\pi i \mathbb{Z}$（$A_{per}$），或$\mathbb{C}$（$A_{max}$），且每一个非闭算子都属于这种情况（@prop:ubd-spectrum-examples，@prop:ubd-not-closed）。
- $A_0$的解析函数随着$\operatorname{Re} z = a \to \infty$增长类似于$e^a / (2a)$，因此谱为空并不意味着解析函数很小。
- 乘法算子$M_g$的谱是$g$（@def:ubd-essential-range，@thm:ubd-multiplication-spectrum）的本质范围。在零测集上改变$g$不会影响结果。
- 一个单射闭算子的逆是闭的，闭算子与有界算子之和仍是闭的（@prop:ubd-closed-inverse，@prop:ubd-closed-sum）。无界算子的和与积可能失去闭性，并且其定义域可能不满足$\{0\}$（@ex:ubd-product-not-closed，@rem:ubd-algebra-rules）。
- 差分矩阵$D_\alpha$的特征值位于一个圆上（@prop:ubd-difference-eigenvalues）。对于$\alpha = 1$，它们趋近于$\sigma(A_{per})$；对于$\alpha = 0$，特征值$N$无意义，但解析范数收敛（@alg:ubd-difference-spectrum，@alg:ubd-resolvent-norm）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $D(A)$ | 操作子的定义域 $A$ | @sec:ubd-domains |
| $\Gamma(A)$ | $A$ 的图像，是 $\mathcal{H} \oplus \mathcal{H}$ 的一个子空间 | @sec:ubd-domains |
| $M_g$ | 乘以 $g$ 在其最大定义域上 | @sec:ubd-domains |
| $\lVert x \rVert_A$ | $A$的图形范数 | @sec:ubd-closed |
| $\overline{A}$ | 运算子的闭包 $A$ | @sec:ubd-closable |
| $\sigma(A)$ | 闭算子的谱 $A$ | @sec:ubd-spectrum |
| $\rho(A)$ | $A$的解析集 | @sec:ubd-spectrum |
| $R(z)$ | 解析函数 $(z - A)^{-1}$ | @sec:ubd-spectrum |
| $\operatorname{ess\,ran} g$ | $g$的本质范围 | @sec:ubd-multiplication |
