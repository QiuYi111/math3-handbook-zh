---
title: 本章小结
---

- 从光滑流形到光滑流形的映射$F \colon M \to N$在局部表示$\psi \circ F \circ \varphi^{-1}$光滑时称为光滑（@def:tgt-smooth-map）。光滑映射的复合仍是光滑的（@prop:tgt-composition）。$S^2$的高度函数、$S^2 \to \mathbb{R}P^2$的商映射以及$SO(3)$的映射$A \mapsto A\mathbf{e}_3$都是光滑的。
- 流形上的微分同胚是光滑的双射，且其逆映射也是光滑的（@def:tgt-diffeomorphism）。带坐标图$t \mapsto t^3$的直线与$\mathbb{R}$微分同胚，通过映射$t \mapsto t^3$实现，而非通过恒等映射（@prop:tgt-cube-root）。
- 对于表面中的$\mathbb{R}^3$，切向量作用于函数时表现为方向导数，符合乘积法则。在$p$处的导出是满足这一莱布尼茨法则的线性映射$C^\infty(M) \to \mathbb{R}$，而切空间$T_pM$是$p$处的所有导出构成的空间（@def:tgt-tangent-space）。
- 导数是局部的，通过光滑截断函数（@prop:tgt-local）。哈达玛引理表示 $f(\mathbf{x}) = f(\mathbf{a}) + \sum_i (x^i - a^i) g_i(\mathbf{x})$（@prop:tgt-hadamard），它表明在 $\mathbf{a}$ 处的偏导数构成 $T_{\mathbf{a}}\mathbb{R}^n$ 的一组基（@thm:tgt-basis）。因此 $\dim T_pM = \dim M$。
- 微分$dF_p(v)(f) = v(f \circ F)$是线性映射$T_pM \to T_{F(p)}N$（@def:tgt-differential）。它满足链式法则（@thm:tgt-chain-rule），在坐标切向量中的矩阵是局部表示的雅可比矩阵（@prop:tgt-jacobian）。
- 在坐标变换下，坐标切向量和向量的分量都通过过渡映射的雅可比矩阵发生改变（@prop:tgt-change-of-coordinates）。曲线的速度是曲线的微分作用在$d/dt$（@def:tgt-velocity）上，每一个切向量都是一个速度。对于流形在$\mathbb{R}^N$中，$T_pM$是N2的切空间（@prop:tgt-level-set）。
- 切丛$TM$是所有切空间的并。它的自然坐标图使它成为一个$2n$维光滑流形，过渡映射为$(\mathbf{x}, \mathbf{v}) \mapsto (\tau(\mathbf{x}), D\tau(\mathbf{x})\mathbf{v})$（@thm:tgt-tangent-bundle）。$TS^1$是柱面$S^1 \times \mathbb{R}$。
- 一个在$p$处微分可逆的光滑映射，在$p$附近是局部微分同胚（@thm:tgt-inverse-function）。商映射$S^2 \to \mathbb{R}P^2$是局部微分同胚，且是二对一的（@prop:tgt-double-cover）。维度和边界点在微分同胚下不变（@thm:tgt-invariance）。
- 余切空间$T^*_pM$是$T_pM$的对偶。函数的微分$df_p$是一个余向量，而$dx^i|_p$是$\partial/\partial x^i|_p$的对偶基（@prop:tgt-dual-basis）。余向量的分量按雅可比矩阵的转置变换。余切丛$T^*M$是$2n$维流形（@def:tgt-cotangent-bundle）。
- 兰兰与本的 G3 中的切平面和微分，就是正则曲面作为$2$维流形的切空间和微分（@sec:tgt-link-g3）。
- 用计算机时，导数可以用中心差分估算，误差为$h^2$阶，映射在坐标图中的微分可以用其雅可比矩阵求出（@alg:tgt-derivation，@alg:tgt-pushforward）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $C^\infty(M)$ | 流形上光滑函数的代数 $M$ | @sec:tgt-smooth-maps |
| $T_pM$ | 流形$M$在点$p$处的切空间，即$p$处的导子 | @sec:tgt-derivations |
| $\frac{\partial}{\partial x^i}\Big\vert_p$ | 坐标图$(x^i)$在$p$处的坐标切向量 | @sec:tgt-differential |
| $dF_p$ | 光滑映射$F$在一点$p$的微分，是切空间之间的线性映射 | @sec:tgt-differential |
| $TM$ | 流形的切丛 $M$，其切空间的并集 | @sec:tgt-tangent-bundle |
| $T_p^*M$ | $M$在$p$处的余切空间，即切空间的对偶 | @sec:tgt-cotangent |
| $df_p$ | 光滑函数在$p$处的微分 $f$，是一个余向量 | @sec:tgt-cotangent |
| $T^*M$ | 流形的余切丛 $M$，其所有余切空间的并集 | @sec:tgt-cotangent |
