---
title: 练习
---

::: exercise exr:lgb-three-right-angles {level=1}
1. 在单位球面上找一个三个角都是直角的测地三角形，并验证@thm:lgb-girard对它成立。
2. 证明：在半径为$r$的球面上，每个三个角都是直角的测地三角形，面积都是$\pi r^2/2$，即球面面积的八分之一。
3. 在平面上，或在满足$K \le 0$的曲面上，能否有内角全为直角的测地三角形？
:::

::: exercise exr:lgb-disc {level=1}
对下列简单区域在平面中验证@thm:lgb-gauss-bonnet，边界沿逆时针方向。

1. 边长为$c$的正方形。
2. 半圆盘$x^2 + y^2 \le r^2$，$y \ge 0$。
:::

::: exercise exr:lgb-cap-holonomy {level=1}
在半径为$r$的球面上，设$C_\rho$是沿球面到北极的距离为$\rho$的点组成的圆，其中$0 < \rho < \pi r$。

1. 用@thm:lgb-holonomy求$C_\rho$的和乐角，走向取使北极周围帽区位于其左侧。
2. 求和乐角除以帽区面积所得的商，并与@prop:lgb-small-loop比较。
3. 对哪些$\rho$，和乐角是$2\pi$的整数倍？
:::

::: exercise exr:lgb-spherical-area {level=2}
1. 点$(1, 1, 1)/\sqrt3$、$(1, -1, -1)/\sqrt3$、$(-1, 1, -1)/\sqrt3$、$(-1, -1, 1)/\sqrt3$是正四面体的顶点。连接每两点的那些大圆把单位球面分成四个全等的测地三角形。用@thm:lgb-girard求这些三角形的内角。
2. 验证第1题的结果：像@thm:lgb-girard的证明那样，用两边的切向量求出一个顶点处的角。
3. 连接立方体每两个相邻顶点的大圆，把单位球面分成六个全等的测地四边形。用@thm:lgb-angle-sum求它们的角，并在立方体的一个顶点处检验这个结果。
:::

::: exercise exr:lgb-pseudosphere-triangle {level=2}
本题检验半平面中@ex:lgb-pseudosphere-triangle的数值，其中$A = (0, 1.5)$、$B = (0, 4)$、$C = (1.5, 2.5)$。

1. 求过$A$和$C$、过$B$和$C$的半圆，其圆心都在$u$轴上。求这些半圆的圆心和半径。
2. 证明这个三角形的角：$A$处为$\arctan\frac{18}{25}$，$B$处为$\arctan\frac85$，$C$处为两个半圆半径的夹角。再求出它们的度数。
3. 用$\int du/\sqrt{R^2 - (u - c)^2} = \arcsin\big((u - c)/R\big)$以闭式求出三角形的面积$\iint dv\,du/v^2$。检验它等于$\pi$减去内角之和。
:::

::: exercise exr:lgb-latitude-region {level=2}
设$-\pi/2 < v_0 < \pi/2$，并在单位球面上取外法向，使用@ex:lgb-latitude的坐标图和结果。

1. 证明纬线$v = v_0$向东走，是帽区$z \ge \sin v_0$的正向边界。对帽区检验@thm:lgb-gauss-bonnet。
2. 向西延伸纬线。证明其测地曲率为$-\tan v_0$，并验证@thm:lgb-gauss-bonnet对帽状区域$z \le \sin v_0$成立。
3. 帽区$z \ge \sin v_0$包含北极，而该坐标图覆盖不到它。指出一个使这个帽区成为简单区域的坐标图。
:::

::: exercise exr:lgb-paris {level=2}
使用@sec:lgb-holonomy的模型，恒星日取$23.93$小时。

