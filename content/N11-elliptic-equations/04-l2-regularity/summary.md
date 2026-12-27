---
title: 本章小结
---

- 对$u \in H_0^2(U)$，$|D^2 u|^2$的积分与$(\Delta u)^2$的积分相等（@eq:edq-identity）。正则性理论把这个界推广到弱解，弱解一开始只有一阶导数。
- 对于$1 < p < \infty$，若一个函数的弱导数为$\partial_k u \in L^p(U)$，且其范数至多为$K$，则其差商在所有$V \Subset U$（@prop:edq-quotients）上的范数至多为$K$。对于$p = 1$，这并不成立（@ex:edq-step）。
- 一个解在$B_\rho$中的能量至多是$\frac{C}{(R - \rho)^2}$倍的$u^2$在$B_R$上的积分，若$f = 0$（@prop:edq-caccioppoli）。
- 如果$A$是Lipschitz的且$f \in L^2(U)$，则弱解属于$H^2(V)$，对每个$V \Subset U$都成立（@thm:edq-interior）。用$-D_k^{-h}(\zeta^2 D_k^h u)$检验。当系数有跳跃时，这不成立（@ex:edq-jump）。
- 由归纳法，$f \in H^k$和光滑系数给出$u \in H^{k+2}$在$U$内成立；光滑数据给出光滑解（@thm:edq-interior-smooth）。
- 对于类$C^2$的边界，$u \in H_0^1(U)$也成立（@thm:edq-boundary）。将边界拉平，沿边界用差商，再从方程中取最后一个导数（@lem:edq-half-ball）。
- 对于光滑区域和光滑数据，弱解是方程 N9 的经典解（@cor:edq-classical）。
- 在角为$\omega$的扇形中，函数$r^{\pi/\omega} \sin \frac{\pi\theta}{\omega}$是调和的，且在两边上为$0$。它属于$H^2$当且仅当$\omega \le \pi$（@prop:edq-corner）。
- 在每个有界凸区域中，对满足$\Delta u \in L^2(U)$的$u \in H_0^1(U)$，有$\lVert D^2 u \rVert \le \lVert \Delta u \rVert$（@thm:edq-convex）。原因在于@lem:edq-curvature中的曲率符号。
- 在凸多边形中，线性有限元在能量范数下的阶为$h$，在$L^2$中的阶为$h^2$（@thm:edq-l2-error）。在L形区域中，阶为$\frac23$和$\frac43$，用分级网格可以改善（@ex:edq-rates）。

## 符号

| 符号 | 含义 | 节 |
| --- | --- | --- |
| $D_k^h u$ | 函数在方向$k$上以步长$h$的差商 | @sec:edq-quotients |
| $\Phi$ | 在某一点附近展平边界的映射 | @sec:edq-boundary |
| $S_\omega$ | 角为$\omega$、半径为1的扇形，即$S_{\omega}$ | @sec:edq-corners |
| $s$ | 扇形的角函数 $r^\alpha \sin(\alpha\theta)$ | @sec:edq-corners |
| $\alpha$ | 角为$\omega$的扇形中角函数的指数$\pi/\omega$ | @sec:edq-corners |
| $H$ | 边界在某一点处曲率之和 | @sec:edq-corners |
