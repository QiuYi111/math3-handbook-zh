---
title: 庞加莱圆盘与半平面
---

第10章的双曲面表示双曲平面，但它在三维空间中，画到纸上时角度会被扭曲。把它从点$(0, 0, -1)$投影到平面$x_3 = 0$上。像是开单位圆盘，在那里角度保持不变。直线变为与边界正交的圆弧，而@fig:pdh-opening的瓷砖全都全等。

::: figure fig:pdh-opening {fig=g2-pdh-opening width=0.62}
庞加莱圆盘中的正铺砌$\{7, 3\}$：全等的七边形，每个顶点处有三个，从中心瓷砖出发最多经过五次反射。每条边都在一个与单位圆正交的圆上。靠近边缘时瓷砖看起来更小，但每块的面积都是$\pi / 3$。
:::

在圆盘中，关于直线的反射就是关于圆的反演。所以我们从反演开始，它是把圆映为圆、保持角度不变的平面变换。反演的乘积是形如$z \mapsto (az + b)/(cz + d)$的映射及其共轭，这些映射把圆盘映到另一个模型——上半平面。在那里，等距变换是行列式为$1$的实矩阵。

用这两个模型，我们可以测量长度和面积。我们证明：线段是连接它的两端点的最短曲线；三角形的面积等于其角亏，正如第10章所预告的。然后我们认识欧氏几何中没有的曲线——地平线圆和等距曲线——以及正铺砌$\{p, q\}$。一个 Go 程序通过反射画出@fig:pdh-opening的铺砌，并数出瓷砖的数量。

## 目标

学完本章后，你可以：

- 对点、直线和圆关于圆作反演，并用复变量写出每个反演的公式；
- 把每个反演与反射的乘积写成$z \mapsto (az + b)/(cz + d)$或$z \mapsto (a\overline{z} + b)/(c\overline{z} + d)$；
- 在双曲面、庞加莱圆盘和半平面之间移动点、直线和距离；
- 求圆盘和半平面的等距变换，并在这两者中计算距离；
- 计算长度和面积，并证明三角形的面积等于其亏量；
- 描述极限圆、等距曲线与正镶嵌$\{p, q\}$，并用计算机构造一种镶嵌。

## 先决条件

从S23你需要复平面（@def:plane-complex-plane）、模（@def:plane-modulus）、共轭（@def:cx-conjugate、@prop:cx-conj-rules）以及圆方$|z - c| = r$（@prop:plane-circle）。从S16你需要切线（@thm:cir-tangent-radius）和点的幂（@def:cir-power、@prop:cir-power）。从N1你需要$\cosh$和$\sinh$（@def:cosh、@def:sinh）以及反常积分（@def:improper-integral）。从A3你需要生成子群（@def:cos-generated）。从第2章你需要复数形式的相似变换（@prop:ipl-complex-form），从第7章需要球极投影（@def:sph-stereographic），从第9章需要交比（@def:pmap-cross-ratio）。第10章是全章的基础：双曲面模型（@def:hyb-hyperboloid）、其上的直线（@def:hyb-line）、角（@def:hyb-angle）、等距变换（@thm:hyb-isometries）、理想点（@def:hyb-ideal-point）以及角亏（@def:hyb-defect）。