1. 巴黎位于北纬$48.85^\circ$。求巴黎傅科摆的摆动平面在一个恒星日内、一小时内各转过多少角度，以及转满一圈所需的时间。
2. 一单摆摆线长$L = 67$米，周期为$2\pi\sqrt{L/g}$，其中$g = 9.81\ \mathrm{m/s^2}$。求周期，以及在巴黎其摆动平面在单次摆动中转过的角度。
3. 求摆动平面在一个恒星日内转过$90^\circ$的纬度。
:::

::: exercise exr:lgb-angle-derivative {level=3}
不用坐标图证明@thm:lgb-angle-derivative。令$\mathbf{u} = \mathbf{N} \times \mathbf{v}$，于是$\mathbf{w} = \cos\varphi\,\mathbf{v} + \sin\varphi\,\mathbf{u}$和$\mathbf{N} \times \mathbf{w} = \cos\varphi\,\mathbf{u} - \sin\varphi\,\mathbf{v}$。计算$\mathbf{w}' \cdot (\mathbf{N} \times \mathbf{w})$，并利用$\mathbf{u}$、$\mathbf{v}$及其导数之间的关系。
:::

::: exercise exr:lgb-cylinder-geodesics {level=3}
在圆柱面$\mathbf{x}(u, v) = (\cos u, \sin u, v)$上，设$\boldsymbol{\gamma}_1(t) = \mathbf{x}(0, t)$，$\boldsymbol{\gamma}_2(t) = \mathbf{x}(t, ct)$，其中$c > 0$。

1. 证明$\boldsymbol{\gamma}_1$和$\boldsymbol{\gamma}_2$是经过$\mathbf{x}(0, 0)$的测地线，且在$\mathbf{x}(0, 2\pi c)$处再次相交，并求出它们在两个点处的夹角。
2. 假设这两段弧所围成的是一个简单区域。@thm:lgb-gauss-bonnet会怎么说？证明这是错的。
3. 为何不会与@prop:lgb-no-digon产生矛盾？
:::

::: exercise exr:lgb-annulus {level=3}
1. 设$-\pi/2 < v_1 < v_2 < \pi/2$，并设$Z$是单位球上的带状区域$\sin v_1 \le z \le \sin v_2$。让下圆周向东走、上圆周向西走，使$Z$位于两者的左侧。证明
$$ \oint_{\partial Z} \kappa_g\,ds + \iint_Z K\,dA = 0 . $$
2. 设$Z$是曲面上的一个区域，被两条弧分成两个简单区域$R_1$和$R_2$，两条弧各自把$Z$的外边界连到内边界。对$R_1$和$R_2$应用@thm:lgb-gauss-bonnet并相加。证明：若边界曲线光滑，则$\oint \kappa_g\,ds$在$Z$和$\iint_Z K\,dA$两条边界曲线上的积分之和为$0$。
:::

::: exercise exr:lgb-holonomy-per-area {level=3}
画出环面$\mathbf{x}(u, v) = ((2 + \cos v)\cos u, \ (2 + \cos v)\sin u, \ \sin v)$，以及本图中的一个矩形$Q = [u_0, u_1] \times [v_0, v_1]$，并满足$v_1 - v_0 < 2\pi$。

1. 沿$Q$的边界四条边对@eq:lgb-parallel积分，并证明旋量角为$(u_1 - u_0)(\sin v_1 - \sin v_0)$，见@sec:lgb-holonomy表中的数值。
2. 除以$Q$的像的面积，再令$u_1 \to u_0$、$v_1 \to v_0$，求极限。与$K$比较。
3. 求一个满足$v_0 < v_1$的矩形，其边界的 holonomy（和乐）角为$0$，尽管它几乎处处$K \ne 0$。
:::

::: exercise exr:lgb-gauss1827 {level=4 source=gauss1827}
在1827年《Disquisitiones》第20节[@gauss1827]中，高斯研究由曲面上的最短线构成的三角形。他证明三角形内角和超过两个直角的部分，等于三角形的积分曲率。他所定义的区域的积分曲率，是该区域在高斯映射下到辅助球上的像的有符号面积。

