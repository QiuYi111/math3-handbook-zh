---
title: 本章小结
---

- 一个平面的等距变换保持距离（@def:ipl-isometry）。它将直线映射为直线（@lem:ipl-lines-to-lines），且由不在同一条直线上的三个点的像所确定（@thm:ipl-three-point）。
- 关于一条直线的反射会交换直线两侧（@def:ipl-reflection）。每个等距变换最多是三次反射的乘积，因此是双射（@thm:ipl-three-reflections），且两个三边相等的三角形恰好相差一个等距变换（@cor:ipl-triangles）。
- 每个等距变换都是映射$x \mapsto Ax + b$，其中$A$属于正交群$O(2)$（@thm:ipl-affine，@def:ipl-orthogonal-group）。$O(2)$的元素是旋转矩阵$R_\theta$和反射矩阵$S_\varphi$（@prop:ipl-o2）。欧几里得群$E(2)$是半直积$\mathbb{R}^2 \rtimes O(2)$（@def:ipl-euclidean-group，@prop:ipl-semidirect）。
- 等距变换在$\det A = 1$时称为直接的，在$\det A = -1$时称为反向的（@def:ipl-direct）。偶数个反射的乘积是直接的，奇数个反射的乘积是反向的（@cor:ipl-orientation）。
- 两次反射会产生一个平移或一个旋转（@prop:ipl-two-reflections）。每一个等距变换要么是恒等变换，要么是平移，要么是旋转，要么是反射，要么是滑动反射（@def:ipl-glide，@thm:ipl-chasles）。
- 两个旋转会产生一个旋转或一个平移（@prop:ipl-rotation-product）。共轭操作通过共轭变换移动中心、镜面或向量（@prop:ipl-conjugation）。有限个等距变换组成的群是循环群或二面体群，并且固定一个点（@thm:ipl-leonardo）。
- 相似变换把所有距离乘以一个比值$k$，它是映射$x \mapsto kAx + b$（@def:ipl-similarity，@prop:ipl-similarity-form）。当$k \ne 1$时，它有唯一的中心（@thm:ipl-similarity-fixed-point）。在复数中，直接相似变换是$z \mapsto az + b$，反向相似变换是$z \mapsto a\overline{z} + b$（@prop:ipl-complex-form）。
- 对于精确的有理数据，一个程序可以找出一个等距变换的类型（@alg:ipl-classify）及其最短的反射列表（@alg:ipl-decompose）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\tau_{\mathbf{v}}$ | 沿向量$\mathbf{v}$的平移 | @sec:ipl-isometries |
| $\rho_{P, \theta}$ | 绕点 $P$ 旋转角度 $\theta$ | @sec:ipl-isometries |
| $\sigma_\ell$ | 关于直线$\ell$的反射 | @sec:ipl-reflections |
| $O(2)$ | $2 \times 2$矩阵的正交群 | @sec:ipl-affine |
| $SO(2)$ | $2 \times 2$矩阵的特殊正交群 | @sec:ipl-affine |
| $E(2)$ | 平面的欧几里得群 | @sec:ipl-affine |
| $\delta_{C, k}$ | 以$C$为中心、比例为$k$的位似 | @sec:ipl-similarities |
