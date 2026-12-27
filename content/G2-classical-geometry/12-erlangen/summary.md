---
title: 本章小结
---

- 克莱因几何是一个带有传递作用的群的集合，其定理讨论该群的不变量（@def:erl-klein-geometry，@def:erl-invariant）。群越大，不变量越少。
- 欧几里得群、相似群、仿射群和射影群构成一条链，较大群中的定理对每一个较小群也成立（@thm:erl-hierarchy）。一个不变性质的证明可以从每个轨道的一个图形开始（@prop:erl-transfer）。
- 齐性空间是稳定子陪集构成的集合（@thm:erl-homogeneous）。三个度量平面是$\mathrm{E}(2) / \mathrm{O}(2)$、$\mathrm{O}(3) / \mathrm{O}(2)$和$\mathrm{O}^+(2,1) / \mathrm{O}(2)$（@ex:erl-three-quotients），在每一个中，距离是点对的完全不变量（@prop:erl-invariants-pairs）。
- 在克莱因模型中，双曲平面是一个二次曲线的内部，其运动是保持该二次曲线的射影映射，且$d_K = \tfrac12 |\log (A, B; P, Q)|$（@thm:erl-klein-distance，@thm:erl-klein-isometric）。没有实点的二次曲线给出椭圆距离（@prop:erl-elliptic-cayley-klein），而欧几里得距离是一个极限（@prop:erl-euclidean-limit）。
- 形式的反射$r_v(x) = x - 2 B(x, v) / B(v, v) \, v$在$v = x - y$时把$x$移到$y$（@def:erl-form-reflection，@lem:erl-reflection-moves-vector）。一种证明把$S^2$、$\mathrm{E}^2$和$\mathbf{H}^2$中的每个等距变换写成至多三个反射的乘积（@thm:erl-three-reflections）。
- 对于$\mathbb{R}^n$上的非退化形式，$\mathrm{O}(B)$的每个元素都是至多$n$个反射的乘积，而$-I$需要$n$个（@thm:erl-cartan-dieudonne）。@alg:erl-three-reflections用一个公式分解了三个平面中每一个的等距变换。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $(X, G)$ | 一个克莱因几何 | @sec:erl-program |
| $G / H$ | $G$中$H$的左陪集集合 | @sec:erl-homogeneous |
| $\kappa$ | 从$\mathbf{H}^2$到克莱因模型的中心投影 | @sec:erl-cayley-klein |
| $d_K$ | 塞莱-克莱因距离 | @sec:erl-cayley-klein |
| $\mathrm{O}(B)$ | 保持非退化对称双线性形式$B$的线性映射构成的群 | @sec:erl-three-reflections |
| $r_v$ | 对称双线性型$B$关于非各向异性向量$v$的反射 | @sec:erl-three-reflections |
