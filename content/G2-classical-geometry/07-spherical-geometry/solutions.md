---
title: 答案与解法
---

## 自我检测

::: answer chk:sph-great-circles
1. $\arccos(1/\sqrt{2}) = \pi/4$ 和 $\arccos(-1) = \pi$。
2. $(1, 0, 0) \times (0, 0, 1) = (0, -1, 0)$，所以极点是$\pm(0, 1, 0)$和$x_2 = 0$。
3. 极点是$e_3$和$e_1$，且$e_3 \times e_1 = e_2$。这两个圆相交于$(0, \pm 1, 0)$。
:::

::: answer chk:sph-isometries
1. 极点是$n = (1, -1, 0)/\sqrt{2}$，且$\sigma(x_1, x_2, x_3) = (x_2, x_1, x_3)$。镜面是大圆$x_1 = x_2$。
2. 不能，因为$-I$没有不动点。它是关于$x_1 = 0$、$x_2 = 0$和$x_3 = 0$的反射的乘积，且需要三个，因为$\det(-I) = -1$。
3. 关于赤道的反射，正如@thm:sph-three-reflections的证明中那样。
:::

::: answer chk:sph-trigonometry
1. $\cos(\pi/3) = \cos^2(\pi/3) + \sin^2(\pi/3) \cos A$给出$1/2 = 1/4 + (3/4) \cos A$，所以$\cos A = 1/3$和$A \approx 70.5^\circ$。
2. 由@prop:sph-polar-duality，三边分别为$\pi - \pi/2 = \pi/2$、$\pi/2$和$\pi - \pi/3 = 2\pi/3$。
3. 在$A$处的对偶定理给出$0 = \sin C \cos a$，所以$a = \pi/2$，同样地$b = \pi/2$。
:::

::: answer chk:sph-area
1. 它的面积是$2\pi/3$，等于$4\pi$的六分之一。
2. $\pi/2 + \pi/3 + \pi/4 - \pi = \pi/12$.
3. 不能。内角和会是$\pi$，所以由@thm:sph-girard，面积会是$0$。
:::

::: answer chk:sph-stereographic
1. $(1, 0)$、$(0, 0)$和$(0, 3)$，因为$1 - 4/5 = 1/5$。
2. 赤道对应单位圆，经线对应通过$0$的一条直线，因为它是通过$N$的圆。
3. 由$r^2 = 2$得$(2, 2, 1)/3$。
:::

::: answer chk:sph-elliptic
1. 内积是 $-1/\sqrt{2}$，其绝对值是 $1/\sqrt{2}$，距离是 $\pi/4$。
2. 极点$(1, 0, 0)$和$(0, 1, -1)$的叉积给出$\pm (0, 1, 1)/\sqrt{2}$。
3. 最大距离是$\pi/2$，例如$e_1$和$e_2$两点的距离。
:::

::: answer chk:sph-compute
1. 反余弦在角度接近$0$和$\pi$时损失精度，而且切向量需要归一化。
2. 赤道是一个大圆，也是一个方位角为$90^\circ$的方位线，因此两者距离均为$6371 \cdot \pi/2 \approx 10008$公里。
3. 中点分别是$(1, 1, 0)/\sqrt{2}$、$(0, 1, 1)/\sqrt{2}$和$(1, 0, 1)/\sqrt{2}$，每两个之间的距离是$1$。
:::

## 练习题

::: solution exr:sph-new-york-madrid
两个点的内积是 $0.6174$，因此距离是 $\arccos 0.6174 = 0.9054$，即 $51.87^\circ$，或 $6371 \cdot 0.9054 \approx 5768$ 公里。
:::

::: solution exr:sph-three-right
由@thm:sph-dual-law-cosines，$\cos a = (\cos A + \cos B \cos C)/(\sin B \sin C) = 0$，所以$a = b = c = \pi/2$。由@thm:sph-girard，面积是$3\pi/2 - \pi = \pi/2$，是球面的八分之一。
:::

::: solution exr:sph-polar-octant
与$e_2$和$e_3$垂直且具有$\langle A', e_1 \rangle > 0$的单位向量是$e_1$。因此，八面体三角形就是其极三角形，而且确实$\pi - \pi/2 = \pi/2$。
:::

::: hint exr:sph-cosines-dot
写出$\langle p \times q, r \times s \rangle = \langle p, q \times (r \times s) \rangle$，并展开$q \times (r \times s) = \langle q, s \rangle r - \langle q, r \rangle s$。对于法向量，有$\langle C \times A, C \times B \rangle = \cos c - \cos a \cos b$，又有$|C \times A| = \sin b$，$|C \times B| = \sin a$，而法向量之间的夹角是$C$。
:::

::: hint exr:sph-law-sines
将对角线元素为$1$、其余元素为$\cos a$、$\cos b$、$\cos c$的矩阵的行列式展开。该矩阵是$N^{\mathsf{T}} N$，其中$N$的列分别为$A$、$B$、$C$，因此$\Delta = \det(N)^2$。@thm:sph-law-sines的证明给出$\Delta = \sin^2 a \sin^2 b \sin^2 C$。
:::

