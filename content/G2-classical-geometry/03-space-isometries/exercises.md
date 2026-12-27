---
title: 练习
---

::: exercise exr:isp-permutation-axis {level=1}
找出每个旋转的轴和角度。

1. 行向量为$(0, 1, 0)$、$(0, 0, 1)$、$(1, 0, 0)$的矩阵。
2. 行向量为$(0, 1, 0)$、$(1, 0, 0)$、$(0, 0, -1)$的矩阵。
:::

::: exercise exr:isp-tetra-dual {level=1}
求顶点为$(1, 1, 1)$、$(1, -1, -1)$、$(-1, 1, -1)$、$(-1, -1, 1)$的四面体四个面的中心。证明这些中心是一个正四面体的顶点，并给出将第一个四面体映到它的缩放因子和矩阵。
:::

::: exercise exr:isp-icosahedron-edges {level=1}
证明：在@thm:isp-five-solids所示的二十面体的每个顶点处，恰好有五个其他顶点的距离为$2$，其余所有顶点间的距离均更大。由此可推得该二十面体有$30$条边和$20$个面，并验证欧拉公式。
:::

::: exercise exr:isp-two-reflections {level=2}
将旋转$(x, y, z) \mapsto (-y, x, z)$写成两个平面反射的乘积。再将螺旋运动$(x, y, z) \mapsto (-y, x, z + 2)$写成四个反射的乘积，并证明三个反射不够。
:::

::: exercise exr:isp-types {level=2}
找出每个等距变换的类型。给出旋转的轴和角度，螺旋运动或旋转反射的轴和角度，以及反射或滑移反射的平面。

1. $(x, y, z) \mapsto (z + 1, x + 1, y + 1)$.
2. $(x, y, z) \mapsto (2 - x, -y, -z)$.
3. $(x, y, z) \mapsto (x + 1, y, -z)$.
4. $(x, y, z) \mapsto (-y, x, -z)$.
:::

::: exercise exr:isp-prism {level=2}
一个盒子有边长为$1$的正方形底面，高为$2$。求它的旋转群和全对称群及其阶数。它们分别是@thm:isp-finite-o3中的哪种类型？
:::

::: exercise exr:isp-octahedral-classes {level=2}
求正八面体群$\mathcal{O}$的共轭类。使用@lem:isp-conjugate，并根据@thm:isp-octahedral的同构关系，将每一类与$S_4$中的循环类型对应起来。
:::

::: exercise exr:isp-rodrigues-111 {level=2}
使用@thm:isp-rodrigues求绕$\mathbf{u} = (1, 1, 1)/\sqrt{3}$旋转$2\pi/3$的矩阵。将其与@ex:isp-cyclic的矩阵$C$比较。旋转$-2\pi/3$是什么？
:::

::: exercise exr:isp-cube-48 {level=2}
证明：立方体$(\pm 1, \pm 1, \pm 1)$的完全对称群是$\mathcal{O} \times \{\pm I\}$，有$48$个元素。其中有多少个是平面反射？有多少个是旋反射？
:::

::: exercise exr:isp-euler-eigen {level=3}
用特征值给出@thm:isp-euler的另一个证明。设$A$在$SO(3)$中。证明$A$的每个复特征值的绝对值都是$1$，且其特征多项式有一个实根。利用三个特征值的乘积证明$1$是特征值。
:::

::: exercise exr:isp-five-solids-unique {level=3}
证明：具有相同施莱夫利符号的两个正多面体相似。将它们缩放至边长相等，将第一个多面体的一个顶点及其棱映射到第二个多面体的对应顶点及棱，然后证明这个等距变换将整个第一个多面体映到第二个多面体上。
:::

::: exercise exr:isp-pole-icosahedron {level=3}
完成@thm:isp-finite-so3中的$(2, 3, 5)$情形。设$\Omega$为$12$极点的轨道。证明对每个$p$∈$\Omega$，有$-p$∈$\Omega$，且其余$10$个点组成两个正五边形，它们所在的两个平面都垂直于$p$。然后证明$\Omega$是正二十面体的顶点集合。
:::

::: exercise exr:isp-trace-class {level=3}
证明：$SO(3)$中的两个元素在$SO(3)$中共轭，当且仅当它们有相同的迹。在群$\mathcal{O}$中是否也如此？在$\mathcal{I}$中呢？
:::

::: exercise exr:isp-full-groups {level=3 compute=true}
使用`Generate`中的`examples/G2/rot3`，取生成元中包含$-I$，列出$\mathcal{I} \times \{\pm I\}$的$120$个元素。按行列式和迹排序。找出$15$个反射及其镜面，并检验其余的对立元素是旋反射。对立方体的完全群的$48$个元素做同样的处理。
:::

::: exercise exr:isp-euler-sphere {level=4 source=euler1776}
欧拉对球面陈述了他的定理：球体绕其中心的每次运动，都有某条直径保持不动。用几何方法证明这个定理，不使用矩阵。设该运动把点$A$移到$B$，把点$B$移到$C$，考察平分弧$AB$和弧$BC$的平面。
:::

::: exercise exr:isp-klein-vertices {level=4 source=klein1884}
克莱因把二十面体放在单位球内，使两个顶点位于两极，并从北极把球体球极投影到复平面上。设$\varepsilon = e^{2\pi i/5}$。证明顶点映到$0$、$\infty$，以及十个点$\varepsilon^\nu(\varepsilon + \varepsilon^4)$和$\varepsilon^\nu(\varepsilon^2 + \varepsilon^3)$，其中$\nu = 0, \ldots, 4$。
:::

::: exercise exr:isp-dihedral-angle {level=4 source=coxeter1973}
考克斯特用$\sin(\delta/2) = \cos(\pi/q) / \sin(\pi/p)$给出正多面体$\{p, q\}$的二面角$\delta$。证明此公式，并计算五种正多面体的$\delta$。用@thm:isp-five-solids的坐标检验你对立方体和正八面体得到的值。
:::

## 讨论

- 螺旋运动没有不动点，但有一条不动直线，即它的轴。哪些空间等距变换有不动直线？哪些有不动点？
- 五个柏拉图立体出现在骰子、分子和病毒中。为什么许多病毒是二十面体形状，而不是立方体形状？
- 项目：制作五个正多面体的纸模型。对每个模型标出旋转轴，并用@prop:isp-order数出旋转的个数。
