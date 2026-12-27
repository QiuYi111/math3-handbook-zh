---
title: 平坦的环面
---

设$F(u, v) = (\cos u, \sin u, \cos v, \sin v)$。$F \colon \mathbb{R}^2 \to \mathbb{R}^4$的像是两个单位圆周的乘积，因此是一个环面$T$。偏导数$(-\sin u, \cos u, 0, 0)$和$(0, 0, -\sin v, \cos v)$是正交的单位向量。因此$\mathbb{R}^4$在$T$上诱导的度量是$du^2 + dv^2$，$F$是从平面到$T$的局部等距（@eq:tlie-flat-torus）。$T$的一小块就是平面的一小块，弯了但没有拉伸。如果每一点都有一个邻域与$\mathbb{R}^n$的开集等距，就称该度量是平坦的。因此$T$是平坦环面，即由@fig:rmet-opening粘合的正方形。

$\mathbb{R}^3$中半径为$a > b$的旋转环面，其度量是$(a + b\cos v)^2 du^2 + b^2 dv^2$（@eq:tlie-torus-metric）。它的曲率$K = \frac{\cos v}{b(a + b\cos v)}$在外部一半为正，内部一半为负。

$\mathbb{R}^3$中没有平坦的紧致曲面。曲面上离原点最远的点满足$K > 0$（@thm:gcv-compact-elliptic）。平面的曲率是$K = 0$，局部等距保持$K$（@thm:egr-theorema-egregium）。

因此本书不是从空间中的曲面开始的。研究对象是流形$M$，它在每个切空间上都有内积，而$\mathbb{R}^3$中的曲面是特例。根据Nash定理，每个黎曼流形都等距于某个$\mathbb{R}^N$的子流形（见注释），但本书不用这一定理。

::: example ex:rmet-flat-lengths (同一个曲线在两个环面中的情况)
设$\gamma(t) = (t, 2t + 1)$，其中$0 \le t \le 2\pi$，坐标取$(u, v)$。它在两个环面上都是闭曲线，是@fig:rmet-opening的斜线。在平环面上，它的速率为$\sqrt5$，因此长度为$2\pi\sqrt5 = 14.0496$。在取$a = 2$和$b = 0.8$的旋转环面上，它的速率为$\sqrt{(2 + 0.8\cos v)^2 + 2.56}$，其中$v = 2t + 1$。数值求和得到长度$16.2517$。
:::

@prop:rmet-flat-tori判定两个平直环面是否等距。第四章证明球面$S^2$不存在平直度量。

::: check chk:rmet-opening
1. 曲线$t \mapsto F(t, 0)$，其中$0 \le t \le 2\pi$，在平环面上的长度是多少？
2. 圆柱面$x^2 + y^2 = 1$在$\mathbb{R}^3$中是平的吗？为什么这不与最远点的论证矛盾？
:::
