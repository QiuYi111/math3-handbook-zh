---
title: 本章小结
---

- 一个离散动力系统是映射 $f \colon X \to X$ 及其迭代 $f^n$（@def:orb-dynamical-system）。体积的例子有圆周的旋转、倍增映射、帐篷映射、逻辑斯蒂映射 $f_\mu(x) = \mu x(1 - x)$ 和牛顿法。流给出时间一映射 $\varphi_1$，但并非每一个映射都是时间一映射（@sec:orb-systems）。
- $x$的正向轨道是序列$x, f(x), f^2(x), \ldots$；对于同胚，反向轨道由$f^{-1}$给出（@def:orb-forward-orbit）。$\omega$-极限集收集正向轨道子序列的极限（@def:orb-omega-limit，@eq:orb-omega-intersection）。Floyd方法用两个指针求出最终周期轨道的预周期和周期（@alg:orb-orbit）。
- 周期点满足$f^n(x) = x$，其最小周期是满足此式的最小$n \ge 1$。每个周期都是最小周期的倍数（@def:orb-periodic-point，@lem:orb-prime-period）。倍增映射有$2^n - 1$个满足$D^n(x) = x$的点，即分母为$2^n - 1$的分数；最小周期为$n$的点的个数由@eq:orb-divisor-sum得出（@prop:orb-doubling-periodic，@fig:orb-doubling）。对分段线性映射，方程$f^n(x) = x$的解逐段计数（@alg:orb-periodic-count）；帐篷映射有$2^n$个这样的点。
- 蛛网图用$f$的图像和对角线画出轨道（@alg:orb-cobweb，@fig:orb-cobweb）。满足$|f'(p)| < 1$的不动点以速率$|f'(p)|^n$吸引（@thm:orb-attracting，@eq:orb-attracting-rate），满足$|f'(p)| > 1$的不动点排斥（@prop:orb-repelling）。当$|f'(p)| = 1$时，不动点是中性的，由泰勒级数的下一项决定，例如$x + x^2$和$\sin x$（@ex:orb-neutral，@fig:orb-neutral）。牛顿法收敛很快，因为它的不动点满足$f'(p) = 0$（@fig:orb-newton）。
- $n$-周期的乘数是沿该周期各点处$f'$的值之积，各点处相同（@prop:orb-cycle-derivative，@eq:orb-cycle-derivative）。当$\mu > 3$时，逻辑斯蒂映射有一个$2$-周期，乘数为$4 + 2\mu - \mu^2$，且在$3 < \mu < 1 + \sqrt6$时吸引（@ex:orb-logistic-two-cycle，@fig:orb-two-cycle）。
- 共轭是满足$h \circ f = g \circ h$的同胚$h$，半共轭是满足同一等式的满连续映射（@def:orb-conjugacy，@eq:orb-conjugacy）。共轭保持轨道、周期、$\omega$-极限集以及吸引点和排斥点（@thm:orb-conjugacy-keeps）。映射$h(x) = \sin^2(\pi x/2)$在$\mu = 4$时把帐篷映射共轭到逻辑斯蒂映射（@prop:orb-tent-logistic，@fig:orb-tent-logistic），且帐篷映射是圆上倍增映射的因子（@ex:orb-tent-factor）。
- 圆周$\mathbb{S} = \mathbb{R}/\mathbb{Z}$的连续映射$f$有提升$F$到$\mathbb{R}$，除相差一个整数外唯一，且对整数$d$有$F(x + 1) = F(x) + d$，即度（@def:orb-lift、@prop:orb-lift-exists、@def:orb-degree、@eq:orb-degree、@fig:orb-lift）。对旋转$R_\alpha$，当$\alpha$为有理数时每一点都是周期的，当$\alpha$为无理数时每条轨道都是稠密的（@thm:orb-irrational-rotation、@fig:orb-rotation）。
- 流在$\mathbb{R}^n$中的周期轨道的庞加莱映射，将截面的一个点映射到其下一个穿越点，且由隐函数定理可知该映射是光滑的（@thm:orb-poincare-map、@eq:orb-poincare-map、@fig:orb-poincare-section）。映射的悬垂作用将映射还原为流。因此，体积在第二章的映射中发挥作用（@sec:orb-flows-maps）。
