---
title: 本章小结
---

- 一个表示若能写成不可约表示的直和（@def:msk-completely-reducible），则称完全可约；等价地，它的每个子表示都有不变补。
- 马施克定理：当$\operatorname{char} k \nmid |G|$时，投影的平均值$\bar{\pi}$是纠缠投影，所以每个表示都完全可约（@thm:msk-maschke），且$k[G]$是半单的（@cor:msk-semisimple）。当$\operatorname{char} k$整除$|G|$时，$N = \sum_g g$满足$N^2 = 0$，且$k[G]$不是半单的（@prop:msk-converse）。
- 平均元$e$是中心幂等元，且$\rho(e)$是到$V^G$上的投影（@def:msk-averaging）。在特征$0$下，$\dim V^G$是迹的平均值（@prop:msk-invariants-dim），这给出伯恩赛德引理。
- 在$\mathbb{C}$上，对内积取平均得到不变内积（@thm:msk-invariant-inner-product），所以每个表示在适当基下是酉的（@def:msk-unitary）。于是正交补不变（@cor:msk-unitary-complement），且每个$\rho(g)$可对角化，特征值为单位根（@prop:msk-diagonalizable）。
- 不可约$W$在$V$中的重数为$\dim\operatorname{Hom}_G(W, V)$（@prop:msk-multiplicity-hom），且$\dim\operatorname{End}_G(V)$是各重数平方的和。
- $\mathbb{C}[G]$恰好包含每个不可约$W$$\dim W$次，所以$|G| = \sum (\dim W)^2$（@thm:msk-regular）。傅里叶变换$\hat{f}(\rho) = \sum_g f(g)\rho(g)$将$\mathbb{C}[G]$映满到$\prod \operatorname{End}(W_i)$上（@def:msk-fourier）。
- 不可约成分依赖于数域。阶为$3$的旋转在$\mathbb{Q}$和$\mathbb{R}$上不可约，在$\mathbb{C}$上可约。平面$S_3$在$\mathbb{F}_3$上有一个不变直线且无补。

## 记号

| 记号 | 含义 | 小节 |
| --- | --- | --- |
| $\bar{\pi}$ | 投影关于$G$的平均 | @sec:msk-maschke |
| $e$ | $k[G]$的平均元$\frac{1}{\lvert G \rvert}\sum_g g$ | @sec:msk-averaging |
| $\langle u, v \rangle_G$ | 平均内积，对 $G$ 不变 | @sec:msk-unitary |
| $m_W(V)$ | 不可约$W$在$V$中的重数 | @sec:msk-isotypic |
| $V_W$ | 类型为$W$的同型分量 | @sec:msk-isotypic |
| $\hat{f}(\rho)$ | $f$在表示处的傅里叶变换 | @sec:msk-group-algebra |
