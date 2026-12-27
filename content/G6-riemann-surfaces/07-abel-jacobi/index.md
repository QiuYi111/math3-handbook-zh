---
title: 阿贝尔-雅可比定理
---

在环面$\mathbb{C}/\Lambda$上，微分$dz$没有零点，且从基点到$p$的积分会还原出$p$本身，只在相差一个周期的意义下成立。@fig:ajac-opening说明了这一点。亏格为$g$的曲面有$g$个线性无关的全纯微分。它们的积分合起来给出$\mathbb{C}^g$中的一个向量，该向量只相差一个周期格，因此给出一个从该曲面到复维数为$g$的环面的映射，即雅可比簇。这个映射告诉我们哪些次数为$0$的除子是函数的除子。第5章对$g \geq 2$的情形没有回答这个问题。

::: figure fig:ajac-opening {fig=g6-ajac-opening width=1}
$dz$在环面$\mathbb{C}/(\mathbb{Z} + \tau\mathbb{Z})$上的积分。(a) 环面上从$p_0$到$p$的两条路径。实线路径较短。虚线路径绕环面一圈后才到达$p$。(b) 两条路径提升到平面后，终点相差一个周期$1$。因此$\int_{p_0}^p dz$只在相差一个周期的意义下确定，而模$\Lambda$等于$p - p_0$。
:::

第7.1至7.3节讨论环面、一种标准的$2g$同调循环的选择，以及周期之间的关系。第7.4节定义雅可比簇和阿贝尔-雅可比映射。第7.5节证明阿贝尔定理，第7.6节证明反演定理，并证明亏格为$1$的每个紧致曲面都是环面。第7.7节构造周期矩阵的θ函数，第7.8节与椭圆曲线建立联系。

## 目标

学完本章后，你可以：

- 求同调循环的交数，并求$y^2 = h(x)$的典范同调基；
- 推导双线性关系，并证明周期矩阵是对称的，且其虚部为正定。
- 手动计算环面和$y^2 = x^5 - 1$的周期矩阵，并用Go包`periodmatrix`进行计算；
- 定义周期格、雅可比簇和阿贝尔-雅可比映射。
- 证明阿贝尔定理的两个方向，并利用积分判断一个除子是否为主除子。
- 用坐标卡描述对称幂，证明雅可比反演定理，并说明亏格为$1$的紧致曲面是环面；
- 证明黎曼θ函数的基本性质，并求出它在亏格为$1$时的零点。

## 先决条件

从G5你需要了解曲面的上同调（@cor:shom-h1-examples）、多边形词（@def:cw-polygon-word）、曲面上的杯积（@prop:cup-surfaces）以及庞加莱对偶（@thm:pdual-closed）。从G4你需要掌握德拉姆定理（@thm:drc-de-rham）以及形式上的庞加莱对偶（@prop:drc-poincare-duality）。从本卷你需要了解亏格（@def:rsurf-genus）、周期（@def:sdf-period、@thm:sdf-period-map）、斯托克斯定理（@eq:sdf-stokes）、在$y^2 = h(x)$上的微分（@prop:sdf-hyperelliptic-differentials）、@thm:hodg-dimension、@cor:hodg-dbar、类群（@eq:divl-class-group）以及黎曼-罗赫定理（@thm:rroc-riemann-roch）。从N5你需要了解椭圆函数和幅角原理。
