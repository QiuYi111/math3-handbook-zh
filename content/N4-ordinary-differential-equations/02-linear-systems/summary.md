---
title: 本章小结
---

- 常系数线性系统是$\mathbf{x}' = A\mathbf{x} + \mathbf{b}(t)$（@def:lsys-linear-system）。$n$阶方程可化为以伴随矩阵为系数矩阵的系统（@eq:lsys-companion），弹簧系统、RLC 电路和两个耦合质量块就是这类系统的例子（@ex:lsys-spring、@ex:lsys-rlc、@ex:lsys-coupled）。
- $e^{tA}$的级数在算子范数下收敛，$e^{(t + s)A} = e^{tA}e^{sA}$，并且$\frac{d}{dt}e^{tA} = Ae^{tA}$（@lem:lsys-exp-commute、@prop:lsys-exp-derivative）。在初值条件$\mathbf{x}(0) = \mathbf{x}_0$下，$\mathbf{x}' = A\mathbf{x}$的唯一解是$e^{tA}\mathbf{x}_0$，这些解构成一个$n$维空间（@thm:lsys-exp-solution、@cor:lsys-solution-space）。对依赖于$t$的矩阵，积分的指数一般不是解（@pit:lsys-variable-coefficients）。
- 特征向量给出解$e^{\lambda t}\mathbf{v}$，一对特征值$a \pm ib$在实基下给出带因子$e^{at}$的旋转（@prop:lsys-real-pair）。若尔当块在$t$中引入多项式因子（@eq:lsys-jordan-exp）。普策尔方法由特征值写出$e^{tA}$，不用若尔当标准形（@prop:lsys-putzer）；对$2 \times 2$矩阵，闭式解用到迹和行列式（@alg:lsys-expm2）。
- 若平面系统满足$\det A \ne 0$，则原点$\mathbf{0}$是鞍点、节点、焦点或中心（@def:lsys-saddle、@def:lsys-node、@def:lsys-focus、@def:lsys-center）。类型只取决于$T = \operatorname{tr} A$和$D = \det A$：$D < 0$时为鞍点；当$D > 0$时，抛物线$D = T^2/4$把节点和焦点分开，中心位于$T = 0$上（@thm:lsys-classification、@alg:lsys-classify）。
- 常数变易法求解受迫系统：$\mathbf{x}(t) = e^{tA}\mathbf{x}_0 + \int_0^t e^{(t - s)A}\mathbf{b}(s) \, ds$（@thm:lsys-variation-constants）。对稳定的$A$，对阶跃输入的响应趋于一个平衡态；周期性外力有唯一的周期响应，即稳态（@prop:lsys-periodic）。
- 特征方程$p(\lambda) = 0$的根给出微分方程$p(D)y = 0$的解空间的一组基$t^k e^{\lambda t}$（@thm:lsys-order-n-basis）。对力项$q(t)e^{\mu t}$，待定系数法给出特解，当$\mu$是特征方程的重数为$m$的根时，还要乘以因子$t^m$（@prop:lsys-undetermined）。受迫弹簧恰在$c^2 < 2\omega_0^2$时有共振峰（@prop:lsys-resonance）；无阻尼时，频率接近会产生拍（@fig:lsys-beats）。
- 拉普拉斯变换把导数变成乘积，$\mathcal{L}\{y'\} = sY - y(0)$，于是初值问题化为代数方程（@def:lsys-laplace、@thm:lsys-laplace-derivative）。卷积变成乘积，对力的响应是力与脉冲响应的卷积，它的变换就是传递函数$1/p(s)$（@prop:lsys-convolution、@eq:lsys-transfer）。
