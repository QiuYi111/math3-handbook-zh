---
title: 面积
---

球面三角形的面积只取决于它的角。我们从微积分中取关于面积的三个事实：

- 整个球的表面积是$4\pi$，正如阿基米德所证明的[@heath1897]；
- 面积可加：如果两个区域只沿弧相接，它们并集的面积等于面积之和，而一条弧的面积为$0$；
- 一个等距变换保持面积。

由可加性可知，一个区域若包含在另一个区域内部，其面积不大于后者的面积。

## 月牙形

两条大圆都经过点$x$，也都在$-x$相交，它们把球面分成四个月牙形，如@fig:sph-lune所示。

::: definition def:sph-lune (月牙形)
**月牙形**是从点$x$到其对径点$-x$的两条半大圆之间的区域。它的角是在$x$处两条半大圆的夹角$\theta$，其中$0 < \theta < 2\pi$。
:::

::: lean def:sph-lune
:::

::: figure fig:sph-lune {fig=g2-sph-lune width=0.38}
角为$\theta$、介于北极$N$和南极$-N$之间的月牙形。它的面积是$2\theta$。
:::

::: proposition prop:sph-lune-area (月牙的面积) {lean="none: the proof needs the area measure on the sphere, and it is long"}
角为$\theta$的月牙形面积是$2\theta$。
:::

::: proof
旋转可以把任意月牙形移到角度相同的任意月牙形上，所以月牙形的面积只取决于它的角，是其角的函数$f(\theta)$。

把角分别为$\theta$和$\varphi$的两个月牙形并排放置，拼成一个角为$\theta + \varphi$的月牙形，所以当$\theta + \varphi < 2\pi$时，$f(\theta + \varphi) = f(\theta) + f(\varphi)$。角为$2\pi/n$、夹在$n$条经线之间的月牙形，沿角$2\pi k/n$覆盖整个球面且只沿弧相接，所以$n f(2\pi/n) = 4\pi$。再由可加性得，当$0 < k < n$时，$f(2\pi k/n) = 4\pi k/n$。

函数$f$递增，因为一个角更大的月牙形包含任何一个顶点相同、有一条公共边、角更小的月牙形。对每个$\theta$和每个$n$，选取$k$，使得$2\pi k/n \le \theta < 2\pi (k + 1)/n$。则$4\pi k/n \le f(\theta) \le 4\pi(k + 1)/n$。两端之差都在$2\theta$的$4\pi/n$以内，而$n$是任意的，所以$f(\theta) = 2\theta$。
:::

## 吉拉德定理

