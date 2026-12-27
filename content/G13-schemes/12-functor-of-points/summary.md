---
title: 本章小结
---

- 方案$X$就是函子$T \mapsto X(T)$，此类函子之间的自然映射就是态射。取值在环中的点已经足够（@thm:fop-rings），但取值在域中的点不够（@pit:fop-fields）。
- 一个方案的函子是一个 Zariski 层（@prop:fop-sheaf）。若一个 Zariski 层能被可表示的开子函子覆盖，它就来自一个方案（@thm:fop-representable）。
- $\mathbb{P}^n$的一个$T$-点，是$\mathcal{O}_T^{n + 1}$的一个商，并且是线丛。$\operatorname{Gr}(r, n)$的一个$T$-点，是$\mathcal{O}_T^n$的一个子层，且局部是秩为$r$的直和因子。格拉斯曼流形在$\mathbb{Z}$上光滑且完备，相对维数为$r(n - r)$（@thm:fop-grassmannian）。
- 切向量是取值在$k[\varepsilon]$上的点。对方案来说，它们构成$\mathfrak{m}/\mathfrak{m}^2$的对偶（@prop:fop-tangent）；对格拉斯曼流形来说，这个空间是$\operatorname{Hom}_k(W, V/W)$（@prop:fop-tangent-grassmannian）。
- 群方案对每个$T$都给出一个群$G(T)$（@def:fop-group-scheme）。在特征$p$时，方案$\mu_p$和$\alpha_p$都只有一个点，且不光滑。在特征$0$时，这种情况不会发生（@thm:fop-cartier）。
- 一条直线上的一族$n$个点是次数为$n$的首一多项式（@prop:fop-points-on-line）。射影方案的闭子方案有希尔伯特方案（@thm:fop-hilbert）。函子$T \mapsto \operatorname{Pic}(X_T)$不是层（@prop:fop-pic）。
- 一个精细模空间带有一个泛族。对象的自同构可能使它不存在（@ex:fop-no-moduli）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $h_X$ | 函子$T \mapsto X(T)$ | @sec:fop-yoneda |
| $\operatorname{Gr}(r, n)$ | $\mathbb{Z}$上的格拉斯曼方案 | @sec:fop-grassmannian |
| $p_I$ | 指标集$I$的 Plücker 坐标 | @sec:fop-grassmannian |
| $\mathbb{P}(\mathcal{E})$ | $\mathcal{E}$的可逆商的射影丛 | @sec:fop-grassmannian |
| $T_xF$ | 函子$F$在$x \in F(k)$处的切空间 | @sec:fop-tangent |
| $\mathbb{G}_a$, $\mathbb{G}_m$ | 加法群方案与乘法群方案 | @sec:fop-groups |
| $\operatorname{GL}_n$ | 可逆矩阵的群方案 | @sec:fop-groups |
| $\mu_n$ | $n$次单位根构成的方案 | @sec:fop-groups |
| $\alpha_p$ | $\mathbb{G}_a$的 Frobenius 映射的核，其中$p = 0$ | @sec:fop-groups |
| $\operatorname{Hilb}^P$ | 希尔伯特方案中由多项式$P$确定的部分 | @sec:fop-moduli |
