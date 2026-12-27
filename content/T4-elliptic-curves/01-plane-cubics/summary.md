---
title: 本章小结
---

- 过三次曲线上两个有理点的直线与它相交于第三个点；在$(3, 5)$处对$y^2 = x^3 - 2$作切线得到$(129/100, 383/1000)$（@prop:cubc-fermat-tangent）。
- 射影平面$\mathbb{P}^2(K)$是$K^3$中过原点的直线构成的集合（@def:cubc-projective-plane）；$\mathbb{P}^2(\mathbb{F}_2)$有七个点和七条直线（@prop:cubc-fp-plane）。一条曲线由齐次多项式给出（@def:cubc-projective-curve）；魏尔斯特拉斯三次曲线在无穷远处有一个点$O$（@ex:cubc-weierstrass-infinity）。
- 不在次数为$d$的曲线上的直线，与该曲线至多交于$d$个点（计重数）（@def:cubc-multiplicity），在代数闭域上恰好交于$d$个点（@thm:cubc-line-cubic）。在非奇点$R$处的切线是$F_X(R)X + F_Y(R)Y + F_Z(R)Z = 0$（@lem:cubc-taylor）；拐点是切线与曲线三次相交的点（@def:cubc-flex），而$O$就是一个拐点（@ex:cubc-o-flex）。二次曲线与次数为$d$的曲线交于$2d$个点（@prop:cubc-bezout-conic），这是贝祖定理中$e = 2$的情形（@rem:cubc-bezout）。
- 奇点是梯度为零的点（@def:cubc-singular），可在坐标图中用$f = f_x = f_y = 0$（@thm:cubc-singular-test）检验。若三次曲线不是三条共点直线，则它是节点或尖点（@def:cubc-node-cusp），且两者都可参数化（@prop:cubc-node-cusp）。对于$2 \neq 0$，$y^2 = f(x)$恰好在$\Delta(f) \neq 0$（@prop:cubc-weierstrass-smooth）时非奇异，但在特征为2时不成立（@pit:cubc-char-two）。
- 非奇异三次曲线不包含直线（@lem:cubc-no-line）。该规则给出$P * Q$和$P + Q = O * (P * Q)$（@def:cubc-chord-tangent）；当$P$和$Q$为有理点时，结果也是有理点（@thm:cubc-rational-third），公式见@sec:cubc-chord-tangent和@alg:cubc-third。
- $y^2 = x^3 - x$的有理点为$O$、$(0, 0)$和$(\pm 1, 0)$（@prop:cubc-e3-points）。因此它没有有理参数化（@thm:cubc-not-rational），其函数域不是纯超越的（@cor:cubc-function-field）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\mathbb{P}^2(K)$ | 域$K$上的射影平面 | @sec:cubc-projective |
| $\mathbb{P}^1(K)$ | 域$K$上的射影直线 | @sec:cubc-projective |
| $[x : y : z]$ | 由$(x, y, z)$张成的射影平面中的点 | @sec:cubc-projective |
| $C(L)$ | 曲线$C$上坐标在域$L$中的点 | @sec:cubc-projective |
| $O$ | 魏尔斯特拉斯三次曲线在无穷远处的点$[0 : 1 : 0]$ | @sec:cubc-projective |
| $I_R(C, L)$ | 曲线$C$与直线$L$在$R$处的交点重数 | @sec:cubc-intersection |
| $\nabla F$ | 齐次多项式的梯度$(F_X, F_Y, F_Z)$ | @sec:cubc-intersection |
| $P * Q$ | 过$P$和$Q$的直线与三次曲线的第三个交点 | @sec:cubc-chord-tangent |
| $P + Q$ | 魏尔斯特拉斯三次曲线上两个点的和$O * (P * Q)$ | @sec:cubc-chord-tangent |