球面三角形$ABC$围成区域$T$，由这样的点组成：它们与各边的对角顶点位于每条边所在直线的同一侧。对@def:sph-polar-triangle的极三角形，有
$$T = \{ x \in S^2 : \langle x, A' \rangle \ge 0, \ \langle x, B' \rangle \ge 0, \ \langle x, C' \rangle \ge 0 \}.$$
三角形的面积是$T$的面积。

::: definition def:sph-excess (球面角盈)
角度为$A$、$B$、$C$的三角形的**球面角盈**是$A + B + C - \pi$。
:::

::: lean def:sph-excess
:::

::: theorem thm:sph-girard (吉拉德定理) {lean="none: the proof needs the area of a lune, which this library has not stated yet"}
球面三角形的面积等于它的球面角盈：
$$\operatorname{area}(T) = A + B + C - \pi.$$
:::

这个命题称为**吉拉德定理**。@fig:sph-girard给出了证明。

::: proof
三角形三条边所在的大圆把球面分成八个三角形。不在这些圆上的点$x$对应$\langle x, A' \rangle$、$\langle x, B' \rangle$、$\langle x, C' \rangle$这三个符号的取值，每个区域有一套符号。三角形$T$的符号是$(+, +, +)$。设$T_A$、$T_B$、$T_C$分别为符号是$(-, +, +)$、$(+, -, +)$、$(+, +, -)$的区域。对径映射把三个符号都改变，所以其余四个区域是$-T$、$-T_A$、$-T_B$、$-T_C$。

满足$\langle x, B' \rangle \ge 0$与$\langle x, C' \rangle \ge 0$的区域，是$A$处由经过$B$的半圆和经过$C$的半圆围成的月形，夹角为$A$。它是$T$与$T_A$的并集。由@prop:sph-lune-area及其在$B$和$C$处的类似结论可得
$$\operatorname{area}(T) + \operatorname{area}(T_A) = 2A, \quad \operatorname{area}(T) + \operatorname{area}(T_B) = 2B, \quad \operatorname{area}(T) + \operatorname{area}(T_C) = 2C.$$
八个区域覆盖整个球面，且反点映射是等距变换，所以
$$2 \bigl( \operatorname{area}(T) + \operatorname{area}(T_A) + \operatorname{area}(T_B) + \operatorname{area}(T_C) \bigr) = 4\pi.$$
把三个月形的方程相加，再用最后一个方程，得到$2 \operatorname{area}(T) + 2\pi = 2(A + B + C)$。
:::

::: figure fig:sph-girard {fig=g2-sph-girard width=0.5}
三角形$T$三条边所在的大圆把球面分成$T$、三个相邻三角形$T_A$、$T_B$、$T_C$，以及这四个三角形的对径三角形。以$A$为顶点的月形（浅色阴影）是$T$与$T_A$的并集。
:::

每个球面三角形的内角和都大于$\pi$，因为它的面积为正；小三角形的内角和接近$\pi$。在半径为$R$的球面上，面积是$R^2(A + B + C - \pi)$。

## 没有相似三角形

::: corollary cor:sph-no-similar (角相等则三角形全等) {lean="none: the proof needs the dual law of cosines, which this library has not stated yet"}
如果两个球面三角形$ABC$和$A_1 B_1 C_1$在对应顶点处的角相等，那么球面上的一个等距变换将$A$、$B$、$C$映射到$A_1$、$B_1$、$C_1$。
:::

::: proof
由@thm:sph-dual-law-cosines可知$\cos a = (\cos A + \cos B \cos C)/(\sin B \sin C)$，对$b$和$c$也有同样结论。所以两个三角形的对应边相等。设$N$和$N_1$为分别以$A, B, C$和$A_1, B_1, C_1$为列的矩阵。矩阵$N^{\mathsf{T}} N$的对角元都是$1$，其余元素是相应边的余弦，所以$N^{\mathsf{T}} N = N_1^{\mathsf{T}} N_1$。设$Q = N_1 N^{-1}$。则
$$Q^{\mathsf{T}} Q = N^{-\mathsf{T}} N_1^{\mathsf{T}} N_1 N^{-1} = N^{-\mathsf{T}} N^{\mathsf{T}} N N^{-1} = I,$$
所以$Q$是正交矩阵，且$Q$把$A$、$B$、$C$分别映到$A_1$、$B_1$、$C_1$。
:::

比较@thm:hax-parallel-equivalents：球面上没有平行线，也没有大小不同的相似三角形。

## 欧拉公式

阿德里安-马里·勒让德（Adrien-Marie Legendre）在1794年用吉拉德定理证明了欧拉多面体公式[@legendre1794]。球面上位于一个半球内的凸 $n$ 边形，从一个顶点引弧把它分成$n - 2$个三角形。这些三角形的角加起来正好是原多边形的内角。所以由@thm:sph-girard可知，它的面积等于内角和减去$(n - 2)\pi$。

::: theorem thm:sph-legendre-euler (欧拉公式) {lean="none: the statement uses the vertices, edges and faces of a convex polyhedron, which this library has not defined yet"}
一个凸多面体有$V$个顶点、$E$条边和$F$个面，满足$V - E + F = 2$。
:::

::: proof
平移多面体，使其内部包含$0$。映射$x \mapsto x / |x|$把它的边界一一对应地映到球面上。一条边和点$0$确定一个过$0$的平面，所以每条边映成一段大圆弧。有$n$条边的面映成有$n$条边的凸球面多边形。各面的像覆盖球面，且只在弧上相交。把所有面的面积相加：
$$4\pi = \sum_{\text{faces}} \bigl( \text{angle sum} - (n - 2)\pi \bigr).$$
在每个顶点处，各个面的内角之和为$2\pi$，因为各面的像填满了该顶点的像的邻域。所以所有内角的总和是$2\pi V$。每条边属于两个面，所以$n$加起来等于$2E$，而$2\pi$的项加起来等于$2\pi F$。由此得$4\pi = 2\pi V - 2\pi E + 2\pi F$。两边除以$2\pi$。
:::

莱昂哈德·欧拉在1758年给出了这个公式[@euler1758]。这个证明表明，它是关于球面的事实，而不是关于平面面的事实。

::: check chk:sph-area
1. 一个月的月形的角为$\pi/3$。它覆盖球面的几分之几？
2. 一个球面三角形的三个角分别是$\pi/2$、$\pi/3$和$\pi/4$。求它的面积。
3. 一个球面三角形能有$\pi/2$、$\pi/4$、$\pi/4$这三个角吗？
:::
