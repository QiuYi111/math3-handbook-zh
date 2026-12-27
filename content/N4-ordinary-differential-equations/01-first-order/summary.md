---
title: 本章小结
---

- 冷却、混合、受阻力下落和种群增长导出一阶方程$y' = f(t, y)$（@sec:foe-models）。带一个常数的通解可能漏掉某些解，而每条解只存在于一个区间上（@pit:foe-general-solution）。
- 斜率为$c$的等倾线是满足$f = c$的点的集合（@def:foe-isocline）。由一条下边界和一条上边界夹住解（@prop:foe-fences）。在漏斗中，各解彼此靠近；在反漏斗中，至少有一个解始终保持存在（@ex:foe-funnel，@ex:foe-antifunnel）。
- 当$(M, N)$是某个势函数$F$的梯度时，方程$M + N y' = 0$是恰当的，此时其解位于$F$的等值线上（@def:foe-exact，@prop:foe-exact-levels）。在星形区域上，用条件$M_y = N_t$来判断；在矩形上，@eq:foe-rectangle-potential给出$F$（@thm:foe-exact-test）。只依赖于$t$或只依赖于$y$的积分因子，可通过一次积分求得（@prop:foe-integrating-factor）。
- 代换$v = y/t$使齐次方程可分离（@prop:foe-homogeneous），代换$w = y^{1 - n}$使伯努利方程变为线性方程（@prop:foe-bernoulli）。已知黎卡提方程的一个解，即可通过一阶线性方程求出其余所有解；而$y = -u'/(q_2 u)$把它化为二阶线性方程（@thm:foe-riccati-linear）。对于$y' = y^2 - t$，这就是艾里方程，分离解为$-\mathrm{Ai}'/\mathrm{Ai}$（@ex:foe-airy）。
- 自治方程$y' = f(y)$的解在平衡点处为常数，其余处严格单调；在两个平衡点之间，解从一个单调地变化到另一个（@def:foe-autonomous，@def:foe-equilibrium，@thm:foe-phase-line）。$f'(c)$的符号决定$c$在不是$0$时是汇还是源（@prop:foe-sign-test）。捕捞模型在捕捞量超过$\tfrac14$时失去平衡点（@eq:foe-harvest）。
- 当参数经过某个值时，分岔会使相线发生变化，它需要$f = f_y = 0$（@def:foe-bifurcation，@lem:foe-no-bifurcation）。若$f_{yy} \ne 0$且$f_r \ne 0$，则是鞍结分岔（@prop:foe-saddle-node）。对称性给出叉式分岔（@eq:foe-pitchfork），两个折叠给出滞后现象（@eq:foe-hysteresis）。
- 经典龙格-库塔法每步取四个斜率，阶为$4$（@alg:foe-rk4）。对于$y' = y$，欧拉法、海恩法和龙格-库塔法的误差分别按$h$、$h^2$和$h^4$衰减（@fig:foe-rk-errors）。程序在爆破之后仍会给出有限值，因此必须将结果与步长减半的运行结果比较（@pit:foe-blow-up-numerics）。