1. 用@thm:gcv-area-ratio证明他的积分曲率就是$\iint K\,dA$。
2. 用@thm:lgb-angle-sum的术语表述他的定理。
3. 在《Disquisitiones》第26至29节中，高斯把小的测地三角形与边长相同的平面三角形作比较，如@thm:lgb-legendre所示。在半径为$r$的球面上，证明边长约为$\ell$的三角形的角和超额为$\ell^2/r^2$的量级。求半径为$6371$公里的球面上、三边均为$100$公里的三角形的角和超额。
:::

::: exercise exr:lgb-bonnet1848 {level=4 source=bonnet1848}
在其1848年的论文[@bonnet1848]中，Bonnet 定义了曲面上曲线的测地曲率。取曲面上几何性质与圆盘相同的一块区域，其边界是一条无角点的闭曲线。Bonnet 证明：沿边界的测地曲率积分与区域的积分曲率之和为$2\pi$。

1. 证明对边界光滑的简单区域，这等于@thm:lgb-gauss-bonnet。
2. 证明测地三角形的定理（@thm:lgb-angle-sum）可由 Bonnet 的陈述推出。在局部坐标系中，用小段圆弧把三角形的角削圆，再让这些圆弧收缩到顶点。
3. 兰兰指出，Bonnet 的陈述需要对区域几何性质的条件，并用@exr:lgb-annulus中球面带状区域的例子来说明。
:::

::: exercise exr:lgb-foucault1851 {level=4 source=foucault1851}
在1851年的注记[@foucault1851]中，傅科描述了一个用长线和重球做成的摆。他论证说，在极点，摆的摆动平面在空间中保持固定，而地球在它下面转动，因此它相对于地面在一个恒星日中转过一圈。在纬度$v_0$处，他指出，相对于地面的转动是地球转动乘以该纬度的正弦。

1. 证明他在极点的陈述与@prop:lgb-foucault在$v_0 = \pi/2$时一致。
2. 从@prop:lgb-foucault推导出他在纬度$v_0$的陈述。
3. 另一种论证把地球的角速度在摆所在处分解为竖直分量和水平分量。求竖直分量，并解释为什么只有这一分量使摆的摆动平面相对地面转动。
:::

::: exercise exr:lgb-torus-holonomy-compute {level=2 compute=true}
在包`examples/G3/holonomy`中，用`Holonomy``Rectangle``Circle`配合@sec:lgb-holonomy中的环面。

1. 求纬线$v = v_0$在$v_0 = 0.5$、$1$、$2$、$3$时的和乐角。把这条纬线写成单个`Piece`$t \mapsto (2\pi t, v_0)$。与$-2\pi\sin v_0$比较，并用矩形$[0, 2\pi] \times [v_0, \pi]$上@exr:lgb-holonomy-per-area的计算来解释这个值。
2. 求子午线$u = 0$以及外赤道$v = 0$和内赤道$v = \pi$的和乐角。
3. 对$(u, v)$平面内半径为$\rho = 0.4$、$0.2$、$0.1$、圆心为$(0, 0.6)$的圆，求和乐角和乐角除以像的面积，并与$K = \cos 0.6/(2 + \cos 0.6)$比较误差。
:::

::: exercise exr:lgb-lean {level=2 lean=true}
在平面中，三角形的外角之和为$2\pi$，这对三角形来说就是@eq:lgb-turning。完成证明；引理`EuclideanGeometry.angle_add_angle_add_angle_eq_pi`有帮助。

```lean
open EuclideanGeometry in
example (A B C : EuclideanSpace ℝ (Fin 2)) (hAB : A ≠ B) (hBC : B ≠ C) (hCA : C ≠ A) :
    (Real.pi - ∠ C A B) + (Real.pi - ∠ A B C) + (Real.pi - ∠ B C A) = 2 * Real.pi := by
  sorry
```
:::

::: lean exr:lgb-lean
:::
