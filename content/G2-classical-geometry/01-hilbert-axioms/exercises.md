---
title: 练习
---

::: exercise exr:hax-four-point {level=1}
证明四点模型@ex:hax-small-models是一个仿射平面。将其六条直线分为平行线类。
:::

::: exercise exr:hax-two-lines {level=1}
由公理 I1 可知，射影几何中两条不同的直线至多有一个公共点。
:::

::: exercise exr:hax-point-two-lines {level=1}
在射影几何中，每个点至少位于两条线上。
:::

::: exercise exr:hax-f3-plane {level=1}
在$\mathbb{F}_3$上的仿射平面中，列出经过$(0, 0)$的四条直线及其上的点。求经过$(1, 1)$和$(2, 0)$的直线。
:::

::: exercise exr:hax-seven-points {level=2}
一个关联几何具有以下两条性质：每条直线恰好有三个点，任意两条直线都相交。证明它恰好有七个点和七条直线。
:::

::: exercise exr:hax-isosceles-converse {level=2}
在希尔伯特平面中，设$ABC$为一个三角形，其在$B$和$C$处的角全等。证明$AB \cong AC$。对三角形$ABC$和$ACB$使用 ASA 判定。
:::

::: exercise exr:hax-summit-angles {level=2}
证明萨奇里四边形$ABCD$的两个顶角全等。先对三角形$DAB$和$CBA$使用 SAS，再使用 SSS。
:::

::: exercise exr:hax-taxicab-circle {level=2}
1. 对$O = (0, 0)$，画出满足$d_T(O, P) = 1$的点$P$的集合。证明它是一个正方形，并求出它的顶点。
2. 找出两个半径为$1$的出租车圆，其圆心不同，却有无穷多个公共点。
:::

::: exercise exr:hax-n-squared {level=2}
证明@prop:hax-finite-affine-counts的第3部分：阶为$n$的仿射平面有$n^2$个点。计算过一个点的所有直线上的点数。
:::

::: exercise exr:hax-crossbar-proof {level=3}
证明@thm:hax-crossbar。取一点$E$，使$A$位于$C$与$E$之间，并将帕斯奇公理应用于三角形$EBC$和直线$AD$。
:::

::: exercise exr:hax-summit-obtuse {level=3}
在具有角的度量的希尔伯特平面中，证明萨奇里四边形的顶角不是钝角。假设对角线$AC$位于$A$和$C$处的角的内部。
:::

::: exercise exr:hax-rectangle {level=3}
在具有角的度量的希尔伯特平面中进行讨论。

1. 假设每个三角形的角和为$180$。证明每一个萨奇里四边形都是矩形。
2. 假设存在一个矩形。证明每个三角形的内角和为$180$。使用@thm:hax-saccheri-legendre以及@thm:hax-parallel-equivalents之前引用的事实。
:::

::: exercise exr:hax-pasch-independent {level=3}
本题说明，帕斯奇公理不能由 I1 至 I3 和 B1 至 B3 推出。取$\mathbb{R}^2$中的点和直线。在由点$P(s) = (s, 1 - s)$组成的直线$m$上，当$\varphi(s)$严格介于$\varphi(r)$与$\varphi(u)$之间时，令$P(s)$介于$P(r)$与$P(u)$之间，其中$\varphi$交换$1$和$3$，其他实数保持不变。在其他每条直线上，保持通常的介于关系。

1. 证明 I1 至 I3 以及 B1 至 B3 成立。
2. 设 $A = (0, 1)$, $B = (0, -1)$, $C = (2, -1)$，且设 $\ell$为$x$轴。证明 $\ell$与线段 $AB$相交，且不与 $AC$或 $BC$相交。
:::

::: exercise exr:hax-separation-collinear {level=3}
完成@thm:hax-plane-separation的证明。设$A$、$B$、$C$是直线$m$上的三个不同点，且都不在$\ell$上，使得$\ell$与线段$AB$和$BC$相交。证明$\ell$不与线段$AC$相交。取点$E$不在$m$上，如同在传递性证明中所做。
:::

::: exercise exr:hax-affine-search {level=3 compute=true}
编写一个程序，找出点集$0, 1, \dots, 8$上所有阶为$3$的仿射平面，并确定它们在同构意义下的个数。然后对阶为$4$的情况同样处理。利用@prop:hax-finite-affine-counts的计数结果来缩小搜索范围，并在开始前尽可能多地固定直线。
:::

::: exercise exr:hax-pasch-interior {level=4 source=pasch1882}
在希尔伯特平面中，设$D$为三角形$ABC$三个角内部的一点。证明：过$D$且不经过顶点的每条直线，恰好与三角形的两条边相交。
:::

::: exercise exr:hax-saccheri-acute {level=4 source=saccheri1733}
在希尔伯特平面中，设$ABCD$是顶角为锐角的萨凯里四边形。证明顶边$CD$比底边$AB$长，即$AB$与$CD$的一部分全等。利用$AB$的中点$M$和$CD$的中点$N$，先证明直线$MN$与两者都垂直。
:::

::: exercise exr:hax-non-archimedean {level=4 source=hilbert1902}
希尔伯特构建了$t$的函数组成的有序域$\Omega(t)$，其中$t$大于每个自然数，且对每个$\omega$都存在$\sqrt{1 + \omega^2}$。赋予@thm:hax-cartesian-model中的定义后，平面$\Omega(t)^2$是一个希尔伯特平面[@hilbert1902，第12节]。

1. 证明对于从$(0, 0)$到$(1, 0)$以及从$(0, 0)$到$(t, 0)$的线段，阿基米德公理不成立。
2. 设$\alpha$为$(0, 0)$处由经过$(1, 0)$和$(t, 1)$的两条射线所构成的角，其切线为$u = 1/t$。已知：切线为$s$的角，与它相邻接上的切线为$\alpha$的角，合起来得到切线为$(s + u)/(1 - su)$的角。证明：对每个$k$，将$k$个$\alpha$角依次并排相接，所得角的切线至多为$2k/t$。
3. 由此推出，这个平面没有角的度数度量。
:::

## 想一想

- 希尔伯特把边角边（SAS）作为公理，而欧几里得通过移动三角形来证明它。关于图形移动的公理该怎样表述？把你的答案与第2章的等距变换作比较。
- 在1882年之前，没有人质疑过帕斯公理，但它却不在欧几里得的公理列表中。为什么一个被所有人使用的陈述会从公理列表中缺失呢？
- 项目：用手算（按巧妙的顺序）或程序，列出费诺平面七个点中所有把直线映为直线的双射。共有多少个？其中有多少个固定某个给定点？
