---
title: 补充阅读
---

## 历史

让-维克多·彭赛列在1822年的著作中研究了中心投影下保持不变的图形性质[@poncelet1822]。他把无穷远点和虚点当作普通点使用。奥古斯特·费迪南德·莫比乌斯在1827年用三角形三个顶点上的三个权重来描述平面上的每个点[@mobius1827]。只有权重的比值有意义，因此这些坐标是齐次坐标，@fig:pvar-five的(b)部分展示了它们。尤利乌斯·普吕克尔在其1835年的书中用三个线性函数的值作为坐标，并把它们应用于次数为$3$的曲线[@plucker1835]。1865年，他用六个齐次坐标来描述空间中的一条直线[@plucker1865]。

## 它去了哪里

第三章定义射影簇之间的映射，并证明二次曲线$xz = y^2$与一条直线同构。第六章研究平面曲线的奇点，尖点就是其中一种。第七章完成@prop:pvar-line-hypersurface的证明：两条没有公共成分、次数分别为$d$和$e$的平面曲线在$de$个点相交，并按重数计数。第十章把$\mathbb{P}^3$中的直线构成一个射影簇，在那里@exr:pvar-transversals中的三条异面直线再次出现。

G2 经典几何一课用图形和公理讨论射影平面，其第八章证明了（普吕克尔—）帕普斯定理@exr:pvar-pappus。该书第六章和第九章的圆锥曲线是本书中代数簇的最早例子。T4 椭圆曲线用射影平面研究三次曲线，其无穷远点$[0 : 1 : 0]$是群律的零元。

在 Mathlib [@mathlib2026] 中，射影空间是`Projectivization`，形式是`MvPolynomial.IsHomogeneous`。@lem:pvar-radical是`Ideal.IsHomogeneous.radical`。该库中还没有以这种形式存在的@thm:pvar-nullstellensatz。

## 其他书籍

Reid 从平面圆锥曲线和过五点的圆锥曲线讲起，并在第5节转向射影簇[@reid1988]。Shafarevich 在第一章第4节把射影簇及其开子集放在一起讨论[@shafarevich2013]。[@harris1992]的第1讲包含扭曲三次曲线和@exr:pvar-rational-normal-curve定理。Hartshorne 的小册子[@hartshorne1967]从公理出发构造射影平面，并证明了@exr:pvar-pappus定理。Fulton 在第四章讨论射影簇，在第五章讨论射影平面曲线的贝祖定理，并给出数百道习题[@fulton1969]。
