---
title: 链接：几何中的射影平面
---

G2 从几何出发构建射影平面，如同画家所用的平面，其中平行线相交。本节将其与本章的平面对应起来；后续章节不再使用它。

## 无穷远点、坐标图与圆锥曲线 {#sec:cubc-link-projective link=G2}

G2 第八章从透视画法入手：每一类平行线得到一个点，即无穷远点（@def:rpp-point-at-infinity），这些新点构成一条新直线。G2 随后把任意域$F$上向量空间$V$的射影空间$\mathbf{P}(V)$定义为它的一维子空间的集合（@def:rpp-projective-space）。当$V = F^3$时，它就是@def:cubc-projective-plane上的平面$\mathbb{P}^2(K)$，其中$F = K$；G2 写作$\mathbf{P}^2(F)$。G2 的仿射坐标图（@def:rpp-affine-chart）是@sec:cubc-projective的坐标图$z \neq 0$。

G2 的芬诺平面（@prop:rpp-fano）是$\mathbb{P}^2(\mathbb{F}_2)$平面的@prop:cubc-fp-plane，包含其七个点和七条直线。G2 的平面公理在点与线之间对称，由此形成射影对偶原理（@thm:rpp-duality）。在坐标表示中，它将$[a : b : c]$映射为直线$aX + bY + cZ = 0$。非奇异二次曲线的切线在对偶平面中构成一个二次曲线；在$\mathbb{C}$上，非奇异三次曲线的切线构成一条六次曲线。

G2 第九章研究射影圆锥曲线$x^{\mathsf T}Sx = 0$，其中$S$对称且可逆（@def:pmap-projective-conic）。它是次数为 2 的射影平面曲线（@def:cubc-projective-curve），是$xz = y^2$在射影变换（@thm:pmap-conic-normal-form）下的像。G2 用$[s : t] \mapsto [s^2 : st : t^2]$参数化$xz = y^2$（@prop:pmap-conic-parametrization）。次数为$d$的曲线$H = 0$变成次数为$2d$的二元形式$H(s^2, st, t^2)$，这给出了@prop:cubc-bezout-conic的第二种证明。@ex:cubc-parabola-e2用了同一个映射。

圆锥曲线是一条直线的复制品，在$\mathbb{F}_q$上有$q + 1$个点。非奇异三次曲线则不是（@thm:cubc-not-rational），它的点数会变化：三次曲线$y^2 = x^3 + 1$在$\mathbb{F}_5$上有$6 = 5 + 1$个点，但在$\mathbb{F}_7$上有 12 个点。

::: check chk:cubc-link-g2
1. 在平面$\mathbb{P}^2(\mathbb{F}_2)$中，列出直线$X + Y + Z = 0$的三个点，并验证第三个点等于前两个点之和。
2. 二次曲线$xz = y^2$与三次曲线$y^3 = xz^2$相交。将$[s^2 : st : t^2]$代入，求出六次二元形式及其根。
:::
