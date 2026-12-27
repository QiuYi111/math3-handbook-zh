---
title: 初步推论
---

两个人给同一个环面作三角剖分，一人用由$40$个三角形组成的网格，另一人用$14$个三角形、七个顶点。他们得到的$V - E + F$一定相同吗？@sec:ggb-euler-characteristic中的细分操作回答不了这个问题，但高斯-博内定理可以：两种计数都等于$\frac{1}{2\pi}\iint K\,dA$，而环面并不知道我们选择了哪种三角剖分。

## 一个区域的欧拉示性数

::: theorem thm:ggb-chi-invariant (欧拉示性数与三角剖分无关)
设$R$是定向曲面的一个正则区域。则$R$的所有三角剖分具有相同的欧拉示性数。如果$\varphi$从包含$R$的开集到另一定向曲面的开集的微分同胚，那么$\varphi(R)$是一个正则区域，且具有相同的欧拉示性数。
:::

::: proof
由@thm:ggb-gauss-bonnet-region，$2\pi\chi(\mathcal{T})$等于@eq:ggb-gauss-bonnet-region的左边，它只依赖$R$和$S$的定向，而不依赖$\mathcal{T}$。所以对所有$\mathcal{T}$，$\chi(\mathcal{T})$都相同。

对于第二条结论，设$\mathcal{T}$是$R$的一个三角剖分。$\mathcal{T}$的一个三角形$T$是$\mathbf{x}(D)$，其中$\mathbf{x}$是正向坐标卡，$D$是平面中的区域，如@def:lgb-simple-region所述。于是$\varphi \circ \mathbf{x}$是像曲面的一个坐标卡；如果它不是正向的，交换$u$和$v$，并关于对角线反射$D$，它就变为正向的。由于$d\varphi$是一一的，$T$的边界的像是闭曲线，其各边属于$C^2$类且速度非零，所以改用弧长参数后，它是曲线多边形。它没有尖点，因为$d\varphi$把相反的两个向量映为相反的向量，把不相反的两个向量映为不相反的向量。所以$\varphi(T)$是一个三角形。映射$\varphi$是一一的，所以它保持@def:ggb-triangulation中的条件，并且$\varphi(\mathcal{T})$是$\varphi(R)$的一个三角剖分，具有相同的$V$、$E$和$F$。同样，$\varphi$把$R$的边界曲线映为曲线多边形，所以$\varphi(R)$是正则区域。
:::

所以我们可以写出$\chi(R)$，即正则区域$R$的欧拉示性数，并写出$\chi(S)$，即紧致曲面的欧拉示性数。每个曲面都有三角剖分（@thm:ggb-triangulations-exist），所以$\chi(S)$总有定义。全局高斯-博内定理现在可以写成
$$ \iint_S K\,dA = 2\pi\chi(S) . $$
同一个数$\chi(S)$在仅仅连续的同胚下也有定义，并且保持不变。它的证明需要第G5卷中的同调理论，此处不予给出。

与球面微分同胚的曲面（例如任何椭球面）由该定理的第二条结论有$\chi = 2$。

## 球面型与环面型曲面

::: proposition prop:ggb-torus-total (环面的总曲率)
设$S$为紧致定向曲面。如果$S$与单位球面微分同胚，那么$\iint_S K\,dA = 4\pi$。如果$S$与旋转环面微分同胚，那么$\iint_S K\,dA = 0$，并且$S$上既有满足$K > 0$的点，也有满足$K < 0$的点。
:::

::: proof
由@thm:ggb-chi-invariant，第一种情形有$\chi(S) = 2$，第二种情形有$\chi(S) = 0$，而@thm:ggb-gauss-bonnet给出总曲率$4\pi$和$0$。在第二种情形，由@thm:gcv-compact-elliptic，$S$上存在一点满足$K > 0$。因为$K$是连续的，所以在这个点的某个邻域内$K > 0$。如果处处有$K \ge 0$，总曲率就会为正，而不是$0$。所以某处有$K < 0$。
:::

同样的论证能推出更多结论。在紧致曲面$K$上，不可能处处$\le 0$（@thm:gcv-compact-elliptic）。所以若$\chi(S) \le 0$，则总曲率$2\pi\chi(S) \le 0$迫使某处有$K < 0$。如果处处有$K > 0$，那么$2\pi\chi(S) > 0$，因此$\chi(S) \ge 1$。由@sec:ggb-genus可知，$\chi(S)$是偶数，且至多为$2$，所以此时$\chi(S) = 2$。

## 以测地线为边界的区域

该区域的定理给出关于闭测地线的结论。闭测地线是一条光滑闭曲线$\boldsymbol{\gamma}$，满足$\kappa_g = 0$，所以它对@eq:ggb-gauss-bonnet-region没有贡献。

::: example ex:ggb-geodesic-regions (以测地线为边界的区域)
1. 由无顶点的闭测地线围成的简单区域有$\iint_R K\,dA = 2\pi$。在单位球面上，这就是由大圆围成的半球。
2. 由两条无顶点的闭测地线围成的带状区域有$\chi = 0$，所以$\iint_R K\,dA = 0$。在圆柱面$x^2 + y^2 = 1$上，两条水平圆之间的带状区域就是这样的带状区域，其中$K = 0$。在处处满足$K < 0$的曲面上，不存在这样的带状区域。
3. 由测地多边形围成的简单区域，若有$k$个顶点，则有$\iint_R K\,dA = 2\pi - \sum \theta_l$。当$k = 2$时，该多边形是二边形；而在满足$K \le 0$的曲面上，这种情况不可能，因为$\theta_1 + \theta_2 < 2\pi$。这就是上一章@prop:lgb-no-digon中的结论。
:::

::: pitfall pit:ggb-region-not-simple
只有一个边界曲线的正则区域不必是简单区域，这时@ex:ggb-geodesic-regions的第1项不成立。设$D$是旋转环面上的一个小简单区域，其边界光滑；设$R$为环面的其余部分再加上$D$的边界。那么$R$有一条边界曲线，即$D$的边界反向走。把$R$和$D$的@eq:ggb-gauss-bonnet-region相加：$\kappa_g$的积分相消，而$K$的积分相加得到$0$。所以$2\pi\chi(R) + 2\pi = 0$，并且$\chi(R) = -1$。对$R$而言，@eq:ggb-gauss-bonnet-region的左边是$-2\pi$，而不是$2\pi$。要始终使用带有$\chi(R)$的一般规则。
:::

::: example ex:ggb-annulus-disc (平面中的圆盘与圆环)
平面有$K = 0$。圆盘$x^2 + y^2 \le r^2$的边界满足$\kappa_g = 1/r$，长度为$2\pi r$，所以@eq:ggb-gauss-bonnet-region的左边是$2\pi$，并且$\chi = 1$。圆环$r_1^2 \le x^2 + y^2 \le r_2^2$的外圆逆时针走，$\kappa_g = 1/r_2$；内圆顺时针走，$\kappa_g = -1/r_1$。左边是$2\pi - 2\pi = 0$，所以$\chi = 0$。有$k$个孔的圆盘，按同样的计数有$\chi = 1 - k$。
:::

::: check chk:ggb-consequences
1. 一个紧致曲面$S$满足$\iint_S K\,dA = 4\pi$。求$\chi(S)$。
2. 单位球面的一个正则区域有$\chi = 0$，并有两条无顶点的边界曲线；沿这两条曲线，$\int \kappa_g\,ds = -\pi$。求它的面积。
3. 当$\chi(S) = 2$时，为什么$\chi(S) \le 0$的论证不能说明某处有$K < 0$？
:::
