---
title: G3 中曲面上的向量场
---

G3 用正则曲面上的切向量场证明了庞加莱-霍普夫定理。本节说明它们就是@sec:vff-fields的向量场，并用本章的流来解读 G3 的零点。

## 切向场及其零点 {#sec:vff-link-g3-zeros link=G3}

设$S$是正则曲面。G3 把满足以下条件的映射$\mathbf{w} \colon S \to \mathbb{R}^3$称为$S$上的向量场：在每个$\mathbf{p}$处，$\mathbf{w}(\mathbf{p})$位于该点的切平面内；如果它在每个参数化下的分量都光滑，就称它是光滑的。根据第2章中切平面与$T_{\mathbf{p}}S$的等同，这样的$\mathbf{w}$就是@def:vff-vector-field意义下的向量场。它在图卡$\mathbf{x}^{-1}$中的分量是函数$a$和$b$，满足$\mathbf{w} = a\,\mathbf{x}_u + b\,\mathbf{x}_v$，所以两种光滑性定义一致，如同@prop:vff-restriction所述。G3 中的场正是$S$作为$2$维流形上的光滑向量场。

G3 用场沿小圆的绕数定义了孤立零点的指标（@def:ggb-index）。@fig:vff-singular-points的四个图的指标分别为$1$、$1$、$-1$和$1$：源、汇和中心随圆绕一圈，鞍点则反向绕一圈。庞加莱-霍普夫定理（@thm:ggb-poincare-hopf）表明，在紧致定向曲面上，零点孤立的场的指标之和等于欧拉示性数。

@ex:vff-sphere-rotation的旋转场有两个零点，即两个极点。由@eq:vff-stereographic-rotation及其在坐标卡$\varphi_S$中的类比可知，两者都是中心，每个指标为$1$，因此$1 + 1 = 2 = \chi(S^2)$。环面上的场$\partial/\partial u + \alpha \, \partial/\partial v$没有零点，且$\chi(T^2) = 0$。竖直放置的环面上，高度函数的梯度有四个零点：底部是源，顶部是汇，还有两个鞍点，其和$1 + 1 - 1 - 1 = 0$。

由此得到毛球定理（@thm:ggb-hairy-ball）：$S^2$上的每个场都有零点。@prop:vff-odd-spheres中的奇数维球面说明维数很重要。第10章对每个偶数维球面证明这个定理，用的是对映映射的度，而不是曲率。
