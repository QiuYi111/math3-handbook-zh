---
title: 本章小结
---

- 若可数个$\mathbb{R}^m$的 Lipschitz 像可以覆盖一个集合（至多相差一个零测集），就称这个集合是$m$-可求长的（@def:rcfb-rectifiable）。$C^1$类曲面也可以这样覆盖（@thm:rcfb-c1），近乎平坦的紧致部分也可以（@lem:rcfb-pieces）。
- 若这样的集合在每个紧集上测度有限，则它在几乎每个点处都有近似切平面，密度为$1$（@thm:rcfb-tangent）。反之也成立（@cor:rcfb-tangent-converse），对测度同样成立（@thm:rcfb-measure）。
- 面积公式和共面积公式用切向雅可比成立；几乎每个切片都是可求长的，其切平面为切向导数的核（@thm:rcfb-area，@thm:rcfb-coarea）。
- σ-有限测度的集合可以分解为一个可求长部分与一个纯不可求长部分之并，这种分解除了零测集外是唯一的（@thm:rcfb-decomposition）。
- 四边形集合的长度介于$\frac{3}{\sqrt5}$与$\sqrt2$之间。它是纯不可求长的，并且它的几乎所有投影都是零测集（@thm:rcfb-four-corner）。
- 长度为有限值$L$的紧连通集是一条闭曲线，其常数为$2L$（@thm:rcfb-continua）。在这类集合上，长度是下半连续的（@thm:rcfb-golab），因此最短网存在（@cor:rcfb-steiner）。
- β 数衡量每个尺度上的平坦程度。一个有界集是否位于一条有限长的曲线上，由这些数的平方决定（@thm:rcfb-jones，已陈述）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $T_xE$ | 集合$E$在点$x$处的近似切平面 | @sec:rcfb-tangent |
| $J^E f$ | $f$沿$E$的近似切平面的雅可比式 | @sec:rcfb-area |
| $\beta_E(Q)$ | 集合$E$在二进制方体$Q$中的 β 数 | @sec:rcfb-beta |
