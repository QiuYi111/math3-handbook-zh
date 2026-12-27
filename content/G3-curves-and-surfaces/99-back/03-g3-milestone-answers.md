---
title: 里程碑自测题答案
---

这些是@sec:g3-milestone-check的答案。每个答案后的括号中注明了需要重读的章节。另一个正确的证明也算对。法曲率和主曲率的符号取决于单位法向量的选取，因此如果答案说明了所用的法向量，符号相反的答案也算对。

## 曲线

1. 这里$\boldsymbol{\gamma}'(1) = (1, 2, 3)$，$\boldsymbol{\gamma}''(1) = (0, 2, 6)$，$\boldsymbol{\gamma}'''(1) = (0, 0, 6)$。于是$\boldsymbol{\gamma}' \times \boldsymbol{\gamma}'' = (6, -6, 2)$，其长度为$\sqrt{76} = 2\sqrt{19}$，并且$\lVert\boldsymbol{\gamma}'\rVert = \sqrt{14}$。所以$\kappa = 2\sqrt{19}/14^{3/2} \approx 0.166$。三个导数的行列式为$(6, -6, 2) \cdot (0, 0, 6) = 12$，所以$\tau = 12/76 = 3/19$。（@sec:scv-any-parameter。）
2. 由$x = 3\cos t$和$y = \sin t$得$x'y'' - y'x'' = 3$和$x'^2 + y'^2 = 9\sin^2 t + \cos^2 t$。所以$\kappa_s = 3/(9\sin^2 t + \cos^2 t)^{3/2}$。最大值是$3$，在$(\pm 3, 0)$处取到；最小值是$1/9$，在$(0, \pm 1)$处取到。这四个点就是四顶点定理所说的顶点。由切线转角定理，积分等于$2\pi$，因为椭圆是简单曲线，且按逆时针方向绕行。（@sec:gpc-signed，@sec:gpc-turning-tangents，@sec:gpc-four-vertex。）
3. 不对。等周不等式$L^2 \ge 4\pi A$会得出$36 \ge 12\pi \approx 37.7$，这是错误的。（@sec:gpc-isoperimetric）

## 曲面及其形式

4. 这里 $\mathbf{x}_u = (-v\sin u, v\cos u, 1)$ 和 $\mathbf{x}_v = (\cos u, \sin u, 0)$。所以 $E = 1 + v^2$、$F = 0$ 和 $G = 1$。面积是 $\int_0^{2\pi}\int_0^1 \sqrt{1 + v^2}\,dv\,du = \pi\bigl(\sqrt2 + \ln(1 + \sqrt2)\bigr) \approx 7.21$。（@sec:ffm-definition，@sec:ffm-area。）
5. 在原点处，$xy$的梯度是$0$，所以$E = G = 1$，$F = 0$，且第二基本形式就是海森矩阵：对向上的法向量，有$e = 0$，$f = 1$，$g = 0$。形状算子的矩阵为$\begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$。它的特征值是主曲率$1$和$-1$，对应的方向分别为$(1, 1)/\sqrt2$和$(1, -1)/\sqrt2$。所以$K = -1$和$H = 0$。法曲率$\cos^2\theta\,\kappa_1 + \sin^2\theta\,\kappa_2$在方向$(1, 0)$和$(0, 1)$上为$0$，这两个方向沿着曲面内的两条直线。（@sec:gmap-shape-operator，@sec:gmap-principal，@sec:gcv-graphs。）
6. 将$A = 2$和$R = 1$代入@eq:gcv-torus，得$K = \cos v/(2 + \cos v)$。它在外半部分$\cos v > 0$为正，在内半部分$\cos v < 0$为负，在上下两圈$v = \pm\pi/2$上为$0$。函数$c \mapsto c/(2 + c)$递增，因此最大值是$1/3$，在外赤道上取得；最小值是$-1$，在内赤道上取得。在外赤道上，主曲率$1$沿半径为$1$的经圆圈方向，主曲率$1/3$沿半径为$3$的纬圈方向。它们的乘积是$K = 1/3$。（@sec:gcv-definitions，@sec:gcv-revolution。）

## 内在几何