::: hint exr:sph-small-cosines
余弦定理给出$\cos a = \cos^2 a + \sin^2 a \cos A$，以及$\sin^2 a = (1 - \cos a)(1 + \cos a)$。极限是$\pi/3$和$\pi$，且$A = \pi/2$适用于$a = \pi/2$。
:::

::: solution exr:sph-stereo-angles
1. 圆$C$与赤道相交于两个对径点$\pm w$，而$s$保持赤道不变。
2. 这里 $\alpha = 1/\sqrt{2}$，$\beta = 0$，$\gamma = -1/\sqrt{2}$，$h = 0$。由 @thm:sph-stereographic-circles可知，像是一个圆心为 $(1, 0)$、半径为 $\sqrt{2}$的圆。它经过 $(0, \pm 1)$。
3. 一条经线映为经过$0$的一条直线，一条纬线$x_3 = h$映为圆心为$0$的圆。它们相交成直角。
:::

::: solution exr:sph-pentagon
从五边形的一个顶点引弧，将它分成三个三角形。由@thm:sph-girard可知，它的面积是$5\alpha - 3\pi$，当$\alpha = 2\pi/3$时这等于$\pi/3$。面积为正，所以$\alpha > 3\pi/5 = 108^\circ$，即平面正五边形的内角。
:::

::: hint exr:sph-stereo-antipode
利用$|z|^2 = (1 + x_3)/(1 - x_3)$，所以$1/\bar{z} = z/|z|^2 = (x_1 + i x_2)/(1 + x_3)$。$z \mapsto -1/\bar{z}$若有不点不动，就应有$|z|^2 = -1$；而对径映射也没有不动点。
:::

::: hint exr:sph-fix-three
(1) 由@thm:sph-isometries可知，该等距变换是一个矩阵$A$，它固定一组基，所以$A = I$。(2) 设$w = x \times y$，则$A w = \det(A) \, w$。若$\det A = 1$，用(1)。若$\det A = -1$，则$A$在$x$、$y$、$w$上与极点为$w/|w|$的反射一致。
:::

::: hint exr:sph-twelve-pentagons
每个角都是$2\pi/3$，所以由@exr:sph-pentagon可知每个五边形的面积是$\pi/3$，并且$F \pi/3 = 4\pi$。对欧拉公式，数出$E = 5F/2$和$V = 5F/3$，所以$F/6 = 2$。正十二面体给出这个覆盖。
:::

::: hint exr:sph-angle-sum-range
半球$\langle x, A' \rangle \ge 0$是证明@thm:sph-girard中的$T$、$T_B$、$T_C$和$-T_A$的并集，因此$\operatorname{area}(T) < 2\pi$。对于这些取值，利用@exr:sph-small-cosines：边长为$a$的等边三角形在$0 < a < 2\pi/3$时存在，且它的角遍历$(\pi/3, \pi)$。
:::

::: hint exr:sph-two-reflections
两次反射都固定$u$，并把垂直于$u$的平面$P$映到自身。在$P$中，它们是关于过$0$的两条直线的反射，两线夹角为$\theta$，它们的乘积是旋转，旋转角为$2\theta$。反过来，取过该轴、夹角为一半的两个大圆。
:::

::: hint exr:sph-solve-sas
用@thm:sph-law-cosines求$a$。然后对同一法则解出$\cos B$和$\cos C$，用 arccos 求$B$和$C$。该三角形有$a = 50.58^\circ$、$B = 59.18^\circ$、$C = 102.42^\circ$，面积为$0.5516$。正弦定理只给出$\sin C$，arcsin 给出$C = 77.58^\circ$，因为$C$与$\pi - C$的正弦相同。真实的角$C$是钝角。
:::

::: hint exr:sph-girard-invention
(1) 半球的面积为$2\pi$，四个直角之和为$2\pi$。(2) 把多边形分成$n - 2$个三角形：其面积等于内角和减去$(n - 2)\pi$。(3) 正方形是该立方体从其中心投影得到的一个面，面积为$4\pi/6$，四个角均为$2\pi/3$。
:::

::: hint exr:sph-legendre-euler
(1) 每个面都映为一个凸球面多边形，这些像恰好覆盖球面一次。(2) 该框架有$8 + 8$个顶点、$16$个四边形面、$12 + 12 + 8$条棱。没有任何一点$O$能沿与边界恰交一次的射线看到整个边界。
:::

::: hint exr:sph-euler-trig
前两题，将$\cos C = 0$和$\sin C = 1$代入余弦定理与正弦定理。第三题，将$\cos a = \cos c / \cos b$代入$A$处的余弦定理，并使用$1 - \cos^2 b = \sin^2 b$。第四题，写出$\tan A = \sin A / \cos A$，并使用前三个公式。
:::
