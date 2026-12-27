---
title: 本章小结
---

- Smith标准形通过行、列变换求出，并用子式检验，分别在$\mathbb{Z}$和$F[x]$上，并记录变换矩阵$P$和$Q$（@sec:pidm-by-hand）。
- 生成元之间关系的列表是一个矩阵，它的Smith标准形给出阿贝尔群。阶为$n$的群与$n$的指数分拆一一对应，所以阶为$360$的群有六个（@prop:pidm-count-360）。
- 只用行变换就足以把整数矩阵化为埃尔米特标准形，它只取决于各行张成的子群（@def:pidm-hermite-form，@thm:pidm-hermite）。Smith标准形用来解整数方程$Ax = b$，并给出$Ax = 0$的解的一组基（@thm:pidm-integer-systems）。
- 连通图的临界群是其约化拉普拉斯矩阵的余核$\mathbb{Z}^{n-1}/L_q\mathbb{Z}^{n-1}$，其阶数等于约化拉普拉斯矩阵的行列式（@def:pidm-critical-group，@thm:pidm-critical-order）。$K(C_n) \cong \mathbb{Z}/n$和$K(K_n) \cong (\mathbb{Z}/n)^{n-2}$。芯片触发过程会稳定，每个类中恰有一个常返构型（@prop:pidm-stabilize，@thm:pidm-recurrent-group）。
- $xI - A$的Smith标准形给出$A$的有理标准形和若尔当标准形，并判定相似（@sec:pidm-canonical）。
- 以位移算子为$x$时，线性递推的解构成一个$k[x]$-模；重数为$m$的根$\lambda$给出项$n^j\lambda^n$、$j < m$（@thm:pidm-recurrence）。导数情形同样给出$t^je^{\lambda t}$（@prop:pidm-exp-jordan）。
- 在主理想整环和有限生成模之外，该定理不成立：在$k[x, y]$中，理想$(x, y)$不可分解且不是自由模（@prop:pidm-xy-not-free）；$\mathbb{Q}$和$\mathbb{Z}^{\mathbb{N}}$也不是自由模（@thm:pidm-baer-specker）。