7. 由于$E = 1$和$F = 0$，@thm:egr-orthogonal给出$K = -(\sqrt G)_{uu}/\sqrt G = -\cosh u/\cosh u = -1$。平面的一块有$K = 0$，而由绝妙定理，等距变换保持$K$，所以这个曲面的任何一块都不与平面的一块等距。由闵丁定理，它局部等距于伪球面，也局部等距于$\mathbb{H}$。（@sec:egr-theorem，@sec:ccs-minding。）
8. 在单位球面上，纬度为$\phi$的纬圈半径为$r = \cos\phi$。克莱罗关系表明，$r\cos\theta$沿测地线为常数，其中$\theta$是测地线与纬圈的夹角。开始时$r = 1$，$\theta = 30^\circ$，所以该常数为$\cos 30^\circ$。在最高点，测地线与一条纬圈相切，所以$\theta = 0$，$\cos\phi = \cos 30^\circ$。最高纬度是$30^\circ$。这条测地线是一个大圆，其平面与赤道平面成$30^\circ$角，并且该圆也到达纬度$30^\circ$。（@sec:geo-clairaut。）
9. 以极点为圆心、半径为$\rho$的测地圆是极角为$\rho$的纬圈。所以$C(\rho) = 2\pi\sin\rho$，$A(\rho) = 2\pi(1 - \cos\rho)$。由于$\sin\rho = \rho - \rho^3/6 + O(\rho^5)$，得$2\pi\rho - C(\rho) = \pi\rho^3/3 + O(\rho^5)$。所以$3(2\pi\rho - C)/(\pi\rho^3) \to 1 = K$。同理$12(\pi\rho^2 - A)/(\pi\rho^4) \to 1$。（@sec:geo-polar-curvature。）
10. 半径为$2$的球面上，$K = 1/4$。角过剩为$\pi/2 + 2\pi/3 - \pi = \pi/6$。由局部高斯-博内定理，角过剩等于$\iint K\,dA = A/4$，所以面积为$2\pi/3$。（@sec:lgb-triangles。）

## 特殊曲面

11. 这里 $\mathbf{x}_u = (-\cosh v\sin u, \cosh v\cos u, 0)$ 和 $\mathbf{x}_v = (\sinh v\cos u, \sinh v\sin u, 1)$。所以 $E = G = \cosh^2 v$ 和 $F = 0$。叉积是 $\cosh v\,(\cos u, \sin u, -\sinh v)$，所以 $N = (\cos u, \sin u, -\sinh v)/\cosh v$。然后 $e = -1$、$f = 0$ 和 $g = 1$。所以 $H = (eG + gE)/(2EG) = 0$ 和 $K = -1/\cosh^4 v$。总曲率是 $\int_0^{2\pi}\int_{-\infty}^{\infty} -\cosh^{-2} v\,dv\,du = -4\pi$。$N$ 的第三分量是 $-\tanh v$，它依次取 $(-1, 1)$ 中的每一个值。因此高斯映射覆盖球面除去两个极点的部分一次，其面积 $4\pi$ 等于总曲率的绝对值。（@sec:msf-examples，@sec:msf-gauss-map。）
12. 在$v$轴上，弧长为$dv/v$，因此长度为$\int_1^2 dv/v = \ln 2$。一个位于$\mathbb{H}$中的测地三角形的面积为$\pi$减去其角和，因为$K = -1$。面积为$\pi - (\pi/2 + \pi/4 + \pi/6) = \pi/12$。（@sec:ccs-hyperbolic-plane，@sec:lgb-triangles。）

## 里程碑

13. 椭球面与球面微分同胚，所以$\chi = 2$，高斯-博内定理给出$\iint K\,dA = 4\pi$。与环面微分同胚的曲面有$\chi = 0$，所以$\iint_S K\,dA = 0$。在$S$上离原点最远的点，由@thm:gcv-compact-elliptic有$K > 0$。如果处处有$K \ge 0$，则积分会是正的，因为$K$在该点附近连续且为正。所以某处有$K < 0$。（@sec:ggb-theorem，@sec:gcv-compact。）
14. 数顶点与它所处的三角形的配对数：$3F = 6V$，所以$F = 2V$。每条边属于两个三角形，所以$2E = 3F$，$E = 3V$。所以$\chi = V - E + F = 0$。这个曲面是环面，亏格为$1$，且$\iint_S K\,dA = 0$。@sec:ggb-triangulations中的七顶点环面就是一个例子。如果每个顶点有五个三角形，则$F = 5V/3$，$E = 5V/2$，所以$\chi = V/6 > 0$。紧致连通定向曲面若满足$\chi > 0$，就是球面，所以$\chi = 2$，$V = 12$，$\iint_S K\,dA = 4\pi$。正二十面体就是一个例子。（@sec:ggb-euler-characteristic，@sec:ggb-genus。）
15. 亏格$2$给出$\chi = 2 - 2g = -2$，所以$\iint_S K\,dA = -4\pi$。由庞加莱-霍普夫定理，向量场的各零点指标之和等于$\chi = -2$。没有零点的向量场会给出和$0$，所以$S$上的每个向量场都有零点。如果每个零点的指标都是$-1$，则恰有$2$个零点。由离散高斯-博内定理，网格的角亏之和为$2\pi\chi = -4\pi$。（@sec:ggb-genus，@sec:ggb-poincare-hopf，@sec:ggb-discrete。）
