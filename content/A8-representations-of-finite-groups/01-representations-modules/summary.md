---
title: 本章小结
---

- 一个表示$G$在$k$上的表示是一个同态$\rho: G \to \mathrm{GL}(V)$，其度数为$\dim V$（@def:rgal-representation）。三角形给出了$S_3$两个这样的表示，度数分别为$2$和$3$，基变换保持迹不变。
- 平凡表示、符号表示、置换表示（@def:rgal-permutation）和正则表示（@def:rgal-regular）存在于许多群中。置换矩阵的迹等于不动点个数。$C_n$通过单位根作用，$D_4$和$Q_8$通过$2 \times 2$矩阵作用，$S_n$在和为$0$的向量上作用，$A_4$和$S_4$通过旋转作用。
- 缠绕映射比较表示（@def:rgal-intertwining），其核和像都是子表示（@prop:rgal-kernel-image）。三角形的平面是不可约的（@prop:rgal-s3-irreducible），不可约性依赖于数域。
- $G$上的表示是$k$上的$k[G]$-模，其 intertwining maps 作为同态，不可约表示作为简单模（@thm:rgal-modules）。根据施图姆引理，有限阿贝尔群在$\mathbb{C}$上的不可约表示的度为$1$（@thm:rgal-abelian-degree-one），中心作用为数量因子。
- 对偶作用由 $\rho(g^{-1})^{\mathsf{T}}$（@def:rgal-dual）实现，张量积由克罗内克积（@def:rgal-tensor）实现，$\operatorname{Hom}(V, W) \cong V^{*} \otimes W$（@prop:rgal-dual-tensor-hom）。
- $\operatorname{Hom}_G(V, W) = \operatorname{Hom}(V, W)^G$（@thm:rgal-hom-invariants）。线性特征通过$G/G'$（@prop:rgal-linear-abelianization）分解，且$S_n$恰好只有平凡特征和符号特征（@prop:rgal-sign-standard）。
- $S_3$有不可约表示，其维数为$1, 1, 2$；$D_4$有不可约表示，其维数为$1, 1, 1, 1, 2$。在$\mathbb{F}_2$上，$C_2$的剪切映射具有一条不变直线，但没有不变补空间。

## 记号

| 记号 | 含义 | 章节 |
| --- | --- | --- |
| $\rho(g)$ | 群 $G$ 在向量空间$V$上的表示 | @sec:rgal-opening |
| $\mathrm{GL}(V)$ | 向量空间$V$的可逆线性映射构成的群 | @sec:rgal-opening |
| $\operatorname{Hom}_G(V, W)$ | 从$V$到$W$的交织映射 | @sec:rgal-intertwiners |
| $V^{*}$ | $V$ 的对偶空间，带有对偶表示 | @sec:rgal-constructions |
| $V^G$ | 表示$V$中群 $G$ 的不变向量 | @sec:rgal-invariants |
| $\chi(g)$ | $G$的一个特征；在本章中为线性特征 | @sec:rgal-invariants |
