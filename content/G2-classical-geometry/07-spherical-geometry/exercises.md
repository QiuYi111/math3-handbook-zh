---
title: 练习
---

::: exercise exr:sph-new-york-madrid {level=1}
纽约的纬度是$40.7128^\circ$N，经度是$74.0060^\circ$W；马德里的纬度是$40.4168^\circ$N，经度是$3.7038^\circ$W。求在半径为$6371$公里的球面上两地之间的距离。
:::

::: exercise exr:sph-three-right {level=1}
一个球面三角形有三个直角。求它的边和面积。它覆盖了球面的几分之几？
:::

::: exercise exr:sph-polar-octant {level=1}
求八分之一三角形的极三角形，其顶点为$e_1$、$e_2$、$e_3$。验证@prop:sph-polar-duality是否成立。
:::

::: exercise exr:sph-cosines-dot {level=2}
证明：对$\mathbb{R}^3$中的向量，有$\langle p \times q, r \times s \rangle = \langle p, r \rangle \langle q, s \rangle - \langle p, s \rangle \langle q, r \rangle$。把它用于法向量$C \times A$和$C \times B$，并再次证明@thm:sph-law-cosines。
:::

::: exercise exr:sph-law-sines {level=2}
设$ABC$为球面三角形，$\Delta$为@thm:sph-law-sines的证明中的那个数。证明$\Delta$是$A$、$B$、$C$两两内积所成矩阵的行列式。由此推出$|\det(A, B, C)| = \sin a \sin b \sin C$。
:::

::: exercise exr:sph-small-cosines {level=2}
等边球面三角形有一条边长为$a$，一个角为$A$。证明$\cos A = \cos a / (1 + \cos a)$。求当$a \to 0$时$A$的极限，这时边长满足$A = \pi/2$；再求当$a \to 2\pi/3$时$A$的极限。
:::

::: exercise exr:sph-stereo-angles {level=2}
1. 设$C$是一条不经过$N$的大圆。证明它的像$s(C)$与单位圆交于两个对径点。
2. 求大圆$x_1 = x_3$的像。
3. 证明子午线的像和纬线的像以直角相交，正如@thm:sph-stereographic-conformal所预测的那样。
:::

::: exercise exr:sph-pentagon {level=2}
正球面五边形有五条相等的边和五个相等的角$\alpha$，并且位于一个半球内。当$\alpha = 2\pi/3$时求它的面积。证明每个正球面五边形都满足$\alpha > 3\pi/5$。与平面情形比较。
:::

::: exercise exr:sph-stereo-antipode {level=2}
证明@sec:sph-stereographic最后一节中的两个公式：$s(-x) = -1/\overline{s(x)}$，并证明赤道的反射变为$z \mapsto 1/\bar{z}$。说明映射$z \mapsto -1/\bar{z}$没有不动点，并借助球面加以解释。
:::

::: exercise exr:sph-fix-three {level=3}
1. 证明：若一个球面等距变换固定三个不在同一个大圆上的点，则该变换是恒等变换。
2. 设$x$和$y$是$S^2$中的点，且$y \ne \pm x$。证明：固定$x$和$y$的等距变换要么是恒等变换，要么是关于经过$x$和$y$的大圆的反射。利用对$A \in \mathrm{O}(3)$成立的$A(p \times q) = \det(A) \, (Ap \times Aq)$。
:::

::: exercise exr:sph-twelve-pentagons {level=3}
球面被$F$个全等的正球面五边形覆盖，这些五边形沿边相接，每个顶点处有三个五边形相会。用两种方法证明$F = 12$：一种用@thm:sph-girard，一种用@thm:sph-legendre-euler。哪种多面体能给出这样的覆盖？
:::

::: exercise exr:sph-angle-sum-range {level=3}
证明每个球面三角形的内角和位于开区间$(\pi, 3\pi)$内。利用等边三角形说明该区间内的每一个值均可实现。
:::

::: exercise exr:sph-two-reflections {level=3}
两个大圆在$u$和$-u$相交，夹角为$\theta$。证明它们的反射的乘积是关于通过$u$的轴的旋转，旋转角为$2\theta$。推论：球面上的每一个旋转都是两个反射的乘积。
:::

::: exercise exr:sph-solve-sas {level=3 compute=true}
编写一个程序，用球面三角形的两条边$b$、$c$和它们之间的角$A$求解这个球面三角形。程序返回$a$、$B$、$C$以及面积。用$b = 60^\circ$、$c = 80^\circ$和$A = 50^\circ$求解这个三角形。为什么在这里用正弦定理求$B$和$C$不合适？
:::

::: exercise exr:sph-girard-invention {level=4 source=girard1629}
阿尔伯特·吉拉德在1629年以比例的形式表述了他的定理：球面三角形的面积与半球面的面积之比，等于它的内角和超过两个直角的部分与四个直角之比。

1. 证明这个比例就是@thm:sph-girard。
2. 对位于半球内、有$n$条边的凸球面多边形，陈述并证明相同的比例关系。
3. 用它来求顶点为$(\pm 1, \pm 1, 1)/\sqrt{3}$的球面正方形的面积。
:::

::: exercise exr:sph-legendre-euler {level=4 source=legendre1794}
勒让德对@thm:sph-legendre-euler的证明是将多面体从它内部的一点$O$投影得到的。

1. 证明：对每个具有一点$O$的多面体，该证明都成立，只要从$O$引出的每条射线恰好与边界相交一次，且没有任何面位于通过$O$的平面内。
2. 一个相框是由开有方孔的方板加厚而成的多面体。证明：当每个面都是四边形时，它有$V = 16$、$E = 32$和$F = 16$。证明中的哪一步失效了？
:::

::: exercise exr:sph-euler-trig {level=4 source=euler1782}
欧拉于1782年从几个基本原理推导出球面三角形的公式。设$ABC$为一个球面三角形，其角为$C = \pi/2$，且各边小于$\pi/2$。证明直角三角形的公式：
$$\cos c = \cos a \cos b, \quad \sin a = \sin c \sin A, \quad \tan b = \tan c \cos A, \quad \tan a = \sin b \tan A.$$
然后通过将$a$与$b$互换、将$A$与$B$互换，找出每种类型的其他公式。
:::

## 讨论一下

- 在球面上，三角形的角和等于其面积。若角和小于$\pi$会说明什么？参考第十章进行比较。
- 哪些地球地图能将大圆表示为直线？哪些地图能将方位线表示为直线？是否存在一种地图同时满足这两种情况？
