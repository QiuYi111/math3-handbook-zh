---
title: 本章小结
---

- 正坐标图有标准正交标架$\mathbf{e}_1 = \mathbf{x}_u/\sqrt{E}$、$\mathbf{e}_2 = \mathbf{N} \times \mathbf{e}_1$，其联络函数$a$和$b$（@eq:lgb-connection）只依赖于$E$、$F$、$G$（@eq:lgb-ab）。对于沿曲线的单位场$\mathbf{w}$，设它与$\mathbf{e}_1$的夹角为$\psi$，则$[D\mathbf{w}/dt] = \psi' + au' + bv'$（@lem:lgb-frame）。所以，当$\psi' = -(au' + bv')$（@eq:lgb-parallel）时，该场是平行的；测地曲率为$\kappa_g = d\varphi/ds + a\,du/ds + b\,dv/ds$（@eq:lgb-kappa-g）。
- 设两个单位场之间的夹角$\varphi$从$\mathbf{v}$量到$\mathbf{w}$，则$[D\mathbf{w}/dt] - [D\mathbf{v}/dt] = \varphi'$（@thm:lgb-angle-derivative）。在单位球面上，一条纬线的$\kappa_g = \tan v_0$，平行场转一圈相对于向东方向转过$-2\pi\sin v_0$（@ex:lgb-latitude）。
- 曲线多边形是由正则弧段组成的闭曲线，每个顶点处的外角为$\theta_i \in (-\pi, \pi)$（@def:lgb-curvilinear-polygon，@def:lgb-exterior-angle）。简单区域是某条位于正坐标图定义域内的闭曲线的像$\mathbf{x}(D)$及其内部（@def:lgb-simple-region）。沿其正向边界，各边与$\mathbf{e}_1$的夹角转过$2\pi - \sum\theta_i$（@thm:lgb-turning-tangents-patch）。
- 局部高斯-博内定理：对每个简单区域$R$，$\oint \kappa_g\,ds + \iint_R K\,dA + \sum\theta_i = 2\pi$成立（@thm:lgb-gauss-bonnet）。证明把@eq:lgb-kappa-g代入@eq:lgb-turning，并用$b_u - a_v = -K\sqrt{EG - F^2}$的格林公式。在半球面上，边界是一条没有顶点的测地线，且$\iint_R K\,dA = 2\pi$（@prop:lgb-hemisphere）。
- 有$n$个顶点的测地多边形，其内角和为$(n - 2)\pi + \iint K\,dA$（@thm:lgb-angle-sum）。在半径为$r$的球面上，一个三角形的面积为$r^2(\alpha + \beta + \gamma - \pi)$（@thm:lgb-girard）。当$K < 0$时，内角和小于$\pi$，伪球面上就是如此（@ex:lgb-pseudosphere-triangle）。勒让德定理指出：小球面三角形的每个角都减去超出量的三分之一（@thm:lgb-legendre）。
- 闭曲线的和乐角是平行场绕它转过的角度（@def:lgb-holonomy）；对于简单区域的边界，它等于$\iint_R K\,dA$模$2\pi$（@thm:lgb-holonomy）。沿纬度$v_0$，平行场转过$-2\pi\sin v_0$（@prop:lgb-foucault），所以傅科摆在一个恒星日内转过$360^\circ\sin v_0$。@alg:lgb-holonomy沿曲线求解@eq:lgb-parallel来得到这个角。
- 当$K \le 0$时，从$\mathbf{p}$到$\mathbf{q}$的两条测地弧永不围成简单区域（@prop:lgb-no-digon），闭测地线也永不围成简单区域（@cor:lgb-no-closed-geodesic）。绕$\mathbf{p}$的小环的和乐除以面积，趋于$K(\mathbf{p})$（@prop:lgb-small-loop）。
