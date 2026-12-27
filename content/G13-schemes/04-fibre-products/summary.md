---
title: 本章小结
---

- $X \times_S Y$是这样的概形：它的$T$值点是那些在$S$上一致的点对（@def:fpr-fibre-product）。
- 对所有态射都存在。对于仿射方案，它是$\operatorname{Spec}(A \otimes_R B)$，一般情况下由这样的局部片段拼接而成（@thm:fpr-existence）。
- 一对$(x, y)$上的点是$\operatorname{Spec}(\kappa(x) \otimes_{\kappa(s)} \kappa(y))$的点。至少有一个，可能有多个，且该环可能含有幂零元素（@prop:fpr-points）。
- 纤维 $X_s$是到 $\operatorname{Spec}\kappa(s)$的基变换，其点是 $f^{-1}(s)$（@def:fpr-fibre）的点。
- 基变换包含模$p$的约化和域扩张（@def:fpr-base-change）。从$X_{S'}$到$S'$上的一条态射，就是从$X$到$S$上的一条态射。
- $\operatorname{Spec} A$的闭子概形就是$\operatorname{Spec} A/I$（@thm:fpr-closed-affine）。浸入在复合和基变换下保持不变（@prop:fpr-immersions）。
- 两个闭子方案的交集是它们的纤维积，且保留了切向量的信息。
- 每个闭集都有一个唯一的约化结构（@prop:fpr-reduced）。拟紧态射的像在像的闭包上是一个闭子概形（@prop:fpr-image）。
- 在$\overline{k}$上不可约就是几何不可约（@prop:fpr-geometric-test）。在完美域上，约化就是几何约化（@prop:fpr-perfect）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\operatorname{Hom}_S(X, Y)$ | $S$-态射集合从$X$到$Y$，对于两个定义在$S$上的方案 | @sec:fpr-base |
| $X \times_S Y$ | 在$S$上的纤维积 | @sec:fpr-base |
| $\Delta_X$ | 对角线 $X \to X \times_S X$ | @sec:fpr-base |
| $\mathbb{A}^n_S$, $\mathbb{P}^n_S$ | 概形$S$上的仿射空间和射影空间 | @sec:fpr-existence |
| $X_s$ | 点 $s$ 的纤维 | @sec:fpr-points |
| $X_{S'}$, $X_A$ | 基变换至 $S'$ 或至 $\operatorname{Spec} A$ | @sec:fpr-base-change |
| $Z \cap Z'$ | 闭子方案的交集 | @sec:fpr-immersions |
| $X_{\mathrm{red}}$ | $X$上的约化结构 | @sec:fpr-reduced |
| $\overline{k}$ | $k$的一个代数闭包 | @sec:fpr-geometric |
