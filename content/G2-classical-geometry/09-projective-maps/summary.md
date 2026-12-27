---
title: 本章小结
---

- 射影变换是可逆矩阵给出的映射 $[v] \mapsto [Av]$（@def:pmap-projective-transformation）。两个矩阵给出相同的映射，当且仅当其中一个是另一个的倍数（@prop:pmap-pgl-kernel），所以这些映射构成 $\mathrm{PGL}_3(F)$（@def:pmap-pgl）。仿射映射就是保持无穷远直线的射影映射（@prop:pmap-affine-maps）。
- 四个点，其中没有三个共线，构成一个框架，且存在唯一一个射影映射将一个框架映射到另一个框架（@thm:pmap-frame）。在$\mathbb{R}$上，每一个共线变换都是射影的（@thm:pmap-fundamental）。在其他域上，域自同构可能参与（@rem:pmap-semilinear）。
- 一条直线上四点的交比 $(A, B; C, D)$ 在射影映射下保持不变（@def:pmap-cross-ratio、@thm:pmap-cross-ratio-invariant）。$24$ 个排列给出六个值（@thm:pmap-six-values）。值 $-1$ 定义了调和四点组（@def:pmap-harmonic），完全四边形可以作出它（@prop:pmap-complete-quadrilateral）。
- 透视是射影的（@prop:pmap-perspectivity-projective）。三个点确定一条直线上的射影映射（@thm:pmap-three-points），且每一个这样的映射都是两个或三个透视的乘积（@thm:pmap-perspectivity-product）。
- 一个射影圆锥是可逆对称矩阵的零点集（@def:pmap-projective-conic）。所有圆锥在射影下都相同（@thm:pmap-conic-normal-form），而$[s : t] \mapsto [s^2 : st : t^2]$参数化了一个圆锥（@prop:pmap-conic-parametrization）。两个射影束绘制出一个圆锥（@thm:pmap-steiner）。
- $[p]$的极是$[Sp]$，在二次曲线上它是切线（@def:pmap-polar，@prop:pmap-polar-symmetry）。帕斯卡定理适用于圆锥曲线上的六个点（@thm:pmap-pascal），其对偶是布里安松定理（@thm:pmap-brianchon）。
- @alg:pmap-four-points和@alg:pmap-cross-ratio在$\mathbb{F}_p$上进行计算，测试对圆锥曲线上的每一个六边形验证帕斯卡定理，针对$p = 7$和$11$。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\mathrm{PGL}_n(F)$ | 射影线性群，$\mathrm{GL}_n(F)$ 模去数量因子 | @sec:pmap-transformations |
| $(A, B; C, D)$ | 四点共线时的交叉比 | @sec:pmap-cross-ratio |
| $\lvert x\, y \rvert$ | 平面内两个向量在基下的行列式 | @sec:pmap-cross-ratio |
| $C_S$ | 抛物线 $x^{\mathsf T} S x = 0$ | @sec:pmap-conics |
| $\operatorname{adj}(P)$ | 共轭矩阵，具有 $P \operatorname{adj}(P) = (\det P) I$ | @sec:pmap-compute |
