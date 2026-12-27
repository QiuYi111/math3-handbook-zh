---
title: 本章小结
---

- 一族映射或流只有在不动点不是双曲的时候（@prop:bif-hyperbolic），才会在不动点附近改变其相图。在一维情形，乘子经过$1$或$-1$，流的特征值经过$0$；在平面情形，一对特征值也可以穿过单位圆或虚轴（@fig:bif-opening）。
- 当不动点对每个$\mu$都持续存在时，乘子为$1$会引发跨临界分岔；在此分岔中，两个不动点分支相交并交换稳定性（@def:bif-transcritical，@prop:bif-transcritical，@fig:bif-transcritical）。
- 映射的鞍结点定理：若$f_x = 1$，$f_{xx} \ne 0$且$f_\mu \ne 0$，则该点附近的不动点构成曲线$\mu = \rho(x)$，且$\rho''(0) = -f_{xx}/f_\mu$。一侧有两个，一个吸引、一个排斥；另一侧没有不动点（@thm:bif-saddle-node，@eq:bif-fold-test）。经过折叠后，轨道缓慢穿过间隙（@ex:bif-exp-fold，@fig:bif-fold-map）。
- 若可通过参数的连续变化和一族同胚把一个族变为另一个族，则两个族等价。标准形是简单的族，任何通过检验的族都与之等价（@def:bif-normal-form）。在不动点附近，通过求解同调方程@eq:bif-homological，光滑的变量变换可以消去所有非共振的泰勒项（@thm:bif-normal-form）。当乘子为$-1$时，三次项$-y + (a^2 + b)y^3$仍然保留（@eq:bif-flip-normal）；当乘子为$\pm i\omega$时，项$z|z|^2$保留（@eq:bif-hopf-normal）。
- @eq:bif-lyapunov-coefficient的第一个李雅普诺夫系数$a$是标准形@eq:bif-hopf-polar中$r^3$的系数。它可由$2$阶和$3$阶导数算出，可手算，也可借助@alg:bif-lyapunov-coefficient计算。若$\alpha'(0) \ne 0$且$a \ne 0$，则产生唯一的半径为$\sqrt{-\alpha'(0)\mu/a}$的周期轨道；当$a < 0$时，它吸引（@thm:bif-hopf，@fig:bif-hopf-super）。当$a > 0$时，分岔是亚临界的；带有周期轨道折叠的模型会表现出滞后现象（@prop:bif-subcritical，@eq:bif-subcritical-model，@fig:bif-hopf-sub）。
- 当乘子为$-1$且$c = f_{xx}^2/4 + f_{xxx}/6 \ne 0$时，产生一个周期为$2$的周期轨道，其乘子为$1 + 4\lambda'(0)\mu$，当$c > 0$时吸引（@thm:bif-flip，@eq:bif-flip-coefficient）。逻辑斯蒂映射在$\mu = 3$处出现第一次翻转，此时$c = 9$（@prop:bif-logistic-flip，@fig:bif-flip）。伪弧长延拓沿固定点分支穿过其折叠点，并报告该分支上的折叠和翻转（@alg:bif-continuation）。
- 当一对复乘子穿过单位圆，且对$k \le 4$和$d \ne 0$有$\lambda_0^k \ne 1$时，会产生一条闭合不变曲线（@thm:bif-neimark-sacker，@eq:bif-strong-resonance）。曲线上的运动有一个旋转数；在区间上，旋转数锁定为有理值，延迟逻辑斯蒂映射在$\frac17$处就是这样（@ex:bif-delayed-logistic，@fig:bif-neimark-sacker）。
- 鞍点的同宿轨道是一种鞍点连接，因此在族中会断开；周期轨道可以增长到它，周期约为$-\ln|\mu - \mu_c|/\lambda_+$（@ex:bif-homoclinic，@fig:bif-homoclinic）。在不变圆上，鞍结点产生一个周期轨道，其周期按$\sqrt2 \, \pi/\sqrt{\mu - 1}$增长（@prop:bif-snic-period，@fig:bif-snic）。
