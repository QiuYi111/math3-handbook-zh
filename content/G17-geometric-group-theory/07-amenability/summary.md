---
title: 本章小结
---

- $h(G, S)$是$|\partial F| / |F|$在所有有限非空集合（@def:amen-constant）上的下确界。若$h(G, S) = 0$（@def:amen-group），则称该有限生成群是可容的。这不依赖于$S$，且拟等距映射保持它（@thm:amen-invariant）。
- 对于$F_2$，对具有$c$个部分的集合，我们有$|\partial F| = 2|F| + 2c$（@prop:amen-tree-boundary），所以$h = 2$。亚指数增长的群是可容的（@prop:amen-growth）。
- $G$是可容的，当且仅当它具有一个不变有限可加测度（@thm:amen-measure）。这是对非有限生成群的定义。
- $G$不是可容的，当且仅当存在一个在$G \to G$上有界距离的映射，使每个值都有原像至少两个（@thm:amen-two-to-one）；也当且仅当$G$是悖论的（@thm:amen-tarski）。
- 可容群的子群、商群、扩张和有向并都是可容的（@thm:amen-closure）。可解群是可容的，而含有秩为$2$的自由子群的群不是。
- 由$\kappa = h/|S|$可得$\frac12\kappa^2 \leq 1 - \sqrt{1 - \kappa^2} \leq 1 - \|A\| \leq \kappa$（@thm:amen-cheeger）。所以$G$是可容的当且仅当$\|A\| = 1$（@thm:amen-kesten）。对于$F_2$，范数为$\frac{\sqrt3}{2}$（@prop:amen-free-norm）。
- 返回概率$p_{2n}(1)^{1/2n}$的根增大到$\|A\|$（@thm:amen-return）。
- 特征为$0$的线性群是可容的，当且仅当它的某个可解子群具有有限指数（@thm:amen-tits，已叙述）。一般地，自由子群不必存在（@thm:amen-monod，已叙述），但$F_2$由有界移动给出的自由作用则可以（@thm:amen-whyte，已叙述）。
- 有限部分给出$\|A\|$的下界（@prop:amen-finite-bounds）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\partial F$ | 一端在$F$内、一端在外的边 | @sec:amen-opening |
| $h(G, S)$ | 等周常数 | @sec:amen-isoperimetric |
| $N_m(F)$ | 与$F$的距离至多为$m$的点 | @sec:amen-isoperimetric |
| $b(m)$ | 球$B(m)$中元素的个数 | @sec:amen-isoperimetric |
| $\mu(A)$ | $A$的不变有限可加测度 | @sec:amen-measures |
| $\int f \, d\mu$ | 有界函数$f$的积分 | @sec:amen-measures |
| $A f$ | 邻居上$f$的平均值 | @sec:amen-kesten |
| $\kappa$ | 商 $h(G, S)/\lvert S \rvert$ | @sec:amen-kesten |
| $p_n(x)$ | 随机游走经过$n$步后在$x$处的概率 | @sec:amen-walks |
| $\delta_x$ | 在$x$处取$1$、在其他处取$0$的函数 | @sec:amen-walks |
| $\lambda_R$ | 由球$B(R)$得到的$\lVert A \rVert$的下界 | @sec:amen-computing |
