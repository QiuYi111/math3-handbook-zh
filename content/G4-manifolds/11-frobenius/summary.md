---
title: 本章小结
---

- 秩为$k$的分布是一个光滑的$k$维平面场，在每一点附近由局部框架（@def:frb-distribution）给出。无零点的$1$-形式的核是一个分布，其框架为@eq:frb-kernel-frame。线场总是与曲线相切，这由流盒定理可知，但平面$\ker(dz - y \, dx)$不与任何曲面相切。
- 积分流形以$\mathcal{D}$的平面为切平面（@def:frb-integral-manifold）。当积分流形经过每一点时，称$\mathcal{D}$为可积（@def:frb-integrable）；当它在括号下封闭时，称其为对合的（@def:frb-involutive）。可积蕴含对合（@thm:frb-integrable-involutive）。
- 当且仅当$\theta \wedge d\theta = 0$时，$\ker\theta$是对合的（@prop:frb-form-criterion）。接触形式在每一点都满足$\theta \wedge d\theta \ne 0$（@def:frb-contact-form），而$dz - y \, dx$就是一个接触形式（@prop:frb-contact）。
- 弗罗贝尼乌斯定理：对合、可积以及存在平坦坐标卡三者等价（@thm:frb-frobenius）。证明从流盒定理出发进行归纳。在一点处线性无关且彼此交换的向量场是坐标向量场（@thm:frb-commuting-frame）。
- 对合分布的叶子构成一个叶状结构（@def:frb-foliation，@def:frb-leaf，@thm:frb-global-frobenius）。例子包括以$0$为球心的球面（@prop:frb-spheres-foliation）、环面上的克罗内克线（斜率为无理数时是稠密的）（@prop:frb-kronecker-leaves），以及实心环面@eq:frb-reeb-form的里布叶状结构。
- 偏微分方程组$u_x = f$、$u_y = g$过每一点有解，当且仅当$f_y + f_u g = g_x + g_u f$（@prop:frb-total-equation）。当$f$和$g$不含$u$时，这说明闭的$1$-形式在局部是恰当的。
- 汽车的平面由驱动和转向生成，它们的括号是侧向运动（@eq:frb-sideways）。四次移动使汽车侧向移动$t^2$（@prop:frb-parking）。周氏定理：若括号张成整个切空间，则与$\mathcal{D}$相切的曲线能连接任意两点（@thm:frb-chow）。
- 在计算机上，在精确算术（@alg:frb-involutive）中用$\theta \wedge d\theta$或$\det(X, Y, [X, Y])$检验对合性，并将停车间隙与括号（@alg:frb-parking）进行比较。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\mathcal{D}$ | $M$上的分布，在$p$处有平面$\mathcal{D}_p$ | @sec:frb-plane-fields |
| $\theta \wedge d\theta$ | 检验平面场$\ker\theta$是否对合的$3$-形式 | @sec:frb-involutive |
