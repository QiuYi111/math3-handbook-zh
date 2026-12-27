---
title: 练习
---

::: exercise exr:ipl-reflection-matrix {level=1}
把关于直线$y = 2x + 1$的反射写成公式$(x, y) \mapsto (\ldots, \ldots)$。检验该反射固定$(0, 1)$和$(1, 3)$。
:::

::: exercise exr:ipl-two-meeting {level=1}
设$\ell$为$x$轴，$m$为直线$y = x$。求$\sigma_m \sigma_\ell$和$\sigma_\ell \sigma_m$的表达式，并命名它们。
:::

::: exercise exr:ipl-type {level=1}
找出每种等距变换的类型。若是旋转，给出旋转中心；若是反射或滑动反射，给出反射轴。

1. $(x, y) \mapsto (y, x)$.
2. $(x, y) \mapsto (-x + 4, -y + 2)$.
3. $(x, y) \mapsto (y + 2, x)$.
4. $(x, y) \mapsto (x + 1, y - 3)$.
:::

::: exercise exr:ipl-glide-three {level=2}
将滑动反射 $(x, y) \mapsto (x + 2, -y)$ 表示为三个反射的乘积。证明它不能表示为更少的反射的乘积。能否选择三条镜面，使得其中一条不是 $x$ 轴？
:::

::: exercise exr:ipl-conj-translation {level=2}
证明围绕$O$的旋转不构成$E(2)$的正规子群。求$\rho_{O, \theta}$关于$\tau_{\mathbf{v}}$的共轭。
:::

::: exercise exr:ipl-rotation-centre {level=2}
通过矩阵运算求出$\rho_{(1, 0), \pi/2}\, \rho_{(0, 0), \pi/2}$的类型，再用@prop:ipl-rotation-product验证结果。
:::

::: exercise exr:ipl-similarity-fixed {level=2}
求螺旋相似$z \mapsto (1 + i)z + 2$的比、角度和中心。把它写成$\delta_{c, k} \rho_{c, \theta}$。
:::

::: exercise exr:ipl-segment-isometries {level=2}
设$s$为从$(-1, 0)$到$(1, 0)$的线段。求所有满足$f(s) = s$的等距变换$f$，并证明它们构成一个含四个元素的群。
:::

::: exercise exr:ipl-two-fixed {level=2}
设$f$是固定两个不同点$P$和$Q$的等距变换。证明$f$是恒等变换，或关于直线$PQ$的反射。
:::

::: exercise exr:ipl-three-concurrent {level=3}
设$\ell$、$m$和$n$是经过同一点$P$的三条直线。证明$\sigma_n \sigma_m \sigma_\ell$是关于一条过$P$的直线的反射。对三条平行直线证明同样结论，所得直线与它们平行。
:::

::: exercise exr:ipl-chasles-synthetic {level=3}
设$\ell$、$m$和$n$是三条不共点、也不全平行的直线。不用坐标证明$\sigma_n \sigma_m \sigma_\ell$是滑动反射。利用@prop:ipl-two-reflections中直线对选取的自由度。
:::

::: exercise exr:ipl-dihedral-mirrors {level=3}
设$\ell$和$m$为过$O$且成$\pi/k$角的两条直线，满足$k \ge 2$。证明$\sigma_\ell$和$\sigma_m$生成一个含$2k$个元素的群，且该群是$D_k$阶的二面体群@thm:ipl-leonardo。
:::

::: exercise exr:ipl-finite-order {level=3}
等距变换$f$满足有限阶条件：存在某个$n \ge 1$使$f^n = \mathrm{id}$成立。证明：有限阶的等距变换是恒等变换、反射，或是旋转角为$2\pi$的有理数倍的旋转。
:::

::: exercise exr:ipl-decompose-random {level=3 compute=true}
为`examples/G2/isom`添加一个测试，检查@alg:ipl-decompose对恒等变换返回$0$个反射，对反射返回$1$个反射，对平移或旋转返回$2$个反射，对滑动反射返回$3$个反射。在$1000$个随机反射乘积上运行它，并统计$1$、$2$和$3$个反射的乘积中各类型出现的次数。
:::

::: exercise exr:ipl-chasles-motion {level=4 source=chasles1830}
夏尔的空间定理。设$f(x) = Ax + b$是$\mathbb{R}^3$的等距变换，且$\det A = 1$。证明$f$是平移或螺旋运动：绕一条直线旋转，再沿同一条直线平移。
:::

::: exercise exr:ipl-bounded-orbit {level=4 source=weyl1952}
魏尔解释说，有界图形（如玫瑰花饰）的每个对称都固定它的中心。设$G$是平面上的等距变换群（有限或无限），使某点$P$的轨道$\{ g(P) : g \in G \}$有界。证明$G$中所有元素都固定同一个点。利用包含该轨道的最小闭圆盘，并证明它唯一。
:::

::: exercise exr:ipl-napoleon {level=4 source=coxeter1967}
在三角形$ABC$各边外侧各作一个等边三角形。证明它们的中心构成等边三角形。利用绕这些中心各旋转$2\pi/3$的三个旋转的乘积。
:::

## 谈谈它

- 欧几里得通过将一个三角形移动到另一个三角形上来证明边角边（SAS），而希尔伯特则把边角边作为公理。本章之后，你更喜欢哪一种方法，为什么？
- 墙纸图案沿两个方向重复，饰带图案沿一个方向重复。五种等距变换中，哪些可以成为饰带图案的对称？
- 项目：拍摄一座具有有限对称群的建筑或一株植物的照片，利用@thm:ipl-leonardo求出这个群。
